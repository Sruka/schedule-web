# 排班日历

单文件网页排班工具：拖拽排班、全职/兼职分组、复制周排班、最少人数提醒、离职记录、导出 Excel。
页面部署在 GitHub Pages，排班数据存到一个私有仓库的 `data.json`。

## 部署（给小助手）

需要两个仓库：

| 仓库 | 可见性 | 内容 |
|---|---|---|
| `schedule-web`（名称随意） | 公开 | `index.html`、`README.md` |
| `schedule-data`（名称随意） | **私有** | `data.json`（首次连接时自动生成） |

1. 新建公开仓库，把 `index.html` 和 `README.md` 上传到根目录。
2. 进入 Settings → Pages，Source 选 “Deploy from a branch”，分支选 `main`，目录选 `/ (root)`。
3. 新建私有仓库存数据，建议初始化时勾选添加 README。
4. 生成令牌：GitHub 头像 → Settings → Developer settings → Fine-grained personal access tokens。
   - Repository access：只选数据仓库。
   - Permissions → Repository permissions → Contents：Read and write。
5. 打开 Pages 网址，在左侧 “GitHub 云端存档” 填用户名（仓库所有者）、数据仓库名、令牌，点 “连接”。

## 使用须知

- 每台设备都要填一次令牌。令牌保存在该浏览器里，公用电脑用完请点 “断开并清除令牌”。
- **不要把令牌写进代码或提交到任何仓库。**
- 同一 `用户名.github.io` 下的其他网页能读到浏览器里的令牌，只放自己信任的页面。
- 令牌有有效期，过期后重新生成并连接。
- 改动约 2 秒后保存，左下角显示状态。每次保存是一次提交，可在提交历史里找回旧版本。
- 首次连接时，如果数据仓库里已有 `data.json`，会覆盖本机数据。
- 多人同时修改时，后保存的一方会载入最新版本，需要重做刚才的修改。
- 导出 Excel 依赖 cdnjs 上的 SheetJS，需要能访问该网站。
