# 環境構築

## Reactプロジェクト作成
```
npx create-react-app アプリ名 --template typescript
```

## Expressプロジェクト作成
```
npx express-generator --no-view アプリ名
```

## Chakra UI インストール

```
cd viewer
npm i @chakra-ui/react @emotion/react@^11 @emotion/styled@^11 framer-motion@^6
```

# プログラム内容
## Router設定
```
#react-router-domをインストール
npm i react-router-dom
```
- Routeの記載方法がversionで異なるので注意
- 下記の記載は最新version
- ①始めにpathとそれに表示するコンポーネントを記載する

Router.tsx
``` javascript
import { Route, Routes } from "react-router-dom"
import { Home } from "../components/pages/Home"

export const Router = () => {
    return(
        <>
        <Routes>
            <Route path="/" element={<Home />}></Route>
        </Routes>
        </>
    )
}
```
- App.tsxではBrouserRouterで囲って使用する

App.tsx
``` javascript
import React from 'react';
import { BrowserRouter } from 'react-router-dom';
import './App.css';
import { Router } from './router/Router';

function App() {
  return (
    <BrowserRouter>
      <Router />
    </BrowserRouter>
  );
}

export default App;
```

## Chakra UI
- Chakra UIを使用する場合はChakraProviderでコンポーネントを囲う

App.tsx
``` javascript
import { ChakraProvider } from '@chakra-ui/react';
import React from 'react';
import { BrowserRouter } from 'react-router-dom';
import './App.css';
import { Router } from './router/Router';

function App() {
  return (
    <ChakraProvider>
      <BrowserRouter>
        <Router />
      </BrowserRouter>
    </ChakraProvider>
    
  );
}

export default App;
```

## Chakra UI デフォルトテーマ設定
- ChakraProvider配下で適用するデフォルトのテーマ設定を行うことができる
- theme.tsにCSSを記載し、ChakraProviderのthemeに設定する

theme.ts
``` javascript
import { extendTheme } from "@chakra-ui/react";

const theme = extendTheme({
styles: {
    global: {
    // styles for the `body`
    body: {
        bg: '#2b3137',
        color: 'white',
    },
    // styles for the `a`
    a: {
        color: 'teal.300',
        _hover: {
        textDecoration: 'underline',
        },
    },
    },
},
})
export default theme;
```

- ChakraProviderにthemeを設定
``` javascript
<ChakraProvider theme={theme}>
      <BrowserRouter>
        <Router />
      </BrowserRouter>
    </ChakraProvider>
```


