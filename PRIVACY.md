# Calibre-Web Automated on TOS privacy policy

The NAS owner operates this application. It stores user names, password hashes, settings, uploaded ebooks and their metadata, shelves, reading progress and service logs. These records support sign-in, catalogue access, automatic ingestion and selected integrations. The app stores them on the NAS in its configuration, ingest and library folders. The NAS administrator can access those folders and any backups.

Local ebook ingestion keeps the supplied files and metadata on the NAS. The app may fetch GitHub release information for update notifications, and GitHub Container Registry receives ordinary network request metadata when the NAS retrieves the image. Metadata or cover searches send queries such as titles, authors or ISBNs to the providers selected in the application. Kobo/Kindle, Google Drive, remote authentication, email and other optional integrations communicate with their configured providers when enabled. The selected integration determines which identifiers, credentials and files are sent.

Use the library and account controls to view, export, edit or remove applicable data. Imported ebooks and account records remain until deleted, subject to the configured backup schedule. Rotated logs or processed copies may remain in the app's configuration folder. Contact the NAS administrator about data deletion, copies and backup retention. Report packaging issues through the [package repository](https://github.com/LuYifei-TOS-Apps/tos-calibre-web-automated/issues).

The package generates a first-login password and the upstream image runs the web service as a non-root user. Use a trusted network or HTTPS, restrict access to credentials and backups, and remove the initial-password file after changing the password.
