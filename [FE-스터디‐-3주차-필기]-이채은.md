# FE 4주차 스터디 정리

FEConf  강연명 : [컴포넌트 다시 생각하기] / 발표자: 원지혁 ( 당근마켓 full stack dev )

## 1. 리액트 컴포넌트 바라보기

- 리액트의 의존성에는 무엇이 있는가 (= 리액트 컴포넌트를 위해 필요한것  )
    - props , hooks 를 통해 컴포넌트를 구성 (기능적 분류)
    - (= import 해서 사용하는 모든 것들)
        - css
        - 특정한 커스텀 로직 ( 컴포넌트에 사이드 이펙트 주는 로직)
        - 전역 상태 ( 로그인 정보 , url 표현 )
        - 리모트 데이터 스키마 (= Json 데이터를 받는 그릇)
            
            ⇒ 스키마 : 데이터를 받는 그릇,  원격(api 서버) 에서 내려주는 데이터  잘 받도록.
            
            ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/ebf2a493-d630-4dbd-bc1d-d57360bd0da9/Untitled.png)
            

- React 컴포넌트에 새로운 정보를 추가할 때 필요한 것
    
    → props 와 hook 재설정 
    
    <기존에 props 사용 방법>
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/b35a151f-316e-4976-9099-106eaf8085fb/Untitled.png)

→ 이를 통해 알 수 있는 것: 리모트 데이터 스키마가 가지고 있는 숨은 의존성 : 루트 컴포넌트 

( 왜냐면, 새로운 컴포넌트를 추가하면, 다른 컴포넌트들에도 표시해줘야 하기 때문 )

## 2. 리팩토링 규칙 1: 함께 두기 ( Co-locate)

> 비슷한 관심사라면 가까운 곳에 위치시키기
> 

1. 스타일과 로직 ⇒ 컴포넌트 안에 내제시키기 
    
    ex. 
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/66f5a30d-6167-4a56-bb2f-c749f579d76e/Untitled.png)
    
    or 같은 폴더 내에 다른 파일로 관리하는 것도 좋음
    
2.  props 를 통해 데이터 id 를 주고 받도록 하기.
    
    → 루트 컴포넌트에 의존하지 않고, 작업하고 있는 컴포넌트에서 바로 데이터를 받아올 수 있음.
    

(before) 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/500f94ba-d8b2-46e3-ac80-987e2e50af25/Untitled.png)

(after)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/af7d500a-3733-41fc-abd1-bec460323a47/Untitled.png)

## 3.리팩토링 규칙2 : 데이터를 ID 기반으로 정리하기(데이터 정규화)

(before) 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/60d3e73c-d8c6-496e-8761-28efd423e9d5/Untitled.png)

(after)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/da557b1c-c601-4b9c-9c3a-b62da93d891f/Untitled.png)

- 이러한 행위 : 데이터 normailzation
- normailzation를 도와주는 라이브러리 패키지 :

```jsx
$ yarn add normalizr
```

- 정규화된 데이터를 사용하는 방법 :  ( 특정 컴포넌트가) 사용하는 모델을 정확히 알고 있어야 특정 객체로부터 데이터를 가지고 올 수 있음.
- 최종적 데이터 흐름
    - 상위 컴포넌트로부터 글로벌 ID 를 받게 되고 , 데이터 저장소에 해당 데이터를 요청. 없는 경우 GOI 를 통해 api 서버에 연결.
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/7186af43-dbf6-438d-8eb2-5cb086d8c18f/Untitled.png)
    
- 전역객체 식별 (GOI)
    
    #1.GOI 활용사례 : 전역 ID → 모델명말고 아이디로 특정 객체를 식별할 수 있음.  
    
    #2. GOI 활용 사례 : Refetch 함수 사용 
    
    - 어느 컴포넌트이든 상관없이 새로고침 기능을 구현해 낼 수 있음.
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/c7073a0d-0504-4c85-89b1-31a00e89df7f/Untitled.png)
    

---

## 4.리팩토링 규칙 3: 이름짓기

> 의존한다면 그대로 드러내기
> 

1. 여러개의 데이터를 한번에 받아옴. 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/7dec9576-d439-46f3-be36-cfc96c74eac3/Untitled.png)

2. 데이터의 이름을 조금 더 직관적으로 변경. 어떤 모델을 사용하는지는 고려안함 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/83159786-d984-4bb0-80bd-120a61677122/Untitled.png)

3. 의존하는 모델에 따라 이름 구분해서 지어줌 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/9d8dac69-f4eb-47b3-8b6c-6fb84268447b/Untitled.png)

![모델 분리까지 시킨 최종 형태 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/6bb0fcab-869e-4ddb-b611-7981b0e5ec03/Untitled.png)

모델 분리까지 시킨 최종 형태 

---

## 5.리팩토링 규칙5: 컴포넌트의 재사용

- 유지보수 하기 편한 재사용을 하려면? : 변경될만한 부분을 예측한다.
- 리모트 데이터 스키마 의 변화에 대응해야함
- 예시상황 : 서로 다른 모델을 사용하지만, 생긴 건 비슷한 두 컴포넌트…

![왼: user model 과 image model | 오: page model 과 image model ](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/e86da9f8-4234-4ff7-99ce-0f9360a7810c/Untitled.png)

왼: user model 과 image model | 오: page model 과 image model 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/f3450bed-1343-4fbd-95fa-168e43326a4f/Untitled.png)

<aside>
📌 함께 변해야 하는 것과 따로 변해야 하는 것 구분하는 방법 :

                                        **“모델 기준으로 컴포넌트 분리하기”**

</aside>

- 상세 구현 코드
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/337c4815-24cd-49a8-b949-0b2c4284d671/Untitled.png)
    
- 최종정리
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/7f7a641c-38de-4c06-96b6-7d49f5be536b/Untitled.png)
    

---

요즘 유행하는 기술 : GraphQL

한마디 : “ 관점이 기술보다 중요하다. “  : 컴포넌트를 바라보는 방법 ! 어떤 파일이 바뀌고, 스스로의 코드 설계를 좀 더 제대로 확인해보는 경험 등이 중요함.

[[[A3] 컴포넌트, 다시 생각하기](https://youtu.be/HYgKBvLr49c?feature=shared)](https://youtu.be/HYgKBvLr49c?feature=shared)
