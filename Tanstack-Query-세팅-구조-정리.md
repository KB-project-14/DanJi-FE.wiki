# 관련 폴더, 파일
## src/main.ts

```ts
app.use(VueQueryPlugin, {
  queryClient,
  enableDevtoolsV6Plugin: true, // Vue DevTools 지원
})
```

Vue에서 tanstack query를 사용하기 위해 필요한 설정들을 추가했습니다.

## src/types
    - 각 뷰에서 필요한 타입들을 정의한 곳입니다.
    - API 통신 과정에서 필요한 Request, Response 타입들도 여기에 정의해주시면 됩니다-!
    - 예시

        ```ts
            export interface RoomInfoType {
              gifterNumber: number;
              gifteeName: string;
              invitationCode: string;
              tournamentStartDate: Date;
              roomMyGiftDtoList: MyGiftsType[];
              roomFriendsGiftDtoList: friendGiftDtoType[];
              hotProductGiftDtoList: HotGiftsType[];
            }

              export interface roomInfoResponseDtoType {
                gifteeName: string;
                tournamentStartDate: Date;
              }
        ```

## src/api/api.ts
    - api 통신에 필요한 공통 함수들을 적어놓았습니다!
    - 각자 `.env`에 아래 내용을 넣어서 작업하시면 됩니다(아직은 로컬로 설정해서 작업하다가 나중에 배포 주소 넣어주면 될 것 같습니다)

        ```
           VITE_APP_BASE_URL=http://localhost:5173/

        ```
    - 현재 axios를 활용한 get, post, put, patch, del(delete) 공용 함수를 넣어놨습니다! 서버 관련 코드 작성하실 때 여기에서 불러와서 간단하게 아래처럼만 쓰시면 돼요
        아래는 리액트 예제이기 때문에 구조만 참고하시면 됩니다-!
        ```ts
        interface MyGiftResponse extends Response {
          data: MyGiftsType;
        }

        export const MY_GIFT_QUERY_KEY: string[] = ['myGiftData'];

        export const getMyGift = async (roomId: number): Promise<MyGiftResponse> => {
          return get(`/gift/my/${roomId}`); // 이렇게 get만 하시면 됩니다!
        };

        export const useGetMyGift = ({ roomId }: { roomId: number }) => {
          const { data, isLoading, isError } = useSuspenseQuery({
            queryKey: [MY_GIFT_QUERY_KEY[0], roomId],
            queryFn: () => getMyGift(roomId),
          });

          return { data, isLoading, isError };
        };

        export default useGetMyGift;

        ```

## src/api/queryClient.ts
    - TanStack Query의 전역 설정을 담당하는 파일입니다. 모든 API 요청의 캐싱, 에러 처리, 재시도 로직 등을 중앙에서 관리합니다.
### 1. ApiError 클래스
```typescript
export class ApiError extends Error {
  constructor(
    public code: string,
    message: string,
    public details?: Array<{ field: string; message: string }>
  ) {
    super(message)
    this.name = 'ApiError'
  }
}
```

**용도**: API 에러를 구조화된 형태로 관리
- `code`: 에러 코드 (예: 'WALLET_NOT_FOUND', 'UNAUTHORIZED')
- `message`: 사용자에게 보여줄 메시지
- `details`: 폼 검증 에러 등 상세 정보

### 2. 전역 에러 처리
모든 API 에러를 자동으로 처리합니다:
- `UNAUTHORIZED` → 자동 로그인 페이지 이동
- 네트워크 에러 → "네트워크 연결 확인" 메시지
- API 응답 에러 → 서버 메시지 표시

### 3. 캐싱 설정
```typescript
staleTime: 5 * 60 * 1000,  // 5분
gcTime: 10 * 60 * 1000,    // 10분
```

- **staleTime**: 데이터가 "신선한" 상태로 유지되는 시간 (5분 동안 서버 요청 안함)
- **gcTime**: 캐시에서 데이터를 완전히 삭제하는 시간 (10분 후 메모리에서 제거)

### 4. 재시도 로직
```typescript
retry: (failureCount, error) => {
  if (error instanceof ApiError) return false  // API 에러는 재시도 안함
  return failureCount < 3                      // 네트워크 에러는 3번까지
}
```

### **🎯 자동 처리되는 기능들**

#### **에러 처리**
- **토큰 만료** → 자동 로그인 페이지 이동
- **네트워크 에러** → 자동 재시도 (3번) 후 에러 메시지
- **API 에러** → 서버 메시지 토스트 표시

#### **캐싱**
- **5분 동안** 같은 데이터 요청 시 서버 요청 없이 캐시 사용
- **10분 후** 메모리에서 완전 삭제

#### **성공 토스트**
```typescript
// meta에 successMessage 추가하면 자동 표시
const mutation = useMutation({
  mutationFn: api.createData,
  meta: {
    successMessage: '생성이 완료되었습니다!'
  }
})
```

---

# **💡 팀 협업 가이드**

## **✅ 해야 할 것**
1. **Query Key는 배열로 작성**
   ```typescript
   queryKey: ['wallets', userId] // ✅ 좋음
   queryKey: 'wallets'          // ❌ 나쁨
   ```

2. **Composable 패턴 사용**
   ```typescript
   // ✅ composables/useWallet.ts
   export function useWallets() {
     return useQuery({...})
   }
   ```

3. **성공 메시지는 meta 활용**
   ```typescript
   meta: { successMessage: '저장되었습니다!' }
   ```

#### **❌ 하지 않아도 되는 것**
1. **개별 에러 처리** → 자동으로 처리됨
2. **Loading state 관리** → useQuery에서 제공
3. **재시도 로직** → 자동으로 처리됨

---

### **🔧 설정 커스터마이징**

특별한 요구사항이 있는 경우:

```typescript
// 특정 Query만 다른 설정 사용
const { data } = useQuery({
  queryKey: ['sensitive-data'],
  queryFn: api.getSensitiveData,
  staleTime: 0,           // 항상 새로 요청
  refetchOnWindowFocus: true  // 윈도우 포커스 시 새로고침
})

// 에러 토스트 안 보이게 하기
const mutation = useMutation({
  mutationFn: api.backgroundTask,
  meta: {
    silentError: true  // 에러 발생해도 토스트 안 보임
  }
})
```

---

### **🐛 디버깅**

#### **Vue DevTools 활용**
- `enableDevtoolsV6Plugin: true` 설정으로 Vue DevTools에서 Query 상태 확인 가능

#### **콘솔 로그**
- 모든 Query/Mutation 에러는 콘솔에 자동 로깅됨
- Query Key와 에러 정보 포함

---

### **📝 참고 자료**
- [[TanStack Query 공식 문서](https://tanstack.com/query/latest)](https://tanstack.com/query/latest)
- [[Vue Query 가이드](https://tanstack.com/query/latest/docs/vue/overview)](https://tanstack.com/query/latest/docs/vue/overview)