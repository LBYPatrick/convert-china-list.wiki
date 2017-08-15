[![Build Status](https://travis-ci.org/LBYPatrick/convert-china-list.svg?branch=master)](https://travis-ci.org/LBYPatrick/convert-china-list)


# 简介
将[felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)或者[gfwlist](https://github.com/gfwlist/gfwlist)来转换成给Bind/Shadowrocket/Shadowsocks-Windows/SwitchyOmega(目前仅支持自动指向shadowsocks代理，以后会改进)配置的小工具，配有已经转换好的开袋即食版本。

## 使用方法 （转换小工具）

这个转换器现在有两种姿势来用：

- 控制台伪界面版 （真正的界面嘛...我还在考虑是用WPF还是React写，选择困难症患者一名）
- 命令行模式

#### 控制台伪界面版
打开在``builds``文件夹里的exe文件，然后按照提示操作（还是英文，类似[LBYPatrick/GameBooster](https://github.com/LBYPatrick/GameBooster)的语言切换功能我真的是懒得弄了）即可

导出的文件的使用方法往下看开袋即食版本的说明。

#### 命令行模式

这个方法就比较豪迈了，用法和linux的软件类似，你懂的。

```bash
          --help                             : 显示提示信息
    -s or --source-type                      : 指定源文件的类型(dnsmasq (0)? GFWList (1)?)
    -c or --convert-to                       : 指定输出文件的类型 (shadowrocket (0)? bind (1)? 
                                               shadowsocks-windows (2)? SwitchyOmega (3)?)
    -i or --input-file                       : 指定源文件。
    -o or --output-file                      : 指定输出文件
    -d or --dns                              : 指定DNS（需要在bind模式下提供此参数，因为不是每个人都用114.114.114.114，比如我）
	 
```

## 使用方法（开袋即食版）

- Bind                : 在/etc/bind/named.conf.local里面include输出的文件（需要完整路径）
- Shadowrocket        : 嘛，这个你自己可以开脑洞，可以把下载地址弄出来然后弄个二维码什么的，或者直接在Shadowrocket填下载地址也行。
- Shadowsocks-Windows : 在程序根目录替换``pac.txt``为你生成的文件（或者是开袋即食的文件）即可。
- SwitchyOmega        : ...这个直接添加情景模式然后导入PAC就行了，没多难

## 汉化
都特么是自己人，我又不是老外。

## 关于GFWList模式
感谢[tylerliu](https://github.com/tylerliu)帮我写的base64转码函数，没有这个函数的话我可能根本就做不出来这个模式。（突然发现这个软件已经超越gfwlist2pac了...）


