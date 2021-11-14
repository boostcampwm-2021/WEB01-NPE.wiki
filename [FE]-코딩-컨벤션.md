| ver [2021-11-14] (첫번째 수정) 작성자 조승희

## 목차

1. import

### import 

#### 규칙
1. 외부모듈 내부모듈 구분하기위해 `한 줄 띄우기`
2. 내부모듈은 항상 `alias` 적용하기
3. `components`는 Atom - Molecule - Organisms - Template 순서대로 import하기

#### 순서
```js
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
