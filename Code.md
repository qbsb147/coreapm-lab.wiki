## 🕵️‍♂️ Spring AOP 요청 추적/성능 로깅
### 🔍 개요
이 섹션에서는 Spring Boot 기반에서 AOP(관점 지향 프로그래밍)를 활용해 요청별 실행 시간과 예외를 추적하는 코드를 정리합니다.  
Spring AOP는 횡단 관심사(cross‑cutting concern)를 메서드 실행 전후로 분리하여 적용할 수 있는 기술입니다.

### 🧱 객체 선언
## 스레드별 저장 공간 생성(입력, 가져오기, 제거)
```java
public class ContextHolder {
    private static final ThreadLocal<RequestContext> holder = new ThreadLocal<>();
    public static void set(RequestContext context) { holder.set(context); }
    public static RequestContext get() { return holder.get(); }
    public static void clear() { holder.remove(); }
}
```
## 스레드 안에 넣을 내용[객체](고유값, 시작 시간, 깊이, 기록, 에러)
```java
public class RequestContext {
    private final String traceId;
    private final long startTime;
    private int depth;
    private List<String> logs = new ArrayList<>();
    private String error;
    // getters / setters...
}
```

### 📈 PerformanceAspect @Around AOP - 메서드 실행 성능/예외 추적
서비스/레포지토리 메서드 진입/종료 시점에 execution time을 측정합니다.
깊이 기반 들여쓰기 로그를 남기고, 1초 이상 걸리는 호출을 표시합니다.

## logs에 메서드 실행 전후 각 레이어마다의 성능 측정 내용 추가  
ContextHolder의 값을 입력
```java
@Aspect
@Component
@Slf4j
public class PerformanceAspect {
    @Around("execution(* io.github.chance.coreapm..service..*(..)) || " +
            "execution(* io.github.chance.coreapm..repository..*(..))")
    public Object trace(ProceedingJoinPoint joinPoint) throws Throwable {
        RequestContext ctx = ContextHolder.get();
        if (ctx == null) return joinPoint.proceed();

        ctx.increaseDepth();
        long start = System.currentTimeMillis();
        try {
            return joinPoint.proceed();
        } catch (Exception e) {
            log.error("[ERROR] {} {}", ctx.getTraceId(), e.getMessage());
            throw e;
        } finally {
            long end = System.currentTimeMillis();
            int depth = ctx.getDepth();
            String signature = joinPoint.getSignature().toShortString();
            String log = "  ".repeat(depth - 1) + signature + " " + (end - start) + "ms";
            if ((end - start) > 1000) log += " ⚠ SLOW";
            ctx.addLog(log);
            ctx.decreaseDepth();
        }
    }
}
```
### 📜 HTTP Filter로 통합 로그 출력
요청 시작 시 trace context 설정, 요청 종료 시 전체 로그 출력/정리합니다.
예외 발생 시 컨텍스트에 오류 정보를 기록합니다.
## ContextHolder 객체를 꺼내서 내용을 확인, 로그로 출력
```java
@Component
public class LoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        if(request.getDispatcherType()==DispatcherType.REQUEST) {
            ContextHolder.set(new RequestContext(
                    UUID.randomUUID().toString(),
                    System.currentTimeMillis()));
        }

        try {
            filterChain.doFilter(request, response);
        } catch(Exception e) {
            Throwable root = e;
            while (root.getCause()!=null) root = root.getCause();
            ContextHolder.get().setError(root.getClass().getSimpleName());
            throw e;
        } finally {
            RequestContext ctx = ContextHolder.get();
            long duration = System.currentTimeMillis() - ctx.getStartTime();
            boolean isError = ctx.getError() != null;
            int status = isError ? 500 : response.getStatus();

            System.out.println("[TRACE] " + ctx.getTraceId()
                    + " URI=" + request.getRequestURI()
                    + " status=" + status
                    + " TIME=" + duration + "ms"
                    + (isError ? " ERROR=" + ctx.getError() : ""));

            for (String log : ctx.getLogs()) {
                System.out.println("  → " + log);
            }
            ContextHolder.clear(); 
        }
    }
}
