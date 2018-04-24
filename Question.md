### logging 多版本冲突

错误信息：

    Logging system failed to initialize using configuration from 'classpath:log4j2-spring-dev.xml'
    java.lang.IllegalStateException: Logback configuration error detected:
    

原因：spring-boot-web-starter中exclude掉的logging并未完全清楚干净，还有其他的类库或者包存在类似的以来。
网上大部分教程都是在spring-boot-starter-web中排除logging导致该错误

解决方法： spring-boot-starter中排除 spring-boot-starter-logging
    
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <exclusions>
            <exclusion> 
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-logging</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    
   
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-log4j</artifactId>
    </dependency>