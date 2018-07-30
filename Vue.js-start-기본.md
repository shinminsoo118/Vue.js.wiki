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


## 사용자 입력핸들링

사용자가 앱과 상호 작용할 수 있게하기 위해 우리는 v-on 디렉티브를 사용하여 Vue인스턴스에 메소드 호출하는 이벤트리스너를 첨부 할 수 있습니다.`

```javascript
<div id="app-5">
  <p>{{ message }}</p>
  <button v-on:click="reverseMessage">메시지 뒤집기</button>
</div>

var app5 = new Vue({
  el: '#app-5',
  data: {
    message: '안녕하세요! Vue.js!'
  },
  methods: {
    reverseMessage: function () {
      this.message = this.message.split('').reverse().join('')
    }
  }
})
```
이 메소드에서 우리는 단순히 DOM을 건드리지 않고 앱의 상태를 업데이트 합니다.<br />
Vue는 또한 양식에 대한 입력과 앱 상태를 양방향으로 바인딩하는 v-model디렉티브를 제공합니다.<br />
```javascript
<div id="app-6">
  <p>{{ message }}</p>
  <input v-model="message">
</div>

var app6 = new Vue({
  el: '#app-6',
  data: {
    message: '안녕하세요 Vue!'
  }
})

```


