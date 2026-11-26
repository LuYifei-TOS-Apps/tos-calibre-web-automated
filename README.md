# Calibre-Web Automated for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open it from the TOS desktop or visit `http://<NAS IP>:19199` on a trusted network. For a new library, the package creates a random first-login password for `admin`. Use the Docker Manager console for the `calibre` service to read it with `cat /config/.initial-admin-password`. Change the password in the user settings, confirm the new password works and remove the initial password file.

The configuration, ingest and Calibre library directories belong to this TOS app. They mount at `/config`, `/cwa-book-ingest` and `/calibre-library`. To find the corresponding host paths, inspect the container's bind mounts in Docker Manager. **Put completed copies of ebooks in the ingest folder. The app consumes files there during processing.** Read your library on the web or configure an OPDS client with the same URL followed by `/opds`.

Stop the app to back up configuration and library data, including the SQLite database and original book files. For remote access, use a trusted HTTPS reverse proxy.

[Upstream usage](https://github.com/crocodilestick/Calibre-Web-Automated/tree/v4.0.8#usage-) · [Upstream GPL license](https://github.com/crocodilestick/Calibre-Web-Automated/blob/v4.0.8/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的包。从 TOS 桌面启动应用，或在可信网络访问 `http://<NAS IP>:19199`。首次安装会为 `admin` 生成随机密码。在 Docker 管理器中进入 `calibre` 服务控制台，执行 `cat /config/.initial-admin-password`。修改密码并确认新密码可用后，删除初始密码文件。

配置、导入和书库目录分别在容器中挂载到 `/config`、`/cwa-book-ingest` 和 `/calibre-library`。可从 Docker 管理器的挂载设置查看对应的 NAS 路径。**只将电子书的完整副本放入导入目录，应用会在处理时移走导入文件。** 可用网页浏览书库，或在 OPDS 客户端中使用应用地址加 `/opds`。

备份配置和书库前请停止应用。外网访问请使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
