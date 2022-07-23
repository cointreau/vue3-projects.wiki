### package.json

- dependencies: 개발, production 시 모두 포함
- devDependencies: 개발에는 포함, production 시는 미포함
--> 설치된 패키지는 node-modules 에서 확인 가능


***


### vue 컴포넌트

- (.vue) 단위

1. template: html 코드 포함
2. script: js logic
3. style: css 코드 포함

- options api, composition api(vue3용)

예시
```
<template>
  <div class="name">
    {{ name }}    <!-- {{ object }} 형식으로 사용 -->
  </div>
</template>

<script>
export default{
  setup(){
    const name = 'coder';

    // object return, template 안에서 접근 가능해짐
    return {
      name
    };
  }
}
</script>

<style>
  .name{
    color:red;
  }
</style>

```

***


### const/let, event

- const: 불변
- let: 변경가능

- html 내에서 js 함수와 바인딩할 때 `v-on:` 이나 `@` 를 사용할 수 있다.

```

<template>
  <button 
    class="btn btn-primary"
    @click="updateName"
  >
    Click
  </button>
</template>

```


***


### ref/reactive

- script 안에서 변수가 변경된다고 해도 템플릿에 반영이 되지 않는다고 함
--> ref 모듈을 사용해야 해야 'reactive' 하게 만들 수 있음

- 기본 자료형(string, 숫자 등): ref 사용(script 안에서 .value 를 사용해 접근하고 template 안에서는 .value 사용할 필요 없음)
- object/array 사용시에는 reactive 를 사용(바로 접근)


```
<script>
import {ref} from 'vue';    // import
import {reactive} from 'vue';    // import

export default{
  setup(){
    const name1 = ref('coder');    // ref로 감싸줌
    const name2 = reactive({
      id: 1
    });

    const updateName = () => {
      name1.value = 'coder5';    // .value 를 사용해서 변경
      name2.id = 5;   // 바로 접근 가능
    };

    // object return, template 안에서 접근 가능해짐
    return {
      name1,
      name2,
      updateName
    }
  }
}
</script>

```

***


### data binding

- html 에서 data bind 시 `v-bind`: 나 `:` 를 사용할 수 있다.
