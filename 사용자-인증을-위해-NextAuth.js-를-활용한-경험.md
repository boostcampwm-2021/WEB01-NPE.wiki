Next.js 에서 사용자 인증을 어떻게 처리할까 고민하다가 NextAuth.js 라는 라이브러리를 발견할 수 있었습니다.

![](https://next-auth.js.org/img/social-media-card.png)

NextAuth.js 는 Next.js 에서 쉽게 인증을 제공하고, CSRF 방지를 위한 토큰을 제공하며, Google 이나 GitHub 등의 oAuth2 를 쉽게 사용할 수 있는 이점이 있습니다. 그래서 좋아보여서 적용했습니다.

```javascript
// app.tsx

import { Provider as SessionProvider } from "next-auth/client";

function MyApp({ Component, pageProps }: AppProps) {
  const sessionOptions = {
    clientMaxAge: 10000,
    keepAlive: 10000,
  };
  return (
    <SessionProvider options={sessionOptions} session={pageProps.session}>
      <Component {...pageProps} />
    </SessionProvider>
  );
}
```

사용할때는 간단하게 `useSession` 을 통해 세션의 사용자 정보를 가져올 수 있습니다.

```javascript
// SomeComponent.tsx

import { useSession } from "next-auth/client";

...

const [session, loading] = useSession();
```

간단하죠? 여기서 끝나면 좋았겠지만...

더 보안적으로 신경써야 하는 부분들이 있었습니다.

## API 서버 인증 문제

기존에는 API 서버로부터 데이터를 가져올 때 단순히 요청만 수행했습니다. 이 프로젝트에서는 GraphQL과 Apollo Client 를 사용하고 있었기 때문에 다음과 같은 쿼리를 사용했습니다.

```javascript
export const getAllTags = async () => {
  const { loading, error, data } = await client.query({
    query: gql`
      query {
        getAllTags {
          id
          name
        }
      }
    `,
  });
  return { loading, error, data };
};
```

태그를 가져오는 코드는 사용자가 로그인을 했던 안했던 상관없이 사용되는 코드입니다. 그래서 위 쿼리를 통해 데이터를 가져오는 것은 큰 문제가 되지 않았습니다. 그런데 아래와 같은 쿼리는 어떨까요?

```javascript
export const postQuestion = async ({
  ...
}: {
  ...
}) => {
  const data = await client.mutate({
    variables: { ... },
    mutation: gql`
      mutation AddNewQuestion(
        ...
      ) {
        ...
      }
    `,
  });
  return data;
};
```

코드가 길어서 좀 생략하긴 했는데, 위 코드는 질문을 작성하는 코드입니다. 제목, 내용, 태그가 들어가면 해당 짊문을 작성하도록 하는 코드입니다. 만약에 로그인하지도 않았는데 위 쿼리를 수행해서 글을 작성하면 어떻게 될까요? 아마 사용자가 없어서 에러가 발생하거나 혹은 작성자가 없는 유령 글이 등록될 것입니다. 코드 하나를 더 보도록 하겠습니다.

```javascript
export const deleteQuestionById = async (questionId: number) => {
  const data = await client.mutate({
    mutation: gql`
    mutation{
      deleteQuestion(questionId: ${questionId})
    }
    `,
  });
  return data;
};
```

이 코드는 질문글을 삭제하기 위한 쿼리입니다. 만약에 이 쿼리를 아무나 실행할 수 있도록 한다면 어떻게 될까요? 그러면 제가 작성한 글이 누군가에 의해서 마구 삭제되는 문제가 있을 것입니다.

처음에는 이를 로그인한 유저 아이디를 함께 보내는 것으로 개선했습니다. 아래와 같이 말이죠.

```javascript
export const deleteQuestionById = async (questionId: number, userId: number) => {
  const data = await client.mutate({
    mutation: gql`
    mutation{
      deleteQuestion(
        questionId: ${questionId}
        userId: ${userId}
      )
    }
    `,
  });
  return data;
};
```

이 방식은 다른 사용자가 쿼리를 수행할 때 userId 정보를 통해서 삭제할지 여부를 판단할 수 있다는 장점이 있었습니다. 그러나 여전히 문제는 존재합니다. 바로 **미지의 해커가 API 서버의 주소를 알아내어 `userID`를 위조해서 쿼리 요청을 보낼 수 있다**는 점입니다.

그래서 `Bearer Token` 을 사용했습니다.

```javascript
headers: {
  authorization: token ? `Bearer ${token}` : "",
},
```

Apollo Client 에서 Api 서버로 요청을 보낼 때 헤더에 사용자 정보를 JWT 로 토큰화한 `Bearer Token` 을 보내도록 구현했습니다. 그리고 서버에서는 이 헤더를 가지고 사용자 인증을 수행하도록 구현했습니다. 이 방식을 통해 API 서버가 좀 더 보안을 만족하도록 구현할 수 있었습니다.
