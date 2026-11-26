# Heimdall for TOS

Heimdall keeps shortcuts to your NAS applications and websites on one dashboard.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine installed.
2. Open Heimdall from the TOS desktop or visit `http://<NAS IP>:18881` from a trusted network. Use an available host port if 18881 is occupied.
3. Set a password for the default dashboard user in **Users** before sharing access. Open **Application list**, add an application with its name and URL, and leave **Pinned** enabled so it appears on the dashboard.

The TOS application data directory stores Heimdall settings, shortcuts and uploaded icons. Back it up before uninstalling or migrating the application.

## TOS 使用说明

Heimdall 用于集中管理 NAS 应用和常用网站的快捷入口。

1. 在安装了 Docker Engine 的 TOS 7 上，选择适合 NAS 架构的安装包。
2. 从 TOS 桌面打开 Heimdall，或在可信网络内访问 `http://<NAS IP>:18881`。如端口已被占用，请改用空闲的宿主机端口。
3. 在 **用户** 中为默认账号设置密码后，再与其他用户共享。打开应用列表，填写名称和网址并保留置顶选项，即可在仪表板找到该入口。

TOS 应用数据目录存放 Heimdall 的设置、快捷入口和已上传图标。卸载或迁移前请备份。

[上游项目 / Upstream](https://github.com/linuxserver/Heimdall) · [容器说明 / Container documentation](https://github.com/linuxserver/docker-heimdall)

[隐私政策 / Privacy policy](PRIVACY.md)
