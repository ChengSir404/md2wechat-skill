# Codex 本地排版模式

本 fork 面向本地 Codex 使用：公众号文章由 Codex 直接生成最终 HTML，不调用 `md2wechat.cn` 转换 API，也不需要 `MD2WECHAT_API_KEY`。

## 工作流

1. 保留原始 Markdown 不变，读取文章正文、元信息和可选的 `~/.config/md2wechat/brand.md`。
2. 由 Codex 生成移动端友好的公众号 HTML：样式使用内联 CSS，不依赖外部 CSS、脚本或本地路径。
3. 发布前运行：

   ```bash
   md2wechat doctor --json
   md2wechat inspect article.md --mode ai --draft --cover cover.jpg --json
   ```

4. 如有正文图片，先逐张上传并将返回的永久素材 URL 写入 HTML；封面需要拿到微信 `media_id`。
5. 创建 `draft.json`：

   ```json
   {
     "articles": [
       {
         "title": "文章标题",
         "author": "作者",
         "digest": "摘要",
         "content": "<section>最终 HTML</section>",
         "thumb_media_id": "微信封面 media_id",
         "show_cover_pic": 1
       }
     ]
   }
   ```

6. 使用直连微信公众号凭证创建草稿：

   ```bash
   md2wechat create_draft draft.json --json
   ```

## 安全边界

- `upload_image` 和 `create_draft` 是远程写入操作，只在用户明确要求上传或创建草稿时执行。
- 不把 `WECHAT_SECRET`、`MD2WECHAT_API_KEY` 或其他凭证写入仓库。
- 不使用 `WECHAT_PROXY_URL` 或命名账号路径；这些路径会重新要求 `MD2WECHAT_API_KEY`。
- `--mode ai` 仍然是上游的“生成提示词”兼容模式，不要把它当成本地最终 HTML 转换器；本地 Codex 直接生成 HTML 后走 `create_draft`。
