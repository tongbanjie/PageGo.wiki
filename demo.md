PageGo的git仓库内准备了三份不同的[demo](https://github.com/tongbanjie/PageGo/tree/master/demo)，你可以安装他们来快速的体验PageGo!
+ 首先将所需的demo复制到你的本地目录，例如demo/normal
+ cd到本地normal文件夹通过npm i安装
+ npm run dev跑起, 打开http://localhost:8080/index.html 体验!

### Normal
normal样例包含了PageGo的诸多功能点，在这里你能比较全面的了解到PageGo具备哪些能力:
1. go方法的各种跳转方式
2. go方法的页面间传值，及该值的刷新保持能力
3. 页面state的恢复能力
4. 支持手势返回
5. 支持header和footer的布局
6. 多层级路由
7. 可以使用React Hook编写

### Context
context样例展示了PageGo是如何整合了React Context，及其使用方法
1. 首先在init方法中传入初始的initContext状态值，PageGo会自动将Conext连接到每个页面组件
2. 在页面中可以通过props取到context值
3. 在页面中通过props.setContext设置context值
4. 页面子组件中如何手动去连接Context

### Redux
redux样例展示了PageGo如何与Redux对接的，在PageGo中除非有特殊需求，建议使用Context模式管理你的状态