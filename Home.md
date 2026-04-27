# Come and catch me 
### CACM


<br/>
  <p align="center">
    <img alt="GitHub Contributors" src="https://img.shields.io/badge/%E4%BD%9C%E8%80%85-%E5%BC%B1%E9%B8%A1-red" />
    <img alt="GitHub Contributors" src="https://img.shields.io/badge/%E5%8D%9A%E5%AE%A2-www.ruoji6.github.io-blue" />
    <img alt="GitHub Contributors" src="https://img.shields.io/badge/%E5%AE%89%E5%85%A8%E5%9B%A2%E9%98%9F-One--fox-pink" />
    <img src="https://badgen.net/github/stars/RuoJi6/HackerPermKeeper/?icon=github&color=black">
    <a href="https://github.com/RuoJi6/HackerPermKeeper/releases"><img src="https://img.shields.io/github/downloads/RuoJi6/HackerPermKeeper/total?color=blueviolet"></a>
    <img src="https://badgen.net/github/issues/RuoJi6/HackerPermKeeper">
</p>
<br/>
<br/>


[中文手册](https://github.com/RuoJi6/CACM/wiki/CACM-%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B) ｜ [English manual](https://github.com/RuoJi6/CACM/wiki/CACM-Tool-Usage-Guide) ｜ [速查表 / Reference Table](https://github.com/RuoJi6/CACM/wiki/CACM-%E5%B7%A5%E5%85%B7%E9%80%9F%E6%9F%A5%E8%A1%A8---CACM-Tools-Reference-Table)

# 项目介绍
一款 Linux **后渗透 / 权限维持 / 反取证** 一体化工具集，单文件 Go 静态编译，支持交互式 Shell 与单命令两种模式。当前版本（v1.0）共集成 **37** 个命令模块：

- **信息收集**：端口扫描（`scan`）、ARP/ICMP 探测（`netspy`）、DNS/反向 DNS（`dns` / `rdns`）、子域枚举（`sub` / `find_subdomains`）、主机信息（`ws` / `xpty`）、可写目录（`wfind`）、密钥/凭证扫描（`np` / `searchall`）、提权检测（`lpe`）、EDR/AV 识别（`edr`）、Java 进程分析（`jarspy`）、Docker 容器发现（`xdocker`）
- **网络隐蔽**：Ghost IP（`xghostip`）、TCP 转发（`xbounce`）、端口复用（`portmux`）、隐蔽下载/上传（`dl` / `transfer`）
- **远程访问**：静默 SSH/SCP（`xssh` / `xscp`）
- **权限提升 / 维持**：静默切换用户（`xsu`）、SUID Shell（`suidshell`）、SSH 后门用户（`ssh_backdoor`）
- **隐蔽 & 反取证**：进程隐藏（`hide`）、隐藏 HOME / tmux（`xhome` / `xtmux`）、时间戳修纂（`ctime` / `notime` / `notime_cp`）、日志/历史清理（`xlog` / `historydel`）、安全删除（`shred`）
- **数据采集**：进程 I/O 嗅探（`tit`）、SSH 流量监控（`sshmon`）
- **代码执行**：内存执行（`memexec`）

📘 详细手册：[中文教程](./CACM-工具使用教程) ｜ [English Guide](./CACM-Tool-Usage-Guide) ｜ [速查表 / Reference Table](./CACM-工具速查表---CACM-Tools-Reference-Table)


<img width="1136" height="157" alt="image" src="https://github.com/user-attachments/assets/428f6191-17cc-41ec-a1d8-032f8d1439c8" />


![image](https://github.com/user-attachments/assets/dede9aac-dfb6-4a9e-8e13-4a30e38953cd)

![image](https://github.com/user-attachments/assets/423b1b21-ef0f-4ebc-8c6f-76914119b62a)


![image](https://github.com/user-attachments/assets/e09d9c9e-f334-4dd9-93d1-ae9cce712d5b)


# 内部计划
目前放出的版本会带有upx特征，但是内部已去upx特征：
<img width="992" height="219" alt="image" src="https://github.com/user-attachments/assets/2ff3ac98-0ecf-42e9-8650-8b7698057c7d" />
<img width="1656" height="932" alt="image" src="https://github.com/user-attachments/assets/adb5e452-d563-41e6-b873-1bf99ee20945" />

## 加入内部：
 - 提交edr/dv进程名以及文件位置
 - 提交Linux权限维持技巧
 - 提供edr/av测试环境
 - 提交重大bug
 - 纷传友情支持

# 感谢
| 感谢者名单：  |
| ------------- |
| hackerschoice |
| shadow1ng     |
| chainreactors |


## :star2:Stargazers over time [![Stargazers over time](https://starchart.cc/RuoJi6/HackerPermKeeper.svg)](https://starchart.cc/RuoJi6/HackerPermKeeper)
