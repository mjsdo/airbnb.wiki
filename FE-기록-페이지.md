# 목적
Airbnb프로젝트를 진행하면서 겪었던 고민사항들을 기록하는 페이지입니다.

<br />

## ✅웹팩 Config파일 분리하기
`config`파일을 `webpack.common.js`, `webpack.dev.js`, `webpack.prod.js`로 나누려고 했는데, `Field 'browser' doesn't contain a valid alias configuration...`오류가 계속 떠서 결국엔 해결하지 못하고 기존 설정파일을 사용하기로 했다. `src/*`를 찾아야 하는데, 에러 메세지에서 `src.**`를 찾지 못했다고 나오는 것을 보면 경로 문제가 확실한것 같은데, 아무리 확인해도 경로 설정을 이상하게 한건 아닌것 같다고 생각한다. 별다른 해결 방법을 찾지는 못했으며 기존 웹팩 설정 파일을 가지고 프로젝트를 진행하기로 했다.