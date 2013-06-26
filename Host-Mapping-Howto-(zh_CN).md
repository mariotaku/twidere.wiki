我知道这个功能在国外基本没用，所以不写英文的Wiki了。

这个东西简单到不需要什么特殊知识，不过鉴于一些人会认为Twidere自带API，我还是在这里把它解释一下。

如果你不想改Hosts或者设备没法Root，那么这个功能可以帮助你。它的作用等同于Hosts，在这里我没必要解释Hosts的原理，所以我也没必要解释它的原理。我只说怎么用。

前往“设定”-“网络”-“自定义主机映射”。

![设定界面](https://lh3.googleusercontent.com/-zcDIeq2-Mdc/UcrpO5Aj29I/AAAAAAAACXQ/1HKCYpSBqOo/d/device-2013-06-26-211301.png])

![“设定”-“网络”界面](https://lh5.googleusercontent.com/-pW6eLqx4WUs/UcrpPf_dcRI/AAAAAAAACXc/6cekss7TzFs/d/device-2013-06-26-211318.png)

注意，你需要启用“忽略SSL错误”才能使用这个功能，因为直接通过解析到的IP连接会出现证书错误。

![添加主机映射界面](https://lh6.googleusercontent.com/-_Qnrusf0UR4/UcrpO_e5h8I/AAAAAAAACXU/uyZ4ZRETnnI/d/device-2013-06-26-211441.png)

点击右上角的“添加主机名映射”，在对话框中的“主机名”里，填写API的地址，比如“api.twitter.com”，在“地址”里填写想要映射的IP或另一个主机名。IP自己找，比如在SmartHosts里可能会有。注意这里添加的主机名是泛域名，你如果输入twitter.com，对应的IP会匹配所有twitter.com的子域名。