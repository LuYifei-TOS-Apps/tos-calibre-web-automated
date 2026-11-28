# Calibre-Web Automated for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open it from the TOS desktop or visit `http://<NAS IP>:19199` on a trusted network. For a new library, the package creates a random first-login password for `admin`. Use the Docker Manager console for the `calibre` service to read it with `cat /config/.initial-admin-password`. Change the password in the user settings, confirm the new password works and remove the initial password file.

The configuration, ingest and Calibre library directories belong to this TOS app. They mount at `/config`, `/cwa-book-ingest` and `/calibre-library`. To find the corresponding host paths, inspect the container's bind mounts in Docker Manager.

**Keep the original ebook outside the ingest folder.** For 4.0.8.2, place a completed copy readable by UID 1000 in `/cwa-book-ingest`. If the copy cannot be read, the importer leaves it in place and displays the filename in the CWA settings. Correct its permissions and move the completed copy back into the ingest folder to retry. In version 4.0.8.1, the importer can remove a copy owned by another user and log success even though the book never reached the library. Open the book from the web library to verify the import. OPDS clients can connect at `/opds`.

Stop the app to back up configuration and library data, including the SQLite database and original book files. For remote access, use a trusted HTTPS reverse proxy.

[Upstream usage](https://github.com/crocodilestick/Calibre-Web-Automated/tree/v4.0.8#usage-) · [Upstream GPL license](https://github.com/crocodilestick/Calibre-Web-Automated/blob/v4.0.8/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的包。从 TOS 桌面启动应用，或在可信网络访问 `http://<NAS IP>:19199`。首次安装会为 `admin` 生成随机密码。在 Docker 管理器中进入 `calibre` 服务控制台，执行 `cat /config/.initial-admin-password`。修改密码并确认新密码可用后，删除初始密码文件。

配置、导入和书库目录分别在容器中挂载到 `/config`、`/cwa-book-ingest` 和 `/calibre-library`。可从 Docker 管理器的挂载设置查看对应的 NAS 路径。

**请把电子书原件保存在导入目录之外。** 在 4.0.8.2 中，放入 `/cwa-book-ingest` 的完整副本须允许 UID 1000 读取。读取失败时，副本保留在原处，CWA 设置页显示文件名。修正权限后，将副本重新移入导入目录即可重试。4.0.8.1 处理其他用户的文件时，可能移走副本并记录成功，书却没有入库。请在网页书库中打开该书确认导入结果。OPDS 客户端可使用应用地址加 `/opds` 访问。

备份配置和书库前请停止应用。外网访问请使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)

## 4.0.8.2 review evidence

Trivy 0.76.2 scanned both runtime architectures for vulnerabilities and secrets on 2026-11-28. Each reported 0 critical, 6 high, 521 medium and 40 low vulnerability findings and 0 secret findings. The six high findings cover cryptography (3), pyOpenSSL, py7zr and setuptools. The image index is `sha256:048ed85f08ff46ddc98f41caddef41fe50e85e48804821a2203a70f6bfd10766`. [amd64 scan](review/4.0.8.2/trivy-amd64.json.gz) · [arm64 scan](review/4.0.8.2/trivy-arm64.json.gz)
