Spring Dao的配置文件添加自动扫描mapper的接口。

其中如下代码为spring自扫描所有dao包并把其下的所有mybatis接口文件装配入容器.

<!-- scan the mapping interface automatically  -->
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        **<property name="basePackage" value="org.packagename.dao" />**
        <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory"/>
    </bean>