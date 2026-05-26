# 🔐 Crypto Security Tools
> 加密货币安全研究工具集 | 私钥泄露扫描、网络测绘、链上分析

**声明：本仓库仅供安全研究学习使用，请勿用于任何未经授权的入侵或盗窃行为。**

---

## 📡 网络空间测绘

### [FofaViewer](https://github.com/WgpSec/FofaViewer)
> 狼组安全开发的 FOFA 客户端，支持多标签查询、结果导出、证书转换
- **语言：** Python
- **功能：** 可视化 FOFA 搜索、导出 Excel、高级查询

### [zfofa](https://github.com/kelesec/zfofa)
> FOFA 数据抓取工具，支持 Cookie 模式和 API 模式
- **语言：** Go
- **功能：** 绕过 FOFA API 限制抓取资产

---

## ⛓️ 区块链链上分析

### [Etherscan](https://etherscan.io)
> 以太坊区块浏览器，查询地址余额、合约、交易记录

### [Dune Analytics](https://dune.com)
> 链上数据分析平台，支持 SQL 查询 Web3 数据

### [Phalcon](https://phalcon.xyz)
> 区块浏览器（CoinMarketCap 出品），支持多链

---

## 🔍 GitHub 敏感信息泄露扫描

### [gitGrunk](https://github.com/michenriksen/gitGrunk)
> 搜索 GitHub 泄露的私钥和敏感信息
- **语言：** Python
- **功能：** 基于关键词搜索 GitHub 代码

### [gitleaks](https://github.com/gitleaks/gitleaks)
> 检测 Git 仓库中的密钥、密码、敏感文件
- **语言：** Go
- **功能：** pre-commit 扫描、CI 集成、自动化检测

### [gitrob](https://github.com/michenriksen/gitrob)
> GitHub 敏感信息扫描工具
- **语言：** Go
- **功能：** 扫描仓库中的敏感文件

### [trufflehog](https://github.com/trufflesecurity/trufflehog)
> 扫描 Git 提交历史中的密钥
- **语言：** Go
- **功能：** 扫描历史提交、文件系统、S3 等

---

## 🌐 子域名 & HTTP 探测

### [Amass](https://github.com/owasp-amass/amass)
> 子域名枚举工具
- **语言：** Go
- **功能：** DNS 枚举、SSL 证书、网络空间测绘

### [httpx](https://github.com/projectdiscovery/httpx)
> 批量 HTTP 探测工具
- **语言：** Go
- **功能：** 快速探测网站标题、状态码、指纹

---

## 📋 搜索语法参考

### FOFA 搜索私钥/密钥
```
# 搜暴露的私钥文件
body="private key" || body="api_secret"

# 搜以太坊节点
port="8545" && protocol="json-rpc"

# 搜钱包管理后台
body="mnemonic" || body="seed phrase"
title="wallet" && body="admin"

# 搜 API key
body="api_key" || body="apikey"
header="Authorization"
```

### GitHub 代码搜索
```
site:github.com "PRIVATE_KEY" "0x" ext:env
site:github.com "-----BEGIN PRIVATE KEY-----" 
site:github.com ".env" "WEB3" "INFURA"
site:github.com "password" "crypto" "wallet"
```

---

## 🚀 快速上手

### FofaViewer 安装
```bash
# 下载 Release
https://github.com/WgpSec/FofaViewer/releases

# 运行后填入 FOFA 账号 Cookie 即可使用
```

### zfofa 安装
```bash
git clone https://github.com/kelesec/zfofa.git
cd zfofa
go build
./zfofa -h
```

### gitleaks 安装
```bash
# macOS
brew install gitleaks

# 扫描本地仓库
gitleaks detect -v
```

---

## 📜 免责声明

本仓库所有工具仅供学习交流和安全研究目的。

- 请勿使用本仓库工具进行任何未经授权的渗透测试
- 请勿使用本仓库工具访问或操作不属于你自己的加密货币资产
- 使用者需自行承担所有责任

**遵守法规，负责任地披露安全问题。** 🛡️