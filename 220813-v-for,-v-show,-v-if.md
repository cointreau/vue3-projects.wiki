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


### v-show

