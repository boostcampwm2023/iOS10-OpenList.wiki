> CRDT에서 삽입과 삭제 등의 작업들을 할 때 위치를 파악해야 한다.
> 
> 이 때 사용하는 것이 Identifier(ID)다.
> 
> ID는 상대적인 위치를 가리켜 노드를 탐색하여 위치를 찾는다.

<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/f8074192-bf7c-4003-af3d-904c8ea165a0">
</p>

다양한 CRDT 알고리즘이 존재하고, 이 중에서 성능과 구현 난이도를 비교하여 **`RGASplitTree`** 방식을 채택하였다.

우리는 ID를 다음과 같이 정의하여 사용하였다.
```swift
// RGA identifier
struct RGASS3Vector: Codable {
	/// upstream peer ID
	var sid: Int
	
	/// sum of the upstream vector clock value during insertion
	/// 식별자 A가 B를 선행한다고 말하면`(A < B)`, `sumA < sumB` 또는 `sumA = sumB ∧ sidA < sidB`이다.
	var sum: Int
	
	/// 최초로 삽입된 노드 내에서 오프셋
	/// 기본 값은 0
	var offset: Int

	```
}
```

### 출처
- https://pages.lip6.fr/Marc.Shapiro/papers/rgasplit-group2016-11.pdf
- https://www.youtube.com/watch?v=x7drE24geUw