# 1일차

- Belt와 Js.String2 등 많이 사용하게 됨.
  - Belt.* API는 `open Belt` 로 간략하게 사용 가능
  - `open` 구문은 스코프별로 사용 가능한데, 일반적으로 최상단 scope에서 사용하는 것은 지양되므로 주의 

- ReScript의 `List`는 링크드 리스트와 유사하나
  - C의 링크드 리스트에서의 head, tail은 메모리 주소를 가리키는 것인 반면, ReScript에서의 List는 head와 tail이 재귀적인 자료구조로서의 Linked List인 차이가 있음.

- Belt.Array와 Belt.List 의 차이:
  - Belt.Array는 임의접근을 해야 할 때 유리
  - Belt.List는 tail과 head를 이용한 표현과 순차적 접근에 유리

- *Exn API 
  - Exn stands for Exception
  - i.e.) `tailExn` `headExn`
  - 코드가 런타임 에러가 발생하지 않는다는 것을 개발자가 보장할 수 있을 때 사용. optional을 주지 않아 코드는 간결해지지만, 런타임 에러가 날 수 있어 실무에서는 사용 지양

- Record나 Tuple 활용해 함수를 좀 더 간결하게 표현 가능

- 함수형 프로그래밍은 최소의 계산만을 이용해서 원하는 형태의 data로 선언적으로 정련해나가는 식으로 보통 이루어짐

- for-loop을 사용하는 일은 거의 없고, map, keep, reduce 등을 이용
(간결한 로직을 위해, *WithIndex API의 사용을 지양함)

- 그 외 사용해본 함수와 기능:
  - Js.log
  - `Belt.Array.reduce*`, `Belt.Array.map*`
  - pipe (`->`)
    - pipe의 개념 자체는 익숙했지만, currying, 인자 포지션이 바뀌는 등의 부분이 익숙하지 않아 어려운 동시에 신박하다고 느낌

- 소감:
  - 함수형 프로그래밍에 그래도 어느정도 노출되어왔고 어느정도 익숙하다고 생각했지만, 정작 함수형으로 생각해서 프로그래밍을 하는 경험이 많지 않다보니 시행착오가 많았습니다.
  - 특히 춘구님이 JS로 먼저 짠 코드를 ReScript로 리팩터링하는 과정이 인상깊었는데, 함수형과 JS는 그래도 성격이 많이 달라서 뭔가 처음부터 다른 패러다임으로 접근해야한다는 강박이 있었던 것 같습니다.
  - 일단 돌아가는 코드를 먼저 짜고, 리팩터링하는 연습을 계속할 예정입니다.

# 2, 3일차

- 코드를 짜기 전에 타입 모델링을 먼저 하면 좀 더 흐름 제어를 구현하는 데에 도움이 될 수 있을 것 같음

- 문제 풀이는 코드에 주석으로 기술하였습니다.
- 3일 문제 
  - [pt 1](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day3.part1.res)
  - [pt 2](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day3.part2.res) 
  - 함수를 좀 더 읽기 쉽게 named function으로 분리해서, pipe로 데이터가 변경 map/keep/reduce 등 하는 부분 읽기 쉽도록 리팩터링, 이렇게 하니까 데이터가 변형되는 과정이 잘 읽혀서 나중에 코드를 다시 봐도 이해하기가 쉬웠습니다.
  - 곱을 구하는 문제에서 생각보다 작은 크기에서 32비트 숫자 최대치를 넘어 오버플로우가 일어났는데, 실무 코드에서도 얼마든지 일어날 수 있는 일처럼 보임

- 5일 문제 
  - [pt 1](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day5.part1.res)
  - [pt 2](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day5.part2.res) 
  - 파이썬처럼 짜기 시작하니 좀 더 쉬워진 느낌을 받았습니다.
  - 언어/라이브러리 기능 활용
    - `Js.Float.fromString("0b" ++ binaryString)` 처럼 앞의 구분자로 진수를 지정해 변환 가능
    - 정규표현식 치환 함수 `Js.String2.replaceByRe(%re(...), "")` 활용해 구분자를 변환
    - `Js.String2.substring`을 이용해서 string 자르기
    - part 2는 `Belt.List.getTailExn` `Belt.List.zip`을 활용해 쉽고 빠르게 구현

- 팜모닝 코드베이스에 접근 가능하게 되어, 코드 읽기를 시작합니다 

# 4일차
- reduce를 단순히 iteration을 위한 도구보다는 https://en.wikipedia.org/wiki/Fold_(higher-order_function) 재귀적인 관점에서 바라보기.
  - List는 `(head, (head, (head, Nil)))` 또는 `1 : 2 : 3 : 4 : 5 : 6 : Nil` 처럼 볼 수 있다.

- 문제 풀이는 코드에 주석으로 기술하였습니다.
- 6일 문제
  - [pt 1](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day6.part1.res)
  - [pt 2](https://github.com/green-labs/bootcamp-aoc/blob/c9be861641701048913ded5ec4f6fd3603a7af38/rescript/src/Week1/Year2020Day6.part2.res) 
  - `Set.String` 으로 duplicate 제거
  - id 함수를 이용해 keep 함수에서 truthy한 값만 취하는 것이 가능

- 계속 리팩터링을 진행하면서 map과 reduce를 어떻게 더 잘 사용하면 가독성을 더 높일 수 있을지 생각해보게 되었습니다.

# 5일차
- 2일 문제 피드백
  - data 먼저 -> 로직 세분화 과정 연습 필요
  - Record와 Optional을 사용해 리팩터링
  - keepMap, Option.map 사용
  - [parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)를 참고
    - 파싱은 언제든지 에러가 날 수 있는 환경이므로 Optional을 이런곳에서 활용
  - 지금까지 절차형 프로그래밍은 사람이 더 잘 읽게 하는 것보다는 기계가 더 일을 잘 수행하는 데에 초점이 맞춰져 있었는데, 
    사람에게 더 직관적으로 코드를 느끼게 하는 것이 함수형 프로그래밍이라고 생각

# 6일차
- 2일 문제 리팩터링

- 명령형 프로그래밍에선 한번에 여러개를 처리하려고 하는 경향 -> 역할이 분리가 잘 되지 않고 컨텍스트가 혼동됨.
- 함수형 프로그래밍에서는 한 번에 하나의 관심사만, 더 가독성 높아지게 

- 4일 문제 pt.2 가장 중요한 문제

- TODO: 모듈로 중복된 코드들 공통 사용 시도

- APIs
  - flatMap -> syntax 중첩 방지?
  - List.getAssoc -> tuple List로 Map 대체 가능.
  - object -> key를 "" 로 감싸면 Record에서 object가 됨

# 7일차
- 4일 pt 2 문제 리팩터링

- validation보단 값이 parse가 가능한지 아닌지를 판단하는 방식으로 로직 짜기
- variant와 tagged union 표현에 대해 좀 더 공부 필요
  - 읽어볼 글: [Types as axioms, or: playing god with static types](https://mariusschulz.com/blog/tagged-union-types-in-typescript)

# 8일차
- 4일 pt 2 문제 리팩터링
- heterogenous한 js-like object 구현을 하기위해 헤맴:
  - record/obj는 { ...previousRecord, field: ... } 와 같이 업데이트는 가능,
    다만 모든 필드를 업데이트해야해서 각 필드에 해당하는 함수들을 모두 정의해야 했던 관계로 verbose 해짐
  - Js.dict 는 entry의 형태가 homogeneous함 
  - programmatic 하게 찍어내는 거로는 tuple list가 현재로서는 최선인듯

# 9일차

- 7일차 문제
  - 일종의 tree/graph 순회 문제 
  - tree/graph를 어떻게 표현할 것인가? -> 일단은 js object와 같이 tuple list를 사용해 표현
  - inverted tree + Set을 이용해서 방문하는 유일 경로들을 기록
- [Data-first and data-last: a comparison](https://www.javierchavarri.com/data-first-and-data-last-a-comparison/)
- [iots](https://github.com/gcanti/io-ts)

# 10일차

- 어떻게 해야 문제를 단순하게 만들 수 있을지 고민 
  - 미분 적분 등을 활용햇허 복잡하게 문제를 푸는 방법도 있지만, 문제를 단순화시켜 간단하게 풀 수도 있다
- `map` 함수
  - `(A => B) => (F<A> => F<B>)`
  - i.e. ) `(A => B) => (Array<A> => Array<B>)`, `(A => B) => (List<A> => List<B>)`, `(A => B) => (Option<A> => Option<B>)`
  - Promise는 모나드인가?
    - 모나드이긴 하나 `then`이 `flatMap`과 `map`이 오버라이드를 통해 합성되어있는 구조
    - `then       map::(A => B) => (Promise<A> => Promise<B>)`
    - `then       flatMap::(A => Promise<B>) => (Promise<A> => Promise<B>)`
    - `bind::Promise<A> ~> (A => Promise<B>) => Promise<B>`
    - functor
      - '컨테이너' 라고 칭하지만 , 꼭 값을 내포하고 있는 것이 아니므로 '컨텍스트'라고 보는 것이 좋을듯
      -  부수효과(IO effect)의 맥락과 계산의 실행을 구분해서 생각하기 위한 것
    - Lift 함수
- 7일차 문제 pt 2
  - reduce를 너무 많이 활용하는 경우가 발생하기 마련, 다른 방법을 탐색해보는 것이 좋을듯
- 8일차 문제
  - redux의 action/reducer 처럼 접근해보면 좋을 듯

# 11일차
- 데이터를 변경하는 과정을 최대한 쪼개기
  - Array.keepMap도 꼭 필요할 때가 아니라면 Array.keep과 Array.map으로 분리해서
- 모듈 사용하기
- list의 destruct를 이용한 활용에 대해 고민해보기

# 12일차
- variant로 terminate 된 상태 표현
- (int * bool) -> ocaml 에서의 튜플에 대한 대수적 표현
- bool
- variant가 있으면 튜플을 쓸 때보다 불필요한 정보를 덜 담을 수 있다.
- (Int, bool) vs T | F(int)
- 곱 타입: record
- 운기님의 상태 모델링 관련 블로그 글 참고
   - 관심사를 더 좁히기 위한 모델링, 필요한 것에만 집중할 수 있는.
- 최적화를 생각한다면
   - 결과물에 대한…변경 
- 데이터를 만들면서 

- 데이터 모델링
- 함수 -> 실행 자체보다 읽을 수 있는 코드로.
