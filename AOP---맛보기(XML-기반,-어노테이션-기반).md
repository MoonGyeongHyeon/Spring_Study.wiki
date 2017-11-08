## 스프링 AOP - 맛보기 (XML 기반, 어노테이션 기반)

### XML 스키마 기반 AOP

XML 스키마를 이용해서 AOP를 구현하는 과정은 다음과 같다.

1. 스프링 AOP를 사용하기 위한 의존을 추가한다.
2. 공통 기능을 제공할 클래스를 구현한다.
3. XML 설정 파일에 \<aop:config\>를 이용해서 Aspect를 설정한다. Advice를 어떤 Pointcut에 적용할지를 지정하게 된다.

먼저, 의존을 추가하도록 한다.

```xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-aop</artifactId>
  <version>4.3.12.RELEASE</version>
</dependency>

<dependency>
  <groupId>org.aspectj</groupId>
  <artifactId>aspectjweaver</artifactId>
  <version>1.7.4</version>
</dependency>
```



이제 Advice 구현 클래스를 작성할 수 있다.

```java
public class MyAdvice {

    public Object trace(ProceedingJoinPoint joinPoint) throws Throwable {
        String signature = joinPoint.getSignature().toShortString();
        System.out.println(signature + " 시작");
        long start = System.currentTimeMillis();

        try {
            Object result = joinPoint.proceed();
            return result;
        } finally {
            long finish = System.currentTimeMillis();
            System.out.println(signature + " 종료");
            System.out.println(signature + " 실행 시간 : " + (finish-start) + "ms");
        }
    }
}
```

코드를 보면 이 클래스가 Around Advice인지, Before Advice인지 등이 명시되어 있지 않다. 단지, 특정 Joinpoint에서 실행될 공통기능인 trace() 메소드만 구현되어 있다. trace() 메소드는 ProceedingJoinPoint 타입의 joinPoint 파라미터를 전달받는데, 이 파라미터를 이용해서 Around Advice에 맞는 공통 기능을 구현할 수 있게 된다.

위의 MyAdvice 클래스는 Around Advice를 구현한 클래스로서, trace() 메소드는 Advice가 적용될 대상 객체를 호출하기 전과 후에 시간을 구해서 대상 객체의 메소드 호출 실행 시간을 출력한다. 



공통 기능을 제공할 클래스를 작성했다면 다음으로는 XML 파일에 Aspect를 설정한다. 

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

    <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

    <aop:config>
        <aop:aspect id="traceAspect" ref="myAdvice">
            <aop:pointcut id="publicMethod"
                          expression="execution(public * com.kakaogames.moon..*(..))"/>
            <aop:around pointcut-ref="publicMethod" method="trace"/>
        </aop:aspect>
    </aop:config>

    <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

</beans>

// MyBean.class
public class MyBean {
    public void show() {
        System.out.println("Show!!");
        show2();
    }
    public void show2() {
        System.out.println("Show2");
    }
}
```

공통 기능을 적용하려면 먼저 Advice 구현 클래스를 빈으로 등록해주어야 한다. 핵심 기능을 수행하는 MyBean 클래스도 빈으로 등록한다.

AOP 설정에 대한 설명은 다음과 같다.

- com.moon.kakaogames.moon 패키지 및 그 하위 패키지에 있는 모든 public 메소드를 Pointcut으로 설정한다.
- 이들 Pointcut에 Around Advice로 MyAdvice 빈 객체의 trace() 메소드를 적용한다.

Main 클래스와 실행 결과이다.

```java
public class Main {
    public static void main(String[] args) {
        GenericXmlApplicationContext ctx =
                new GenericXmlApplicationContext("classpath:app-config.xml");

        MyBean myBean = ctx.getBean("myBean", MyBean.class);
        myBean.show();
        myBean.show2();
    }
}

//MyBean.show() 시작
Show!!
Show2
MyBean.show() 종료
MyBean.show() 실행 시간 : 20ms
MyBean.show2() 시작
Show2
MyBean.show2() 종료
MyBean.show2() 실행 시간 : 0ms
```



aop관련 XML 속성에 대해서 알아보도록 하자.

- **\<aop:config\>**: AOP 설정 정보임을 나타낸다.
- **\<aop:aspect\>**: Aspect를 설정한다.
- **\<aop:pointcut\>**: Pointcut을 설정한다.
- **\<aop:around\>**: Around Advice를 설정한다. 이외에도 다양한 Advice를 설정할 수 있다.

XML 스키마 기반의 AOP 설정의 장점은 설정 파일만 보더라도 어렵지 않게 어떤 코드에 어떤 Aspect가 어떤 타입의 Advice로 적용되는지를 파악할 수 있다.



#### Advice 타입별 클래스 작성

- **Before Advice**: \<aop:before\> 태그를 이용한다. 아래 코드는 설정 예이다.

  ```xml
  // xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

      <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

      <aop:config>
          <aop:aspect id="traceAspect" ref="myAdvice">
              <aop:pointcut id="publicMethod"
                            expression="execution(public * com.kakaogames.moon..*(..))"/>
              <aop:before pointcut-ref="publicMethod" method="before"/>
          </aop:aspect>
      </aop:config>

      <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

  </beans>

  // MyAdvice.class
  public class MyAdvice {

      public void before(JoinPoint joinPoint) {
          System.out.println("Before!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  Advice로 사용될 빈 클래스(MyAdvice)는 위와 같이 \<aop:before\> 태그의 method 속성에 명시한 메소드를 구현하면 된다. 파라미터로 JoinPoint 객체가 있는데, 이는 대상 객체 및 호출되는 메소드에 대한 정보 또는 전달되는 파라미터에 대한 정보가 필요할 때 사용한다. 만약 필요가 없다면 지워도 무방하다.

  Before Advice를 구현한 메소드는 일반적으로 리턴 타입이 void인데, 리턴 값을 갖더라도 실제 Advice의 적용 과정에서 사용되지 않기 때문이다. 그 근거는 아래의 순서에 있다.

  1. 빈 객체를 사용하는 코드에서 스프링이 생성한 AOP 프록시의 메소드를 호출한다.
  2. AOP 프록시는 \<aop:before\>에서 지정한 메소드를 호출한다.
  3. AOP 프록시는 Aspect 기능 실행 후, 실제 빈 객체의 메소드를 호출한다.

  ​

  Before Advice 용도로 메소드를 구현할 때의 주의점은 메소드에서 익셈션이 발생할 경우 대상 객체의 메소드가 호출되지 않는다는 점이다. 하지만 이 점을 이용해서, 대상 객체의 메소드를 실행하기 전에 접근 권한을 검사해서 권한이 없을 경우 익셉션을 발생시키는 기능을 구현하는 데 Before Advice가 적합하다.

  ​

- **After Returning Advice**: \<aop:after-returning\> 태그를 이용한다.아래 코드는 설정 예이다.

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

      <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

      <aop:config>
          <aop:aspect id="traceAspect" ref="myAdvice">
              <aop:pointcut id="publicMethod"
                            expression="execution(public * com.kakaogames.moon..*(..))"/>
              <aop:after-returning pointcut-ref="publicMethod" method="afterReturning"/>
          </aop:aspect>
      </aop:config>

      <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

  </beans>

  // MyAdvice.class
  public class MyAdvice {

      public void afterReturning(JoinPoint joinPoint) {
          System.out.println("Before!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  before과 사용 방법과 흐름이 거의 똑같다. 추가로, Advice를 구현한 메소드에서 대상 객체가 리턴한 값을 사용하고 싶다면, returning 속성을 사용하여 리턴 값을 전달받을 파라미터 이름을 명시해주면 된다.

  ```xml
  <aop:after-returning pointcut-ref="publicMethod" method="afterReturning" returning="ret"/>
  ```

  ```java
  public class MyAdvice {
      public void afterReturning(JoinPoint joinPoint, Object ret) {
          System.out.println("After!! " + joinPoint.getSignature().toShortString());
          System.out.println(ret);
      }
  }
  ```

  ret의 타입을 Object가 아닌 특정 클래스로 지정할 수 있다. 만약 그렇게 할 경우, 명시한 타입이 아닐 경우엔 메소드 자체가 실행되지 않는다.

  ​

- **After Throwing Advice**: \<aop:after-throwing\> 태그를 이용하여 설정한다. 

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

      <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

      <aop:config>
          <aop:aspect id="traceAspect" ref="myAdvice">
              <aop:pointcut id="publicMethod"
                            expression="execution(public * com.kakaogames.moon..*(..))"/>
              <aop:after-throwing pointcut-ref="publicMethod" method="afterThrowing"/>
          </aop:aspect>
      </aop:config>

      <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

  </beans>

  // MyAdvice.class
  public class MyAdvice {
      public void afterThrowing(JoinPoint joinPoint) {
          System.out.println("After!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  before, afterReturning과 마찬가지로 유사하다. 대상 객체의 메소드가 발생시킨 익셉션 객체가 필요한 경우 throwing 속성에 익셉션 객체를 전달받을 파라미터의 이름을 명시하면 된다.

  ```xml
  <aop:after-throwing pointcut-ref="publicMethod" method="afterThrowing" throwing="ex"/>
  ```

  ```java
  public class MyAdvice {
      public void afterThrowing(JoinPoint joinPoint, Exception ex) {
          System.out.println("After!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  만약 특정 타입의 익셉션에 대해서만 처리하고 싶다면 Throwable이나 Exception이 아니라 처리하고 싶은 익셉션 타입으로 파라미터를 지정하면 된다. 예를 들어, 아래의 코드는 발생된 익셉션이 ArticleNotFoundException인 경우에만 호출된다.

  ```java
  public class MyAdvice {
      public void afterThrowing(JoinPoint joinPoint, ArticleNotFoundException ex) {
          System.out.println("After!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  ​

- **After Advice**: \<aop:after\> 태그를 이용하여 설정한다.

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

      <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

      <aop:config>
          <aop:aspect id="traceAspect" ref="myAdvice">
              <aop:pointcut id="publicMethod"
                            expression="execution(public * com.kakaogames.moon..*(..))"/>
              <aop:after pointcut-ref="publicMethod" method="after"/>
          </aop:aspect>
      </aop:config>

      <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

  </beans>

  // MyAdvice.class
  public class MyAdvice {
      public void after(JoinPoint joinPoint) {
          System.out.println("After!! " + joinPoint.getSignature().toShortString());
      }
  }
  ```

  대상 객체의 메소드가 정상적으로 실행됐는지, 익셉션을 발생시켰는지의 여부와 상관 없이 메소드 실행이 종료된 이후에 적용된다.

  ​

- **Around Advice**: Around Advice는 앞서 살펴본 Before, After Returning, After Throwing, After Advice를 모두 구현할 수 있는 Advice로써, \<aop:around\> 태그를 이용하여 설정한다.

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd   http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

      <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

      <aop:config>
          <aop:aspect id="traceAspect" ref="myAdvice">
              <aop:pointcut id="publicMethod"
                            expression="execution(public * com.kakaogames.moon..*(..))"/>
              <aop:around pointcut-ref="publicMethod" method="around"/>
          </aop:aspect>
      </aop:config>

      <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

  </beans>

  // MyAdvice.class
  public class MyAdvice {
      public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
          System.out.println("Before!! " + joinPoint.getSignature().toShortString());

          try {
              Object result = joinPoint.proceed();
  			return result;
          } finally {
  		  	System.out.println("After!! " + joinPoint.getSignature().toShortString());
  		}
      }
  }
  ```

  주의해야 할 점으로, Around Advice를 구현한 메소드는 ProceedingJoinPoint 타입을 첫번째 매개변수로 지정해야 한다. 그렇지 않을 경우 초기화 과정에서 익셉션이 발생한다. 





### @Aspect 어노테이션 기반 AOP

@Aspect 어노테이션을 이용해서 AOP를 구현하는 과정은 XML 스키마 기반의 AOP를 구현하는 과정과 거의 유사하며, 차이점은 아래와 같다.

1. @Aspect 어노테이션을 이용해서 Aspect 클래스를 구현한다. 이 때 Aspect 클래스는 Advice를 구현한 메소드와 Pointcut을 포함한다.
2. XML 설정에서 \<aop:aspectj-autoproxy /\>를 설정한다. @Configuration 기반 자바 설정을 이용한다면 @EnableAspectJAutoProxy를 설정한다.

@Aspect 어노테이션을 이용할 경우 XML 설정 파일에서 Pointcut을 설정하는 것이 아니라 클래스에 Pointcut을 정의한다.

```java
@Aspect
public class MyAdvice {

    @Pointcut("execution(public * com.kakaogames.moon..*(..))")
    private void myAdvice() {}

    @Around("myAdvice()")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("Before!!!! " + joinPoint.getSignature().toShortString());

        try {
            Object result = joinPoint.proceed();
            return result;
        } finally {
            System.out.println("Before!!!! " + joinPoint.getSignature().toShortString());
        }
    }
}
```

하나씩 분석해보자.



```java
@Pointcut("execution(public * com.kakaogames.moon..*(..))")
private void myAdvice() {}
```

@Pointcut 어노테이션은 Pointcut을 정의하는 AspectJ 표현식을 값으로 가지며, @Pointcut 어노테이션이 적용된 메소드는 리턴 타입이 void이어야 한다.

@Pointcut 어노테이션을 이용해서 Pointcut을 정의하면, Advice 관련 어노테이션에서 해당 메소드 이름을 이용해서 Pointcut을 사용할 수 있게 된다.



```java
@Around("myAdvice()")
public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
  System.out.println("Before!!!! " + joinPoint.getSignature().toShortString());

  try {
    Object result = joinPoint.proceed();
    return result;
  } finally {
    System.out.println("Before!!!! " + joinPoint.getSignature().toShortString());
  }
}
```

@Around 어노테이션을 이용해서 Around Advice를 구현하고 있는데, 이때 @Around 어노테이션의 값으로 @Pointcut 어노테이션을 적용한 메소드의 이름을 지정한 것을 확인할 수 있다.



@Aspect 어노테이션을 이용해서 Aspect 클래스를 작성했다면, 다음으로 할 작업은 설정 정보에 Aspect 클래스를 빈으로 등록하는 것이다. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

    <aop:aspectj-autoproxy/>

    <bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>

    <bean id="myBean" class="com.kakaogames.moon.MyBean"/>

</beans>
```

\<aop:aspectj-autoproxy\> 태그를 사용했는데, 이 태그를 사용하게 되면 @Aspect 어노테이션이 적용된 빈 객체를 Aspect로 사용하게 된다. 



테스트하기 위한 Main 클래스이다.

```java
public class Main {
    public static void main(String[] args) {
        GenericXmlApplicationContext ctx =
                new GenericXmlApplicationContext("classpath:app-config.xml");

        MyBean myBean = ctx.getBean("myBean", MyBean.class);
        myBean.show();
        myBean.show2();
    }
}
```



실행 결과는 다음과 같다.

```
Before!!!! MyBean.show()
Show!!
Show2
Before!!!! MyBean.show()
Before!!!! MyBean.show2()
Show2
Before!!!! MyBean.show2()
```



#### Advice 타입별 클래스 작성

XML 작성 시와 형식은 거의 유사하니 Before만 예제 코드를 첨부한다.

- **Before**: @Before 어노테이션을 사용하여 구현한다.

  ```java
  @Pointcut("execution(public * com.kakaogames.moon..*(..))")
  private void myAdvice() {}

  @Before("myAdvice()")
  public void before() {
    System.out.println("Before!");
  }

  ////

  @Before("execution(public * com.kakaogames.moon..*(..))")
  public void before() {
    System.out.println("Before!");
  }

  /////

  @Pointcut("execution(public * com.kakaogames.moon..*(..))")
  private void myAdvice() {}

  @Before("myAdvice()")
  public void before(JoinPoint joinPoint) {
    System.out.println("Before! " + joinPoint.getSignature().toShortString());
  }
  ```

  @Before 어노테이션의 값으로는 AspectJ의 Pointcut 표현식 또는 @Pointcut 어노테이션이 적용된 메소드 이름이 올 수 있다.

  ​

- **After Returning Advice**: @AfterReturning 어노테이션을 사용하여 구현한다.

- **After Throwing Advice**: @AfterThrowing 어노테이션을 사용하여 구현한다.

- **After Advice**: @After 어노테이션을 사용하여 구현한다.

- **Around Advice**: @Around 어노테이션을 사용하여 구현한다.





### 자바 설정에서 @EnableAspectJAutoProxy를 이용한 @Aspect 적용하기

@Configuration을 이용한 자바 코드 스프링 설정 방식을 사용할 경우, @EnableAspectJAutoProxy 어노테이션을 사용하면 @Aspect가 적용된 빈 객체를 Aspect로 사용할 수 있게 된다.

아래는 그 예이다.

```java
@Configuration
@EnableAspectJAutoProxy
public class Config {

    @Bean
    public MyAdvice myAdvice() {
        return new MyAdvice();
    }

    @Bean
    public MyBean myBean() {
        return new MyBean();
    }
}
```



MyAdvice 클래스에 약간의 수정이 생겼다.

```java
@Aspect
public class MyAdvice {

@Pointcut("execution(public * com.kakaogames.moon..*(..)) && !target(com.kakaogames.moon.Config)")
    private void adviceTarget() {}

    @Around("adviceTarget()")
    public Object afterReturning(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("Before! " + joinPoint.getSignature().toShortString());

        Object result = joinPoint.proceed();
        return result;
    }
}
```

변화가 생긴 곳은 바로 @Pointcut 정의이다. XML 설정에서는 `public * com.kakaogames.moon..*(..))` 라고만 정의했는데, 자바 설정에서는 뒤에 추가적으로 `!target(com.kakaogames.moon.Config)` 로, Config 클래스를 대상에서 제외했다. 그 이유를 알기 전에, XML 설정처럼  `public * com.kakaogames.moon..*(..))` 만 정의하고 실행해보도록 하자. 그럼 아래와 같은 익셉션이 발생하게 된다.

```java
경고: Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'myAdvice' defined in com.kakaogames.moon.Config: Bean instantiation via factory method failed; 
nested exception is org.springframework.beans.BeanInstantiationException: Failed to instantiate [com.kakaogames.moon.MyAdvice]: Factory method 'myAdvice' threw exception; 
nested exception is org.springframework.beans.factory.BeanCurrentlyInCreationException: Error creating bean with name 'myAdvice': Requested bean is currently in creation: Is there an unresolvable circular reference?
```

팩토리 메소드를 통해 myAdvice 빈을 생성하는 과정에서 에러가 발생했다는 내용이 반복적으로 출력되고 있다. 이 에러가 발생하는 이유는 다음과 같다.

1. 스프링 컨테이너가 생성되는 시점에 @Aspect 어노테이션이 있는 클래스에 대한 참조를 얻어놓는다.
2. @Aspect 어노테이션이 있는 클래스를 적용할 클래스(MyBean의 show() 메소드 등, @Pointcut을 참조해서.)가 호출되기를 기다린다.
3. Config 클래스를 참조하여 컨테이너에 빈을 생성하는 작업을 시작한다.
4. Config 클래스도 @Pointcut의 범위 안에 있는 클래스이므로, 빈을 생성하는 메소드를 호출할 때 공통 기능을 수행하기 위해 AOP 구현 클래스(MyAdvice 클래스)가 동작한다.
5. 그런데, AOP 구현 클래스의 동작 범위만 있지, 실제로 동작할 객체(myAdvice 객체)가 아직 만들어지기 전이므로 익셉션이 발생한다.

이런 이유로, Config 클래스는 AOP 구현 클래스의 동작 범위에서 제외시켜야 하므로 `!target(com.kakaogames.moon.Config)` 를 추가한다.