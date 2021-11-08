ver : 2021-11-08
author : sa02045(조승희)

## 서버사이드 렌더링
![서버사이드 렌더링](!https://wp.apollographql.com/wp-content/uploads/2021/03/Server-side_Rendering_3-1200x480.png)


### 언제?

1. 클라이언트의 요청(request)에 따라 페이지를 `pre-render`할 때.
2. 서버가 요청에 맞게 페이지를 만들기 때문에 Time to first byte (TTFB)가 Static-generate 방식 보다는 느림.

#### `getInitialProps` 보다는 `getServerSideProps`를 사용하자
- Next.JS 공식홈페이지에서 Nest.JS 버전이 9.3이상인경우 `getServerSideProps`를 권장

### 타입스크립트에서는 `GetServerSideProps`

#### 사용법
```typescript
import { GetServerSideProps } from 'next'

export const getServerSideProps: GetServerSideProps = async (context) => {
  // ...
}
```

## 질문 목록 페이지 
ServerSide Renering + useSWR


# useSWR
- 질문글을 주기적으로 가져오기
- 캐싱 



## 참고
[useSWR 무한스크롤구현](https://roy-jung.github.io/201130_swr-graphql-infinite-scroll/)