### Q：Windows 下以管理员权限运行，仍然不能修改 hosts？

A：可能是电脑上的安全软件引起的，比如360安全卫士、卡巴斯基等。
可将 SwitchHosts! 添加到安全软件的受信任组，并在文件监听里设置 hosts 为排除项。
参见 [#158](https://github.com/oldj/SwitchHosts/issues/158) 。