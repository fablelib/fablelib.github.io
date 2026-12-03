# Visual Studio 2022 接入大模型

## 1.下载VS2022
## 下载地址
官网页面已经无法找到2022的下载链接了。用这个
```
https://aka.ms/vs/17/release/vs_community.exe
```

## 2.安装VS2022
双击vs_Community.exe，会下载安装程序，进入如下界面。
建议如非必要，不要改安装路径，有bug，影响安装VA。下面第四部会详细说这个问题。
![](./images/20261202192335.png)
圈住的地方要打钩，其他的都默认就行了

## 3.打开项目
![](./images/20261202194604.png)
直接点取消，不要升级，应该就第一次打开会这样
然后就会打开了项目，解决方案资源管理器在右下角，拉到自己熟悉的位置。
![](./images/20261202194858.png)
编译一下试试能不能用

## 4.安装VA

4.1关闭VS

4.2双击安装
![](./images/20261202201243.png)

如果你安装失败，提示如下图：
![](./images/20261202201730.png)

可能是vs2022安装的时候，改了目录，导致有bug了。
先关掉上面界面，再次点击vs_Community.exe，进入安装界面
首先弹出的是这个
![](./images/20261202192335.png)
关掉，背后还有一个界面的
![](./images/20261202202035.png)
vs2022明明已经安装并可以正常使用了，但是却无法识别出来
直接让workbuddy修复，修复了几轮才安装成功
![](./images/20261202205912.png)
但是workbuddy提示说v142没安装，所以点修改
勾选上   MSVC v142 - VS 2019 C++ x64/x86 生成工具  
忘记截图了



修复后，再次安装VA
![](./images/20261202210209.png)

![](./images/20261202210359.png)

安装成功
最好顺手打开试试是否正常，能不能编译

## 5.注册VA
关闭VS2022，将附件中的 oledlg.dll 复制到VS各个版本的主程序(devenv.exe)所在的目录.
我的目录是
```
D:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE
```

启动VS，进入VAX的配置项来输入下面的key完成注册：(扩展->VAssistX->Help->Regisiter)
![[Pasted image 20261203115100.png]]


## 6.安装codebuddy
打开VS2022，点扩展-管理扩展
搜索codebuddy，选择tencent cloud codebuddy。别选了山寨版的。

![](./images/20261202212750.png)

等下载完后，要重启，不重启VS是无法安装完成的。
关闭后自动弹出界面
![](./images/20261202214326.png)
点修改
![](./images/20261202214417.png)
再打开VS看看
![](./images/20261202214740.png)

打开codebuddy界面，点登陆

![](./images/20261202214850.png)




