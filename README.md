# nuget-mirror

自托管的 NuGet 镜像源。在 GitHub 网页上写几行 `dotnet add package`，Actions 自动从在线源拉取这些包和全部依赖，生成静态 NuGet v3 源并发布到 Cloudflare，得到一个可直接用于 `dotnet restore` 的源：

```
https://nuget-mirror.yume-hatsuyuki.moe/v3/index.json
```

## 工作流程

```
packages.txt ──push──▶ mirror.yml ──▶ nupkg-packages/ ──commit to main──▶ publish.yml ──▶ deploy 分支 ──▶ Cloudflare
 (网页上编辑)         拉包 + 全部依赖    (合并, 只增不删)                    gen_feed.py 生成 v3 源     (单提交,强推)   wrangler deploy
```

全部构建都在 GitHub Actions 里完成，Cloudflare 只负责把 `deploy` 分支的内容部署出去，不运行任何构建命令。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `packages.txt` | 要拉取的包清单，一行一条 `dotnet add package` |
| `nupkg-packages/` | 镜像的实际内容，所有 `.nupkg` 都在这里 |
| `gen_feed.py` | 把 `nupkg-packages/` 生成静态 NuGet v3 源（restore、包元数据、搜索索引） |
| `src/worker.js` | Worker，只处理 `/v3/search` 和 `/v3/autocomplete`，数据来自生成的 `search-index.json` |
| `wrangler.jsonc` | Cloudflare 部署配置：静态资源目录 `./public` + 上述 Worker |
| `scripts/prepare.sh` | 把 `packages.txt` 转成临时项目，供 `mirror.yml` 和 `verify.yml` 共用 |
| `.github/workflows/mirror.yml` | 拉包并提交到 `main`，有变化时调用 `publish.yml` |
| `.github/workflows/publish.yml` | 生成静态源，整理后强制推送到 `deploy` 分支 |
| `.github/workflows/verify.yml` | 手动运行，验证镜像是否完整 |
| `NuGet.Config.example` | 使用镜像的配置示例 |

分支说明：

- `main`：源码、包清单和 `nupkg-packages/`，日常只改这里。
- `deploy`：由 `publish.yml` 自动生成，只有一个提交，每次发布都会被强制覆盖，**不要手动修改**。其中的 `.nupkg` 与 `main` 里的是同一份内容，Git 会按内容去重，不会让仓库体积翻倍。

## 一次性设置

### 1. GitHub

不需要改 Settings 里的 Workflow permissions。`mirror.yml` 和 `publish.yml` 已经在 YAML 里声明了 `permissions: contents: write`，这个声明优先于仓库或组织的默认值，所以默认设置保持只读也能正常提交和推送。

只有两种情况会挡住它：

- `main` 开了分支保护或规则集：需要允许 `github-actions[bot]` 直接推送（或加入绕过名单），否则 `mirror.yml` 无法提交。`deploy` 分支不要加保护，它每次都是强制推送。
- 组织限制了可用的 Actions：本仓库只用 GitHub 官方的 `actions/checkout` 和 `actions/setup-dotnet`。

### 2. Cloudflare

Workers & Pages → Create → 连接 Git，选择 `Yuki-House/nuget-mirror`（Cloudflare 的 GitHub App 需要已安装到 Yuki-House 组织）。

| 字段 | 填写 |
| --- | --- |
| 项目名称 | `nuget-mirror`（必须与 `wrangler.jsonc` 的 `name` 一致） |
| 生产分支 | **`deploy`**（不是 `main`） |
| 构建命令 | 留空 |
| 部署命令 | `npx wrangler deploy` |
| 启用预览构建 | **取消勾选**（`main` 等分支里没有 `public/`，预览构建只会失败） |

`deploy` 分支要等第一次发布后才存在。首次设置的顺序：

1. 先在 Actions 页面手动运行一次 **Publish feed**，生成 `deploy` 分支。
2. 再回到 Cloudflare 连接仓库，生产分支选 `deploy`。
3. 自定义域名绑定在 Worker 上（Settings → Domains & Routes），与 Git 连接无关。重新连接仓库不会影响已有的域名绑定。

不再需要 Cloudflare 的构建变量 `SITE_URL`，站点地址由 `publish.yml` 提供。

### 3. 站点地址

NuGet 要求服务索引里的 `@id` 是固定的绝对地址，`publish.yml` 默认使用 `https://nuget-mirror.yume-hatsuyuki.moe`。换域名时，在仓库 Settings → Secrets and variables → Actions → Variables 新增 `SITE_URL`（必须 `https://` 开头），再运行一次 **Publish feed**。

## 日常使用

全部在 GitHub 网页上完成。

### 添加包

打开 `packages.txt`，点铅笔图标，粘贴命令，提交：

```
dotnet add package HarmonyX --version 2.16.1
dotnet add package BepInEx.Core --version 5.4.21
```

规则：

- 一行一条，只识别 `dotnet add package` 开头的行，其他内容会报错。
- `#` 开头是注释，空行忽略。
- 支持 `--version`、`--prerelease` 等参数。
- 某个包不支持其中某个目标框架时，在行尾加 `--skip-framework <框架>`（多个用逗号分隔），该包就只在其他框架下引用：

  ```
  dotnet add package BepInEx.AssemblyPublicizer --version 0.4.3 --skip-framework net35
  ```

- 目标框架在这一行设置，依赖会按这些框架解析，只用其中一部分的话，删掉不需要的，镜像会小很多：

  ```
  # frameworks: netstandard2.0;net35;net472
  ```

提交后 Actions 会自动：拉取包和全部依赖 → 合并进 `nupkg-packages/` → 提交到 `main` → 生成静态源并发布到 `deploy` 分支 → Cloudflare 部署。一般几分钟内完成。

### 删除包

在 `nupkg-packages/` 里直接删除对应的 `.nupkg` 文件并提交，会自动重新发布。同时把 `packages.txt` 里对应的行删掉，否则下次修改 `packages.txt` 时，这个包会被重新拉回来。

### 手动补充包

网页上 Add file → Upload files，传到 `nupkg-packages/`，提交后会自动重新发布。文件名无所谓，`gen_feed.py` 读取的是包内的 `.nuspec`。

### 合并规则

拉取是累加的：只新增和覆盖同名文件，不会删除已有的包。`nupkg-packages/` 才是镜像内容的最终来源，`packages.txt` 只是"要拉哪些包"的清单。

## 使用镜像

在需要还原包的项目旁放一份 `NuGet.Config`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="YumeHatsuyuki_Mirror" value="https://nuget-mirror.yume-hatsuyuki.moe/v3/index.json" protocolVersion="3" />
  </packageSources>
  <disabledPackageSources>
    <clear />
  </disabledPackageSources>
</configuration>
```

- 地址以 `.json` 结尾时，NuGet 会自动按 v3 处理，可省略 `protocolVersion="3"`。
- `<disabledPackageSources><clear /></disabledPackageSources>` 请保留。NuGet 的禁用列表是按源名称匹配、并且从全局配置继承的，`<clear />` 只清空源列表，不会清空禁用列表。全局配置里如果禁用了同名的源，你的源也会被连带禁用。
- 地址必须是 `https://`。

验证：

```
dotnet nuget locals all --clear
dotnet restore -v n
```

### 验证镜像是否完整

Actions → Verify mirror → Run workflow。它只用部署好的镜像源（不含 nuget.org 和 BepInEx）在干净环境里还原一次 `packages.txt` 里的所有包，通过就说明镜像完整。

## 手动触发

| 工作流 | 什么时候手动运行 |
| --- | --- |
| Fetch packages | 想重新拉取全部包（比如上游修复了依赖） |
| Publish feed | 首次设置、修改了 `SITE_URL`，或想不改内容直接重新发布 |
| Verify mirror | 发布后检查镜像是否完整 |

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| Fetch packages 的"提交到 main"步骤失败 | 多半是 `main` 的分支保护或规则集拦住了 `github-actions[bot]`，见上面「一次性设置」 |
| Publish feed 报"需要 https:// 开头的站点根URL" | 仓库 Variables 里的 `SITE_URL` 没写 `https://` |
| Publish feed 因超过 25 MiB 失败 | 单个文件上限 25 MiB，超过的包需要从 `nupkg-packages/` 删掉，或改用 R2 |
| Cloudflare 提示找不到 `deploy` 分支 | 还没有运行过 Publish feed，先手动运行一次 |
| Cloudflare 报 `Could not detect a directory containing static files` | 生产分支选成了 `main`，应为 `deploy` |
| Cloudflare 报项目名称不匹配 | `wrangler.jsonc` 的 `name` 与 Cloudflare 项目名称不一致 |
| `main` 推送后 Cloudflare 出现失败的预览构建 | 在 Worker 的 Builds 设置里取消「启用预览构建」 |
| `dotnet nuget list source` 里源显示"已禁用" | 本地 `NuGet.Config` 缺少 `<disabledPackageSources><clear />` |
| restore 报 `NU1101`（找不到包） | 镜像里缺这个包或它的依赖，补进 `packages.txt` 后重新运行，用 Verify mirror 检查 |
| restore 报 `Unable to load the service index` | 站点地址打不开，浏览器先访问 `/v3/index.json` 看能否看到 JSON |
| 某个旧版本又出现了 | 它还在 `packages.txt` 里，把对应的行也删掉 |

## 限制

- 只支持 restore 和搜索，不提供发布接口。搜索由 Worker 实现，仅覆盖镜像内已有的包，下载量固定为 0。
- 静态托管，更新有几十秒到几分钟的延迟，另外 JSON 文件带 60 秒缓存。
- 国内访问 `*.workers.dev` 可能不稳定，绑定自定义域名通常会好很多。
- `main` 的提交记录会随包的增加而变大，包不多时没有影响。

## 许可

GPL-3.0，见 [LICENSE](LICENSE)。
