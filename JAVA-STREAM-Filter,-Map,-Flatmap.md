**Filter : 특정 조건과 일치 하는 모든 요소를 담는 새로운 요소를 담는 새로운 스트림을 돌려 줌**

```    
List<String> address = new ArrayList<>();
address.add("서울시 송파구 방이동");
address.add("서울시 송파구 송파동");
address.add("서울시 강남구 개포동");
address.add("서울시 강남구 서초동");

Stream<String> addressStream = address.stream();
List<String> songpa = addressStream.filter(s -> s.contains("송파구")).collect(Collectors.toList());
songpa.stream().forEach(s-> System.out.println(s));
```
>결과 :<br>
>서울시 송파구 방이동<br>
>서울시 송파구 송파동<br>

[소스](https://github.com/hyomee/JAVABASIC/blob/main/src/com/hyomee/java/stream/Filter.java)

**map : 스트립에 있는 값들을 특정 방식으로 변환 

