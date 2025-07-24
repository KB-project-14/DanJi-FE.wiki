# 라이브러리 소개
- QR 코드 생성 라이브러리 : qrcode.vue
- QR 코드 스캔 라이브러리 : @zxing/library

# 라이브러리 선정 이유
## qrcode.vue
- Vue 컴포넌트로 제공되어 props만 전달하면 됨
- Vue에 최적화됨
- 반응성(props 변경 시 자동 업데이트)
- 번들 크기 30KB로 다른 라이브러리보다 상대적으로 작다
- 간단한 QR 코드 생성 후 표시가 목적이기 때문에 섬세한 스타일링이나 커스텀 기능은 필요 없음

## @zxing/library
- 정확도가 아주 높다(구글에서 개발한 라이브러리)
- TypeScript 네이티브
- 오프라인에서도 동작한다

# 라이브러리 구조 및 사용법
## qrcode.vue(QR 생성)
### 흐름
1. `value`에 인코딩할 문자열 전달
2. `<VueQr>` 컴포넌트 렌더링(QR 스캔)

### 구조
- Vue 컴포넌트로 제공되며, `<qrcode-vue>` 또는 `VueQr` 형태로 사용

**주요 Props**

| Prop 이름                    | 타입                         | 기본값       | 설명                                                     |
| -------------------------- | -------------------------- | --------- | ------------------------------------------------------ |
| **`value`**                | `string`                   | `''`      | QR 코드로 인코딩할 **필수** 문자열                        |
| **`size`**                 | `number`                   | `100`     | QR 코드의 너비 & 높이(px)                           |
| **`render-as`**            | `'canvas' \| 'svg'`        | `canvas`  | 렌더링 방식: `canvas` 또는 `svg` (SSR에서는 `svg` 추천)  |
| **`margin`**               | `number`                   | `0`       | QR 주변 여백 (quiet zone) 크기(px)                 |
| **`level`**                | `'L' \| 'M' \| 'Q' \| 'H'` | `L`       | 오류 정정 레벨 (높을수록 복원력 증가)                      |
| **`foreground`**           | `string` (색상 코드)           | `#000000` | QR 코드 패턴의 색상                                 |
| **`background`**           | `string` (색상 코드)           | `#ffffff` | QR 코드 배경색                                    |
| **`image-settings`**       | `ImageSettings` 객체         | `{}`      | 중앙 로고 삽입 옵션                    |
| **`gradient`**             | `boolean`                  | `false`   | 그라데이션 적용 여부                                  |
| **`gradient-type`**        | `'linear' \| 'radial'`     | `linear`  | 그라데이션 타입                                     |
| **`gradient-start-color`** | `string`                   | `#000000` | 그라데이션 시작 색상                                  |
| **`gradient-end-color`**   | `string`                   | `#ffffff` | 그라데이션 끝 색상                                   |
| **`class`**                | `string`                   | `''`      | 최상위 QR 코드 요소에 추가할 CSS 클래스                    |



- value: QR 코드에 인코딩할 문자열
- level: 오류 정정 수준 (L, M, Q, H)
- renderAs: svg 또는 canvas 렌더링 방식
- foreground, background: 색상 지정
- imageSettings: 중앙 로고 삽입 옵션
    ```vue
       {
  src: string;   // 로고 이미지 경로
  width: number; // 로고 가로 크기
  height: number;// 로고 세로 크기
  excavate?: boolean; // 로고 부분 QR 코드 배경 비움 여부
  }
  ```

**참고사항**
- props만 설정하면 바로 QR 코드 생성
- Vue 반응형 데이터와 연동 시 실시간 업데이트

### 사용법
```vue
<script setup lang="ts">
import VueQr from 'qrcode.vue'

const value = 'https://example.com'
</script>

<template>
  <VueQr
    :value="value"
    :level="'M'"
    :render-as="'svg'"
    :foreground="'#000000'"
    :background="'#ffffff'"
    :image-settings="{
      src: '/logo.png',
      width: 30,
      height: 30,
      excavate: true
    }"
  />
</template>

```

## @zxing/library(QR 스캔)
### 흐름
1. `BrowserMultiFormatReader` 생성
2. `listVideoInputDevices()`로 카메라 탐색
3. `decodeFromVideoDevice()`로 스캔 시작
4. 스캔 결과 처리 후 `reset()`으로 종료

### 구조
- BrowserMultiFormatReader: 카메라 장치에서 실시간 스캔
- Result: 디코딩된 QR 코드 데이터 반환 객체

**주요 메서드 & 파라미터**
- `listVideoInputDevices()`: 사용 가능한 카메라 목록 조회
    - 반환값: MediaDeviceInfo[] (deviceId, label 포함)
- `decodeFromVideoDevice(deviceId, videoElement, callback)`: 실시간 스캔 시작
    - 특정 카메라(deviceId)로 스캔 시작
    - 파라미터
        - deviceId: 카메라 장치 ID (없으면 기본값 null)
        - videoElement: <video> DOM 요소
        - callback(result):
                - result: 성공 시 Result 객체
                - 실패 시 undefined
- `reset()`: 스캔 중지 및 리소스 해제

- **Result 객체**
    - `result.getText()` → 스캔된 문자열
    - `result.getBarcodeFormat()` → 바코드 포맷 (예: `QR_CODE`)

**참고사항**
- HTTPS 환경에서만 카메라 접근 가능
- 모바일에서는 후면 카메라 선택 로직 필수

### 사용법
```vue
<script setup lang="ts">
import { ref, onBeforeUnmount } from 'vue'
import { BrowserMultiFormatReader, Result } from '@zxing/library'

const videoRef = ref<HTMLVideoElement | null>(null)
let codeReader: BrowserMultiFormatReader | null = null

// 스캔 시작
const startScan = async () => {
  codeReader = new BrowserMultiFormatReader()

  const devices = await codeReader.listVideoInputDevices()
  const backCamera = devices.find(d => 
    /back|rear|environment/i.test(d.label)
  ) || devices[0]

  codeReader.decodeFromVideoDevice(
    backCamera.deviceId,
    videoRef.value,
    (result: Result | undefined) => {
      if (result) {
        alert(`스캔 성공: ${result.getText()}`)
        stopScan()
      }
    }
  )
}

// 스캔 중지
const stopScan = () => {
  codeReader?.reset()
}

onBeforeUnmount(() => {
  stopScan()
})
</script>

<template>
  <video ref="videoRef" class="w-full h-full object-cover" autoplay></video>
</template>
```