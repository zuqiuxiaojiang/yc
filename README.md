# Raw 直链

各个平台的Raw 直链（纯文本/文件原始内容） 格式，按平台类型分成了几类。

## 🐙 Git 代码托管平台

这类平台的核心技巧通常是把网页浏览链接里的 blob 替换为 raw。

### GitHub

· 标准格式：https://raw.githubusercontent.com/{用户名}/{仓库名}/{分支名}/{文件路径}
· 备用格式：https://github.com/{用户名}/{仓库名}/raw/{分支名}/{文件路径}（将网页URL中的 blob 直接替换为 raw 也可）。

### Gitee（码云）

· 主域名：https://gitee.com/{用户名}/{仓库名}/raw/{分支名}/{文件路径}（会自动重定向）
· 独立域名：https://raw.giteeusercontent.com/{用户名}/{仓库名}/raw/{分支名}/{文件路径}

### GitCode（AtomGit）

· 静态资源域名（推荐）：https://raw.gitcode.com/{owner}/{repo}/raw/{分支或Commit}/{文件路径}
· API 接口格式：https://api.gitcode.com/api/v5/repos/{owner}/{repo}/raw/{文件路径}?ref={分支}
· 备用域名：如果 raw.gitcode.com 被拦截，可尝试将域名替换为 raw.atomgit.com。

### GitLab（含自建实例）

· 标准格式：https://{GitLab域名}/{用户名}/{仓库名}/-/raw/{分支名}/{文件路径}
· 注意：路径中必须包含 /-/，这是 GitLab 的固定格式。

### Bitbucket

· 标准格式：https://bitbucket.org/{workspace}/{repo}/raw/{分支或Commit}/{文件路径}。

---

## 🚀 CDN 加速服务（针对 GitHub）

如果直连 GitHub 速度不理想，可以使用以下 CDN 加速服务，无需修改文件，仅调整链接格式。

### jsDelivr（推荐）：
https://cdn.jsdelivr.net/gh/{用户名}/{仓库名}@{分支名}/{文件路径}
### FastGit 镜像：
将域名 raw.githubusercontent.com 替换为 raw.fastgit.org。
### GitMirror 镜像：
将域名 raw.githubusercontent.com 替换为 raw.gitmirror.com。

---

## ☁️ 云存储 / 对象存储 (OSS/COS 等)

阿里云 OSS、腾讯云 COS、七牛云 Kodo 等对象存储服务的直链格式高度统一：
https://{你的自定义域名或Bucket域名}/{文件完整路径}

关键点：直链是否可用，取决于存储桶（Bucket）的读写权限。文件必须设置为“公共读”，否则链接无法被直接访问。

---

## 📁 个人云盘 / 网盘

这类平台通常默认打开预览页，需要手动修改参数才能获得直链。

### Dropbox

将分享链接末尾的 ?dl=0 或 &dl=1 修改为 ?raw=1，即可强制浏览器直接渲染文件内容。

### Google Drive

从分享链接中提取 FILE_ID，然后使用格式：https://drive.google.com/uc?export=view&id={FILE_ID}。

### OneDrive

方法一：通过网页版“详细信息”面板复制路径字段（Path）。
方法二：将分享链接进行 URL 编码，拼接到 API 模板 https://api.onedrive.com/v1.0/shares/u!{编码后的链接}/root/content 后。

---

## 📝 通用注意事项

1. 私有仓库：上述格式大多针对公开仓库。如果是私有仓库，通常需要生成个人访问令牌（PAT） 并附加在请求中才能访问。
2. 同步延迟：CDN 和镜像服务（如 jsDelivr）存在缓存，刚推送的文件可能无法立即通过加速链接获取最新版本。
3. GitCode 的 WAF：raw.gitcode.com 域名有时会对特定文件类型（如脚本）触发安全拦截（WAF），如果遇到 418 等错误，可以尝试更换为 api.gitcode.com 的接口格式。