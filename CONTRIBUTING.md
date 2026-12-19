# Contributing

本组织为 BunnyEra LLC 的官方代码组织，仓库以内部研发为主，**默认不接受外部 Pull Request**。

## 外部贡献

- 欢迎通过 issue 报告公开仓库中的文档错误、失效链接或安全问题（安全问题请走 [SECURITY.md](SECURITY.md)，不要公开提交）。
- 未经事先书面授权提交的 Pull Request，可能被直接关闭而不作评审。
- 已授权的贡献者请在 PR 中说明授权范围，并遵循仓库内已有的代码风格与目录结构。

## 内部协作约定

| 约定项 | 要求 |
| --- | --- |
| 分支 | `main` 为默认分支，改动通过分支 + PR 合入，不直接推 `main` |
| 提交信息 | 采用 `type: 简述` 形式（如 `docs: 修正落地页链接`、`fix: 修复支付回调签名`） |
| 敏感信息 | 禁止提交任何密钥、令牌、证书、`.env`；凭据一律走 GitHub Secrets |
| 密钥文件 | `.pem` / `.key` / `.p12` / `.pfx` 等不得入库，`.gitignore` 已覆盖 |
| 文档改动 | 涉及对外文案的改动需同步更新 README 与相关链接 |
| 删除操作 | 删除文件或改动对外可见配置需在 PR 描述中明确说明 |

## 代码与资产归属

除仓库内另有明确声明外，本组织全部内容均为 BunnyEra LLC 专有资产，版权与使用权归 BunnyEra LLC 所有。详见 [LICENSE](LICENSE)。

## 联系方式

- 一般事务：admin@bunnyera.com
- 安全漏洞：见 [SECURITY.md](SECURITY.md)
