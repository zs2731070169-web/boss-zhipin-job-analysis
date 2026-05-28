# 平台适配：MiniMax / Mavis

> 本文件为 `SKILL.md` 中 `{{...}}` 占位符在 **MiniMax / Mavis** 平台上的具体解析。
> 在执行 Skill 主流程前，请优先读取本文件并将下表中的占位符替换为对应工具/话术。

## 占位符映射

| 占位符 | MiniMax/Mavis 实际工具/话术 | 用途 |
|---|---|---|
| `{{browser_status}}` | `mavis browser status` | 浏览器连接状态查询 |
| `{{browser_navigate}}` | 加载 `mavis-browser` skill 后调用 `mavis browser tool` | 浏览器导航 |
| `{{vision}}` | `describe_images` 或 OCR | 图片/PDF 视觉识别 |
| `{{attachment_hint}}` | `<mavis-attachments>` 标签或 `<media src="文件路径" />` 标签 | 简历附件传递格式说明 |
| `{{browser_activation_hint}}` | 见下方「浏览器开启引导话术」 | 引导用户开启浏览器控制 |

## 浏览器开启引导话术

当 `mavis browser status` 检测到 browserBridge 未连接时，一次性告知用户完整的前置操作步骤，无需分步询问：

```
需要用你的 Chrome 浏览器来访问 Boss直聘岗位页面，请按以下步骤操作：

🔧 步骤1：开启 Mavis 插件的 Computer Use 功能
   1. 在 Chrome 地址栏输入：chrome://extensions
   2. 找到「Mavis Browser Bridge」插件
   3. 点击「详情」
   4. 开启「Computer Use」开关

🌐 步骤2：登录 Boss直聘（如已登录可跳过）
   1. 在 Chrome 中打开 www.zhipin.com
   2. 使用手机扫码或账号密码登录你的 Boss直聘账号
   3. 登录后把岗位链接重新发给我即可~

一次性搞定，开启 Computer Use 并登录后直接把链接发我就行！
```

> **注意**：此提示只出现一次（browserBridge 未连接时），内容涵盖插件开启 + 网站登录两步，
> 让用户一次性知道所有前置操作，无需来回确认。

## 平台特有注意事项

- **附件检测**：简历附件以 `<mavis-attachments>` 或 `<media src="文件路径" />` 标签形式出现在用户消息中，需识别这两种标签触发附件解析流程
- **Browser skill 依赖**：使用浏览器前需先**加载** `mavis-browser` skill，再通过 `mavis browser tool` 调用；不能直接调用工具
- **Computer Use 开关位置**：用户需在 Chrome → Mavis 插件 → 插件设置中开启 Computer Use

## 通用工具（无差异）

以下工具在两个平台上同名同用法，主文档中直接使用即可，不需要映射：

- `web_search`（用于薪资数据动态获取、企业背调）
