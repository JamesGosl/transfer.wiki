
***
# TransferDos 使用教程

* 该项目是在GitHub 上开源的
* 下载完后解压 **TransferDos** 有两个文件 `*.properties` 是配置文件 `*.jar` 是程序文件
* 其中配置文件有五个配置 只修改`transfer_home`就可以了 其他的默认即可
* `transfer_home` 是传输文件目录 (发送文件的目录 或者 接受文件的目录)

***
# 测试一下 
## Server
1. 配置`transfer_home` 改为发送文件的文件夹(记得将 \ 改为 \\ )
1. 启动服务 `java -jar transfer-dos-1.0.0.jar server 文件名称`  (transfer-dos 文件夹下操作)

## Client
1. 配置`transfer_home` 改为接受文件的文件夹(记得将 \ 改为 \\  如果不写 就是接受文件到桌面了)
1. 启动服务 `java -jar transfer-dos-1.0.0.jar client 远端服务ip`  (transfer-dos 文件夹下操作)

***