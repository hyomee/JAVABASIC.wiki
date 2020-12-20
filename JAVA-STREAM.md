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

`String 
String city = "서울#부산#대구#인천";
// Stream 생성
Stream<String> cities = Stream.of(city.split("#"));
// 출력 
cities.forEach(s -> System.out.println(s));
`
> 결과 :
서울
부산
대구
인천