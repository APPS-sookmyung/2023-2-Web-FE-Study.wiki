# HTTP 기본 개념강의 1강

# 인터넷 네트워크

IP ( 인터넷 프로토콜)

- 정의: IP 주소 데이터를 전달하는 규칙
- 클라이언트가 IP 주소를 부여받아야함 ( 서버도 IP 주소가 있음 )
- IP 패킷: 전송데이터 + 출발지IP + 목적지 IP
- IP 패킷을 인터넷 망에 던지면, IP(프로토콜) 에 따라 미션수행완료
- IP 의 한계 :
    - 비연결성(대상 서버의 컴퓨터가 꺼져있거나 이럴 수도 있음)
    - 비신뢰성 ex1. 패킷 소실 위험성 있음: 노드가 갑자기 꺼져있다던가
        
                       ex2. 패킷 전달 순서가 제대로 지켜지지 않는 문제 발생 가능
        
    - 프로그램 구분의 어려움

TCP

- 정의: 전송 제어 프로토콜
- 특징 ( IP 의 문제점 해결 )
    - 연결지향 ( 꺼져있는지 아닌지 알 수 있음 ) : 3-way handshake
    - 데이터 전달 보증 ( 패킷 누락 시 알 수 잇음 )
    - 순서보장

- 인터넷 프로토콜 스택의 4계층
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/14f59887-175e-4a82-84a3-dfcbbb5f9472/Untitled.png)
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/a69c977e-3675-4967-9700-b0294372292c/Untitled.png)

- TCP 세그먼트 : “ 출발지 PORT +목적지 PORT +전송 제어+순서 +검증정보 “
    
                             데이터를 direct 하게 감쌈
    
    1.연결지향
    
    SYN
    
    SYN + ACK
    
    ACK + ‘데이터 전송’ 수행
    
    서버, 클라이언트가 모두 서로를 신뢰할 수 있음
    
    2.데이터 전달 보증
    
    클라이언트가 데이터 전송하면 서버에서 응답해주는 것을 받는 것으로 보증받을 수 있음
    
    3.순서보장
    
    서버에서 ‘틀린 순서부터’ 뒤에 있는거 다시 보내라고 클라이언트한테 ‘재요청’
    

UDP ( TCP 랑 같은 계층임 )

- 정의: 사용자 데이터그램 프로토콜
- IP 와 거의 똑같은데, PORT 가 존재
    - PORT : 내 IP 로 여러개의 패킷이 올때 프로그램을 구분하기 위해 사용한다.

PORT

- 한번에 두개 이상의 패킷을 받아야 하는 경우
- 패킷 안의 어플리케이션(프로세스)을 구분하기 위해 PORT

DNS ( domain name system )

- 전화번호부 같은 기능을 함 ( 도메인 명 - IP 주소 map )
- 클라이언트가 도메인 명으로 search  → DNS → 목표지로 연결

## 총정리
![IP : 아파트 , PORT: 동, 호수](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/2f36703b-429c-4ddd-8b91-aedf25d71876/Untitled.png)

IP : 아파트 , PORT: 동, 호수

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/93a77802-6ddf-4355-94aa-002a529f7b80/Untitled.png)

--------
# 함수형 프로그래밍 섹션0

1.순수함수

- 동일한 인자를 주면 동일한 결과를 내야함
- 부수효과 : 리턴값을 반환하는 것 외에 함수 내부에 영향을 미치는 것

→ 함수형 프로그래밍에서는 객체로 데이터를 주고받을 때 : 기존 거 가지고 있고, 새로운 거 복사해서 또 가지고 있고

2.일급함수

- 함수를 인자로 넘겨서 사용하는 것. ( 함수를 값으로 만들어서 전달해버리기 _

3.요즘 트렌드

- 실시간성 강조
- 동시성 ( 비동기, CSP )
- 고가용성 ( 죽지 않고 서비스를 업데이트 하고 배포하는 것 )
- 대용량, 정확성
- 복잡도
- 생산성 높이기 가 제일 중요함

-----
1. 비동기 처리란

- 비동기적: 먼저 ‘실행된’ 코드의 작업이 끝나기 전에 더 나중에 실행된 코드의 작업이 끝날 수 있는 처리방식.

⇒ 따라서, 코딩에서 먼저 실행될 것이라고 생각했던 코드보다 더 선행되 서 실행되는 부문이 있을 수 있음→ 에러요인

2. JS는 ‘single thread’ 이다. 라는 것의 의미

- JS 를 실행 시키는 엔진을 ‘js engine’ 이라고 하고, 이렇게 생김.

![메모리 부분과 Call stack ‘ 딱’ 두가지로 구성되어 있음. Call stack 은 stack 자료구조를 가지고 있으므로, FILO 구조를 따르고 있음. 즉, 한번에 한가지의 일만 수행할 수 있는 구조](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/830ee005-9990-45dd-bdc6-259586eabd02/Untitled.png)

메모리 부분과 Call stack ‘ 딱’ 두가지로 구성되어 있음. Call stack 은 stack 자료구조를 가지고 있으므로, FILO 구조를 따르고 있음. 즉, 한번에 한가지의 일만 수행할 수 있는 구조

⇒ 이렇게 동기적으로 처리하는 것이 맞아보이는 js 엔진이 어떻게 일들을 비동기적으로 처리할 수 있는가 ? → “js 를 실행하는데 엔진 ‘외에도’  엔진 밖에서도 js 실행에 관여하는 요소가 존재하기에 가능.”

3.  JS 가 ‘sinlge thread’ 임에도 작업들을 비동기적으로 처리하는 이유

⭐JS 를 실행하는데 엔진 밖에서도 작용하는 요소들이 있다. 거기엔, **Web ApI, Task Queue, Event Loop** 이 존재한다.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/cc8de56d-9065-45a5-af05-e036a5e08e9d/Untitled.png)

⭐ 1. call stack 에서 ‘요청+ 요청관련callback’  을 WebAPI 에 전달  (동기적 )

➕ call stack 에서는 WebAPI 에 전달하기만 하면 바로 stack 에서 삭제

⭐ 2. WebAPI 는 ‘요청을 수행완료’ 하고, **수행완료한** ‘요청관련 callback’ 을 callback queue 에 전달 (비동기적)

→ 요청을 수행하는 동안 , call stack 에서는 계속 WEBAPI 로 요청을 전달하고 있는 것임. 그리고 WEBAPI 는 비동기적으로 일을 처리하기 때문에, 먼저 들어온 것과 이번에 새로 들어온 것 모두 같이 수행→ 빨리 끝나는 것부터 callback을 큐로 넘겨줌

 ⭐ 3. Callback Queue 에서는 WebAPI 로부터 callback 을 받아서 queue 에 이를 저장한다. 그리고 , “call stack” 에서 stack 이 비게 되는 순간, queue 에 있는 모든 작업을 call stack 에 옮긴다. ( queue 에는 비동기 결과가 담겨있고, 이 비동기 결과를 stack 에 뿌려주니까, 뿌려지는 과정에서 single thread 가 비동기적으로 처리한 것 같은 형태를 보이는 것. )

4. JS 에서 비동기적 처리를 사용하는 ‘이유’ 

- 비동기 처리의 장점: 무거운 작업이 만약 중간에 끼어 있을 때, 하염없이 그 작업만 수행하는 것이 아니라 다른 자잘한 것들을 먼저 처리해주면서 효율성 증진
- JS 에서 비동기 처리를 사용하는 이유: 예를 들어 설명해보자!
    
    → 블로그를 작성하는데, 글을 쓰는 페이지를 불러오는 거나, 깔아놓은 브금을 실행하는 기능들은 모두 작은 작업에 속한다. 그리고 비디오를 불러와서 실행하는 것은 무거운 작업이라고 하자.
    
    만약, 코딩 순서가 글 쓰기→ 영상 틀기 → 노래 틀기 이고, 이 블로그를 첫로딩 하는 상황을 가정하자.
    
    동기적이라면, 노래는 영상이 틀어질 때까지 나오지 않는다.
    
    여기서 비동기적으로 이를 처리한다면, 글 쓰기와 노래 기능은 바로 구현되어 보이고, 영상 보기 기능만 조금의 추가적인 로딩시간을 기다린 후에 구현된 것을 볼 수 있다. 
    

5. JS의 비동기 처리 방식

비동기적으로 JS 를 처리하기 위해 총 3가지 방법이 존재. 가장 많이 쓰는 것부터 나열하겠음 (발전과정은 321 이지만.. )

1. async/await

- 비동기 작업을 수행하는 ‘객체’

![async : 함수의 선언자 function 앞에다가 작성
await : js 가 promise 를 실행해서 그 결과를 받아올 때까지 기다림](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/59af5300-7742-4983-a5f8-f81d3967dd52/Untitled.png)

async : 함수의 선언자 function 앞에다가 작성
await : js 가 promise 를 실행해서 그 결과를 받아올 때까지 기다림

![async : “ 이 함수에는 비동기적으로 실행되는 작업이 포함되어 있다” 를 알려줌
await : 비동기적 실행이 필요한 부분들](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/b9e2b8fa-0038-423d-bf43-4c1017d2ab50/Untitled.png)

async : “ 이 함수에는 비동기적으로 실행되는 작업이 포함되어 있다” 를 알려줌
await : 비동기적 실행이 필요한 부분들

2. promise

- 비동기적 처리를 도와주는 ‘객체’
- 객체이기 때문에, 사용 전 생성자 호출을 해줘야하는데, 이때 매개변수 안에 (async 같은) function 그리고, 그 function 안에 매개변수로 resolve callback( await ) 과, reject callback( await 한거 실행할 때 에러나면 실행할 구문 ) 으로 구성되있음

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/96dab184-246c-40c9-a297-6cc80eeb3b26/Untitled.png)

- .then() : 앞의 데이터를 받아온 ‘다음’ 이후의 것을 그걸 사용해서(chaining) 실행해라
- .catch() : 앞의 데이터 중 ‘error’ ‘만’ 받아와서 그 에러값으로 특정 callback 구현

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/4ac01094-232e-47be-bc2d-7a617b8d3098/Untitled.png)

---

⭐Promise 를 사용할 때의 구조 (정리)

![Promise 메서드는 ‘반드시 promise 를 return’  한다.
resolve 는 내부( 결과값이라고 주석되어 있는 부분) 에는 성공 시, return 값
reject 의 내부에는 실패시, return (에러값 리턴) 값을 작성한다.

그리고 사용할 땐, 객체를 메서드처럼 생각하는 js 의 특징 덕에, ‘.then’ 과 ‘.catch’ 로, 해당 성공/실패 시 반환받는 반환값으로 또 다른 새로운 일을 해낼 수 있다. 

⇒ 비동기 처리 방식이잖아 ! 그래서 myPromise f를 사용하는 애들은 모두 순서가 따로 지정되어 있지 않고 모두 한번에 서버에 요청을 보내게 돼. 여기서 promise 는 처리해줄게 라는 진동벨을 주는거야. 나머지 이게 없는 함수부분들은 위에서부터 순서대로 처리되지만 promise 가 붙는 순간 아니야. 순서 없이 모두 한번에 처리하는 거야. ( promise, async await 다. 단지 이들은 리스폰스 상태가 fulfill 일때를 기다렷다가 function 이 실행되는거야. 그 전에 예약벨 받고 )](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/0b06c09e-9aca-4cf4-8eab-faa690cc4df1/Untitled.png)

Promise 메서드는 ‘반드시 promise 를 return’  한다.
resolve 는 내부( 결과값이라고 주석되어 있는 부분) 에는 성공 시, return 값
reject 의 내부에는 실패시, return (에러값 리턴) 값을 작성한다.

그리고 사용할 땐, 객체를 메서드처럼 생각하는 js 의 특징 덕에, ‘.then’ 과 ‘.catch’ 로, 해당 성공/실패 시 반환받는 반환값으로 또 다른 새로운 일을 해낼 수 있다. 

⇒ 비동기 처리 방식이잖아 ! 그래서 myPromise f를 사용하는 애들은 모두 순서가 따로 지정되어 있지 않고 모두 한번에 서버에 요청을 보내게 돼. 여기서 promise 는 처리해줄게 라는 진동벨을 주는거야. 나머지 이게 없는 함수부분들은 위에서부터 순서대로 처리되지만 promise 가 붙는 순간 아니야. 순서 없이 모두 한번에 처리하는 거야. ( promise, async await 다. 단지 이들은 리스폰스 상태가 fulfill 일때를 기다렷다가 function 이 실행되는거야. 그 전에 예약벨 받고 )

3. callback

- 어떤 ‘메서드’ 내에서 **호출**되는 함수 → 유지 보수 어려움

---

추가적으로 조사한 것 : 비동기 처리에서 순서 정하기

[[JavaScript Async/Await (비동기 함수와 실행 순서)](https://ttum.tistory.com/33)](https://ttum.tistory.com/33)

→ async, await 추가 설명 포함

## **결론**

JS 는 single thread 라서 원래는 동기적으로 일을 처리해야함. 하지만 여러가지 단점들 때문에 일부러 비동기적으로 처리하도록 조작함.

그 과정에서 callback 함수 사용 promise 함수 사용 async /await 함수 사용 을 하면서 이를 해결할 수 있음.

 그리고 이렇게 (코딩 단위에서) 함수를 사용함으로써 비동기 처리가 가능한 이유를 자료구조 측면에서 원리를 살펴보자면, js 가 실행되는데 js 엔진 외에도 외부적인 도움이 있기 때문임. ( Web API 나 Callback Queue , Event Loop )

참고자료

[[자바스크립트 싱글스레드인데 왜 비동기적 일까?](https://velog.io/@eamon3481/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%8B%B1%EA%B8%80%EC%8A%A4%EB%A0%88%EB%93%9C%EC%9D%B8%EB%8D%B0-%EC%99%9C-%EB%B9%84%EB%8F%99%EA%B8%B0%EC%A0%81-%EC%9D%BC%EA%B9%8C)](https://velog.io/@eamon3481/자바스크립트-싱글스레드인데-왜-비동기적-일까)

[[왜 비동기적 프로그래밍을 해야하는가?](https://velog.io/@hjkdw95/%EC%99%9C-%EB%B9%84%EB%8F%99%EA%B8%B0%EC%A0%81-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D%EC%9D%84-%ED%95%B4%EC%95%BC%ED%95%98%EB%8A%94%EA%B0%80)](https://velog.io/@hjkdw95/왜-비동기적-프로그래밍을-해야하는가)