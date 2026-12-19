# T2CAN 网页烧录

T2CAN ESP32-S3 固件的浏览器网页烧录站，使用 `esp-web-tools` 实现，不需要安装 Arduino 或 esptool。

## 在线烧录

部署完成后访问：

`https://795795.github.io/t2can-web-flasher/`

建议使用电脑版 Chrome 或 Edge，连接开发板后点击“连接设备并烧录”。

## 仓库结构

- `index.html`：烧录页面
- `manifest.json`：esp-web-tools 清单（ESP32-S3，偏移 `0x0`）
- `firmware-url.txt`：构建时下载 `firmware/t2can-web.bin` 的临时地址
- `.github/workflows/deploy-pages.yml`：自动下载固件、生成静态站点并发布到 `gh-pages`

`gh-pages` 分支由 GitHub Actions 自动生成，不需要手动编辑。

## 更新固件

1. 把新的网页烧录镜像上传到可访问的 URL。
2. 修改 `firmware-url.txt` 为新 URL。
3. 如有需要，同步修改 `manifest.json` 里的版本号和 `index.html` 里的版本号、镜像大小、SHA-256。
4. 提交到 `main` 分支，Actions 会自动重新发布。

注意：当前 `firmware-url.txt` 是临时托管链接，仅用于首次构建。首次发布成功后，建议把 `firmware/t2can-web.bin` 正式提交到 `gh-pages` 或改为从仓库内读取，避免原链接过期。

## 安全说明

- 烧录会触发整片擦除，板子上的 Wi‑Fi、NVS、车辆配置会丢失。
- 只适用于 ESP32-S3 16MB 板，不要烧到 ESP32 或 5V MCP2515 模块上。
- 烧录过程中不要拔线；失败时关闭占用串口的程序后重试。
