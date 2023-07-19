## 🍋 원티드 프리온보딩 프론트엔드 인턴십 - 4주차 과제


<details>
<summary> 과제 요구 사항 </summary>
<div markdown="1">
  
  - [x] [사이트](https://clinicaltrialskorea.com/)의 검색영역을 클론하기
  - [x] 질환명 검색시 API 호출 통해서 검색어 추천 기능 구현
    - [x] 검색어가 없을 시 “검색어 없음” 표출
  - [x] API 호출별로 로컬 캐싱 구현
    - [x] 캐싱 기능을 제공하는 라이브러리 사용 금지(React-Query 등)
    - [x] 캐싱을 어떻게 기술했는지에 대한 내용 README에 기술
    - [x] expire time을 구현할 경우 가산점
  - [x] 입력마다 API 호출하지 않도록 API 호출 횟수를 줄이는 전략 수립 및 실행
    - [x] README에 전략에 대한 설명 기술
  - [x] API를 호출할 때 마다 `console.info("calling api")` 출력을 통해 콘솔창에서 API 호출 횟수 확인이 가능하도록 설정
  - [x] 키보드만으로 추천 검색어들로 이동 가능하도록 구현
    - [x] 사용법 README에 기술 

</div>
</details>

<br>
<br>

## 🍋 프로젝트 시작방법

<br>

### > 프로젝트 시작 전
서버 실행이 필요합니다. [링크의 레포지토리](https://github.com/walking-sunset/assignment-api)에서 코드를 clone한 뒤, 터미널에 명령어를 아래와 같이 입력해주세요.

  ```js
  // 1. Install dependencies
  npm install

  // 2. start server
  npm start

  // Now server is running on http://localhost:4000/sick
  ```

<br>


### > 프로젝트 시작
서버 실행이 되고 있다면, 본 레포지토리에서 코드를 clone 한 뒤, 터미널에 명령어를 아래와 같이 입력해주세요.

  ```js
  npm install

  npm start
  ```