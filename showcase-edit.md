

本文介绍编辑wiki的几种方法

附：github默认是使用markdown编辑器，markdown的语法也很简单。

github的wiki编辑页面，目前不支持拖拽上传图片，或者粘贴板的截图，本文会介绍如何插入图片。



### 在线编辑

1. 打开链接：https://github.com/mr-kelly/KSFramework/wiki

2. 点击 右上角的 **Editor** 进入编辑界面
3.  添加 游戏名字，url，logo，介绍等信息
4. 点击 **Save Page**，填写提交信息
5. 刷新界面就可看到修改

### clone后进行编辑

wiki地址：https://github.com/mr-kelly/KSFramework.wiki.git

1.  git clone 此 wiki 到本地
2.  **[可选]**上传游戏logo或其它游戏图片到 **images/showcase/** 目录下
3.  编辑 **Home.md**，添加游戏名字，url，Logo，介绍等信息
4.  commit 或 pull request 到此仓库

### 发给管理员编辑

当然如果你不方便编辑，或者出于其它原因，也可以把游戏相关的信息发送给管理员帮忙添加到列表中。

我的邮箱：569032731@qq.com



### 如何插入图片

Markdown插入图片格式：![图片名字](http://xxx图片地址.png)

引用网络上的图片：http://image.game.uc.cn/2018/10/15/25206197.png，示例：![仙剑奇侠传4手游](http://image.game.uc.cn/2018/10/15/25206197_.png)


引用本repo的图片地址：https://raw.githubusercontent.com/wiki/mr-kelly/KSFramework/images/showcase/你的图片名字

示例：https://raw.githubusercontent.com/wiki/mr-kelly/KSFramework/images/showcase/仙剑4-手游-logo.png