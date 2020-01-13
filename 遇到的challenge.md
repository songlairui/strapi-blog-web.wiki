> 代码过程中，有停顿的地方

1. 登陆状态如何管理
   需求：
     - 访问每个页面时，正确的显示用户身份状态
       - 兼容 ssr
       - 浏览器端跳转
       - 页面首次打开，服务端渲染
       - 用户登入/登出
 
   当前方案：使用 Context + useContext + hoc 适用

1. strapi github provider 的应用
     - github 添加应用 redirect到前端
       - 配置参数时，callback url的限制是什么？
    当前：
      后端api，通过 traefik 为 strapi 添加了前缀 /api_blog/connect/github
              请求 `/api_blog/connect/github`, 服务端自身认为是 `connect/github`
      github 服务器接收到的referer为 `connect/github`， 成功后跳转到`connect/github?code=xxx`
      前端接收到 `connect/github?code=xxx` 进行后续处理
    小结：
       发送的api和接收到的api经过反向代理的处理，有变得不一致。

1. strapi 更新依赖包，运行错误
   场景：有graphql插件的基础上添加了documentation，启动失败，无法服务。
   解决：
     [降级]
     删除 graphql 插件，删除 documentation 插件

