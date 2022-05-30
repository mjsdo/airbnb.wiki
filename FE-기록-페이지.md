# 목적
Airbnb프로젝트를 진행하면서 겪었던 고민사항들을 기록하는 페이지입니다.

<br />

## ✅웹팩 Config파일 분리하기
`config`파일을 `webpack.common.js`, `webpack.dev.js`, `webpack.prod.js`로 나누려고 했는데, `Field 'browser' doesn't contain a valid alias configuration...`오류가 계속 떠서 결국엔 해결하지 못하고 기존 설정파일을 사용하기로 했다. `src/*`를 찾아야 하는데, 에러 메세지에서 `src.**`를 찾지 못했다고 나오는 것을 보면 경로 문제가 확실한것 같은데, 아무리 확인해도 경로 설정을 이상하게 한건 아닌것 같다고 생각한다. 별다른 해결 방법을 찾지는 못했으며 기존 웹팩 설정 파일을 가지고 프로젝트를 진행하기로 했다.

<br />

## ✅`npm publish`
- `publish`를 웹팩으로 해야하는지? `tsc`로 하는지?
- 웹팩으로 `publish`할 경우, 사용자 측에서 다시 번들링할 때 트리 쉐이킹이 가능한지?
  - 이러한 이유로 `tsc`로 개별적인 파일을 생성한 뒤 배포할것 같은데, 가끔 보면 `*.min.js`, `*.common.js`, `*.esm.js` 등으로, 하나의 파일씩만 제공하는 경우도 보여서.. 뭐가 맞는지 모르겠음

<br />

## ✅`tsc`의 `path alias`
- 개발 단계에서 상대경로 지옥 문제를 해결하기 위해 `path alias`를 사용하는데, 타입스크립트는 에디터가 인식하는 단계에서는 `path alias`를 제공하지만, 컴파일 단계에서 상대 경로로 변경해주지는 않음.
- `tsc-alias`, `ttypescript`(이건 `deprecated`됨)등을 사용하면 된다는 글들을 봤는데, 사용해도 해결되지 않음.
- `tsconfig-paths`는 런타임에 작동하므로 데브 서버에서 유용한 것이고, 컴파일과는 관련이 없는 것 같음.
- 웹팩이랑 사용하면 해결은 되는데, 웹팩 없이 경로전환이 불가능한것인지 궁금함
- 타입스크립트 리포 이슈탭을 보면서 비슷한 문제를 겪는 사람들이 많은걸 알았는데, `~~ transformer`라는 키워드로 `alias`를 상대경로로 변경해주는 패키지가 있다는걸 확인하였고, 나중에 찾아볼 생각
- `ts-loader`와 다르게, `babel-loader`가 타입체킹을 안해준다는건 알고 있었는데, 아예 `tsconfig.json`파일이 없어도 작동하는지는 몰랐다.
- `ts-loader`는 코드상에서 오류뜨면 컴파일도 안되고 핫리로드도 지원하지 않음. 

- 🟥만약 `npm`패키지를 웹팩으로 번들링하여 생성하는 경우, `babel-loader`를 사용하면 `tsconfig.json`에 `declaration: true`설정을 했다고 하더라도 `*.d.ts`파일이 생성되지 않음.
- 🟥따라서 웹팩을 사용하는 경우, 반드시 `ts-loader`를 사용해야 한다. `tsconfig.json`에 `declaration: true`옵션도 필수로 추가해야함.

<br />

## ✅`Date Picker`
- 설계
 
  ![캡처](https://user-images.githubusercontent.com/79135734/170980569-8c5d3639-5f0b-44c8-a1b5-8d8c91c5c10a.PNG)


- 고유 기능은 날짜를 선택하면 해당 데이터를 컨텍스트에 저장하는 것이다.
- 스타일은 강제 고정 (airbnb style, no slider)
- `Provider`의 `option props`는 `disablePreviousDays`이고, 해당 값이 `true`라면 현재 날짜 이전 날짜는 선택할 수 없게된다.
- `tab`키로 날짜를 이동하며 `enter`키로도 선택할 수 있다.
- 첫번째 선택은 첫번째 날짜에 기록된다.
- 두번째 선택은 첫번째 날짜보다 이전 날짜라면, 첫번째 날짜와 뒤바뀌고, 첫번째 날짜보다 이후 날짜라면 그대로 기록된다.
  - 예시: `1.2.`를 첫번째 날짜로 선택한 경우, 두번째 날짜로 `1.1`을 선택하면, 첫번째 날짜가 `1.1.`이 되고, 두번째 날짜가 `1.2.`가 된다.
  - 예시: `1.2.`를 첫번째 날짜로 선택한 경우, 두번째 날짜로 `1.3`을 선택하면, 첫번째 날짜가 `1.2.`가 되고, 두번째 날짜가 `1.3.`이 된다.
- 커스텀 훅으로 제공할 예정인 기능은 다음과 같다.
  - 아래 기능들을 사용하기 위한 `Provider`
  - 선택된 날짜 객체 `PickedDateUnis`
  - 선택된 날짜 객체를 Date객체로 변환한 객체
  - 선택된 날짜 객체를 리셋하는 함수
- `Setter`는 제공하지 않는게 좋을것 같다고 판단 (그러나 내부적으로는 사용한다)
  - 데이터 저장 순서가 무조건 첫번째 선택날짜 -> 두번째 선택 날짜인데, 사용자가 두번째 선택날짜부터 `set`하는 경우 동작이 이상해짐.
  - 🟥궁금증: 제공하고 싶지 않은 기능이라 일부러 `export`하지 않은 상황에서, 사용자가 `lib`파일을 수정하여 사용할 수 있는지? --> 사용할 수 있을것 같은데..
```ts
interface PickedDateUnit {
  year: number;
  month: number;
  day: number;
}

interface PickedDateUnits {
  firstPickedDateUnit: PickedDateUnit;
  secondPickedDateUnit: PickedDateUnit;
}
``` 

- ### ☑`deploy`
   - ### **[GitHub](https://github.com/bcad1591/react-date-picker)**
   - ### **[npm](https://www.npmjs.com/package/@bcad1591/react-date-picker)**
   - 데모는 위 링크에서 확인

<br />

## ✅`Range Slider`
