## 相关文档

- [uni-app](https://uniapp.dcloud.net.cn/)
- [uni-app x](https://doc.dcloud.net.cn/uni-app-x/)
- [HbuilderX](https://www.dcloud.io/hbuilderx.html)
- [开发者后台](https://dev.dcloud.net.cn/pages/app/list)

## 新建项目
![alt text](image-7.png)

### uni-app 和 uni-app X 区别：
- **uni-app（老版）**

App 端：WebView(.vue)/Weex(.nvue) 渲染，JS 代码跑在 V8/JSC 引擎，靠**JSBridge**和原生通信，属于 Web 套壳 App； 页面文件：`.vue`，Vue2/Vue3 都支持；

- **uni-app X（新版）**

App 端：**UVue 原生渲染**，无 JS 引擎，逻辑用**UTS 强类型语言**直接编译成 Kotlin（Android）、Swift（iOS）、ArkTS（鸿蒙），真正原生 App； 页面文件：`.uvue`后缀，仅兼容Vue3； 禁用 plus.xxx，全部 uni.xxx；

---

| 判断点 | 传统 uni-app（老版） | uni-app X |
|--------|----------------------|-----------|
| manifest.json | 无 `uni-app-x` 字段 | 顶层有 `"uni-app-x":{}` |
| 文件后缀 | `.vue`、可能有`.nvue` | `.uvue`，无nvue；脚本会出现 `<script lang="uts">` |
| plus API | App端大量使用`plus.xxx` | 完全禁用plus |
| 条件编译 | `#ifdef APP-PLUS` 注释宏 | 运行时平台判断 `uni.getSystemInfoSync()` |
| 页面语法 | Vue2/Vue3双支持，文字可不套text | 仅Vue3 setup，文字必须`<text>`包裹 |
| 原生调用 | plus模块 / 5+Runtime | UTSAndroid/UTSiOS 直接调系统 |
| 新建页面 | 默认新建 `.vue`，可选`.nvue` | 默认新建 `.uvue` |


### 新建 uni-app 项目和 5+App 项目区别：

- 技术栈‌：uni-app 强制使用 ‌Vue.js；5+App 使用传统 ‌HTML+CSS+JS‌ (.html 入口)。
- API 调用‌：uni-app 主用 uni.xxx 通用 API（底层兼容 5+）；5+App 直接调用 plus.xxx 原生 API。
- 跨端能力‌：uni-app 一套代码编译至 ‌iOS/Android/H5/多端小程序‌；5+App ‌仅能打包为 App‌。


## 构建配置

`manifest.json`

![alt text](image-10.png)

## 插件

1.菜单 => 工具 => 插件安装

安装的是【HBuilderX 编辑器本身】的插件，作用于整个软件，所有项目生效


2.插件市场

![alt text](image-11.png)
会导入到 uni_modules 中。

---

|项目|node_modules(npm)|uni_modules (uni插件规范)|
|---|---|---|
|安装方式|npm install|HBuilderX 插件市场一键安装|
|组件自动扫描 easycom(autoscan)|❌ 默认不支持 autoscan 自动扫描；可手动写custom正则实现easycom自动引入|✅ 支持 autoscan自动扫描；目录符合规范无需手写custom规则|
|是否需要手动配置 easycom|Vue组件库一般需要手动在pages.json编写custom正则；纯JS工具库不需要|不需要手写custom easycom配置，autoscan=true开箱生效|
|原生插件 (aar/framework/UTS)|❌ 不支持，放这里打包无效|✅ 支持；manifest识别、编译进基座|
|git提交|一般.gitignore忽略，协作要重新 install|✅ 目录提交进 git，直接可用|
|导入写法|`import xx from 'pkgname'`|组件直接写标签；js用 `@/uni_modules/xxx/...`|
|兼容性风险|⚠️ web npm库容易带window/document，App / 小程序报错|插件市场一般经过跨端适配；但也要看插件说明|

## 云函数
1.在HBuilder X，右键项目根目录，创建uniCloud云开发环境-阿里云，项目根目录会自动生成 uniCloud -> cloudfunctions 目录

2.右键 uniCloud -> 关联云服务空间

3.右键 cloudfunctions 新建云函数，函数名例如 hello，HBuilderX 自动生成模板 `index.js`
```
'use strict';
/**
 * 云函数 hello
 * @param {Object} event 前端传过来的参数
 * @param {Object} context 运行上下文
 */
exports.main = async (event, context) => {
	console.log('云函数收到前端参数：', event);

	let { name } = event;

	// 返回数据给客户端
	return {
		code: 200,
		msg: '云函数调用成功',
		data: {
			helloWord: `你好 ${name}！这是来自云函数的返回`
		}
	}
}
```

4.右键云函数文件夹`hello` → 上传部署

5.前端调用云函数
```
let res = await uniCloud.callFunction({
    name: 'hello',
    data: {
        name: 'xx'
    }
})
console.log("云函数返回结果", res.result);
```

6.环境变量

云端环境变量：网页后台设置，本地模拟器拿不到；只有【**切换连接云端云函数**或**正式发布**】后可以拿到；

本地环境变量：右键云函数(hello) -> 配置云函数环境变量填写本地值；仅 HX 本地模拟器用，**不会上传云端**；.env 不要提交 git；

都是 process.env.KEY 获取。

## 运行

### 运行到浏览器

运行 - 运行到浏览器

### 运行到微信小程序

运行 - 运行到小程序模拟器 - 微信开发者工具

### 运行到Android模拟器

1. 下载Android Studio

2. 创建模拟器 (Virtual Device Manager)，运行模拟器

![alt text](image-3.png)

3. HBuilderX - 运行 - 运行到手机或模拟器 - 运行到Android App基座（先安装App真机运行插件，才有这个选项）

![alt text](image-2.png)

### 运行到Android真机

https://uniapp.dcloud.net.cn/tutorial/run/run-app.html

制作自定义调试基座 => 运行到Android App基座，选择刚才打的自定义基座

备注：引入原生(市场)插件必须使用自定义基座。

### 运行到iOS模拟器

https://uniapp.dcloud.net.cn/tutorial/run/installSimulator.html#ios

1.Command Line Tools 绑定 Xcode

```
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```
2.列出模拟器列表

```
xcrun simctl list devices
```
3.运行

uni-app => 运行 => 运行到手机或模拟器 => 运行到iOS 模拟器 App 基座
![alt text](iOS1.png)

### 运行到iOS真机

1. 安装itunes连接真机

2. 制作自定义基座

运行 - 运行到手机或模拟器 - 制作自定义调试基座 - 选择iOS(ipa包)

![alt text](image-5.png)

3. HBuilderX - 运行 - 运行到手机或模拟器 - 运行到iOS App基座

![alt text](image-4.png)

选中上一步骤生成的基座。


## 发行

### 发布为h5

发行 - 网站-PC Web或 手机 H5
打包文件目录：unpackage\dist\build\web


### 发布微信小程序
1. 配置微信开发者工具路径（工具-设置）

    ![alt text](image-1.png)
2. 微信小程序开启服务端口

    ![alt text](image.png)
3. (HBuilderX)mainfest.json -> 微信小程序配置 -> 填写AppId
4. (HBuilderX)发行 - 小程序-微信
5. 微信开发者工具 “上传”

### Android云打包

<!-- 
Android平台签名证书(.keystore)生成指南：
https://ask.dcloud.net.cn/article/35777 
-->

发行 => 原生App云打包

![alt text](image-6.png)

使用云端证书打包时DCLOUD开发者后台会自动创建证书。

![alt text](image-8.png)

包所在目录：/unpackage/release/apk/__UNI__1BB5B53__20260918173349.apk

### iOS云打包
申请ios证书教程：https://ask.dcloud.net.cn/article/152

![alt text](image-9.png)

---
Apple开发者后台(证书、描述文件、设备 UDID 管理): https://developer.apple.com/account/

苹果上架后台：https://appstoreconnect.apple.com/

## HBuilderX模式和CLI模式对比
| 对比项 | HBuilderX可视化模式 | CLI（Vite）模式 |
| ---- | ---- | ---- |
| 启动方式 | HBuilderX菜单：运行 → 运行到浏览器/基座 | 命令行：`npm run dev:h5`、`npm run dev:app` |
| 编辑器 | 必须用HBuilderX（核心） | 编辑器自由：VSCode、WebStorm都可以 |
| Sass/scss编译 | 依赖HX插件市场的 `dart-sass编译` 插件，**项目不用装sass包** | 需要项目本地安装 `npm i sass -D`，没有HX插件 |
| 环境变量 NODE_ENV | 运行=development，发行=production，**HX自动注入**；不支持直接`.env`系列文件，自定义环境麻烦 | 命令行自由控制，搭配`cross-env`、`.env/.env.staging`，多环境非常灵活 |
| 依赖管理 | 大部分编译能力内置，node_modules很干净；只放你自己装的uni_modules/npm包 | 所有编译依赖都在项目node_modules，依赖多、体积大 |
| uni_modules | 原生完美支持，插件市场一键导入组件 | 支持uni_modules，但配置需要额外处理 |
| 自定义基座/云打包 | 界面上点菜单，可视化操作，简单 | 命令行打包，或者配置manifest后用HX打包，配置成本更高 |
| 调试 | HX自带控制台、真机热更新、日志面板 | 靠浏览器devtools、vscode调试插件 |
| 工程化配置 | 支持，但麻烦，很多工程化生态对HX适配一般 | 天生适配前端工程化，ESLint、Prettier、GitHooks、i18n Ally等开箱即用 |
| `.env`环境文件 | ⚠️ 原生不友好，不推荐用 | ✅ 标准支持，前端团队主流方案 |
| 学习上手成本 | 低，适合新手，少敲命令 | 偏高，需要熟悉npm、vite |
| 跨端一致性 | 官方统一封装，坑少 | vite原生能力更强，但部分uni-app专属能力需要适配 |
| 项目迁移 | 迁移到CLI要改配置，不能直接复用 | 迁移到HX可视化模式也有适配成本 |

## 自定义调试基座和正式包区别
| 对比 | 自定义调试基座（Android / iOS） | 正式包 |
| ---- | ---- | ---- |
| 核心一句话 | 打包基座 = 装调试壳 | 正式包 = 打包成品，直接包含全部代码 |
| 热更新 | ✅ 支持，改代码即时刷新 | ❌ 不支持，改代码必须重打包 |
| 调试日志/断点 | ✅ 有，方便排错 | ❌ 无调试能力 |
| 能否上架应用商店 | ❌ 不可以（调试包） | ✅ 可以 |
| 使用场景 | 日常开发、反复调页面、调原生插件/推送/分享 | 最终验收、打包发给客户、提交上架 |
| 打包频率 | 一次打包，反复写代码 | 每次修改都要重新打包 |
| 运行逻辑 | 先打包安装基座（壳），再执行【运行到App基座】推送项目代码进去跑 | 打包完成后，包内自带完整项目代码，安装即可直接打开使用 |
| Android额外区别 | Android 还有【标准基座】，DCloud预制好，不用自己打包证书，直接USB调试；只有用到自有包名/微信SDK/原生插件时才需要自定义基座 | Android正式包必须自己签名，和iOS一样 |
| iOS额外区别 | iOS没有免费标准基座，想要真机调试，**只能自己打包自定义基座 + 苹果开发者证书** | iOS正式包同样依赖苹果开发者证书 |


<!--
掘金教程参考：

https://juejin.cn/post/7392535991973511219?searchId=20260811112141318A43FE6558DCBCB2C8

https://juejin.cn/post/7426916970661281802?searchId=202608261705422EBAF93C97C87C285713
-->
