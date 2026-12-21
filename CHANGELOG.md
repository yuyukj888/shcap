# 更新日志

## v1.0.6 — 2026-12-21

### QQ 3.2.35-54395 封包偏移补齐

- **背景**：镜像内 QQ 为 3.2.35-54395，但继承自 NapCat 4.18.42 的偏移表只到 3.2.34-53644，导致 PacketBackend 初始化失败降级，`send_packet`、`get_unidirectional_friend_list` 等封包能力不可用。
- **补齐偏移**：`napi2native.json` / `packet.json` 新增 `3.2.35-54395-x64`、`3.2.35-54395-arm64` 条目（x64 packet 表值按惯例为真实偏移 ×2）。x64 值经签名扫描在 54395 `wrapper.node` 上独立复算验证（唯一命中 + 函数入口校验 + packet 间距交叉验证），arm64 值来自社区维护分支的 96 词窗口移植与真机验证；并在生产容器实测通过（Hook 初始化成功、封包动作与 OneBot 收发均正常）。
- **预置 3.2.36**：偏移表新增 `3.2.36-55723-x64`（签名扫描唯一命中、间距校验通过）与对应 `appid.json` 条目，自行更换 3.2.36 deb 包即可启用；另补 Windows `9.9.37-54395-x64` napi 条目保持表完整。
- **listener 容错**：`NodeIKernelGroupListener` 新增 9.9.37 回调 `onGroupAIOSlotInfoChange` 空实现，避免内核调用缺失方法时事件静默丢失。

### QQ 3.2.36-55723 镜像适配

- **新增 `deploy/Dockerfile.qq336`**：把基础镜像 QQ 换成 3.2.36-55723，生产容器实测通过（快速登录、封包、OneBot 收发、AstrBot 反向 WS 全链路正常）。
- **内核返回结构兼容**：9.9.38 内核 `sendSsoCmdReqByContend` 返回 `{result, errMsg, rsp}`（旧版为 `{rspbuffer}`），`NativePacketClient` 双结构兼容，`rsp` 按 latin1 还原原始字节。
- **版本配置同步（重要修复）**：镜像内升级 QQ 后，数据卷 `versions/config.json` 的 `curVersion` 若仍停留在旧版，SSO 包头版本号与内核不一致，服务端对 `OidbSvcTrpcTcp` 封包报 `145 请求包解析失败`（rkey、群打卡等不可用）。entrypoint 启动时自动把 `curVersion`/`buildId` 同步为镜像 QQ 版本。
- **构建版本号来源**：vite 版本插件改为从 `yuyukj888/shcap` 获取 tag（原为上游 NapCat 仓库）。

### 版本

- 根 `package.json` 版本号升至 `1.0.6`。

## v1.0.5 — 2026-11-19

### 邮件告警重做（内置看门狗）

- **HTML 邮件模板**：掉线 / 恢复两封邮件改为响应式 HTML（深色模式、手机与电脑自适应），带状态色带、
  指标条、事件时间线、最近日志、命令注解与可点面板入口，替换原来两行纯文本。
- **「发送测试邮件」发模板预览**：测试邮件即真实告警样式，配置完可直接看效果。
- **状态落盘**：上次在线状态写入 `config/mail_state.json`，进程重启后不会把「恢复上线」当成启动基线吞掉；
  掉线、恢复都不再受冷却窗口限制，状态一变就发信。
- **发送结果可见**：成功 / 失败 / 异常都写日志（`[SHCAP] 邮件已发送 …`、`[SHCAP] 邮件发送失败（…）: 原因`），
  发不出去时不再静默。
- **去掉「提醒冷却」配置项**：冷却逻辑已被状态落盘取代，WebUI 邮件页不再显示该字段（旧配置里的
  `cooldownMinutes` 仍会被读取，不影响升级）。

### 重启后保持登录

- `deploy/docker-compose.yml` 增加 `hostname: "SHCAP的电脑"`，避免容器重建后主机名变化被 QQ 当成新设备。
- 增加 `stop_grace_period: 60s` 与可选 `NAPCAT_QUICK_PASSWORD`，让 `docker stop` 有时间把登录态写回卷，
  快速登录票据失效时还可用密码回退。
- README 增补「重启后保持登录」章节：说明 `entrypoint.sh` 里 `gosu ... qq` 需改为 `exec gosu ... qq`，
  QQ 进程才能直接收到 SIGTERM 并正常退出。

### 版本

- 根 `package.json` 版本号升至 `1.0.5`。
