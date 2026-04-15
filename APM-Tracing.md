
# 🛣️ APM Tracing Guide
## 📄 [공식 참고 문서](https://www.elastic.co/docs/reference/apm/agents/java/public-api)
> 해당 내용은 APM Java agent 내부 문서를 참고했습니다.

# Tracer API
tracer를 사용하면 현재 활성화된 트랜잭션과 스팬에 접근할 수 있습니다. 또한 예외를 추적하는 데에도 사용할 수 있습니다.  

API를 사용하려면 클래스의 정적 메서드를 호출하기만 하면 됩니다. `co.elastic.apm.api.ElasticApm`  
여기서 말한 호출은
```java
import co.elastic.apm.api.
```
를 얘기합니다.  

## Transaction currentTransaction()
현재 활성화된 Transaction를 반환합니다.  
Transaction은 span의 부모로 하나의 요청을 추적하는 단위입니다.  

```java
import co.elastic.apm.api.ElasticApm;
import co.elastic.apm.api.Transaction;

Transaction transaction = ElasticApm.currentTransaction();
```
진행 중인 transaction이 없을 경우 이건 아무것도 반환하지 않습니다.

## Span currentSpan()
현재 활성화된 span 또는 transaction를 반환합니다.  
```java
import co.elastic.apm.api.ElasticApm;
import co.elastic.apm.api.Span;

Span span = ElasticApm.currentSpan();
```
현재 스팬이 없으면 이 메서드는 아무 작업도 하지 않는 span를 반환합니다.  
이 메서드가 아무 작업도 하지 않는 스팬을 반환하더라도 예외를 잡을 수 있습니다.  
이러한 예외는 스팬이나 트랜잭션과 연결되지 않습니다.

💡Tip : ElasticApm.startTransaction()를 호출해서 생성된 Transactions은 이 메서드를 호출할 수 없습니다.

## Span currentSpan()
현재 활성화된 Span 또는 Transaction를 반환합니다.  
현재 span이 없는 경우 이 메서드는 아무 작업도 하지 않는 span를 반환합니다.  
아무 작업도 하지 않는 span를 반환하더라도 예외를 잡을 수 있습니다. 이러한 예외는 span이나 transaction으로 연결되지 않습니다.  
```java
import co.elastic.apm.api.ElasticApm;
import co.elastic.apm.api.Span;

Span span = ElasticApm.currentSpan();
```
💡Tip : startSpan()이나 startSpan(String, String, String)를 호울하여 생성한 Span은 이 메서드를 호출할 수 없습니다.  

## Transaction startTransaction()
이 메서드는 custom transaction를 만들어서 사용할 수 있습니다.  
참고로 agent는 애플리케이션이 HTTP 요청을 수신할 때마다 이를 자동으로 수행합니다.  

이것은 트랜잭션이 완료되었을 때 void end()를 호출하는 것이 중요합니다.  
최고의 실행 방식은 try-catch-finally block으로 감싸서 사용하는 것입니다.
```java
Transaction transaction = ElasticApm.startTransaction();
try {
    transaction.setName("MyController#myAction");
    transaction.setType(Transaction.TYPE_REQUEST);
    // do your thing...
} catch (Exception e) {
    transaction.captureException(e);
    throw e;
} finally {
    transaction.end();
}
```

## Transaction startTransactionWithRemoteParent(HeaderExtractor)
Transaction startTransaction()와 유사하지만 이 트랜잭션은 원격 parent의 자식으로 생성합니다.  
- headerExtractor : 헤더 이름을 입력받아 해당 이름을 가진 첫 번째 header를 반환하는 함수형 interface입니다.

```java
// Hook into a callback provided by the framework that is called on incoming requests
public Response onIncomingRequest(Request request) throws Exception {
    // creates a transaction representing the server-side handling of the request
    Transaction transaction = ElasticApm.startTransactionWithRemoteParent(key -> request.getHeader(key));
    try (final Scope scope = transaction.activate()) {
        String name = "a useful name like ClassName#methodName where the request is handled";
        transaction.setName(name);
        transaction.setType(Transaction.TYPE_REQUEST);
        return request.handle();
    } catch (Exception e) {
        transaction.captureException(e);
        throw e;
    } finally {
        transaction.end();
    }
}
```
`Transaction transaction = ElasticApm.startTransactionWithRemoteParent(key -> request.getHeader(key));`  
서블릿의 Request에 request.getHeader를 통해 key 값으로 해당 header의 값을 꺼냅니다.  
이는 header 중에서 traceparent 또는 tracestate 와 같은 키을 찾아 값을 반환합니다.  

`try (final Scope scope = transaction.activate()) {`
현재 스레드를 트랜잭션에 등록합니다.
`.activate()`를 하면 이 트랜잭션을 현재 ThreadLocal 컨텍스트에 넣습니다.  
이렇게하면 이후 .currentTransaction()를 통해 호출할 수 있습니다.  

`String name = "a useful name like ClassName#methodName where the request is handled";`  
이는 네이밍 규칙을 설명하고 있습니다.  
요청이 처리되는 위치를 알 수 있도록 `ClassName#methodName`와 같이 이름을 지어라는 의미입니다.  

💡Tip : 프로토콜이 다중값 헤더를 지원하는 경우 Transaction startTransactionWithRemoteParent(HeaderExtractor, HeadersExtractor)을 사용하면 됩니다.


## Transaction startTransactionWithRemoteParent(HeaderExtractor, HeadersExtractor)
Transaction startTransaction()와 유사합니다.
- headerExtractor 헤더 이름을 입력받아 해당 이름을 가진 첫 번째 헤더를 반환하는 함수형 인터페이스입니다.
- headersExtractor 헤더 이름을 입력받아 해당 이름을 가진 모든 헤더를 반환하는 함수형 인터페이스입니다.

```java
// Hook into a callback provided by the framework that is called on incoming requests
public Response onIncomingRequest(Request request) throws Exception {
    // creates a transaction representing the server-side handling of the request
    Transaction transaction = ElasticApm.startTransactionWithRemoteParent(request::getHeader, request::getHeaders);
    try (final Scope scope = transaction.activate()) {
        String name = "a useful name like ClassName#methodName where the request is handled";
        transaction.setName(name);
        transaction.setType(Transaction.TYPE_REQUEST);
        return request.handle();
    } catch (Exception e) {
        transaction.captureException(e);
        throw e;
    } finally {
        transaction.end();
    }
}
```

request::getHeader나 request::getHeaders로 가져오는 정보인  
traceparent나 tracestate에서 traceparent는 고유 식별값인 uuid값 하나가 들어가지만  
tracestate는 각 APM 도구가 trace를 이어가기 위해 붙이는 내부 메타데이터 공간이라서 여러 값이 들어갈 수 있다.  

그래서 이러한 복수값은 request::getHeaders로 가져온다.  

## void setServiceInfoForClassLoader(ClassLoader, String, String)
service name과 version으로 하나의 classLoader를 연관 짓습니다.  
이 연관은 트랜잭션이 시작될 때 자동 감지된 서비스 이름과 version을 덮어쓰는데 사용합니다.  

💡 클래스 로더가 이미 서비스 이름 및 버전과 연결되어 있는 경우 기존 정보는 덮어 쓰여지지 않습니다.  

## Annotation API
이 API는 사용자 지정 span과 transaction을 더 쉽게 생성할 수 있는 두 가지 어노테이션이 포함되어 있습니다.  
메서드 위에 해당 어노테이션을 추가하기만 하면 agent가 해당 트랜잭션과 스팬을 생성하고 보고하는 작업을 처리합니다.  
또한 처리되지 않은 예외도 모두 포착합니다.  

💡application_packages 설정을 구성해야 합니다. 그렇지 않으면 주석이 무시됩니다.  
APM은 JVM 안에서 모든 걸 봅니다.  
`Spring 프레임워크 코드, Tomcat 코드, MyBatis 코드`  
따라서 `elastic.apm.application_packages=com.myapp`와 같이 추적 범위를 설정해줘야합니다.  

## @CaptureTransaction
해당 어노테이션이 붙은 메서드는 메서드의 transaction를 만듭니다.  
단, 이 방법은 동일 스레드에 활성 트랜잭션이 없을 때만 작동합니다.  
- value : transaction의 이름, 기본값 = ClassName#methodName
- type : transactino의 유형, 기본값 = request

💡이 어노테이션을 사용하면 해당 어노테이션이 지정된 메서드에 진입할 때 암묵적으로 트랜잭션이 생성되고 활성화합니다. 해당 메서드가 종료되기 전에 암묵적으로 트랜잭션이 종료되고 비활성화됩니다.  

## @CaptureSpan
해당 어노테이션된 메서드는 활성화된 span 또는 transaction의 자식 span를 생성합니다.

현재 진행 중인 스팬이나 transaction이 없는 경우, 스팬은 생성되지 않습니다.
- value : 스팬의 이름, 기본값 = ClassName#methodName
- type : 스팬 유형, 기본값 app
- subtype : 스팬의 하위 유형, 기본값 = empty string
- action : 스팬과 관련된 작업, 기본값 = empty string
- discardable : 기본적으로 특정 상황에서 버려질 수 있습니다. 이 속성을 false로 설정하면 span을 버릴 수 없게 됩니다.
- exit : 기본적으로 스팬의 내부 스팬이며, 종료 스팬은 중첩 스팬 생성을 예방하고 데이터베이스 또는 타사 서비스와 같은 외부 시스템 호출을 나타내는 데 사용됩니다.

💡이 어노테이션을 사용하면 어노테이션이 지정된 메서드에 진입할 때 Span이 암묵적으로 생성되고 활성화됩니다. 또한 어노테이션이 지정된 메서드를 나가기 전에 Span이 암묵적으로 종료되고 비활성화됩니다

이어서. .... .