| ver [2021-11-14] (첫번째 수정) 작성자 조승희

# 목차
1. [import](#import)
2. [Styled Components](#Styled-Components)
3. [API 변수명](#API-변수명)
4. [Type 변수명](#Type-변수명)

# import

### 규칙

1. 외부모듈 내부모듈 구분하기위해 `한 줄 띄우기`
2. 내부모듈은 항상 `alias` 적용하기
3. `components`는 Atom - Molecule - Organisms - Template 순서대로 import하기
4. import 할 때 순서

```
// 외부모듈
   // react, next
   // 나머지 모듈
// 한줄 분리
// 내부모듈
   // components
   // lib
   // types
   // styled.ts
```

# Styled Components

### 규칙

1. class Name 사용하지 않기
2. HTML Tag **최대한** 직접 사용하지 않기

```jsx
import * as Styled from "./styled.ts"

<Styled.Div> </Styled.Div>
```

# API 변수명

### 규칙

1. `메서드` + `Data명` + `조건` 
2. ex) `getAllTags` ( 조건이 없으면 생략가능) ,`getQuestionById`

# Type 변수명

### 규칙

1. 변수명 뒤에 `Type` 붙이기
- why) 동일한Component 이름과 충돌하는 이슈 (최선인가?)

```jsx
export interface QuestionDetailType {
}
```
### example
```js
import React from "react";
import { GetServerSideProps } from "next";
import { ParsedUrlQuery } from "querystring";
// 외부모듈과 내부모듈을 구분하기위해 한 줄 분리
import { QuestionDetail, AnswerDetail, Header } from "@components/organisms";  // atom - molcules - organisms - template 순서대로 import하기
import { getOneQuestionByID } from "@src/lib";
import { QuestionDetailType, AnswerDetailType } from "@src/types"; 
```
