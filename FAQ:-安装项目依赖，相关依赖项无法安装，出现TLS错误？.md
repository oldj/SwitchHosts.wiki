### 问题：
安装过程出现：Client network socket disconnected before secure TLS connection was established


### 解答：
>味道不好那就换一家。

任何网络因素造成的味道不好（未知问题）优先尝试换一家（镜像），别怕出错，请多搜索提高准确率很重要。


### 尝试解决
npm
```sh
$ # 为npm设置环境变量electron_mirror为国内镜像站
$ npm config set electron_mirror https://npm.taobao.org/mirrors/electron/
$ npm config set registry https://registry.npm.taobao.org
$ npm config set disturl https://npm.taobao.org/dist
```


### 附加信息
[SwitchHosts#518](https://github.com/oldj/SwitchHosts/issues/518)