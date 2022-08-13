* inputbox 에 양방향 바인딩을 걸려면, `@input` 을 사용해서 이벤트를 걸어주는 방법이 있다.

```
<template>
<input
    type="text"  
    :value="name"
    @input="updateName"
>
</template>

<script>
export default{
...
    const updateName = (e) => {
        name.value = e.target.value;
    };
...
}

</script>


```


* 하지만 더 간단하게는, `v-model` 을 쓰면 된다.
(변경시 업데이트까지 알아서..)

```
<template>
<input
    type="text"
    v-model="name"
>
</template>


```


* div 태그는 그저 논리적인 구분일 뿐임.(레이아웃 설계 용도)

* 태그의 class 속성은 대체로 스타일을 결정하는 것 같다.

* form 태그는 입력된 데이터를 한번에 서버로 전송한다. 

https://www.nextree.co.kr/p8428/

그리고 form 은 submit 을 하면 자동으로 reload 를 하도록 되어 있으므로, @submit.prevent 를 통해 이를 막을 수 있다.
(이 때 prevent 를 event modifier 라고 한다)

form 안에 있는 button 은 기본적으로 명시하지 않아도 type 이 submit 으로 된다. 

https://nykim.work/96

* @submit 은 form 이 제출될 때 실행되는 이벤트, 링크 참조

https://velog.io/@ohmy0418/%EC%9D%B4%EB%B2%A4%ED%8A%B8-%ED%95%B8%EB%93%A4%EB%A7%81v-on
