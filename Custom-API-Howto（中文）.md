###GTAP###

假设 "mygtap" 是你的应用ID。

REST Base URL 设定为 https://mygtap.appspot.com/api/1/ （不要丢了末尾的 "/" ！）

Search Base URL 设定为 https://mygtap.appspot.com/search/ （不要丢了末尾的 "/" ！）

GTAP 只支持基本的功能，所以你不需要设定其他API地址，即使设定了也没用。

认证方式选择 "Basic" 。

###twip T 模式###

假设 "https://example.com/twip/" 是你的twip地址。

REST Base URL 设定为 "https://example.com/twip/t/1/" （不要丢了末尾的 "/" ！）

Search Base URL 设定为 "https://example.com/twip/t/" （不要丢了末尾的 "/" ！）

OAuth Base URL 设定为 "https://example.com/twip/t/oauth/" （不要丢了末尾的 "/" ！）

现在的twip似乎不支持图片上传，所以你没必要修改 Upload Base URL。

认证方式选择 "OAuth" 。

###twip O模式###

假设 "https://example.com/twip/o/your_name/" 是你获得的API地址。

REST Base URL 设定为 "https://example.com/twip/o/your_name/" （不要丢了末尾的 "/" ！）

Search Base URL 设定为 "https://example.com/twip/o/your_name/" （不要丢了末尾的 "/" ！）

twip O 模式只支持基本的功能，所以你不需要设定其他API地址，即使设定了也没用。

认证方式选择 "twip O mode" 。

###[jtapi](https://github.com/mariotaku/jtapi)###

假设 "https://myjtapi.appspot.com/" 是你的API地址。

当你把jtapi部署到云之后，打开这个API地址，你会看到一个简要的Twidere的设定说明。

----------
*你可能需要启用“设定” - “网络” - “忽略SSL错误”。*