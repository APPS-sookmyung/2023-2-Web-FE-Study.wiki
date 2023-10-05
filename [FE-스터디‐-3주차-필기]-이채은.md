1.로컬 스토리지 만들기

- 로컬 스토리지 : url 별로  {key value }형태로 데이터를 저장해준다.
- del 키 ⇒ 로컬스토리지

< 로컬 스토리지로 url 에 데이터 쌍 저장하기 >

localStorage.setItem ()

localStorage.getItem () ← 키 값으로 가지고 오기

---

상태관리 = 클라이언트들과 인터렉트 하는 것 ( 객체를 사용 )

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/553f8470-2be3-48be-90ea-bfb0593d04b1/Untitled.png)

- .classList 메서드
- .contains() 메서드
- .dataset 메서드 ⇒ html 파일 내에 id 값을 data- ~ 형태로 줬을 때, 해당 요소에 접근하기 위해 사용하는 메서드
    
    ex. 
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/eeac5fa8-8f46-46e3-b00e-aeee1c2286f6/Untitled.png)
    

---

토글 버튼 구현 : 클릭할때마다 상태가 변할 수 있도록 하기

→ 불린 값 응용!

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/065c6bd1-dcc0-4e7a-af18-60ee8ee24c67/Untitled.png)

설명 : 초기 상태(입력/ 클릭 하지 않은 상태 ) 일때는 undefined 상태라서, 이게 false(!) 가 되면 true 값이 binding 된다.

---

리팩토링 :

(1) 같은 기능을 수행하는 건데 다른 메서드를 사용해서 구현했을 때 , 메서드 통일하기 

(2) 이벤트 리스너 한군데에서 관리하기 

-메서드 넣고 , 초기화 하는 부분에서 호출

(3) 최대한 한 파일에는 객체가 한개만 있는게 좋음 

→ 파일을 분리해보자 

- QuarySelector 경우 → util 로 분리해서 써보기
    - 해당 파일을 외부에서 사용가능 하게 하려면 export 코드를 작성해줘야함.
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/23783c5b-045e-4a36-bf3c-4d812688285b/Untitled.png)
    
    - 사용할 곳에 임포트 필수
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/8ce82e63-94e0-4be3-a3d1-4372f7b9ee69/Untitled.png)
    

- 기능의 경우 → 파로 적절한 폴더를 만들어서 관리해주기
    - 따로 분리한 파일 ( 근데 여기서는 왜 마지막 줄에 저렇게? )
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/5a331dee-46f6-40e9-b4a9-365dca16e450/Untitled.png)
    
    - 사용할 파일에 import 는 똑같이
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a8c98cdd-32ea-4a63-8a36-1658fd0a9fc5/894964df-302f-43a8-9077-066980c3dc82/Untitled.png)