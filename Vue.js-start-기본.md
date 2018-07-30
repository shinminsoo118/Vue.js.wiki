## Vue.js 핵심

Vue.js의 핵심은 간단한 템플릿 구문을 사용해 선언적으로 DOM에 데이터를 렌더링하는 것이다.

1. v-bind 속성은 디렉티브이라고 합니다. 디렉티브는 Vuew에서 제공하는 특수 속성임을 나타내는 v-접두어가 붙어있으며 사용자가 짐작할 수 있듯 렌더링 된 DOM에 특수한 반응형 동작을 합니다.

2. v-if / v-for 는 조건문과 반복문을 하는 디렉티브입니다.
   텍스트와 속성뿐 아니라 DOM의 구조에도 데이터를 바인딩할 수 있음을 보여줍니다. 또한 Vue 엘리먼트가 Vue에 삽입/갱신/제거 될때 자동으로 트랜지션 효과를 적용할 수 있는 강력한 시스템을 제공합니다.
```javascript
var app = new Vue({
   el : '#app-4',
   data : {
      todos :
      [
         {text : 'JavaScript 배우기'},
         {text : 'Vue 배우기'},
         {text : '무언가 멋진 것을 만들기'}
      ]
   } 
})

<div id = "app-4">
   <ol>
      <li v-for="todo in todos">
         {{tode.text}}
      </li>
   </ol>
</div>
```

3. vue는 또한 양식에 대한 입력과 앱 상태를 양방향으로 바인딩하는 v-model디렉티브를 제공합니다.
