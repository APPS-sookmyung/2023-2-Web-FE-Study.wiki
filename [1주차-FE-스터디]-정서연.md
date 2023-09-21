# [2023.09.21] Week 1

---

### 목표

---

바닐라 자바스크립트로 상태관리가 가능한 애플리케이션 만들기

### step1 요구사항 구현을 위한 전략

---

TODO 메뉴 추가

- [x]  메뉴의 이름을 입력 받고 엔터키 입력으로 추가한다.
- [x]  에스프레소 메뉴에 새로운 메뉴를 확인 버튼 또는 엔터키 입력으로 추가한다.
- [x]  추가되는 메뉴의 아래 마크업은 `<ul id="espresso-menu-list" class="mt-3 pl-0"></ul>` 안에 삽입해야 한다.
- [x]  총 메뉴 갯수를 count하여 상단에 보여준다.
- [x]  메뉴가 추가되고 나면, input은 빈 값으로 초기화한다.
- [x]  사용자 입력값이 빈 값이라면 추가되지 않는다.

TODO 메뉴 수정

- [x]  메뉴의 수정 버튼 클릭 이벤트를 받고, 메뉴 수정하는 모달창(prompt)이 뜬다.
- [x]  모달창에서 신규 메뉴명을 입력 받고, 확인버튼을 누르면 메뉴가 수정된다.

TODO 메뉴 삭제

- [x]  메뉴 삭제 버튼 클릭 이벤트를 받고, 메뉴 삭제 컨펌(confirm) 모달창이 뜬다.
- [x]  확인 버튼을 클릭하면 메뉴가 삭제된다.
- [x]  총 메뉴 갯수를 count하여 상단에 보여준다.
- 느낀 점: 지금 하고 있는 프로젝트(Frame) 얼마나 마구잡이로 진행되고 있는지 알 수 있었고, 개발을 하는 것보다 계획을 잘 세우는 것이 더 중요하다는 것을 알게 되었다. 당장 요구사항부터 다시 짜는 걸로!

### form태그

---

입력된 데이터를 한번에 서버로 전송한다. 전송한 데이터는 웹 서버가 처리하고, 결과에 따른 다른 웹 페이지를 보여준다.

폼 태그 동작방법

<img width="426" alt="Untitled" src="https://github.com/APPS-sookmyung/2023-2-Web-FE-Study/assets/70580799/61117b07-cf69-46d8-bc7c-c10b7cc1c0b6">

1. 폼이 있는 웹 페이지 방문
2. 폼 내용 입력
3. 폼 안에 있는 모든 데이터를 웹 서버로 보내기
4. 웹 서버는 받은 폼 데이터를 처리하기 위해 웹 프로그램으로 넘김
5. 웹 프로그램은 폼 데이터를 처리
6. 처리결과에 따른 새로운 html 페이지를 웹 서버에 보냄
7. 웹 서버는 받은 html 페이지를 브라우저에 보냄
8. 브라우저는 받은 html 페이지를 보여줌

폼 태그 속성과 폼을 구성하는 엘리먼트 등은 아래 링크 참고

[HTML : 폼(form) 이해](https://www.nextree.co.kr/p8428/)

### 콘솔로그가 왜 안 찍힐까?

---

<img width="448" alt="Untitled 1" src="https://github.com/APPS-sookmyung/2023-2-Web-FE-Study/assets/70580799/2da0c1df-3714-4e8f-b9f2-dab30d277141">

filter 영역에 값이 있으면 콘솔에 출력된 내용 중에 해당되는 값만 나오게 됨.

→ 공란으로 비워두면 console.log 값이 출력된다.

<img width="446" alt="Untitled 2" src="https://github.com/APPS-sookmyung/2023-2-Web-FE-Study/assets/70580799/74d0be98-db9e-4212-af41-af87187d5f89">

log Level 설정 오류

→ log Level이 기본 옵션(Info, Warnings, Erros)으로 설정되어 있어야 한다. 

### 코드 줄이기

---

DOM 요소를 가져올때 $표시를 변수처럼 사용해서 코드를 줄일 수 있다.

```jsx
const $ = (selector) => document.querySelector(selector);
// document.querySelector("#espresso-menu-form").addEventListener()
$("#espresso-menu-form").addEventListener("submit", (e) => {
  e.preventDefault();
});
```

### innerHTML, insertAdjacentHTML 차이

---

- innerHTML: element  내에 포함된 HTML 또는 XML 마크업을 가져오거나 설정, 변경할 text만 인자로 받음
- insertAdjacentHTML: HTML, XML 같은 특정 텍스트를 파싱 하고, 특정 DOM안에 원하는 node를 추가하며 이미 사용 중인 element는 다시 파싱하지 않음(element 안에 존재하는 element를 건드리지 않음), beforebegin, aftervegin, beforeend, afterend 4개 중 하나와 position과 추가할 text를 인자로 사용
    - ex.
        
        ```jsx
        <!-- beforebegin -->
        <ul>
        <!-- afterbegin -->
        <li></li>
        <!-- beforeend -->
        </ul>
        <!-- afterend -->
        ```
        
- innerHTML은 가급적 사용하지 않는 것이 좋다.
    
    HTML 문자열을 그대로 추가하는 것이기 때문에 보안상의 문제가 있으며 파싱 작업으로 인해 성능면에서도 떨어진다.
    
    대신 textContent와 innerText를 이용하자(중에서도 textContent)
    
    - textContent: 요소 내부에 raw text 값을 사용함으로 파싱성능이 올라가 성능면이나 보안적으로 강점을 갖음
    - innerText: 화면에 보이는 모습의 text를 읽어오고 일반적인 text 값을 사용

참고: [insertAdjacentHTML 과 innerHTML 차이 알아보기](https://chanto11.tistory.com/51)

### return; 과 return

---

return;은 다음 코드를 실행하지 않는 반면 return은 다음 코드를 실행한다.(주의)

### 이벤트 위임

---

개별 요소에 이벤트 리스너(또는 이벤트 핸들러)를 생성하는 대신 상위 요소에만 이벤트 리스너를 생성하고 해당 이벤트 리스너의 어떤 요소에서 이벤트가 발생했는지 조건문을 설정하는 것이다.(쉽게 말하면 이벤트 요소가 없을때 먼저 이벤트를 받을 수 있도록 위임하기)

ex. 메뉴 수정

console을 통해 수정 버튼이 가리키는 버튼 찾기

```jsx
$("#espresso-menu-list").addEventListener("click", (e) => {
    console.log(e.target);
```

<img width="448" alt="Untitled 3" src="https://github.com/APPS-sookmyung/2023-2-Web-FE-Study/assets/70580799/ee2a6a97-41ad-4f36-929f-5b2039d60cae">

수정 버튼을 눌렀을 때만 console 값이 나옴

```jsx
$("#espresso-menu-list").addEventListener("click", (e) => {
    if (e.target.classList.contains("menu-edit-button")) {
      console.log(e.target);
    }
  });
```

prompt에 수정할 메뉴가 뜨게 함 → innerText로 받기

```jsx
if (e.target.classList.contains("menu-edit-button")) {
      // 수정 태그에서 가장 가까운 li태그로 가서 .meun-name을 불러온다
      const menuName = e.target
        .closest("li")
        .querySelector(".menu-name").innerText;
      prompt("메뉴명을 수정하세요", menuName);
    }
```

메뉴 수정 최종

```jsx
if (e.target.classList.contains("menu-edit-button")) {
      const menuName = e.target
        .closest("li")
        .querySelector(".menu-name").innerText;
      const updatedMenuName = prompt("메뉴명을 수정하세요", menuName);
      e.target.closest("li").querySelector(".menu-name").innerText =
        updatedMenuName;
    }
```

### 리팩터링

---

- 리팩터링: 코드에서 중복을 줄이고 가독성을 높여주기 위한 작업(주의: 리팩터링 하나 하고 난 이후 기능이 정상 작동 하는지 꼭 확인)
- 기능 구현 후 리팩터링 습관화 하기
- 리팩터링을 하거나 새로운 기능을 추가 했을때 기존 기능이 정상적으로 빠르게 확인하기 위해 테스트 코드가 필요하다.(실제 서비스에서 유용)
- 구현하고 있는 코드 말고는 접어두고 어떤 함수를 사용했는지 한눈에 볼 수 있게 하면 좋다.
- 가독성 높이기
    - 함수 만들기
        
        코드를 다 읽지 않아도 함수명으로 바로 파악 가능
        
        ```jsx
          const updateMenuName = (e) => {
            const $menuName = e.target.closest("li").querySelector(".menu-name");
            const updatedMenuName = prompt("메뉴명을 수정하세요", $menuName.innerText);
            $menuName.innerText = updatedMenuName;
          };
        ```
        
        ```jsx
          $("#espresso-menu-list").addEventListener("click", (e) => {
            if (e.target.classList.contains("menu-edit-button")) {
              updateMenuName(e);
            }
        ```
        
    - 코드 줄이기
        
        이벤트 객체를 사용하지 않을때 불필요한 부분을 삭제한다.
        
        ```jsx
         $("#espresso-menu-submit-button").addEventListener("click", () => {
           addMenuName();
         });
        ```
        
        ```jsx
        $("#espresso-menu-submit-button").addEventListener("click", addMenuName);
        ```
        
- 재사용 함수 모으기
    
    ```jsx
    const updateMenuCount = () => {
      };
    
    const addMenuName = () => {
      }
    
    const updateMenuName = (e) => {
    };
    
    const removeMenuName = (e) => {
    };
    ```
    
- 이벤트 바인딩 함수 모으기
    
    ```jsx
    $("#espresso-menu-list").addEventListener("click", (e) => {
      });
    
    $("#espresso-menu-form").addEventListener("submit", (e) => {
    });
    
    $("#espresso-menu-submit-button").addEventListener("click", addMenuName);
    
    $("#espresso-menu-name").addEventListener("keypress", (e) => {
    });
    ```
    

### 기타

---

document.querySelector(): 엘리먼트 찾기

addEventListener(): 이벤트 받기

classList.contains(): 해당 요소 클래스의 유무를 확인하여 true 또는 false로 구분

closest(position, text): 현재 엘리멘트에서 가장 가까운 조상 반환, 만약 조상이 없다면 null 값 반환