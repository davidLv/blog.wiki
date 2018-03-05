出现这个问题的具体原因一般有以下两点：

1.在授权的部分我们一般是通过使用自己的login action进行http basic的方式进行授权，而我们在使用Spring Security的时候只对外暴露了登陆的这个接口，就是说其它的接口都在Spring Security的保护范围内了，包括/oauth的接口。

2.在通过1的post方式授权通过之后使用/oauth/authorize?grant_type=password&username=user&password=pwd&client_id=app&response_type=code&redirect_uri=http://localhost的方式进行授权，这样是可以的，但是在接下来通过post方式向/oauth/token这个接口获取access_token的时候，会发现这个时候authentication用的并不是前面授权通过的那个authentication，而是使用的匿名登陆的那个authentication，这样前面的authentication就无法正常使用，也会因此而得到401 authentication is required。



我们可以通过如下的方式解决这个问题 ，在AuthenticationServerConfig这个配置中，启用AuthenticationServerSecurityConfiguration的allowFormAuthenticationForClients允许client使用form的方式进行authentication的授权，具体可以参考如下代码：

`@Override  
public void configure(AuthorizationServerSecurityConfigurer oauthServer) throws Exception {  
    //enable client to get the authenticated when using the /oauth/token to get a access token  
    //there is a 401 authentication is required if it doesn't allow form authentication for clients when access /oauth/token  
    oauthServer.allowFormAuthenticationForClients();  
}  `
