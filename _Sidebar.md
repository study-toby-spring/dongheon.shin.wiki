Spring의 이해와 원리

0. 들어가며

- [[ Spring이란 무엇인가 | Spring이란 무엇인가 ]]
- [[ Spring의 성공 요인 | Spring의 성공 요인 ]]
- [[ Spring 학습과 활용의 어려움 | Spring 학습과 활용의 어려움 ]]
- [[ Spring 3.0의 달라진 기능 | Spring 3.0의 달라진 기능 ]]
- [[ Spring 3.1에 추가된 새로운 기능 | Spring 3.1에 추가된 새로운 기능 ]]

1. 오브젝트와 의존관계

- [[ 초난감 DAO | 초난감 DAO ]]
- [[ DAO의 분리 | DAO의 분리 ]]
- [[ DAO의 확장 | DAO의 확장 ]]
- [[ 제어의 역전 (IoC) | 제어의 역전 (IoC) ]]
- [[ Spring의 IoC | Spring의 IoC ]]
- [[ 싱글톤 레지스트리와 오브젝트 스코프 | 싱글톤 레지스트리와 오브젝트 스코프 ]]
- [[ 의존관계 주입 (DI) | 의존관계 주입 (DI) ]]
- [[ XML을 이용한 설정 | XML을 이용한 설정 ]]

2. 테스트

- [[ UserDaoTest 다시 보기 | UserDaoTest 다시 보기 ]]
- [[ UserDaoTest 개선 | UserDaoTest 개선 ]]
- [[ 개발자를 위한 테스팅 프레임워크 JUnit | 개발자를 위한 테스팅 프레임워크 JUnit ]]
- [[ Spring 테스트 적용 | Spring 테스트 적용 ]]
- [[ 학습 테스트로 배우는 Spring | 학습 테스트로 배우는 Spring ]]

3. 템플릿

- [[ 다시 보는 초난감 DAO | 다시 보는 초난감 DAO ]]
- [[ 변하는 것과 변하지 않는 것 | 변하는 것과 변하지 않는 것 ]]
- [[ JDBC 전략 패턴의 최적화 | JDBC 전략 패턴의 최적화 ]]
- [[ 컨텍스트와 DI | 컨텍스트와 DI ]]
- [[ 템플릿과 콜백 | 템플릿과 콜백 ]]
- [[ Spring의 JDBC Template | Spring의 JDBC Template ]]

4. 예외

- [[ 사라진 SQLException | 사라진 SQLException ]]
- [[ 예외 전환 | 예외 전환 ]]

5. 서비스 추상화

- [[ 사용자 레벨 관리 기능 추가 | 사용자 레벨 관리 기능 추가 ]]
- [[ 트랜잭션 서비스 추상화 | 트랜잭션 서비스 추상화 ]]
- [[ 서비스 추상화와 단일 책임 원칙 | 서비스 추상화와 단일 책임 원칙 ]]
- [[ 메일 서비스 추상화 | 메일 서비스 추상화 ]]

6. AOP

- [[ 트랜잭션 코드의 분리 | 트랜잭션 코드의 분리 ]]
- [[ 고립된 단위 테스트 | 고립된 단위 테스트 ]]
- [[ 다이내믹 프록시와 팩토리 빈 | 다이내믹 프록시와 팩토리 빈 ]]
- [[ Spring의 프록시 팩토리 빈 | Spring의 프록시 팩토리 빈 ]]
- [[ Spring AOP | Spring AOP ]]
- [[ 트랜잭션 속성 | 트랜잭션 속성 ]]
- [[ 애노테이션 트랜잭션 속성과 포인트컷 | 애노테이션 트랜잭션 속성과 포인트컷 ]]
- [[ 트랜잭션 지원 테스트 | 트랜잭션 지원 테스트 ]]

7. Spring 핵심 기술의 응용

- [[ SQL과 DAO의 분리 | SQL과 DAO의 분리 ]]
- [[ 인터페이스의 분리와 자기참조 빈 | 인터페이스의 분리와 자기참조 빈 ]]
- [[ 서비스 추상화 적용 | 서비스 추상화 적용 ]]
- [[ 인터페이스 상속을 통한 안전한 기능 확장 | 인터페이스 상속을 통한 안전한 기능 확장 ]]
- [[ DI를 이용해 다양한 구현 방법 적용하기 | DI를 이용해 다양한 구현 방법 적용하기 ]]
- [[ Spring 3.1의 DI | Spring 3.1의 DI ]]

8. Spring이란 무엇인가

- [[ Spring의 정의 | Spring의 정의 ]]
- [[ Spring의 목적 | Spring의 목적 ]]
- [[ POJO 프로그래밍 | POJO 프로그래밍 ]]
- [[ Spring의 기술 | Spring의 기술 ]]

9. Spring 프로젝트 시작하기

- [[ 자바 엔터프라이즈 플랫폼과 Spring 애플리케이션 | 자바 엔터프라이즈 플랫폼과 Spring 애플리케이션 ]]
- [[ 개발도구와 환경 | 개발도구와 환경 ]]
- [[ 애플리케이션 아키텍쳐 | 애플리케이션 아키텍쳐 ]]

Spring의 기술과 선택

1. IoC 컨테이너와 DI

- [[ IoC 컨테이너 : 빈 팩토리와 애플리케이션 컨텍스트 | IoC 컨테이너 : 빈 팩토리와 애플리케이션 컨텍스트 ]]
- [[ IoC/DI를 위한 빈 설정 메타정보 작성 | IoC/DI를 위한 빈 설정 메타정보 작성 ]]
- [[ 프로토타입과 스코프 | 프로토타입과 스코프 ]]
- [[ 기타 빈 설정 메타정보 | 기타 빈 설정 메타정보 ]]
- [[ Spring 3.1의 IoC 컨테이너와 DI | Spring 3.1의 IoC 컨테이너와 DI ]]

2. 데이터 액세스 기술

- [[ 공통 개념 | 공통 개념 ]]
- [[ JDBC | JDBC ]]
- [[ iBatis SqlMaps | iBatis SqlMaps ]]
- [[ JPA | JPA ]]
- [[ Hibernate | Hibernate ]]
- [[ 트랜잭션 | 트랜잭션 ]]
- [[ Spring 3.1의 데이터 액세스 기술 | Spring 3.1의 데이터 액세스 기술 ]]

3. Spring 웹 기술과 Spring MVC

- [[ Spring의 웹 프레젠테이션 계층 기술 | Spring의 웹 프레젠테이션 계층 기술 ]]
- [[ Spring 웹 애플리케이션 환경 구성 | Spring 웹 애플리케이션 환경 구성 ]]
- [[ 컨트롤러 | 컨트롤러 ]]
- [[ 뷰 | 뷰 ]]
- [[ 기타 전략 | 기타 전략 ]]
- [[ Spring 3.1의 MVC | Spring 3.1의 MVC ]]

4. Spring @MVC

- [[ @RequestMapping 핸들러 매핑 | @RequestMapping 핸들러 매핑 ]]
- [[ @Controller | @Controller ]]
- [[ 모델 바인딩과 검증 | 모델 바인딩과 검증 ]]
- [[ JSP 뷰와 form 태그 | JSP 뷰와 form 태그 ]]
- [[ 메시지 컨버터와 AJAX | 메시지 컨버터와 AJAX ]]
- [[ MVC 네임스페이스 | MVC 네임스페이스 ]]
- [[ @MVC 확장 포인트 | @MVC 확장 포인트 ]]
- [[ URL과 리소스 관리 | URL과 리소스 관리 ]]
- [[ Spring 3.1의 @MVC | Spring 3.1의 @MVC ]]

5. AOP와 LTW

- [[ Aspect AOP | Aspect AOP ]]
- [[ AspectJ와 @Configurable | AspectJ와 @Configurable ]]
- [[ LTW | LTW ]]
- [[ Spring 3.1의 AOP와 LTW | Spring 3.1의 AOP와 LTW ]]

6. 테스트 컨텍스트 프레임워크

- [[ 테스트 컨텍스트 프레임워크 | 테스트 컨텍스트 프레임워크 ]]
- [[ 트랜잭션 지원 테스트 (1) | 트랜잭션 지원 테스트 (1) ]]
- [[ Spring 3.1의 컨텍스트 테스트 프레임워크 | Spring 3.1의 컨텍스트 테스트 프레임워크 ]]

7. Spring의 기타 기술과 효과적인 학습 방법

- [[ Spring 기술과 API를 효과적으로 학습하는 방법 | Spring 기술과 API를 효과적으로 학습하는 방법 ]]
- [[ IoC 컨테이너 DI | IoC 컨테이너 DI ]]
- [[ SpEL | SpEL ]]
- [[ OXM | OXM ]]
- [[ 리모팅과 웹 서비스, EJB | 리모팅과 웹 서비스, EJB ]]
- [[ 태스크 실행과 스케쥴링 | 태스크 실행과 스케쥴링 ]]
- [[ 캐시 추상화 (Spring 3.1) | 캐시 추상화 (Spring 3.1) ]]
- [[ @Enable 애노테이션을 이용한 빈 설정 정보 모듈화 | @Enable 애노테이션을 이용한 빈 설정 정보 모듈화 ]]