> Dingo 가 정리한 내용을 기록하였습니다

# 모메인 모델 시작
-  도메인 모델 특정 도메인을 개념적으로 표현 (클래스, 상태 다이어그램, 그래프, 함수)
- 개념 모델 vs 구현 모델 (기술적 제약 조건으로 차이가 존재한다.)
# Entity vs Value
```
Entity
- 식별자가 존재한다.
- 고유한 라이프 사이클을 갖는다.
- 데이터와 기능이 존재한다.
Value
- 완전한 하나를 표현할 때 사용한다.(ShippingInfo, Receiver, Address)
- 불변식(변경할 수 없고 새로운 객체 생성) -> 안전한 기능
- 도메인 용어를 사용함으로써 가독성 향상
- 습관적으로 get/set 제거 -> 도메인 표현에 맞게 변경 (verifyNotYetShipped)
```
# 아키텍처 개요
- 표현(presentation) <->응용 서비스(application) <-> 도메인(domain) <-> 인프라(infra)
- 도메인 레이어가 인프라 레이어에  종속성을 갖는다. -> 결합도 상승 & 테스트 힘듬 -> DIP를 적용하자.
- 도메인 레이어 또는 응용 레이어가 인프라 레이어에 종속적인 경우 (@Entity or @Transactional 어노테이션)
# 애그리거트
- 모델을 이해하는데 도움, 일관성을 관리, 복잡도 낮춤
- Context bound 설정의 기본은 도메인 규칙과 요구사항에 있다. (review & product 변경이 서로에게 영향 x & 독립적인 생명 주기 -> 독립적인 어그리거트)
- 애그리거트가 다른 애그리거트 객체 참조 -> 결합도 상승,  lazy or eager 성능 문제, db clustering 불가 -> 애그리거트 ID 참조 변경
- 애그리거트 간에 1 : N 관계가 형성되어도 성능 문제로 N : 1 관계를 설정한다. (Product : Category = N : 1)
개념적으로 M:N 관계의 경우 단방향 관계 설정을 고려한다. (Product : Category)
- 애그리거트가 갖고있는 데이터를 이용해서 다른 애그리거트를 만들 때, 팩토리 패턴을 이용하자. -> 응집도 상승 (Account.createProduct)
# 레포지토리와 모델구현
- domain 패키지와 infra 패키지를 분리해라 -> 명확히 분리해라.(domain.impl x)
- Embedded 어노테이션과 Embeddable 어노테이션을 이용해서 하나의 테이블을 밸류 타입으로 매핑해서 관리할 수 있다. (JPA 기술적 제한으로 기본 생성자가 필요)
- JPA 필드 접근 방식 (필드: @Id or @EmbeddedId) (메소드: get method)
- Converter와 Convert 어노테이션을 이용해서 객체가 저장하고 있는 값을 변경해서 저장할 수 있다.
- 밸류 컬랙션을 별도 테이블로 매핑할 때는 ElementCollection 어노테이션과 CollectionTable 어노테이션을 함께 사용한다.
- 식별자 의미를 부각 시키기 위해 밸류 타입 아이디 구성 EmbeddedId 어노테이션과 Embeddable 어노테이션을 활용할 수 있다.
# 레포지토리의 조회 기능
- 검색 조건이 다양해지면 repository 클래스의 다양한 검색 조건의 메소드가 많아진다. -> Specification 인터페이스 사용
- Specification 인터페이스를 List로 갖는 논리 Specification을 사용해서 복잡한 검색 조건으로 구현할 수 있다.
- 메모리를 이용한 조건 필터링 -> 성능 문제 발생 -> CriteriaBuilder와 Predicate를 이용한 검색 조건 구현
- Predicate toPredacte(Root<T> root, CriteriaBuilder cb) 인터페이스 -> 검색 조건 구현
- Specification 파라미터로 사용하는 메소드 정의 CriteriaBuilder -> CriteriaQuery -> CriteriaBuilder.where(spec.toPredicate(root, cb)) 메소드 전달 -> orderBy 메소드 전달 -> TypedQuery 생성 -> 실행
- 정렬 Order 객체는 CriteriaBuilder를 통해 생성할 수 있다. 하지만 응용 서비스 레이어에서 Order 객체를 접근할 수 없어 변화과정을 구현하자. -> Order 클래스 vs JPQL
- Specification & Order 인터페이스를 이용해 레포지토리 인프라 레이어 추상화
- 페이징 -> setFirstResult & setMasResults 메소드 이용
- 조회 전용 기능 필요한 경우 어그리거트 조합해서 데이터 제공 or 각종 통계 자료 -> 동적 인스턴스 생성 JPQL & Subselect 어노테이션
# 응용 서비스와 표현 영역
- 응용 영역 역할
```
- 트랜잭션 처리
- 도메인 로직 추가 (코드 응집도 낮음 & 중복코드 발생) -> 응용 레이어에서 도메인 로직 제거
- 이밴트 처리 -> 코드 복잡도 증가 & 도메인간 의조성 & 시스템 의존도 낮춤
```
- 응용 영역 구현
```
- 하나의 응용 서비스에서 기능 모두 구현
장점: 중복 코드 제거 쉬움
단점: 코드 크기가 커짐 -> 코드의 연관성이 낮아짐
- 구분되는 기능별로 서비스 별도 구현
장점: 코드 품질 유지
단점: 클래스 증가 -> Helper 클래스로 중복 코드 추출 가능
- 인터페이스를 이용한 구현
인프라 레이어와 결함도가 발생하는 경우 or 런타임에 구현 객체를 교체해야하는 경우 아니면 사용하지 말자. 테스트의 경우 mockito 사용 가능
- 응용 레이어에서 어그리거트 리턴
코드 응집도 낮춤 & 표현 영역에서 도메인 로직 수행할 수 있는 실수 증가 -> 표현 영역에는 필요한 데이터만 전달한다.
- 표현 영역에 의존 X
응용 레이어 단위 테스트가 어려움 & 응집도 낮춤 (HttpServeletRequest, HttpSession)
```
- 표현 영역 구현
```
- 입력 검증
표현 영역: 필수 값, 값 형식, 범위
응용 영역: 데이터 중복과 같은 논리적 오류
- 권한 관리
표현 영역: URL 필터
응용 영역: 메소드 어노테이션 AOP
도메인 영역: 어그리거트
- 조회 전용 기능
도메인 바로 사용
```
# 도메인 서비스
- 도메인 기능을 수행하기 위해 많은 어그리거트가 연관되어 기능 수행 책임을 결정하기 어려움 & 어그리거트 상태를 변경 or 상태값을 계산함 -> 도메인 서비스를 통해 구현한다.
- 도메인 서비스는 상태 값이 존재하지 않고 필요한 정보를 메소드 argument로 제공 받는다.
- 도메인 서비스를 사용하는 주체는 응용 서비스 or 어그리거트
```
- 어그리거트에서 사용
Order.calculateAmounts(disCalSvc: DiscountCalculationService, grade: MemberGrade)
- 응용 서비스에서 사용
TransferService.transfet(Account fromAcc, Account toAcc, Money amounts)
```
- 도메인 서비스 위치는 도메인 패키지에 위치한다. 도메인 클래스가 많아지면 model, service, repository로 분류 가능
- 도메인 서비스 로직이 고정되어 있지 않고 유동적인 경우 DIP를 적용할 수 있다. (외부 시스템 or 별도 엔진)