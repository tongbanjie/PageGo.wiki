## init
init方法接受一个对象，并用这个对象内的参数初始化单页面，参数有
1. pageList, 页面组件引用配置, 必需
2. noHashRouter, 不使用hash路由，默认使用hash路由，如果配置为true，则使用正常路由。
3. pageWillSwitch和pageDidSwitch, 这是两个周期函数，分别定义了页面将被渲染和页面已经被渲染完成两个事件。
4. globalProps, 页面全局props, 这是一个对象，pagego会将这个对象的属性映射到每个页面的props上，例如定义的globalProps是{api:'/api'}, 那么你可以在每个页面中这样使用this.props.api; 另外globalProps的属性优先级低于页面间传值的props。
5. initContext, React Context的初始状态，当设置此值时页面组件将会使用Context模式，详情见Context章节。
6. baseUrlWithoutProtocol, 如果你的网页入口只有一级域名, 后续页面仍然是带有具体项目名的，那么需要在这里设置你带有项目名的baseurl，这个设置不需要protocol也不需要"//"符号，例如"m.xxx.com/abc"。
7. Connector, Provider, store，redux模式所需的三个参数