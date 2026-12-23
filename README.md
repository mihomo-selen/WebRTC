# 如何防止 WebRTC 泄露真实 IP

2026年12月23日 · @Selen

防泄露只要做好两层：**代理客户端接管 UDP，浏览器限制或屏蔽 WebRTC**。按下面四步操作。

**为什么开了代理还会泄露？** WebRTC 是网页音视频通话功能，会用 UDP 询问“我的公网 IP 是什么”。系统代理通常管不到这类请求，网站就可

|  |  |  |
| --- | --- | --- |
|  |  |  |
|  |  |  |

能看到真实 IP。

## 第 1 步：先测一次

1. 关闭代理，打开 [BrowserLeaks 检测页](https://browserleaks.com/webrtc)，记下真实公网 IP。
2. 开启代理，刷新页面。
3. 页面上任何位置仍出现真实 IP，就说明有问题。

## 第 2 步：设置代理客户端

以 Clash Verge Rev 为例。

1. 打开**虚拟网卡（TUN）模式**。
2. 选择**支持 UDP** 的节点。不支持时，流量可能被直连或拒绝。
3. 使用规则模式时，确认国外网站没有走 DIRECT。
4. 让客户端接管 IPv6，做不到就在系统里关闭。

可选：用“覆写”功能在规则最前面添加下面一行，拦截常见 STUN 端口。它可能影响通话，也拦不住使用其他端口的请求。

```yaml
- AND,((NETWORK,UDP),(DST-PORT,3478/19302)),REJECT
```

## 第 3 步：设置浏览器

按你用的浏览器选一项。

### Edge / Chrome

1. 从扩展商店安装 WebRTC 防泄露扩展，核对开发者和权限。
2. IP 处理策略选 **Disable non proxied udp**。
3. 想彻底屏蔽，再勾选 **Block WebRTC Support Detection**（选项名以 WebRTC Control 一类扩展为例）。

Edge 不想装扩展时，以管理员身份运行下面的命令并重启浏览器。它只限制直连，不屏蔽 WebRTC（[策略说明](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/webrtclocalhostiphandling)）。

```bat
reg add "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v WebRtcLocalhostIpHandling /t REG_SZ /d disable_non_proxied_udp /f
```

撤销时运行：

```bat
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Edge" /v WebRtcLocalhostIpHandling /f
```

### Firefox

在 `about:config` 中将 `media.peerconnection.enabled` 设为 `false`（[说明](https://mullvad.net/en/help/webrtc)）。

### Brave

在设置里搜索 WebRTC，选 **Disable Non-Proxied UDP**。

## 第 4 步：确认效果

开着代理重新打开检测页：

| 检测项 | 正常结果 |
| --- | --- |
| Your Remote IP（IPv4、IPv6） | 代理出口 IP |
| Public IP Address | 空或代理 IP |
| RTCPeerConnection | 做了屏蔽时为 False；只做限制时为 True 也正常 |

更新浏览器、客户端或订阅后再测一次。

## 注意事项

- **屏蔽会影响通话。** 网页语音、视频可能无法使用，需要时临时取消并刷新页面。
- **扩展只保护当前浏览器。** 其他浏览器和软件要靠 TUN 模式。
- **全局模式不等于 TUN。** 全局模式只决定走哪个节点。
- **WebRTC 没泄露不代表 IP 没暴露。** 要同时看 Your Remote IP。
- **防住 WebRTC 不等于匿名。** DNS、账号登录和浏览器指纹仍可能暴露身份。
