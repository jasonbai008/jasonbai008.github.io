# 海上冲浪

::: tip 前言
世界那么大，我想去看看
:::

## 软件下载

- [v2rayNG](https://v2rayng.2dust.link/)（**Android**）
- [v2rayNG](https://v2rayn.2dust.link/)（**Windows**）

## 节点网站

- [https://github.com/free-nodes/v2rayfree](https://github.com/free-nodes/v2rayfree) 已失效

## 订阅地址

- [https://fq.jasonbai.dpdns.org](https://fq.jasonbai.dpdns.org) 已失效
<!-- - [https://raw.githubusercontent.com/free-nodes/v2rayfree/main/sub](https://raw.githubusercontent.com/free-nodes/v2rayfree/main/sub) -->

## 移动端教程

以 `v2rayNG` 主界面操作为准。先添加并更新订阅，再测延迟、筛节点开代理，用完后点停止即可。

### 1. 新增订阅分组

打开 `v2rayNG` -> 点击左上角 `≡` 菜单 -> 选择 `订阅分组设置`。

<div style="max-width:360px">

![订阅分组设置](/rayn/m1.jpg)

</div>

### 2. 填写订阅信息

点击右上角 `+` 号，增加新订阅。进入订阅编辑页后填写 `备注`（如 `BaiFree`）-> 将上方的 `订阅地址` 粘贴到 `可选地址 (url)` -> 确认 `启用更新` 为开启 -> 点击右上角对钩保存。

<div style="max-width:360px">

![填写订阅](/rayn/m2.jpg)

</div>

### 3. 更新订阅节点

返回主页面 -> 点击右上角 `⋮` 菜单 -> 选择 `更新订阅`，等待节点列表刷新。刷新完成后可再点 `⋮` -> 选择 `删除无效配置`，只保留当前可用节点。

<div style="max-width:360px">

![更新订阅](/rayn/m3.jpg)

</div>

### 4. 测试节点延迟

点击右上角 `⋮` 菜单 -> 选择 `测试配置真连接`。测试完成后看节点右侧数值：越小越快，`-1ms` 表示该节点不可用。

<div style="max-width:360px">

![测试延迟](/rayn/m4.jpg)

</div>

### 5. 选节点开代理

在列表中点选一个延迟较低的节点 -> 点击右下角圆形按钮启动。出现 `启动服务成功` 且按钮变为橙色方块，即表示已连接。

打开浏览器访问 [Google](https://google.com)，能打开即表示翻墙成功。若当前节点变慢，再选一个延迟更低的节点即可。

<div style="max-width:360px">

![开启代理](/rayn/m5.jpg)

</div>

### 6. 停止科学上网

再次点击右下角橙色停止按钮，连接断开后即可正常访问国内网站。

## 电脑端教程

以 `v2rayN` 主界面操作为准。先添加并更新订阅，再测延迟、选节点开代理，用完后清除系统代理即可。

### 1. 添加订阅分组

打开 `v2rayN` 主界面 -> 点击工具栏上的 `+`。

![添加订阅](/rayn/1.png)

### 2. 填写订阅信息

在弹窗中填写 `别名`（如 `v2rayFree`）-> 将上方的 `订阅地址` 粘贴到 `可选地址 (Url)` -> 确认 `启用更新` 为开启 -> 点击 `确定`。

![填写订阅](/rayn/2.png)

### 3. 更新订阅节点

点击菜单栏 `订阅分组` -> 选择 `更新当前订阅 (不通过代理)`，等待节点列表刷新。

![更新订阅](/rayn/3.png)

### 4. 测试节点延迟

点击工具栏上的闪电图标 `一键测试真连接延迟`。测试完成后看 `延迟 (ms)` 列：数值越小越快，`-1` 表示该节点不可用。

![测试延迟](/rayn/4.png)

### 5. 选节点开代理

在列表中选中一个延迟较低的节点（按 `Enter` 选中）-> 点击窗口底部代理模式下拉框，选择 `自动配置系统代理` -> 右侧路由规则选择 `V4-绕过大陆(WhiteList)`。

打开浏览器访问 [Google](https://google.com)，能打开即表示翻墙成功。若当前节点变慢，再选一个延迟更低的节点即可。

![开启代理](/rayn/5.png)

### 6. 停止科学上网

点击窗口底部代理模式下拉框 -> 选择 `清除系统代理`。代理关闭后即可正常访问国内网站。
