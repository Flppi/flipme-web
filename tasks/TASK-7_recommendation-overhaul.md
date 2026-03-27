# TASK-7: 추천 아키텍처 전환 + 사용자 선호 통계 수집
# 선행 태스크: TASK-0 ~ TASK-6 (배포 완료 상태)
# 예상 시간: 5시간
# Git 이슈 타입: MODIFY

---

## 배경

현재 파이프라인(사진 → mood 추출 → mood-to-query 변환 → Deezer 키워드 검색)에서 두 가지 문제가 발생하고 있다:

1. **결과 미반환**: Deezer가 추상적 키워드("sunset dream pop slow")로 검색 시 빈 결과를 반환하는 경우가 잦음
2. **로열티 프리 편향**: 키워드를 제목에 넣는 무명/AI생성/저작권프리 곡이 상위에 노출되고, 실제 유명 곡은 거의 미포함

**근본 원인**: Deezer 검색은 제목/아티스트 텍스트 매칭 엔진이지 무드 기반 디스커버리 엔진이 아니다. 추상적 키워드로 검색하면 메타데이터에 그 단어를 넣은 라이브러리 뮤직이 올라올 수밖에 없다.

## 목표

1. GPT-4o가 분위기 분석과 곡 추천을 **단일 프롬프트**에서 동시에 수행하도록 아키텍처를 전환한다
2. 추천 곡을 Anchor/Complement/Discovery **3개 레이어**로 구조화하여 품질과 다양성을 동시에 확보한다
3. Deezer의 역할을 "곡명+아티스트 정확 검색 → preview URL 제공"으로 한정한다
4. 사용자가 어떤 레이어의 곡을 선택/재생/공유하는지 **통계 데이터를 수집**한다
5. `mood-to-query.ts` 파일을 삭제한다

---

## STEP 1: 타입 변경

`src/types/index.ts`에 다음 타입을 추가/수정한다.

### 1-1. 기존 타입 유지 (변경 없음)
```typescript
/** 이미지 분석 결과 — 기존과 동일, keywords 필드는 더 이상 검색에 사용하지 않지만 UI 표시용으로 유지 */
interface PhotoAnalysis {
  mood: string;
  scene: string;
  colors: string[];
  keywords: string[];
  energy: number;
  description: string;
}
```

### 1-2. 신규 타입 추가
```typescript
/** 추천 레이어 */
type RecommendationLayer = 'anchor' | 'complement' | 'discovery';

/** GPT-4o가 반환하는 곡 추천 (Deezer 매칭 전) */
interface AISongRecommendation {
  title: string;          // 정확한 곡 제목 (영문 기준)
  artist: string;         // 정확한 아티스트명
  reason: string;         // 이 사진과 어울리는 이유 (한국어, 1문장)
  layer: RecommendationLayer;
}

/** GPT-4o 통합 응답 */
interface AnalyzeAndRecommendResponse {
  analysis: PhotoAnalysis;
  songs: AISongRecommendation[];
}

/** Deezer 매칭 완료된 트랙 — 기존 DeezerTrack 확장 */
interface DeezerTrack {
  id: number;
  title: string;
  artist: string;
  album: string;
  albumCoverUrl: string;
  previewUrl: string;
  deezerUrl: string;
  duration: number;
  layer: RecommendationLayer;  // ← 신규 필드
  reason: string;              // ← 신규 필드
}

/** 통계 이벤트 */
type AnalyticsEventType =
  | 'track_play'           // 미리듣기 재생
  | 'track_play_complete'  // 미리듣기 30초 끝까지 재생
  | 'track_select'         // "이 곡 선택" 클릭
  | 'card_create'          // 공유 카드 생성
  | 'card_share'           // 인스타 공유 실행
  | 'card_download'        // 카드 이미지 다운로드
  | 'export_click';        // 플랫폼 export 버튼 클릭

interface AnalyticsEvent {
  eventType: AnalyticsEventType;
  trackId: number;
  trackTitle: string;
  trackArtist: string;
  layer: RecommendationLayer;
  sessionId: string;         // 세션 식별용 (UUID, 쿠키/메모리)
  photoMood?: string;        // 어떤 분위기의 사진에서 이 행동이 발생했는지
  photoEnergy?: number;
  timestamp: string;         // ISO 8601
  platform?: ExportPlatform; // export_click일 때만
}
```

---

## STEP 2: API Route 통합

### 2-1. `/api/analyze` + `/api/recommend` → `/api/analyze-and-recommend` 통합

**새 파일:** `src/app/api/analyze-and-recommend/route.ts`

이 Route는 두 가지 작업을 순차적으로 수행한다:
1. OpenAI GPT-4o에게 사진 분석 + 곡 추천을 동시에 요청
2. 추천된 곡명으로 Deezer를 검색하여 preview URL 매칭

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { analyzeAndRecommend } from '@/lib/openai';
import { findTracksOnDeezer } from '@/lib/deezer';

export async function POST(req: NextRequest) {
  try {
    const { image } = await req.json();

    if (!image) {
      return NextResponse.json({ error: '이미지가 필요합니다.' }, { status: 400 });
    }

    // 1단계: GPT-4o — 분석 + 추천 (단일 호출)
    const { analysis, songs } = await analyzeAndRecommend(image);

    // 2단계: Deezer — 곡명+아티스트로 정확 검색하여 preview URL 매칭
    const tracks = await findTracksOnDeezer(songs);

    if (tracks.length === 0) {
      return NextResponse.json(
        { error: '추천된 곡을 음원 서비스에서 찾지 못했습니다. 다른 사진으로 시도해 주세요.' },
        { status: 404 }
      );
    }

    return NextResponse.json({ analysis, tracks });
  } catch (error) {
    console.error('Analyze and recommend failed:', error);
    return NextResponse.json(
      { error: '분석에 실패했습니다. 다시 시도해 주세요.' },
      { status: 500 }
    );
  }
}
```

### 2-2. 기존 `/api/analyze/route.ts`와 `/api/recommend/route.ts`

삭제하지 않고 내부에서 `/api/analyze-and-recommend`로 리다이렉트하거나, deprecated 주석을 남기고 빈 응답을 반환한다. 이미 배포된 상태이므로 혹시 캐시된 클라이언트가 이전 엔드포인트를 호출할 수 있기 때문이다.

```typescript
// src/app/api/analyze/route.ts
export async function POST() {
  return NextResponse.json(
    { error: 'Deprecated. Use /api/analyze-and-recommend instead.' },
    { status: 410 }
  );
}
```

---

## STEP 3: OpenAI 래퍼 수정

`src/lib/openai.ts`

기존 `analyzePhoto()` 함수를 유지하되 `analyzeAndRecommend()` 함수를 추가한다.

```typescript
const UNIFIED_PROMPT = `You are a music curator who recommends songs based on photos.
Analyze this photo and recommend songs. Return JSON only:

{
  "analysis": {
    "mood": "한국어 감성 키워드 (예: 잔잔한, 몽환적인, 활기찬)",
    "scene": "장소/상황 설명 (한국어)",
    "colors": ["#hex", "#hex", "#hex"],
    "keywords": ["english", "search", "keywords", "for", "display"],
    "energy": 0.0 to 1.0,
    "description": "이 사진의 감성을 한 문장으로 (한국어)"
  },
  "songs": [
    {
      "title": "exact song title",
      "artist": "exact artist name",
      "reason": "이 사진과 어울리는 이유 (한국어, 1문장)",
      "layer": "anchor"
    }
  ]
}

Song recommendation rules:
- Recommend exactly 15 songs in 3 layers (5 songs each):

  LAYER "anchor" (5 songs):
  Songs that are genre-defining or iconic for THIS SPECIFIC mood/scene.
  NOT Billboard chart hits unless they genuinely match this exact vibe.
  Think: "the obvious first picks for a playlist with this exact mood."

  LAYER "complement" (5 songs):
  Same emotional tone, but from adjacent or unexpected genres.
  The listener should think "I wouldn't have searched for this genre, but it fits perfectly."

  LAYER "discovery" (5 songs):
  Lesser-known tracks that match the mood.
  Prioritize recent releases (last 3 years) and independent artists.
  The listener should think "I've never heard this but it's perfect."

- Energy level MUST match the photo. Low energy photo = slow/calm songs only. Do NOT mix.
- If the photo has a visual aesthetic (film grain → 90s-2000s era, VSCO warm filter → 2010s indie, sharp modern → 2020s), weight song era accordingly.
- If the photo contains culturally specific elements (Korean signs, Japanese scenery, European architecture), naturally include artists from that cultural sphere.
- Include both Korean and international artists where it feels natural. Do NOT force Korean songs if the mood doesn't call for it.
- NEVER recommend: royalty-free music, stock/library music, AI-generated tracks, or songs that exist only on YouTube.
- Every song MUST be a real, commercially released track available on major streaming platforms (Spotify, Apple Music, Deezer).
- Return ONLY valid JSON. No markdown, no explanation, no wrapping.`;

export async function analyzeAndRecommend(base64Image: string): Promise<AnalyzeAndRecommendResponse> {
  const base64Clean = base64Image.replace(/^data:image\/\w+;base64,/, '');

  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      max_tokens: 2000,  // 15곡 추천 포함이므로 기존 500에서 증가
      temperature: 0.9,  // 추천 다양성을 위해 약간 높임
      messages: [{
        role: 'user',
        content: [
          { type: 'text', text: UNIFIED_PROMPT },
          { type: 'image_url', image_url: { url: `data:image/jpeg;base64,${base64Clean}` } }
        ]
      }]
    }),
    signal: AbortSignal.timeout(45000),  // 기존 30초 → 45초 (응답 길어짐)
  });

  if (!response.ok) {
    throw new Error(`OpenAI API error: ${response.status}`);
  }

  const data = await response.json();
  const content = data.choices[0]?.message?.content;

  if (!content) {
    throw new Error('OpenAI returned empty response');
  }

  // JSON 파싱 (마크다운 코드블록 감싸는 경우 처리)
  const jsonStr = content.replace(/```json\n?|\n?```/g, '').trim();

  try {
    return JSON.parse(jsonStr);
  } catch {
    // 파싱 실패 시 1회 재시도
    console.error('JSON parse failed, raw content:', content);
    throw new Error('Failed to parse AI response as JSON');
  }
}
```

**주의: `max_tokens`를 2000으로 올린다.** 15곡의 title, artist, reason, layer를 포함하면 기존 500 토큰으로는 잘린다.

---

## STEP 4: Deezer 래퍼 수정

`src/lib/deezer.ts`

기존 `searchTracks()` 함수는 유지하고, 곡명+아티스트 기반 정확 검색 함수를 추가한다.

```typescript
import type { AISongRecommendation, DeezerTrack } from '@/types';

/** 문자열 유사도 검사 (간단한 포함 관계 체크) */
function isSimilar(a: string, b: string): boolean {
  const normalize = (s: string) => s.toLowerCase().replace(/[^a-z0-9가-힣]/g, '');
  const na = normalize(a);
  const nb = normalize(b);
  return na.includes(nb) || nb.includes(na);
}

/** GPT-4o가 추천한 곡들을 Deezer에서 검색하여 preview URL을 매칭한다 */
export async function findTracksOnDeezer(
  songs: AISongRecommendation[]
): Promise<DeezerTrack[]> {
  const found: DeezerTrack[] = [];
  const seenIds = new Set<number>();

  for (const song of songs) {
    // 정확한 곡명 + 아티스트로 검색
    const query = `${song.artist} ${song.title}`;
    const results = await searchTracks(query, 5);

    // 제목과 아티스트가 유사하고 preview가 있는 첫 번째 결과 채택
    const match = results.find(t =>
      t.previewUrl &&
      !seenIds.has(t.id) &&
      (isSimilar(t.title, song.title) || isSimilar(t.artist, song.artist))
    );

    if (match) {
      seenIds.add(match.id);
      found.push({
        ...match,
        layer: song.layer,
        reason: song.reason,
      });
    }

    // Rate limit: Deezer 50 req / 5초 → 200ms 간격이면 안전
    await new Promise(r => setTimeout(r, 200));
  }

  return found;
}
```

---

## STEP 5: `mood-to-query.ts` 삭제

```bash
rm src/lib/mood-to-query.ts
```

이 파일을 import하는 곳이 있으면 해당 import도 함께 제거한다. 기존 `/api/recommend/route.ts`에서 참조했을 가능성이 높다.

---

## STEP 6: 클라이언트 코드 수정

### 6-1. 메인 페이지 — API 호출 변경
`src/app/page.tsx` (또는 사진 분석을 트리거하는 컴포넌트)

```typescript
// Before: 2단계 호출
const analyzeRes = await fetch('/api/analyze', { ... });
const { analysis } = await analyzeRes.json();
const recommendRes = await fetch('/api/recommend', { body: JSON.stringify({ analysis }) });
const { tracks } = await recommendRes.json();

// After: 1단계 호출
const res = await fetch('/api/analyze-and-recommend', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ image: base64Image }),
});
const { analysis, tracks } = await res.json();
```

### 6-2. Zustand 스토어 수정
`src/store/useFlipStore.ts`

```typescript
// 추가할 상태
sessionId: string;  // 앱 로드 시 crypto.randomUUID()로 생성

// 추가할 액션
trackEvent: (event: Omit<AnalyticsEvent, 'sessionId' | 'timestamp'>) => void;
```

`trackEvent` 구현:
```typescript
trackEvent: (event) => {
  const { sessionId } = get();
  const fullEvent: AnalyticsEvent = {
    ...event,
    sessionId,
    timestamp: new Date().toISOString(),
  };

  // fire-and-forget: 실패해도 사용자 경험에 영향 없음
  fetch('/api/events', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(fullEvent),
  }).catch(console.error);
};
```

### 6-3. TrackList — 레이어별 섹션 구분
`src/components/TrackList.tsx`

추천 결과를 레이어별로 그룹핑하여 표시한다.

```typescript
const layers = [
  { key: 'anchor', label: '이 분위기의 대표곡', icon: '🎯' },
  { key: 'complement', label: '의외의 조합', icon: '🎨' },
  { key: 'discovery', label: '숨은 보석', icon: '💎' },
] as const;

// 렌더링
{layers.map(({ key, label }) => {
  const layerTracks = tracks.filter(t => t.layer === key);
  if (layerTracks.length === 0) return null;
  return (
    <section key={key}>
      <h3>{label}</h3>
      {layerTracks.map(track => (
        <TrackCard key={track.id} track={track} />
      ))}
    </section>
  );
})}
```

**레이어 라벨은 사용자에게 보이는 UI 텍스트이다.** "anchor", "complement", "discovery"는 내부 키이고, 사용자에게는 "이 분위기의 대표곡", "의외의 조합", "숨은 보석"으로 표시한다.

### 6-4. TrackCard — reason 표시 추가
`src/components/TrackCard.tsx`

기존 TrackCard 레이아웃에 `track.reason` 한 줄을 추가한다.

```
┌─────────────────────────────────┐
│  [앨범커버]  곡 제목            │
│             아티스트명          │
│             "노을빛 한강과..."  │  ← reason (신규)
│  ▶ ━━━━━━━━━━━━━ 0:15/0:30    │
│           [이 곡 선택]          │
└─────────────────────────────────┘
```

### 6-5. 이벤트 트래킹 삽입 위치

모든 이벤트는 `useFlipStore`의 `trackEvent`를 호출한다.

| 이벤트 | 삽입 위치 | 트리거 |
|--------|-----------|--------|
| `track_play` | `AudioPlayer.tsx` → `togglePlay()` 내부, play 시 | 재생 버튼 클릭 |
| `track_play_complete` | `AudioPlayer.tsx` → `<audio>` onEnded 이벤트 | 30초 미리듣기 끝까지 재생 |
| `track_select` | `TrackCard.tsx` → "이 곡 선택" onClick | 곡 선택 버튼 클릭 |
| `card_create` | `ShareCardEditor.tsx` → 카드 생성 완료 시 | 카드 렌더링 완료 |
| `card_share` | `ShareCardEditor.tsx` → `shareToInstagram()` 호출 시 | 공유 버튼 클릭 |
| `card_download` | `ShareCardEditor.tsx` → `downloadCard()` 호출 시 | 다운로드 버튼 클릭 |
| `export_click` | `ExportButtons.tsx` → 각 플랫폼 버튼 onClick | Export 버튼 클릭 |

**이벤트 호출 예시 (AudioPlayer):**
```typescript
const { trackEvent } = useFlipStore();

const togglePlay = () => {
  if (!isPlaying) {
    // 재생 시작
    audioRef.current?.play();
    trackEvent({
      eventType: 'track_play',
      trackId: track.id,
      trackTitle: track.title,
      trackArtist: track.artist,
      layer: track.layer,
      photoMood: analysis?.mood,
      photoEnergy: analysis?.energy,
    });
  }
  // ...
};
```

---

## STEP 7: 통계 수집 백엔드

### 7-1. Supabase 설정

100명 규모 MVP에서 가장 간단한 방법은 **Supabase 무료 티어**이다.

1. https://supabase.com 에서 프로젝트 생성
2. SQL Editor에서 테이블 생성:

```sql
CREATE TABLE analytics_events (
  id BIGSERIAL PRIMARY KEY,
  event_type TEXT NOT NULL,
  track_id INTEGER NOT NULL,
  track_title TEXT NOT NULL,
  track_artist TEXT NOT NULL,
  layer TEXT NOT NULL CHECK (layer IN ('anchor', 'complement', 'discovery')),
  session_id TEXT NOT NULL,
  photo_mood TEXT,
  photo_energy REAL,
  platform TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 분석용 인덱스
CREATE INDEX idx_events_layer ON analytics_events (layer);
CREATE INDEX idx_events_type ON analytics_events (event_type);
CREATE INDEX idx_events_session ON analytics_events (session_id);
CREATE INDEX idx_events_created ON analytics_events (created_at);

-- RLS (Row Level Security) 비활성화: 서버 사이드에서만 호출하므로
ALTER TABLE analytics_events ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Server can insert" ON analytics_events
  FOR INSERT WITH CHECK (true);
CREATE POLICY "Server can select" ON analytics_events
  FOR SELECT USING (true);
```

3. 환경변수 추가 (`.env.local` 및 Vercel):
```
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJhbG...  # service_role key (서버 전용)
```

### 7-2. Supabase 클라이언트
`src/lib/supabase.ts`

```typescript
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_KEY!  // service_role: 서버 사이드 전용
);
```

의존성 설치:
```bash
pnpm add @supabase/supabase-js
```

### 7-3. 이벤트 수집 API Route
`src/app/api/events/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { supabase } from '@/lib/supabase';

export async function POST(req: NextRequest) {
  try {
    const event = await req.json();

    // 최소 검증
    if (!event.eventType || !event.trackId || !event.layer || !event.sessionId) {
      return NextResponse.json({ error: 'Missing required fields' }, { status: 400 });
    }

    // Supabase에 삽입
    const { error } = await supabase
      .from('analytics_events')
      .insert({
        event_type: event.eventType,
        track_id: event.trackId,
        track_title: event.trackTitle,
        track_artist: event.trackArtist,
        layer: event.layer,
        session_id: event.sessionId,
        photo_mood: event.photoMood || null,
        photo_energy: event.photoEnergy || null,
        platform: event.platform || null,
      });

    if (error) {
      console.error('Supabase insert error:', error);
      return NextResponse.json({ error: 'Failed to save event' }, { status: 500 });
    }

    return NextResponse.json({ ok: true });
  } catch (error) {
    console.error('Event logging failed:', error);
    // 통계 수집 실패는 200 반환 — 사용자 경험에 영향 주지 않음
    return NextResponse.json({ ok: false }, { status: 200 });
  }
}
```

**중요: 이벤트 수집 실패 시에도 사용자에게 에러를 보여주지 않는다.** 통계는 best-effort이다.

---

## STEP 8: 분석용 SQL 쿼리 (참고)

Supabase SQL Editor에서 바로 실행할 수 있는 분석 쿼리.

```sql
-- 1. 레이어별 곡 선택 비율
SELECT
  layer,
  COUNT(*) AS total_selects,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 1) AS pct
FROM analytics_events
WHERE event_type = 'track_select'
GROUP BY layer
ORDER BY total_selects DESC;

-- 2. 레이어별 미리듣기 완료율 (끝까지 들은 비율)
SELECT
  layer,
  COUNT(*) FILTER (WHERE event_type = 'track_play') AS plays,
  COUNT(*) FILTER (WHERE event_type = 'track_play_complete') AS completes,
  ROUND(
    COUNT(*) FILTER (WHERE event_type = 'track_play_complete') * 100.0
    / NULLIF(COUNT(*) FILTER (WHERE event_type = 'track_play'), 0), 1
  ) AS completion_rate
FROM analytics_events
WHERE event_type IN ('track_play', 'track_play_complete')
GROUP BY layer;

-- 3. 가장 많이 선택된 곡 TOP 20
SELECT
  track_title,
  track_artist,
  layer,
  COUNT(*) AS select_count
FROM analytics_events
WHERE event_type = 'track_select'
GROUP BY track_title, track_artist, layer
ORDER BY select_count DESC
LIMIT 20;

-- 4. 분위기(mood)별 선호 레이어
SELECT
  photo_mood,
  layer,
  COUNT(*) AS selects
FROM analytics_events
WHERE event_type = 'track_select' AND photo_mood IS NOT NULL
GROUP BY photo_mood, layer
ORDER BY photo_mood, selects DESC;

-- 5. 퍼널 분석: 재생 → 선택 → 카드 생성 → 공유 전환율
SELECT
  event_type,
  COUNT(DISTINCT session_id) AS unique_sessions
FROM analytics_events
WHERE event_type IN ('track_play', 'track_select', 'card_create', 'card_share')
GROUP BY event_type
ORDER BY
  CASE event_type
    WHEN 'track_play' THEN 1
    WHEN 'track_select' THEN 2
    WHEN 'card_create' THEN 3
    WHEN 'card_share' THEN 4
  END;

-- 6. 일별 사용량 추이
SELECT
  DATE(created_at) AS day,
  COUNT(*) AS total_events,
  COUNT(DISTINCT session_id) AS unique_sessions
FROM analytics_events
GROUP BY DATE(created_at)
ORDER BY day DESC;
```

---

## 파일 변경 요약

| 액션 | 파일 |
|------|------|
| **생성** | `src/app/api/analyze-and-recommend/route.ts` |
| **생성** | `src/app/api/events/route.ts` |
| **생성** | `src/lib/supabase.ts` |
| **수정** | `src/lib/openai.ts` — `analyzeAndRecommend()` 함수 추가 |
| **수정** | `src/lib/deezer.ts` — `findTracksOnDeezer()` 함수 추가 |
| **수정** | `src/types/index.ts` — 타입 추가 |
| **수정** | `src/store/useFlipStore.ts` — sessionId, trackEvent 추가 |
| **수정** | `src/components/TrackList.tsx` — 레이어별 섹션 그룹핑 |
| **수정** | `src/components/TrackCard.tsx` — reason 표시, layer 전달 |
| **수정** | `src/components/AudioPlayer.tsx` — 이벤트 트래킹 삽입 |
| **수정** | `src/components/ShareCardEditor.tsx` — 이벤트 트래킹 삽입 |
| **수정** | `src/components/ExportButtons.tsx` — 이벤트 트래킹 삽입 |
| **수정** | `src/app/page.tsx` — API 호출을 통합 엔드포인트로 변경 |
| **수정** | `src/app/api/analyze/route.ts` — deprecated 처리 |
| **수정** | `src/app/api/recommend/route.ts` — deprecated 처리 |
| **수정** | `.env.example` — SUPABASE_URL, SUPABASE_SERVICE_KEY 추가 |
| **삭제** | `src/lib/mood-to-query.ts` |

---

## 수용 기준

### 추천 품질
- [ ] 5장 이상의 서로 다른 사진으로 테스트 시, 모든 결과에 실제 유명 아티스트의 곡이 3곡 이상 포함
- [ ] 로열티 프리/AI 생성 곡이 결과에 0곡
- [ ] 각 레이어(anchor/complement/discovery)에 최소 1곡 이상 매칭
- [ ] Deezer 매칭 실패한 곡이 3곡 이하 (15곡 중)

### 기능 정상 작동
- [ ] 사진 업로드 → 통합 API → 레이어별 추천 결과 표시 전체 플로우 정상
- [ ] 미리듣기 재생 정상 작동
- [ ] 곡 선택 → 공유 카드 생성 정상 작동
- [ ] 기존 `/api/analyze`, `/api/recommend` 호출 시 410 응답

### 통계 수집
- [ ] 미리듣기 재생 시 Supabase에 `track_play` 이벤트 저장 확인
- [ ] 곡 선택 시 `track_select` 이벤트에 `layer` 필드 정상 기록
- [ ] 카드 공유 시 `card_share` 이벤트 정상 기록
- [ ] 이벤트 수집 실패 시에도 사용자 경험에 영향 없음 확인
- [ ] Supabase SQL Editor에서 레이어별 통계 쿼리 정상 실행

### 성능
- [ ] 전체 응답 시간 (사진 → 추천 결과 표시): 8초 이내
- [ ] Deezer 매칭 시 rate limit 초과 없음

---

## Git 명령어

```bash
./.github/scripts/git-task.sh start "MODIFY" "추천 아키텍처 전환 및 통계 수집 추가"

# 커밋 단위
git commit -m "✨ feat: 통합 프롬프트 및 analyzeAndRecommend API 구현 #<이슈번호>"
git commit -m "✨ feat: Deezer 곡명 기반 정확 검색 구현 #<이슈번호>"
git commit -m "🔥 remove: mood-to-query.ts 삭제 #<이슈번호>"
git commit -m "✨ feat: 레이어별 TrackList UI 구현 #<이슈번호>"
git commit -m "✨ feat: Supabase 연동 및 이벤트 수집 API 구현 #<이슈번호>"
git commit -m "✨ feat: 컴포넌트별 이벤트 트래킹 삽입 #<이슈번호>"
git commit -m "⚡️ fix: 기존 analyze/recommend API deprecated 처리 #<이슈번호>"

./.github/scripts/git-task.sh finish "✨ feat: 추천 아키텍처 전환 및 통계 수집 완료"
```
