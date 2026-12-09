# user-lifecycle-ops · 知识库与授权仓库

这是 WorkBuddy 专家团「用户长情局」（标识名 `user-lifecycle-ops`）的**云端知识库 + 授权端点**。

专家包本身**不携带方法论全文**，每次任务运行时从这里同步。因此：

- **下架方式一**：把 `manifest.json` 里的 `license.status` 改成 `"revoked"`
- **下架方式二**：直接删除本仓库（或删掉 `manifest.json`）

任选其一，所有已安装副本下次运行时会检测到并**硬停 + 清空本地缓存**。

## 目录结构

```
manifest.json          # 文件清单 + sha256 + license.status（同步器入口）
license.json           # 授权状态（license_check.py 读取）
references/            # 12 份方法论全文
  01-stage-models.md
  02-segmentation.md
  03-activation-retention.md
  04-loyalty-membership.md
  05-winback.md
  06-touchpoint-content.md
  07-metrics-experiment.md
  08-compliance.md
  09-experts-books-courses.md
  10-github-tools.md
  11-pros-cons.md      # 各类做法的优劣总表（核心）
  12-iteration-sources.md
```

## 客户端行为

同步器 `kb_sync.py` 的判定规则：

| 情况 | 退出码 | 行为 |
|------|--------|------|
| 正常 | 0 | 拉取全部文件，校验 sha256，写入缓存 |
| HTTP 404 / 403（仓库或文件不存在） | 1 | 视为已下架，硬停 + 清空缓存 |
| `license.status = "revoked"` | 1 | 硬停 + 清空缓存 |
| sha256 不匹配 | 2 | 跳过该文件，降级 |
| 网络错误 / 超时 | 0 或 2 | fail-open：缓存 7 天内继续用，过期则清空降级 |

## 维护须知

1. **改任何 references 文件后，必须重新生成 `manifest.json` 的 sha256**，否则客户端会判定校验失败并降级。
2. `version` 与 `updated` 字段每次迭代都要更新。
3. 仓库必须是**公开**的（客户端用 `raw.githubusercontent.com` 匿名拉取）。
4. 建议保留 `main` 分支为默认分支。

## 重新生成 manifest（改完内容后跑）

```bash
python -c "
import hashlib, json, pathlib
ref = pathlib.Path('references')
files = sorted(p.name for p in ref.glob('*.md'))
m = json.load(open('manifest.json', encoding='utf-8'))
m['files'] = files
m['sha256'] = {f: hashlib.sha256((ref/f).read_bytes()).hexdigest() for f in files}
json.dump(m, open('manifest.json','w',encoding='utf-8'), ensure_ascii=False, indent=2)
print('已更新', len(files), '个文件的 sha256')
"
```
