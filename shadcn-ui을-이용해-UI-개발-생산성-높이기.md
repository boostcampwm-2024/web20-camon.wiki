# shadcn/ui란?

shadcn/ui는 Vercel의 shadcn이 만든 **UI 도구**로 **Radix UI(Primitives)**와 **Tailwind CSS**를 기반으로 하는 **Component Collection**이다. 여기서 주목할 점은 component library가 아니라 **재활용 가능한 component collection**이라고 소개했다는 점이다.

> This is **NOT** a component library. It's a collection of re-usable components that you can copy and paste into your apps.
> 

왜 이렇게 말했을까? 

그 답은 shadcn/ui에서 [[Get Started](https://ui.shadcn.com/docs)](https://ui.shadcn.com/docs)를 누르자마자 답을 알 수 있었다. shadcn/ui는 **npm을 통해 설치할 수 없다**. 즉, 종속성으로 설치하지 말라는 말이다. 

shadcn/ui가 이런 방식으로 사용하도록 만든 이유는 바로 **사용자에게 코드에 대한 소유권과 제어권을 부여**하여 구성 요소를 어떻게 빌드하고 스타일을 지정할지 결정할 수 있도록 만들기 위해서이다. 

기존의 전통적인 컴포넌트 라이브러리들은 번들된 소스 코드를 패키지 매니저를 통해 프로젝트 의존성에 추가하여 사용한다. 이와 달리 shadcn/ui는 번들되지 않은 컴포넌트 소스 코드를 프로젝트의 의존성에 추가하지 않고, 말 그대로 복붙해서 컴포넌트 코드를 온전히 사용할 수 있다.

![image](https://github.com/user-attachments/assets/4b22f2f4-3837-404d-a6a5-30d4e6987fe4)

기존의 라이브러리들과 다른 방식으로 **사용자가 원하는 컴포넌트만 가져와서 커스텀해서 사용**할 수 있기에 “library”가 아닌 “collection”이라고 칭하는 것이다.

## shadcn/ui의 장점

1. 패키지 사용자 입장: 기존 외부 컴포넌트 라이브러리를 사용할 때 존재하던 커스터마이징 제약, 불필요한 번들 크기 증가와 같은 문제점을 해소할 수 있다. 필요한 컴포넌트만 복붙하고 자유롭게 커스터마이징하여 사용할 수 있다.
2. 패키지 제작자 입장: 컴포넌트 커스터마이징 지원, 번들링 및 배포에 대한 부담이 사라진다. 커스텀 컴포넌트를 제작하고, 소스 코드를 어딘가에 올리고, 이를 다운로드할 수 있는 npx script만 제공하면 된다.

## Vite에서의 사용방법

https://ui.shadcn.com/docs/installation/vite

shadcn/ui 공식문서를 참고했고, 프로젝트에서 패키지 매니저로 **pnpm**을 사용하고 있으므로 pnpm을 사용하는 코드로 정리했다. 

- Tailwind CSS 설치 및 Vite와 TS 설정 파일
    
    ### Tailwind CSS 설치
    
    1. Tailwind와 필요한 의존성들을 설치해준다. 두번째 명령어까지 실행하면 `tailwind.config.js`와 `postcss.config.js` 파일이 생성된다.
        
        ```bash
        pnpm add -D tailwindcss postcss autoprefixer
        
        npx tailwindcss init -p
        ```
        
    2. 메인 css 파일(ex. `src/index.css`)에 아래의 중요한 헤더들을 추가해준다.
        
        ```css
        @tailwind base;
        @tailwind components;
        @tailwind utilities;
        
        /* ... */
        ```
        
    3. `tailwind.config.js`에서 tailwind 템플릿 경로를 구성한다.
        
        ```css
        /** @type {import('tailwindcss').Config} */
        module.exports = {
          content: ["./index.html", "./src/**/*.{ts,tsx,js,jsx}"],
          theme: {
            extend: {},
          },
          plugins: [],
        }
        ```
        
    
    ### tsconfig.json와 tsconfig.app.json 파일 편집
    
    Vite의 현재 버전은 TypeScript 구성을 세 개의 파일로 분할하는데, 그 중 두 개는 편집해야 한다. `tsconfig.json`과 `tsconfig.app.json`의 compilerOptions에 `baseUrl`과 `paths` 속성을 추가한다.
    
    ```json
    /** tsconfig.json */
    {
      "files": [],
      "references": [
        {
          "path": "./tsconfig.app.json"
        },
        {
          "path": "./tsconfig.node.json"
        }
      ],
      "compilerOptions": {
        "baseUrl": ".",
        "paths": {
          "@/*": ["./src/*"]
        }
      }
    }
    ```
    
    ```json
    /** tsconfig.app.json */
    {
      "compilerOptions": {
        // ...
        "baseUrl": ".",
        "paths": {
          "@/*": [
            "./src/*"
          ]
        }
        // ...
      }
    }
    ```
    
    ### vite.config.ts 업데이트
    
    우선 이 명령어를 실행하여 path를 resolve할 때 에러가 발생하지 않도록 하자.
    
    ```bash
    # (so you can import "path" without error)
    npm i -D @types/node
    ```
    
    그리고 vite.config.ts를 업데이트 해준다.
    
    ```tsx
    import path from "path"
    import react from "@vitejs/plugin-react"
    import { defineConfig } from "vite"
    
    export default defineConfig({
      plugins: [react()],
      resolve: {
        alias: {
          "@": path.resolve(__dirname, "./src"),
        },
      },
    })
    
    ```
    

위 토글에 있는 설정들이 다 되어 있는 상태라면 아래 단계부터 하면 된다.

### CLI 실행

```tsx
pnpm dlx shadcn@latest init
```

❗모노레포에서는 다음과 같이 워크스페이스 경로를 지정할 수 있다.

```bash
pnpm dlx shadcn@latest init -c ./apps/www
```

### components.json 설정

`components.json`을 설정하기 위해 다음과 같은 질문들이 표시될 것이다.

```bash
Which style would you like to use? › New York
Which color would you like to use as base color? › Zinc
Do you want to use CSS variables for colors? › no / yes
```

- 질문 정리
    
    ```
    - Would you like to use TypeScript (recommended)? › no / yes
    2- Which style would you like to use? › Default
    3- Which color would you like to use as base color? › Slate
    4- Where is your global CSS file? › src/index.css
    5- Do you want to use CSS variables for colors? › no / yes
    6- Are you using a custom tailwind prefix eg. tw-?
    7- Where is your tailwind.config.js located? › tailwind.config.js Leave blank if not) ›
    8- Configure the import alias for components: › @/components
    9- Configure the import alias for utils: › @/lib/utils
    10- Are you using React Server Components? › no / yes
    
    ```
    
    - 순서대로 아래와 같은 의미를 지닌다.
        - TypeScript 사용 여부
        - component style (default와 new-work이 존재함)
        - 기반 color pallete
        - tailwind import 등이 들어갈 global css file
        - CSS variable 사용 여부
        - 사용하는 tailwind prefix
        - tailwind config 위치
        - component가 저장될 path
        - utils 파일이 저장될 path
        - RSC 사용 여부

이건 본인 상황에 맞게 설정하면 된다. 나는 아래와 같이 설정했다. 혹시 color base가 궁금하다면 [[여기로](https://ui.shadcn.com/colors)](https://ui.shadcn.com/colors)

![image](https://github.com/user-attachments/assets/b73c3032-807d-4436-bafe-399431ec7fe9)

### 필요한 컴포넌트 사용

위 단계까지 하면 더이상 할 건 없다. 이제 필요한 컴포넌트를 가져다 사용하면 된다. 예를 들어 버튼 컴포넌트를 갖고 오고 싶다면 다음과 같이 입력한다.

```bash
pnpm dlx shadcn@latest add button
```

❗모노레포에서의 사용

```bash
pnpm dlx shadcn@latest add alert-dialog -c ./apps/www
```

이 커맨드는 `Button` 컴포넌트를 프로젝트에 추가해준다. 그러면 아래와 같이 import하여 사용할 수 있다.

```jsx
import { Button } from "@/components/ui/button"

export default function Home() {
  return (
    <div>
      <Button>Click me</Button>
    </div>
  )
}
```

# 참고

- https://ui.shadcn.com/
- https://pyjun01.github.io/v/shadcn-ui/#%EC%96%B4%EB%96%BB%EA%B2%8C-2023%EB%85%84-%EA%B0%80%EC%9E%A5-%EB%A7%8E%EC%9D%80-star%EB%A5%BC-%EB%B0%9B%EC%95%98%EC%9D%84%EA%B9%8C