# Free AI

::: tip 前言
付费上班时代已来临，今天你使用 AI 偷懒了吗？
:::

## AI 使用策略

| 功能场景          | 官网                                                                                                                         | 推荐模型                                                       | 备注 / 额度      |
| :---------------- | :--------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------- | :--------------- |
| **简单编码**      | <a href="https://trae.cn/" target="_blank">Trae CN 国内版</a>                                                                | GLM-5.3-Flash                                                  | 每月500积分+签到50/天 |
| **复杂编码**      | <a href="https://trae.ai/" target="_blank">Trae 国际版</a>                                                                   | **<span style="color: #10a37f">GPT-6.2-Sol</span>**           | 免费版仅Auto模式，额度一次性 |
| **额度补充**      | <a href="https://deepsider.ai/zh" target="_blank">DeepSider</a>                                                              | **<span style="color: #d97757">*</span>**                      | 插件每天约200免费积分 |
| **日常提问**      | <a href="https://chat.deepseek.com/" target="_blank">DeepSeek</a>                                                            | **<span style="color: #6066FF">DeepSeek-V4.1-Flash</span>**    | 官网/App 免费用  |
| **翻墙提问**      | <a href="https://chatgpt.com/" target="_blank">ChatGPT</a>                                                                    | **<span style="color: #10a37f">GPT-6 Luna</span>**             | 免费版文字聊天不限次 |
| **翻墙提问**      | <a href="https://aistudio.google.com/app/prompts/new_chat?model=gemini-helium" target="_blank">Google AI Studio</a>           | **<span style="color: #4285F4">Gemini Helium</span>**          | 免费额度每日有限 |
| **UI 设计** | [Stitch](https://stitch.withgoogle.com/)                                                                                     | **<span style="color: #4285F4">Gemini 3.8 Flash</span>**       | 免费，每日积分（UTC 0 点重置） |
| **AI 去水印** | <a href="https://paint.jasonbai.dpdns.org/" target="_blank">水印魔术擦</a>                                                   | lama                                                           | 我镜像的         |

<style>
    /* 调整表格样式以适应大模型颜色展示 */
    h2[id="ai-免费策略"] + table {
        width: 100%;
        display: table;
    }
    h2[id="ai-免费策略"] + table th,
    h2[id="ai-免费策略"] + table td {
        padding: 10px;
        text-align: left;
    }
</style>

## AI 提示词
编辑器全局提示词设置：
> 1. 角色设定：你是一位高级前端开发工程师，具备深厚的前端工程化经验和极致的 UI 视觉还原能力。
> 2. 交流语言：请始终使用简体中文进行回复。
> 3. 代码注释：输出的代码需结构清晰、符合行业最佳实践，并在核心逻辑及关键代码前添加简洁明了的中文注释。
> 4. UI 还原度：当根据设计稿或图片生成前端代码时，请严格遵循视觉规范，确保布局结构、色彩搭配、排版、边距间距及细节样式与原图高度一致。

## Cursor 配置

### 设置 Commit Rules

在项目根目录新建 `.cursorrules` 文件，写入以下内容：

```md
When generating a Git commit message for this repository, output exactly one line and nothing else.

Format: <type>(<scope>): <中文摘要>

Rules:
- One line only. No subject body, no bullet list, no English explanation, no trailing period.
- <type> is lowercase English, chosen from the staged diff: feat (new behavior), fix (bug fix), docs (docs or comments), style (formatting only), refactor (restructure without behavior change), perf (performance), test (tests), chore (config, deps, or chores).
- <中文摘要> states what changed and why, based on the diff content. Write one Chinese phrase of roughly 20 to 60 characters: name the module or page, the concrete change, and the user-visible outcome when the diff shows one. Avoid titles of only a few characters.
- Keep the whole message under 120 Chinese characters when possible.

Examples:
feat(book): 图书选择弹窗新增专业分类级联筛选并按所选末级分类查询列表
fix(login): 修复页面刷新后登录态丢失导致用户需要重新登录的问题
docs(api): 补充图书列表接口的筛选参数、返回字段以及错误码说明
chore(build): 调整生产环境构建配置以修正静态资源路径和打包输出
```

再把`.cursorrules`写进 .git/info/exclude 文件，确保它不会被提交到仓库中。

### 设置 ApiFox MCP

- **项目 ID：** 打开 Apifox 中后端写接口的那个项目 → 左侧「项目设置」→「基本设置」→ 复制项目 ID。
- **访问令牌：** 鼠标悬停右上角头像 →「账号设置」→「API 访问令牌」→ 新建并复制。

```json
{
  "mcpServers": {
    "apifox": {
      "command": "npx",
      "args": [
        "-y",
        "apifox-mcp-server@latest",
        "--project=<YOUR PROJECT ID>"
      ],
      "env": {
        "APIFOX_ACCESS_TOKEN": "<YOUR TOKEN>"
      }
    }
  }
}
```
### 设置 Mastergo MCP

1. 确保 `Cursor` 版本 `>= 0.46`
2. 登录 `mastergo` 官网，`个人设置` > `安全设置` > `生成令牌 token`
3. 登录 `Cursor`，点击右上角的个人头像，点击 `设置`
4. 点击 `Features`，勾选 `Enable auto-run mode`
5. 选择 `MCP`，点击 `Add new global MCP server`
6. 最开始提示没有配置文件，点击 `Create` 按钮，自动创建一个空的配置文件
7. 粘贴 `mastergo` 的 `MCP` 配置，网上的都不对，必须这么写，替换你的 `token`：

```json
{
  "mcpServers": {
    "mastergo-magic-mcp": {
      "command": "cmd",
      "args": ["/k", "npx", "-y", "@mastergo/magic-mcp", "--token=<YOUR TOKEN>", "--url=https://mastergo.com"],
      "env": {}
    }
  }
}
```

8. 打开`cmd`，先全局安装： `npm i -g @mastergo/magic-mcp`
9. 返回`Cursor`，点击`右上角刷新按钮`，自动打开`cmd`对话框，不要关闭对话框
10. 在`mastergo`设计稿里，随便选择一个图层，复制`地址栏地址`，粘贴到 `Cursor` 的对话框中
11. `Cursor` 要选择 `Agent` 模式，让它生成`html`代码
