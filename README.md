# 📄 GitHub IP hosts

[![GitHub Action][ci-image]][ci-url]
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/ittuann/GitHub-IP-hosts)

[ci-image]: https://img.shields.io/github/actions/workflow/status/ittuann/GitHub-IP-hosts/workflow.yml?branch=main&label=Auto%20CI%20Status&logo=github
[ci-url]: https://github.com/ittuann/GitHub-IP-hosts/actions

通过使用 GitHub Actions CI 每周自动化维护最新的 hosts 文件，缓解中国大陆访问 GitHub 及其相关服务时遇到的网络抽风问题，改善诸如页面加载缓慢、网络连接不稳定、代码拉取失败、图片资源无法显示等等。

# 目录

- [🛠️ 使用方法](#️-使用方法)
  - [1. 复制下面的 hosts 内容](#1-复制下面的-hosts-内容)
  - [2. 将内容粘贴到系统 hosts 文件中](#2-将内容粘贴到系统-hosts-文件中)
    - [Windows 系统粘贴方法](#windows-系统粘贴方法)
    - [Linux 系统粘贴方法](#linux-系统粘贴方法)
- [🔭 进阶使用](#-进阶使用)
  - 使用 [jsDelivr CDN](https://cdn.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts) 加速下载 hosts 文件
  - 只记录单一 IP 的 [hosts_single](https://github.com/ittuann/GitHub-IP-hosts/blob/main/hosts_single) 文件
  - 在本地/海外服务器自部署
  - 默认返回所有响应中速度最快的 IP 地址

> [!TIP]
> 点击页面右上角按钮***Star 🌟 关注这个仓库***，您将能在第一时间收到最新的数据和信息~

# 🛠️ 使用方法

使用方法仅需 2 步: 复制 [hosts](https://github.com/ittuann/GitHub-IP-hosts/blob/main/hosts) 文本 -> 将复制的文本粘贴至系统 hosts 文件

## 1. 复制下面的 hosts 内容

<!-- hosts-all-start -->

```
# GitHub IP hosts Start
# Auto update time: 2026-12-24 07:48:49 UTC+08:00
# IP 可能会随时变化，为确保不错过重要更新，请前往 GitHub 项目页面 Star 这个仓库，以及时获取最新数据和信息
# GitHub URL: https://github.com/ittuann/GitHub-IP-hosts

216.227.133.98  akuma-trstin.mushroomtrack.com
140.82.114.26   alive.github.com
172.182.252.137 api.github.com
140.82.114.6    api.github.com
140.82.114.22   api.individual.githubcopilot.com
140.82.114.21   api.individual.githubcopilot.com
140.82.112.22   api.mcp.github.com
140.82.114.22   api.mcp.github.com
15.235.9.226    assets-cdn.jable.tv
148.113.165.12  assets-cdn.jable.tv
15.235.118.31   assets-cdn.jable.tv
104.20.42.172   assets.jable.tv
172.66.167.218  assets.jable.tv
51.222.43.21    assetscdn.jable.tv
104.18.43.178   auth.docker.io
172.64.144.78   auth.docker.io
185.199.110.133 avatars.githubusercontent.com
185.199.111.133 avatars.githubusercontent.com
185.199.108.133 avatars.githubusercontent.com
185.199.110.133 avatars0.githubusercontent.com
185.199.109.133 avatars0.githubusercontent.com
185.199.111.133 avatars0.githubusercontent.com
185.199.110.133 avatars1.githubusercontent.com
185.199.109.133 avatars1.githubusercontent.com
185.199.108.133 avatars1.githubusercontent.com
185.199.110.133 avatars2.githubusercontent.com
185.199.108.133 avatars2.githubusercontent.com
185.199.111.133 avatars2.githubusercontent.com
20.85.130.105   broker.actions.githubusercontent.com
185.199.110.133 camo.githubusercontent.com
185.199.109.133 camo.githubusercontent.com
185.199.108.133 camo.githubusercontent.com
140.82.114.22   central.github.com
140.82.114.21   central.github.com
185.199.110.133 cloud.githubusercontent.com
185.199.111.133 cloud.githubusercontent.com
185.199.108.133 cloud.githubusercontent.com
4.236.95.113    codeload.github.com
140.82.112.9    codeload.github.com
140.82.114.22   collector.github.com
140.82.114.21   collector.github.com
172.182.252.136 containers.pkg.github.com
140.82.114.34   containers.pkg.github.com
138.91.182.224  copilot-proxy.githubusercontent.com
150.171.109.151 copilot-reports.github.com
150.171.109.145 copilot-reports.github.com
172.66.2.237    creative.gasipedibexide.com
162.159.142.241 creative.gasipedibexide.com
172.66.2.237    creative.greentrafsa.com
162.159.142.241 creative.greentrafsa.com
13.107.5.93     default.exp-tas.com
140.82.113.22   dependabot-actions.githubapp.com
140.82.112.21   dependabot-actions.githubapp.com
185.199.110.133 desktop.githubusercontent.com
185.199.109.133 desktop.githubusercontent.com
185.199.108.133 desktop.githubusercontent.com
172.182.252.136 docker-proxy.pkg.github.com
140.82.112.33   docker-proxy.pkg.github.com
35.170.132.127  docker.io
54.146.190.197  docker.io
98.80.22.4      docker.io
172.182.252.136 docker.pkg.github.com
140.82.113.33   docker.pkg.github.com
140.82.114.21   education.github.com
185.199.110.133 favicons.githubusercontent.com
185.199.109.133 favicons.githubusercontent.com
185.199.108.133 favicons.githubusercontent.com
140.82.112.22   fulcio.githubapp.com
140.82.112.21   fulcio.githubapp.com
142.250.101.82  gcr.io
172.182.252.136 ghcr.io
140.82.112.33   ghcr.io
20.172.24.160   gist.github.com
140.82.114.3    gist.github.com
185.199.110.154 github-cloud.githubusercontent.com
185.199.108.154 github-cloud.githubusercontent.com
185.199.111.154 github-cloud.githubusercontent.com
16.15.245.24    github-cloud.s3.amazonaws.com
52.217.48.224   github-cloud.s3.amazonaws.com
16.15.158.43    github-cloud.s3.amazonaws.com
52.217.94.120   github-com.s3.amazonaws.com
16.15.244.9     github-com.s3.amazonaws.com
16.15.212.193   github-com.s3.amazonaws.com
185.199.110.154 github-registry-files.githubusercontent.com
185.199.111.154 github-registry-files.githubusercontent.com
185.199.108.154 github-registry-files.githubusercontent.com
185.199.110.154 github-releases.githubusercontent.com
185.199.111.154 github-releases.githubusercontent.com
185.199.108.154 github-releases.githubusercontent.com
185.199.110.105 github.blog
185.199.109.105 github.blog
185.199.111.105 github.blog
20.169.109.160  github.com
140.82.114.4    github.com
140.82.113.18   github.community
140.82.112.18   github.community
20.99.227.183   github.dev
185.199.110.215 github.githubassets.com
185.199.109.215 github.githubassets.com
185.199.111.215 github.githubassets.com
151.101.193.194 github.global.ssl.fastly.net
151.101.129.194 github.global.ssl.fastly.net
151.101.1.194   github.global.ssl.fastly.net
185.199.110.153 github.io
185.199.111.153 github.io
185.199.109.153 github.io
185.199.110.133 github.map.fastly.net
185.199.109.133 github.map.fastly.net
185.199.108.133 github.map.fastly.net
140.82.113.30   githubapp.com
140.82.113.29   githubapp.com
140.82.114.30   githubapp.com
140.82.112.18   githubcopilot.com
140.82.113.18   githubcopilot.com
140.82.114.17   githubcopilot.com
185.199.110.153 githubstatus.com
185.199.109.153 githubstatus.com
185.199.111.153 githubstatus.com
104.21.33.155   greasyfork.org
172.67.164.117  greasyfork.org
172.64.144.69   hub.docker.com
104.18.43.187   hub.docker.com
100.57.242.138  index.docker.io
35.168.149.31   index.docker.io
44.218.40.77    index.docker.io
172.66.167.218  jable.tv
104.20.42.172   jable.tv
172.67.72.39    jo.djsnm.app
104.26.5.112    jo.djsnm.app
104.26.4.112    jo.djsnm.app
140.82.112.22   launch.actions.githubusercontent.com
140.82.114.21   launch.actions.githubusercontent.com
172.182.252.137 lfs.github.com
140.82.114.5    lfs.github.com
140.82.113.25   live.github.com
140.82.113.26   live.github.com
172.182.252.136 maven.pkg.github.com
140.82.114.33   maven.pkg.github.com
143.244.51.39   media-hls.growcdnssedge.com
185.199.110.133 media.githubusercontent.com
185.199.109.133 media.githubusercontent.com
185.199.108.133 media.githubusercontent.com
20.22.118.40    mpsghub.actions.githubusercontent.com
172.182.252.136 npm-beta-proxy.pkg.github.com
140.82.114.33   npm-beta-proxy.pkg.github.com
172.182.252.136 npm-beta.pkg.github.com
140.82.113.33   npm-beta.pkg.github.com
172.182.252.136 npm-proxy.pkg.github.com
140.82.114.34   npm-proxy.pkg.github.com
172.182.252.136 npm.pkg.github.com
140.82.114.34   npm.pkg.github.com
20.60.7.132     npmregistryv2prod.blob.core.windows.net
172.182.252.136 nuget.pkg.github.com
140.82.114.33   nuget.pkg.github.com
140.82.113.22   objects-origin.githubusercontent.com
140.82.114.22   objects-origin.githubusercontent.com
185.199.110.133 objects.githubusercontent.com
185.199.108.133 objects.githubusercontent.com
185.199.111.133 objects.githubusercontent.com
140.82.113.21   origin-tracker.githubusercontent.com
140.82.112.21   origin-tracker.githubusercontent.com
13.107.42.16    pipelines.actions.githubusercontent.com
20.242.179.206  pipelinesghubeus1.actions.githubusercontent.com
185.199.110.154 pkg-containers.githubusercontent.com
185.199.109.154 pkg-containers.githubusercontent.com
185.199.108.154 pkg-containers.githubusercontent.com
185.199.110.154 pkg.actions.githubusercontent.com
185.199.111.154 pkg.actions.githubusercontent.com
185.199.109.154 pkg.actions.githubusercontent.com
172.182.252.136 pkg.github.com
140.82.114.34   pkg.github.com
104.16.101.215  production.cloudflare.docker.com
104.16.100.215  production.cloudflare.docker.com
104.16.97.215   production.cloudflare.docker.com
135.130.36.161  productionresultssa1.blob.core.windows.net
135.130.37.225  productionresultssa1.blob.core.windows.net
135.130.64.225  productionresultssa1.blob.core.windows.net
172.182.252.136 pypi.pkg.github.com
140.82.113.34   pypi.pkg.github.com
185.199.108.133 raw.github.com
185.199.111.133 raw.github.com
185.199.109.133 raw.github.com
185.199.110.133 raw.githubusercontent.com
185.199.109.133 raw.githubusercontent.com
185.199.111.133 raw.githubusercontent.com
54.163.9.144    registry-1.docker.io
35.168.149.31   registry-1.docker.io
100.56.124.203  registry-1.docker.io
185.199.110.133 release-assets.githubusercontent.com
185.199.111.133 release-assets.githubusercontent.com
185.199.108.133 release-assets.githubusercontent.com
140.82.114.22   results-receiver.actions.githubusercontent.com
140.82.112.22   results-receiver.actions.githubusercontent.com
172.182.252.136 rubygems.pkg.github.com
140.82.114.34   rubygems.pkg.github.com
20.85.130.105   run-actions-1-azure-eastus.actions.githubusercontent.com
140.82.112.22   runner-auth.actions.githubusercontent.com
140.82.114.22   runner-auth.actions.githubusercontent.com
40.88.240.168   runnerghubeus1.actions.githubusercontent.com
140.82.112.21   scanning-api.github.com
140.82.112.22   scanning-api.github.com
104.21.73.65    sehuatang.net
172.67.188.231  sehuatang.net
104.26.5.58     sehuatang.org
172.67.68.118   sehuatang.org
104.26.4.58     sehuatang.org
150.171.109.151 setup-tools.actions.githubusercontent.com
150.171.109.148 setup-tools.actions.githubusercontent.com
172.182.252.136 swift.pkg.github.com
140.82.114.33   swift.pkg.github.com
140.82.112.21   timestamp.githubapp.com
140.82.114.21   timestamp.githubapp.com
20.85.108.33    tokenghub.actions.githubusercontent.com
172.66.150.128  tu.djhdhs.us
104.20.24.115   tu.djhdhs.us
185.199.110.153 tuf-repo.github.com
185.199.111.153 tuf-repo.github.com
185.199.109.153 tuf-repo.github.com
172.182.252.130 uploads.github.com
140.82.113.13   uploads.github.com
185.199.110.133 user-images.githubusercontent.com
185.199.111.133 user-images.githubusercontent.com
185.199.108.133 user-images.githubusercontent.com
150.171.74.16   visualstudio.com
150.171.73.16   visualstudio.com
150.171.109.145 vscode.dev
150.171.110.145 vscode.dev
13.107.42.16    vstoken.actions.githubusercontent.com
104.26.5.58     www.sehuatang.net
172.67.68.118   www.sehuatang.net
104.26.4.58     www.sehuatang.net
104.26.5.58     www.sehuatang.org
104.26.4.58     www.sehuatang.org
172.67.68.118   www.sehuatang.org
5.9.16.218      www.userscript.zone
143.244.51.246  z6v2p9a8.bkcdn.net
143.244.51.59   z6v2p9a8.bkcdn.net
89.187.187.10   z6v2p9a8.bkcdn.net

# GitHub IP hosts End
```

<!-- hosts-all-end -->

## 2. 将内容粘贴到系统 hosts 文件中

### Windows 系统粘贴方法

1. 在搜索框中输入`记事本`，右键选择`以管理员身份运行`打开记事本。
2. 在记事本中依次点击`文件` -> `打开`
3. 将弹出框右下角的文件类型从`文本文档(*.txt)`改为`所有文件(*.*)`
4. 前往路径: `C:\Windows\System32\drivers\etc`，然后选择`hosts`文件即可开始编辑
5. 将复制的内容直接粘贴到文件末尾，保存即可

大部分情况下无需手动刷新 DNS，如未生效可在 CMD / PowerShell 中执行`ipconfig /flushdns`

### Linux 系统粘贴方法

在终端中执行 `sudoedit /etc/hosts`，然后将复制的内容直接粘贴到文件末尾，保存即可。

# 🔭 进阶使用

1. 项目默认支持返回所有响应中速度最快的 IP 地址。
2. 使用只记录单一 IP 的 hosts 文件: 复制项目内的 [hosts_single](https://github.com/ittuann/GitHub-IP-hosts/blob/main/hosts_single) 文件内容即可。
3. 在本地/海外服务器自部署项目: 在项目根目录使用终端执行 `make` 命令即可。
4. 直接查看 raw file [hosts](https://raw.githubusercontent.com/ittuann/GitHub-IP-hosts/main/hosts)
5. 使用 jsDelivr CDN 加速下载 [hosts](https://cdn.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts) & [hosts_single](https://cdn.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts_single) 文件:
   - `https://cdn.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts`
   - `https://fastly.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts`
   - `https://testingcf.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts`
   - `https://gcore.jsdelivr.net/gh/ittuann/GitHub-IP-hosts@main/hosts`
6. 通过 [SwitchHosts](https://github.com/oldj/SwitchHosts) 工具自动更新 hosts 文件。
7. 完整的 workflows 工作流请参考 [GitHub Actions](https://github.com/ittuann/GitHub-IP-hosts/actions) 的 CI/CD 配置。
