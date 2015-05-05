#GoCourse APi Doc
##使用介绍  
工程导入gocourseApi.jar，android 4.0+
##基本格式
**请求返回ActionResEntity对象**  
    public class ActionResEntity {
        //请求是否成功
        private boolean resState;
        //请求失败，错误信息
        private String errInfo;
        //请求成功数据,失败为Null
        private Map<String,Object> data;
    }
##使用目录
[用户管理](https://github.com/crazyxu/GoCourseApi/wiki/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)  
[课程管理](https://github.com/crazyxu/GoCourseApi/wiki/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)  
[测验管理](https://github.com/crazyxu/GoCourseApi/wiki/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)  
[签到管理](https://github.com/crazyxu/GoCourseApi/wiki/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)  
