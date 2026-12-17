# 远程 Kali 辅助

本文件是 `SKILL.md` §10 的工具说明。`SKILL.md` 保留接入条件与硬边界，本文件给出连接体检、位置、工具边界与留证。用户未给出 Kali 地址与账号时不读、不执行。

范围、频率与请求预算不因执行位置改变，范围外资产在 Kali 上同样不探测，连接凭据处置按 `SKILL.md` §0；平台写法差异见 `SKILL.md` §12。

## 1. 连接体检

`ssh -p <端口> -o ConnectTimeout=8 <账号>@<地址> "uname -a; id"`；仅密码且本机有 `plink` 时用 `plink -ssh -P <端口> -pw <密码> …`。

成功后向 `范围.md` 采集记录写一行 `远程环境：Kali <版本>｜SSH｜出口 IP <x.x.x.x>｜时间 <ISO>`（出口 IP 用 `curl -s https://ifconfig.me` 或同类回显服务取），并盘点 `nmap httpx whatweb ffuf gobuster dirsearch nuclei sqlmap subfinder curl` 版本，缺的写「无」；缺工具用替代或回本机，安装前征得同意。

## 2. 位置

1~2 条取证优先本机（报文不经中间环节）；缺工具、需固定出口 IP、需按厂商上限限速扫描时用 Kali。

## 3. 工具边界

| 工具 | 允许 | 禁止 |
|---|---|---|
| nmap | 单目标 `-sT -sV -T2` | `-p-`、`-T4/-T5`、`--script vuln\|exploit`、网段扫描 |
| httpx / whatweb / ffuf | 单目标，线程与字典按厂商上限 | 超出厂商频率与并发上限 |
| nuclei | 只跑 `tech`、`exposure`、`misconfig`，`-rl` 限速 | 其它模板集 |
| sqlmap | `--batch --level 1 --risk 1 --technique=B\|T` | `--dump`、`--os-shell`、`--file-read/write` |
| hydra / metasploit / responder | 不用 | — |

## 4. 留证

命令记执行位置、原文、工具版本与输出摘要；证据按 `SKILL.md` §6 以 `curl -i` 原始报文为准，扫描输出只作附注，工具标 high/critical 也只记「疑似」；长任务用 `tmux` 后台跑，中断后先确认是否仍有扫描进程。
