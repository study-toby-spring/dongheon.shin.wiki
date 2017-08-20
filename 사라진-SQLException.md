이전까지의 코드에서는 SQLException을 던지도록 선언했으나, JdbcTemplate을 적용한 이후에는 사라졌다. DataAccessException이라는 범용적인 런타임 예외를 반환하기 때문이다. 런타임 예외가 무엇인지, 예외가 발생할 경우 대처는 어떻게 해야 하는지에 대해 다루게 된다.

## 초난감 예외처리

초보가 가장 많이 하는 예외 처리는 다음과 같다.

1. 안한다
2. catch 절을 비운다
3. println, e.printStackTrace로 출력만 하고 끝낸다 : 이건 예외 처리가 아니다
4. 예외를 핸들링하지 않고 무조건 상위로 보낸다 : 어느 레이어에서 처리할 것인지에 대한 정책이 필요하다

예외 처리의 핵심은 '적절하게 흐름을 복구하던가 중단하고 관리자, 개발자에게 통보되어야 한다'는 것이다.

## 예외의 종류와 특징

### java.lang.Error

해당 클래스의 서브 클래스 집합군으로, OOM이나 ThreadDeath와 같이 시스템 레벨에서 비정상적인 문제가 발생했을 때 사용된다.
그래서 VM에서 발생하는 경우가 많고 애플리케이션 코드에서 핸들링 할 수 있는 문제가 아니므로 핸들링 할 수 없다.
따라서 시스템 레벨의 작업을 수행하는 경우가 아니라면 처리할 필요가 없다.

### java.lang.Exception과 CheckedException

개발자들이 만든 애플리케이션 코드의 작업 중에 예외 상황이 발생했을 경우에 사용된다.
이 집합군은 다시 CheckedException과 UncheckedException이 있는데 코드 상의 차이는 RuntimeException 상속 여부다.

자바는 RuntimeException에 대해서는 특별하게 취급하며, 이 예외를 발생하는 대상에 대해서는 try ~ catch로 감싸지 않는다.
반대로 CheckedException에 대해서는 try ~ catch로 감싸서 처리를 직접 하거나 throws 선언을 통해 위임해야 한다.

### RuntimeException과 UncheckedException

명시적인 예외처리를 하지 않는 예외 처리 클래스다.
UncheckedException은 프로그램의 오류가 있을 때 발생하도록 의도된 것이며, 미리 조건을 체크해서 수행하면 피할 수 있는 예외다.
CheckedException은 흐름을 정상으로 돌려놓을 수 있는 여지가 있는 경우에, UncheckedException은 시스템 오류가 발생했거나 사전 조건과 실수 문제만 해결되면 피할 수 있는 예외라는 점에서 차이가 있다.

## 예외 처리 방법

### 예외 복구

예외사항을 파악하고 문제를 해결해서 정상 상태로 돌려놓는 것을 의미하며, 다른 흐름으로 전환이 가능할 때 오류 대신 정상 흐름을 사용하도록 로직을 우회하는 것이다. 포인트는 사용자 입장에서 정상 흐름으로 되돌아 갔다는 것을 인지할 수 있도록 하는 것이다. 예외 복구는 try ~ catch로 흐름을 복구하도록 강제하는 CheckedException과 관계가 있다.

retry 정책 등이 이에 해당할 수 있으며 다음과 같이 작성할 수 있다.

```java
public void doSomethingWithRetry() {

    int tryCount = MAX_TRY_COUNT;

    while (tryCount-- > 0) {

        try {
    
            doSomething();
            return
        }
        catch(Exception e) {

            // 로깅 및 대기
        }
        finally {

            // 리소스 반납
        }
    }

    throw new RetryFailureException();
}
```

### 예외처리 회피

예외가 발생했을 때 로그를 남기고 Caller에게 던지는 방법이다.
예외 사항이 예외가 발생한 클래스가 아니라 Caller에게 더 의미있을 경우에 사용한다.

책에서 Jdbc를 예시로 들었는데 Jdbc를 사용하는 클라이언트 입장에서는 왜 예외가 발생했는지 알아야 할 필요성이 있다.
때문에 내부에서 처리하고 아무런 결과를 돌려주지 않기 보다는 예외를 밖으로 던져서 처리할 필요가 있다.

### 예외 전환

예외가 적절한 의미를 갖지 못하는 경우나 처리하기 쉽게 래핑할 목적으로 새로운 예외를 만들어 던지는 것을 의미한다.


## 예외처리 전략

### RuntimeException의 보편화

대응할 수 없는 CheckedException은 차라리 RuntimeException으로 전환하여 던지는 것이 낫다.
각 요청이 독립적으로 돌아오는 서버 환경의 경우는 흐름 사이에 간섭이 없기 때문에 중단이 가능하며, 서버 환경의 특성상 사용자와 커뮤니케이션하면서 흐름을 되돌릴 여지가 없기 때문이다.

### add() 메서드의 예외처리

SQLException의 에러 코드를 보고 DuplicateUserIdException으로 전환하도록 유도하고 있다.
DuplicateUserIdException는 흐름을 강제할수도, 런타임 예외를 상속받아 처리하지 않을 수도 있다.

문제는 초기에 `MysqlErrorNumbers`로 에러 코드를 체크하는 부분에서 서비스에 의존하게끔 작성되어 있다는 점인데, SqlErrorCodeTranslator와 상황별 코드 매핑 정보를 활용하여 공통된 예외를 발생하도록 수정할 수 있다.

### 애플리케이션 예외

애플리케이션 자체의 비즈니스 로직에 의해 의도적으로 발생된 예외를 의미한다.


## SQLException은 어떻게 됐나

SQLException이 없어진 이유는 간단하다.
대부분의 SQLException은 쿼리 오타, 커넥션 문제 등 복구가 불가능하며 이 상황을 호출한 Caller에 전달해야 하기 때문이다.