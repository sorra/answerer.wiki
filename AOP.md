可自定义拦截器，须继承Interceptor。
可自定义注解(注解定义须标上@Aop)，注解的字段作为拦截器的字段注入。
依次使用自定义注解，可制定拦截器链。

例子:
```
@Log @Tx(readOnly = true)
void bizLogic() { //实际执行代码从外到内依次是Log->Tx->bizLogic
  //...
}
```
相关定义
```
@Aop(LogInterceptor.class)
public @interface Log {
}

@Aop(TxInterceptor.class)
public @interface Tx {
  boolean readOnly() default false;
}

public class LogInterceptor extends Interceptor {
  @Override
  public void before() {
    System.out.println("Log before.");
  }

  @Override
  public void done() {
    System.out.println("Log done.");
  }

  @Override
  public void fail(Throwable t) {
    System.err.println("Log fail.");
  }
}

public class TxInterceptor extends Interceptor {
  private boolean readOnly;

  public TxInterceptor(boolean readOnly) {
    this.readOnly = readOnly;
  }

  @Override
  public void before() {
    System.out.println("Tx begin.");
  }

  @Override
  public void done() {
    System.out.println("Tx commit.");
  }

  @Override
  public void fail(Throwable t) {
    System.err.println("Tx rollback.");
  }
}
```
特点：this调用和final方法也能生效，而且性能肯定比Spring AOP高，但是功能没那么丰富，能否在某些场景取代Spring AOP呢？

有一个用例是性能日志，因为AOP不影响性能，所以适用面较广。