## 개요

`vueuse`는 **Vue 3 Composition API**를 위한 공식 유틸리티 라이브러리입니다.
[👉 공식 문서 바로가기](https://vueuse.org/guidelines.html)

### 기본 정보
- Vue 공식 팀 지원 라이브러리
- 200+ 개의 Composable 함수 제공
- TypeScript 완벽 지원
- Tree-shaking 최적화

## 선정 이유

### ✅ 기술적 장점
- Vue 3 Composition API 최적화
- 크로스 브라우저 호환성 보장
- 메모리 누수 방지 자동 처리
- 검증된 구현체로 안정성 확보

### ✅ 개발 효율성
- 복잡한 DOM 조작 로직 추상화
- 일관된 API 패턴 제공
- TypeScript 지원으로 개발 안정성 향상
- Tree-shaking으로 번들 크기 최적화

### ✅ 유지보수성
- 공식 라이브러리로 지속적인 업데이트
- 활발한 커뮤니티 지원
- 200+ 유틸리티로 확장 가능성


## 주요 기능 카테고리

### 브라우저 API
- `useGeolocation` - GPS 위치 정보
- `useLocalStorage` - 로컬 스토리지 관리
- `useClipboard` - 클립보드 조작
- `usePermission` - 브라우저 권한 관리

### DOM 조작
- `useScrollLock` - 스크롤 잠금 ✅ (현재 사용 중)
- `useElementSize` - 요소 크기 감지
- `useIntersectionObserver` - 화면 진입 감지
- `useResizeObserver` - 크기 변화 감지

### 반응형 상태
- `useToggle` - Boolean 토글
- `useCounter` - 카운터 관리
- `useDebounce` - 디바운스 처리
- `useThrottle` - 스로틀 처리

### 네트워크
- `useFetch` - HTTP 요청
- `useEventSource` - Server-Sent Events
- `useWebSocket` - WebSocket 연결


## 활용 예시

### 1. `useGeolocation` - 위치 정보 받기

```ts
import { useGeolocation } from '@vueuse/core'

const { coords, locatedAt, error, resume, pause } = useGeolocation()
```

👉 현재의 `getUserLocation()` 함수 대체 가능

---

### 2. `useLocalStorage` - 사용자 설정 저장

```ts
import { useLocalStorage } from '@vueuse/core'

const selectedFilter = useLocalStorage('map-filter', '전체')
const selectedRegion = useLocalStorage('map-region', '강원도')
```

---

### 3. `useDebounce` - 검색 기능 최적화

```ts
import { useDebounce } from '@vueuse/core'

const searchTerm = ref('')
const debouncedSearch = useDebounce(searchTerm, 500)
```

🕒 검색어 입력 시 500ms 지연 후 실행

---

### 4. `useElementSize` - 반응형 처리

```ts
import { useElementSize } from '@vueuse/core'

const mapContainer = ref()
const { width, height } = useElementSize(mapContainer)
```

🧩 지도 컨테이너 크기 변화 감지

