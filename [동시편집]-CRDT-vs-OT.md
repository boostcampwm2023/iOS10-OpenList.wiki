## Operational Transformation (OT)
> OT 방식은 2006년 이전부터 사용하던 동시편집 기술입니다.
>
> Google Docs나 Microsoft는 여전히 이 기술을 사용하고 있습니다.

기본 원리는 사용자의 작업을 변환하여, 다른 사용자의 작업과 충돌하지 않도록 조정합니다.

<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/0eb04d06-9a46-4e63-85e7-76ed2c900e78">
</p>
<p align="center">위의 그림과 같이 동시에 편집을 하게 될 때</p>

<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/b30dc3bc-6a59-409d-9cfa-db5105d1401b">
</p>
<p align="center">서버에 편집 요청을 보냅니다.</p>

<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/ead00a1d-8b16-470f-9b4d-535386774085">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/1da8fc13-0f00-4930-8256-d989e7087fe8">
</p>
<p align="center" weight="bold">
  서버는 요청에 대해 통합하는 역할을 하게 되는데, 이때 바뀐 인덱스의 위치를 고려합니다.
</p>

이런 동작 원리로 인해 중앙 서버가 필요하며, 서버를 통해 모든 변환을 조정합니다.

OT방식은 빠른 응답성으로 공동 편집에 사용되었지만,

히스토리를 재정렬하고 오퍼레이션을 변환해야 하므로 downstream의 처리 속도가 특히 분산 환경에서 매우 느리다는 단점이 있습니다.

(O(N^2k), N: 오퍼레이션의 수, k: 리플리카 수).

<br>

## Conflict-free Replicated Data Type (CRDT)
> CRDT 방식은 2006년 이후부터 사용하던 동시편집 기술입니다.
>
> Automerge / RGA or y.js / YATA 등 다양한 CRDT 라이브러리가 존재합니다.

기본 원리는 데이터 타입 자체가 충돌을 자동으로 해결하도록 설계되어 있습니다.
<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/01e15485-0cc9-492b-807e-777b33a372f0">
</p>

<p align="center">
  <img width="600" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/3459935c-149d-458e-b9d4-0e6e70b7bec6">
</p>

중앙 서버 없이도 피어 투 피어(P2P) 방식으로 작동할 수 있다는 장점이 있습니다.

데이터 타입의 설계가 중요하지만, 일단 구현되면 사용하기 쉽습니다.

교환 법칙(commutative)의 오퍼레이션을 사용해서 downstream 실행시 리플리카의 일관성을 위해서 오퍼레이션을 별도로 변환하거나 정렬할 필요가 없습니다.

하지만 보통 CRDT 유형의 알고리즘은 upstream 처리시에 고유한 identifier를 생성하거나 조회되어야 하므로 upstream 처리가 느린 경향이 있습니다.

<br>

## 결론
**저희 팀은 서버의 부하를 막고 OT에 비해 비교적 쉬운 CRDT 방식으로 동시편집을 구현하기로 하였습니다.**

<br>

### 출처
- https://pages.lip6.fr/Marc.Shapiro/papers/rgasplit-group2016-11.pdf
- https://velog.io/@heelieben/%EC%8B%A4%EC%8B%9C%EA%B0%84-%EB%8F%99%EC%8B%9C-%ED%8E%B8%EC%A7%91-OT-%EC%99%80-CRDT
- https://www.youtube.com/watch?v=x7drE24geUw