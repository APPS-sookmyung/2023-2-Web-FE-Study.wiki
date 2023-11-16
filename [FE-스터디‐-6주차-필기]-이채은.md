# HTTP- 섹션2

## URI ⇒ 소스(자원)를 식별한다 ( 주민번호로 식별하듯 )

- URI : 로케이터 + 이름 을 분류할 수 있음

![URN(리소스의 이름) , URL (리소스의 위치 )
리소스의 이름만으로 찾을 수 없음 ( 즉 URN 비중=0 , URI=URL)](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/0ed9a4ac-db97-438b-b3a9-5beb4ed38c88/Untitled.png)

URN(리소스의 이름) , URL (리소스의 위치 )
리소스의 이름만으로 찾을 수 없음 ( 즉 URN 비중=0 , URI=URL)

URL 분석

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/1ab8364f-e8a1-4298-95a9-ea607bce3bfa/Untitled.png)

http(80) 나 https(443) 를 사용하면 port 생략가능함 

host 명 : 도메인명이나 ip 주소

쿼리( 쿼리 스트링, 쿼리 파라미터 라고 부름 ) : key=value , 물음표로 시작, & 사용하면 파라미터 계속 추가 가능

fragment 는 주로 생략됨

## 웹 브라우저 요청 흐름

1. 웹 브라우저가 url 을 보고 http 요청 메세지를 만듬

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/602de917-35b9-4435-aa67-a0b5371a2b8f/Untitled.png)

1. http 메서드만 사용 ( search ⇒ 검색하겠다는 거니까, 검색 엔진 키고, 키 벨류로 찾기 )

1. http 요청 메서드
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/2f097b23-a654-43cb-a74b-c1e2e6fffe3f/Untitled.png)
    
2. http 응답 메서드
    - content-type : 내가 보내는 정보
    - content-length : 실제 보내주는 데이터

# 함수형 프로그래밍 섹션2

## **filter (=응용형 함수)**

문제상황 : 중복되는 코드 2개, 조건문 부분만 다르다 

해결방법 : filter 과 map함수를 만들어서 리팩토링 해주자

주의할 점들 : 

- 1. 함수를 새로 만들어서 중복되는 코드를 내부에 입력
    - 이때, 새로 만들어지는 함수가 return 하는 값은 기존의 변수가 아닌 새로운 변수로 만들어주는 것이 중
- 2.중복되는 부분 ⇒ 추상화를 시킴 (= 함수로 만든다 )
    - 선언한 함수의 매개변수에 ‘추상화를 위해 만든 함수’ 를 작성한다.
    - 예시
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/f848c554-5ed9-422a-8f5b-d2b01a02f821/Untitled.png)
    

코드와 사용방법:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/bfa20738-816b-413a-a419-1b78c8d7a298/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/0b3a950b-5047-42bc-8207-afe74d1f933c/Untitled.png)

## map 함수

핵심: filter 과 map 함수에서 데이터 타입을 알 수 없는 것이 함수형 프로그래밍의 핵심 ( = 다형성이 매우 높음 )

코드와 사용방법:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/cd515880-101a-4aed-a373-edf013dbd2a9/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/9c60b450-1cb2-4cc8-b80e-78e3afb16c81/Untitled.png)

---

함수형 프로그래밍 ⇒ 대입문을 줄이는 게 좋음 ( 함수를 통과해나가면서 값을 만들어가는.. )

리팩토링 : 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/86bfa34e-9dff-4f20-bc2e-004f1af51f70/Untitled.png)

---

## each

문제상황 : filter 함수 내에서 사용한 for 문 루프도 함수로 만들어버리고 싶음 (명령적인 코드를 줄이고 선언적인 코드 만듬)

해결방법 : each 함수를 만든다 

주의할 점들:

- for 문을 each 함수 내에 넣어서 each 완성시킴
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4017c43e-60c5-4bcb-8a9c-6e3b1300d6cc/Untitled.png)
    
- 해당 each 를 map 과 filter 에 적용
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4b67e365-0ba2-418e-935b-8b497ee8bbb8/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/cf924b26-9714-445d-b5d7-7239871f0b30/Untitled.png)
    

---

## 다형성

map, filter, each ⇒ 배열 객체들만 사용가능한 함수임

- 메서드: 객체의 상태에 따라 실행되는 함수 ( 객체지향 )
- js 의 arraylike 객체(키벨류 로 이루어짐) : jquary 객체 ( ex. 쿼리셀렉터 )

그럼 배열 객체가 아닌 함수를 사용하고 싶다면 어떻게 해야하는가? : map 내부에 매개변수로 넣어주기

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/83b959c3-1194-4889-8984-96ae2c687e47/Untitled.png)

함수 : 혼자 먼저 존재함. 따라서, 데이터의 존재성과 독립적이게 되면서 이게 가능해짐. 

- 내부 다형성 (predi, iter, mapper)
    
    ⇒ 배열안에 어떤 값이 들어가도 수행될 수 있도록 하는 것
    

---

## curry (커링)

커링 함수의 사용처: 함수를 미리 한번 적용해서 변수에 담고, 그걸 다시 사용하도록 

함수가 함수를 대신 실행하거나 함수를 리턴하는 것

![매개변수에 함수를 작성
리턴값으로 함수를 받음](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/77ad258f-db69-40dd-b563-2722b39a6b26/Untitled.png)

매개변수에 함수를 작성
리턴값으로 함수를 받음

예시 : 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/22c32f0c-0e5e-4d5b-93f2-7b0fdd2665d3/Untitled.png)

여기에서 add 변수는 _curry 함수의 return(a) 이다.

따라서 아래에

![이렇게 실행하게 되면 a 가 10이고 b가 5인 상황이다.](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4511ea5f-c7af-438d-9740-c1e23fb9ddbc/Untitled.png)

이렇게 실행하게 되면 a 가 10이고 b가 5인 상황이다.

add10 = add(10) 을 하게 되면 , add(10) (=  function(a) {} 부분에서 a가 10, b 는 값 없으니까 0. 따라서 리턴값은 10 )

예시2 ) 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/1add9bf6-34b5-4760-9bf8-31bb9fb75cc3/Untitled.png)

---

## curryr 함수와 curry

커리 : 매개변수를 왼쪽부터 순서대로. curryr : 매개변수를 오른쪽부터 순서대로 인자를 적용하기

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/a209019a-f1f8-4234-ad68-149b78a1f126/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/b8d1491d-21d0-4ce9-8a0c-47a31614eafa/Untitled.png)

⇒ 나중에 들어온 게 첫 인자가 되고,

 처음에 넣어주는 인자는 10

---

## get 함수

생김새 :매개변수로 obj(객체) 와 key 를 받음

사용처: 리턴할 때 객체가 null 일때는 undefined 로 에러를 방지해주는 함수(안전하게 get 해오도록 )

![위의 두개와 아래 한개는 같은 코드임](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/9ebe68ae-f3bd-40c9-a437-56addc686c40/Untitled.png)

위의 두개와 아래 한개는 같은 코드임

⇒ get 을 curry 로 리팩토링

![이렇게 하게 되면 이름 자체로 접근을 할 수 있음 (curryr )](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/d2c45f96-cfe7-47c2-abae-451eb3e60aca/Untitled.png)

이렇게 하게 되면 이름 자체로 접근을 할 수 있음 (curryr )

⇒  get curry 를 사용해서 map 함수 리팩터링

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/9ee062e5-b0a5-4376-9526-a09f6cfbc121/Untitled.png)

---

## reduce 함수

축약하는 함수: 배열로 들어왔지만, 나갈때는 객체 한개를 반환하는 등 형태가 다르도록 세팅

쓰임새: 첫번째 인자:  배열 값 , 두번째 인자: 실행할 함수 세번째: 시작index

생김새: 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4ef0da9a-5d8f-468f-80ba-8010438341dc/Untitled.png)

⇒ 리팩토링

# TS- Git 의 기능들

## git 코드리뷰 하는 방법

깃헙 pr 을 날리면서 코드를 리뷰한다.

방법 : 

1. 리뷰하고자 하는 pr 상단의 file changes 클릭
2. 리뷰하고자 하는 코드의 옆에 + 버튼 눌러서 comment 를 남겨주면 된다!
- 코드리뷰 도중, 상대방의 pr 을 내 로컬에서 실행해야 하는 경우 :

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/784ac4e8-d100-4534-a772-f03aade22c64/Untitled.png)

## 레퍼런스
[[Git 사용법 정리](https://velog.io/@backtony/git-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC)](https://velog.io/@backtony/git-사용법-정리)