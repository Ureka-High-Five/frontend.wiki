# HLS를 활용한 쇼츠 영상 스트리밍 구현 및 사용자 맞춤 최적화

## 목차
1. [쇼츠 스트리밍 도입 배경](#1-쇼츠-스트리밍-도입-배경)  
2. [ABR과 HLS 이해](#2-abr과-hls-이해)  
3. [HLS.js 선택과 구현](#3-hlsjs-선택과-구현)  
4. [네트워크 레벨 분석](#4-네트워크-레벨-분석)  
5. [기존 ABR의 한계점](#5-기존-abr의-한계점)  
6. [사용자 행동 기반 최적화](#6-사용자-행동-기반-최적화)  
7. [구현 결과 및 성과](#7-구현-결과-및-성과)

---

## 1. 쇼츠 스트리밍 도입 배경

### 프로젝트 배경
부트캠프 과정에서 'OTT 추천 모바일 웹: 리드미'라는 프로젝트를 진행하면서 Netflix의 'Hot & New' 탭에서 영감을 얻었습니다. 곧 출시될 콘텐츠의 예고편을 쇼츠 형태로 스와이프하며 볼 수 있는 기능에서 착안하여, 사용자의 다양한 행동 데이터(좋아요, 시청 시간, 스킵 패턴 등)를 실시간으로 수집하고 개인화된 추천 로직에 반영하는 시스템을 구상했습니다.

### 기술적 도전 과제
모바일 환경에서 가장 큰 제약사항은 불안정한 네트워크 상태였습니다. 사용자가 WiFi에서 4G로, 다시 3G로 네트워크가 변화하는 상황에서도 끊김 없는 영상 재생을 보장해야 했습니다.

특히 쇼츠 환경은 기존의 영상 시청 패턴과 완전히 달랐습니다:
- 하나의 긴 영상을 끝까지 시청하는 것이 아닌 짧은 시간 내 빠른 전환
- 영상의 초기 로딩 시간이 사용자 경험에 치명적 영향
- 기존 MP4 파일 전체 다운로드 방식의 한계

이러한 요구사항을 충족하기 위해 **적응형 비트레이트 스트리밍(Adaptive Bitrate Streaming, ABR)** 기술을 도입하기로 결정했습니다.

---

## 2. ABR과 HLS 이해

### ABR의 기본 동작 원리
적응형 비트레이트 스트리밍은 사용자의 네트워크 대역폭과 CPU 사용률을 실시간으로 감지하고, 이에 따라 스트림의 품질을 동적으로 조정하는 기술입니다.

**ABR 작동 과정:**
1. 클라이언트가 서버로부터 이용 가능한 스트림 세그먼트와 각각의 비트레이트 정보를 기술한 매니페스트 파일 다운로드
2. 가장 낮은 비트레이트의 세그먼트부터 요청하여 안정적인 재생 보장
3. 네트워크 상황 개선 시 점진적으로 더 높은 품질의 세그먼트 요청
4. 네트워크 악화 감지 시 즉시 더 낮은 비트레이트의 세그먼트로 전환

### HLS의 구조
HLS(HTTP Live Streaming)는 ABR을 구현하는 대표적인 프로토콜로, 전체 스트림을 작은 HTTP 기반 파일들로 분할하여 개별적으로 다운로드하는 방식입니다.

**HLS 주요 특징:**
- 확장된 M3U 플레이리스트 형태(`.m3u8`)로 스트림 정보 전달
- 기존 HTTP 인프라 활용 가능
- 이론적으로 무한한 길이의 스트림도 작은 청크 단위로 처리 가능

---

## 3. HLS.js 선택과 구현

### 브라우저별 HLS 지원 현황
| 브라우저/방식 | 구현 복잡도 | 브라우저 호환성 | ABR 지원 | 커스터마이징 | 특징 |
|---|---|---|---|---|---|
| `<video>` + `.m3u8` | 매우 쉬움 | Safari 전용 | Safari에서만 | 제한적 | 네이티브 지원, 다른 브라우저 미지원 |
| **HLS.js** | **보통** | **거의 모든 브라우저** | **완벽 지원** | **JS로 세밀한 제어** | **가장 널리 사용되는 선택지** |
| react-player | 매우 쉬움 | 우수 (HLS.js 내장) | 지원 | props 수준만 | 빠른 구현, 세부 제어 어려움 |
| video.js | 보통 | 우수 | 지원 | UI/플러그인 풍부 | 오래된 생태계, 안정적 |
| Shaka Player | 복잡 | 좋음 | DASH/HLS 모두 | 고급 기능 많음 | Google 제작, 엔터프라이즈급 |

### HLS.js 선택 이유
1. **ABR 알고리즘 커스터마이징 가능성**: 사용자의 시청 행동 기반 화질 조정 구현 가능
2. **최적화된 번들 크기**: 쇼츠 환경에서 중요한 초기 로딩 속도 확보
3. **React 환경과의 원활한 통합**: video DOM 요소와 JavaScript 레벨에서 직접 제어

### 핵심 구현 코드

#### useHlsMedia 훅

```tsx
import { useEffect } from "react";
import Hls from "hls.js";
import useUserBehaviorStore from "@/stores/useUserBehaviorStore";
import { classifyUser } from "@/utils/classifyUser";
import { emitVideoEvent, type VideoEventType } from "./videoEventBus";

// 이벤트 타입 상수
const EVENT_TYPES: VideoEventType[] = [
  "play",
  "pause",
  "seeking",
  "seeked",
  "loadedmetadata",
  "timeupdate",
];

// 이벤트 리스너 추가
function addEventListeners(videoElement: HTMLVideoElement) {
  const handlers: Record<VideoEventType, (e: Event) => void> =
    EVENT_TYPES.reduce(
      (acc, type) => {
        acc[type] = (e: Event) => emitVideoEvent(type, e);
        return acc;
      },
      {} as Record<VideoEventType, (e: Event) => void>
    );

  EVENT_TYPES.forEach((type) => {
    videoElement.addEventListener(type, handlers[type]);
  });

  return handlers;
}

// 이벤트 리스너 제거
function removeEventListeners(
  video: HTMLVideoElement,
  eventHandlers: Record<VideoEventType, (e: Event) => void>
) {
  EVENT_TYPES.forEach((type) => {
    video.removeEventListener(type, eventHandlers[type]);
  });
}

// HLS 설정 생성
function createHlsConfig(userType: "swiper" | "settler") {
  if (userType === "swiper") {
    return {
      // 스와이퍼: 빠른 시작, 메모리 절약
      maxBufferLength: 10, // 10초만 미리 버퍼링
      maxBufferSize: 20000000, // 20MB 제한
      fragLoadingTimeOut: 10000, // 10초 로딩 타임아웃
      backBufferLength: 30, // 뒤쪽 30초 보관
      startLevel: 0, // 낮은 해상도부터 시작
      abrEwmaDefaultEstimate: 500000, // 초기 대역폭 500kbps
      maxStartBufferLength: 2, // 시작 버퍼링 2초
    };
  }

  return {
    // 정착자: 안정적 재생, 끊김 방지
    maxBufferLength: 30, // 30초 미리 버퍼링
    maxBufferSize: 60000000, // 60MB 허용
    fragLoadingTimeOut: 20000, // 20초 로딩 타임아웃
    backBufferLength: 90, // 뒤쪽 90초 보관
    startLevel: 0, // 낮은 해상도부터 시작
    abrEwmaDefaultEstimate: 800000, // 초기 대역폭 800kbps
    maxStartBufferLength: 3, // 시작 버퍼링 3초
  };
}

// 비디오 정리
function cleanupVideo(video: HTMLVideoElement) {
  if (video.src) {
    // eslint-disable-next-line no-param-reassign
    video.src = "";
  }
}

// 네이티브 HLS 설정
function setupNativeHls(video: HTMLVideoElement, videoUrl: string) {
  // eslint-disable-next-line no-param-reassign
  video.src = videoUrl;

  return addEventListeners(video);
}

// Hls.js 설정
function setupHlsJs(
  video: HTMLVideoElement,
  videoUrl: string,
  userType: "swiper" | "settler"
) {
  if (!Hls.isSupported()) {
    return { hls: null, eventHandlers: null };
  }

  const hlsConfig = createHlsConfig(userType);
  const hls = new Hls(hlsConfig);

  hls.loadSource(videoUrl);
  hls.attachMedia(video);

  const eventHandlers = addEventListeners(video);

  return { hls, eventHandlers };
}

export function useHlsMedia(
  videoRef: React.RefObject<HTMLVideoElement | null>,
  videoUrl: string,
  isActive: boolean = false
) {
  const { userBehavior } = useUserBehaviorStore();

  useEffect(() => {
    const video = videoRef.current;
    if (!video) return undefined;

    // 비활성화된 경우 정리
    if (!isActive) {
      cleanupVideo(video);
      return undefined;
    }

    const isHLS = videoUrl.endsWith(".m3u8");
    const userType = classifyUser(userBehavior.avgWatchTime);

    let eventHandlers: Record<VideoEventType, (e: Event) => void> | null = null;
    let hls: Hls | null = null;

    // 네이티브 HLS 사용 가능한 경우
    if (!isHLS || video.canPlayType("application/vnd.apple.mpegurl")) {
      eventHandlers = setupNativeHls(video, videoUrl);
    } else {
      // Hls.js 사용
      const result = setupHlsJs(video, videoUrl, userType);
      hls = result.hls;
      eventHandlers = result.eventHandlers;
    }

    // Cleanup 함수
    return () => {
      if (eventHandlers) {
        removeEventListeners(video, eventHandlers);
      }
      if (hls) {
        hls.destroy();
      }
    };
  }, [videoUrl, videoRef, isActive, userBehavior]);
}
```

**구현 핵심 포인트:**
- **기본 구조**: URL 확장자로 HLS 포맷 판단, Safari는 네이티브 지원 활용
- **사용자 분류**: zustand 스토어를 통한 사용자 행동 데이터 추적
- **이벤트 시스템**: 비디오 이벤트를 중앙화된 이벤트 버스로 관리
- **메모리 관리**: 컴포넌트 언마운트 시 HLS 인스턴스 및 이벤트 리스너 정리
- **성능 최적화**: 비활성 상태일 때 리소스 해제로 메모리 효율성 확보


## 4. 네트워크 레벨 분석

### HLS 스트리밍 전체 과정

#### 1단계: 숏폼 정보 API 요청
```json
{
    "code": 20000,
    "content": {
        "shortsId": 23,
        "shortsUrl": "https://dev-leadme.s3.ap-northeast-2.amazonaws.com/shorts_segment/575265_shorts/575265_shorts.m3u8",
        "contentId": 469,
        "contentTitle": "미션 임파서블: 파이널 레코닝",
        "liked": false,
        "videoType": "SHORTS"
    },
    "message": "요청이 정상 처리되었습니다."
}
```

#### 2단계: 마스터 플레이리스트 요청
```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-INDEPENDENT-SEGMENTS
#EXT-X-STREAM-INF:BANDWIDTH=6087744,AVERAGE-BANDWIDTH=5042977,CODECS="avc1.640028",RESOLUTION=1920x1080,FRAME-RATE=23.976
575265_shorts_1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3902361,AVERAGE-BANDWIDTH=3035613,CODECS="avc1.64001f",RESOLUTION=1280x720,FRAME-RATE=23.976
575265_shorts_720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1903288,AVERAGE-BANDWIDTH=1529242,CODECS="avc1.64001e",RESOLUTION=854x480,FRAME-RATE=23.976
575265_shorts_480p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1050245,AVERAGE-BANDWIDTH=826381,CODECS="avc1.64001e",RESOLUTION=640x360,FRAME-RATE=23.976
575265_shorts_360p.m3u8
```

**주요 태그 해석:**
- `#EXT-X-INDEPENDENT-SEGMENTS`: 각 세그먼트가 독립적으로 디코딩 가능하여 부드러운 화질 전환 지원
- `BANDWIDTH`: 스트림의 최대 예상 대역폭
- `AVERAGE-BANDWIDTH`: ABR 알고리즘이 화질 선택 시 주로 참조하는 실제 평균 대역폭

#### 3단계: 미디어 플레이리스트 요청
```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:5
#EXT-X-MEDIA-SEQUENCE:1
#EXT-X-PLAYLIST-TYPE:VOD
#EXTINF:4,
575265_shorts_1080p_00001.ts
#EXTINF:4,
575265_shorts_1080p_00002.ts
#EXTINF:4,
575265_shorts_1080p_00003.ts
...
#EXT-X-ENDLIST
```

#### 4단계: 비디오 세그먼트 다운로드
각 세그먼트 파일(`.ts`)을 순차적으로 요청하여 재생. 일반적으로 2-10초 길이로 분할되어 네트워크 지연 최소화 및 빠른 화질 전환 가능.

### HLS.js 내부 동작 메커니즘
HLS.js는 다음과 같은 파이프라인으로 동작합니다:
1. **Loader**: HLS 서버에서 스트림 데이터를 세그먼트 단위로 로드
2. **Demuxer**: 받은 세그먼트를 오디오/비디오 스트림으로 분리
3. **Remuxer**: MSE가 실행할 수 있는 MP4 포맷으로 변환
4. **MSE Buffer**: 변환된 데이터를 브라우저 버퍼에 저장
5. **Video Element**: 최종적으로 video 태그에서 렌더링

이 전체 파이프라인은 브라우저의 Web Worker를 통해 비동기적으로 실행됩니다.

---

## 5. 기존 ABR의 한계점

### 쇼츠 환경의 특수성
일반적인 영화나 드라마와 달리 쇼츠는 **탐색적 소비 패턴**을 보입니다. 대부분의 사용자는 몇 초만 보고 다음 영상으로 빠르게 넘어가는데, 이는 기존 ABR 알고리즘이 가정하는 "사용자가 영상을 지속적으로 시청한다"는 전제와 충돌합니다.

### HLS.js ABR의 한계점

#### 1. 사용자 행동 반영 부족
기존 ABR은 순수하게 기술적 지표(네트워크 대역폭, 버퍼 레벨, 드롭된 프레임 수)에만 의존합니다. 하지만 실제 사용자의 시청 패턴은 이러한 지표만으로는 예측할 수 없습니다.

**문제 상황 예시:**
```
네트워크 상태: 좋음 (10Mbps)
ABR 선택: 1080p (6Mbps)
세그먼트 길이: 4초

Timeline:
0s: 1080p 세그먼트 #1 다운로드 시작
1s: 세그먼트 #1 완료, #2 다운로드 시작  
2s: 세그먼트 #2 완료, #3 다운로드 시작
3s: 사용자 스와이프 → 영상 종료

결과: 12초분의 고화질 데이터 다운로드, 실제 시청 3초
```

#### 2. 초반 로딩 최적화의 한계
ABR은 보통 낮은 화질로 시작해 점진적으로 화질을 올리는 구조입니다. 하지만 쇼츠 환경에서는 초기 1~2초가 사용자의 관심을 끄는 핵심 구간이므로, 이 구간에서의 지연은 즉각적인 이탈로 이어집니다.

---

## 6. 사용자 행동 기반 최적화

### 기존 시스템의 한계점들

#### HLS.js의 일관된 접근법
기존 HLS.js는 모든 사용자에게 동일한 ABR 전략을 적용했습니다. 네트워크 상황만을 고려해서 화질을 조정하는 방식으로, 쇼츠 플랫폼의 특수성을 고려하지 못했습니다.

#### 리소스 낭비 문제
짧게 보고 넘어가는 사용자들도 처음부터 많은 양의 버퍼를 로드하면서 불필요한 대역폭을 소모했습니다. 5초도 안 보고 넘어갈 영상에 30초치 고화질 데이터를 미리 받는 것은 명백한 낭비였습니다.

### 해결 과정: 단계별 구현

#### 1단계: 사용자 분류 시스템 구축
```tsx
// 사용자 분류 함수
export function classifyUser(watchTime: number): "swiper" | "settler" {
  return watchTime < 5 ? "swiper" : "settler";
}

// 사용자 행동 스토어 (zustand)
interface UserBehaviorData {
  avgWatchTime: number;
}
```

5초를 기준점으로 설정했습니다:
- **Settler(정착형)**: 평균 시청시간 5초 이상
- **Swiper(스와이프형)**: 평균 시청시간 5초 미만

#### 2단계: 시청시간 추적 및 가중 평균 계산
```tsx
const weightedSum = recentWatchTimes.reduce((sum, time, index) => {
  const weight = index + 1; // 최근일수록 높은 가중치 (1, 2, 3, 4, 5)
  return sum + time * weight;
}, 0);
```

최근 5개의 시청 기록을 기준으로 가중 평균을 계산했습니다. 가장 최근 기록에 5배, 그 이전 기록에 4배 식으로 가중치를 적용해서 사용자의 행동 변화에 민감하게 반응할 수 있도록 했습니다.

#### 3단계: 사용자 유형별 HLS 설정 최적화
```tsx
function createHlsConfig(userType: "swiper" | "settler") {
  if (userType === "swiper") {
    return {
      // 스와이퍼: 빠른 시작, 메모리 절약
      maxBufferLength: 10, // 10초만 미리 버퍼링
      maxBufferSize: 20000000, // 20MB 제한
      fragLoadingTimeOut: 10000, // 10초 로딩 타임아웃
      backBufferLength: 30, // 뒤쪽 30초 보관
      startLevel: 0, // 낮은 해상도부터 시작
      abrEwmaDefaultEstimate: 500000, // 초기 대역폭 500kbps
      maxStartBufferLength: 2, // 시작 버퍼링 2초
    };
  }
  return {
    // 정착자: 안정적 재생, 끊김 방지
    maxBufferLength: 30, // 30초 미리 버퍼링
    maxBufferSize: 60000000, // 60MB 허용
    fragLoadingTimeOut: 20000, // 20초 로딩 타임아웃
    backBufferLength: 90, // 뒤쪽 90초 보관
    startLevel: 0, // 낮은 해상도부터 시작
    abrEwmaDefaultEstimate: 800000, // 초기 대역폭 800kbps
    maxStartBufferLength: 3, // 시작 버퍼링 3초
  };
}
```

**Swiper 사용자 최적화:**
- 최소한의 버퍼링으로 빠른 시작
- 메모리 사용량 제한으로 리소스 절약
- 짧은 타임아웃으로 빠른 피드백

**Settler 사용자 최적화:**
- 충분한 버퍼링으로 끊김 방지
- 넉넉한 메모리 허용으로 안정성 확보
- 긴 타임아웃으로 네트워크 변동 대응

---

## 7. 구현 결과 및 성과

### 성능 개선 효과

#### 대역폭 절약
Swiper 사용자들의 불필요한 고화질 로딩을 방지해서 전체적인 대역폭 사용량을 줄일 수 있었습니다.

#### 적응형 전환 유지
기존의 네트워크 기반 자동 화질 조정 기능은 그대로 유지하면서, 초기 설정만 개인화했습니다.

### 사용자 경험 향상

#### 개인화된 경험
각 사용자의 행동 패턴에 맞는 최적화된 스트리밍 환경을 제공할 수 있게 되었습니다.

#### 빠른 적응성
가중 평균을 통해 사용자의 행동 변화에 빠르게 반응하는 시스템을 구축했습니다.

### 기술적 성과

#### 하이브리드 ABR
사용자 기반 초기 설정과 네트워크 기반 자동 조정을 결합한 하이브리드 방식을 구현했습니다.

#### 실시간 분류
사용자 행동이 변화할 때마다 실시간으로 유형을 재분류하는 시스템을 만들었습니다.

---

## 마치며

이번 HLS 기반 쇼츠 스트리밍 구현을 통해 단순한 기술적 최적화를 넘어서 사용자 중심의 개인화 서비스를 만들 수 있었습니다. 특히 쇼츠라는 특수한 환경에서 사용자 행동 데이터를 활용한 맞춤형 최적화의 가능성을 확인할 수 있었습니다.

### 주요 성과
- **적응형 비트레이트 스트리밍** 기반의 안정적인 쇼츠 재생 환경 구축
- **사용자 행동 분석**을 통한 개인화된 스트리밍 최적화 구현
- **하이브리드 ABR 시스템**으로 기술적 지표와 사용자 패턴의 조화
- **실시간 사용자 분류**를 통한 동적 최적화 전략 적용

### 향후 개선 방향
- 더 세밀한 사용자 분류 체계 구축
- 시간대별, 디바이스별 최적화 전략 개발
- 실제 사용자 피드백과 성능 지표를 바탕으로 한 지속적인 개선
- 머신러닝을 활용한 사용자 행동 예측 모델 도입

이러한 경험을 통해 단순한 기능 구현을 넘어서 사용자의 실제 요구사항을 반영한 기술적 해결책을 제시할 수 있었으며, 향후 더 발전된 개인화 서비스 개발의 기반을 마련했습니다.
