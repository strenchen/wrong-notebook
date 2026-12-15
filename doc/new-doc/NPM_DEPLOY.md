# 用 npm 包部署到服务器

本文说明如何把本项目的 npm 包构建出来、传到服务器安装并常驻运行。

推荐流程：**用项目自带的打包脚本生成 `.tgz`，传到服务器安装**。不要直接在仓库根目录 `npm pack`——那只会把源码和开发依赖打进去，没有 standalone 服务端、迁移文件和预置数据库。

## 1. 本机构建 npm 包

需要 Node.js 22.15+（Windows、macOS 构建都可以，Prisma 引擎会在**服务器上安装时**按目标平台生成）：

```bash
npm ci --registry=https://registry.npmjs.org
node scripts/package/build.mjs bundle   # 构建 Next.js standalone + 预置 seed.db
node scripts/package/build.mjs npm      # 生成 dist/wrong-notebook-<版本>.tgz
```

产物是 `dist/wrong-notebook-2026.10.19.tgz`（版本取 `package.json`，可用 `PACKAGE_VERSION` 覆盖）。打包时会自动剔除 `.env`、`config/` 和本机数据库，不会把密钥打进去。

## 2. 传到服务器并安装

服务器要求：Node.js ≥ 22.15、可写的数据目录、能访问 npm registry 和 Prisma 引擎下载地址（或配镜像）。

```bash
scp dist/wrong-notebook-2026.10.19.tgz user@server:/tmp/

# 服务器上：
node -v    # 必须 >= 22.15
npm install -g /tmp/wrong-notebook-2026.10.19.tgz
# 国内网络 / Prisma 引擎下载慢时，先设置镜像：
# PRISMA_ENGINES_MIRROR=https://registry.npmmirror.com/-/binary/prisma \
#   npm install -g /tmp/wrong-notebook-2026.10.19.tgz
```

安装时的 `postinstall` 会用本机的 `prisma generate` 生成 Prisma Client 并下载对应平台的查询引擎——所以**在 Windows 上打的包可以直接装到 Linux 服务器**。若用 `--ignore-scripts` 安装，首次启动会自动补生成，但要求安装目录可写。

## 3. 首次启动

```bash
sudo mkdir -p /var/lib/wrong-notebook
sudo chown wrongnotebook:wrongnotebook /var/lib/wrong-notebook

wrong-notebook --port 3000 --host 0.0.0.0 --data-dir /var/lib/wrong-notebook
```

启动器会：

1. 首次运行复制预置数据库（`prisma/seed.db`，含系统标签、不含管理员）；
2. 每次启动执行 `prisma migrate deploy`（只做增量迁移，升级保留数据）；
3. 增量补齐语文/大学年级标签；
4. 打印一次性初始化链接 `http://<host>:3000/initialize?token=…`，令牌同时存在 `/var/lib/wrong-notebook/config/setup-token`。打开链接设置管理员账号，之后进入安装向导配置 AI 渠道。

数据目录里的三样东西要持久化并备份：`wrong-notebook.db`、`config/app-config.json`（含 AI Key）、`.nextauth_secret`（自动生成，不要丢，否则重启后登录全失效）。

## 4. 常驻运行（systemd）

需要**新建一个单元文件**，放在 `/etc/systemd/system/`（系统级，推荐；不要放 `/usr/lib/systemd/system/`，那是发行版自带单元的位置），文件名建议 `wrong-notebook.service`。

### 4.1 新建单元文件

```bash
sudo vim /etc/systemd/system/wrong-notebook.service
```

```ini
[Unit]
Description=Wrong Notebook
After=network.target

[Service]
Type=simple
User=wrongnotebook
Environment=PORT=3000
Environment=HOSTNAME=0.0.0.0
Environment=WRONG_NOTEBOOK_HOME=/var/lib/wrong-notebook
ExecStart=/usr/local/bin/wrong-notebook start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 4.2 加载并设为开机自启

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wrong-notebook

# 查看状态与首次启动的初始化链接
sudo systemctl status wrong-notebook
sudo journalctl -u wrong-notebook -f    # 这里能看到 /initialize?token=… 链接
```

### 4.3 几个关键点

- **`ExecStart` 必须是绝对路径**：`/usr/local/bin/wrong-notebook` 要换成 `which wrong-notebook` 的实际结果。
- **nvm 环境**：nvm 装的包不在 `/usr/local/bin`，systemd 进程也不会加载 nvm。两个办法：
  1. 直接写绝对路径，如 `ExecStart=/root/.nvm/versions/node/v22.xx.x/bin/wrong-notebook start`；
  2. 或先把包软链到系统路径：`sudo ln -s "$(npm prefix -g)/bin/wrong-notebook" /usr/local/bin/wrong-notebook`（注意 nvm 切换 Node 版本后软链可能失效）。
- **`User=` 对应的用户和目录要存在**：需先建好用户和 `/var/lib/wrong-notebook` 并改属主（见第 3 节）；懒得建专用用户时可临时用 `User=root` 测试，生产不建议。
- 改文件后都要 `sudo systemctl daemon-reload`。

### 4.4 日志查看（journalctl 常用命令）

```bash
# 实时跟踪（最常用，类似 tail -f）
journalctl -u wrong-notebook -f

# 最近 100 行
journalctl -u wrong-notebook -n 100 --no-pager

# 本次开机以来的全部日志
journalctl -u wrong-notebook -b --no-pager

# 按时间范围
journalctl -u wrong-notebook --since "10 min ago"
journalctl -u wrong-notebook --since "2026-12-10 16:30" --until "2026-12-10 17:00"

# 只看错误级别
journalctl -u wrong-notebook -p err --no-pager

# 搜索关键词（报错 / 初始化链接）
journalctl -u wrong-notebook --no-pager | grep -iE 'error|fail'
journalctl -u wrong-notebook --no-pager | grep initialize

# 导出到文件
journalctl -u wrong-notebook --since today > /root/wrong-notebook.log
```

## 5. 升级

```bash
npm install -g /tmp/wrong-notebook-<新版本>.tgz
sudo systemctl restart wrong-notebook
```

启动时自动迁移，数据目录不动即可保留全部数据。要回滚就装回旧 tgz 再重启（前提是旧版本能兼容新库结构，重要升级前先备份数据目录或用应用内导出）。

## 6. 其他注意事项

- **Linux 的 Prisma 引擎需要 OpenSSL 3**（Ubuntu 22.04 / Debian 12 及以上）。
- 对外提供 HTTPS/域名时，用 Nginx/Caddy 反代到 3000，参考 `doc/HTTPS_SETUP.md`。
- 如果服务器临时没有外网，`npm install` 会失败（要下依赖和 Prisma 引擎）；这种场景更适合把 `dist/bundle` 整个目录拷过去直接 `node launcher.js` 运行。
- 如果服务器有 Docker，用官方镜像 `ghcr.io/margrop/wrong-notebook:<版本>` 通常比 npm 包更省事，数据卷挂载方式相同。
- 详细说明见 `doc/INSTALL_PACKAGES.md` 的「npm」和「本地构建」两节。

## 7. 安装后提示 `wrong-notebook: command not found`

大概率是「没装成功」或「装了但 PATH 里找不到」。依次排查：

### 7.1 确认到底装没装

```bash
which node npm
npm prefix -g          # 全局安装目录
ls "$(npm prefix -g)/bin" | grep wrong
npm ls -g --depth=0 | grep wrong
```

- 如果 `ls` 里没有 `wrong-notebook` → **安装没成功**（或装到了另一个 Node 版本下）。回看当时 `npm install -g ...tgz` 的输出，常见失败原因：
  - tgz 路径写错 / 文件没传上去（`No such file or directory`）；
  - 服务器 Node < 22.15，或 npm 因 engines 报错；
  - postinstall 下载 Prisma 引擎超时（国内网络），安装事务回滚，包就没留下。
- 如果有 `wrong-notebook` → 是 **PATH 问题**，看下一节。

### 7.2 nvm 场景最常见：bin 不在当前 PATH

nvm 的全局 bin 在：

```
~/.nvm/versions/node/v22.xx.x/bin
```

确认：

```bash
echo $PATH | tr ':' '\n' | grep nvm
ls ~/.nvm/versions/node/*/bin/wrong-notebook
```

可能的情况：

- **装在了另一个 Node 版本下**：`ls` 会列出某个版本目录里有，而当前 `node -v` 对应的是别的版本。切过去：

  ```bash
  nvm use <那个版本>
  wrong-notebook
  ```

  或者重新在当前版本装一遍：`npm install -g /tmp/wrong-notebook-<版本>.tgz`。

- **非交互 shell 没加载 nvm**（systemd、`su -`、cron 常见）：用绝对路径 `/root/.nvm/versions/node/v22.xx.x/bin/wrong-notebook`，或不用 nvm，改用系统 Node 安装。

也可以直接临时把它链到系统 PATH：

```bash
ln -s "$(npm prefix -g)/bin/wrong-notebook" /usr/local/bin/wrong-notebook
```

### 7.3 刷新命令缓存

如果确实在 `/usr/local/bin` 里但 bash 还提示找不到：

```bash
hash -r
command -v wrong-notebook
```

### 7.4 装成功后验证

```bash
wrong-notebook version
wrong-notebook --port 3000 --host 0.0.0.0 --data-dir /var/lib/wrong-notebook
```
