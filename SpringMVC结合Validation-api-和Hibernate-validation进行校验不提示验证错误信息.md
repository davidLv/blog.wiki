一般这个情况全因为在所校验的Bean后面并没有紧跟BindingResult这个参数，请参考如下代码：



[java] view plain copy
public String login(@Validated @ModelAttribute("user") User user, BindingResult errors)  