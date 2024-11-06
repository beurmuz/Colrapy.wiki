<img width="70%" alt="Frame 68" src="https://github.com/user-attachments/assets/e4f59d52-2ffc-4282-a9e0-9427637cfc7b">

[**Github Repository**](https://github.com/Colrapy/Colrapy/tree/develop/frontend)


## 기획 배경
- Colrapy는 Color와 Therapy의 합성어로, 사용자가 일상생활 속 다양한 이슈로 느끼는 수많은 감정들을 색을 통해 치유하길 바라는 마음에서 시작했습니다.
- 사용자의 감정을 상세히 분석하고 이를 완화할 수 있는 색상을 찾아줌으로써, 누구나 쉽고 재미있게 컬러테라피를 경험할 수 있도록 하고자 기획했습니다.

## 주요 기능
<img width="70%" alt="Frame 69" src="https://github.com/user-attachments/assets/4caeab53-ad5e-4505-8585-2d14ef43fecd">

## 서비스 주요 화면
<img width="70%" alt="Frame 63" src="https://github.com/user-attachments/assets/350004e7-da29-4a58-aafb-dc49510e4160">


## 기여한 부분

### 1. 팀장 & PM
1. 원활한 협업을 위해 [기술 스터디 주도](https://github.com/Colrapy/study), [Git/Github 사용법](https://github.com/Colrapy/study/blob/main/seoryeong/%EA%B9%83%ED%97%88%EB%B8%8C%EC%82%AC%EC%9A%A9%EB%B2%95.md) 및 [협업 방법](https://github.com/Colrapy/Colrapy/issues) 공유
2. Waterfall -> Agile로 개발 방법론 변경
   - 잘못된 데이터 분석 방법으로 인해 딜레이된 일정을 맞추기 위해 고민하던 중, SW 공학 시간에 배웠던 'Agile' 방법론을 적용해보고자 했습니다.
   - 이로 인해 졸업 전시회에 참여하는 16개의 팀 중, 유일하게 기한 내에 프로젝트를 완성할 수 있었습니다.


### 2. UI/UX 설계 및 디자인 
1. Mobile-First Design을 지향한 UI 디자인
2. Figma로 [Prototype](https://www.figma.com/proto/YTtGmYLaVm8p0UbW48tSQw/Colrapy-Project?type=design&node-id=63-1248&t=nVWvmvJpth4jYcU1-0&scaling=scale-down&page-id=0%3A1&starting-point-node-id=63%3A1248&show-proto-sidebar=1) 제작
   - 모든 UI에 flow를 적용해놓았기 때문에, 실제 서비스의 모든 흐름을 확인할 수 있습니다.

<img width="70%" alt="Frame 71" src="https://github.com/user-attachments/assets/c3359c24-49af-4d01-a66d-72e5d849689f">

### 3. Frontend 개발
1. REST API 명세서 작성 및 DB 설계
   - 개발 전, 원활한 협업을 위해 백엔드 개발자와 함께 API 명세서를 작성하고, 이를 기반으로 [DB를 설계/수정](https://github.com/Colrapy/Colrapy/issues/62)했습니다. 

2. [axios Instance](https://github.com/Colrapy/Colrapy/blob/develop/frontend/src/shared/axios.js)를 생성하여 토큰 관리와 유지 보수성을 높여 더욱 효율적인 API 통신 코드를 작성했습니다.  

3. UI Component 모듈화 작업
   - Components 폴더를 생성해 중복해서 쓰이는 UI를 컴포넌트화하여 재사용성을 높였습니다. 
   - 사용자에게 직관적인 알림을 제공하기 위해 '상단바 알림 컴포넌트'를 개발해 Error와 Data Load 실패 여부를 알렸습니다. 

4. zustand로 데이터 관리 로직 개선
   - 상태 관리 라이브러리를 이용해 Props Drilling 문제, 중복되는 내용에 대한 API 호출을 줄였습니다. 
   - 이로인해 API 호출 횟수를 80% 줄였습니다. 

5. useRef와 CanvasAPI를 이용해 컬러테라피 페이지 구현
   - 앞서 사용자가 선택한 색이 칠해지지 않은 이미지를 Canvas의 배경화면으로 불러와, 사용자가 해당 그림을 색칠할 수 있게끔 했습니다.
   - Drawing, Redo, Undo, 브러쉬 굵기 조절, Color Picker를 이용한 자유로운 색상 선택 기능을 제공했습니다.
   - 이와 함께 이미지 저장 코드를 구현해 사용자가 자신의 결과물을 저장하고 공유할 수 있도록 했습니다. 
   - Flood Fill 알고리즘을 기반으로 특정 영역을 선택하면 해당 영역이 색칠되는 그림판의 '페인팅' 코드를 직접 구현했습니다. 

6. 반응형 디자인의 적용
   - 다양한 기기 환경을 고려해 반응형 디자인을 적용했습니다. 

<br />

## 프로젝트 구조
<img width="70%" alt="image 3" src="https://github.com/user-attachments/assets/41573054-721c-4f70-92ab-32f65bd1cc57">


## DataBase 설계
![202624102-febc77db-6233-4f95-92f0-37f03208a730](https://github.com/user-attachments/assets/fba643d3-b297-41e2-9e14-4b01d827b6a2)

