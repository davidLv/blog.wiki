IDEA在编译发布的时候默认不会将src/main目录中的xml文件打包进包里，我们可以通过修改pom.xml文件添加build resources的方式发布src/main下面的资源文件：

`<resources>  
  <resource>  
    <directory>src/main/java</directory>  
    <includes>  
      <include>**/*.xml</include>  
    </includes>  
    <filtering>false</filtering>  
  </resource>  
</resources> `
