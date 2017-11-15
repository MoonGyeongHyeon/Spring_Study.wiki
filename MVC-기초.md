## 스프링 MVC - 기초

### 기본 흐름과 주요 컴포넌트

스프링 MVC는 여러 구성 요소가 맞물려 동작하기 때문에, 스프링 MVC를 이용해서 웹 어플리케이션을 개발하려면 어떤 식으로 MVC가 동작하는지 이해하고 있어야 한다.

![](http://terasolunaorg.github.io/guideline/1.0.1.RELEASE/en/_images/RequestLifecycle.png)

최초에 웹 브라우저에서 요청이 들어오면 DispatcherServlet이 요청을 받으며, 위의 과정을 거쳐 웹 브라우저에 응답을 전송하게 된다. 각 구성 요소에 대한 설명이다.

* **DispatcherServlet**: 클라이언트의 요청을 전달받는다. 컨트롤러에게 클라이언트의 요청을 전달하고, 컨트롤러가 반환한 결과값을 View에 전달하여 알맞은 응답을 생성하도록 한다.
* **HandlerMapping**: 클라이언트의 요청 URL을 어떤 컨트롤러가 처리할지를 결정한다.
* **HandlerAdapter**: DispatcherServlet의 처리 요청을 변환해서 컨트롤러에게 전달하고, 컨트롤러의 응답 결과를 DispatcherServlet이 요구하는 형식으로 변환한다. 웹 브라우저 캐시 등의 설정도 담당한다.
* **Controller**: 클라이언트의 요청을 처리한 뒤, 결과를 반환한다. 응답 결과에서 보여줄 데이터를 모델에 담아 전달한다.
* **ModelAndView**: 컨트롤러가 처리한 결과 정보 및 뷰 선택에 필요한 정보를 담는다.
* **ViewResolver**: 컨트롤러의 처리 겨로가를 보여줄 뷰를 결정한다.
* **View**: 컨트롤러의 처리 결과 화면을 생성한다. JSP 등으로 클라이언트에 응답 결과를 전송한다.






### DispatcherServlet 서블릿 설정

DispatcherServlet은 스프링 MVC 프레임워크의 중심이 되는 서블릿 클래스이다. 모든 웹 브라우저의 요청을 DispatcherServlet이 받게 되며, DispatcherServlet은 관련 컴포넌트를 이용해서 웹 브라우저의 요청을 처리한 뒤 결과를 전송하게 된다.

DispatcherServlet은 내부적으로 스프링 컨테이너를 생성한다. 별도의 초기화 파라미터 없이 DispatcherServlet을 설정하면, 웹 어플리케이션의 /WEB-INF/ 디렉토리에 위치한 [서블릿이름]-servlet.xml 파일을 스프링 설정 파일로 설정한다. 예를 들어, 다음과 같이 web.xml 파일을 설정했다면, DispatcherServlet은 dispatcher-servlet.xml 파일을 이용해서 스프링 컨테이너를 생성한다.

```xml
<servlet>
  <servlet-name>dispatcher</servlet-name>
  <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
</servlet>
```



여러 개의 설정 파일을 사용하거나 특정 설정 파일을 사용할 때는 다음과 같이 지정한다.

```xml
<servlet>
  <servlet-name>dispatcher</servlet-name>
  <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
  <init-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
      /WEB-INF/applicationContext.xml
      /WEB-INF/dispatcher-servlet.xml
      classpath:/common.xml
    </param-value>
  </init-param>
  <load-on-startup>1</load-on-startup>
</servlet>
```

contextConfigLocation 초기화 파라미터는 설정 파일의 목록을 값으로 갖는데, 이때 각 설정 파일은 콤마(","), 공백(" "), 탭(\\t), 줄바꿈(\\n), 세미콜론(";")을 이용하여 구분한다.



XML 설정 파일이 아닌 @Configuration 클래스를 이용해서 설정 정보를 저장했다면 다음과 같이 contextClass를 추가로 설정해줘야 한다.

 ```xml
<init-param>
            <param-name>contextClass</param-name>
            <param-value>org.springframework.web.context.support.AnnotationConfigWebApplicationContext</param-value>
</init-param>
 ```

contextClass 초기화 파라미터는 DispatcherServlet이 스프링 컨테이너를 생성할 때 사용할 구현 클래스를 지정한다. 이 값을 지정하지 않으면 XmlWebApplicationContext를 사용하는데, 이 클래스는 XML 설정 파일을 사용한다. 따라서, @Configuration 기반의 자바 설정을 이용하는 경우 AnnotationConfigWebApplicationContext 클래스를 사용하도록 지정해주어야 한다.





### 스프링 MVC 설정 기초

스프링 MVC를 설정하려면 최소한 다음의 구성 요소를 빈 객체로 등록해주어야 한다.

* HandlerMapping 구현 객체
* HandlerAdapter 구현 객체
* ViewResolver 구현 객체

이 중에서 HandlerMapping과 HandlerAdapter는 `\<mvc:annotation-driven>` 태그를 이용하면 설정이 끝난다. 해당 태그는 다음의 두 클래스를 빈으로 등록해준다.

* RequestMappingHandlerMapping
* RequestMappingHandlerAdapter

이 두 클래스는 @Controller 어노테이션이 적용된 클래스를 컨트롤러로 사용할 수 있도록 해준다. 이 두 객체 외에도 JSON이나 XML 등 요청/응답 처리를 위해 필요한 변환 모듈이나 데이터 바인딩 처리를 위한 ConversionService 등을 빈으로 등록해주는 역할을 한다. @Configuration 자바 설정을 사용한다면, @EnableWebMvc 어노테이션을 사용하면 된다.



ViewResolver 객체는 다음과 같이 추가해준다.

```xml
<bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
  <property name="prefix" value="/WEB-INF/views/"/>
  <property name="suffix" value=".jsp"/>
</bean>
```

InternalResourceViewResolver는 JSP를 이용해서 뷰를 생성할 때 사용되는 ViewResolver 구현체이다. ViewResolver를 지정할 때 주의할 점은 ViewResolver의 이름이 "viewResolver"여야 한다는 점이다. prefix와 suffix는 컨트롤러의 처리 결과를 보여줄 JSP의 경로를 생성할 때 사용한다.





### 경로 선택 과정

예를 들어 다음과 같은 설정을 했다고 해보자.

```xml
<servlet-mapping>
  <servlet-name>dispatcher</servlet-name>
  <url-pattern>/message/*</url-pattern>
  <url-pattern>/comic</url-pattern>
</servlet-mapping>
```



컨트롤러에서는 아래와 같이 @RequestMapping에 "/message/list" 경로를 지정하면 될 거라 생각하기 쉽다.

```java
@Controller
public class SampleController {
    @RequestMapping("/message/list")
    public String list(Model model) {
		...
    }
  
    @RequestMapping("/comic")
    public String comic(Model model) {
		...
    }
}
```

여기서 SampleController를 스프링 빈으로 등록하고 "http://localhost:8080/message/list"를 웹 브라우저에서 실행하면, 페이지가 없음을 의미하는 404 에러가 뜨게 된다. 그 이유는, RequestMappingHandlerMapping의 동작 방식에 있다. RequestMappingHandlerMapping은 요청 URL과 매핑되는 컨트롤러를 찾을 때 다음의 방법을 사용한다.

* 서블릿 매핑이 "/경로/*" 형식이면, "/경로" 이후 부분을 사용해서 컨트롤러 검색
* 아니면, 컨텍스트 경로를 제외한 나머지 경로를 사용해서 컨트롤러 검색

위 규칙에 따르면 같은 URL이라도 서블릿 매핑 설정을 어떻게 했냐에 따라 컨트롤러 매핑 경로가 바뀐다. 표를 보자.

|     요청  URL      | 서블릿 매핑 URL 패턴 |    컨트롤러 매핑 경로    |
| :--------------: | :-----------: | :--------------: |
| /message/list.do |  /message/*   |     /list.do     |
| /message/list.do |     *.do      | /message/list.do |
|      /comic      |    /comic     |      /comic      |

그래서 "/message/list" 에 해당하는 처리 과정에 진입하기 위해선 "/message/message/list"를 요청해야 정상적으로 접근할 수 있게 된다. 그런데 저렇게 접근하는건 우리가 원하던 방법이 아니다. 

DispatcherServlet에 대한 매핑 URL 패턴을 어떻게 설정했냐에 따라 컨트롤러를 찾을 때 사용되는 경로가 달라지는데, mvc 네임 스페이스를 사용하지 않는다면 다음과 같이 RequestMappingHandlerMapping의 alwaysUseFullPath 프로퍼티의 값을 true로 지정해서 이 문제를 해결할 수도 있다.

```xml
<bean class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerMapping">
  <property name="alwaysUseFullPath" value="true"/>
</bean>

<bean class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter"/>
```

위와 같이 설정하면 서블릿 매핑 URL 패턴에 상관없이 컨텍스트 경로를 제외한 나머지 전체 경로를 이용해서 컨트롤러를 찾게 된다. 하지만 RequestMappingHandlerMapping을 직접 등록하는 방식보다 \<mvc:annotation-driven/>을 사용하는 것이 설정을 쉽게 할 수 있기 때문에 많이 사용되는 방법은 아니다. 그래서 보통 DispatcherServlet의 URL 패턴을 "/"로 설정한다. 그 이유는 다음과 같다.

* URL에 do와 같은 확장자를 사용하지 않는다.(REST API를 위해)
* 컨트롤러 매핑 경로로 전체 경로를 사용하고 싶다.(위와 같은 문제를 피하기 위해)

```xml
<servlet-mapping>
  <servlet-name>dispatcher</servlet-name>
  <url-pattern>/</url-pattern>
</servlet-mapping>
```



여기서 끝이 아니고, 스프링 MVC 설정에서 \<mvc:default-servlet-handler/> 태그를 추가한다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <mvc:annotation-driven/>
    <mvc:default-servlet-handler/>		// 추가

    <bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/"/>
        <property name="suffix" value=".jsp"/>
    </bean>

    <bean class="com.kakao.game.moon.controller.SampleController"/>

</beans>
```

해당 태그가 하는 역할은 정적 데이터에 대한 요청이 정상적으로 처리되게 하기 위함이다.

DispatcherServlet의 URL 패턴을 "/"로 적용했을 때, jsp 요청을 제외한 나머지 모든 요청을 DispatcherServlet이 받게 된다. 예를 들어 다음 URL을 모두 DispatcherServlet이 받게 된다.

* http://localhost:8080/message/list
* http://localhost:8080/bootstrap/bootstrap.min.css

여기서 "/message/list" 경로에 대한 컨트롤러가 존재하기 때문에 정상적인 처리가 가능하다. 하지만 "/bootstrap/bootstrap.min.css" 경로의 경우, 매핑된 컨트롤러가 없다고 해보자. 사실 이 경로는 bootstrap.min.css 파일에 대한 경로인데, DispatcherServlet은 매핑된 컨트롤러가 존재하지 않으므로 404 에러를 보내게 된다. 이때 404 에러 대신 컨테이너의 **디폴트 서블릿**을 이용해서 해당 요청을 처리하도록 만들어주는 것이 \<mvc:default-servlet-handler/> 설정이다.

\<mvc:default-servlet-handler/> 설정을 추가하면, 디폴트 서블릿 핸들러가 빈으로 등록되며, 스프링 MVC는 다음과 같이 동작한다.

1. 요청 URL에 매핑되는 컨트롤러를 검색한다.

   A. 존재할 경우, 컨트롤러를 이용해서 클라이언트 요청을 처리한다.

2. 디폴트 서블릿 핸들러가 등록되어 있지 않다면,

   A. 404 응답 에러를 전송한다.

3. 디폴트 서블릿 핸들러가 등록되어 있다면,

   A. 디폴트 서블릿 핸들러는 WAS의 디폴트 서블릿에 요청을 전달한다.

각 WAS는 서블릿 매핑에 존재하지 않는 요청을 처리하기 위한 디폴트 서블릿을 제공하고 있다. 예를 들어, JSP에 대한 요청을 처리하는 것이 바로 디폴트 서블릿이다. 그런데, 앞서 DispatcherServlet의 매핑 URL 패턴을 "/"로 지정하면 JSP를 제외한 모든 요청이 DispatcherServlet으로 가기 때문에 WAS가 제공하는 디폴트 서블릿이 *.html, .css와 같은 요청을 처리할 수 없게 된다. 디폴트 서블릿 핸들러는 바로 이 디폴트 서블릿에 요청을 전달해주는 핸들러로써, 요청 URL에 매핑되는 컨트롤러가 존재하지 않을 때 404 응답 대신, 디폴트 서블릿이 해당 요청 URL을 처리하도록 만든다. 따라서, .css와 같이 컨트롤러에 매핑되어 있지 않은 URL 요청은 최종적으로 3.A 과정을 통해 디폴트 서블릿에 전달되게 된다.





### "/"과 "/*"의 차이

dispatcherServlet의 mapping-pattern을 다시 한번 보도록 하자.

```xml
<servlet-mapping>
  <servlet-name>dispatcher</servlet-name>
  <url-pattern>/</url-pattern>
</servlet-mapping>
```

모든 요청을 dispatcher가 받게 하기 위해 "/"을 사용했다. 그런데 사실 모든 요청을 의미하는 건 "/*"인데 왜 "/"을 사용할까?

반대로 생각해서 "/*"로 바꾸고 실행을 해보도록 하자. 그럼 어떠한 요청을 하든 페이지 없음을 의미하는 404 에러를 띄우게 된다.

그럼 이번엔, 아래와 같은 코드로 설정한 뒤, "/message/list" 요청을 해보도록 하자.

```java
@RequestMapping("/message/list")
public String messageList(Model model) {
  model.addAttribute("greeting", "/message/list 입니다");
  return "hello";
}

@RequestMapping("/WEB-INF/views/hello.jsp")
public void test() {
  System.out.println("TEST!!");
}
```

@RequestMapping 어노테이션에 의해 messageList() 메소드를 타게 되고, "hello" 라는 ViewName을 반환하게 된다. 그 이후,

```xml
<bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
  <property name="prefix" value="/WEB-INF/views/"/>
  <property name="suffix" value=".jsp"/>
</bean>
```

ViewResolver에 의해 "/WEB-INF/views/hello.jsp" 라는 FullPath의 ViewName이 완성되게 되는데, 이 이후의 과정에서 문제가 된다. 완성된 ViewName을 default servlet이 받아서 응답 페이지를 완성시켜야 하는데, dispatcherServlet이 "/*"라는 pattern 명목 하에 모든 요청을 다 수신해버리기 때문에, 저 완성된 ViewName에 대한 처리도 dispatcherServlet이 수행하는 것이다. 그래서 콘솔 창에는 "TEST!!" 라는 로그만 찍고 응답 페이지를 완성시키지 못하게 되어 최종적으로 404 에러를 띄우게 되는 것이다.

다음은 "*.jsp"에 대한 요청을 받아 응답 페이지를 만드는 default servlet이다. (해당 서블릿은 ${TOMCAT_HOME}/conf/web.xml에 정의되어 있다.)

```xml
 <servlet>
   <servlet-name>jsp</servlet-name>
   <servlet-class>org.apache.jasper.servlet.JspServlet</servlet-class>
   <init-param>
     <param-name>fork</param-name>
     <param-value>false</param-value>
   </init-param>
   <init-param>
     <param-name>xpoweredBy</param-name>
     <param-value>false</param-value>
   </init-param>
   <load-on-startup>3</load-on-startup>
</servlet>

<servlet-mapping>
  <servlet-name>jsp</servlet-name>
  <url-pattern>*.jsp</url-pattern>
  <url-pattern>*.jspx</url-pattern>
</servlet-mapping>
```



그럼 다시, 왜 dispatcherServlet의 mapping-pattern을 "/"로 설정하면 정상적으로 동작할까?

`Servlet spec` 의 일부분을 한번 보도록 하자.

```
...

3. A string containing only the ’/’ character indicates the "default" servlet of the application. In this case the servlet path is the request URI minus the context path and the path info is null.

...
```

"/"만 있을 경우, default servlet으로 동작한다는 것이다. 그럼 default servlet은 무얼 위해 존재할까?

다음은 default servlet의 정의이다.

```xml
<!-- The default servlet for all web applications, that serves static     -->
<!-- resources.  It processes all requests that are not mapped to other   -->
<!-- servlets with servlet mappings (defined either here or in your own   -->
<!-- web.xml file.  This servlet supports the following initialization    -->
<!-- parameters (default values are in square brackets):                  -->

It processes all requests that are not mapped to other servlets with servlet mappings
```

default servlet은 servlet mapping에 하나도 걸리지 않는 요청(html, jpg 등과 같은 정적 자원 요청)을 처리한다고 쓰여있다. 그런데, 해당 xml 파일엔 default servlet에 대한 정의가 이미 존재한다.

```xml
<servlet>
  <servlet-name>default</servlet-name>
  <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
  <init-param>
    <param-name>debug</param-name>
    <param-value>0</param-value>
  </init-param>
  <init-param>
    <param-name>listings</param-name>
    <param-value>false</param-value>
  </init-param>
  <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
  <servlet-name>default</servlet-name>
  <url-pattern>/</url-pattern>
</servlet-mapping>
```

dispatcherServlet에 "/" 매핑을 통해 default servlet으로 정의한다고 했는데, 그럼 어떤 식으로 동작하게 되는 것인가?

그런데 다음과 같은 규칙이 존재한다.

```
SRV.11.2.1 Implicit Mappings(If a *.jsp mapping is defined by the Web application, its mapping takes precedence over the implicit mapping.)
```

해당 web application에 재정의를 하게 되면 implicit mapping보다 우선적으로 처리한다는 내용이다.

결론에 도달했다.

dispatcherServlet이 모든 요청을 수신하고, @RequestMapping 어노테이션에 맞는 메소드를 처리한 후, ViewName을 반환하면 ViewResolver에 의해 FullPath VIewName을 얻게 되고, 그 요청을 JspServlet이 처리하여 응답 페이지를 완성시킨다. 추가로, 정적 자원 요청에 대해선 \<mvc:annotation-driven/>를 추가하면 default servlet이 처리할 수 있도록 할 수 있다.