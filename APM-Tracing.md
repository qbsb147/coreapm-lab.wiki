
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

... 이어서 ... 