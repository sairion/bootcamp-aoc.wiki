## 1일차

- ReScript의 List는 링크드 리스트와 유사하나
  - C의 링크드 리스트에서의 head, tail은 메모리 주소를 가리키는 것이고, ReScript에서의 List는 head와 tail이 재귀적인 자료구조로서의 Linked List인 차이가 있음.

- Belt.Array와 Belt.List 의 차이:
  - Belt.Array는 임의접근을 해야 할 때 유리
  - Belt.List는 tail과 head를 이용한 표현과 순차적 접근에 유리

- *Exn API 
  - i.e.) `headExn`
  - 코드가 런타임 에러가 발생하지 않는다는 것을 개발자가 보장할 수 있을 때 사용. optional을 주지 않아 코드는 간결해지지만, 런타임 에러가 날 수 있어 실무에서는 사용 지양

- Record나 Tuple 활용해 함수를 좀 더 간결하게 표현 가능

- 함수형 프로그래밍은 최소의 계산만을 이용해서 원하는 형태의 data로 선언적으로 정련해나가는 식으로 보통 이루어짐

- for-loop을 사용하는 일은 거의 없고, map, keep, reduce 등을 이용
(간결한 로직을 위해, *WithIndex API의 사용을 지양함)
