# Next.js를 사용하면서 겪게된 문제

## 1. Next.js를 도입한 이유

> Next.js를 통해 서버사이드 렌더링을 통해 SEO, 빠른 초기 렌더링이라는 이점을 가질 수 있었습니다.
> 
- SEO 최적화 : 서버사이드 렌더링을 통해 SEO를 향상 시킬 수 있습니다. 사용자들이 검색 엔진을 통해 들어올 것을 생각하여 SEO에서 장점이 있는 Next.js를 사용하였습니다.
- 빠른 초기 렌더링: 사용자는 보통 검색엔진을 통해 들어와서 자기가 원하는 질문글만 볼 것이라고 생각했습니다. 그렇기 때문에 해당 글을 빠르게 렌더링 할 수 있는 장점은 저희 프로젝트에 필요한 장점이었습니다.

## 2. 해당 npm 모듈은 서버사이드 렌더링을 지원하지 않습니다...

### 2-1. 문제 상황

- 질문 작성 페이지에 필요한 마크다운 에디터를 외부 라이브러리를 통해 구현할려 했습니다.

![Untitled](https://user-images.githubusercontent.com/49035066/143845866-d3ff1fcf-4348-49cf-9932-b99ff1b255f3.png)


window is not defined: npm 모듈에서 window를 사용하고 있었습니다.

- 해당 라이브러리는 브라우저의 window 객체를 사용하지만 서버사이드는 브라우저가 아니기 때문에 window 객체가 없어서 생기는 문제였습니다.

### 2-2. 문제 해결(Dynamic import)

> 해당 라이브러리만 클라이언트 사이드 렌더링으로 바꿀 수 없을까?
> 
- Dynamic Import : 모듈을 빌드 타임이 아닌 런타임에 불러오도록 할 수 있음.
- 컴포넌트를 두 단계에 거쳐서 불러오도록 했습니다. WrappedEditor.tsx에서 구현을 맡고 상위 컴포넌트인 MDEditor.tsx에서 dynamic import함으로써 클라이언트 렌더링을 할 수 있었습니다.


<img width="813" alt="Untitled 1" src="https://user-images.githubusercontent.com/49035066/143845887-16c4650d-35ee-4775-92ce-870c48a395f4.png">

- WrappedEditor.tsx : 기존의 컴포넌트 그대로 여기에 구현합니다.

```jsx
import React, { FunctionComponent } from "react";

import { Editor } from "@toast-ui/react-editor";
import "prismjs/themes/prism.css";
import Prism from "prismjs";
import "@toast-ui/editor/dist/toastui-editor.css";
import colorSyntax from "@toast-ui/editor-plugin-color-syntax";
import codeSyntaxHighlight from "@toast-ui/editor-plugin-code-syntax-highlight";
interface Props {
  editorRef: any;
  type: "Question" | "Answer";
  initialValue?: string;
}

const WrappedEditor: FunctionComponent<Props> = (props) => (
  <Editor
    ref={props.editorRef}
    previewStyle="tab"
    initialValue={props.initialValue}
    placeholder="질문을 입력해주세요"
    height={props.type === "Answer" ? "300px" : "600px"}
    initialEditType="markdown"
    useCommandShortcut={true}
    plugins={[colorSyntax, [codeSyntaxHighlight, { highlighter: Prism }]]}
  />
);
export default WrappedEditor;
```

- MDEditor.tsx : 앞에서 만든 WrappedEditor를 dynamic import로 불러옵니다.(클라이언트 사이드 렌더링)

```jsx
import React from "react";
import dynamic from "next/dynamic";
interface Props {
  type: "Question" | "Answer";
  initialValue?: string;
}
const WrappedEditor = dynamic(() => import("./WrappedEditor"), { ssr: false });

const MDEditor = React.forwardRef<any, Props>((props, ref) => {
  return (
    <WrappedEditor
      type={props.type}
      editorRef={ref}
      initialValue={props.initialValue}
    />
  );
});
export default MDEditor;
```

## 3. 결과

- Markdown 에디터가 마지막에 클라이언트 렌더링으로 생겨나는 것을 확인할 수 있었습니다.
- 바로 렌더링 되는 것이 아닌 약간의 시간차를 가지고 렌더링이 되었음.

<img width="625" alt="Untitled 2" src="https://user-images.githubusercontent.com/49035066/143845919-e0c0acc6-b8cb-4dbc-9c80-3b82c5ed64bc.png">
