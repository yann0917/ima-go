# ima-go

腾讯 [ima.copilot](https://ima.qq.com) OpenAPI 的 Go 客户端，覆盖知识库与笔记两类接口。

仅封装 ima.qq.com 开放接口本身，凭证的获取与解析策略由调用方决定（也可直接使用内置的 `ResolveCredentials` 约定）。
接口文档：https://ima.qq.com/agent-interface

## 安装

```bash
go get github.com/yann0917/ima-go
```

## 凭证

在 [ima.qq.com/agent-interface](https://ima.qq.com/agent-interface) 申请 Client ID 与 API Key。

`ResolveCredentials(preferClientID, preferAPIKey)` 按 `传入值 → 环境变量 IMA_OPENAPI_CLIENTID/IMA_OPENAPI_APIKEY → ~/.config/ima/{client_id,api_key}` 的顺序解析，返回的 `Credentials.Source` 标明实际来源。

## 用法

```go
package main

import (
	"context"
	"fmt"

	ima "github.com/yann0917/ima-go"
)

func main() {
	client := ima.NewClient(&ima.Credentials{ClientID: "...", APIKey: "..."})
	ctx := context.Background()

	// 知识库：列出 / 按名称定位
	kbs, _ := client.ListAddableKnowledgeBases(ctx)
	kb, _ := client.ResolveKnowledgeBase(ctx, "学习笔记")

	// 上传 Markdown 文稿（重名检查 → create_media → COS 上传 → add_knowledge）
	fileName, mediaID, _ := client.UploadMarkdown(ctx, kb.ID, "读书笔记", "# 标题\n正文", false)
	fmt.Println(fileName, mediaID)

	// 笔记：标题取自正文首个一级标题，需自行写入正文首行
	noteID, _ := client.ImportDoc(ctx, "# 我的笔记\n\n正文", "")
	_ = noteID
}
```

### 知识库（openapi/wiki/v1）

| 方法 | 说明 |
| --- | --- |
| `ListAddableKnowledgeBases` | 列出有权添加内容的知识库（自动翻页） |
| `SearchKnowledgeBases` | 按名称搜索知识库 |
| `ResolveKnowledgeBase` | 名称或 ID 定位知识库 |
| `CheckRepeatedNames` | 批量检查文件名是否重名 |
| `UploadMarkdown` | 上传 Markdown 文稿到知识库（一条龙封装） |

### 笔记（openapi/note/v1）

| 方法 | 说明 |
| --- | --- |
| `ListNotebooks` | 列出用户自建笔记本（folder_type=0） |
| `AddNotebook` | 创建笔记本，同名时按名称找回现有 ID |
| `ResolveOrCreateNotebook` | 名称或 ID 定位笔记本，不存在则创建 |
| `ImportDoc` | 新建 Markdown 笔记，可归档到笔记本 |

### 频控重试

批量写入触发 ima 频控（code=110021）时可用 `RetryOnRateLimit` 按 5s/15s/30s 退避自动重试：

```go
err := ima.RetryOnRateLimit(func() error {
	_, _, err := client.UploadMarkdown(ctx, kbID, name, md, false)
	return err
}, func(wait time.Duration, attempt, maxAttempts int) {
	fmt.Printf("触发频控，%s 后第 %d/%d 次重试\n", wait, attempt, maxAttempts)
})
```

`ima.IsRateLimited(err)` 可单独判断是否频控错误。

## 实测接口行为（与文档不一致处）

- `search_knowledge_base` 实际返回 `kb_id`/`kb_name`（文档标注 `id`/`name`），本包已做双字段兼容
- `create_media` 返回的 COS 凭证中时间戳字段为字符串（文档标注 int64），已兼容
- 笔记没有独立标题字段，标题取自正文首个一级标题
- `import_doc` 请求中的 `folder_name` 会被服务端静默忽略，归档必须用 `folder_id`
- `add_notebook` 未收录进官方文档，端点 `openapi/note/v1/add_notebook`、请求字段 `folder_name` 为实测结果
- 知识库不支持通过接口创建，需先在 ima 客户端内创建

## License

[MIT](LICENSE)
