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
    /**
     * Returns a sequential {@code Stream} with this collection as its source.
     *
     * <p>This method should be overridden when the {@link #spliterator()}
     * method cannot return a spliterator that is {@code IMMUTABLE},
     * {@code CONCURRENT}, or <em>late-binding</em>. (See {@link #spliterator()}
     * for details.)
     *
     * @implSpec
     * The default implementation creates a sequential {@code Stream} from the
     * collection's {@code Spliterator}.
     *
     * @return a sequential {@code Stream} over the elements in this collection
     * @since 1.8
     */
    default Stream<E> stream() {
        return StreamSupport.stream(spliterator(), false);
    }

    /**
     * Returns a possibly parallel {@code Stream} with this collection as its
     * source.  It is allowable for this method to return a sequential stream.
     *
     * <p>This method should be overridden when the {@link #spliterator()}
     * method cannot return a spliterator that is {@code IMMUTABLE},
     * {@code CONCURRENT}, or <em>late-binding</em>. (See {@link #spliterator()}
     * for details.)
     *
     * @implSpec
     * The default implementation creates a parallel {@code Stream} from the
     * collection's {@code Spliterator}.
     *
     * @return a possibly parallel {@code Stream} over the elements in this
     * collection
     * @since 1.8
     */
    default Stream<E> parallelStream() {
        return StreamSupport.stream(spliterator(), true);
    }
}
```
