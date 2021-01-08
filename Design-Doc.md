
# 푸딩팀 - [ 프로젝트 기반 펀딩사이트 ]
기존의 와디즈와 유사한 컨셉이지만 상품이 아니라 프로젝트에 대해 펀딩하는 사이트입니다. <br>

**필요성**: 기존 펀딩 사이트는 사이트를 만든 국가의 언어로만 설명이 지원되고 있습니다. 따라서 다른 국가에 잘 팔릴 수 있는 상품들이 효과적으로 판매되지 못한다는 단점이 있습니다. 이를 보완하기 위해 번역 api를 사용해서 여러 국가의 언어로 설명을 제공합니다. <br>

**기존 펀딩사이트와 다른 기능**: 선택한 국가 언어와 회원가입을 할 때 입력받은 관심사를 기반으로 각 나라에서 잘 판매되는 프로젝트나 개인의 관심사에 관련한 프로젝트를 추천합니다. 펀딩 방식은 사용자가 회원가입을 할 때 주어진 포인트를 사용하도록 합니다.
 
## 동작방식
<img width="725" alt="스크린샷 2021-01-08 오전 10 13 21" src="https://user-images.githubusercontent.com/67946956/103968885-0ed30c80-51a8-11eb-8be5-b147487e2737.png">

- 도커 추가할 예정입니다.
## 사용기술
<img width="811" alt="스크린샷 2021-01-08 오전 10 14 01" src="https://user-images.githubusercontent.com/67946956/103962437-489d1680-519a-11eb-8291-a554fc0f75f5.png">

- 여유가 된다면 CI/CD도 하려 합니다.

## 페이지 구성 
- 크라우드 펀딩 전체 페이지 : /
    - 상품 미리보기 컴포넌트
    - 상품 검색 컴포넌트(ElasticSearch 적용)

- 크라우드 펀딩 인기 페이지 : /popular
    - 인기 크라우드 펀딩 컴포넌트

- 크라우드 펀딩 카테고리 페이지 : /category/id
    - 카테고리별로 나뉜 펀딩 컴포넌트

- 각 펀딩 상세 페이지 : /detail/id
    - 스토리 (상품 설명) 컴포넌트
    - 펀딩시에는 기존에 사용자가 가지고 있었던 포인트를 사용하는 형식으로 진행. 실시간 반영 되도록!
    - 해당 국가 언어로 설명 제공 (번역 api)
    - 제품 추천: 캐글, 라이언님 자료 이용 (여기에 있는 나라 데이터로 제공하는 언어 한정함)

- 펀딩 찜 페이지: /jjim
    - 찜한 펀딩 나옴

- 펀딩 장바구니 페이지: /cart
    - 펀딩하려는 내역들이 나옴

- 마이페이지: /mypage 
    - 로그인 안됐으면 로그인 컴포넌트 나옴
    - 로그인 됐으면 내 이름, 사진 등이 나옴

- 로그인 페이지 : /login
    - 이메일로 로그인 했을 때 나옴

- 회원가입 페이지: /signup/email
    - 국가 입력하는 필드
    - 관심있는 카테고리로 추천에 반영하도록

- 아이디, 비밀번호 찾기 페이지: /find/id, /find/pwd (?)

## Mark Up
<img width="1130" alt="스크린샷 2021-01-08 오전 12 41 13" src="https://user-images.githubusercontent.com/67946956/103912115-3b583b80-514a-11eb-9c96-11a019393c6e.png">

<img width="330" src= "https://user-images.githubusercontent.com/38103082/103869513-c0712f80-510d-11eb-85a4-484cc9a7d126.png">

<img width = "330" src = "https://user-images.githubusercontent.com/49175629/103841037-14f8b880-50d6-11eb-8dd8-370977aeaa0b.png">

<img width="330" alt="스크린샷 2021-01-08 오전 12 33 09" src="https://user-images.githubusercontent.com/67946956/103911204-17482a80-5149-11eb-98b0-f8494581967d.png">

<img width="330" src = "https://user-images.githubusercontent.com/67946956/103787318-c967ef80-5080-11eb-9513-ca7735fa07c2.png">

<img width="330" alt="스크린샷 2021-01-08 오전 12 37 28" src="https://user-images.githubusercontent.com/67946956/103911710-b10fd780-5149-11eb-9bab-a44c4d4b1258.png">

<img width = "330" src = "https://user-images.githubusercontent.com/67946956/103911551-86be1a00-5149-11eb-96fa-b03b2ba64f94.png">