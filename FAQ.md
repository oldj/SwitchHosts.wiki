### Q：Windows 下以管理员权限运行，仍然不能修改 hosts？

A：可能的原因有以下几种：

  1. 电脑上的安全软件引发，比如360安全卫士、卡巴斯基等。

  可将 SwitchHosts! 添加到安全软件的受信任组，并在文件监听里设置 hosts 为排除项。
  参见 [#158](https://github.com/oldj/SwitchHosts/issues/158)。

  2. 系统保护。

  已知部分 Windows 版本（如 Windows 10 创意者版）会将 hosts 文件默认设为隐藏，限制编辑。
  可将原来的 hosts 文件删除，然后自己用编辑器建一个新文件。
  参见 [#189](https://github.com/oldj/SwitchHosts/issues/189#issuecomment-316662761)。

### Q：修改 hosts 后，Chrome 不能立刻生效？

A：Chrome 可以访问 `chrome://net-internals/`，点击右上角下拉菜单中的 `Flush sockets` ，一般可以马上生效。
参见 [#160](https://github.com/oldj/SwitchHosts/issues/160)。