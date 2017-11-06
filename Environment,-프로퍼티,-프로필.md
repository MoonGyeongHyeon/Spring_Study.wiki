Environment, 프로퍼티, 프로필

Environment는 스프링 설정 변경 없이 외부에서 입력한 정보를 이용해서 설정 값을 변경하는 방법 중 하나이다.

스프링의 Environment는 두 가지 기능을 제공한다.

- 프로퍼티 통합 관리
- 프로필을 이용해서 선택적으로 설정 정보를 사용할 수 있는 방법 제공

Environment는 시스템 환경 변수, JVM 시스템 프로퍼티, 프로퍼티 파일 등의 여러 프로퍼티를 PropertySource라는 것으로 통합 관리한다. 따라서, 설정 파일이나 클래스 수정없이 시스템 프로퍼티나 프로퍼티 파일 등을 이용해서 설정 정보의 일부를 변경할 수 있다.

또한 Environment는 여러 프로필 중에서 특정 프로필을 활성화시키는 기능을 제공하고 있다. 이 기능을 사용하면 개발 환경, 통합 테스트 환경, 실 서비스 환경에 따라 서로 다른 스프링 빈 설정을 선택할 수 있기 때문에, 서로 다른 환경을 위한 설정 정보를 편리하고 관리할 수 있다.



Environment 객체 구하기

코드에서 프로필을 선택하거나 Environment에 새로운 PropertySource를 직접 추가해야 한다면 ConfigurableApplicationContext에 정의된 getEnvironment() 메소드를 이용해서 Environment 객체를 구할 수 있다.

    ConfigurableApplicationContext ctx = new AnnotationConfigApplicationContext();
    ConfigurableEnvironment environment = ctx.getEnvironment();



PropertySource

Environment가 제공하는 기능 중 하나는 프로퍼티 값을 제공해주는 것이다. 스프링 컨테이너가 기본으로 사용하는 Environment의 구현체는 다수의 PropertySource로부터 프로퍼티 값을 읽어온다. 



MutablePropertySources에 두 개 이상의 PropertySource가 등록되어 있을 경우, 왼쪽부터 순차적으로 탐색해나간다.

스프링은 시스템 프로퍼티와 환경 변수 프로퍼티는 기본적으로 사용하고 있다.



프로퍼티 읽기

Environment로부터 프로퍼티를 읽어오는 방법은 간단하다. Environment 객체를 구한 뒤, Environment가 제공하는 프로퍼티 관련 메소드를 이용하면 된다.

    ConfigurableApplicationContext ctx = new AnnotationConfigApplicationContext();
    ConfigurableEnvironment environment = ctx.getEnvironment();
    System.out.println(environment.getProperty("java.version"));  // 1.8.0_144



새로운 PropertySource 추가

클래스패스에 위치한 db.properties 파일을 아래와 같이 작성했다고 해보자.

    db.user=admin
    db.password=rkawk123
    db.port=1313



위 파일에 포함된 프로퍼티를 스프링 Environment의 프로퍼티로 사용하고 싶지만, 스프링은 기본적으로 시스템 프로퍼티와 환경변수 프로퍼티만 Environment의 프로퍼티로 사용하고 있다. 그러므로 위의 db.properties 파일을 추가한 뒤 사용해야 한다.



다음은 특정 프로퍼티 파일을 사용하는 PropertySource를 Environment에 추가하는 코드이다.

    ConfigurableApplicationContext ctx = new AnnotationConfigApplicationContext();
    ConfigurableEnvironment environment = ctx.getEnvironment();
    MutablePropertySources propertySources = environment.getPropertySources();
    try {
         propertySources.addLast(new ResourcePropertySource("classpath:db.properties")); //추가
    } catch (IOException e) {
         e.printStackTrace();
    }
    
    String dbUser = environment.getProperty("db.password");
    System.out.println(dbUser);

MutablePropertySources는 새로운 PropertySource를 추가해주는 메소드를 제공하고 있는데, 위 코드에서는 addLast() 메소드를 사용했다. addLast() 메소드는 파라미터로 전달한 PropertySource를 마지막 PropertySource로 등록한다.



@Configuration 어노테이션 기반 자바 설정을 사용하고 있다면, @PropertySource 어노테이션을 이용해서 간단하게 프로퍼티 파일의 내용을 PropertySource에 추가할 수 있다.

    @Configuration
    @PropertySource(
            value = "classpath:db.properties",
            ignoreResourceNotFound = true
    )
    public class Config {
    
        @Autowired
        private Environment environment;
    
    
        @PostConstruct
        public void init() {
            System.out.println(environment.getProperty("db.user"));
        }
    }



프로퍼티 파일을 Environment 없이 이용하기

스프링 빈 객체의 프로퍼티나 생성자 값을 설정하기 위해 Environment 객체를 직접 사용하는 경우는 거의 없다. 스프링의 Environment가 추가되기 전부터 스프링은 외부의 프로퍼티 파일을 이용해서 스프링 빈을 설정하는 방법을 제공하고 있었다.



XML을 이용하는 방법

XML 설정을 이용한다면, <context:property:placeholder> 를 사용하면 매우 간단하게 프로퍼티 파일을 이용할 수 있다. 먼저, config.xml을 다음과 같이 정의한다.

    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
           xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context.xsd">
    
        <context:annotation-config/>
        <context:property-placeholder location="db.properties"/>
    
        <bean id="myBean" class="com.kakaogames.moon.MyBean">
            <property name="user" value="${db.user}"/>
            <property name="password" value="${db.password}"/>
            <property name="port" value="${db.port}"/>
        </bean>
    
    </beans>

<context:property-placeholder> 태그는 location 속성으로 지정한 프로퍼티 파일로부터 정보를 읽어와 빈 설정에 입력한 플레이스홀더(${로 시작하고 }로 끝나는)의 값을 프로퍼티 파일에 존재하는 값으로 변경한다.

<context:property-placeholder> 태그를 사용할 땐 주의해야 할 점이 하나 있는데, 전체 설정에서 이 태그를 두 번 이상 사용할 경우, 첫 번째로 사용한 태그의 값이 우선순위를 갖는다는 것이다. 예를 들어, 아래와 같이 프로퍼티 파일이 정의되어 있다고 해보자.

    // db.properties
    db.user=admin
    db.password=rkawk123
    db.port=1313
    
    
    // config.properties
    calc.batchSize=1000

이 두 파일은 서로 다른 빈을 위한 프로퍼티를 갖고 있다. 이제 다른 두 개의 XML 설정에서 서로 다른 프로퍼티 파일을 사용할 수 있을 것이다.



    // config.xml
    <context:annotation-config/>
    <context:property-placeholder location="db.properties"/>
    
    <bean id="myBean" class="com.kakaogames.moon.MyBean">
        <property name="user" value="${db.user}"/>
        <property name="password" value="${db.password}"/>
        <property name="port" value="${db.port}"/>
    </bean>
    
    
    // config2.xml
    <context:annotation-config/>
    <context:property-placeholder location="config.properties" />
    
    <bean id="myMasterBean" class="com.kakaogames.moon.MyMasterBean">
        <property name="myBean" ref="myBean"/>
        <property name="batchSize" value="${calc.batchSize}"/>
    </bean>

config2.xml에서 config.xml의 myBean을 참조하므로 두 설정 파일을 이용해서 스프링 컨테이너를 생성해야 할 것이다.



    GenericXmlApplicationContext ctx =
                    new GenericXmlApplicationContext("classpath:config.xml", "classpath:config2.xml");



그런데 위 코드를 실행시키면 아래와 같은 익셉션이 발생하게 된다.

    경고: Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanDefinitionStoreException: Invalid bean definition with name 'myMasterBean' defined in class path resource [config2.xml]: Could not resolve placeholder 'calc.batchSize' in value "${calc.batchSize}"; nested exception is java.lang.IllegalArgumentException: Could not resolve placeholder 'calc.batchSize' in value "${calc.batchSize}"
    Exception in thread "main" org.springframework.beans.factory.BeanDefinitionStoreException: Invalid bean definition with name 'myMasterBean' defined in class path resource [config2.xml]: Could not resolve placeholder 'calc.batchSize' in value "${calc.batchSize}"; nested exception is java.lang.IllegalArgumentException: Could not resolve placeholder 'calc.batchSize' in value "${calc.batchSize}"

내용을 보면 ${calc.batchSize} 의 값을 찾을 수 없다는 것이다. 즉, db.properties 파일의 프로퍼티만 읽어오고 config.properties 파일의 프로퍼티는 읽어오지 않는 것이다. 이러한 이유로, 다수의 XML 파일에서 사용되는 프로퍼티 파일이 두 개 이상이라면 별도의 XML을 만들어 사용해야 한다.

integration.xml 파일을 따로 만든다.

    <context:property-placeholder location="classpath:config.properties, classpath:db.properties"/>

그리고 해당 파일을 참조시킨다.

    GenericXmlApplicationContext ctx =
                    new GenericXmlApplicationContext("classpath:config.xml", "classpath:config2.xml", "classpath:integration.xml");



어노테이션을 이용하는 방법

@Configuration을 이용한 자바 설정에서 프로퍼티 파일을 사용하고 싶을 때에는 PropertySourcesPlaceholderConfigurer 와 @Value 어노테이션을 함께 쓴다.

    @Configuration
    public class Integration {
    
        @Bean
        public static PropertySourcesPlaceholderConfigurer properties() {
            PropertySourcesPlaceholderConfigurer configurer =
                    new PropertySourcesPlaceholderConfigurer();
            ClassPathResource[] resources = new ClassPathResource[] {
                    new ClassPathResource("config.properties"),
                    new ClassPathResource("db.properties")
            };
            configurer.setLocations(resources);
            return configurer;
        }
    }

여기서 Resource 인터페이스는 스프링에서 자원을 표현할 때 사용하는데, 대표적인 구현 클래스는 다음 두 가지이다.

- ClassPathResource: 클래스패스에 위치한 자원으로부터 데이터를 읽음.
- FileSystemResource: 파일 시스템에 위치한 자원으로부터 데이터를 읽음.

여기서 주의할 점은 PropertySourcesPlaceholderConfigurer를 사용할 땐, 정적(static)으로 선언해야 한다는 것이다. 이를 어길 시, 정상적으로 동작하지 않을 수 있다.



@PropertySource 어노테이션과 PropertySourcesPlaceholderConfigurer를 함께 사용하면 좀 더 쉽게 코드를 작성할 수 있다.

    @Configuration
    @PropertySources({
            @PropertySource("classpath:config.properties"),
            @PropertySource("classpath:db.properties")
    })
    public class Integration {
    
        @Bean
        public static PropertySourcesPlaceholderConfigurer properties() {
            PropertySourcesPlaceholderConfigurer configurer =
                    new PropertySourcesPlaceholderConfigurer();
            return configurer;
        }
    }

@PropertySource 어노테이션은 스프링의 Environment에 프로퍼티 값을 추가해주는 역할을 한다. 그런데, PropertySourcesPlaceholderConfigurer는 자신의 설정에서 사용한 파일에 프로퍼티가 존재하지 않을 때, 스프링의 Environment의 프로퍼티 값을 사용하도록 설정되어 있다. 따라서, 위와 같은 코드를 사용하면 @PropertySource를 이용해서 등록한 프로퍼티 정보를 플레이스홀더에서 사용할 수 있게 된다.



프로필

보통 로컬 개발 환경, 통합 테스트 환경, 실 서비스 환경은 동일하지 않다. 예를 들어, DB IP, Directory, 외부 서비스 URL 등이 동일하지 않다. DB 정보를 프로퍼티 파일로 관리한다고 했을 때, 환경이 바뀔 때마다 프로퍼티 파일을 수정하기엔 너무 번거롭다. 

더 나은 방법으로, 각 환경에 맞는 설정 정보를 따로 만들고 환경에 따라 알맞은 설정 정보를 사용하도록 하면 될 것이다. 이것을 위해 스프링의 프로필(Profile)이 존재한다.

XML

    // app-config.xml
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:context="http://www.springframework.org/schema/context"
           xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd"
    profile="service">
    
        <context:annotation-config/>
    
        <bean id="myBean" class="com.kakaogames.moon.MyBean">
            <property name="user" value="admin1"/>
            <property name="password" value="rkawk123"/>
            <property name="port" value="8832"/>
        </bean>
    
    </beans>
    
    
    
    // config-dev.xml
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
           xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context.xsd"
           profile="dev">
    
        <context:annotation-config/>
        <context:property-placeholder location="db.properties" />
    
        <bean id="myBean" class="com.kakaogames.moon.MyBean">
            <property name="user" value="${db.user}"/>
            <property name="password" value="${db.password}"/>
            <property name="port" value="${db.port}"/>
        </bean>
    </beans>

위 설정을 보면 각 설정 파일이 같은 이름의 빈 객체(myBean)를 생성하고 있다. (아무런 처리를 해주지 않는다면 나중에 생성된 빈 객체의 설정만이 남아있게 된다.)  또, <beans> 태그에서 profile 의 속성을 각각 'service'와 'dev'로 설정해놨다. 이 속성 값이 존재한다면 그 파일은 해당 프로필을 선택한 경우에만 사용된다. 특정 프로필을 선택하려면 ConfigurableEnvironment에 정의되어 있는 setActiveProfiles() 메소드를 사용하면 된다.

    GenericXmlApplicationContext ctx = new GenericXmlApplicationContext();
    ctx.getEnvironment().setActiveProfiles("service");
    ctx.load("classpath:config-dev.xml", "classpath:app-config.xml");
    ctx.refresh();

위 코드는 profile의 속성 값을 'dev'로 설정하였기 때문에 profile 속성 값이 'dev'인 XML 설정이 사용된다. (물론, profile 설정 값이 없는 XML 설정도 사용된다.)



<beans> 태그 중첩

XML 설정에서 사용할 경우 다음과 같이 프로필에 해당하는 <beans> 태그를 중첩해서 정의할 수 있다.

    <bean>
        ...
    </bean>
        
    <beans profile="dev">
        ...
    </beans>
        
    <beans profile="service">
        ...
    </beans>

<beans> 태그를 중첩해서 프로필을 설정하면 같은 목적을 위해 사용되는 빈 설정을 XML 파일에 모을 수 있으므로, 여러 파일에 정보가 흩어져 있는 것에 비해 관리가 쉬워진다.



어노테이션

@Configuration 어노테이션을 이용한 설정에서 프로필을 지정하려면 @Profile 어노테이션을 이용한다.

    // DevConfig.java
    @Configuration
    @PropertySource("classpath:db.properties")
    @Profile("dev")
    public class DevConfig {
    
        @Value("${db.user}")
        private String user;
        @Value("${db.password}")
        private String password;
        @Value("${db.port}")
        private int port;
    
        @Bean
        public MyBean myBean() {
            MyBean myBean = new MyBean();
            myBean.setUser(user);
            myBean.setPassword(password);
            myBean.setPort(port);
            return myBean;
        }
    
        @Bean
        public static PropertySourcesPlaceholderConfigurer properties() {
            return new PropertySourcesPlaceholderConfigurer();
        }
    }
    
    
    // ServiceConfig.java
    @Configuration
    @Profile("service")
    public class ServiceConfig {
    
        @Bean
        public MyBean myBean() {
            MyBean myBean = new MyBean();
            myBean.setUser("admin");
            myBean.setPassword("rkawk123");
            myBean.setPort(1313);
            return myBean;
        }
    }



활성화하는 방법은 동일하게 setActiveProfiles() 메소드를 이용하면 된다.

    AnnotationConfigApplicationContext ctx =
                    new AnnotationConfigApplicationContext();
    ctx.getEnvironment().setActiveProfiles("service");
    ctx.register(DevConfig.class, ServiceConfig.class);
    ctx.refresh();



@Configuration 중첩

XML에서 중첩 <beans> 태그를 사용해서 한 XML 파일에 프로필 설정을 모을 수 있는 것처럼, @Configuration 기반의 자바 설정에서도 중첩 클래스(내부 클래스)를 이용해서 프로필 설정을 한 곳으로 모을 수 있다.

    @Configuration
    public class ServiceConfig {
    
        @Bean
        public MyBean myBean() {
            MyBean myBean = new MyBean();
            myBean.setUser("admin");
            myBean.setPassword("rkawk123");
            myBean.setPort(1313);
            return myBean;
        }
        
        @Configuration
        @Profile("hotfix")
        public static class HotfixConfig {
            ...
        }
        
        @Configuration
        @Profile("Feature")
        public static class FeatureConfig {
            ...
        }
    }



프로필 비활성화 시

프로필 값을 지정할 때, 다음 코드처럼 느낌표(!)를 사용할 수 있다.

    @Configuration
    @PropertySource("classpath:db.properties")
    @Profile("!dev")
    public class DevConfig {
        ...
    }

'!dev' 값은 'dev' 프로필이 활성화되지 않을 경우 사용된다는 것을 의미한다. '!프로필' 형식은 특정 프로필이 사용되지 않을 때 기본으로 사용될 설정을 지정하는 용도로 주로 사용된다.
