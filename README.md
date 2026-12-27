# xray-build

[Xray-core](https://github.com/XTLS/Xray-core) 某一个上游发布加上本仓库的补丁后构建的 Linux 版本。每处改动一个补丁文件，改了什么、为什么都写在文件头里，除此之外与上游源码相同。

Linux builds of one upstream [Xray-core](https://github.com/XTLS/Xray-core) release with the patches in this repository applied. One patch file per change; each file's header says what it changes and why. Nothing else differs from upstream.

## 中文

### 对着哪个上游版本

[`UPSTREAM`](UPSTREAM) 只有一行：上游标签与它的完整提交号。现在是 `v26.7.28`，提交 `5ca6f4b7d4dc20a881d4330e498892697627ec0c`。每份补丁的 `Upstream:` 行写着同一个提交，对不上时构建失败。

### 补丁

补丁在 [`patches/`](patches)，按文件名次序依次打：

| 文件 | 改了什么 | 为什么 |
| --- | --- | --- |
| [`0001-loopback-stats.patch`](patches/0001-loopback-stats.patch) | 经 loopback 出站再分发的连接，不再重复计入用户流量与在线地址 | 上游在每次分发时都计一次，这样的连接在用户流量统计里正好是实际的两倍 |
| [`0002-shadowsocks-2022-close.patch`](patches/0002-shadowsocks-2022-close.patch) | Shadowsocks 2022 的 TCP 连接，一端关闭后另一端几秒内随之关闭；还在传数据的方向不掐断，UDP 不变 | 上游这一版里，服务端关闭后客户端收不到结束，客户端断开后到目标的连接还要留约十分钟 |
| [`0003-splice-half-close.patch`](patches/0003-splice-half-close.patch) | Linux 上由 splice 搬运的下载，客户端先结束发送后不再被截断；一端结束后空闲的连接仍按原来的时限收掉 | 上游这一版里，splice 搬的字节不算活动，客户端结束发送约一秒后下载被断开，客户端读到的却是正常结束 |
| [`0004-sniff-skip.patch`](patches/0004-sniff-skip.patch) | 入站开着嗅探时，客户端发来的目的地是域名、或目的端口是 21、22、23、25、110、143、587、3306、5900 的连接不再嗅探，直接按客户端给的目的地走 | 上游每条连接都最多等 200 毫秒的客户端首包才去连目标，服务端先说话的协议（SSH、SMTP、MySQL）每次都等满 |
| [`0005-shadowsocks-2022-downlink-only.patch`](patches/0005-shadowsocks-2022-downlink-only.patch) | Shadowsocks 2022 出站上，客户端先结束发送后，下行空闲多久收掉连接改由策略的 `downlinkOnly` 定，与其他出站相同；策略里没写时是内核缺省的 1 秒。服务端先关闭的那一头仍是 2 秒 | 时限原来在代码里写死，到客户端的下行停住 2 到 4 秒，还没传完的下载就被断开，客户端读到的却是正常结束 |

自己构建：

```sh
git clone https://github.com/xjetry/xray-build
git clone https://github.com/XTLS/Xray-core && cd Xray-core
git checkout 5ca6f4b7d4dc20a881d4330e498892697627ec0c
for p in ../xray-build/patches/*.patch; do git apply "$p"; done
CGO_ENABLED=0 go build -trimpath -o xray ./main
```

### 版本号

`xray version` 的首行在上游版本后面带 `+sb.N`，例如 `Xray 26.7.28+sb.5 (…)`。`N` 是补丁级，每加一份补丁或改动一份补丁就加一；不带 `+sb.N` 的是没有打补丁的版本。它是 semver 的构建元数据，不参与版本先后的比较。

| 版本 | 包含的补丁 | 发布在 |
| --- | --- | --- |
| `v26.7.28+sb.1` | 0001 | 本仓库的 [Releases](../../releases)；最初发布在 [`xjetry/singbox-build`](https://github.com/xjetry/singbox-build/releases/tag/xray-v26.7.28%2Bsb.1)，文件相同 |
| `v26.7.28+sb.2` | 0001、0002 | 本仓库的 [Releases](../../releases) |
| `v26.7.28+sb.3` | 0001、0002、0003 | 本仓库的 [Releases](../../releases) |
| `v26.7.28+sb.4` | 0001、0002、0003、0004 | 本仓库的 [Releases](../../releases) |
| `v26.7.28+sb.5` | 0001、0002、0003、0004、0005 | 本仓库的 [Releases](../../releases) |

### 产物

发布标签是 `xray-<version>`，例如 `xray-v26.7.28+sb.5`，附件有：

- `xray-<version>-linux-amd64.tar.gz`
- `xray-<version>-linux-arm64.tar.gz`
- 这次构建用的全部补丁文件
- `checksums.sha256`：以上各文件的 SHA-256

归档名里的版本不带开头的 `v`。归档里是可执行文件 `xray` 与上游的 `LICENSE`。构建参数与上游的发布构建相同。一个版本只发布一次，内容要变就升补丁级。

构建在 Actions 页面手动触发。缺省只构建并把产物留在那次运行里，勾选 `publish` 才创建发布。

### 许可

Xray-core 以 [Mozilla Public License 2.0](https://github.com/XTLS/Xray-core/blob/main/LICENSE) 发布，本仓库的补丁与构建产物同样按 MPL-2.0 提供。产物对应的源码是 `UPSTREAM` 指明的上游提交加上发布附件里的补丁。

本仓库与 Xray-core 项目没有隶属关系。

## English

### Upstream version

[`UPSTREAM`](UPSTREAM) holds one line: the upstream tag and its full commit. It is currently `v26.7.28`, commit `5ca6f4b7d4dc20a881d4330e498892697627ec0c`. The `Upstream:` line of every patch names the same commit, and the build fails when they disagree.

### Patches

The patches are in [`patches/`](patches) and apply in the order of their file names:

| File | What it changes | Why |
| --- | --- | --- |
| [`0001-loopback-stats.patch`](patches/0001-loopback-stats.patch) | A connection dispatched again by a loopback outbound is no longer added a second time to the user's traffic and online addresses | Upstream counts on every dispatch, so the per-user stats read exactly twice the bytes such a connection carried |
| [`0002-shadowsocks-2022-close.patch`](patches/0002-shadowsocks-2022-close.patch) | When one side of a Shadowsocks 2022 TCP connection closes, the other side is closed within seconds; a direction that still carries data is not cut, and UDP is unchanged | In this upstream release the client is not told that the server has closed, and the connection to the target stays open for about ten minutes after the client has gone |
| [`0003-splice-half-close.patch`](patches/0003-splice-half-close.patch) | On Linux, a download carried by splice is no longer cut after the client ends its half of the connection; a connection that is idle after one side ended still ends at the same limit | In this upstream release the bytes a splice moves do not count as activity, so the download is cut about one second after the client stops sending, and the client reads a normal end |
| [`0004-sniff-skip.patch`](patches/0004-sniff-skip.patch) | With sniffing enabled on an inbound, a connection is no longer sniffed when the client named a domain, or when its destination port is 21, 22, 23, 25, 110, 143, 587, 3306 or 5900; it goes by the destination the client gave | Upstream waits up to 200ms for the first payload before it dials, and a protocol in which the server speaks first (SSH, SMTP, MySQL) waits all of it on every connection |
| [`0005-shadowsocks-2022-downlink-only.patch`](patches/0005-shadowsocks-2022-downlink-only.patch) | On a Shadowsocks 2022 outbound, how long the downlink may stay idle after the client has ended its half is now `downlinkOnly` of the policy, as on the other outbounds; without one in the policy it is the default of the core, 1 second. When the server closes first the limit is still 2 seconds | The limit was a constant in the code, so a download whose downlink stalled for 2 to 4 seconds was cut before it was complete, and the client read a normal end |

To build it yourself:

```sh
git clone https://github.com/xjetry/xray-build
git clone https://github.com/XTLS/Xray-core && cd Xray-core
git checkout 5ca6f4b7d4dc20a881d4330e498892697627ec0c
for p in ../xray-build/patches/*.patch; do git apply "$p"; done
CGO_ENABLED=0 go build -trimpath -o xray ./main
```

### Version numbers

The first line of `xray version` carries `+sb.N` after the upstream version, e.g. `Xray 26.7.28+sb.5 (…)`. `N` is the patch level: it goes up by one whenever a patch is added or changed. A build without `+sb.N` is not patched. It is semver build metadata and does not take part in version ordering.

| Version | Patches | Released in |
| --- | --- | --- |
| `v26.7.28+sb.1` | 0001 | [Releases](../../releases) of this repository; first published in [`xjetry/singbox-build`](https://github.com/xjetry/singbox-build/releases/tag/xray-v26.7.28%2Bsb.1), same files |
| `v26.7.28+sb.2` | 0001, 0002 | [Releases](../../releases) of this repository |
| `v26.7.28+sb.3` | 0001, 0002, 0003 | [Releases](../../releases) of this repository |
| `v26.7.28+sb.4` | 0001, 0002, 0003, 0004 | [Releases](../../releases) of this repository |
| `v26.7.28+sb.5` | 0001, 0002, 0003, 0004, 0005 | [Releases](../../releases) of this repository |

### Assets

A release is tagged `xray-<version>`, e.g. `xray-v26.7.28+sb.5`, and carries:

- `xray-<version>-linux-amd64.tar.gz`
- `xray-<version>-linux-arm64.tar.gz`
- every patch file the build used
- `checksums.sha256`: the SHA-256 of all of the above

Archive names carry the version without its leading `v`. Each archive holds the `xray` binary and upstream's `LICENSE`. The build flags are those of upstream's release build. A version is published once; other contents need a new patch level.

Builds are started by hand on the Actions page. By default a run only builds and keeps the result as an artifact of the run; ticking `publish` creates the release.

### License

Xray-core is released under the [Mozilla Public License 2.0](https://github.com/XTLS/Xray-core/blob/main/LICENSE); the patches here and the builds are provided under MPL-2.0 as well. The source of a build is the upstream commit named in `UPSTREAM` plus the patches attached to its release.

This repository is not affiliated with the Xray-core project.
