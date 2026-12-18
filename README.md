# JoinCheerChecker · 久其决算工作台（发布仓库）

本仓库只保存**签名后的更新产物**和公开公钥：

- `JCC-Setup-v<版本>.zip`：首次安装用的完整程序包（解压即用），每个正式版本一个；
- `jcc-update-<版本>.zip`：客户端“检查更新”下载的签名更新包；
- `latest.json`：由 `jcc-updater make-latest` 生成的版本清单（版本号、下载地址、SHA-256、签名）；
- Release 里的 `jcc-updater.exe`、`publisher.json`、`build-info.json`：配套工具与公开公钥。

这里**不包含**源码、企业报表、任务数据、真实审核结果、私钥或任何凭据。

## 同事怎么用

1. 打开最新 Release，下载 `JCC-Setup-v<版本>.zip`，解压到任意本地目录（如 `D:\JoinCheerChecker`）。
2. 双击 `jcc-launcher.exe` 启动。首次启动会把程序装到本机版本目录，并自动检查是否有更新。
3. 以后每次启动都会检查更新；有新版时右下角会弹出确认框，点“更新”后自动下载、校验签名、安装并在健康检查失败时回滚。工作台页面右上角也有“检查更新”按钮，可随时手动检查。

程序和数据分开存放：程序与版本在 `%LOCALAPPDATA%\JoinCheerChecker`，业务数据也只会写在该数据目录，更新不触碰业务数据。

日常发布流程（仅维护者）：打标签、建 Release、上传 zip 与 `latest.json`。客户端只信 `publisher.json` 里的 RSA 公钥签名，下载源被替换也无法通过校验。
