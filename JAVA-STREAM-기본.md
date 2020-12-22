Stream과 Collection의 차이
1. Stream은 요소들을 보관하지 않는다. 요소들은 하부의 Collection에 보관되거나 필요할 때 생성한다.
2. Stream 연산은 원본을 변경하지 않는다. 결과를 담은 새로운 Stream을 반환한다.
3. Stream 연산은 가능하면 지연(lazy) 처리된다.
4. Stream은 쉽게 병렬화할 수 있다. ( parallelStream)
​

* Stream 개발 시 연산들의 파이프라인 단계 
1. Stream 생성
2. 중간 연산 ( 초기 Stream을 다른 Stream으로 변환 )
3. 최종 연산 ( 결과 산출 )

문자를 Stream 객체로 생성 
- 문자를 배열로 변환 후 정적 Stream.of 메서드를 이용
- of 메서드는 가변인자 파라미터를 받기 때문에 인자 개수에 영향을 받지 않음 
- 배열의 일부를 Stream으로 변경 : Arrays.stream(array, from, to ) 사용
- 요소가 없는 Stream 생성 

### 배열스트림 ###
Arrays.stream Method를 이용 하여 변환 한다.
```
public class ArrayStream {
  public static void main(String[] arg) {
    String[] strings = new String[]{"c#", "java", "java script"};

    // Stream 변환
    System.out.println("===== Stream 변환 =======");
    Stream<String> stringStream = Arrays.stream(strings);
    stringStream.forEach(s -> System.out.println(s));

    System.out.println("===== 배열에서 원하는 요소 찾기 =======");
    // 배열에서 원하는 요소 찾기
    Stream<String> stringStreamOfElement = Arrays.stream(strings, 1,3) ;
    stringStreamOfElement.forEach(s -> System.out.println(s));
  }
}
```

### Collection Stream ###
Collection interface의 default 메소드를 이용 해서 Stream을 만든다.

```
public interface Collection<E> extends Iterable<E> {
 .... 
    default Stream<E> stream() {
        return StreamSupport.stream(spliterator(), false);
    }

    default Stream<E> parallelStream() {
        return StreamSupport.stream(spliterator(), true);
    }
}
```

```
  public static void main(String[] arg) {

    List<String> stringList = new ArrayList<>();
    stringList.add("c");
    stringList.add("java");
    stringList.add("java script");
    stringList.add("c++");
    stringList.add("c#");

    // Stream 변환
    System.out.println("===== Stream 변환 ======= :: " );
    Stream<String> stringStream = stringList.stream();
    stringStream.forEach(s -> System.out.println(s));

    System.out.println("===== parallelStream 변환 =======");
    Stream<String> stringParallelStream = stringList.parallelStream();
    stringParallelStream.forEach(s -> System.out.println(s));
  }
```
### Stream 객체 생성 
1. Stream Empty 객체 생성 :: Stream.empty 사용 
```
    System.out.println("1. null를 대신 하여 empty 객체 생성 ");
    Stream<String> stream = Stream.empty();
    System.out.println("stream :: " + stream.count());
    System.out.println("Stream.<String>empty()와 같음");
    System.out.println("===================================================");
    System.out.println("2. builer를 이용한 객체 생성 ( Object ) ");
    Stream<Object> objectStream = Stream.builder()
            .add("java")
            .add("c#")
            .add("java scaipt")
            .build();
    objectStream.forEach(o->System.out.println(o.getClass() + "::" + o));
```
2. Stream.builder를 이용한 객체 생성 
```
    System.out.println("===================================================");
    System.out.println("2. builer를 이용한 객체 생성 ( String ) ");
    Stream<String> stringStream = Stream.<String>builder()
            .add("java")
            .add("c#")
            .add("java scaipt")
            .build();
    stringStream.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
3. Stream.of를 이용한 객체 생성 
  .of를 사용시 파라마테을 동적으로 적용 가능 함.
```
    System.out.println("===================================================");
    System.out.println("3. Stream.of를 이용한 Stream 생성  ");
    Stream<String> streamof = Stream.of("java", "c#", "c++");
    streamof.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
4. Stream.generate을 이용한 무한 스크림 생성 :: 주의 사이즈를 정해야함
```
    System.out.println("===================================================");
    System.out.println("4. generate을 이용한 무한 스크림 생성 :: 주의 사이즈를 정해야함  ");
    Stream<String> streamGenerate = Stream.generate(()->"Echo").limit(5);
    streamGenerate.forEach(o->System.out.println(o.getClass() + "::"  + o));
    Stream<Double> streamGenerateRandoms = Stream.generate(Math::random).limit(5);
    streamGenerateRandoms.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
5. Stream.iterate 이용한 스크림 생성 :: 주의 사이즈를 정해야함, 초기값 부터 해당값 ..
```
    System.out.println("===================================================");
    System.out.println("5. iterate 이용한 스크림 생성 :: 주의 사이즈를 정해야함, 초기값 부터 해당값 ..  ");
    Stream<Integer> streamIterate = Stream.iterate(50, n->n+5).limit(5);
    streamIterate.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
6. splitAsStream을 이용한 문자열 스트림 생성
```
    System.out.println("===================================================");
    System.out.println("6. 문자열 스트림 : 정규 표현식을 이용한 문자열  ");
    Stream<String> compileStreams = Pattern.compile(", ").splitAsStream("python, nodejs");
    compileStreams.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
7. Stream.concat을 이용한 스트림 연결하기
```
    System.out.println("===================================================");
    System.out.println("6. 스트림 연결하기  ");
    Stream<String> language1 = Stream.of("java", "c#", "c++");
    Stream<String> language2 = Stream.of("python", "nodejs");
    Stream<String> concat = Stream.concat(language1, language2);
    concat.forEach(o->System.out.println(o.getClass() + "::"  + o));
```
8. Stream 대신 parallelStream을 사용 하여 병렬 Stream를 만들수 있음 
9. Collection, Array가 아닌 경우는 parallel()을 이용해서 병렬 Stream을 만들 수 있으면 순차모드로 변경을 하는 경우는 sequential을 사용함