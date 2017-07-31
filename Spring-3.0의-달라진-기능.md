## Java 5, Jave EE 6

`Spring 3.0`은 Java 5 (enum, generic, auto boxing)의 특징을 살리면서 Java EE 6의 일부 스펙 (eg. JSR-330 : DI)이 반영된 프로젝트다. 그 외에도 JPA나 Bean Validation 등 내가 지금 `Spring`에서 사용하고 있는 대부분의 기능이 이 시점에 포함되었다.

## SpEL

3.0에 포함된 표현식 언어로, 빈 설정이나 뷰 등에서 폭 넓게 사용할 수 있다는 장점이 있으며, API를 사용하여 직접 기능을 확장할 수 있다.

## 자바 코드를 이용한 DI 설정과 DIJ

이전까지는 XML을 사용한 설정 기능만 제공했으나, 3.0부터는 @Configuration과 @Bean과 같은 어노테이션을 사용하여 DI 정보를 구축할 수 있게 되었다.

## @MVC와 REST

@MVC는 애노테이션을 적극적으로 활용하여 웹 프레젠테이션 계층의 구현을 보다 간편하게 도와줬으며, RestTemplate을 제공하여 REST API 구현을 보다 쉽게 할 수 있는 기반을 제공한다.

## 내장형 DB 지원

사실 요즘에 와서는 얼마나 의미가 있을 지 모르겠다. 대부분 내장형 DB를 사용하는 경우라면 예제에서 본 경우밖에 없었고 세션 클러스터링, NoSQL 혹은 RDB를 사용하면서 대부분 관리 서버를 별도로 빼는 것을 많이 봤을 뿐이지, 내장형 DB를 활용한 사례는 아직까지는 못 봤다. 무튼 그렇다고 ...

## Converter, ConversionService, Formatter

기존에 사용하던 PropertyEditor를 대신할 수 있는 표준 스펙이 추가되었다. 예전에 Enum 타입을 웹 API로 받아 처리할 때 변경할 목적으로 ConversionService에 Converter를 만들어 추가했던 기억이 어렴풋이 난다.

PropertyEditor에 비해 Converter가 갖는 장점이라면 멀티 스레딩 환경에서도 안전하며 애노테이션과 같은 메타 정보를 변환에 활용할 수 있다는 점이 장점이다. Formatter는 웹 환경에 특화된 부분이라고는 하는데 확인이 필요할 것 같다.