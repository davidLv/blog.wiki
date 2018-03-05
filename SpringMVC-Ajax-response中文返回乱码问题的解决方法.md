org.springframework.http.converter.StringHttpMessageConverter默认采用的ISO-8859-1编码，所以在返回中文时候显示乱码，配置SpringMVC的配置文件添加如下配置：


[html] view plain copy
 <mvc:annotation-driven validator="validator" conversion-service="conversion-service">  
        <mvc:message-converters>  
            <bean class="org.springframework.http.converter.StringHttpMessageConverter">  
                <property name="defaultCharset" value="UTF-8" />  
            </bean>  
        </mvc:message-converters>  
</mvc:annotation-driven>  