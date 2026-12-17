# 远程 Kali 辅助

本文件是 `SKILL.md` §10 的工具说明。`SKILL.md` 保留接入条件与硬边界，本文件给出连接体检、位置、工具选型、范围收敛参数、效果度量与留证。用户未给出 Kali 地址与账号时不读、不执行。

范围、频率与请求预算不因执行位置改变，范围外资产在 Kali 上同样不探测，连接凭据处置按 `SKILL.md` §0；平台写法差异见 `SKILL.md` §12。

## 1. 连接体检

`ssh -p <端口> -o ConnectTimeout=8 <账号>@<地址> "uname -a; id"`；仅密码且本机有 `plink` 时用 `plink -ssh -P <端口> -pwfile <密码文件> …`（密码文件放系统临时目录、用后删除；无 `-pwfile` 的旧版才用 `-pw <密码>`，该写法会把密码放进进程参数列表）。

成功后向 `范围.md` 采集记录写一行 `远程环境：Kali <版本>｜SSH｜出口 IP <x.x.x.x>｜时间 <ISO>`（出口 IP 用 `curl -s https://ifconfig.me` 或同类回显服务取），再用 `command -v` 逐个确认真实命令名，然后逐个执行版本参数记录版本：`nmap httpx-toolkit whatweb ffuf feroxbuster dirsearch gobuster katana getallurls nuclei subfinder curl`（httpx-toolkit、katana、nuclei、subfinder、getallurls 用 `-version`，ffuf 用 `-V`，其余先用 `--version`；报未知参数时查 `-h` 确认，不记为「无」），缺的写「无」；缺工具用替代或回本机，安装前征得同意。

命令名差异：Kali 中 ProjectDiscovery 的 httpx 打包为 `httpx-toolkit`，`/usr/bin/httpx` 属 python3-httpx；`httpx -version` 报参数错误说明调错了程序，不等于工具缺失。gau 的包名与命令都是 `getallurls`。

## 2. 位置

1~2 条取证优先本机（报文不经中间环节）；缺工具、需固定出口 IP、需按厂商上限限速扫描时用 Kali。

## 3. 工具选型

按任务查表选工具，同类任务只跑首选，不叠加同类工具（叠加会翻倍请求量、结果重复、触发 WAF）。先被动后主动：被动源对目标零请求，主动预算留给目录、端口与验证。

| 任务 | 首选 | 备选 | 选型依据 |
|---|---|---|---|
| 子域 | subfinder（被动） | amass `-passive` | 不做主动 DNS 爆破 |
| 存活与指纹 | `httpx-toolkit -td -sc -title` | whatweb（单目标细看）、`curl -i` | 批量探测与指纹一次完成 |
| URL 与接口线索 | ① `getallurls`（被动，零目标请求）② katana | 手工从 JS 提取接口 | 前后端分离站点的接口线索主要在 JS 与历史 URL，字典爆破命中低 |
| 目录与文件爆破 | ffuf（先取软 404 基线） | feroxbuster（需递归时）、dirsearch | 只做补漏，不做 URL 收集第一步 |
| 端口 | nmap 单目标 | — | 参数见 §4 |
| 已知组件（仅技术指纹） | nuclei（`-tags tech`） | 手工核对 | 只做技术指纹线索，命中只记「疑似」；不跑漏洞、配置或暴露模板 |
| 注入验证 | curl 手工布尔对照 | — | `SKILL.md` §0 约束 3 为 1~2 条/假设，sqlmap 一跑即超预算，不纳入执行 |

dirsearch 保留为备选：分类字典与 `--exclude-response` 比对有用，但递归、限速、后缀都需手工配置，且不取软 404 基线时命中多为噪声；仅在需要这些能力时使用，并按 §4 带上限速参数。工具的用户习惯不作为选型依据。

未启用自动校准时，爆破前先请求一个随机不存在路径，记录状态码与响应长度作为基线，用 `-fs` / `--filter-size` / `--exclude-sizes` 过滤；不做这一步，命中多为统一错误页。ffuf 使用 `-ac` 时由其自动校准，不再手工建基线，校准请求同样计入采集记录和本轮请求数。

## 4. 范围收敛与预算参数

工具默认参数会越出授权范围或超出厂商频率上限，下列参数必带。

| 工具 | 必带 | 禁止 |
|---|---|---|
| katana | `-fs fqdn`（或 `-cs` 白名单正则）、`-rl`（每秒）或 `-rlm`（每分钟）、`-d ≤3`、`-duc` | `-ns`、`-aff`（自动填表会提交表单）、`-kb-validate-secrets`（向第三方发实时请求）、`-hl` 交互点击、`-kf`（会请求 robots.txt 与 sitemap.xml，与 `SKILL.md` §4 动作 9「不请求」冲突，禁用） |
| ffuf | `-rate`、`-t`、`-ac` 或 `-fs/-fc`、`-maxtime` | `-recursion` |
| feroxbuster | `--rate-limit`、`-d 2`、`--filter-size`、`--auto-bail`、`--dont-extract-links`（链接提取默认开启，不关会带出额外请求） | 不限速 |
| dirsearch | `--max-rate`、`-t`、`--exclude-sizes`、`--max-time` | `-r`、`--deep-recursive`、`--force-recursive`（递归会成倍放大请求量） |
| nuclei | `-tags tech`、`-rl`、`-ni`（关 OAST 外发）、`-duc` | `-cup`/`-cloud-upload` 云上传（`-sid` 会自动开启上传，一并禁用）、`-dast`、`-as`、`tech` 以外的标签或模板集（含 `exposure`、`misconfig`、`cve`） |
| httpx-toolkit | `-rl`、`-threads`、`-duc` | `-pd`/`-pdu` 云上传，并确认未设置环境变量 `ENABLE_CLOUD_UPLOAD=true` |
| nmap | 单目标 `-sT -sV -T2` | `-p-`、`-T4/-T5`、`--script vuln\|exploit`、网段扫描 |
| 通用 | 字典排除 `/logout`、`/delete`、`/reset` 等改变状态的路径 | — |

hydra / metasploit / responder / sqlmap 不用。

## 5. 效果度量与降级

每次采集在 `范围.md` 采集记录补一行：`工具｜任务｜请求数｜命中数｜有效线索数`。有效线索指进入资产台账、指纹结论或假设表的条数；命中路径本身不算有效线索。

降级规则（本地效率规则，不改变厂商约束）：某工具在同类资产上有效线索为 0，且本轮请求数达到 200 条时，本轮对该类资产停用并换备选，不重跑同类工具；厂商明确写明更低的累计请求条数上限时，取该上限的一半。停用与理由写入采集记录；调整字典或过滤参数不重置计数，也不解除停用；阶段三回阶段二补采的请求数并入本轮累计，不重置。

## 6. 留证

命令记执行位置、脱敏后的命令原文、工具版本与输出摘要（不含密码、Token、Cookie、私钥）；证据按 `SKILL.md` §6 的实测请求与响应，扫描输出只作附注，工具标 high/critical 也只记「疑似」；长任务用 `tmux` 后台跑，中断后先确认是否仍有扫描进程。
