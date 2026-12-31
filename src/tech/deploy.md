# 站长之路

::: tip
DpDNS 免费域名 + 大善人 Cloudflare = 零成本建站！
:::

## 免费部署网页

### 1. **Github Pages**

将网站代码托管到 Github 仓库，开启 Pages 服务，即可实现免费的 https 网站。**微信内可直接打开**。

### 2. **Netlify Pages**

注册登录 [Netlify](https://www.netlify.com/)，新建 Site，选择 GitHub，选择对应的仓库，点击 Deploy。**微信内可直接打开**。

### 3. **Cloudflare Pages**

注册并登录 [Cloudflare](https://www.cloudflare-cn.com/)，新建 Pages，关联自己的 Github 仓库，仓库更新后，Pages 也会自动更新，非常方便。**但需要绑定自己的域名，才能在国内顺利打开。** 如果打不开，还需要关闭IPv6。如下文所述。

### 4. **Vercel Pages**

注册并登录 [Vercel](https://vercel.com/)，新建项目，关联自己的 Github 仓库，仓库更新后，Vercel 也会自动更新，非常方便。**但需要绑定自己的域名，才能在国内顺利打开。**

## 关闭 Cloudflare IPv6

免费用户无法通过在页面上的开关关掉，但是可以通过发请求的方式关掉 IPv6。**2026 年 12 月 17 日，国内突然对 Cloudflare 封锁升级，直接导致各种功能都无法连接。绑定自定义域名也打不开。因为所有请求直接被 reset，压根到不了 Cloudflare。但是 IPv4 地址可以。**

`ERR_CONNECTION_RESET` 对应的是：TCP 建上之后，`TLS ClientHello`（明文 SNI）被中间设备打了伪造 `RST`。刷新多次才成功，是因为 Chrome 双栈会先试 IPv6，失败后再碰 IPv4。

**原因：**

域名被分到了 Cloudflare 免费套餐那批IP `104.21.16.1`、`104.21.32.1` 在 V2EX、Cloudflare 社区、国内测速里反复出现：大陆尤其是 `移动` 对这批 IP 屏蔽/干扰最狠。

**IPv6 上的 SNI RST 更狠**

同一域名：IPv6 的 `80` 端口通、`443` TLS 被 RST；`cloudflare.com` 的别的 IPv6 却能握手。这是典型的 按 SNI/目标地址注入 RST，不是源站 `5xx`。

---

**默认域名在国内更差**

`*.workers.dev` 长期被 DNS 污染；`*.pages.dev` / `*.r2.dev` 也不稳定。

---

**全站关掉 AAAA：**

1. Cloudflare 右上角头像 → 我的个人资料 → API 令牌 → 创建令牌
2. 用「编辑区域 DNS」模板，或自定义权限加上 Zone → Zone Settings → Edit，区域选 jasonbai.dpdns.org。
3. 域名 概述 页右侧复制 区域 ID（Zone ID）。
4. 本机执行（把两处换成你的）：

```bash
curl -X PATCH "https://api.cloudflare.com/client/v4/zones/你的ZONE_ID/settings/ipv6" -H "Authorization: Bearer 你的TOKEN" -H "Content-Type: application/json" -d "{\"value\":\"off\"}"
```

## 免费站长之路

### 1. 开通 Github 个人账号

### 2. 注册免费域名 (DPDNS)

- **账号注册**：访问 [DigitalPlat Domains](https://dash.domain.digitalplat.org/signup?ref=4Yy2qKIrVx) 注册。建议使用自己的邮箱，地址信息参考 [美国地址生成器](https://www.meiguodizhi.com/)
- **申请域名**：登录后点击左侧 `注册` 菜单，输入你想要的子域名，后缀选择 `.dpdns.org` 检测可用性
- **完成注册**：如果可用，在弹窗中确认完成注册，例如：`xiaobai.dpdns.org`
- **到期续期**：域名永久免费，但需在到期前 180 天内手动续期一次，每次续期延长 365 天
- **详细教程**：[永久免费域名详细指南](https://juejin.cn/post/7564716291446325286)

### 3. 在 Cloudflare 上托管域名

- **添加站点**：登录 [Cloudflare](https://dash.cloudflare.com/)，点击 `添加站点`，输入你的域名（如 `xiaobai.dpdns.org`），计划选择 `Free`。
- **修改 NS 服务器**：Cloudflare 会给出两个名称服务器（Nameservers）。回到 DPDNS 平台，在域名管理界面将 NS 修改为 Cloudflare 提供的地址。
- **等待生效**：DNS 变更通常在几分钟内生效。完成后，你就可以在 Cloudflare 的 DNS 设置中自由管理解析记录了。
- **绑定应用**：托管后，可将 Cloudflare Pages 或 Workers 绑定到此域名，有效解决国内无法直接访问 `*.pages.dev` 或 `*.workers.dev` 的问题。
- **参考教程**：[DPDNS 托管到 Cloudflare 教程](https://blog.fridayssheep.top/archives/how-to-get-a-free-dpdns-domain)

### 4. 创建代码仓库 (GitHub)

- **新建仓库**：在 [GitHub](https://github.com/) 上创建一个新的公开或私有仓库，并将你的前端代码推送（Push）上去。
- **开启 Pages**：在仓库的 `Settings` -> `Pages` 中，将 `Build and deployment` 设置为从分支部署（通常是 `main` 分支的 `/root` 目录）。
- **访问限制**：完成后你会得到一个 `https://[username].github.io/[repo]/` 的链接。由于网络环境原因，该域名在国内经常无法直接访问，建议将其作为源码托管和自动部署的源头。

### 5. 部署 Cloudflare Pages

- **关联 GitHub**：登录 Cloudflare 控制台，进入 `Workers & Pages` -> `Pages`，点击 `Connect to Git` 并选择你的 GitHub 仓库。
- **构建配置**：如果你的项目是纯 HTML，则无需构建命令；如果是 Vue/React 等框架，需设置相应的 `Build command`（如 `npm run build`）和 `Output directory`（如 `dist`）。
- **绑定自定义域名**：在 Pages 项目的 `Custom domains` 中，绑定你之前在 Cloudflare 托管的子域名（如 `web.xiaobai.dpdns.org`）。
- **优势**：绑定域名后，国内用户可以非常稳定地访问你的网站，且支持自动集成生产环境的 SSL 证书。

### 6. 编写 Cloudflare Workers

- **Serverless 接口**：Cloudflare Workers 类似轻量级的后端接口，适合处理 API 转发逻辑。
- **解决域名屏蔽**：默认的 `*.workers.dev` 域名在国内是被屏蔽的。你必须在 Worker 的 `Triggers` -> `Custom Domains` 中绑定自己的域名（如 `api.xiaobai.dpdns.org`）才能正常调用。
- **代码实现**：使用 JavaScript 编写简单的 `fetch` 转发逻辑，并配置环境变量以确保安全。

### 7. 注册智谱 AI (中转方案)

- **获取密钥**：访问 [智谱 AI 开放平台](https://bigmodel.cn/) 注册账号，在控制台获取 `API Key`。
- **免费额度**：新用户有 200 万免费 Token 额度，支持所有模型，非常适合作为初学者的第一个 AI 接口。
- **安全提示**：API Key 是极其敏感的信息，切勿直接写在前端代码中，需通过边缘函数（Edge Functions）或服务器进行转发。

### 8. 注册 Gemini API 密钥

- **环境要求**：注册和使用 Google AI Studio 需使用特定地区的网络环境（如美国、新加坡等）。
- **获取途径**：访问 [Google AI Studio](https://aistudio.google.com/)，点击 `Get API key` 即可。
- **模型选择**：目前可以免费调用 API 接口的模型有： `Gemini-2.5-Flash`、`Gemini-2.5-Flash-Lite` 和 `Gemini-3-Flash`。
- **注意事项**：只能通过上面的边缘函数转发请求，并且模型字段的值必须全部小写。

### 9. 总结建议

- **最佳组合**：**GitHub** 托管代码 + **Cloudflare Pages** 部署前端 + **Cloudflare Workers** 转发 API 请求。
- **域名管理**：所有对外的服务（网页、接口）都建议绑定自己的 DPDNS 子域名，以获得最稳定的国内访问体验。
- **密钥管理**：务必将所有的 API Key 记录在本地的 `.env` 或备忘录中，因为平台通常只会在创建时完整显示一次。

## 免费国家查询

### 1. Country.is（最推荐，极简且开源）

专门用于判断 IP 所属国家的开源免费接口，无须注册 Key，支持 HTTPS 和跨域。

- **接口地址**：`https://api.country.is/`
- **返回示例**：`{"ip": "66.249.79.69", "country": "US"}`

```javascript
fetch("https://api.country.is/")
  .then((res) => res.json())
  .then((data) => {
    console.log("用户国家代码:", data.country); // 例如: "CN", "US", "JP"
  })
  .catch((err) => console.error("获取失败:", err));
```

_(注：如果需要城市或经纬度，可以加上参数 `?fields=city,location`)_

---

### 2. Cloudflare Trace（最稳定，几乎无并发限制）

利用 Cloudflare 的边缘节点接口，速度极快且不用担心第三方免费接口的额度限制。它返回的是纯文本，稍微截取一下即可。

- **接口地址**：`https://www.cloudflare.com/cdn-cgi/trace`

```javascript
fetch("https://www.cloudflare.com/cdn-cgi/trace")
  .then((res) => res.text())
  .then((text) => {
    // 使用正则提取 loc= 后面的两位国家代码
    const match = text.match(/loc=([A-Z]{2})/);
    const country = match ? match[1] : null;
    console.log("用户国家代码:", country);
  });
```

## 使用 shell 脚本部署网站

我们可以在本地通过 shell 脚本进行项目打包、代码提交、部署到服务器等操作。

1.  在项目根目录新建一个`deploy.sh`文件
2.  在 package.json 中添加 npm scripts

```javascript {3}
{
  "scripts": {
    "deploy": "sh deploy.sh"
  }
}
```

3.  编辑 deploy.sh，添加部署脚本

```shell
#!/bin/bash

# 确保脚本抛出遇到的错误，遇到错误退出
set -e

echo "Deploying website on xxx.xxx.xx.xxx ..."

# 生成静态文件
npm run build

# 将打包后的文件上传至目标服务器对应路径下
scp -r ./dist/* root@xxx.xxx.xx.xxx:/home/project
```

4.  部署网站

```shell
npm run deploy
# or
yarn deploy
```

## 下载防盗链图片

### 方法一

1. 在开发者工具里的 `Sources` 面板中查看图片,右击图片选择：`Save images as data uri`，图片变成 base64 文本。
2. 在网上找到[在线 Base64 转图片工具](https://phototool.cn/base64-img/)，粘贴文本，下载图片。

### 方法二

直接在所在网站的`控制台`里，输入以下代码，并替换最后的 class 属性值。

```js
// 方法：将背景图片转换为blob并下载
function downloadBackgroundImage(selector) {
  const element = document.querySelector(selector);
  const style = window.getComputedStyle(element);
  const backgroundImage = style.backgroundImage;
  const url = backgroundImage.slice(5, -2);

  fetch(url)
    .then((response) => response.blob())
    .then((blob) => {
      const link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "background-image.jpg";
      link.click();
      URL.revokeObjectURL(link.href);
    })
    .catch((error) => console.error("下载失败:", error));
}

// 使用示例
downloadBackgroundImage(".your-div-class");
```

## Nginx 开启 https

### 购买免费证书

> **DV 证书** ：域名验证型证书，证书审核方式为通过验证域名所有权即可签发证书。此类型证书适合个人和小微企业申请，价格较低，申请快捷，但是证书中无法显示企业信息。

阿里云上可以免费领取 **20 个免费 DV 证书**，每个证书**有效期 1 年**，领取地址：[https://www.aliyun.com/product/cas](https://www.aliyun.com/product/cas)，
领取完，申请绑定域名即可。

### 下载证书

下载 nginx 使用的证书，包括：**xxx.key**（私钥） 和 **xxx.pem** （证书）

### 上传证书

```sh
# 提前登录服务器，新建cert文件夹
# 然后在本地执行上传命令
scp xxx.key xxx.pem root@xx.xx.xx.xx:/etc/nginx/cert
```

### 配置 nginx

1.  首先编辑：`/etc/nginx/sites-available/default` 配置文件，设置 http 请求重定向到 https：

```sh
server {
    listen 80;
    # 填写绑定证书的域名
    server_name xxxxxx.com;
    #强制将http的URL重写成https
    rewrite ^(.*) https://$server_name$1 permanent;
}
```

2.  添加监听 443 端口的配置文件: luban

```sh
# 在/etc/nginx/sites-available/路径下新建luban文件
server {
  # SSL configuration
	listen 443 ssl default_server;
	listen [::]:443 ssl default_server;

	server_name xxx.com;

	ssl_certificate  /etc/nginx/cert/xxx.pem;
	ssl_certificate_key /etc/nginx/cert/xxx.key;

	root /home/xxx;

	index index.html index.htm index.nginx-debian.html;

	location / {
		try_files $uri $uri/ =404;
	}
}
```

3.  建立软连接并重启服务

```sh
ln -s /etc/nginx/sites-available/luban /etc/nginx/sites-enabled/luban
nginx -s reload
```
