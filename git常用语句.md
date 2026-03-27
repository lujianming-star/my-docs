![QQ截图20240113114719](C:\Users\K\OneDrive\桌面\QQ截图20240113114719.jpg)

## 1、提交文件

```shell
$ git add pack_name
$ git add .		# 添加所有文件
$ git commit -m "备注"
$ git push origin main
# 强制提交
git push -f origin main
```

## 2、克隆，拉取更新

```shell
$ git clone https://github.com/zehuilu/CBBA-Python.git	# 地址
$ git pull origin master 

# 克隆指定分支
git clone -b <分支名> <仓库地址>
```

## 3、初始化仓库

```shell
$ git init
```

## 4、查看提交历史

```shell
$ git log 
//以简洁的方式查看
$ git log --oneline
$ git log --author yourname		# 通过作者搜索
$ git log --grep keywords		# 通过提交关键字搜索
//按q键 退出当前窗口
```

## 5、回退版本

```shell
$ git reset HEAD^            # 回退所有内容到上一个版本  
$ git reset HEAD^ hello.php  # 回退 hello.php 文件的版本到上一个版本  
$ git  reset  052e           # 回退到指定版本
```

**HEAD 说明：**

- HEAD 表示当前版本
- HEAD^ 上一个版本
- HEAD^^ 上上一个版本
- HEAD^^^ 上上上一个版本

可以使用 ～数字表示

- HEAD~0 表示当前版本
- HEAD~1 上一个版本
- HEAD^2 上上一个版本
- HEAD^3 上上上一个版本

## 6、切换分支

```shell
# 查看所有分支
$ git branch
# 将本地主分支名定为main
$ git branch -M main

# 以下命令允许你从当前分支切换到指定的分支 <branch-name>:
$ git checkout <branch-name>

# 切换到主分支
$ git checkout main 

# 创建新分支并切换
# 例如创建一个名为 feature-branch 的新分支并切换到它
$ git checkout -b feature-branch
$ git merge	branchname 	# 将分支合并到主分支
```

## 7、删除指令

```shell
# 以下实例从暂存区和工作区中删除 runoob.txt 文件：
$ git rm -f runoob.txt 
```

### **删除远程文件（保留本地文件）**

#### **步骤 1：从 Git 仓库中移除文件**

```bash
# 移除文件（保留本地文件）
git rm --cached <文件路径>

# 如果是文件夹，加 -r 递归删除
git rm -r --cached <文件夹路径>
```

```bash
git rm --cached config/settings.ini
git rm -r --cached logs/
```

#### **步骤 2：提交更改**

```bash
git commit -m "删除远程的<文件或文件夹>（保留本地）"
```

#### **步骤 3：推送到远程仓库**

```bash
git push origin <分支名>
```

## 8、配置

```shell
# 显示当前的 git 配置信息：
$ git config --list

# 设置提交代码时的用户信息：
$ git config --global user.name "runoob"
$ git config --global user.email test@runoob.com
```



## 10、创建 git 仓库:

```
# 删除旧的git记录
rm -rf .git
```



```shell
$ mkdir blue_bridge
$ cd blue_bridge
$ git init 
$ touch README.md
$ git remote add origin https://gitee.com/lu-jianming-star/blue_bridge.git
$ git add README.md
$ git commit -m "first commit"
$ git push -u origin "master"
```

已有仓库?

```shell
$ cd existing_git_repo
$ git remote show origin # 查看当前连接仓库
$ git remote add origin https://gitee.com/lu-jianming-star/blue_bridge.git	# 连接到远程仓库
# 或者修改连接到的仓库url
$ git remote set-url origin <新的远程仓库地址>
$ git push -u origin "master"
```

```sh
#下面命令会将下次弹框的账号和密码保存起来，永久使用。
git config --global credential.helper store

#如果想要清除该账号和密码，使用如下命令：
git config --global credential.helper reset
```



### 终端设置代理

```bash
# 检查是否开启了代理
env | grep proxy
# HTTP/HTTPS 代理
export http_proxy="http://127.0.0.1:7890"
export https_proxy="http://127.0.0.1:7890"
# 设置 Git 代理（假设端口是 7890）
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

git config --global --unset http.proxy
git config --global --unset https.proxy
```

设置永久“开关”别名（一劳永逸）

在 Linux 上频繁手动输入 `export` 很麻烦。建议修改你的 `~/.bashrc` 文件，设置一键开关：

1. 打开配置文件：

   ```
   bash
   nano ~/.bashrc
   ```

2. 在文件末尾添加以下内容：

   ```
   bash# Proxy 开关
   alias proxy_on='export http_proxy="http://127.0.0.1:7890"; export https_proxy="http://127.0.0.1:7890"; echo "终端代理已开启"'
   alias proxy_off='unset http_proxy; unset https_proxy; echo "终端代理已关闭"'
   ```

3. 保存并退出（Nano 里面是 `Ctrl+O` 回车保存，`Ctrl+X` 退出）。

4. 使配置生效：

   ```
   bash
   source ~/.bashrc
   ```

**以后怎么用？**

- 想开代理时，输入 `proxy_on`。
- 想关代理时，输入 `proxy_off`。

------

验证代理是否生效

输入以下命令，看返回的 IP 是否显示为你的代理服务器地址：

```
bashcurl -L http://google.com
# 或者查看 IP 归属地
curl ip.gs
```
