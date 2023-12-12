CRDT는 ID를 갖고 이를 탐색하여 위치를 파악한다.

그만큼 탐색이 자주 일어나고 탐색에서의 성능이 CRDT의 성능을 좌우한다.

그래서 LinkedList 방식 보다는 Tree 방식이 적합하다고 생각하였고, 관련하여 여러 CRDT 알고리즘의 성능을 비교한 자료를 찾았다.

<p align="center">
  <img width="800" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/7cb71150-3796-426c-8b67-07365d96f0fe">
</p>
<p align="center">
  <img width="800" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/ca5b5418-801a-4dd9-ae76-9a27fb642148">
</p>
<p align="center">
  <img width="800" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/a04707b5-3d08-4e14-be4b-cadc9155cee5">
</p>
<p align="center">
  <img width="800" src="https://github.com/boostcampwm2023/iOS10-OpenList/assets/53855302/53b4587b-81ba-40da-89be-e422128d5051">
</p>

이 자료에서 RGATreeSplit 방식이 가장 성능이 좋았고, 이를 채택하였다.

### 출처
- https://pages.lip6.fr/Marc.Shapiro/papers/rgasplit-group2016-11.pdf
