### Data와 Domain 영역의 사이에 DataMapper 도입

|작성일|작성자|
|:---:|:---:|
|2023-11-09|김영균|

---

**`상태`**
- 수락됨(Accepted)

**`배경`**
- DTO를 Entity로 맵핑하는 과정에서 Repository가 하는 역할이 많아짐에 따라 맵핑하는 역할의 책임을 분리할 필요성을 느꼈습니다.

**`결정`**
- Data와 Domain 영역의 사이에 DataMapper 도입합니다.

**`이유`**
- Entity와 DTO 사이의 의존성 분리를 할 수 있습니다.
- Repository의 역할이 줄어듭니다.

**`결과 및 영향`**
- Repository가 SRP를 준수할 수 있음을 기대합니다.
- DataMapper 코드가 재사용 가능해집니다.

**`결론`**
- Data와 Domain 영역의 사이에 DataMapper 도입합니다.