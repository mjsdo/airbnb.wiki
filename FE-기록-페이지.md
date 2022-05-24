# 목적
Airbnb프로젝트를 진행하면서 겪었던 고민사항들을 기록하는 페이지입니다.

<br />

## ✅웹팩 Config파일 분리하기
`config`파일을 `webpack.common.js`, `webpack.dev.js`, `webpack.prod.js`로 나누려고 했는데, `Field 'browser' doesn't contain a valid alias configuration...`오류가 계속 떠서 결국엔 해결하지 못하고 기존 설정파일을 사용하기로 했다. `src/index.tsx`를 찾아야 하는데, 