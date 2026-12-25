<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="文章转 Instagram Carousel：把一篇文章拆成 5–6 张图卡，每张都对得回原文">
</p>

用 Codex 把一篇文章拆成 5–6 张 1080 × 1080 的 Instagram 图卡，再写好 Caption 和 hashtag。图卡在自己的电脑上生成，看过、点头，才发布。

## 每张图卡都要有原文依据

AI 写的每张图卡都要附上原文里的一句话。在原文找不到这句话，就不会生成图卡。随附的示例（虚构内容）是这样拆的：

| 原文 | 图卡标题 |
|---|---|
| 交接工作前，先写清楚下一步要做什么。 | 交接时，写清下一步 |
| 如果有两个人会帮忙，也要说明最后由谁确认。 | 写上负责人 |
| 旧版本还需要保留时，标明哪个才是目前的版本。 | 附上最新版 |

完整的[示例文章](example/article.md)和[图卡文案](example/carousel.json)都在仓库里。这一步只核对句子有没有出现在原文，意思对不对还是要自己看。

## 先跑一次示例

需要 Node.js 22 或更新版本、Chrome，以及支持中文的系统字体。

```sh
npm ci
npm run demo
npm test
```

打开 `example/preview.jpg` 看总览，单张图在 `example/media/`。示例稿不能发布，检查和发布命令都会拦下它。

Chrome 装在别的位置，可以用 `CHROME_PATH` 指定 Chrome 或 Chromium 的可执行文件。

## 处理自己的文章

1. 让 Codex 按[工作流 Prompt](PROMPT.md) 准备图卡文案。每篇稿件保存为 `runs/<稿件名>/article.md` 和 `runs/<稿件名>/carousel.json`。
2. 生成图卡和预览，记下终端显示的版本号：

   ```sh
   node preview.mjs runs/<稿件名>
   ```

3. 看过预览和 Caption 后，核对这个版本。命令会按顺序列出图卡路径和 Caption：

   ```sh
   node preview.mjs --check runs/<稿件名> <版本号>
   ```

4. 用已登录 Instagram 的 Chrome 上传。Codex 的 Chrome 扩展可能需要开启本机文件访问，见[浏览器扩展说明](https://learn.chatgpt.com/docs/chrome-extension#upload-files)。

核对之后又改了文章、文案或图片，旧的版本号就不能用，要重新预览。只要一张图时，在稿件 JSON 里写 `"format": "single"`。

## 可选：用 Meta API 发布

浏览器路线只需要正常的 Instagram 登录，这一段可以跳过。API 路线只支持 Carousel，需要 Instagram 专业账号、带发布权限的 Instagram Login token 和 Cloudinary。

先把 `.env.example` 复制成本机 `.env`，填入自己的资料，并限制该文件的权限（例如 `chmod 600 .env`，只让自己读写）。

- `node --env-file=.env publish.mjs check-account` 核对目标账号及发布额度。
- 准备好要发布时，把 `IG_PUBLISH_MODE` 设为 `review`。
- `node --env-file=.env publish.mjs publish runs/<稿件名> --approved <版本号>` 发布核对过的版本。

发布记录保存在本机 `.publish-state/`。Instagram 的回复不明确时，脚本会停下来请你先到 IG 核对，避免重复发文。

官方文件：[Instagram Login](https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login) · [Meta 发布文档](https://developers.facebook.com/documentation/instagram-platform/content-publishing) · [Cloudinary 签名上传](https://cloudinary.com/documentation/authentication_signatures)

## 资料会去哪里

- 渲染在本机进行。`runs/` 里的文章和稿件，还有 `.env`，都不会进 Git。
- 走 API 路线时，已批准的 JPEG 会上传到你的 Cloudinary，让 Meta 读取。
- 用 Codex 拆文章时，文章内容会交给 Codex 处理。
