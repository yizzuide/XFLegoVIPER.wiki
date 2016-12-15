In this section, we will have much stuff to talk you that include URL Component, URL Route, parameter transmission and mix ViewController together. That all components to UI Bus.

## 组件注册
组件注册用于使用URL组件跳转方式来做界面跳转（乐高的模块跳转），这是乐高基于当前移动流行的组件开发的一种实现方式，同时也是用来管理解决乐高模块耦合的一种方式，还有一大好处是可以使页面到页面的跳转更清晰，推荐大家使用！

### 通用方法
这种方式是：`URL + 组件名`, 即一个组件名对应一个访问的URL。

```objc
// 注意组件名首字母要大写
[XFURLRoute register:@"bdj://indexTab" forComponent:@"IndexTab"];
[XFURLRoute register:@"bdj://indexTab/publish" forComponent:@"Publish"];
```

### 常用方法
由于URL路径的最后一个路径就是组件名，所有可以使用快速初始化方式：

```objc
[XFURLRoute register:@"bdj://indexTab"];
[XFURLRoute register:@"bdj://indexTab/publish"];
```

更快的初始化URL列表：

```objc

// 使用自定义类封装起来
@implementation BDJAppURLRegister

+ (void)urlRegister
{
    [XFURLRoute initURLGroup:@[
                                 @"bdj://indexTab", // Tab主UI框架页
                                 @"bdj://indexTab/publish", // 发布作品
                                 @"bdj://friendTrends/friendsRecomment", // 推荐朋友
                                 @"bdj://userCenter/signIn", // 登录
                                 @"bdj://essence/recommendTag", // 推荐标签
                                 @"bdj://essence/post/postPictureBrowse", // 浏览大图
                                 @"bdj://essence/post/postComment", // 帖子评论
                                 @"bdj://me/web"
                                 ]];
}
@end
```

## URL路径检测
当项目完全以乐高VIPER方式编写时，可以启用URL路径检测功能，内部会对乐高模块关系路径检测，用于检测路径名的正确性及路径层级的正确性：

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
    // 可选开启模块追踪log
    [XFRoutingLinkManager enableLog];
    // 注册APP的所有URL
    [BDJAppURLRegister urlRegister];
    // 可选开启URL路径验证
    [XFURLRoute enableVerifyURLRoute];
    // 根据URL显示组件
    XF_ShowURLComponent2Window_Fast(@"bdj://indexTab")
    return YES;
}

```

## 组件跳转
### 模块间跳转和模块到控制器的跳转
这种情况适用于乐高模块间的跳转，也适用于模块到控制器的跳转，下面Push方式：

```objc
@implementation BDJPostRouting

// 组装模块
XF_AutoAssemblyModule_Fast

// 跳转组件
- (void)transition2PostComment
{
    XF_PUSH_URLComponent_Fast(@"bdj://essence/post/postComment")
}
@end
```

使用Present方式：

```objc
@implementation BDJPostRouting

// 组装模块
XF_AutoAssemblyModule_Fast

// 跳转组件
- (void)transition2PostPictureBrowse
{
    XF_Present_URLComponent_Fast(@"bdj://essence/post/postPictureBrowse")
}
@end
```

自定义跳转方式：

```objc
@implementation BDJIndexTabRouting

// 组装模块
XF_AutoAssemblyModule_Fast

// 跳转组件
- (void)transition2Publish
{
    // 自定义跳转 （Publish组件为控制器）
   [self.uiBus openURL:@"bdj://indexTab/publish" withTransitionBlock:^(__kindof UIViewController *thisInterface, __kindof UIViewController *nextInterface, TransitionCompletionBlock completionBlock) {
       // 使用不带动画的方式
       [thisInterface presentViewController:nextInterface animated:NO completion:completionBlock];
   } customCode:nil];
}
@end
```

### 控制器到模块的跳转
如果想从旧项目的页面跳转到使用乐高写的新页面，可以使用`XFUIBus`头文件里提供的宏：

```objc
#import "BDJPublishViewController.h"
#import "XFUIBus.h" // 导入头文件

@implementation BDJPublishViewController
// 点击功能按钮时
- (void)doFunAction:(UIButton *)target
{
    // 先显示退出动画
    [self cancelWithCompletionBlock:^{
        switch (target.tag) {
            case BDJPublishTypeWords:
            // 使用Present方式
                XF_PresentFromMVx_URLComponent_Fast(@"bdj://indexTab/publish/publishContent")
                break;
            default:
                break;
        }
        [self dismissViewControllerAnimated:NO completion:nil];
    }];
}
@end
```

