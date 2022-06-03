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

- 🤡라이브러리 배포에는 `roll-up`번들러를 많이 사용한다고 한다. `roll-up`의 장점, `webpack`과의 차이점 찾아보기.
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
- `svg` vs `canvas` 차이점을 알기
- `canvas`는 일단 픽셀그래픽이라 화질은 구리다. 안티 앨리어싱 처리도 없는것 같다. (찾아보기)
  - 대신 여러번 렌더링 되는것에 매우 강점을 가진다.
  - `Range Input`값을 바꿀 때마다 렌더링이 다시되어야 하므로, `svg`보단 `canvas`를 선택하기로 결정했다. 
- `svg`는 정적 아이콘이나 이미지등에 유리하며, 여러번 렌더링 된다면 성능상 문제가 생긴다. 대신 벡터그래픽이라 확대하든 축소하든 다시 계산되어 그려지므로 화질이 유지된다. 
- `canvas`의 초기화 방법, `rect`, `path`, 베지어 곡선에 대해 공부한 뒤 구현하였다.
- 처음에는 베지어 곡선의 제어점을 임의로 지정하였는데, 좀 아닌것 같아서, 공식을 구글링하였다.
- `canvas`의 `width`와 `canvas style`의 `width`는 다르다는게 중요. 

- ### 설계
![img](https://user-images.githubusercontent.com/79135734/170981486-a3cee290-198f-4203-b33a-19c0d3454345.png)
- 시작점에 따라 `offset`을 설정하여 기존 좌표에서 빼주기
- 단위가 너무 크기 때문에, `scale down`을 위한 `factor`추가 (0.001으로 생각중)
- ☑ `fetch`로 데이터를 받는다 ->  
☑ 정렬된 데이터가 아니라면 정렬 (백엔드에서 정렬해주면 이 과정 생략) ->  
☑ 해당 배열을 인덱싱으로 접근하여 `data[0].x * factor`값과 `data[length-1].x * factor`값을 얻은 뒤 차이만큼을 캔버스의 `width`로 설정한다. `offset`은 `data[0].x`값이 될 것이다. ->  
☑ 해당 배열을 `map`으로 순회하며 `{ x: (data[i].x - offset) * factor, y: CANVAS_HEIGHT - data[i].y }`으로 매핑한 배열을 얻음 ->  
☑ 캔버스에 그림 = Draw함수 호출 (Draw 내부에서 좌표값을 조절하지 않음. 무조건 정규화 이후에 데이터 넘겨주기) ->  
☑ `input`값의 최소, 최대 설정 ->  
☑ `input`의 실제값은 역으로 `(inputValue / factor) + offset`로 구한다.

--- 추가 ---
☑ 원래는 (inputValue * factor) - offset을 하려고 했는데(이 때 offset은 첫번째 데이터의 price * factor), (소수 - 소수)연산이 정밀도 문제로 뒷자리가 매우 많이 생겨 데이터 처리에 불편함이 생김 -> offset을 처음에 들어오는 데이터 그대로인 "정수값"으로 설정하고, 먼저 정수를 빼준 뒤 factor를 곱해주면, 모든 데이터의 소숫점 아래 자리수가 전부 최대 `n`자리로 통일된다. (`n`은 `factor`에 따라 다르다.)

- draw 함수의 인터페이스
```typescript
interface draw {
  (points: Points, min: number, max: number, CANVAS_HEIGHT: number, options: Options): void;
}

interface Points {
  [index: number]: { x: number; y: number };
}

interface Options {
  f: number;                  // defaultValue: 0.3
  t: number;                  // defaultValue: 0.6
  innerFillStyle: string;     // defaultValue: "#000"
  outerFillStyle: string;     // defaultValue: "#bbb"
  strokeStyle: string;        // defaultValue: "#fff"
}
```
- ### 구현 결과
![chart](https://user-images.githubusercontent.com/79135734/171047413-53f27be8-a426-46b4-a3a5-614972866240.gif)

<br />

## ✅`Price Picker`
- 구조  

![Price Picker 구조](https://user-images.githubusercontent.com/79135734/171794059-52fb4960-8c0f-45cb-b6a7-3097495077ff.PNG)  

- ### 설계


- ### 구현 결과

![PricePicker](https://user-images.githubusercontent.com/79135734/171773273-a19d7d91-48c4-40a5-b521-2258917773c3.gif)


<br />

## ✅검색바가 사용하는 컨텍스트
![context](https://user-images.githubusercontent.com/79135734/171509674-234b7ef6-84bb-44a4-bfd9-ab227c956703.PNG)

- 너무 컨텍스트가 많은것 같은데 이래도 괜찮은지 모르겠다.
- ☑Context2-1, Context2-2
  - 요금창을 클릭했을 때 FETCH를 보내서 받아온다. (체크인과 체크아웃을 설정하자 마자 받아오는 방법도 있을 듯)
  - 2-1은 계속 변화하는 데이터. `Fetch Data`에 따라 MIN, MAX값이 달라진다.
  - 2-2는 `Check in`과 `Check out`데이터에 따라 `Fetch Data`가 결정되면 더 이상 바뀌지 않는 `Read Only Data`이다.
  - 만약, 체크인, 체크아웃이 둘 다 `null`이라면, 둘 다 오늘날짜로 선택된다.
  - ☑ 컨텍스트 데이터 계속 추가중.

- ☑Context3
  - 어떤 인원을 선택하든 어른 1명은 무조건 포함된다.