## 개요

`Spring`은 구버전부터 신규 버전 (물론 책에서는 3.1 기준이지만, 현재 버전까지도)까지 호환성을 지원한다. DI와 같이 이전에 언급했던 객체 지향의 원리를 도입했기 때문이다.

그 와중에 자바 언어의 변화와 `Spring`에도 큰 변화가 있었는데, 크게 두 가지로 정리할 수 있다.

### 애노테이션의 메타정보 활용

애노테이션이 도입된 후로, 코드에 어노테이션을 담아 메타정보로 활용하는 경우가 있다.
애노테이션은 선언할 때 `@Retention(RetentionPolicy)`로 어느 시점까지 유지할 지 정할 수 있으며, 몇 가지 정보를 담아 사용할 수 있다.

```java
// RetentionPolicy.SOURCE : 컴파일 이후에 사라지는 정보
// RetentionPolicy.CLASS : 객체 생성 시점에 사라지는 정보
// RetentionPolicy.RUNTIME : 런타임에도 유지되는 정보

@Retention(RetentionPolicy.RUNTIME)
public @interface ContentType {

    String type();
    boolean valid();
}
```

```java
Annotation annotation = Content.class.getAnnotation(ContentType.class);

if (annotation != null) {

    ContentType meta = (ContentType) annotation;

    // TODO : 인터페이스에 선언한 함수로 값을 저장할 수 있으며, 불러와 별도의 로직을 구성할 수 있음
}
```

애노테이션은 그 자체의 문법으로는 원래 로직에 개입하지 못한다는 점에서 안전하다. 상속이나 오버라이딩, 타입 부여 등에도 전혀 관여하지 않는 것을 보면 안전하다는 뜻을 이해할 수 있다.

결론적으로 애노테이션은 별도의 로직을 생성하기 위한 메타 정보를 제공하기 위해 사용하는데, 이 과정이 이전에 XML에서 참조하던 방식과 많이 비슷했기 때문에 쉽게 도입할 수 있었던 것 같다. XML 기반의 설정 방식은 코드로 짠 내용 중에 XML 설정 파일에 등록된 대상을 조합한다면, 애노테이션 기반의 설정 방식은 애노테이션을 사용한 클래스를 수집해서 스스로 조합하는 방식 정도가 될 수 있다. 

장점이라면 애노테이션 방식은 빈을 등록할 때 코드가 들어갈 수 있기 때문에 조금 더 유연한 설정이 가능하며, IDE의 지원을 받는 것도 가능하다.
가령 어떤 클래스에 애노테이션으로 표현할 수 있는 정보를 XML로 풀려면 다음과 같이 길게 써야한다.

```xml
<namespace:annotation prop="target" class="TargetClass" prop="value"/>
```

하지만 정보를 갱신하려면 별도의 빌드 과정이 수반되어야 하는 단점이 있다.

어쨋거나 애노테이션을 활용하는 방식은 `Spring` 2.5에 처음 도입되었으며, 3.0에 확장되기 시작하여 3.1에는 모든 범위에 적용되어 `Spring Boot`같은 환경에서는 아예 XML을 사용하지 않고도 설정 정보를 관리할 수 있다.

### 정책과 관례를 이용한 프로그래밍

`Spring`을 배우면서 가장 어려웠던 부분은 설정은 자동으로 되는 것 같은데, 내부 원리를 이해하기 어려웠던 것이 가장 컸다.
가령 `@Transactional` 등의 애노테이션으로 트랜잭션을 선언적으로 적용할 수 있다는 것은 알 수 있지만, 내부적으로 원리를 이해하는 것이 쉽지 않았다. 다만 `@Cacheable`, `@Autowired` 등의 애노테이션을 추가하면 자동으로 설정해준다는 것만 알 수 있었다. 이것이 나름의 정책과 관례라고 본다.

`CoC - Convention over Configuration`는 관례를 권고하고 설정을 최소화하여 빠르게 개발할 수 있도록 지원하는 프로그래밍 방식으로 루비로부터 시작하여 많은 인기를 끌고 있다. 이런 방식도 `Spring`에 도입되어 있는데 코드를 다루면 조금씩 익숙해지는 것을 느낄 수 있을 것이다. 결국에 관습의 목적은 작성하는 내용을 줄이고 자동화하는 것이다.

점차 `Spring`에서는 애노테이션을 활용한 관습이 자리잡기 시작해서 `Spring Boot`에서는 기본 템플릿 구조에 XML 설정 파일을 두고 있지 않다.

## 자바 코드를 이용한 빈 설정

### 설정 정보 이동

XML은 `@PostConstruct`와 표준 애노테이션이 붙은 기능을 사용하려면 `<context:annotation-config>`을 사용해야 한다. 그러나 `@Configuration`으로 빈을 구성할 경우, 컨테이너가 빈을 등록하는 과정에서 빈 후처리기를 등록해주기 때문에 이 과정을 생략할 수 있다.

### 빈 객체 선언

기존에 `<bean>`으로 등록했던 설정을 `@Bean` 애노테이션이 붙은 함수 형태로 변환 가능하다.
다른 객체에 대한 의존성을 가지고 있는 빈 객체는 주입을 받을 때, `@Bean` 애노테이션이 붙은 함수를 직접 호출함으로써 구성 가능하다.

```java
@Configuration
public class SpringPracticeConfiguration {

    @Bean
    public DataSource dataSource() {

        SimpleDriverDataSource dataSource = new SimpleDriverDataSource();

        dataSource.setDriverClass(Driver.class);
        dataSource.setUrl("jdbc:mysql://localhost:3306/spring");
        dataSource.setUsername("user");
        dataSource.setPassword("user_password");

        return dataSource;
    }

    @Bean
    public PlatformTransactionManager transactionManager() {

        DataSourceTransactionManager transactionManager = new DataSourceTransactionManager();
        transactionManager.setDataSource(dataSource());

        return transactionManager;
    }
}
```

특이한 점은 여기서 `PlatformTransactionManager`의 의존성을 구성하기 위해서 `dataSource()` 함수를 호출하는데, 이 때에도 빈의 스코프가 유지되므로 새로운 객체가 생성되지 않는다. 간단히 테스트 코드를 작성해봤는데 다음 케이스가 통과하는 것을 볼 수 있다.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = SpringPracticeConfiguration.class)
public class SpringPracticeConfigurationTest {

    @Autowired
    private DataSource dataSource;

    @Autowired
    private PlatformTransactionManager transactionManager;

    @Test
    public void checkInjectionEquality() throws Exception {

        DataSourceTransactionManager manager = (DataSourceTransactionManager) transactionManager;
        assertThat(dataSource == manager.getDataSource(), is(true));
    }
}
```



## 빈 스캐닝과 자동 와이어링

## 컨텍스트 분리와 @Import

## 프로파일

## 빈 설정의 재사용과 @Enable*