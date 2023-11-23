# FE 8주차 스터디

# 🍀HTTP 특징

### 1.HTTP

- 서버간에 데이터를 주고 받을 때도 대부분 http 로
- TCP 기반 프로토콜을 사용한다]
- 특징
    - 클라이언트- 서버 구조
    - 무상태 프로토콜 ( 스테이스리스 ) 지향, 비연결성
    - 단순한 확장 가능
    - http 메세지

### 2.클라이언트- 서버 구조

- Request - Response 구조
    - 클라이언트 : 서버에 요청 보냄
    - 서버 : 요청에 대한 결과 만들어서 응답 보냄

### 3.무상태

- stateful : 상태를 유지
    - 서버가 클라이언트의 문맥을 보존하는 것
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/edbc45ed-893e-4dd5-82b4-a40107603e00/Untitled.png)
    
- **stateless ( 무상태 )** : 클라이언트의 응답을 유지하지 못함
    - 따라서, 클라이언트가 본인의 응답을 계속 누적해서 response 보낼때마다 누적해서 보내줌
    - 중간에 다른 점원(관리자) 로 바뀌어도 됨
        
        (= 무상태는 응답 서버를 쉽게 바꿀 수 있음 )
        
    
    ![단점 : 클라이언트가 데이터를 너무 많이 보내야 함](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4305cc96-d9ed-4565-be4d-464869692303/Untitled.png)
    
    단점 : 클라이언트가 데이터를 너무 많이 보내야 함
    
    결론: 상태유지는 최소한으로만 사용하기
    

### 4.비연결성

정의: 요청- 응답 필요할 때만 클라이언트- 서버 연결됨 

단점 : TCP/IP 연결을 또 새로 맺어야함 (=3way hs 시간 추가됨)

![⇒ 과거의 형태](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/e110d940-43ab-4c36-b571-81c478174ca9/Untitled.png)

⇒ 과거의 형태

![⇒ 현재의 형태
지속연결을 사용한다
( 몇 초 연결이라던지 이런식으로)](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/0bcdf399-6dcc-44e7-918b-0909333a57d6/Untitled.png)

⇒ 현재의 형태
지속연결을 사용한다
( 몇 초 연결이라던지 이런식으로)

### 🌟5.HTTP 메세지 🌟

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/34473321-de6d-418f-8526-155237bb5227/Untitled.png)

## 1.시작라인

**<클라이언트(요청 메세지)>**

![요청 대상 = path ( 주로 절대경로 : ‘/’ 사용 )](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/53d712f4-7b76-4724-9154-d08018acb0ee/Untitled.png)

요청 대상 = path ( 주로 절대경로 : ‘/’ 사용 )

**<서버(응답 메세지)>**

![status code : 에러 ( OK : 이유문구 )](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/f14705cb-7207-4276-97a3-efca51e04b2b/Untitled.png)

status code : 에러 ( OK : 이유문구 )

## 2.헤더

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/0059184e-7719-4967-9b3d-6a612190f626/Untitled.png)

## 3.메세지 바디

- 실제 전송할 데이터

### 6.HTTP 메서드의 속성

1. 안전 : 호출해도 리소스가 변경되지 않는다
2. 멱등 : n 번 호출해도 그 결과가 똑같다. ( POST 빼고 )
    
    ⇒ 자동 복구 매커니즘 ( 같은 행위를 두번 해도 괜찮음 )
    
    ( 멱등은 외부 요인으로 중간에 리소스가 변경되는 것까지는 고려하지 않음 )
    
3. 캐시가능 : 응답 결과 리소스를 캐시해서 사용해도 되나
    
    ⇒ 캐시 : get , head 정도만 사용함
    

---

# 🍀API 설계

1️⃣**URL 설계**

- 핵심: **리소스 식별**
    - 리소스 : 명사
    - ‘리소스’만 식별하면 되고 동사(행위)는 리소스가 아님
        - 행위는 어떻게 구분할까? ⇒ http 메서드가 이 역할을 해준다.

 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/b4fbfb54-2eef-41b2-8493-c14613e53116/Untitled.png)

**HTTP 메서드**

post : 무조건 데이터를 담아서 클라가 서버에게 줘야함. 이 데이터를 처리해줘 라는 의미임

put :파일을 폴더에 넣는거랑 유사함 ( 있으면 덮어쓰기 )

patch : 일부분만 수정

---

2️⃣ API method

## 🌟GET 메서드

주기능 : 리소스 “조회” (ex. 회원 조회 )

방법:

- 서버에 전달하고 싶은 데이터를 query (쿼리 파라미터, 쿼리 스트링) 을 통해 전달함
- 메세지 바디를 사용해서 데이터 전달 가능하지만, 권장 X

형태: 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/be7a87cb-96d8-4777-a468-3cd35fee5616/Untitled.png)

GET 의 response :

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/919bcf00-f2b7-4daa-8780-9d01a555d277/Untitled.png)

## 🌟POST 메서드( 만능.. 조회만 하는거 빼고는 거의 post )

- 클라이언트→ 서버로 (**바디부분에**) 데이터를 담아서, 이 데이터를 처리해달라고 요청하는 것
- 신규 리소스 등록에 많이 사용함
- 그 외에도, 폼 내용 처리, 게시판 글쓰기.댓글달기, 기존 자원에 데이터 추가 할 때 많이 사용함

ex) 

![클라이언트 → 서버 
/members 로 POST 형태로 “바디” 에 데이터를 넣어서 전달](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/077c6062-2b3a-4d88-bfbe-d6cda5bdda44/Untitled.png)

클라이언트 → 서버 
/members 로 POST 형태로 “바디” 에 데이터를 넣어서 전달

![서버 내부 로직에 해당 데이터들을 적용/처리 한다. 이 예에서는 신규 리소스를 등록한 것이기 때문에, 신규 리소스 ‘식별자’ (/100) 이 뒤따라 붙](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/5c1e40e3-c9f9-452c-8ead-b4306da62703/Untitled.png)

서버 내부 로직에 해당 데이터들을 적용/처리 한다. 이 예에서는 신규 리소스를 등록한 것이기 때문에, 신규 리소스 ‘식별자’ (/100) 이 뒤따라 붙

![결론: 클라이언트가 받는 응답패컷 내부 데이터들](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/49257485-e96c-4c48-aaf1-c0676ba4937c/Untitled.png)

결론: 클라이언트가 받는 응답패컷 내부 데이터들

- 사용처 정리2
    1. 새 리소스를 생성
    2. 요청 데이터 처리  ( 서버에서 큰 변화가 일어나는 경우 : POST 를 사용한다 )
        
        ⇒ 내부 서버에서 로직이 복잡할 때는 추가적으로, 동사의 url 을 추가로 붙이기도 함 ( = Controll url )
        
    3. 다른 메서드로 처리하기 어려운 경우 ( GET 메서드를 사용해서 데이터를 넘기기 어려운 경우( 쿼리 스트링, 쿼리 파라미터 외에 .. )

## 🌟PUT 메서드

정의 : 리소스를 **완전히** 대체 ( 덮어쓰기 )

- 어떤 리소스를 완전히 대체할지 클라이언트가 알고 있음
    
    ( = 클라이언트가 리소스를 식별할 수 있음. ) - post 와의 차이점
    
- 리소스 없는 경우 → 신규 리소스 make

![username 필드를 안보내면, 기존에 것까지 아예 삭제되어버린다](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/7fd486d9-098d-44ec-971f-eb9a3080be5a/Untitled.png)

username 필드를 안보내면, 기존에 것까지 아예 삭제되어버린다

⇒ PUT 은 리소스를 수정하는 게아니다! 

## 🌟PATCH 메서드

리소스를 부분변경하는데 사용

(PUT 의 불편함을 해결하기 위해 사용)

(cf. fetch 가 지원이 안되는 서버 ⇒ post 를 사용한다. )

## 🌟DELETE 메서드

리소스 싹 다 제거 ( 특정 식별자의 리소스 제거 가능 )

---

3️⃣ **활용예시** 🌟

클라 → 서버 데이터 전송

**데이터 전달 방식 크게 2가지**

1. 쿼리 스트링 (’ ?’ 랑 키벨류로 이루어짐) , 정렬필터(검색어) :: 주로 GET 의 전달방식
2. 메세지 바디를 통한 데이터 전송 :: POST, PUT, PATCH

---

1. 정적 데이터 조회 ( = 쿼리 파라미터 미사용 )
    - 이미지, 정적 텍스트 ( 쿼리 파라미터 말고 그냥 리소스 경로만으로 단순하게 조회 가능 )
2. 동적 데이터 조회 ( = 쿼리 파라미터 사용 )
    - 검색 or 게시판 목록에서 필터링 할 때 ( 조회 조건을 줄여주는 필터 )
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4a96128e-68a9-4946-930d-1f62fad9a1ea/Untitled.png)
    
3. HTML form 데이터 전송
    
    1.<post>
    
    - form 메세지를 읽어서.. http 메세지를 만들어서 서버에게 넘김
    - 쿼리 파라미터와 유사한 형식을 띄는데, 이를 http body 에 넣어서 데이터 전송 ( 그래서 그 전에 Content-type: application~ 라고 작성해주는 것임. )
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/47ab5a37-045c-4b5f-ac6c-b3aec64e4cd5/Untitled.png)
        
        ![한글 있으면 영어로 인코딩 되어서 들어감](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/e13a6ca5-7008-4788-9ddc-6902f06d39db/Untitled.png)
        
        한글 있으면 영어로 인코딩 되어서 들어감
        
    
    2.<get>
    
    - 쿼리 파라미터에 아예 넣어버림 ( 조회에서만 가능. 생성이나 변경 불가 ! )
    - 특이사항 : 인코딩 타입 설정 부분이 존재함
        
        ![그래서 응답 패킷의 content-type 도 이렇게 다르게 생김](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/8e49f38e-ffc6-44e1-a54a-25e167d17bab/Untitled.png)
        
        그래서 응답 패킷의 content-type 도 이렇게 다르게 생김
        
        ⇒  주로 binary data 들을 보낼 때 사용함 (바이트로 되어있는 파일까지 전송해야할 때)
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/979073ab-3e2a-4d5a-836c-378439b95c20/Untitled.png)
        
4. HTTP API 데이터 전송 ( form 이 아닌 일반적인 모든 통신 )
    - 클라 → 서버로 데이터 바로 전송할 때 : http 메세지를 내가 직접 만드는 것임
    - post, put, patch : 메세지 body 를 통해서 데이터 전송
    - get : 조회할때는 항상 쿼리 파라미터만
    - content-type:  application/json ( JSON 이 표준임 )

---

3️⃣**HTTP API 설계 예시2**

1. **POST  기반 데이터 설계 예시**

![회원 단건 조회 
회원 삭제도 단건으로 가능
”회원 (일부정보만) 수정” : PUT , PATCH, POST 3가지로 구현이 가능한데..
⇒ 정석: PATCH 사용 // 게시글 내용을 전체를 다시 서버에 보낼 떄 같은 경우 ⇒ PUT  // 다 애매할 때 POST 를 사용](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/8d2a3936-6742-402a-aafa-b60cd0a29797/Untitled.png)

회원 단건 조회 
회원 삭제도 단건으로 가능
”회원 (일부정보만) 수정” : PUT , PATCH, POST 3가지로 구현이 가능한데..
⇒ 정석: PATCH 사용 // 게시글 내용을 전체를 다시 서버에 보낼 떄 같은 경우 ⇒ PUT  // 다 애매할 때 POST 를 사용

![POST 를 사용하는 경우 :새로운 리소스의 식별자(id url ) 를 서버가 만들어줌. 그리고 클라로 줄때 , location 에 해당 식별자를 알 수 있게 해줌](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/bfdc7a8e-b1b4-4800-8fd6-c131b05e9f3e/Untitled.png)

POST 를 사용하는 경우 :새로운 리소스의 식별자(id url ) 를 서버가 만들어줌. 그리고 클라로 줄때 , location 에 해당 식별자를 알 수 있게 해줌

**2. PUT 기반으로 설계 예시**

⇒ 파일 관리하는 상황에서 주로 PUT 메서드 사용

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/10b13694-48ff-4bb5-970e-76186307c870/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/3adf9f70-9ca4-4f7b-91b3-a67006066a3f/Untitled.png)

파일 리소스 등록할 때 : POST 를 쓰고 있음

( 클라이언트가 리소스 url 을 알고 있어야함 )

포스트 : 클라이언트 → 서버 

풋 : 리소스 url 을 다 알고 ( 클라가 등록될 url 을 다 알고 있어야함 . 그리고 클라가 등록을 해줌. 서버는 그냥 온 대로 해줌 . ( 스토어) 

1. **HTML FORM 사용**
    
    ⇒ get, post 만 지원
    
    - Form 을 처리하는 방법은 2가지가 존재함 (회원등록 submit 버튼 눌렀을 때 향하는 주소  = 회원 등록 폼 제출 주소)