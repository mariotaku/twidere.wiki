###GTAP###

假设 "mygtap" 是你的应用ID。

REST Base URL 设定为 https://mygtap.appspot.com/api/1.1/ （不要丢了末尾的 "/" ！）

GTAP 只支持基本的功能，所以你不需要设定其他API地址，即使设定了也没用。

认证方式选择 "Basic" 。

###twip T 模式###

**twip4与Twitter API 1.1不兼容！**

假设 "https://example.com/twip/" 是你的twip地址。

REST Base URL 设定为 "https://example.com/twip/t/" （不要丢了末尾的 "/" ！）

OAuth Base URL 设定为 "https://example.com/twip/t/oauth/" （不要丢了末尾的 "/" ！）

认证方式选择 "OAuth" 。

###twip O模式###

<del>**twip4与Twitter API 1.1不兼容！**</del>
**请更新到[twip](https://github.com/yegle/twip)最新版**

假设 "https://example.com/twip/o/your_name/" 是你获得的API地址。

REST Base URL 设定为 "https://example.com/twip/o/your_name/1.1/" （不要丢了末尾的 "/" ！）

twip O 模式只支持基本的功能，所以你不需要设定其他API地址，即使设定了也没用。

认证方式选择 "twip O mode" 。

###[jtapi](https://github.com/mariotaku/jtapi)###

* 去 Google Appengine 用 Google Account 账户登录，申请一个新的 app。别的不用管。假设 "https://myjtapi.appspot.com/" 是你的API地址。

* 可能需要 Oracle 的 [JDK](http://jdk8.java.net/download.html)，因为我有，所以也没卸载了给你确认下。

* 下载并解压 [appengine-java-sdk](https://developers.google.com/appengine/downloads#Google_App_Engine_SDK_for_Java)

* 下载 @mariotaku 小朋友的 [jtapi](https://github.com/mariotaku/jtapi)，到 [Github](https://github.com/mariotaku/jtapi) 页面，点击左边的 zip 按钮。

* 解压。把 war 复制到 appengine-java-sdk 解压的那个文件夹。

* 用纯文本编辑器编辑 war/WEB-INF/appengine-web.xml，将 jtapitest：

        <application>jtapitest</application>

修改为你申请的 app 名称。（注：纯文本编辑器，Windows 下就是 e text editor 或者 ultraedit。不是记事本）

* 然后打开开始菜单 - 运行 - 输入 “cmd.exe” 回车。

        cd 你解压 appengine-java-sdk 的文件夹
        ./bin/appcfg.cmd update ./war
        [输入 Google 电子邮件账户和密码]

看到 “Update completed successfully.” 你就成功了。

* 打开 你的 app 名称.appspot.com，里面的前两个：

        Rest Base Url：http://api.你的 app 名称.appspot.com/1.1/
        Oauth Base Url: http://api.你的 app 名称.appspot.com/oauth/

* 手机打开 twidere，点右上角的扳手，“网络”。勾选“忽略 ssl 错误”和“TCP DNS 查询方式”。

* 点击自定义主机映射，第一行写“appspot.com”，第二行写“www.google.com”。

* 回到 twidere 首页，点击硬盘图标，大大的 REST Base URL 输入第一个带 1.1 的那个，点击“高级”，Oauth Base URL 输入第二个带 oauth 的那个。

* 输入推特用户名和密码，点击登录。