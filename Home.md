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

# Router設定
```
#react-router-domをインストール
npm i react-router-dom
```
``` javascript
// Routeの記載方法がversionで異なるので注意
// 下記の記載は最新version
// ①始めにpathとそれに表示するコンポーネントを記載する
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
