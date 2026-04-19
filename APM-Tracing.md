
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

클래스 로더에 대해 자세히 정리해봤으니 참고하시길 바랍니다. [클래스 로더란?](https://chan2chany.tistory.com/7)  
여기서 버전은 필터를 하기 위한 추가 태그로 이해하면 된다.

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

## @Traced
현재 활성화된 스팬 또는 트랜잭션의 자식으로 스팬이 생성됩니다.  
현재 스팬이 없을 경우 트랜잭션이 생성됩니다.  

만약 메서드가 진입점(a transaction)이나 트랜잭션 내의 작업 단위가 될 수도 있는 경우 `@CaptureSpan` 이나 `@CaptureTransaction` 대신에 이 어노테이션을 사용하면 됩니다.  
- value : span이나 transaction의 이름입니다, 기본값 = ClassName#methodName
- type : span이나 transaction의 타입입니다, 기본값 = transactions은 request, span은 app
- subtype : span의 subtype (ex. mysql : DB span), 기본값 = 빈문자열, 트랜잭션을 만들 땐 아무 효과가 없습니다.
- action : span과 관련된 action 입니다 (ex.query : DB span) . 기본값 = 빈문자열 ,트랜잭션 생성 시 아무 효과 없습니다.
- discardable : 기본적으로 특정 시나리오에서는 spans이 버려질 수 있습니다. 값을 `false`로 두면 span은 안 버려집니다. 이 속성은 만약 생성된 이벤트가 Transaction인 경우에는 아무 효과가 없습니다.

💡이 어노테이션을 사용하면 span 또는 transaction이 암묵적으로 생성하고 어노테이션이 지정된 메서드에 진입할 때 활성화됩니다. 또한 어노테이션이 지정된 method에 진입할 때 활성화됩니다. 어노테이션이 지정된 메서드를 종료하기 전에 암묵적으로 스팬 또는 트랜잭션이 종료되고 비활성화됩니다.

## Transaction API
트랜잭션은 모니터링 대상 서비스에서 발생하는 이벤트를 나타내는 agent가 캡처한 데이터이며 여러 span을 논리적 그룹으로 묶습니다. 트랜잭션은 Span 서비스의 첫 번째 span이면 entry span이라고도 합니다.  

Transaction은 Span의 하위 유형입니다. 따라서 이 메서드는 span이 가지고 있는 모든 method를 가지고 있으며 거기에 추가적인 메서드를 가지고 있습니다.  

💡`void end()` 메서드를 호출한 후 다른 메서드를 호출하는 것은 허용되지 않습니다. 오로지 라이프사이클을 제어할 수 있을 때만 사용할 수 있습니다. 예를 들어 span이 다른 스레드에서 종료된다면 `void end()`와 `Transaction setLabel(String key, value) 메서드 사이에 경쟁이 일어난다면 이 라벨을 추가하면 안됩니다.  

ex)
```java
Span span = tracer.createSpan("task");

executor.submit(() -> {
    span.setLabel("step", "A 완료");
});

executor.submit(() -> {
    span.end();
});
```
하나의 span를 다른 스레드에서는 `.setLabel()` 또 다른 스레드에서 `.end()`를 각각이 따로 하고 있음, 어떤 스레드가 먼저 실행될 지 모르는 상태 만약 `.end()`가 먼저 실행되고 나서 `.setLabel()`이 실행되면 문제 상황 발생  

## Transaction setName(String name) 
현재 트랜잭션에서 이름을 재정의합니다. 지원되는 프레임워크의 경우 트랜잭션 이름은 자동으로 결정되며 이 메서드를 사용하여 재정의할 수 있습니다.

## Transaction setType(String type)
트랜잭션 유형을 설정합니다. 그것들은 request라는 특별한 타입이 있는데 이는 http 요청이 감지될 때 에이전트가 자동으로 생성하는 트랜잭션에 사용된다.  
ex)  
```java
transaction.setType(Transaction.TYPE_REQUEST);
```

## Transaction setFrameworkName(String frameworkName)
이 함수는 해당 `service.framework.name` 필드를 수동으로 설정할 수 있는 방법을 제공합니다.  
지원되는 프레임워크의 경우 프레임워크 이름은 자동으로 결정되며 이 함수를 사용해 재정의할 수 있습니다.  
null이나 빈 문자열을 입력하면 agent가 이 필드를 생략합니다.  

## Transaction setServiceInfo(String serviceName, String serviceVersion)
이 트랜잭션 및 하위 스팬에 대한 서비스 이름과 버전을 설정합니다.  
💡자식 스팬이 이미 생성된 후에 이 메서드를 호출하면 서비스 이름과 버전이 잘 못 될 수 있습니다. 왜냐하면 이미 만들어진 자식 span은 생성 시점의 service 정보를 복사해서 들고 있기 때문입니다. 

## Transaction useServiceInfoForClassLoader(ClassLoader classLoader) 
지정된 클래스 로더와 지정된 서비스 이름과 버전을 설정하면 이 트랜잭션과 하위 스팬에 적용됩니다.
💡자식 스팬이 이미 생성된 후에 이 메서드를 호출하면 서비스 이름과 버전이 잘 못 될 수 있습니다. 왜냐하면 이미 만들어진 자식 span은 생성 시점의 service 정보를 복사해서 들고 있기 때문입니다.

## Transaction setLabel(String key, value)
Label은 트랜잭션, 스팬, 에러에 인덱싱된 정보를 추가하는데 사용됩니다.  
인덱싱 되었다는 것은 데이터가 Elasticsearch에서 검색 및 집계 가능하다는 것을 의미합니다.  
여러 개의 Label은 서로 다른 키-값 쌍으로 정의할 수 있습니다.  
- Elasticsearch의 type : object
- Elasticsearch의 field : labels  
Lable 값은 String, boolean 또는 nubmer일 수 있습니다. 특정 키에 대한 label은 Elasticsearch에서 동일한 위치에 저장되므로 특정 키의 모든 레이블 값은 동일한 데이터 형식을 가져야 합니다. 키당 여러 데이터 형식을 사용하면 예외가 발생합니다.(ex. {foo: bar}, {foo: 42})

💡 사용자가 지정하는 label을 너무 많이 정의하지 마십시요 인덱스에 고유 필드를 너무 많이 정의하면 매핑이 폭발적으로 증가할 수 있습니다.  
📓 label은 인덱스의 필드로 생성됩니다. 따라서 label를 계속 생성하면 매핑되는 필드 구조가 계속해서 늘어나기 때문에 노드(JVM) "필드 정보"를 계속 드는 메모리 사용량이 늘어나게 되며 스키마가 계속 커지게 됩니다.   

## Transaction addCustomContext(String key, value)
custom context는 트랜잭션에 인덱싱되지 않은 사용자 지정 컨텍스트 정보를 추가하는데 사용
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

클래스 로더에 대해 자세히 정리해봤으니 참고하시길 바랍니다. [클래스 로더란?](https://chan2chany.tistory.com/7)  
여기서 버전은 필터를 하기 위한 추가 태그로 이해하면 된다.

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

## @Traced
현재 활성화된 스팬 또는 트랜잭션의 자식으로 스팬이 생성됩니다.  
현재 스팬이 없을 경우 트랜잭션이 생성됩니다.  

만약 메서드가 진입점(a transaction)이나 트랜잭션 내의 작업 단위가 될 수도 있는 경우 `@CaptureSpan` 이나 `@CaptureTransaction` 대신에 이 어노테이션을 사용하면 됩니다.  
- value : span이나 transaction의 이름입니다, 기본값 = ClassName#methodName
- type : span이나 transaction의 타입입니다, 기본값 = transactions은 request, span은 app
- subtype : span의 subtype (ex. mysql : DB span), 기본값 = 빈문자열, 트랜잭션을 만들 땐 아무 효과가 없습니다.
- action : span과 관련된 action 입니다 (ex.query : DB span) . 기본값 = 빈문자열 ,트랜잭션 생성 시 아무 효과 없습니다.
- discardable : 기본적으로 특정 시나리오에서는 spans이 버려질 수 있습니다. 값을 `false`로 두면 span은 안 버려집니다. 이 속성은 만약 생성된 이벤트가 Transaction인 경우에는 아무 효과가 없습니다.

💡이 어노테이션을 사용하면 span 또는 transaction이 암묵적으로 생성하고 어노테이션이 지정된 메서드에 진입할 때 활성화됩니다. 또한 어노테이션이 지정된 method에 진입할 때 활성화됩니다. 어노테이션이 지정된 메서드를 종료하기 전에 암묵적으로 스팬 또는 트랜잭션이 종료되고 비활성화됩니다.

## Transaction API
트랜잭션은 모니터링 대상 서비스에서 발생하는 이벤트를 나타내는 agent가 캡처한 데이터이며 여러 span을 논리적 그룹으로 묶습니다. 트랜잭션은 Span 서비스의 첫 번째 span이면 entry span이라고도 합니다.  

Transaction은 Span의 하위 유형입니다. 따라서 이 메서드는 span이 가지고 있는 모든 method를 가지고 있으며 거기에 추가적인 메서드를 가지고 있습니다.  

💡`void end()` 메서드를 호출한 후 다른 메서드를 호출하는 것은 허용되지 않습니다. 오로지 라이프사이클을 제어할 수 있을 때만 사용할 수 있습니다. 예를 들어 span이 다른 스레드에서 종료된다면 `void end()`와 `Transaction setLabel(String key, value) 메서드 사이에 경쟁이 일어난다면 이 라벨을 추가하면 안됩니다.  

ex)
```java
Span span = tracer.createSpan("task");

executor.submit(() -> {
    span.setLabel("step", "A 완료");
});

executor.submit(() -> {
    span.end();
});
```
하나의 span를 다른 스레드에서는 `.setLabel()` 또 다른 스레드에서 `.end()`를 각각이 따로 하고 있음, 어떤 스레드가 먼저 실행될 지 모르는 상태 만약 `.end()`가 먼저 실행되고 나서 `.setLabel()`이 실행되면 문제 상황 발생  

## Transaction setName(String name) 
현재 트랜잭션에서 이름을 재정의합니다. 지원되는 프레임워크의 경우 트랜잭션 이름은 자동으로 결정되며 이 메서드를 사용하여 재정의할 수 있습니다.

## Transaction setType(String type)
트랜잭션 유형을 설정합니다. 그것들은 request라는 특별한 타입이 있는데 이는 http 요청이 감지될 때 에이전트가 자동으로 생성하는 트랜잭션에 사용된다.  
ex)  
```java
transaction.setType(Transaction.TYPE_REQUEST);
```

## Transaction setFrameworkName(String frameworkName)
이 함수는 해당 `service.framework.name` 필드를 수동으로 설정할 수 있는 방법을 제공합니다.  
지원되는 프레임워크의 경우 프레임워크 이름은 자동으로 결정되며 이 함수를 사용해 재정의할 수 있습니다.  
null이나 빈 문자열을 입력하면 agent가 이 필드를 생략합니다.  

## Transaction setServiceInfo(String serviceName, String serviceVersion)
이 트랜잭션 및 하위 스팬에 대한 서비스 이름과 버전을 설정합니다.  
💡자식 스팬이 이미 생성된 후에 이 메서드를 호출하면 서비스 이름과 버전이 잘 못 될 수 있습니다. 왜냐하면 이미 만들어진 자식 span은 생성 시점의 service 정보를 복사해서 들고 있기 때문입니다. 

## Transaction useServiceInfoForClassLoader(ClassLoader classLoader) 
지정된 클래스 로더와 지정된 서비스 이름과 버전을 설정하면 이 트랜잭션과 하위 스팬에 적용됩니다.
💡자식 스팬이 이미 생성된 후에 이 메서드를 호출하면 서비스 이름과 버전이 잘 못 될 수 있습니다. 왜냐하면 이미 만들어진 자식 span은 생성 시점의 service 정보를 복사해서 들고 있기 때문입니다.

## Transaction setLabel(String key, value)
Label은 트랜잭션, 스팬, 에러에 인덱싱된 정보를 추가하는데 사용됩니다.  
인덱싱 되었다는 것은 데이터가 Elasticsearch에서 검색 및 집계 가능하다는 것을 의미합니다.  
여러 개의 Label은 서로 다른 키-값 쌍으로 정의할 수 있습니다.  
- Elasticsearch의 type : object
- Elasticsearch의 field : labels  
Lable 값은 String, boolean 또는 nubmer일 수 있습니다. 특정 키에 대한 label은 Elasticsearch에서 동일한 위치에 저장되므로 특정 키의 모든 레이블 값은 동일한 데이터 형식을 가져야 합니다. 키당 여러 데이터 형식을 사용하면 예외가 발생합니다.(ex. {foo: bar}, {foo: 42})

💡 사용자가 지정하는 label을 너무 많이 정의하지 마십시요 인덱스에 고유 필드를 너무 많이 정의하면 매핑이 폭발적으로 증가할 수 있습니다.  
📓 label은 인덱스의 필드로 생성됩니다. 따라서 label를 계속 생성하면 매핑되는 필드 구조가 계속해서 늘어나기 때문에 노드(JVM) "필드 정보"를 계속 드는 메모리 사용량이 늘어나게 되며 스키마가 계속 커지게 됩니다.   

## Transaction addCustomContext(String key, value)
custom context는 트랜잭션에 인덱싱되지 않은 사용자 지정 컨텍스트 정보를 추가하는데 사용자 지정 컨텍스트 정보를 추가하는데 사용된다. 여기서 인덱싱되지 않는 것은 필터할 수 없는 거라서 검색/분석에 쓰지 못한다. 이는 상세 확인용 정보에 쓰이며 비용이 거의 들지 않고 메모리를 차지하지 않는다. 이를 활용하여 성능 문제나 오류를 신속하게 디버깅하는 정보를 제공한다.

## Transaction setUser(String id, String email, String username)
이 메서드를 호출하면 수집된 성능 데이터와 오류에 사용자/클라이언트 관련 정보가 추가된다, 이 메서드는 요청/응답 수명 주기 중 언제든지(트랜잭션이 활성화되는 동안) 호출할 수 있다. 제공된 컨텍스트는 활성 트랜잭션에 추가된다.

오류가 포착되면 활성 트랜잭션의 컨텍스트가 포착된 오류의 컨텍스트로 사용된다.(MDC와 비슷한 느낌인 거 같다)
```java
transaction.setUser(user.getId(), user.getEmail(), user.getUsername());
```
- id: 사용자 id
- email : 사용자의 이메일 주소
- username : 사용자의 이름

## Transaction setUser(String id, String email, String username, String domain)
추가 구분을 위해 transaction.setUser(user.getId(), user.getEmail(), user.getUsername())에서 domain이 추가된 것  
회사 이름과 같은 정보가 들어갈 수 있다.   

## String captureException(Exception e)
예외를 포착하여 APM 서버에 보고, 1.14.0 버전부터는 보고된 오류의 ID를 반환한다.

## String getId()
transaction의 ID를 반환(null를 절때 반환 안 함)  
트랜잭션이 아무런 동작을 하지 않으면 빈 문자열을 반환   

## String ensureParentId()
transaction에 부모 id가 없을 때 이 메서드를 호출하면 새 ID가 생성되어 이 transaction 부모 id로 설정되고 이를 String으로 반환한다.  

이것은 초기 페이지 로드에 대해 JavaScript Real User Monitoring(RUM) 에이전트가 생성한 span들을 백엔드 서비스의 트랜잭션과 연관시키는 것을 가능하게 한다. 만약 백엔드 서비스가 HTML 페이지를 동적으로 생성하는 경우, 이 메서드의 값으로 JavaScript RUM agent를 초기화하면 '브라우저 vs 백엔드' 서비스에 보내는 시간을 분석할 수 있다. Freemarker와 같은 HTML 템플릿 언어를 사용할 때 JavaScript RUM agent를 활성화하려면 "transaction" 모델에 ElasticApm.currentTransaction()를 추가해야한다.  

또한 HTML 페이지 본문에 다음과 유사한 코드 조각을 추가해라, 가급적이면 다른 JavaScript 라이브러리 앞에 추가하는 것이 좋다.
```javascript
<script src="elastic-apm-js-base/dist/bundles/elastic-apm-js-base.umd.min.js"></script>
<script>
  elasticApm.init({
    serviceName: "service-name",
    serverUrl: "http://127.0.0.1:8200",
    pageLoadTraceId: "${transaction.traceId}",
    pageLoadSpanId: "${transaction.ensureParentId()}",
    pageLoadSampled: ${transaction.sampled}
  })
</script>
```

## Span startSpan(String type, String subtype, String action)

트랜잭션의 자식으로서 type, subtype, action를 가지고 새로운 span이 시작하고 반환한다.

type, subtype 그리고 action 문자열은 서로 다른 해상도로 유사한 스팬들을 그룹화하는 데 사용된다. 예를 들어, 모든 DB span은 type을 db로 갖고, MySQL 쿼리에 대한 모든 스팬은 subtype을 mysql로 가지며, 쿼리를 설명하는 모든 스팬은 action을 query로 가진다. 

💡 tip : 타입, 서브타입 및 액션 내에는 마침표(.) 문자를 사용할 수 없다, 이러한 문자는 밑줄(_) 문자로 대체한다.

스팬이 종료되었을 때 'void end()'를 호출하는 것이 중요하다. try-catch-finally 블록 안에 span을 사용하는 것이 가장 좋은 방법이다.
```java
// 예시
Span span = parent.startSpan("db", "mysql", "query");
try {
    span.setName("SELECT FROM customer");
    // do your thing...
} catch (Exception e) {
    span.captureException(e);
    throw e;
} finally {
    span.end();
}
```

📓 Note. 이 방법을 통해 생성된 스팬은 ElasticApm.currentSpan()를 호출하여 검색할 순 없다.  

## Span startExitSpan(String type, String subtype, String action)
이 트랜잭션의 자식으로서 type, subtype, action를 가지고 새로운 exit span을 시작하고 반환한다.  

이는 startspan(String, String, String)과 유사하다, 하지만 생성된 span은 서비스 맵(예시. Frontend → Backend → DB)에서 node를 생성하고 Dependancies(종속성) 테이블(서비스가 의존하는 외부 대상들을 표 형태로 정리)에 downstream(서비스 기준으로 내가 호출하는 쪽)를 생성하는 데 사용된다.

## Span startSpan()
이 트랜잭션의 자식 요소로서 type을 안 가지는 새로운 custom span을 시작하고 반환한다.  

이것은 span이 호출되었을 때 `void end()`를 호출하는 것이 중요하다. try-catch-finally 블록 안에 스팬을 사용하는 것이 가장 좋은 방법이다.

```java
Span span = parent.startSpan();
try {
    span.setName("SELECT FROM customer");
    // do your thing...
} catch (Exception e) {
    span.captureException(e);
    throw e;
} finally {
    span.end();
}
```

💡tip : 이 method로 생성된 span은 ElasticApm.currentSpan()을 호출하여 검색할 수 없다.  

## Transaction setResult(String result)
transaction의 결과는 String으로 설명된다. 그것은 일반적으로 HTTP 상태 코드이다. (ex. "success")  
API를 통해 설정된 결과 값은 자동 계측을 통해 설정될 수 있는 값보다 우선 순위가 높다.

## Span setOutcome(Outcome outcome)
transaction 또는 span의 결과를 설정. 성공 또는 실패를 나타내려면 FAILURE 또는 SUCCESS를 사용해야한다. 결과는 정확히 알 수 없으면 UNKNOWN를 사용해야한다.
- outcome: transaction 또는 span의 결과
결과값은 서비스 간 오류율을 계산하는데 사용되며, UNKNOWN를 사용하는 것은 그 비율은 변경시키지 않는다. API를 통해 설정된 값은 자동 계측을 통해 설정될 수 있는 값보다 우선순위가 높다.  

## Transaction setStartTimestamp(long epochMicros)
이 이벤트는 timestamp 시작을 설정한다.
- epochMicros : 이벤트가 시작될 때의 timstamp이다(epoch 이후 microseconds 단위)

## void end()
트랜잭션을 종료하고 APM 서버에 보고되도록 예약한다. 이미 종료도니 transaction 인스턴스에서 어떤 메서드라도 호출하는 것을 허용하지 않는다.
그것은 또한 method 그리고 Span startSpan()를 가리킨다.

## void end(long epochMicros)
void end()와 유사하다.  
epochMicros : 이 이벤트가 종료된 시점의 timestamp

## Scope activate()
이 span은 Scope#close()가 호출될 때까지 현재 thread 위의 active span을 만든다. Scopes는 모든 상황에서 `Scope#close` 메서드를 만들기 위해서 오로직 try-with-resource 상태를 사용해야만 한다. scope를 닫지 않으면 메모리 누수가 발생하고 부모 자식 관계가 손상될 수 있다.

```java
Transaction transaction = ElasticApm.startTransaction();
// Within the try block the transaction is available
// on the current thread via ElasticApm.currentTransaction().
// This is also true for methods called within the try block.
try (final Scope scope = transaction.activate()) {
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

💡Note: Scope activate() 그리고 Scope#close()는 같은 메서드에서 호출되어야한다.

## boolean isSampled()
만약 트랜잭션이 기록되고 APM Server에 보내면 true를 반환한다.

## void injectTraceHeaders(HeaderInjector headerInjector)

- headerInjector : 요청 객체에 헤더를 삽입하는 방법을 agent에게 알려준다.

tracing header를 수동으로 전파할 수 있다.

만약 자동 계측을 지원하지 않는 RPC(Remote Procedure Call)[원격 함수 호출] 프레임워크를 수동으로 계측하려면 이 메서드를 사용하여 해당 프레임워크의 request 객체 헤더 섹션에 필요한 tracing header를 삽입할 수 있다.

예시
```java
// Hook into a callback provided by the RPC framework that is called on outgoing requests
public Response onOutgoingRequest(Request request) throws Exception {
    // creates a span representing the external call
    Span span = ElasticApm.currentSpan()
            .startSpan("external", "http", null)
            .setName(request.getMethod() + " " + request.getHost());
    try (final Scope scope = transaction.activate()) {
        span.injectTraceHeaders((name, value) -> request.addHeader(name, value));
        return request.execute();
    } catch (Exception e) {
        span.captureException(e);
        throw e;
    } finally {
        span.end();
    }
}
```

## Span API

span은 transaction의 일부로 실행되는 특정 코드 경로에 관한 정보를 포함한다.  

만약 예를 들어 기록된 트랜잭션 내에서 데이터베이스 쿼리가 발생하는 경우, 해당 데이터베이스 쿼리를 나타내는 span이 생성될 수 있다. 이 경우 span의 name에는 쿼리 자체에 대한 정보가 포함되고, type에는 데이터베이스 type에 대한 정보가 포함된다.  

## Span setName(String name)
현재 스팬의 이름을 재정의한다.  

## Span setLabel(String key, value)
사용자가 정의한 label를 String, number, boolean 값으로 평면적으로 매핑한다.  

💡Note : 6.x 버전에서는 label를 Elasticsearch의 context.tags에 저장되지만 7.x 버전부터 Elastic Common Schema(ECS)를 준수하기 위해 labels로서 저장된다.  

💡Note : label은 검색 및 집계가 되도록 Elasticsearch에 인덱싱된다. 반드시 URL 파라미터 같은 사용자 지정 데이터는 피해야한다. 이것을 태그 키로 사용하는 것은 매핑 폭증으로 이어질 수 있으므로 절대 피해야 한다.  

## String captureException(Exception e)
예외를 잡아서 APM 서버에 보고한다. 1.14.0 버전부터는 보고된 오류의 ID를 반환한다.  

## String getId()
span의 id를 반환한다(절때 null를 반환하지 않는다.)  
아무런 동작을 하지 않는 것을 나타내는 경우 이 메서드는 빈 문자열을 반환한다.  

## String getTraceId()
span의 trace-ID를 반환한다.  
trace-ID는 동일한 논리적 trace에 속하는 모든 transaction과 span에 일관되게 접근한다. 또다른 서비스에서 발생한 트랜잭션과 스팬 조차도 마찬가지이다.(단, 해당 서비스도 Elastic APM에서 모니터링하는 경우에 한 한다)  

만약 span 아무런 동작을 하지 않는 것을 나타내는 경우 빈 문자열을 반환한다.  

## Span setStartTimestamp(long epochMicros)
이 이벤트의 start timestamp를 설정한다.  

## Span setDestinationService(String resource)
이 메서드는 span의 `destination.service.resource` field를 수동으로 설정하는 방법을 제공한다. 이 필드는 서비스를 구성하고 다운스트림 서비스를 식별하는데 사용되는 것이다. 어떤 값이든 이 메서드를 통해 자동으로 추론된 것보다 우선권을 가진다.
null 또는 empty를 사용하는 자원은 span context로부터 그 field가 생략된 결과를 가진다.

## Span setNonDiscardable()
이 스팬을 폐기할 수 없도록 한다. 경우에 따라 span이 폐기될 수 있다. 예를 들어 만약 span_min_duration이 설정되어 있고 span이 구성된 임계값을 초과하지 않는 경우라면 이 method는 현재 span이 폐기되지 않도록 만든다.  

💡Note : 스팬이 버릴 수 없도록 설정하면 활성화된 스팬 스택 전체도 암묵적으로 버릴 수 없게 된다. 그러나 하위 스팬은 여전히 버릴 수 있다.

## Span setDestinationAddress(String address, int port)
span의 `destination.address`와 `destination.port` 영역을 수동으로 설정할 수 있는 방법을 제공한다. 이 메서드를 통해서 설정된 값은 자동으로 검색된 것보다 우선된다. null이나 empty 주소 또는 불가능한(0 또는 음수) port는 span의 context으로부터 해당하는 field가 생략되는 결과가 나타날 수 있다.

## Span setServiceTarget(String type, String name)
span의 `service.target.type` 과 `service.target.name` field를 수동으로 설정하는 것을 제공한다. 이 메서드로 설정된 값은 자동으로 발견된 것보다  우선권을 가진다. null이나 빈문자열을 사용할 경우 span의 context으로부터 해당하는 field가 생략되는 결과가 나타날 수 있다.

## void end()
span를 종료하고 APM 서버에 보고되도록 예약한다. 이것은 이미 종료된 span instance의 어떤 method이든 호출하는 것을 허용하지 않는다. 그것은 또한 이 method와 Span StartSpan()도 포함된다.

## void end(long epochMicros)
`void end()`와 비슷하다. 이건 시간을 수동으로 설정할 수 있다.

## Span startSpan(String type, String subtype, String action)
이 span의 자식으로서 type, subtype, action을 가진 new span를 시작하고 반환한다.  
type, subtype, action 문자들은 다른 분류(해상도)를 가지고 유사한 span들을 같이 그룹화하는데 사용된다.  

💡Note : type, subtype, action에는 (.)마침표를 사용할 수 없다. 이러한 문자는 밑줄(_) 문자로 대체한다.  

Span이 종료될 때 `void end()`를 호출하는 것이 중요하다. span를 사용하는 가장 좋은 방식은 try-catch-finally block를 사용하는 것이다.  
```java
Span span = parent.startSpan("db", "mysql", "query");
try {
    span.setName("SELECT FROM customer");
    // do your thing...
} catch (Exception e) {
    span.captureException(e);
    throw e;
} finally {
    span.end();
}
```

💡tip : ElasticApm.currentSpan()를 통해 생성된 span은 이 메서드를 사용할 수 없다.  

## Span startExitSpan(String type, String subtype, String action)

이 span의 자식으로 type, subtype, action를 가진 new exit span를 시작하고 반환한다.  
startSpan(String, String, String)과 유사하지만 생성된 span은 Service Map의 노드와 의존성 테이블의 downstream  service를 생성하는데 사용될 것이다. setServiceTarget(String type, String name)를 통해 `service.target.type`와 `service.target.name`를 명시적으로 설정하지 않은 한 제공된 subtype은 downstream service name에 사용된다.  

## Span startSpan()
이 span의 자식으로 타입을 지정되지 않은 new custom span을 시작하고 반환한다.

이것은 span이 종료될 때 `void end()`를 호출하는 것이 중요하다. 블록 안에 span을 사용하는 것이 가장 좋은 방법이다.
```java
Span span = parent.startSpan();
try {
    span.setName("SELECT FROM customer");
    // do your thing...
} catch (Exception e) {
    span.captureException(e);
    throw e;
} finally {
    span.end();
}
```

💡Note : 이 메서드로 생성된 Span들은 `ElasticApm.currentSpan()`를 사용할 수 없다.

## Scope activate()
이 span은 현재 스레드가 `Scope#close()`가 호출될 때까지 active span으로 유지된다. Scope는 `Scope#close()` method를 모든 상황 속에서 확실히 사용되기 위해서 오로직 try-with-resource 상태를 사용해야한다. scope를 제대로 안 닫으면 memory 누수와 부모 자식 관계에 변질로 이어질 수 있다.

```java
Span span = parent.startSpan("db", "mysql", "query");
// Within the try block the span is available
// on the current thread via ElasticApm.currentSpan().
// This is also true for methods called within the try block.
try (final Scope scope = span.activate()) {
    span.setName("SELECT FROM customer");
    // do your thing...
} catch (Exception e) {
    span.captureException(e);
    throw e;
} finally {
    span.end();
}
```

## boolean isSampled()
span이 APM Server로 보내지고 기록되면 true를 반환한다.

## void injectTraceHeaders(HeaderInjector headerInjector)
- headerInjector : 요청 객체에 헤더를 삽입하는 방법을 agent에게 알려준다.
tracing header를 수동으로 전파할 수 있다.

에이전트의 자동 계측 기능에서 지원하지 않는 RPC(원격 함수 호출) 프레임워크를 수동으로 계측하려면 이 메서드를 사용하여 해당 프레임워크의 요청 객체 헤더 섹션에 필요한 tracing header를 삽입할 수 있다.

```java
// Hook into a callback provided by the RPC framework that is called on outgoing requests
public Response onOutgoingRequest(Request request) throws Exception {
    // creates a span representing the external call
    Span span = ElasticApm.currentSpan()
            .startSpan("external", "http", null)
            .setName(request.getMethod() + " " + request.getHost());
    try (final Scope scope = transaction.activate()) {
        span.injectTraceHeaders((name, value) -> request.addHeader(name, value));
        return request.execute();
    } catch (Exception e) {
        span.captureException(e);
        throw e;
    } finally {
        span.end();
    }
}
```