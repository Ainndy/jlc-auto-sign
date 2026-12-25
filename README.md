# 嘉立创自动签到工具  
*By zhangMonday*

[立创开源平台](https://oshwhub.com/)

[嘉立创金豆中心](https://activity.jlc.com/goods/goodsList?spm=JLC.MEMBER)

请确保你的立创账号已经在开源平台设置了昵称，否则开源平台自动签到将无法运行

每个账号完整跑完签到流程用时至多5分钟，Github Actions单次任务执行时长限制在6小时以内，因此不建议设置自动签到70个账号以上。如果有大量账号自动签到需求，可以手动多克隆几个本仓库来批量运行。

---

## 项目简介  
该项目利用 **Github Actions** 实现立创开源平台以及立创金豆的每天自动化签到

支持多账号签到

支持自动领取7日礼包和每月礼包

检测到滑块验证时会停止该账号并提示人工处理，不会自动绕过验证码。

支持自动通过登录信息抓包X-JLC-AccessToken和secretkey实现金豆签到

支持金豆奖励领取

---

## 配置方法  

### 1. Fork 项目到自己的仓库  
- 访问项目页面，点击 `Fork` 按钮将项目复制到自己的仓库。  

![步骤1](img/1.jpg)

---

### 2. 配置嘉立创账号和密码  
1. 进入你 Fork 的仓库，点击 **Settings** → **Secrets** → **New repository secret**。  
2. 添加以下 Repository Secret：  
   - **Name**: `JLC_ACCOUNTS_JSON`
     **Value**: 使用 JSON 数组保存账号，每个账号包含 `username` 和 `password`，例如：

     ```json
     [
       {"username": "账号1", "password": "密码1"},
       {"username": "账号2", "password": "密码2"}
     ]
     ```

     建议使用此方式，密码中即使包含英文逗号也不会拆分错位。旧版 `JLC_USERNAME` 和 `JLC_PASSWORD` 两个 Secret 仍然兼容（账号和密码分别用英文逗号分隔）。

![步骤2](img/2.jpg)

---

### 3. 配置 Actions 自动化执行  
1. 在你 Fork 的 GitHub 仓库中点击 **Actions**  
2. 按照图示方法启用 GitHub Actions

![步骤3](img/3.png)

3. 点击 **Run workflow** 手动触发一次，如果运行结束出现绿色对勾则为成功

![步骤4](img/4.jpg)

---

### 4. 定时自动化执行  
在 `.github/workflows/main.yml` 文件中，根据注释修改自动签到时间。当前配置为 UTC 11:00 和 17:00（台湾/北京时间 19:00 和次日 01:00）。

实际运行时间会比设置时间延迟一小时以内，具体取决于当时 GitHub 资源占用情况。

![步骤5](img/5.png)

---

### 5. 获取更新

在你fork的仓库中找到sync fork，点击即可更新，如图

![获取更新](img/7.png)

下一次自动签到会自动运行更新后的程序

推荐定期检查更新来优化脚本并获取最新功能

---

### 本地部署说明

如果你希望在本地环境运行此脚本，可以按照以下步骤进行配置：

环境要求

· Python 3.7 或更高版本

· Chrome 浏览器

· ChromeDriver（与Chrome版本匹配）

安装步骤

1. 克隆项目到本地

```bash
git clone https://github.com/zhangMonday/jlc-auto-sign.git
cd jlc-auto-sign
```

2. 安装Python依赖

```bash
pip install -r requirements.txt
```

3. 安装ChromeDriver
   · 访问[ChromeDriver](https://developer.chrome.com/docs/chromedriver/downloads)下载页面
   · 下载与你的Chrome版本匹配的ChromeDriver
   
   · 将ChromeDriver添加到系统PATH中：
   
     · Windows: 解压到 C:\Windows\system32\
   
     · Linux/macOS: 解压到 /usr/local/bin/

5. 运行脚本

先通过本机的安全环境变量或密码管理器设置 `JLC_ACCOUNTS_JSON`，内容格式与上面的 JSON 示例相同，然后运行：

```bash
python jlc.py
```

不要把真实账号密码写入源码、提交到 Git，或作为命令行参数传递。每个账号每次执行都会使用独立的临时 Chrome 配置目录，执行结束后自动清理；GitHub Actions 的运行环境是临时环境，不会持久保存这些 Cookie。
---

### 成功运行结果（节选）
![成功运行结果](img/6.png)

## 致谢  
本项目参考和复用了 [https://github.com/wmathor/Check_In](https://github.com/wmathor/Check_In) 的部分代码，感谢！

本项目参考了 [https://github.com/sudojia/AutoTaskScript](https://github.com/sudojia/AutoTaskScript/) 的嘉立创脚本，感谢！

欢迎提交issue和PR，如果本项目对你有帮助，请给我点个star~
