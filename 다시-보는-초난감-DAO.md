## 예외처리 기능을 갖춘 DAO

DB 커넥션은 제한적인 리소스다. 

실제로 작업한 내용 중에 이를 경험했던 적이 있는데, 데이터가 많은 테이블에 인덱스를 설계하지 않고 배포해서 timeout이 발생하고 retry를 수행하면서 비교적 오랜 기간동안 커넥션을 점유하는 문제가 생겼다. 결국에는 많이 호출되는 경우에 대한 인자 조합으로 인덱스를 추가해서 해결했다.

어쨋거나 몸소 체험하니 느끼는 바로, 필요한만큼 리소스를 활용했으면 반납해야 한다. 그러기 위해서는 항상 다음 구조를 적용해야 한다.

```java
void func() {

    Connection connection = ...

    try { 

        // TODO : do something with connection
    }
    catch (SQLException e) {
    }
    finally {
        
        if (connection != null) {
            try {
                connection.close();
            }
            catch (SQLException e) { ... }
        }
    }
}
```