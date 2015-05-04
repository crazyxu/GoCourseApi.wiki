## 用户管理
`class:UserManager`
### 用户注册
    method:userReg
    params:email(String);pwd(String)
    return:ActionResEntity

栗子:  
`ActionResEntity resEntity= new UserManager().userReg("3844545014@qq.com", "123456");`  
***
### 用户登录
    method:userLogin
    params:userName(String);pwd(String)
    return:ActionResEntity
栗子:  
`ActionResEntity resEntity= new UserManager().userLogin("384454501@qq.com", "123456");`  
`ActionResEntity resEntity= new UserManager().userLogin("384454501@qq.com", "123456");`  
`ActionResEntity resEntity= new UserManager().userLogin("384454501@qq.com", "123456");`