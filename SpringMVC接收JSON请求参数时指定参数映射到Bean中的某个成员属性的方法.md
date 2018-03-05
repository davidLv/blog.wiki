在使用SpringMVC的时候如果前台传过来的请求参数与Bean成员变量都采用驼峰式规范（使用@RequestBody接收的JSON请求也一样），则SpringMVC会自动将请求参数映射到Bean成员变量。

但如果前台传过来或者调用服务api的json使用下划线的变量命名方式，SpringMVC则不能自动将请求的参数映射到类的成员上，这时候可以使用如下的方法进行映射（例子代码接json请求）：

`
public class User {  
      
  
    @JsonProperty("user_name")  
  
    private String userName;  
      
    //将role映射到Role对象  
    @JsonProperty("user_role")  
    private Role role;  
  
    public Role getRole() {  
        return role;  
    }  
  
    public void setRole(Role role) {  
        this.role= role;  
    }  
  
    public String getUserName() {  
        return userName;  
    }  
  
    public void setUserName(String userName) {  
        this.userName= userName;  
   }  
}  
`