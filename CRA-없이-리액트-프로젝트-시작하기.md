# 바벨 설치

```bash
npm install --save-dev @babel/core @babel/preset-env @babel/preset-react
```

- @babel/core: 바벨의 메인 패키지
- @babel/preset-env: ES6+ 코드를 이하 버전(ES5)로 변환해주는 라이브러리
- @babel/preset-react: JSX 코드를 JS로 변환해주는 라이브러리

## .babelrc 파일 작성

```json
// .babelrc
{
  "presets": ["@babel/env", "@babel/preset-react"]
}
```

# 웹팩 설치

```bash
npm install --save-dev webpack webpack-cli webpack-dev-server style-loader css-loader babel-loader html-webpack-plugin clean-webpack-plugin
```

- webpack: 웹팩
- webpack-cli: 웹팩을 cli에서 사용할 수 있도록 하는 패키지
- webpack-dev-server: 실시간 개발 서버를 구동할 수 있도록 하는 패키지

## 로더&플러그인 설치

- style-loader
- css-loader
- babel-loader
- html-webpack-plugin: html에 번들링된 파일을 자동으로 삽입한다.
- clean-webpack-plugin: 번들링 할 때마다 이전 번들링을 제거한다.

## webpack.config.js

```jsx
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require('html-webpack-plugin');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
module.exports = {
  entry: "./src/index.jsx",
  mode: "development",
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /(node_modules)/,
        loader: 'babel-loader',
        options: {
          presets: [
            '@babel/preset-env',
            '@babel/preset-react',
          ],
        }
      },
      {
        test: /\\.css$/,
        use: ["style-loader", "css-loader"]
      }
    ]
  },
  resolve: { extensions: [".js", ".jsx", "css", "scss"] },
  output: {
    path: path.resolve(__dirname, "dist/"),
    publicPath: "/",
    filename: "bundle.js"
  },
  devServer: {
    contentBase: path.join(__dirname, "public/"),
    port: 8080,
    historyApiFallback: true,
    hotOnly: true
  },
  plugins: [
    new webpack.HotModuleReplacementPlugin(),
    new HtmlWebpackPlugin({
        template: './public/index.html',
        changeOrigin: true,
      }),
    new CleanWebpackPlugin(),
  ]
};
```

# 리액트

```bash
npm install react react-dom
```

## index.js

```bash
import React from "react";
import ReactDOM from "react-dom";
import App from "./App.js";

ReactDOM.render(<App />, document.getElementById("root"));
```

## App.js

```bash
import React from "react";

const App = () => {
  return (
    <div>
      <h1>Hello World!</h1>
    </div>
  )
}
export default App;
```

## index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  
  <title>flagtag games</title>
</head>
<body>
  <div id="root"></div>
</body>
</html>
```

# eslint

```jsx
npx install-peerdeps --dev eslint-config-airbnb
npm i -D eslint-plugin-prettier
```

## .eslint.js

```jsx
module.exports = {
  env: {
    browser: true,
    es6: true,
  },
  extends: [
    'plugin:react/recommended',
    "airbnb",
  ],
  plugins: ['react'],
  rules: {
    "no-console": 0,
  },
};
```

# .prettierrc.js

```jsx
module.exports = {
  // 문자열은 홀따옴표(')로 formatting
  singleQuote: true,
  //코드 마지막에 세미콜른이 있게 formatting
  semi: true,
  //탭의 사용을 금하고 스페이스바 사용으로 대체하게 formatting
  useTabs: false,
  // 들여쓰기 너비는 2칸
  tabWidth: 2,
  // 객체나 배열을 작성 할 때, 원소 혹은 key-valueㅇ의 맨 뒤에 있는 것에도 쉼표를 붙임
  trailingComma: "all",
  // 코드 한줄이 maximum 80칸
  printWidth: 100,

};
```

## vscode auto format

설정에 format on save를 체크해주고, 체크하면 생성되는 settings.json을 바꾼다.

### settings.json

```jsx
{
  "editor.formatOnSave": true,
  "[javascriptreact]": {
    "editor.codeActionsOnSave": {
      "source.fixAll.eslint": true
    },
  },
  "[javascript]": {
    "editor.defaultFormatter":"esbenp.prettier-vscode"
  },
}
```

# 관련 이슈

webpack dev server를 시작할 때 `Error: Cannot find module 'webpack-cli/bin/config-yargs'` 이런 에러가 발생하는 문제가 있었다.

yargs package가 webpack-cli가 4버전이 되면서 생긴 문제였는데 대신 `webpack serve`를 입력하면 된다는 것 같다.