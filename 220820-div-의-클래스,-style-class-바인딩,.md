### div의 클래스(여태까지 사용한)

d-flex: 한 row 를 block 형태로 차지
card: 콘텐츠 목록을 카드형 배열로 보여줌, card 안에 card-body 를 써서 내용을 표현하는듯..

https://www.codingfactory.net/11458


***

### class/style 바인딩

완료된 label 에 check 및 grey 컬러로 변경해주기 위한 바인딩을 적용한다고 했을 때, 
두가지 방법이 있다.



**class 바인딩**

item.completed 가 true 일 때만 class 에 todo style 이 적용된다.
```
<label 
    class="form-check-label"
    :class="{ todo: item.completed }"
>{{ item.subject }}</label>


<style>
  .todo {
    color: grey;
    text-decoration: line-through;
  }
</style>
```

**style 바인딩**

```
<label 
    class="form-check-label"
    :style="item.completed? todoStyle: {}"
>{{ item.subject }}</label>
```

***

### v-for 내 idx 에 접근하기

`v-for="(item, idx) in list"`  <-- idx 를 꼭 두번째에 넣어주어야 하는 것 같다.