> 해당 내용은 [Spring AOP 추적/로깅](./Spring-AOP)에서 사용한 객체를 사용합니다.

# 🧵 비동기 전파 안정화
## 📝개요
@Async(qlehdrl)로 구성된 메서드를 호출하면 비동기로 동작하며, 여러 비동기 요청이 동시에 실행되어도 ThreadLocal이 각 요청별로 안전하게 유지됨을 검증한다.

## 🧩 비즈니스 로직

```java
    @Async
    public CompletableFuture<String> asyncTask(String endpoint){
        String traceId = ContextHolder.get().getTraceId();
        log.info("Async task endpoint: {} traceId: {}", endpoint, traceId);
        return CompletableFuture.completedFuture(traceId);
    }
```

@Async 어노테이션을 붙여서 해당 코드가 비동기로 작동하게 만든다. 따라서 Future 객체를 먼저 반환한 뒤 그 안의 값을 비동기로 처리한 뒤 응답한 값을 Future 객체 안에 넣어준다.  
  
해당 내용이 어떻게 작동하는지 확인하기 위해서 AsyncConfig를 살펴본다.

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public TaskDecorator taskDecorator(){
        return new ContextCopyTaskDecorator();
    }
    // 아래 내용 잠시 생략
}
```
비동기 동작하기 위해서는 객체를 다른 스레드로 넘겨야한다. 그냥 넘기면 객체가 다른 스레드로 넘어가질 않는다.  
  
그래서 데코레이터 패턴이 적용되는 TaskDecorator 인터페이스를 구현해서 사용한다.
```java
public class ContextCopyTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        RequestContext context = ContextHolder.get();
        return () -> {
            try {
                ContextHolder.set(context);
                runnable.run();
            }finally {
                ContextHolder.clear();
            }
        };
    }
}
```
현재스레드에 있는 객체에서 값을 꺼내서(ContextHolder.get()) return의 람다 함수에서 해당 객체 값을 넣어주고 스레드를 실행시켜주면 된다. 만약 여타 코드처럼 return 위에 뭔가를 입력하는 건 블로킹 코드를 입력하는 것이므로 값을 반환할 때 코드를 실행하기위해 return 뒤에 람다함수를 입력해주는 것이다.

```java
    @Bean
    public TaskDecorator taskDecorator(){
        return new ContextCopyTaskDecorator();
    }
```
그러면 여기서 사용하는 TaskDecorator는 우리가 정의해놓은 ContextCopyTaskDecorator()가 되며 이것이 빈으로 등록된다.

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public TaskDecorator taskDecorator(){
        return new ContextCopyTaskDecorator();
    }

    @Bean
    public TaskExecutor taskExecutor(TaskDecorator taskDecorator){
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(25);
        executor.setThreadNamePrefix("async-executor-");
        executor.initialize();
        return new ContextAwareTaskExecutor(executor, taskDecorator);
    }
}
```
코드를 살펴보면 taskExecutor() 메서드가 정의되어있는데 @Async는 이 메서드를 실행시킨다.
> @Async에서 @Async("taskExecutor")로 입력해서 실행시킬 메서드를 명시할 수 있지만 기본적으로 taskExecutor를 찾아서 실행하기 때문에 이렇게 반드시 명시할 필요가 없다
그리고 보면 해당 코드가 TaskDecorator를 인자값으로 받아서 사용하는 것을 살펴볼 수 있으며 이는 우리가 등록해 놓은 데코레이터 값이 된다.

taskExecutor() 내용을 살펴보면 스레드 풀을 생성하는 것을 볼 수 있는데 비동기를 실행할 때 해당 스레드풀에서 스레드를 하나 가져와 Async를 실행시킨다.  
  
이제 반환값을 갖는 ContextAwareTaskExecutor() 객체를 살펴보자 보면 인자값으로 스레드풀과 데코레이터를 받는 것을 확인할 수 있다.
```java
@RequiredArgsConstructor
public class ContextAwareTaskExecutor implements AsyncTaskExecutor {
    private final AsyncTaskExecutor delegate;
    private final TaskDecorator taskDecorator;
    // 아래 코드는 잠시 생략
}
```
스레드풀을 delegate로 받는 것을 확인할 수 있는 이는 대리 실행자를 뜻하는 말이다. 스레드풀에서 하나의 스레드를 가져와 해당 스레드가 대리 임무를 실행할 거라는 것을 뜻한다. 즉, 비동기를 실행할 주체이다.  

해당 메서드는 AsyncTaskExecutor 인터페이스를 구현하고 있는데 여기서 우리는 구현한 3가지의 메서드를 살펴볼 것이다.
```java
public void execute(Runnable task)
public Future<?> submit(Runnable task)
public <T> Future<T> submit(Callable<T> task)
```
execute는 Consumer로서 반환값을 갖지 않는다. 즉, 매개변수 Runnable를 받을 때 실행만 한 뒤 어떠한 값도 반환하지 않는다.
Future<?> submit는 어떠한 Runnable를 받고나서 Future만 반환하고 그 안의 값을 반환하지 않는다.
Future<T> submit는 Callable<T> task에서 받은 값의 제네릭 타입에 맞춰서 반환값이 생기면 해당 타입에 맞는 반환값을 반환한다.

```java
    public void execute(Runnable task) {
        delegate.execute(taskDecorator.decorate(task));
    }
```
를 살펴보면 대리 실행자가 우리가 정의한 decorator로 감싼 객체를 실행하는 것을 살펴볼 수 있다.
```java
    @Override
    public Future<?> submit(Runnable task) {
        return delegate.submit(taskDecorator.decorate(task));
    }
```
이도 비슷하지만 위와 다르게 값을 반환하는 것을 확인할 수 있다.
```
    @Override
    public <T> Future<T> submit(Callable<T> task) {
        final RequestContext ctx = ContextHolder.get();
        Callable<T> decorated = () -> {
            try {
                if (ctx != null) ContextHolder.set(ctx);
                return task.call();  // 한 번만 실행, 반환값 그대로 전달
            } finally {
                ContextHolder.clear();
            }
        };
        return delegate.submit(decorated);
    }
```
여기 코드를 보면 조금 긴데 final로 된 불변값을 현재 스레드에서 RequestContext 객체의 값을 가져온 다음 정의해둔 람다 함수에서 사용하는 것을 살펴볼 수 있다.  
즉, 람다 함수 내에서 보면 새로운 스레드에서 이전 스레드 객체의 값을 넣어주고 이를 반환하는 것을 볼 수 있다. finally를 통해 모든 작업이 끝나면 내용을 비워준다.  

이게 왜 return 위에 있는데 비동기로 동작하는거냐고 의문을 가질 수 있는데 여기서는 정의만 해두고 정의 해둔 람다함수를
`return delegate.submit(decorated);` 안에 넣어서 사용해주고 있으므로 실제 실행은 return 뒤에서 이뤄지는 것이다.

정리하자면 위 3가지 메서드 모두 다 상황에 따라 달리 실행하는 함수들인 것이다.

이렇게 위의 코드들로 @Async를 정의한 것이라는 것을 인지해주면 된다.

그럼 원래대로 돌아가서
```java
    @Async
    public CompletableFuture<String> asyncTask(String endpoint){
        String traceId = ContextHolder.get().getTraceId();
        log.info("Async task endpoint: {} traceId: {}", endpoint, traceId);
        return CompletableFuture.completedFuture(traceId);
    }
```
로 돌아가보자 이제 이 코드는 위의 내용들에 따라서 비동기로 동작하는 것을 알 수 있을 것이다.  
따라서 `ContextHolder.get().getTraceId();`도 새로운 스레드에서 값을 가져오는 것이다. 그리고 Future에 인자값으로 traceId를 넣으면 들어온 값을 확인하고
```java
public <T> Future<T> submit(Callable<T> task)
```
가 실행될 것이라는 걸 유추할 수 있다. 따라서 이 함수는 반환값을 갖는다.

## ⚗ 테스트 실행
이제 AsyncTestService를 테스트해서 비동기 상황에서도 동시성 문제 없이 잘 실행되는지 확인해본다.
```java

    @Test
    void asyncTask()  {
        RequestContext ctx = new RequestContext("TRACE-123");
        ContextHolder.set(ctx);

        String result = null;
        try {
            result = asyncTestService.asyncTask("task1").get();
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } catch (ExecutionException e) {
            throw new RuntimeException(e);
        }

        assertEquals("TRACE-123", result);

        ContextHolder.clear();
    }
```
를 먼저 살펴보면 현재 스레드에서 값을 넣어주고 비동기로 실행되는 새로운 스레드에서도 이전 스레드의 값이 새로운 스레드에도 여전히 잘 들어왔는지 확인한다.  
<img width="290" height="57" alt="image" src="https://github.com/user-attachments/assets/409358af-f8ff-4431-a929-358efc07677f" />
보면 테스트가 예상대로 잘 실행되었다. ✅

그러면 동시에 5개의 스레드에서 실행시키면 안전하게 실행이 되는 지도 살펴보자  
우리는 이전에 스레드풀을 설정할 때 기본값으로 5개를 설정해놨으니 이도 무리 없이 매우 안정적으로 실행될 것 같다.
```java
    @Test
    void asyncThreadLocalConcurrencyTest() throws Exception {
        int threadCount = 5;
        ExecutorService executor = Executors.newFixedThreadPool(threadCount);
        List<CompletableFuture<String>> futures = new ArrayList<>();

        for (int i = 0; i < threadCount; i++) {
            final String traceId = "TRACE-" + i;
            futures.add(CompletableFuture.supplyAsync(() -> {
                // 각 스레드마다 독립적인 RequestContext 설정
                RequestContext ctx = new RequestContext(traceId);
                ContextHolder.set(ctx);

                try {
                    // asyncTask 호출
                    return asyncTestService.asyncTask("task-" + traceId).get();
                } catch (InterruptedException | ExecutionException e) {
                    throw new RuntimeException(e);
                } finally {
                    ContextHolder.clear();
                }
            }, executor));
        }

        // 모든 결과 확인
        List<String> results = futures.stream()
                .map(CompletableFuture::join)
                .collect(Collectors.toList());

        for (int i = 0; i < threadCount; i++) {
            assertEquals("TRACE-" + i, results.get(i));
        }

        executor.shutdown();
    }
```
<img width="476" height="51" alt="image" src="https://github.com/user-attachments/assets/0354faf4-9e54-4921-b77f-a73cf54d05bf" />
결과를 살펴보면 입력값과 결과값이 일치하며 안정적으로 테스트를 마쳤음을 확인할 수 있다.

