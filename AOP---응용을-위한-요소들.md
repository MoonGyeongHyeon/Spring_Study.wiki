## 스프링 AOP - 응용을 위한 요소들 

### JoinPoint 객체

Around Advice를 제외한 나머지 Advice 타입은 JoinPoint 객체를 선택적으로 사용할 수 있다. 단, JoinPoint 객체를 사용할 때에는 반드시 첫 번째 파라미터로 지정해주어야 한다. 그렇지 않을 경우 익셉션을 발생시킨다.

JoinPoint 인터페이스는 호출되는 대상 객체, 메소드 그리고 전달되는 파라미터 목록에 접근할 수 있는 메소드를 제공하고 있다.

* Signature getSignature(): 호출되는 메소드에 대한 정보를 구한다.
* Object getTarget(): 대상 객체를 구한다.
* Object[] getArgs(): 파라미터 목록을 구한다.

Signature 인터페이스는 호출되는 메소드와 관련된 정보를 제공하기 위해 다음과 같은 메소드를 정의하고 있다.

* String getName(): 메소드의 이름을 구한다.
* String toLongString(): 메소드를 완전하게 표현한 문장을 구한다.(메소드의 리턴 타입, 파라미터 타입 등이 모두 표기된다.)
* String toShortString(): 메소드를 축약해서 표현한 문장을 구한다.(기본 구현은 메소드의 이름만을 구한다.)



Around Advice의 경우, ProceedingJoinPoint 객체를 첫 번째 파라미터로 전달받는데, ProceedingJoinPoint 인터페이스는 프록시 대상 객체를 호출할 수 있는 proceed() 메소드를 제공하고 있다. ProceedingJoinPoint는 JoinPoint 인터페이스를 상속받고 있으므로 Around Advice 역시 위의 메소드들을 사용할 수 있다.





### 타입을 이용한 파라미터 접근

JoinPoint의 getArgs() 메소드를 이용하면 대상 객체의 메소드를 호출할 때 사용한 인자에 접근할 수 있다. 이 방법 말고도 접근하는 방법이 또 있다. Advice 메소드에 직접 파라미터를 이용하여 메소드 호출 시 사용한 인자에 접근할 수 있다. 파라미터를 이용해서 대상 객체의 메소드를 호출할 때 사용한 인자에 접근하려면 다음과 같이 두 가지 작업을 진행해주면 된다.

* Advice 구현 메소드에 인자를 전달받을 파라미터를 명시한다.
* Pointcut 표현식에서 args() 명시자를 사용해서 인자 목록을 지정한다.

먼저, Advice 구현 메소드에 다음과 같이 사용할 파라미터를 명시한다.

```java
public class MyXmlAdvice {
    public void before(String s, Integer i) {
        System.out.println("Before!! s: " + s + ", i: " + i);
    }
}
```

인자는 2개이고, 둘 다 String 타입을 받는다.



그 다음 할 작업은 XML 설정 파일에서 args() 명시자를 이용해 인자 목록을 지정해주는 것이다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd">

    <aop:aspectj-autoproxy/>

    <bean id="myBean" class="com.kakaogames.moon.MyBean"/>
    <bean id="myXmlAdvice" class="com.kakaogames.moon.MyXmlAdvice"/>

    <aop:config>
        <aop:aspect ref="myXmlAdvice">
            <aop:before method="before" pointcut="args(s, i)"/>
        </aop:aspect>
    </aop:config>

</beans>
```

위 설정에서 args() 명시자가 의미하는 것은 다음과 같다.

* 대상 객체의 메소드 호출 시 인자가 두 개 전달된다.
* before의 첫 번째 인자와 s 파라미터가 같은 타입(String == String)이고, 두 번째 인자와  i 파라미터가 같은 타입(Integer == Integer)이다.

Advice 구현 메소드인 before()의 s 파라미터와 i 파라미터는 각각 타입이 String과 Integer이므로, 위 Pointcut 설정은 다음 코드에서 showStrInt() 메소드에 Advice를 적용하게 된다.

```java
public class MyBean {
    public void showString(String s1, String s2) {
        System.out.println("Wow String! s1:" + s1 + ", s2: " + s2);
    }
  
    public void showInt(Integer i1, Integer i2) {
        System.out.println("Wow Integer! i1:" + i1 + ", i2: " + i2);
    }

    public void showStrInt(String s, int i) {
        System.out.println("Wow String! s1:" + s + ", Integer!: " + i);
    }
}
```



args() 명시자의 경우 메소드 정의에 있는 타입이 아닌 실제 메소드 호출 시 전달되는 인자의 타입에 따라 적용 여부가 결정된다. 예를 들어, 아래와 같은 메소드가 있다고 하자.

```java
public class MyBean {
  
	...
    
    public void showObjInt(Object s, int i) {
        System.out.println("Wow String! s1:" + s + ", Integer!: " + i);
    }
}
```

showObjInt() 메소드의 첫 번째 파라미터 타입은 Object인데, 이렇게 메소드 선언에서 사용된 타입이 args() 명시자와 매칭되는 타입이 다르더라도, 실제로 메소드에 전달되는 인자의 타입이 args() 명시자를 통해 지정한 것과 동일하다면(업캐스팅을 통해서든 호환이 된다면) Advice가 적용된다.

@Aspect 어노테이션을 사용하는 경우에도 XML 스키마를 사용할 때처럼 Pointcut 표현식에 args() 명시자를 사용하면 된다.

```java
@Aspect
public class MyAdvice {
    @Before("args(s, i)")
    public void before(String s, Integer i) throws Throwable {
        System.out.println("Before!! s: " + s + ", i: " + i);
    }
}
```



**주의할 점**

- Advice 구현 메소드의 파라미터 명과 args() 명시자의 파라미터 명은 일치해야 한다. 예제에선 s와 i로 일치시켰다.
- pointcut으로 args() 명시자를 사용했다면, Advice 구현 메소드에도 그 인자를 파라미터로 받아야 한다. 받지 않을 경우 익셉션이 발생한다.






### 인자의 이름 매핑 처리

앞서 args() 명시자를 이용해서 메소드 호출 시 사용된 인자를 파라미터로 전달받을 수 있다고 했다. args() 명시자에 지정한 이름과 Advice 구현 메소드의 파라미터 이름이 일치하는 지의 여부를 확인하는 순서는 다음과 같다.

1. Advice 어노테이션 태그의 argNames 속성이나 Advice 설정 XML 스키마의 arg-names 속성에서 명시한 파라미터 이름을 사용한다.
2. argName 속성이 없을 경우, 컴파일할 때 생성되는 디버그 정보를 이용해서 파라미터 이름이 일치하는 지의 여부를 확인한다.
3. 디버그 옵션이 없을 경우 파라미터 개수를 이용해서 일치 여부를 유추한다.



arg-names 속성은 Advice 구현 메소드의 파라미터 이름을 입력할 때 사용된다. 아래 코드는 사용 예를 보여주고 있다.

```xml
<aop:config>
  <aop:aspect ref="myXmlAdvice">
    <aop:before method="before" pointcut="args(s, i)" arg-names="s, i"/>
  </aop:aspect>
</aop:config>
```



arg-names 속성을 지정하지 않은 경우에는 디버그 정보를 이용한다. 



마지막으로 디버그 정보도 없는 경우에는 파라미터 개수를 이용해서 유추한다. 예를 들어, Pointcut 표현식에서 사용한 파라미터가 1개이고 실제 Advice 구현 메소드의 파라미터 개수도 1개라면 일치한다고 판단한다. 만약 일치하지 않을 경우 익셉션이 발생한다.

1~3번까지 모두 해당되지 않는다면 IllegalArgumentException이 발생한다.





### AOP 프록시 객체 생성 방식 설정

MyBean 인터페이스가 있고 그걸 상속받는 MyBeanImpl 클래스가 있다. 그리고 다음의 코드를 보자.

```java
AnnotationConfigApplicationContext ctx =
                new AnnotationConfigApplicationContext(Config.class);
MyBean myBean = ctx.getBean("myBean", MyBean.class);
myBean.service();

System.out.println(myBean instanceof MyBean);		// true.
System.out.println(myBean instanceof MyBeanImpl);	// true.
```

예상대로 둘 다 true가 반환된다.myBean은 MyBean 인터페이스 타입도 되고 MyBeanImpl 클래스 타입도 되기 때문이다. 당연하다.

그런데 이 당연한 결과가 AOP를 적용하면 달라질 수 있다. 스프링 설정에 AOP를 적용해보자.

```java
@Configuration
@EnableAspectJAutoProxy
public class Config {

    @Bean
    public MyBeanImpl myBean() {
        return new MyBeanImpl();
    }

    @Bean
    public MyAdvice myAdvice() {
        return new MyAdvice();
    }
}
```

MyAdvice에 구현한 Advice가 MyBean 빈 객체에 적용될 경우, 스프링은 MyBean 빈 객체에 대해서 프록시 객체를 생성하고 원본 MyBean 대신 새롭게 생성한 프록시 객체를 MyBean 빈 객체로 사용하게 된다. 즉, 다음과 같은 방식으로 MyBean 빈을 생성한다고 생각하면 된다. (참고로, ProxyFactory는 스프링이 프록시 객체를 생성할 때 사용하는 클래스이다.)

```java
@Bean
public MyBeanImpl myBeanOrigin() {
  return new MyBeanImpl();
}

@Bean
public MyBean myBean() {
  ProxyFactory factory = new ProxyFactory(myBeanOrigin());
  ...
    return (MyBean)factory.getProxy();
}
```

위 코드를 자세히 보면 myBean() 메소드의 반환 타입이 MyBean 인터페이스인데, 그 이유는 빈 객체가 인터페이스를 구현하고 있는 경우 스프링은 인터페이스를 이용해서 프록시 객체를 생성하기 때문이다. 실제로 AOP를 적용한 상태에서 객체의 타입을 검사해보면 myBean 빈 객체의 타입이 MyBeanImpl 타입이 아닌 것을 확인할 수 있다.

```java
AnnotationConfigApplicationContext ctx =
                new AnnotationConfigApplicationContext(Config.class);
MyBean myBean = ctx.getBean("myBean", MyBean.class);
myBean.service();

System.out.println(myBean instanceof MyBean);		// true
System.out.println(myBean instanceof MyBeanImpl);	// false
System.out.println(myBean.getClass().getName());	// com.sun.proxy.$Proxy15
```



스프링 AOP가 인터페이스를 이용해서 프록시 객체를 생성하는 것은 문제가 되지 않는 경우가 많다. 하지만 다음처럼 실제 빈 객체의 타입을 직접 이용하는 경우에 문제가 발생한다.

```java
public class MyBeanUser {
    MyBeanImpl myBean;

    public void setMyBean(MyBeanImpl myBean) {
        this.myBean = myBean;
    }

    public void show() {
        myBean.service();
    }
}
```

스프링 설정에서 MyBeanUser는 MyBeanImpl 타입의 빈 객체를 이용해서 설정할 것이다.



```xml
<aop:aspectj-autoproxy/>

<bean id="mb" class="com.kakaogames.moon.MyBeanImpl"/>
<bean id="myAdvice" class="com.kakaogames.moon.MyAdvice"/>
<bean id="myBeanUser" class="com.kakaogames.moon.MyBeanUser">
  <property name="myBean" ref="mb"/>
</bean>
```

위 설정에서 mb 빈 객체에 AOP가 적용된다. MyBeanImpl은 MyBean 인터페이스를 상속받고 있으므로, MyBean 인터페이스를 이용해서 AOP 프록시 객체를 만들게 된다. 따라서, mb 빈의 실제 타입은 MyBean 인터페이스를 상속받은 프록시 객체 타입이 된다. (위에서 봤던 $Proxy15와 비슷한 이름의 타입)

문제는 myBeanUser 빈의 myBean 프로퍼티 타입이 MyBeanImpl이라는 것이다. mb 빈의 실제 타입은 MyBean 인터페이스를 상속받은 다른 타입이기 때문에, 위 설정과 같이 mb 빈을 MyBeanImpl 타입인 프로퍼티에 할당하면 타입 변환을 할 수 없다는 익셉션이 발생하게 된다.

```java
Caused by: org.springframework.beans.ConversionNotSupportedException: Failed to convert property value of type 'com.sun.proxy.$Proxy6 implementing com.kakaogames.moon.MyBean,org.springframework.aop.SpringProxy,org.springframework.aop.framework.Advised,org.springframework.core.DecoratingProxy' to required type 'com.kakaogames.moon.MyBeanImpl' for property 'myBean'; nested exception is java.lang.IllegalStateException: Cannot convert value of type 'com.sun.proxy.$Proxy6 implementing com.kakaogames.moon.MyBean,org.springframework.aop.SpringProxy,org.springframework.aop.framework.Advised,org.springframework.core.DecoratingProxy' to required type 'com.kakaogames.moon.MyBeanImpl' for property 'myBean': no matching editors or conversion strategy found
```



MyBeanUser의 프로퍼티를 클래스 타입(MyBeanImpl)이 아닌 인터페이스 타입(MyBean)을 사용하도록 변경하면 문제를 해결할 수 있다. 하지만, MyBeanUser가 MyBeanImpl 클래스 타입을 무조건 사용해야 한다면, 인터페이스가 아닌 클래스를 기준으로 프록시를 생성하도록 설정해주어야 한다. 설정 방법은 다음과 같다.

```xml
<aop:aspectj-autoproxy proxy-target-class="true"/>
<aop:config proxy-target-class="true">
@EnableAspectJAutoProxy(proxyTargetClass = true)
```

각 설정 방식에서 프록시 대상을 클래스로 사용할 지 여부를 true로 지정해주면 실제 생성되는 프록시는 인터페이스가 아닌 클래스를 상속받아 생성된다. (인터페이스를 구현하고 있지 않은 대상 객체로 취급하기 때문에, CGLIB를 이용하여 프록시 객체를 생성한다.)





### Aspect의 Pointcut 표현식

스프링은 공통 기능인 Aspect를 적용할 Pointcut을 지정하기 위해 AspectJ의 문법을 사용한다. 예를 들어, \<aop:태그\>를 이용하여 Aspect를 설정하는 경우 다음과 같이 execution 명시자를 이용하여 Advice가 적용될 Pointcut을 설정했었다.

 ```xml
<aop:config>
  <aop:aspect ref="myAdvice">
    <aop:pointcut id="publicMethod"
                  expression="execution(public * com.kakaogames.moon..*(..))"/>
    <aop:before method="before" pointcut-ref="publicMethod"/>
  </aop:aspect>
</aop:config>
 ```

AspectJ는 Pointcut을 명시할 수 있는 다양한 명시자를 제공하는데, 스프링은 메소드 호출과 관련된 명시자만을 지원하고 있다. 명시자에 대해서 살펴보도록 하자.



#### execution 명시자

execution 명시자는 Advice를 적용할 메소드를 명시할 때 사용되며, 기본 형식은 다음과 같다.

```java
execution(수식어패턴? 리턴타입패턴? 클래스이름패턴?메서드이름패턴(파라미터패턴))
```

'수식어패턴'은 생략 가능한 부분으로써 public, protected 등이 온다. 스프링 AOP의 경우 public 메소드에만 적용 가능하기 때문에 사실상 public 이외의 값은 의미가 없다.

'리턴타입패턴'은 리턴 타입을 명시한다. '클래스이름패턴'과 '이름패턴' 부분은 클래스 이름 및 메소드 이름을 패턴으로 명시한다. '파라미터패턴' 부분은 매칭될 파라미터에 대해서 명시한다.

각 패턴은 '*'을 이용해 모든 값을 표현할 수 있다. 또한, '..'을 이용하여 0개 이상이라는 의미를 표현할 수 있다. 다음은 설정 예이다.

* execution(public void set*(..)): 리턴 타입이 void이고 메소드 이름이 set으로 시작하고 파라미터가 0개 이상인 메소드 호출.
* execution(* com.kakaogames.moon.\*.*()): moon 패키지의 파라미터가 없는 모든 메소드 호출.
* execution(* get\*(\*, *)): 이름이 get으로 시작하고 2개의 파라미터를 갖는 메소드 호출.



#### within 명시자

within 명시자는 특정 타입에 속하는 메소드를 Pointcut으로 설정할 때 사용한다. 다음은 설정 예이다.

* within(com.kakaogames.moon.MyBean): MyBean 인터페이스의 모든 메소드 호출.
* within(com.kakaogames.moon.*): com.kakaogames.moon 패키지에 있는 모든 메소드 호출.
* within(com.kakaogames.moon..*): moon 패키지 및 그 하위 패키지에 있는 모든 메소드 호출.



#### bean 명시자

bean 명시자는 스프링에서 추가적으로 제공하는 명시자로서, 스프링 빈 이름을 이용하여 Pointcut을 정의한다. bean 명시자는 빈 이름의 패턴을 갖는다. 다음은 설정 예이다.

* bean(myBean): 이름이 myBean인 빈의 메소드 호출.
* bean(*Bean): 이름이 Bean으로 끝나는 빈의 메소드 호출.





### Pointcut의 조합

각각의 표현식은 '&&' 또는 '||' 연산자를 통해 연결할 수 있다.

다음은 @Aspect 어노테이션을 이용하는 경우이다.

```java
@AfterReturning(pointcut = "execution(pulbic * get*()) && execution(pulibc void set*(..))")
```



XML 스키마를 이용하여 Aspect를 설정하는 경우에도 다음과 같이 '&&' 또는 '||' 연산자를 사용할 수 있다.

```xml
<aop:pointcut id="publicMethod"
                          expression="within(com.kakaogames.moon.MyBeanImpl) &amp;&amp; execution(public * com.kakaogames.moon..*.*(..))"/>
```

설정 파일은 XML 문서이기 때문에 값에 들어가는 '&&'를 'amp;amp;'로 표현하였다. 이렇게 입력하는 것은 불편하므로 'and' 또는 'or'를 사용할 수 있도록 하고 있다.

```xml
<aop:pointcut id="publicMethod"
                          expression="within(com.kakaogames.moon.MyBeanImpl) and execution(public * com.kakaogames.moon..*.*(..))"/>
```





### Advice 적용 순서

하나의 JoinPoint에 한 개 이상의 Advice가 적용될 경우, 순서를 명시적으로 지정할 수 있다. Advice의 적용 순서를 명시적으로 지정하는 첫 번째 방법은 Advice 구현 클래스에 @Order 어노테이션을 적용하거나 Ordered 인터페이스를 구현하는 것이다.

아래 코드는 Ordered 인터페이스의 구현 예제 코드를 보여주고 있다. Ordered 인터페이스의 getOrder() 메소드를 구현해서 Advice의 적용 순서 값을 리턴하면 된다.

```java
@Aspect
public class MyAdvice2 implements Ordered {
	
  	...
    
    public int getOrder() {
        return 2;
    }
}
```

order 값이 낮은 Advice의 우선순위가 더 높다.

하나의 메소드 호출에 대해 두 개 이상의 Advice가 적용될 경우, 우선순위가 높은(즉, order 값이 작은) Advice가 먼저 적용된다.

예를 들어 "aspect1", "aspect2", "aspect3"은 모두 같은 Pointcut에 적용되며, 각각 우선순위 값으로 1, 2, 3을 지정했다고 하면, Before Advice의 경우 `1 -> 2-> 3` 의 순서로 실행되고, After 류의 Advice는 `3 -> 2 -> 1` 의 순서로 실행된다.

