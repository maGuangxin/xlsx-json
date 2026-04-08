# GitHub Pages 自定义域名配置傻瓜版教程

本文档将详细指导您如何为 XLSX → JSON 工具配置自定义域名，让您的网站可以通过 `maugin.io` 访问。

## 📋 准备工作

- ✅ 已拥有域名 `maugin.io`
- ✅ 已将项目部署到 GitHub 仓库：https://github.com/maGuangxin/xlsx-json.git
- ✅ 可以访问域名的 DNS 管理界面

## 🔧 步骤一：添加 TXT 记录验证域名所有权

### 1. 登录 GitHub 仓库设置

1. 打开浏览器，访问 https://github.com/maGuangxin/xlsx-json
2. 点击仓库顶部的「Settings」选项卡
3. 在左侧菜单中点击「Pages」

### 2. 添加自定义域名

1. 在「Custom domain」输入框中，输入 `maugin.io`
2. 点击「Save」按钮
3. 此时会出现域名验证提示，复制 TXT 记录信息

### 3. 登录 DNS 管理界面

1. 打开您的域名注册商网站（如阿里云、腾讯云、GoDaddy 等）
2. 登录您的账户
3. 找到「DNS 管理」或「域名解析」选项

### 4. 添加 TXT 记录

| 字段 | 值 | 说明 |
|------|-----|------|
| 主机记录 | `_github-pages-challenge-maGuangxin` | GitHub 提供的验证主机名 |
| 记录类型 | `TXT` | 选择 TXT 类型 |
| 记录值 | `b8d8ec250e1a1f7749b5a850cfca24` | GitHub 提供的验证值 |
| TTL | `3600` | 生存时间，建议设置为 1 小时 |

**示例截图**：
![DNS TXT 记录配置](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=DNS%20management%20interface%20showing%20TXT%20record%20configuration%20for%20GitHub%20Pages%20domain%20verification&image_size=landscape_16_9)

## 🔧 步骤二：添加 A 记录指向 GitHub Pages

### 1. 在 DNS 管理界面添加 A 记录

| 字段 | 值 | 说明 |
|------|-----|------|
| 主机记录 | `@` | 表示根域名 |
| 记录类型 | `A` | 选择 A 类型 |
| 记录值 | `185.199.108.153` | GitHub Pages IP 地址 |
| TTL | `3600` | 生存时间，建议设置为 1 小时 |

### 2. 添加其他 A 记录（共 4 个）

重复上述步骤，添加以下 IP 地址：
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

**示例截图**：
![DNS A 记录配置](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=DNS%20management%20interface%20showing%20A%20record%20configuration%20for%20GitHub%20Pages%20with%20multiple%20IP%20addresses&image_size=landscape_16_9)

## ⏳ 步骤三：等待 DNS 生效

DNS 记录更新需要时间，通常需要 5-10 分钟，最长可能需要 24 小时。

您可以使用以下方法检查 DNS 是否生效：

### 方法 1：使用 nslookup 命令

1. 打开终端（Mac/Linux）或命令提示符（Windows）
2. 输入以下命令：
   ```bash
   nslookup maugin.io
   ```
3. 如果看到 GitHub Pages 的 IP 地址，说明 DNS 已生效

### 方法 2：使用在线 DNS 检查工具

访问 https://www.whatsmydns.net/，输入 `maugin.io` 检查全球 DNS 传播情况。

## ✅ 步骤四：验证域名配置

1. 回到 GitHub 仓库的 Pages 设置页面
2. 点击「Verify」按钮验证域名所有权
3. 验证成功后，勾选「Enforce HTTPS」选项启用 HTTPS
4. 点击「Save」保存设置

**示例截图**：
![GitHub Pages 域名验证](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=GitHub%20Pages%20settings%20page%20showing%20custom%20domain%20verification%20and%20HTTPS%20enforcement&image_size=landscape_16_9)

## 🎯 步骤五：测试网站访问

1. 打开浏览器，访问 `https://maugin.io`
2. 确认网站是否正常加载
3. 测试 Excel 文件上传和 JSON 转换功能

**示例截图**：
![XLSX to JSON 工具运行界面](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=XLSX%20to%20JSON%20converter%20tool%20running%20in%20browser%20with%20dark%20theme&image_size=landscape_16_9)

## 🐛 常见问题及解决方案

### 1. DNS 验证失败

**问题**：GitHub 显示无法验证域名所有权

**解决方案**：
- 确认 TXT 记录是否正确添加
- 等待足够的时间让 DNS 生效
- 检查 TXT 记录的值是否与 GitHub 提供的完全一致

### 2. 网站无法访问

**问题**：访问 `maugin.io` 显示错误页面

**解决方案**：
- 检查 A 记录是否正确添加
- 等待 DNS 完全生效
- 确认 GitHub Pages 设置是否正确
- 检查仓库是否为公开仓库

### 3. HTTPS 证书问题

**问题**：浏览器显示 HTTPS 证书错误

**解决方案**：
- 确保勾选了「Enforce HTTPS」选项
- 等待 GitHub 自动生成 HTTPS 证书（可能需要几分钟）
- 清除浏览器缓存后重试

## 📞 技术支持

如果遇到问题，可以：

1. 查看 GitHub Pages 官方文档：https://docs.github.com/cn/pages/configuring-a-custom-domain-for-your-github-pages-site
2. 检查 DNS 配置是否正确
3. 联系域名注册商的客服

## 🎉 完成！

恭喜您成功配置了 GitHub Pages 自定义域名！现在您可以通过 `https://maugin.io` 访问您的 XLSX → JSON 转换工具了。

---

**提示**：如果您在配置过程中遇到任何问题，请随时参考本文档或寻求技术支持。