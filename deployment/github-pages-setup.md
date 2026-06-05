# GitHub Pages 部署说明（适用于隐私条款页面）

## 1. 目录约定
在仓库中已新增：
- `legal/terms-of-service.md`
- `legal/privacy-policy.md`
- `legal/account-delete-support.md`

这些文件可直接作为 Markdown 页面发布，适配 GitHub Pages（以项目根目录文档托管时）。

## 2. 推荐部署方式
### 方式 A（最简单）
1. 在仓库 Settings → Pages  
2. Source 选择 `Deploy from a branch`  
3. Branch 选 `main`，目录按你仓库结构选择：
   - 若你将文件放在根目录：目录选 `/`
   - 若你使用子目录：目录选 `/docs` 并确保 `docs` 下有 `legal` 文件夹
4. 保存后将得到类似（优先使用 `.../legal/*.md` 和 `.../legal/*/` 任一可达）：
   - `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/terms-of-service/`
   - `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/privacy-policy/`
   - `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/account-delete-support/`

### 方式 B（根站）
1. 将上述文件改为 `index.md` 等放在仓库根目录后再发布；  
2. 对现有文档结构影响较小的场景建议优先方式 A。

## 3. 页面兼容性注意
- 建议在 App 中链接到上方地址（HTTPS）并配置可回退文案。
- 建议设置 App 内“法律页”按钮：打开内嵌 WebView 或外部 Safari。
- 页面内避免引用外部脚本，保证最小化可访问性与稳定性。

## 4. 常见问题
- 若页面 404：检查文件路径是否包含大写字母大小写敏感问题。
- 若链接尾部斜杠导致 404：可在 App 中尝试同时兼容 `.md` 与 `/` 结尾路径。
