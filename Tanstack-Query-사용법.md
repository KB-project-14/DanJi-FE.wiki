# 쿼리 키 설정법
TanStack Query에서 `queryKey`는 쉽게 생각하면 **"데이터의 이름표"** 같은 개념!

---

## 1. 쿼리 키(Query Key)가 뭐야?

TanStack Query는 서버에서 가져오는 데이터를 **저장하고 관리**한다.<br/>
이때 데이터가 여러 가지면 헷갈리기 때문에 각 데이터마다 *이름표*인 queryKey를 붙여서 구분하는 것!

**예시**

* **학생 목록 데이터** → `['students']`
* **특정 학생 상세 정보(학생 ID가 5번인 경우)** → `['student', 5]`

이렇게 이름표가 다르면 TanStack Query가 캐시를 따로 관리해줘서 **데이터 꼬임 없이 사용 가능**

---

## 2. 쿼리 키를 만드는 기준

1. **데이터 주제(엔티티)** 중심으로 만들기

   * 예: `users`, `posts`, `comments` 등
2. **필요하면 세부 조건 추가**

   * 예: 특정 ID, 필터 값, 페이지 번호 등
3. **배열 형태로 구조화**

   * TanStack Query는 배열을 쓰는 걸 권장해.
     예: `['posts', postId]`, `['comments', { postId, page: 2 }]`
**⚠️ 이때 키의 순서가 중요!! 아래 쿼리키들은 순서가 다르므로 모두 다르게 본다
```
// An individual todo
useQuery({ queryKey: ['todo', 5], ... })

// An individual todo in a "preview" format
useQuery({ queryKey: ['todo', 5, { preview: true }], ...})

// A list of todos that are "done"
useQuery({ queryKey: ['todos', { type: 'done' }], ... })
```

---

## 4. `QueryKey.ts` 예시

```ts
// QueryKey.ts
export const QUERY_KEYS = {
  // 기본 리스트
  STUDENTS: ['students'] as const,
  POSTS: ['posts'] as const,

  // 세부 항목 (함수로 ID 넘겨주기)
  studentDetail: (id: number) => ['student', id] as const,
  postDetail: (id: number) => ['post', id] as const,

  // 조건 있는 경우
  comments: (postId: number, page: number) =>
    ['comments', { postId, page }] as const,
};
```

---

## 5. 사용 예시

```ts
import { useQuery } from '@tanstack/vue-query'
import { QUERY_KEYS } from './QueryKey'

// 학생 목록 불러오기
const { data: students } = useQuery({
  queryKey: QUERY_KEYS.STUDENTS,
  queryFn: fetchStudents,
})

// 특정 학생 불러오기
const { data: studentDetail } = useQuery({
  queryKey: QUERY_KEYS.studentDetail(5),
  queryFn: () => fetchStudentDetail(5),
})
```

---

## 6. 정리

* **queryKey = 데이터 이름표**
* **배열 형태**로 만들고, **조건(아이디나 페이지)** 있으면 두 번째 요소로 추가
* 한 파일에 모아서 관리하면 유지보수가 편해짐

---
# API 호출에서 사용하는 방법

## 서버 통신 훅에서 tanstack query 사용하는 예시
```vue
// src/queries/students.ts
import { useQuery } from '@tanstack/vue-query';
import { QUERY_KEYS } from './QueryKey';
import { fetchStudents, fetchStudentDetail } from '../api/students';

// 학생 목록 쿼리 훅
export const useStudentsQuery = () =>
  useQuery({
    queryKey: QUERY_KEYS.STUDENTS,
    queryFn: fetchStudents,
  });

// 특정 학생 상세 쿼리 훅
export const useStudentDetailQuery = (id: number) =>
  useQuery({
    queryKey: QUERY_KEYS.studentDetail(id),
    queryFn: () => fetchStudentDetail(id),
    enabled: !!id, // id가 있을 때만 실행
  });
```

## 뷰에서 tanstack query 사용하는 예시
```vue
<script setup lang="ts">
import { useStudentsQuery } from '../queries/students';

const { data: students, isLoading, error } = useStudentsQuery();
</script>

<template>
  <div>
    <h1>학생 목록</h1>
    <div v-if="isLoading">불러오는 중...</div>
    <div v-else-if="error">에러가 발생했어요</div>
    <ul v-else>
      <li v-for="student in students" :key="student.id">
        {{ student.name }}
      </li>
    </ul>
  </div>
</template>
```

