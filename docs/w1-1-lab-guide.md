# W1-1：实验准备与验收指南

[返回项目首页](../README.md) · [查看实施计划](../PLAN.md)

本指南把 W1-1 的“建立三个可访问的实验目标”拆成环境准备和后续验收。完成后应能够说明：命令在哪台机器执行、访问的是哪个节点、怎样证明 SSH 与 HTTP 都正常，以及重建后怎样复验。

> **当前进度：未执行。** 仓库尚无容器构建文件和 Compose 配置。第 2 节的环境检查现在可以执行；第 3～6 节需要等三个实验目标实现后再执行。本文中的空表和命令模板不是测试结果。

## 1. 先理解实验中的两条连接

```text
开发机终端
  ├─ SSH 客户端 ── 主机映射的 SSH 端口 ── 目标容器中的 sshd
  └─ curl       ── 主机映射的 HTTP 端口 ─ 目标容器中的 Nginx

实验目标：节点 1、节点 2、节点 3
每个目标都有独立的节点标识、SSH 主机密钥和可识别的 HTTP 响应。
```

这里将“运行终端的开发机”和“运行 Docker 引擎的主机”分开理解。本指南采用本机 Docker 环境，从开发机访问发布到本机的端口；macOS 上 Docker 通常通过 Linux 虚拟机运行容器。

- **SSH 路径**用于登录预期账号、执行命令、管理配置。
- **HTTP 路径**用于验证 Nginx 是否返回预期状态与节点内容。
- 主机映射端口与容器监听端口是两层地址。从开发机访问主机端口；未来从同一 Docker 网络的 Worker 访问目标时，通常使用服务名及容器端口。
- 容器内的 `127.0.0.1` 指该容器自身，不指开发机或其他容器。三个容器不是三个独立内核的主机。

## 2. 现在可以执行：检查工具与运行环境

以下命令在开发机终端执行，适用于 macOS 或 Linux 的 Bash／Zsh。它们查询工具和引擎状态，不创建实验容器。

### 2.1 检查命令与 Docker 引擎

逐条执行，并保留实际输出或错误信息：

```bash
docker --version
docker compose version
docker context show
docker context ls
docker version
docker info
ssh -V
curl --version
```

| 检查 | 通过时应看到什么 | 失败或异常时先检查什么 |
| --- | --- | --- |
| `docker --version` | Docker CLI 版本 | `command not found` 时检查安装和 PATH |
| `docker compose version` | Compose 版本 | 缺少子命令时检查 Compose 插件或 Docker Desktop 安装 |
| `docker context show` / `ls` | 当前 context 及其 endpoint | 确认连接的是本机实验引擎；检查是否设置了 `DOCKER_HOST` 或 `DOCKER_CONTEXT` 覆盖连接目标 |
| `docker version` | Client 和 Server 信息均可读取 | 只有 Client 或出现连接错误时，检查引擎是否启动、endpoint 和本地访问权限 |
| `docker info` | Server 信息以及引擎可见的 CPU、内存等 | 区分引擎未启动、连接目标错误和 socket 权限问题；不要直接修改 socket 为全员可写 |
| `ssh -V` | OpenSSH 客户端版本 | 检查客户端是否安装；版本信息可能输出到标准错误，这是正常行为 |
| `curl --version` | curl 版本及支持的协议 | 检查 curl 是否安装并包含 HTTP 支持 |

`docker --version` 成功只证明客户端存在；`docker version` 的 Server 信息和 `docker info` 才用于确认可以访问引擎。[Docker version 文档](https://docs.docker.com/reference/cli/docker/version/)、[Docker info 文档](https://docs.docker.com/reference/cli/docker/system/info/)

如果缺少 Docker 或 Compose，按对应系统的 [Docker 安装文档](https://docs.docker.com/get-started/get-docker/)和 [Compose 安装说明](https://docs.docker.com/compose/install/)准备，再重新检查。本阶段暂不需要安装全部后端、数据库和监控组件。

### 2.2 填写环境记录

填写实际数值，不使用文档示例版本作为检测结果。可先保存在自己的实验笔记中。

| 项目 | 实际值 | 记录方式 |
| --- | --- | --- |
| 检查日期与时区 | 待填写 | 写明本次检查时间 |
| 开发机操作系统与版本 | 待填写 | 系统信息 |
| 开发机 CPU 架构、内存 | 待填写 | 系统信息 |
| Docker CLI / Engine 版本 | 待填写 | `docker version` |
| Compose 版本 | 待填写 | `docker compose version` |
| 当前 context / endpoint | 待填写 | context 命令及相关连接覆盖配置 |
| 引擎操作系统、CPU 架构 | 待填写 | `docker info` |
| 引擎可用 CPU、内存 | 待填写 | `docker info` 及运行时资源设置 |
| Docker 存储位置剩余空间 | 待填写 | 本机文件系统或运行时存储设置 |
| OpenSSH / curl 版本 | 待填写 | 对应版本命令 |
| 检查结果与待解决问题 | 未执行 | 实际执行后填写 |

开发机总内存不等于 Docker 虚拟机可用内存。先确认资源条件，再在实现 W1-1 时设置容器资源；本指南不把未实测的配置写成最低硬件要求。

**环境准备完成标准：**工具可用、能访问预期的本机 Docker 引擎、资源信息已记录。此时只完成了准备，W1-1 仍需要后续实验验收。

## 3. 实验实现后：登记三个目标

进入本节前，应已实现并启动三个提供 SSH 和 Nginx 的目标。每个节点需要确定登录账号、用户公钥配置、端口映射、节点标识和 HTTP 检查路径；具体值以实际实现为准。

三台目标使用不同的逻辑节点标识。相同开发机地址上的映射端口应能区分目标；每个目标生成并管理自己的 SSH 主机密钥。客户端实验私钥保留在本机，公开仓库仅记录必要的配置说明和公钥指纹。

| 逻辑节点 | 实际容器名 | 开发机访问地址 | 主机 SSH 端口 → 容器端口 | 主机 HTTP 端口 → 容器端口 | 登录账号 | 预期 hostname / HTTP 标识 | 状态 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 节点 1 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 未执行 |
| 节点 2 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 未执行 |
| 节点 3 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 待填写 | 未执行 |

后面的命令每次检查一个节点。先在同一个终端中把下面的空字符串替换为该节点的真实信息；私钥填写绝对路径，HTTP 路径包含开头的 `/`。这些变量仅在当前终端使用。

```bash
LAB_CONTAINER=''
LAB_HOST=''
LAB_SSH_PORT=''
LAB_HTTP_PORT=''
LAB_USER=''
LAB_KEY=''
LAB_HTTP_PATH=''
LAB_HOST_PUBLIC_KEY=''
```

`LAB_HOST_PUBLIC_KEY` 指目标容器内 sshd 实际使用的**主机公钥**路径，例如启用 Ed25519 主机密钥时常见的 `/etc/ssh/ssh_host_ed25519_key.pub`。它与 `LAB_KEY` 指向的客户端**用户私钥**不是同一个文件，也不是同一种身份。

本指南的端口和地址由实际部署填写，不预设已存在的容器名或服务。

## 4. 实验实现后：逐节点验证 SSH 与 HTTP

### 4.1 确认容器、端口映射与预期身份

填写变量后，在开发机执行：

```bash
docker inspect --format '{{.Id}} {{.State.Status}}' "${LAB_CONTAINER:?请先填写 LAB_CONTAINER}"
docker port "$LAB_CONTAINER"
docker exec "$LAB_CONTAINER" hostname
```

记录容器 ID、运行状态和 hostname，核对 SSH、HTTP 的实际端口映射。`docker port` 显示的是容器端口与主机地址、端口的对应关系；监听地址 `0.0.0.0` 表示所有 IPv4 接口，客户端应填写具体可访问地址。[Docker port 文档](https://docs.docker.com/reference/cli/docker/container/port/)

### 4.2 通过可信入口取得主机公钥指纹

先通过已确认属于本实验的 Docker 引擎读取目标主机公钥指纹：

```bash
docker exec --user 0 "$LAB_CONTAINER" \
  ssh-keygen -lf "${LAB_HOST_PUBLIC_KEY:?请先填写 LAB_HOST_PUBLIC_KEY}"
```

记录密钥类型和指纹。SSH 首次连接显示的主机密钥必须与同一目标、同一密钥类型的记录一致；如果协商了其他类型，应读取对应的公钥再比对。服务端主机密钥用来确认“连接的是谁”，用户密钥用来确认“谁有权登录”。[ssh-keygen 指纹说明](https://man.openbsd.org/ssh-keygen.1)

### 4.3 验证连接、认证和只读命令

```bash
ssh -v \
  -p "${LAB_SSH_PORT:?请先填写 LAB_SSH_PORT}" \
  -i "${LAB_KEY:?请先填写 LAB_KEY}" \
  -o IdentitiesOnly=yes \
  -o PreferredAuthentications=publickey \
  -o StrictHostKeyChecking=ask \
  -o ConnectTimeout=5 \
  "${LAB_USER:?请先填写 LAB_USER}@${LAB_HOST:?请先填写 LAB_HOST}" \
  hostname
```

按顺序判断结果：

1. **端口与握手：**详细日志应能看到连接建立及 SSH 协议交互。超时或连接拒绝时，先检查地址、映射和 sshd 监听。
2. **主机身份：**首次连接时，与第 4.2 节的指纹比对后再确认。曾经连接过时，客户端会核对已有主机密钥记录。
3. **用户认证：**检查成功使用公钥认证，并在详细日志中核对接受的是本次指定实验密钥的指纹；`IdentitiesOnly` 仍可能受到已有 IdentityFile 配置影响，不能仅凭登录成功判断密钥正确。密码登录不作为这一步的通过依据。
4. **远程执行：**输出应匹配第 4.1 节记录的 hostname，SSH 退出码应为 0。在命令结束后立即执行 `echo $?` 查看退出码。

需要核对登录账号时，使用相同连接参数，将最后的 `hostname` 替换为 `id -un`，输出应等于登记的账号。[SSH 命令说明](https://man.openbsd.org/ssh)、[SSH 配置说明](https://man.openbsd.org/ssh_config.5)

此处的超时参数约束连接阶段，不代表所有远程命令都有执行时限。首次确认主机指纹后，SSH 会在本机保存对应的已知主机记录。

### 4.4 验证 HTTP 状态与节点内容

```bash
curl --noproxy '*' \
  --connect-timeout 3 \
  --max-time 5 \
  --silent --show-error --include \
  --write-out '\nHTTP status: %{http_code}\n' \
  "http://${LAB_HOST:?请先填写 LAB_HOST}:${LAB_HTTP_PORT:?请先填写 LAB_HTTP_PORT}${LAB_HTTP_PATH:?请先填写 LAB_HTTP_PATH}"
```

本实验的检查路径应返回 **HTTP 200** 和对应节点标识。三个节点都返回相同的 Nginx 默认欢迎页，还不足以证明节点映射正确。核对响应正文或约定响应头中的标识与第 3 节一致。

命令显示响应头、正文和状态码，不自动跟随重定向，并为连接与整体请求设置时间上限。curl 默认不会仅因 HTTP 404／500 就返回非零退出码，因此必须检查打印出的 HTTP 状态；`000` 也不是有效的成功响应。`--noproxy '*'` 让这次本地实验请求直接访问目标。[curl 参数说明](https://curl.se/docs/manpage.html)

### 4.5 记录三个节点的结果

对三个目标分别重复以上流程。输出与预期不一致时保留原始结果，排查后再复验。

| 节点 | 容器及端口映射 | 主机指纹核对 | 公钥认证与 hostname | HTTP 200 与节点标识 | 证据位置 |
| --- | --- | --- | --- | --- | --- |
| 节点 1 | 未执行 | 未执行 | 未执行 | 未执行 | 待填写 |
| 节点 2 | 未执行 | 未执行 | 未执行 | 未执行 | 待填写 |
| 节点 3 | 未执行 | 未执行 | 未执行 | 未执行 | 待填写 |

## 5. 实验实现后：按顺序排查问题

| 顺序 | 现象 | 优先核对 | 下一项检查 |
| --- | --- | --- | --- |
| 1. 容器状态 | 找不到容器、容器退出或反复重启 | context 是否正确、容器名是否正确；使用 `docker inspect`、`docker logs` 查看状态和启动输出 | 容器中 sshd 与 Nginx 的启动方式及配置 |
| 2. 端口映射 | 连接拒绝、超时、访问了错误服务 | `docker port` 与连接表是否一致，是否把容器端口当作主机端口 | 主机监听地址、端口冲突和目标容器 |
| 3. 进程监听 | 容器运行但 SSH／HTTP 不通 | 在目标内检查进程和监听端口；若镜像提供 `ps`、`ss` 可用于观察 | 服务是否只监听容器内回环地址、配置是否加载成功 |
| 4. SSH 主机身份 | 指纹不符、出现主机身份变化提示 | 对照实际容器 ID 和主机公钥指纹，确认是否重建或连错端口 | 核实后更新该节点对应的本机已知主机记录 |
| 5. SSH 用户认证 | `Permission denied (publickey)` | 用户名、`-i` 指定的密钥、服务端 `authorized_keys`、目录和文件权限 | SSH 详细日志和服务端认证日志；不要把密码登录当作公钥认证成功 |
| 6. HTTP 响应 | 404／500、重定向、返回错误节点内容 | 检查路径、HTTP 端口、Nginx 配置和虚拟主机匹配；保留状态码与正文 | Nginx 访问／错误日志和目标节点内容 |

容器通常不运行 systemd，检查进程和日志时使用实际容器的管理方式。日志可能输出到容器标准输出，也可能写入文件，以目标配置为准。

主机指纹变化时，先完成来源核对，再处理旧记录。同一地址的不同非默认 SSH 端口通常以 `[地址]:端口` 区分，更新时只处理当前目标。不要通过关闭主机密钥检查或清空整份已知主机记录来消除提示。[已知主机查询与移除说明](https://man.openbsd.org/ssh-keygen.1)

## 6. 实验实现后：重建并复验

重建用于检查环境能否由配置重新建立。仅重启现有容器不能替代这项验收。

1. 记录三个目标的容器 ID、逻辑节点名、端口映射、主机指纹和 HTTP 标识。
2. 使用届时已实现并记录的实验部署方式，重建本项目的三个目标；具体命令随运行配置一同补充。
3. 确认容器 ID 已变化，并重新登记实际容器信息。逻辑节点及约定端口、HTTP 标识仍应对应正确。
4. 核对主机密钥：若由持久化配置保留，应与原记录一致；若按设计重新生成，应从可信的 Docker 入口核验新指纹后更新对应记录。
5. 对三个节点重新执行第 4 节的 SSH 与 HTTP 验证，记录结果。

| 节点 | 重建前／后容器 ID | 端口与逻辑身份 | 主机密钥处理 | SSH 复验 | HTTP 复验 |
| --- | --- | --- | --- | --- | --- |
| 节点 1 | 待填写 | 未执行 | 未执行 | 未执行 | 未执行 |
| 节点 2 | 待填写 | 未执行 | 未执行 | 未执行 | 未执行 |
| 节点 3 | 待填写 | 未执行 | 未执行 | 未执行 | 未执行 |

### W1-1 的完成标准

- [ ] 工具、引擎与资源信息已记录。
- [ ] 三个目标的账号、端口、主机指纹及节点标识已登记。
- [ ] 每个目标均通过指定实验密钥执行只读命令，结果与预期身份一致。
- [ ] 每个目标的 HTTP 检查均返回 200 和对应节点标识。
- [ ] 三个目标完成重建，并通过 SSH 与 HTTP 复验。
- [ ] 操作步骤、实际输出和遇到的问题已保存，能按记录再次完成实验。

完成上述项目后，再更新 [PLAN.md](../PLAN.md) 中的 W1-1。指南编写或环境检查完成本身，不代表实验通过。

## 7. 保留哪些证据

建议将一次实验整理为以下记录；发布时只保留与实验有关的信息，不包含私钥、口令或无关环境配置。

| 记录 | 内容 |
| --- | --- |
| 环境与代码版本 | 日期、时区、实现所用提交、工具版本和资源条件 |
| 节点对应关系 | 容器 ID、逻辑节点、端口、账号、公钥指纹、HTTP 标识 |
| 首次验收 | 每节点的执行命令、实际输出、退出码、预期与结论 |
| 问题处理 | 现象、定位依据、修复动作和复验结果 |
| 重建复验 | 重建方式、前后容器 ID、密钥处理、SSH 与 HTTP 结果 |

每次记录都说明命令执行位置：开发机终端或目标容器内。尚未执行的项目保持“未执行”，失败记录保留至修复后的复验中。

## 8. 官方参考

- [Docker context：当前连接目标](https://docs.docker.com/reference/cli/docker/context/show/)
- [Docker version：客户端与服务端版本](https://docs.docker.com/reference/cli/docker/version/)
- [Docker info：引擎与资源信息](https://docs.docker.com/reference/cli/docker/system/info/)
- [Docker Compose version](https://docs.docker.com/reference/cli/docker/compose/version/)
- [Docker port：端口映射](https://docs.docker.com/reference/cli/docker/container/port/)
- [OpenSSH 客户端](https://man.openbsd.org/ssh)
- [OpenSSH 客户端配置](https://man.openbsd.org/ssh_config.5)
- [ssh-keygen：公钥指纹与已知主机记录](https://man.openbsd.org/ssh-keygen.1)
- [curl 命令行手册](https://curl.se/docs/manpage.html)
