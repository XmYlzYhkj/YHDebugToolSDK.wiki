## 简介：YHDebugToolSDK是易惠科技有限公司iOS团队用来调试的工具包。

### 目前主要功能：

> **1、网络抓包；**

> **2、开发环境切换。**

### 1、如何引入该SDK

该SDK主要是通过CocoaPods命令导入进来的。

步骤1：
```pod 'YHDebugToolSDK```

步骤2：
podfile文件设置第三方工具包

```pod 'FLEX' , :configurations => ['Debug']```

[FLEX官网](https://github.com/FLEXTool/FLEX)

因为FLEX有使用未公开苹果API，所以只有在Debug模式下调试，否则上传新包到App Store将会被拒绝

### 2、如何使用

**2.1 网络抓包**

> 1. 第1步：打开调试主页--》选择 menu --》Network History

> 2. 第2步：开启调试模式，点击右上角设置按钮，开启模式，点击完成。

> 3. 第3步：只要app有进行网络请求，再重复上面第1步，便可查看app内的所有网络日志，及查看每次请求的具体参数与返回数据。

**2.2 网络环境切换**

设计初衷：

由于同一个项目会有不同功能模块，

而不同模块因为业务需要可能又有不同服务端域名，

为了方便各种环境测试，因此设计该功能



**功能模块环境介绍：**

每种功能模块可以设置5种环境，每种环境都可以编辑，

前面4种环境经过编辑后，
只是临时缓存，app重启后环境地址将会被还原。

第5种环境经过编辑后，
将永久缓存到本地，app重启过后依然保留。


* 1、正式环境
* 2、开发环境
* 3、测试环境
* 4、预生产环境
* 5、自定义环境

新增模块环境：

```
YHDebugToolEnvModel *modelC = [YHDebugToolEnvModel new];
modelC.productUrl = @"http:product_modelC";//生产地址
modelC.testUrl = @"http:test_modelC";//测试地址
modelC.devUrl = @"http:dev_modelC";//开发地址
modelC.moduleName = @"在线取药";//模块名称
modelC.moduleId = @"YH_modelC";//模块id,必填
[YHDebugToolManger addModuleModel:modelC];

```

获取环境Url

```
YHDebugToolEnvModel *model = [YHDebugToolManger getModuleEnvModelWithId:@"YH_modelC"];
    
return [model getCurrentEnvUrl];

```
### 显示界面

> 步骤：摇一摇--》进入功能列表页--》切换开发环境

> 1、点击即可切换环境

> 2、左滑--》显示功能菜单--》复制 与 编辑

> 3、进入编辑界面，可以编辑网址。


