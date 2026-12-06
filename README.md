# wxdly

个人代码仓库，用于记录和同步项目。

## 环境

| 工具 | 版本 |
|---|---|
| Git | 2.56.1 |
| Node.js | v26.14.0 (LTS) |
| npm | 11.21.3 |
| FFmpeg | 6.1.1 |

## 目录

```
.
├── README.md
└── .gitignore
```

## 日常使用

```powershell
git status          # 看改动
git add -A          # 暂存全部
git commit -m "说明"
git push            # 推送到 GitHub
```

## 本机 Git 排障记录

- `http.sslBackend = schannel`
- `http.schannelCheckRevoke = false`

这两项是必须的：本机 Steam++ 会代理 HTTPS 并替换证书，
schannel 后端会使用 Windows 证书库（其中已信任 SteamTools 根证书），
同时关闭吊销检查，否则会报 `CRYPT_E_NO_REVOCATION_CHECK`。

> 本仓库由 DeepSeek Harness 初始化。
