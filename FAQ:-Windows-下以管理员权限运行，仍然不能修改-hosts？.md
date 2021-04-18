### 问题：

Windows 下以管理员权限运行，仍然不能修改 hosts？

### 解答：

可能的原因有以下几种：

1. 电脑上的安全软件引发，比如360安全卫士、卡巴斯基等。

可将 SwitchHosts! 添加到安全软件的受信任组，并在文件监听里设置 hosts 为排除项。

参见 [#158](https://github.com/oldj/SwitchHosts/issues/158)。


2. 系统保护。

已知部分 Windows 版本（如 Windows 10 创意者版）会将 hosts 文件默认设为隐藏，限制编辑。

可取消原来的 hosts 文件的只读属性，如果仍然无法写入，可在右键菜单中为当前用户添加编辑权限。

参见 [#189](https://github.com/oldj/SwitchHosts/issues/189#issuecomment-316662761)。