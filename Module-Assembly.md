In this section, We will talking about modular assembly. Using the modular assembly, the service is convenient. It's even better when those pieces aren't aware of each other, so that someone can assemble an application from the various independent parts.

## 自由组装方式
自由组装方式是一种高定制性的方式，可以在当前模块任意加不同类型的层。

* **组装简单模块**

```objc
@implementation BDJLoginRouting

// 组装普通模块
XF_InjectModuleWith_Act([BDJLoginActivity class],
						[BJDLoginPresenter class],
						[BDJLoginInteractor class],
						[BDJLoginDataManager class])
@end
```
* **组装带自定义导航栏的模块**

```objc
@implementation BDJLoginRouting
// 组装带导航控制器模块
XF_InjectModuleWith_Nav([BDJNavgationController class],
						[BDJLoginActivity class],
						[BJDLoginPresenter class],
						[BDJLoginInteractor class],
						[BDJLoginDataManager class])
@end
```

* **组装XIB或StoryBoard界面模块**

```objc
@implementation BDJLoginRouting
// 组装带导航控制器模块
// 使用字符串符号加载视图
// xib方式: x-xibName[-activityClass]
// Storyboard方式: s-storyboardName-controllerIdentifier
XF_InjectModuleWith_IB(@"x-BDJLoginActivity",
						[BDJLoginActivity class],
						[BJDLoginPresenter class],
						[BDJLoginInteractor class],
						[BDJLoginDataManager class])
@end
```
## 全自动组装方式
这是一个智能检测当前模块成份的方式，使用更简单、编码更快、更直观的方式，内部使用了框架模块解析引擎。

* **快速组装模块**

	使用这种方式时，要注意当前模块的所有层有一个统一的`组件名`。

```objc
@implementation BDJIndexTabRouting

XF_AutoAssemblyModule_Fast

@end
```

* **组装带自定义导航栏的模块**

	使用这种方式时，要注意项目里有自定义导航栏，并且类名以项目前辍+`NavigationController`，如：`BDJNavigationController`。

```objc
@implementation BDJIndexTabRouting

XF_AutoAssemblyModuleWithNav_Fast

@end
```
* 组装XIB或StoryBoard界面模块
	
	这里的格式和自由组装方式一致。

```objc
@implementation BDJIndexTabRouting

XF_AutoAssemblyModuleFromIB(@"x-BDJIndexTabActivity")

@end
```

* **组装共享模块**
	
	为什么会有共享模块？什么是共享模块？由于乐高里的模块创建后添加到内部运行容器都是单例，为了能够创建多例模块功能，框架提供了共享模块解决方案。我们知道，在乐高世界里，一个路由Routing即一个模块，想要复用一个模块，可以通过创建一个不同名的路由Routing，然后组装进想要分享的模块子层，不过框架已经提供了方便使用的宏。
	
	例如多种类型帖子子页面就需要共享模块，它们的业务逻辑都一样（除了需要一个类型的判断），正好就可以根据当前模块名来判断，获取当前模块名详见 [Module Manager](https://github.com/yizzuide/XFLegoVIPER/wiki/Module-Manager#%E8%8E%B7%E5%BE%97%E5%BD%93%E5%89%8D%E6%A8%A1%E5%9D%97%E5%90%8D) 章节。
	
```objc

// 能用帖子模块
@implementation BDJPostRouting

XF_AutoAssemblyModule_Fast
@end


// 视频帖子模块
@implementation BDJVideoPostRouting	
// 使用其它模块组件成份，使当前路由只是这个模块的壳
XF_AutoAssemblyModuleFromShareModuleName(@"Post")
@end

// 音频帖子模块
@implementation BDJVoicePostRouting

// 使用其它模块组件成份，使当前路由只是这个模块的壳
XF_AutoAssemblyModuleFromShareModuleName(@"Post")
@end
```

