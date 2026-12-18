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
3. 以后每次启动都会自动检查更新；运行期间每隔一段时间（默认 30 分钟）再检查一次。工作台页面上有“检查更新”和“立即更新”两个按钮：有新版时点“立即更新”，程序自动下载、校验签名与 SHA-256、安装、试启动；新版本健康检查失败会自动回退到上一版。

说明：GitHub 是静态托管，服务器不能主动把更新“推”到同事电脑上，所以更新靠“启动时自动检查 + 运行期定时检查 + 页面手动按钮”拉取。

4. 程序和数据分开存放：程序各版本装在 `%LOCALAPPDATA%\JoinCheerChecker\versions`，更新只切换版本目录，不触碰该目录以外的文件。

日常发布流程（仅维护者）：打标签、建 Release、上传 zip 与 `latest.json`。客户端只信 `publisher.json` 里的 RSA 公钥签名，下载源被替换也无法通过校验。
