### v-for

불필요한 반복으로 tag 를 동일하게 하드코딩 해야 할 때, v-for 을 사용해서 대체할 수 있다.


* 기존 코드
```
    <div class="card mt-2">
      <div class="card-body p-2">
        {{ todoList[0].subject }}
      </div>
    </div>
    <div class="card mt-2">
      <div class="card-body p-2">
        {{ todoList[1].subject }}
      </div>
    </div>
```


* v-for 을 사용한 변경 코드
```
    <div 
      v-for="item in todos"
      :key="item.id"    # vfor 을 사용할 때 반드시 필요하며 unique 해야 한다
      class="card mt-2">
      <div class="card-body p-2">
        {{ item.subject }}
      </div>
    </div>

```



***


### v-show & v-if

v-show 의 조건이 만족이 되었을 때 보이게 된다. 이때 inspect 를 해보면 display가 None 으로 되어 있다.

반면 v-if 를 사용했을 때는 inspect 를 해도 아예 div 가 보이지 않는다. 렌더링을 할 때 조건에 만족하는 것만 나오기 때문이다.

v-if 는 toggle 할 때 비용이 많이 들고, v-show 는 초기 렌더링할 때 비용이 많이 든다.

(v-show 는 초기에 둘다 렌더링을 하지만, v-if 는 한개만 하면 되니깐..)

* v-show 를 사용한 코드

```
  <div v-show="toggle">
    true
  </div>
  <div v-show="!toggle">
    false
  </div>
```

* v-if 를 사용한 코드

```
  <div v-if="toggle">
    true
  </div>
  <div v-else>
    false
  </div>
```
