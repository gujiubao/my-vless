# my-vless

个人自用 VLESS 代理节点，部署在 Railway 平台，基于官方 xray-core 镜像构建，代码透明干净。

## 项目结构

```
my-vless/
├── Dockerfile
├── config.json
└── README.md
```

## 部署方式

### 前置条件

- GitHub 账号
- Railway 账号（使用 GitHub 登录）
- 一个 UUID（可在 [uuidgenerator.net](https://www.uuidgenerator.net) 生成）

### 步骤

1. Fork 或克隆本仓库到你的 GitHub（建议设为 Private）
2. 在 Railway 新建项目 → Deploy from GitHub repo → 选择本仓库
3. 在 config.json中修改新的UUID：
   ```
   UUID = 你的uuid
   ```
4. 在 Railway → Settings → Networking → 生成域名，端口填 `443`
5. 等待部署完成（约 1-2 分钟）

## 客户端配置

### v2rayN 手动填写

| 字段 | 值 |
|------|-----|
| 协议 | VLESS |
| 地址 | xxx.railway.app |
| 端口 | 443 |
| UUID | 你的 UUID |
| 加密 | none |
| 传输 | ws |
| 路径 | /vless |
| TLS | tls |
| SNI | xxx.railway.app |

### 链接格式

```
vless://你的UUID@xxx.railway.app:443?encryption=none&security=tls&sni=xxx.railway.app&type=ws&path=%2Fvless#my-vless
```

## 自定义域名（可选）

绑定 Cloudflare 托管的域名可降低延迟：

1. Railway → Networking → Custom Domain，输入你的域名
2. Cloudflare DNS 添加 CNAME 记录，代理状态设为**仅 DNS（灰云）**
3. 等待 Railway 自动签发 TLS 证书（约 5-10 分钟）
4. 证书签发后可将 Cloudflare 改为**橙云（代理开启）**并使用优选 IP
5. 关于自定义域名设置，修改CNAME,TXT记录
6. <img width="1600" height="523" alt="image" src="https://github.com/user-attachments/assets/0007c19b-66ee-4db9-8172-bef380a23bf0" />

7. <img width="770" height="351" alt="image" src="https://github.com/user-attachments/assets/3e199264-e6f4-48d1-9b30-d99cb603f291" />




### Cloudflare 优选 IP 配置

开启橙云后，客户端地址可改为优选 IP：

```
地址:  104.16.0.1（或其他优选 IP）
SNI:   vless.yourdomain.com
Host:  vless.yourdomain.com
```

## 注意事项

- 本项目仅供个人自用
- Railway 免费套餐每月 $5 额度，流量约 30-40 GB
- 服务器区域建议选择 Southeast Asia (Singapore) 以降低延迟
- UUID 请勿提交到公开仓库，建议通过 Railway Variables 管理

## 技术说明

- 基于官方镜像 `ghcr.io/xtls/xray-core`，代码完全透明可审计
- 仅包含 VLESS inbound 和 freedom outbound，无任何附加功能
- 不收集任何数据，不上传任何信息
- 代码空间部署Argo tunnel
- vmpt="8080" argo="vmpt" agn="mayi.lancao.de5.net" agk="eyJhIjoiOTkyYjExNzc0ZTI5NDU5YzM3OGUxZTkwNmQyNTE1NzUiLCJ0IjoiN2E0ZWI2ZWUtNjk1Ni00ZTljLWIxNzItNTdjZDA5ZWRlMjFmIiwicyI6IllUTTFOek5oT1dNdE1qZzNOUzAwWkdRMExXSTVaakF0TURNME56Um1ZekZqWlRNNCJ9" bash <(curl -Ls https://raw.githubusercontent.com/yonggekkk/argosbx/main/argosbx.sh)
