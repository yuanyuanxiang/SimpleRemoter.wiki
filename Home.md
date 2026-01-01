# 软件介绍

![UI](https://github.com/user-attachments/assets/e7dbea7e-2617-47fa-a9c8-de440aa158b3)

本程序是一款远程协助软件：具备终端管理、进程管理、窗口管理、桌面管理、文件管理、语音管理、 视频管理、服务管理、注册表管理、键盘记录、代理映射、虚拟屏幕等功能。
原始程序基于Ghost，经过作者的长期改良与优化，稳定性和效率位于非商业开源远控程序之前列。

**郑重声明**：此程序仅限于学习和技术交流用途，使用者本人需对自己使用该软件产生的后果负责。用户应遵守相关法律法规，并负责任地使用本软件。开发者对任何因使用本软件产生的损害不承担责任。

---

# 系统架构

![Architecture.jpg](./res/Architecture.jpg)

此程序（自v1.1.1）采用2层架构：
- （1）.由超级用户分发并管理主控程序；
- （2）.各个主控程序分别控制一些计算机。

这个架构具有下述特点：
- 借助于下层的主控程序作跳板，超级用户可以对整个系统中任何计算机进行控制；
- 不同的主控程序（Master 1,2,3等）所管理的计算机之间不能乱连，即主控程序只能控制由其本身生成的控制端；
- 由超级用户管理主控程序的授权。

具体地讲，您必须修改程序中的密码哈希值，亲自编译此远程控制软件，此时，您将取得超级用户的权限（因为只有您知道密码）。

然后，通过“生成主控”的功能，您可以给其他用户分发主控程序，每个主控程序都需要设置密码，建议只分发程序，而不要分享主控程序的密码。
不过，即使您将主控程序的密码（不是您超级用户密码）分发给用户，即使用户可以自由复制主控程序到多个电脑上，每个主控程序在生成时需要设置
最大“使用天数”，一旦程序到期，则主控程序就失效了。因此，建议设置一个较长的时间，在生成“口令”时可以设置较短的有效期。
主控程序到期了，可以通过菜单按钮在线更新新的“口令”，来延长使用时间。

注意，到期指的是口令到期，可以申请新的口令来继续使用主控程序；而失效，则意味着必须生成新的主控程序，替换掉失效的程序。
如果要替换主控程序，务必在生成主控程序时输入此前所输入的密码，否则已经接入的终端电脑无法控制。

---

# 使用方法

自v1.0.8起，操作发布版本的程序需要获得授权。新编译的程序有14天试用期，过期之后需输入“口令”解锁程序。请凭借"序列号"向管理员申请口令。
此逻辑的引入可以将大部分毫无编程经验的小白阻挡在外，如果只想体验此远程控制程序，作者认为使用v1.0.7及以前版本即可，它们和后续版本在架构上没有本质不同。
如果您对技术有兴趣，则作者认为您有足够的能力亲自编译程序。此使用方法面向亲自编译该远程控制程序的用户。

## 分发程序

![GenNewMaster](./res/GenNewMaster.gif)

主控程序硬编码了一个密码哈希。你需要根据自己的密码修改该密码哈希值，然后重新编译程序（[#91](https://github.com/yuanyuanxiang/SimpleRemoter/issues/91)）。
在“主控生成”菜单，您将生成一个新的主控程序，请通过这种方式分发主控程序，而不是将您的密码和主控程序交给别人。
从v1.0.9版本开始，主控程序仅接受由自身构建的客户端连接，其他主控构建的客户端可以连接但无法控制。这一点更改是配合上述逻辑使用的。

![GenPasscode](./res/GenPasscode.gif)

当你亲自编译程序时，你就能亲自控制程序的分发。你将生成的主控程序分发给用户，如果你信任用户，可以同时向用户分发该主控程序的密码（不是你的密码）。
用户在“生成服务端”对话框能够获得一个和机器绑定的唯一“序列号”，如果用户知道主控程序的密码，他可以自行授权，拷贝主控程序到其他电脑，但不能生成新的主控程序。
否则，用户需要凭借此序列号申请“口令”。您通过在“生成口令”对话框输入该序列号、授权信息和密码，即可得到该用户的“口令”。
口令一旦输入成功，就会保存在配置文件中，请使用者妥善保管该配置文件。尝试修改配置文件中的授权信息或者修改计算机日期来延长使用期限是不可能的。

## 生成程序
主要有3种方式，以V1.0.9版本为例：

* TestRun: "磁盘DLL"运行方式依赖于当前目录下有`ServerDll.dll`，"内存DLL"运行方式会向主控请求DLL然后在内存执行。
* Ghost: 单个EXE，没有DLL依赖。
* ServerDll: 这是核心DLL，只要被加载即可上线。

在生成服务端时，请选择正确的架构，输入主控程序的IP（域名）或端口。截止v1.1.0，只支持输入一个上线IP（域名）。
如果TestRun或Ghost以管理员权限运行，那么写入开机启动项可能会成功，程序就会伴随计算机开机自动运行。

## 请求授权

自v1.1.1版本开始，主控程序需要授权，并且会自动连接到授权服务器，您可以联系作者请求授权。
如果对这个有意见，请使用早期版本（<v1.0.8）。自行修改和编译程序，也可以解决该问题
（参考 [#91](https://github.com/yuanyuanxiang/SimpleRemoter/issues/91)）。

作者投入了业余精力来维护、更新本软件，开源仅供学习交流之用，盈利并非主要目的。若需使用发布版本，须获得授权，需要支付一定的授权费用。

你可以自由修改代码并自行编译使用（请参考上述问题：[#91](https://github.com/yuanyuanxiang/SimpleRemoter/issues/91)），
此情况下不收取任何费用。建议用户优先尝试自行编译，或测试旧版本是否已能满足需求；如仍有需要且具备预算，可再考虑正式授权。

如已获得授权，后续发布的新版本可继续使用，且未使用完的授权时间将自动顺延至新版本。

请求授权，即表明您同意下述内容。

⚠️ 本软件**仅限于合法、正当、合规的用途**。禁止将本软件用于任何违法、恶意、侵权或违反道德规范的行为。
作者不对任何因滥用软件所引发的法律责任、损害或争议承担任何责任，并保留在发现或怀疑不当用途时拒绝或终止授权的权利。已支付的费用不退。

Starting from this version, the main control program requires authorization and will automatically connect to the authorization server. 
You may contact the author to request a license.

If you have concerns about this mechanism, please use an earlier version (prior to v1.0.8).
Alternatively, you may modify and compile the program yourself to bypass this requirement 
(see [#91](https://github.com/yuanyuanxiang/SimpleRemoter/issues/91)).

The author maintains and updates this software in their spare time. It is open-sourced solely for educational and non-commercial use; 
profit is not the primary goal.
To use the official release version, a license must be obtained, which requires payment of a licensing fee.

You are free to modify the code and compile it for your own use (please refer to the note above: [#91](https://github.com/yuanyuanxiang/SimpleRemoter/issues/91)). No fees are charged in this case.
Users are encouraged to first attempt self-compilation or test an earlier version to see if it meets their needs. 
If further functionality is required and budget is available, you may then consider obtaining a formal license.

If a license is obtained, future versions of the software can continue to be used under the same license, and any remaining license time will be automatically carried over to the new version.

 Requesting authorization signifies your consent to the following conditions.

⚠️ This software is **intended for lawful, legitimate, and compliant use only**.
Any use of this software for illegal, malicious, infringing, or unethical purposes is strictly prohibited.
The author shall not be held liable for any legal issues, damages, or disputes resulting from misuse of the software, and reserves the right to refuse or revoke authorization if improper use is discovered or suspected. No refunds for paid fees.

# 生成参数

<img width="604" height="260" alt="image" src="https://github.com/user-attachments/assets/aee44dab-f991-49a3-8b2c-c86cbb366232" />

自v1.1.3版本起，生成服务端（受控程序）支持如下参数（如果你没有看到相关参数，请使用最新版本主控程序）：

* 服务程序（受控程序类型）
1.  TestRun-磁盘DLL：TestRun程序加载其所在目录下的`ServerDll.dll`运行，`TestRun.exe`和`ServerDll.dll`需放在同一个目录。
2.  TestRun-内存DLL：TestRun程序从主控程序请求`ServerDll.dll`，主控程序通过网络将该DLL发送至TestRun，在内存执行。因此，只需要`TestRun.exe`。
3.  TestRun-注入记事本：仅限64位架构可用。TestRun将一个内存DLL加载器注入到记事本，记事本从主控程序获取核心DLL在内存执行。因此，只需要`TestRun.exe`。
4.  ghost.exe：包含`ServerDll.dll`核心功能，编译为单个程序，没有DLL依赖，单个程序即可运行。
5.  ServerDll.dll：核心模块，加载即会触发上线功能，可通过`Rundll32.exe`调用。
6.  TinyRun.dll: 通过socket请求`ServerDll.dll`的shellcode，并进行执行。
7.  ghost.exe-Windows服务：采用服务+代理架构，默认执行时将尝试安装Windows服务，并启动代理负责实际工作。**该模式解决了被控锁屏后无法远程控制的问题。**
8.  TestRun-Windows服务：同上。采用服务+代理架构，安装客户端时需要管理员权限方可成功，可在“帮助”菜单，勾选“提权安装”，安装会弹框请求管理员权限。
9.  选择文件：选择主控程序支持的文件，写入上线信息。

上述TestRun和ghost.exe，如果以管理员权限运行，则会向注册表写入开机启动项，或许能成功。请用户自行测试。上述程序有的要求主控程序正确配置“公网IP”，否则可能无法上线。**如果没有公网IP或自动识别的公网IP不准确，请修改为局域网内IP。** 这种情况只能在局域网内使用本软件。如需跨网使用，请参照主页的配置方法进行操作。

倘若采用Windows服务模式安装被控程序并且成功，被控端将以SYSTEM身份运行，具有最高权限，能在锁屏时进行远程控制，键盘记录器也能在锁屏界面工作。

* 主控IP地址

配置主控程序IP或域名（请勿输入http之类前缀），多个上线地址用英文分号分隔，最多可输入99个字符。在字符数允许范围内，上线地址个数没有限制。

* 上线端口（Port）

只可以输入一个端口，此端口即主控程序所监听的端口。自v1.1.2起，主控程序同时监听TCP和UDP，端口相同。

* 系统架构
1.  64位Windows：当前主流的Windows操作系统是64位架构，故这是默认值。
2.  32位Windows：这应该是小众需求，只有目标系统比较老旧才选择此项。当然，32位程序也可以在64位Windows运行。因此用户可以图个方便，只生成32位程序，不论是32位还是64位Windows，都可以部署。**但是，64位程序具有更好的错误处理流程，程序会更稳定。**

* 上线模式（配置多个IP时）
1.  随机上线：从多个IP地址中随机选择一个尝试上线，如果连接失败，随机选择下一个
2.  并发上线：并行向所配置的多个IP地址进行上线

* 上线协议
1.  TCP
2.  UDP
3.  HTTP
4.  随机（随机选择上述3种协议之一）
5.  KCP

**注意：除了TCP，其他上线方式没有经过广泛测试和使用，可能不稳定，会有无法上线、失控和掉线的现象发生。**

* 加密类型
1.  Shine：默认值，数据没有加密，抓包能看到数据包包头的"Shine"字段
2.  HELL：会对数据包进行抗流量分析处理，抓包无法看到数据包固定的包头，且传输的数据包经过一定的混淆

* 分组名称

可在此输入被控机器的分组名称，字符数限制为23，默认分组名称是"default"。

* 加壳

1.  无。不对受控程序进行任何加壳。
2.  UPX。对受控程序加UPX壳。
3.  SHELLCODE + AES。将受控程序转换为Shellcode（带AES混淆）并写入一个默认的加载器，所生成的程序是该加载器。
4.  PE->SHELLCODE。将所生成的文件转换为SHELLCODE，且同时还可以作为普通PE运行。

在选择“SHELLCODE+AES”后，可设置载荷类型，大致分为3种：第一种是将载荷追加到加载器尾部，此方式较便捷，拷贝程序到目标机器运行即可；第二种是将载荷写入单独的二进制文件；第三种是将载荷写入其他文件。后面2种方式均要求载荷文件放置在加载器所在目录。
