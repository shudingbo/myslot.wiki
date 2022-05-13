# WSL下运行npm找到window下的npm命令的问题
## 现象
WSL下安装npm 后提示，```line 3: $'\r': command not found```

## 原因
找到了window下的npm

## 解决方法
1. 查看wsl下 npm 路径 ```which npm```,我机子返回```/usr/bin/npm```
1. 编辑 ```~/.profile```文件，更改查找路径（把/usr/bin放在PATH前）
`PATH="/usr/bin:$PATH"`
1. 关闭，重启bash窗口

