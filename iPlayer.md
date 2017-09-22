### 1. 功能介绍：
一款视频影音类app。后期还会添加交友，直播，录制发布小视频等功能。
### 2. 组件化架构：
主要分为三层：基础组件层，中间服务层和底层的业务Module层
#### 2.1 基础组件层
- 基础业务库：包括分享，登录，推送等；
- 基础服务库：封装UI组件，网络协议，图片库，视频库，数据库，异常日志等；
- 功能组件库：热修复，安全加密解密，插件；
- 公共资源库：公共资源，主题样式等。
#### 2.2 中间服务层：
提供各个Module(组件）间传递数据和通信的服务接口，组件间面向接口编程，实现完全解耦。
#### 2.3 业务Module层：
视频模块，直播模块，tv模块等。所有模块依赖于中间服务层，为实现组件化单独运行和调试，本架构参考的>[DDComponent4Android](https://github.com/luojilab/DDComponentForAndroid),应用其编译脚本，实现module之间 间接依赖的关系，在编程期间对边界代码的处理。
#### 2.4 Module层架构：
各个Module层目前可选择MVP或基于databinding框架搭建MVVM架构。

### 3. 框架选择
#### 3.1 网络框架：
android自带okhttp作为基础，结合Retrofit+RxJava+RxAndroid对其进行封装，后两者已被android引入，只是版本较低，无需依赖。支持https；
#### 3.2 rxlifecycle框架
由于RxJava的引入访问网络回调会出现内存泄露等问题，就不再花费太多精力，直接使用rxlifecycle处理；
#### 3.3 Module之间跳转通信：
Activity、Service、Broadcast间的通信和传输数据，由于Module间没有直接的compile project（...）,这里自定义Router框架，仿照ARouter,权当练手；
#### 3.4 事件总线：
EventBus或者RxBus,RxBus更为轻量级；
#### 3.5 数据库：
采用ORM框架GreenDao;
