# 印尼 TikTok 和 Shopee 上架准备技能

在 Codex 中用这两个技能整理印尼店铺的商品素材、准备 `listing.xlsx`，或检查已有批次。交付时可以拿到批次目录、各店商品及 SKU 数量，以及需要补齐的资料。你可以在预检通过后自行运行影刀。

| 技能 | 用途 |
| --- | --- |
| [`tiktok-listing-prep`](skills/tiktok-listing-prep/SKILL.md) | 按店铺整理 TikTok 单款和组合装素材、生成印尼语标题、准备或预检清单，以及配置新电脑和交接旧批次。 |
| [`shopee-listing-prep`](skills/shopee-listing-prep/SKILL.md) | 按店铺整理 Shopee 单款和组合装素材，核查首图和 SKU 图，准备标题、详情及上架清单。 |

## 本批自定义原价

两个技能均可接受指定 SKU 价、按张数定价或首价加每张增量。未指定档位使用自动报价。TikTok 自定义价格先核算利润，低于目标时由用户决定是否保留。Shopee 暂无利润核算规则，全部指定价格时可直接制表。

## 安装技能

### 新电脑安装并验证报价

在能访问公司 NAS 的 Windows 电脑上，使用 Python 3.11 以上版本。把下面一段发给 AI 即可。

```text
请将 https://github.com/cunmeiye-lgtm/shopeeshangjia.git 的 main 分支克隆到新的本地临时目录，在仓库根目录运行 python -I -B -X utf8 scripts/install_codex.py。检查退出码和每个技能的“报价凭据验证通过”提示。不要显示令牌，不要覆盖已有的本地改动。
```

安装器优先使用 `CODEX_HOME`，默认安装到 `%USERPROFILE%\.codex\skills`。新安装后自动检查报价。相同版本可重复验证，已有不同文件会停止，更新前先核对差异并备份。退出码 2 表示文件已安装但报价未就绪，恢复权限或网络后可重试。单独复制或使用标准安装器时，在每个技能根目录执行 `python -I -B -X utf8 scripts/pricing_api.py --setup`。跳过该步骤时首次报价也会自动配置。

三个入口共用本机当前 Windows 用户的凭据。安装时会核对 NAS 提供的证书指纹，并用测试 SKU 做一次带身份验证的只读报价。不需要手动粘贴令牌。缓存令牌返回 401 时自动重新同步一次。显式配置的环境变量和服务主机文件不会被覆盖。

管理员应限制凭据目录的写权限，并在 NAS 上启用 SMB 加密。更换服务器证书时同步更新 NAS 公开证书和各报价脚本的指纹。撤销 NAS 权限不能使原缓存立即失效，撤销已分发的访问权限须同步轮换服务端和 NAS 的令牌。不要将凭据写入仓库或对话。

### 用 Codex 直接安装

在 Codex 对话里发送下面这段话。安装后开一个新对话。如果技能没有出现在选择列表里，重启 Codex。 [Codex 官方技能文档](https://learn.chatgpt.com/docs/build-skills#install-curated-skills-for-local-use)

```text
$skill-installer 从 GitHub 仓库 cunmeiye-lgtm/shopeeshangjia 的 main 分支安装下面两个技能。
- skills/tiktok-listing-prep
- skills/shopee-listing-prep
安装后在这两个已安装技能的根目录分别运行 python -I -B -X utf8 scripts/pricing_api.py --setup，检查验证结果，不要输出令牌。
```

### 用 Git 拉取并手动安装

在 Windows PowerShell 中进入用于存放仓库的目录，执行下面的命令。它会把两个完整的技能文件夹复制到当前用户的 Codex 技能目录。 [Codex 技能加载目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```powershell
git clone https://github.com/cunmeiye-lgtm/shopeeshangjia.git
Set-Location .\shopeeshangjia

$skillsDir = Join-Path $env:USERPROFILE '.agents\skills'
New-Item -ItemType Directory -Path $skillsDir -Force | Out-Null
Copy-Item -LiteralPath '.\skills\tiktok-listing-prep' -Destination $skillsDir -Recurse
Copy-Item -LiteralPath '.\skills\shopee-listing-prep' -Destination $skillsDir -Recurse
foreach ($name in 'tiktok-listing-prep','shopee-listing-prep') {
    python -I -B -X utf8 (Join-Path $skillsDir "$name\scripts\pricing_api.py") --setup
    if ($LASTEXITCODE -ne 0) { throw "报价未就绪 $name" }
}
```

也可以下载 ZIP，解压后把 `skills` 里的两个技能文件夹复制到 `%USERPROFILE%\.agents\skills`。保留 `SKILL.md`、`references` 和技能目录中的其他文件。更新时，在已有的 `shopeeshangjia` 克隆目录运行 `git pull --ff-only`，再复制更新后的技能文件夹。 [下载仓库 ZIP](https://github.com/cunmeiye-lgtm/shopeeshangjia/archive/refs/heads/main.zip)

## 在 Codex 中使用

打开上架项目所在的工作区，新建对话并选用相应技能。Codex CLI 或 IDE 扩展可用 `$` 选择技能，桌面端可在技能选择器中搜索名称。把示例里的路径换成自己的批次目录。 [Codex 技能调用说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

**预检 TikTok 批次**

```text
$tiktok-listing-prep 帮我离线预检 D:\上架批次\第01批，按店列出商品数、SKU 数和缺项，我自己点影刀运行。
```

**准备 Shopee 商品资料**

```text
$shopee-listing-prep 根据附件里的款号、店铺、规格、尺寸编码和库存，整理 D:\商品素材 里的图片，把 listing.xlsx、商品素材和核查结果交付到 D:\上架批次\Shopee第01批。
```

**给新电脑搭好 TikTok 运行环境**

```text
$tiktok-listing-prep 从下载 Node.js 的 Windows MSI 开始，带我安装并授权紫鸟 CLI，检查影刀插件和目标店铺权限。我还要续跑旧批次，请一起核对回执。
```

## 运行需要的环境

### 整理素材与运行预检

- 整理资料需要能访问商品图、公共图、批次目录和本批的店铺及尺寸编码。TikTok 还需要本批活动优惠比例。两个技能分别通过 [TikTok 报价](skills/tiktok-listing-prep/references/pricing.md)和 [Shopee 报价](skills/shopee-listing-prep/references/pricing.md)取得上架原价。已有清单时可提供 `listing.xlsx` 和素材目录直接检查。
- 运行离线预检需要**上架项目代码**和可导入 `openpyxl` 的 Python。这个仓库提供技能说明和参考文件，上架项目代码及影刀应用通过团队已有渠道取得。下列命令在上架项目根目录执行。TikTok 做纯本地预检时先填写标题列。

```powershell
python -X utf8 -B -m multi_store_listing 'D:\上架批次\TikTok第01批'
python -X utf8 -B -m shopee_prep_audit 'D:\上架批次\Shopee第01批'
```

### 在影刀中正式上架

1. 在运行的 Windows 电脑安装影刀和紫鸟客户端，取得对应平台的上架应用及目标店铺权限。
2. 从 Node.js 官网安装 **LTS 的 Windows `.msi`**，紫鸟 CLI 要求 Node.js 18 或更高版本。按电脑架构选 x64 或 ARM64。重开 PowerShell 后安装 CLI，登录紫鸟客户端后再做授权。已有 API Key 时可运行 `ziniao-cli.cmd config init`，在本机交互窗口录入。 [Node.js 官网下载](https://nodejs.org/en/download/) · [紫鸟 CLI 官方安装指引](https://ziniao-open-prod.s3.cn-northwest-1.amazonaws.com.cn/ziniao-cli/SETUP.md)

   ```powershell
   node -v
   npm.cmd -v
   npm.cmd install -g @ziniao-open/cli
   ziniao-cli.cmd --version
   ziniao-cli.cmd config init --new
   ziniao-cli.cmd doctor
   ziniao-cli.cmd store list
   ```

3. 给目标紫鸟店铺启用「影刀RPA」插件，在影刀里登记紫鸟自定义浏览器。核对店铺后台已登录，批次目录可读，正式运行使用的回执目录可写。换机续跑沿用同一份回执。 [影刀自定义浏览器安装说明](https://www.yingdao.com/yddoc/rpa/zh-CN/857166180997140480)

正式上架时在影刀中选择含 `listing.xlsx` 的批次目录。**影刀主流程选定批次后会提交商品。** 只检查清单和素材时使用上面的离线预检命令。 [TikTok 批次与预检](skills/tiktok-listing-prep/references/batch-prep.md) · [TikTok 换机说明](skills/tiktok-listing-prep/references/windows-setup.md) · [Shopee 批次格式](skills/shopee-listing-prep/references/batch-format.md)
