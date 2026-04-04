# luci-app-socat
luci-app-socat.apk文件，适用于OpenWrt 25.12.2 LTS版

### 异常处置
安装后luci中若端口转发状态为“X"，请在终端中执行以下两行命令：
```bash
# 重启官方服务
/etc/init.d/luci_socat restart
# 设置开机自启
/etc/init.d/luci_socat enable
```

### 界面截图
<img width="2209" height="856" alt="image" src="https://github.com/user-attachments/assets/f243765a-c1f5-471f-9dd3-51c278867149" />

### 致谢
引用自chenmozhijin（https://github.com/chenmozhijin/luci-app-socat）的项目，根据OpenWrt 25.12.2 LTS版源码编译的apk版本。实测功能正常。
