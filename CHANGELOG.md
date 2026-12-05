## [2026-12-06]
### Security
- **CVE-2026-139281 (Critical)**: prevent IPv6 Next Header offset truncation in netfilter conntrack. find_prev_fhdr() in net/ipv6/netfilter/nf_conntrack_reasm.c stored the offset in a u8 local, so an IPv6 extension header chain longer than 255 bytes wrapped the value before it was saved in the fragment queue. Reassembly then rewrote the wrong header byte, allowing conntrack to record a different transport tuple than IPv6 local delivery used and letting firewall rules be bypassed. The working offset is now an int, matching upstream fix 48d522b6. Source-only change; firmware rebuild pending.
## [2026-12-05]
### Fixed
- **MI-R3G 5G init abort with a too-high client limit**: mt76x2 (MT7612E) aborts when the MAC table exceeds the available WCID budget (LAST_SPECIFIC_WCID 125 - MAX_MBSSID_NUM 8 - 1 = 116), so CONFIG_RT_MAX_CLIENTS=127 killed 5G during init. Keep it at 108 (8 WCID of headroom) and enable CONFIG_RT_BAND_STEERING; ra0 (2.4G) and rai0 (5G) now both initialize and forward.
- **MI-R3P / MI-R3P-spi missing SingleSKU_mt7615e-sku.dat**: MT7615 logged an open error and silently fell back to its built-in power table. Ship the standard MT7615 SingleSKU files (11626 bytes, md5 afe76e168760ac8e20d9a4497d19c6ee) in both board directories so vendors/Ralink/Makefile installs them into /etc_ro/Wireless.
- **MI-R3P-spi GREENAP support**: enable CONFIG_GREENAP_SUPPORT=y to match the MAC2600R reference. Leave CONFIG_WHNAT_SUPPORT unset because it is tristate and the WiFi driver is built as a module.
### Notes
- The remaining RtmpOSFileOpen Error 2 messages for iNIC_ap_5G.dat and RT2860_5G.dat are benign: they are optional secondary profiles, while the main iNIC_ap.dat and RT2860AP.dat already carry the correct SSID and PhyMode.
## [2026-11-29]
### Added
- **WiFi & SoC Temperature Readout (`mt76x2` / `mt7610` / `mt76x3` / `mt7628` / `mt7615`)**: Expose real-time chip temperature sensors without requiring `CONFIG_RT_DEBUG`:
  - `3.0.X.X/mt76x2` (PR2000 MT7620 / BW050-A MT7620 / MI-R3G MT7612E) & `mt7610` (BW050-A MT7610E): `/proc/mt7620_temp`, `/proc/mt76x2_temp`, `/proc/mt7610_temp`, and `iwpriv <iface> show temp`;
  - `4.1.X.X/mt76x3` (MI-R3G MT7603E): `/proc/mt7603_temp` backed by 10s scan-guarded `MtAsicGetThemalSensor()` cache in `RTMP_ADAPTER` (`thermal_temp`) and `iwpriv ra0 show temp` via `printk` (`rtmp.h`, `mlme.c`, `cmm_info.c`, `ap_cfg.c`, `rt_proc.c`, `pci_main_dev.c`);
  - `rtsoc/4.1.X.X/mt7628` (TCL-T1 MT7628): `/proc/mt7628_temp` backed by 10s scan-guarded `MtAsicGetThemalSensor()` cache in `RTMP_ADAPTER` (`thermal_temp`) and `iwpriv ra0 show temp` via `printk` (`rtmp.h`, `mlme.c`, `ap_cfg.c`, `rt_proc.c`, `rbus_main_dev.c`);
  - `5.0.5.1/mt7615` & `4.4.2.1/mt7615` (MI-R3P / MAC2600R dual MT7615E): multi-instance `/proc/mt7615_<ifname>_temp` (`mt7615_ra0_temp`, `mt7615_rai0_temp`) via `RTMP_GET_TEMPERATURE()` with MCU/radio-off guards and `iwpriv <iface> show temp` (`Show_Temp_Proc`, `rt_linux.h`, `rt_proc.c`, `pci_main_dev.c`, `ap_cfg.c`).
  - **WebUI Temperature Monitor & 5s MT7615 Cache**: Expose detected `/proc/mt*_temp` sensors via `ej_system_status_hook()` (`user/httpd/web_ex.c`), display clickable temperature row above `Uptime` with symmetric `135px` TopBanner cards and raw `/proc` breakdown popover (`state.js`, `bootstrap/css/main.css`), add dynamic `#TEMP` Highcharts curve (`Advanced_System_Info.asp`), translate `SI_Temp` / `menu5_8_3` / `HSTOCK_TEMP` across all 14 language dictionaries, and add 5s `jiffies` throttle caching in `mt7615/os/linux/rt_proc.c` (`5.0.5.1` & `4.4.2.1`).

### Fixed
- **TCL-T1 Kconfig (`trunk/configs/boards/TCL-T1/kernel-3.4.x.config`)**: Remove duplicate `# CONFIG_RT2880_FLASH_8M is not set` alongside `CONFIG_RT2880_FLASH_8M=y` and add missing `# CONFIG_RT2880_FLASH_16M is not set` placeholder so `silentoldconfig` succeeds non-interactively.

## [2026-11-29]
### Fixed
- **USB Device Parser Skip Condition (`user/libdisk/usb_info.c`)**: Fix always-true `line[0] != 'I' || line[0] != 'E'` check in `get_usb_info()` to `line[0] != 'C' && line[0] != 'T'`, so an inactive USB `C:` configuration no longer skips all subsequent devices in `/proc/bus/usb/devices`.
- **Shared Storage Account/Folder Safety (`user/libdisk/disk_share.c`)**: Use `calloc` and check `tmp_folder_list[i] == NULL` in `get_folder_list_in_mount_path()` while freeing `list_info` on empty/success paths; guard `new_account != NULL` before `strcmp(new_account, FTP_ANONYMOUS_USER)` in `mod_account()`; free `full_path` on allocation failure in `mod_folder()`.
- **IPv6 & `aidisk` Undefined Behavior (`user/rc/net6.c`, `net_lan6.c`, `net_wan6.c`, `user/shared/netutils.c`, `user/httpd/aidisk.c`)**: Bounds-check `size4`/`size6` before `0xffffffffUL << size4` in `ipv6_to_ipv4_map()`; replace self-overlapping `sprintf`/`snprintf` calls with offset-based `snprintf(buf + len, cap - len, ...)` across `aidisk.c`, `net6.c`, `net_lan6.c`, `net_wan6.c`, and both `get_ifaddr6()` branches in `netutils.c`.
- **Format String Safety (`user/httpd/web_ex.c`, `user/shared/shutils.c`, `user/rc/common_ex.c`)**: Pass explicit `"%s"` / `fputs()` for `websGetVar("group_id")` in `apply_cgi()`, `syslog()` in `logmessage()`, and user config lines in `append_user_conf()`.
- **Core Userland Compiler Warnings (`rc`, `vpn_openvpn`, `https`)**: Include `<flash_mtd.h>` in `user/rc/rc.c` to declare `flash_mtd_read()`; widen `acl_user_var`, `acl_rnet_var`, `acl_rmsk_var`, and `acl_addr_var` from 16 to 24 bytes in `openvpn_create_server_acl()` (`user/rc/vpn_openvpn.c`) to prevent `-Wformat-truncation`; cast `ssl` to `(SSL *)` in `http_ssl_info_cb()` (`user/httpd/https.c`) for OpenSSL 1.1.1 `SSL_set_options()` compatibility.
- **Switch `ioctl` Negative Error Return (`switch_mtk_esw`, `switch_rtl8367`)**: Save `errno` before `perror()` and return `-(err ? err : EIO)` on `open()` / `ioctl()` failures in `mtk_esw_ioctl()` and `rtl8367_ioctl()` (`user/httpd/switch_mtk_esw.c`, `user/rc/switch_mtk_esw.c`, `user/httpd/switch_rtl8367.c`, `user/rc/switch_rtl8367.c`), matching `< 0` error checks in `get_eth_port_bytes()`, `phy_status_port_bytes()`, `fill_eth_port_status()`, `rstats.c`, and `web_ex.c`, and zero-initialize `port_bytes_t pb` to prevent leaking uninitialized stack data on failure.

## [2026-11-28]
### Added
- **IPv4 DNS Redirection (`redirect_all_dns`)**: Add configurable IPv4 TCP/UDP port 53 `PREROUTING` redirection via dedicated `dnsredirect` NAT chain (`user/rc/firewall_ex.c`, `rc.h`), targeting packets destined outside `lan_net` so local/LAN DNS servers are unaffected; support comma/space-separated source IPv4/CIDR bypass list (`redirect_dns_bypass`) with strict client-side JS and server-side C validation, NVRAM defaults & upgrade fallbacks (`user/shared/defaults.c`, `user/rc/rc.c`), `EVM_RESTART_FIREWALL` registration (`user/httpd/variables.c`), WAN WebUI controls (`Advanced_WAN_Content.asp`, `help.js`), and translations across all 14 language dictionaries.

### Fixed
- **Dual Config Partition Guard (`USE_MTD_CONFIG2`)**: Export `-DUSE_MTD_CONFIG2` from `CONFIG_MTD_CONFIG2_PART` in `user/shared/cflags.mk`, and guard `active config partition` syslog output (`user/rc/services.c`, reusing `get_nvram_part_name()`) and `active_config_part` temp NVRAM export (`user/rc/common_ex.c`) under `#if defined (USE_MTD_CONFIG2)` so single-config boards no longer log `active config partition: Config`.
- **Single-GMAC WAN Traffic Stats (`USE_SINGLE_MAC`)**: Read switch physical WAN port hardware MIB counters (`get_eth_port_bytes(0, ...)` in `user/httpd/web_ex.c` via `read_single_mac_esw_wan_bytes()`, matched with `phy_status_port_bytes(0, ...)` baseline in `user/rc/net_wan.c` via `use_single_mac_esw_wan_bytes()`) for wired IPoE (Static/DHCP) and PPPoE on single-GMAC switch boards (`#if defined (USE_SINGLE_MAC) && !defined (RSTATS_SKIP_ESW)`), so homepage WAN connection bytes and bitrate (`device-map/internet.asp`) remain visible with HW_NAT enabled; preserve `get_ifstats_bytes_rx`/`tx` for WISP (`apcli*`), USB Modem (RAS & NDIS/RNDIS), PPTP/L2TP, dual-GMAC boards, and `RSTATS_SKIP_ESW` targets.

## [2026-11-27]
### Added
- **#743 (802.11k/v/r KVR Roaming)**: Add optional compile-time `CONFIG_FIRMWARE_INCLUDE_WIFI_KVR` (`SUPPORT_WIFI_KVR`) enabled across all 47 KVR-capable board templates (`MT7602E`/`MT7603E`/`MT7612E`/`MT7615`/`MT7628`/`MT7915`) with per-chip `DOT11K_RRM`/`DOT11R_FT`/`WNM` kernel options, keeping legacy MT7620/MT7610E boards untouched; wire `HT_80211KV` / `HT_80211R` through `defaults.c`, `variables.c`, `ralink.c`, `web_ex.c` (`support_kvr()`), and conditional WebUI controls.

### Fixed
- **WiFi Drivers (`mt76x2`/`mt76x3`/`mt7615`/`mt7628`/`mt7915`)**: Fix uninitialized `os_alloc_mem(Buf` calls in `ap_cfg.c`, expose `CATEGORY_WNM` (`rtmp_def.h`) and `FT_IGTK_ID` (`dot11r_ft.h`) outside `DOT11W_PMF_SUPPORT` guards, and check `kstrtol()` return value in `mt76x3/common/wnm.c` to resolve `-Werror` build failures when KVR is enabled.
- **#600 (`inadyn` DDNS)**: Defer committing new IP to `alias->address` until `send_update()` succeeds (`user/inadyn/inadyn-2.8.1/include/ddns.h`, `src/ddns.c`), preventing subsequent 5-minute retries from falsely reporting `No IP# change detected` after a temporary update failure.
- **#375 (`miniupnpd` IPv6)**: Restart `miniupnpd` (`stop_upnp(); start_upnp();`) when `dhcp6c_main()` acquires/updates LAN IPv6 address or `wan6_up()` finishes static/SIT IPv6 setup (`user/rc/net_wan6.c`), resolving `no HTTP IPv6 address, disabling IPv6` on early boot.
- **#710 / #463 (SSID Hex & Chinese Scan)**: Remove `is_valid_hex_string()` from `char_to_ascii()` so literal `0x...` SSIDs (e.g. `0x5678`) are preserved in WebUI; extract dedicated `scan_ssid_to_ascii()` with proper hex-pair iteration and incomplete trailing UTF-8 trimming for `ej_wl_scan_2g`/`ej_wl_scan_5g` (`user/httpd/aspbw.c`, `httpd.h`, `ralink.c`).
- **#613 (WPA2-PSK `%` Handling)**: Fix `unescape()` hex validation, overlapping `strncpy` -> `memmove`, and `init_cgi()` split-before-unescape (`user/httpd/cgi.c`); replace unsafe `websWrite(wp, var)` calls with `websWrite(wp, "%s", var)` (`user/httpd/web_ex.c`, `ralink.c`).
- **#597 (WAN Traffic 4GB Wrap)**: Handle 32-bit `init_bytes_rx`/`tx` wraparound in `wanlink_hook()` (`user/httpd/web_ex.c`) so non-64-bit WAN interfaces do not reset to 0 and freeze after 4 GiB.
- **#707 (`nf_conntrack` Buckets)**: Dynamically scale `/sys/module/nf_conntrack/parameters/hashsize` to `nf_max_conn / 4` (clamped to `2048..32768`) in `set_nf_conntrack()` (`user/rc/net.c`).

更新日志

2026/11/27：
- 全面关闭其余所有机型模板中的 CPU 休眠模式（`CONFIG_FIRMWARE_CPU_SLEEP`），并确保全平台内核启用高精度定时器（`CONFIG_HIGH_RES_TIMERS=y`，参照上游 `hanwckf/rt-n56u` issue #606 及 BW050-A 实测稳定性验证）：
  - 在 `TCL-T1.config`、`RT-AC51U.config` 中注释 `CONFIG_FIRMWARE_CPU_SLEEP=y`；
  - 将 `RT-AC1200GU/kernel-3.4.x.config` 中残留的 `CONFIG_RALINK_SYSTICK_COUNTER=y` 清理为 `# CONFIG_RALINK_SYSTICK_COUNTER is not set`，避免 `build_firmware_modify` 构建期触发强制开启 `CONFIG_RALINK_CPUSLEEP` 并覆盖关闭 `CONFIG_HIGH_RES_TIMERS`；
  - 核查全仓库所有 59 份板级 `kernel-3.4.x*.config` 均已开启 `CONFIG_HIGH_RES_TIMERS=y`、`CONFIG_TICK_ONESHOT=y` 且关闭 `CONFIG_RALINK_CPUSLEEP`。

2026/11/26：
- 修正 `PR2000` 网口物理映射颠倒问题：在 `PR2000/kernel-3.4.x.config` 中将 `CONFIG_RAETH_ESW_PORT_WAN` 调整为 `0`、`CONFIG_RAETH_ESW_PORT_LAN1` 调整为 `4`；
- 修复 `MAC2600R/kernel-3.4.x.config` 缺失 `# CONFIG_RT_FIRST_IF_MT7915` / `# CONFIG_RT_SECOND_IF_MT7915` / `# CONFIG_RT_THIRD_IF_MT7915` 占位项导致 `silentoldconfig` 中止的问题；
- 关闭 MT7621 机型（`MI-R3P-spi`、`MI-R3G`、`MAC2600R`）模板中的 `CONFIG_FIRMWARE_CPU_SLEEP`，真正启用内核高精度定时器（`CONFIG_HIGH_RES_TIMERS=y`）：
  - 在 `MI-R3P-spi.config`、`MI-R3G.config`、`MAC2600R.config` 中注释 `CONFIG_FIRMWARE_CPU_SLEEP=y`，避免 `build_firmware_modify` 在构建期强制打开 `CONFIG_RALINK_SYSTICK_COUNTER` / `CONFIG_RALINK_CPUSLEEP` 并覆盖关闭 `CONFIG_HIGH_RES_TIMERS`；
  - 同步将 `MI-R3G/kernel-3.4.x.config` 中残留的 `CONFIG_RALINK_CPUSLEEP=y` 清理为 `# CONFIG_RALINK_CPUSLEEP is not set`。

2026/11/25：
- 为 `BW050-A` 与 `PR2000` 启用内核高精度定时器（`CONFIG_HIGH_RES_TIMERS=y`、`CONFIG_TICK_ONESHOT=y`、`CONFIG_HZ_250=y`）：
  - 同步关闭模板 `CONFIG_FIRMWARE_CPU_SLEEP` 与内核 `CONFIG_RALINK_SYSTICK_COUNTER` / `CONFIG_RALINK_CPUSLEEP`，避免 `build_firmware_modify` 在构建期强制覆盖禁用高精度定时器；
- 新增设备状态“已连接设备”列表展示 IPv6 地址功能（参照上游 issue #663）：
  - 在 `user/httpd/web_ex.c` 中新增 `get_ipv6_clients` EJ 钩子（`#if defined (USE_IPV6)`），直接通过 `AF_NETLINK` (`RTM_GETNEIGH`) 查询内核 `br0` IPv6 邻居表并过滤 `FAILED`/`INCOMPLETE`，按 MAC 聚合返回设备全部 IPv6 地址（含公网全球单播、ULA 与 `fe80::` 链路本地地址）；
  - 在 `device-map/clients.asp` 表头 `IP` 列旁新增无文字纯复选框（悬停提示 `IPv6`）（默认不勾选、仅当页生效不持久化），勾选后在对应设备 IPv4 地址下一行小字自动换行展示其全部 IPv6 地址，并在 `lan_clients.asp` 刷新时同步更新；
- 修正 WebUI 中文语言字典 (`trunk/user/www/dict/CN.dict`) 防火墙子菜单名称错误：将 `menu5_5_3` 由“无线访问控制”更正为“MAC 过滤”（对应 `/Advanced_MACFilter_Content.asp`，实际同时作用于有线与无线设备，参照上游 issue #617）；
- 合入上游 Linux 内核、FFmpeg 与 Dropbear 安全漏洞及并发锁缺陷修复（参照上游 `hanwckf/rt-n56u` #751 / #789 / #804）：
  - **Linux 内核内存管理 (`CVE-2022-42703`)**：修改 `linux-3.4.x/include/linux/rmap.h` 与 `mm/rmap.c`，将 `anon_vma->degree` 拆分为独立的 `num_children` 与 `num_active_vmas` 计数，根治 `anon_vma_clone()` 复用时的叶子节点误判与双重复用 UAF 风险；
  - **FFmpeg 媒体库 (`ffmpeg-0.11.x` & `ffmpeg-0.6.x`)**：
    - 修复 `udp.c` 中 `pthread_cond_timedwait` 超时/失败返回路径未释放 `s->mutex` 导致的死锁隐患（#751）；
    - 修复 `mpegtsenc.c` (`CVE-2014-2263`) PMT 节缓冲区越界写入检查、`pictordec.c` (`CVE-2017-7862`) 帧尺寸变更逻辑判断（`&&` 改为 `||`）、`aacpsy.c` (`CVE-2020-20446`) `norm_fac` 除零风险；
    - 修复 `ffmpeg-0.6.x` 中 `ivi_common.c` (`CVE-2012-2791`) `band->scan` 空指针校验与 `indeo5.c` (`CVE-2012-2794`) `tile->num_MBs` 尺寸越界校验；
  - **Dropbear (`libtomcrypt`)**：
    - 核实 `scp.c` 已包含 `CVE-2020-36254`（`CVE-2018-20685`）修复；
    - 修复 `ltc_ecc_fp_mulmod.c` 中 `XCALLOC` 内存分配失败返回 `CRYPT_MEM` 前未释放 `ltc_ecc_fp_lock` 互斥锁的死锁隐患（#751）。

2026/11/24：
- 专用设备 BW050-A 确认无外部复位电路，保持关闭芯片级看门狗物理复位输出：
  - 经实机排查验证，BW050-A 硬件板卡未搭载外部物理复位监控芯片，SoC Timer 1 硬件复位输出引脚无法触发整机物理重启，维持 `# CONFIG_RALINK_TIMER_WDG_RESET_OUTPUT is not set`；
- 重构网口自适应速率指示灯逻辑（MI-R3G / MI-R3P-spi 等机型）：
  - 取消所有速率慢闪与半双工闪烁模式，精炼为：千兆全双工常亮、其余所有状态（百兆、十兆、半双工、未插线等）均彻底熄灭；
  - 简化 `detect_link.c`，移除 `tick` 闪烁节拍计算，继续深度联动 WebUI 绿色 PHY 灯开关与夜间休眠模式；
- 彻底移除 POWER 电源灯智能心跳律动系统：
  - 移除全部心跳/呼吸/脉冲模式及 CPU 使用率与平均负载轮询逻辑，电源指示灯回归简洁可靠的开启常亮/关闭熄灭原生模型；
  - 清理全套构建配置宏 `CONFIG_FIRMWARE_INCLUDE_POWER_LED_HEARTBEAT` 与 `APP_PWR_HEARTBEAT`，清理 WebUI `support_pwr_heartbeat` 导出与相关 ASP 选单逻辑。

2026/11/22：
- 同步升级 Transmission Web (web-new) 前端构建产物至 v2.3.2 (Mightnire/transmission-web):
  - 部署 v2.3.2 兼容性强化版本，消除 Flexbox gap 属性限制，全面替换为经典耐操的相邻兄弟选择器（* + *），大幅拓宽老旧浏览器与内嵌 WebKit 内核兼容性；
  - 增加老旧浏览器内核优雅降级拦截与醒目提示（Proxy / nomodule 探测）；
  - 部署生产环境最新优化构建产物（index-DEeGsgNv.js 与 index-Dlst8izF.css），保持零 PWA 冗余与极简轻量。
- 重新发布 Transmission 3.07.2 官方 Release 并同步 Padavan 构建体系：
  - 彻底攻克关机析构“顺位踩踏雪崩”缺陷：在 freeTorrent() 中加入 !session->isClosing 守卫，杜绝关机逐个释放任务时对剩余种子的级联递减与标脏污染；
  - 完善全生命周期原子持久化：在 sessionCloseImplStart() 入口处统一对全量任务原子落盘，在 notifyBatchQueueChange() 与 torrentSet() 调序后即时刷脏；
  - 远端重新打包发布 Release 3.07.2 官方独立归档包（commit: 2f436d26b），更新 sha256 校验和（823a2b420...）；
  - Padavan 重新拉取最新 3.07.2 clean 源码包并完成全套交叉编译，更新 install/usr/bin/transmission-daemon。
- 同步升级 Transmission Web (web-new) 前端构建产物至 v2.3.1 (Mightnire/transmission-web):
  - 同步引入 Mightnire/transmission-web 最新源码提交（commit: 57d2a14, 版本 v2.3.1）；
  - 彻底解决详情页轮询与实时同步中因 epoch barrier 造成的死锁阻断（fix(store): resolve epoch barrier deadlock to resume detail polling and live sync）；
  - 重新构建并部署生产环境静态资源（index-8sZ2gDsX.js 与 index-Bg58Oxb4.css），单 js 仅 450KB，保持零 PWA 冗余与极简轻量。
- 发布并升级至 Transmission 3.07.2 clean 官方归档包：
  - 将所有路由器网关微调、缓冲区优化与 Issue #1460 队列记忆补丁全量合入上游独立源码仓库（Mightnire/transmission-og）；
  - 在 GitHub 远端正式发布 Release 3.07.2，提供独立自给自足源码包（附带完整 third-party 子模块与 sha256 校验和）；
  - Padavan 构建体系全面迁移至 transmission-3.07.2，彻底淘汰并移除 transmission-3.07.1.patch，实现零补丁开箱即用编译。
- 根治 Transmission 重启后队列顺序丢失缺陷 (Issue #1460)：
  - 扩展 resume.h 持久化枚举，新增 TR_FR_QUEUE_POSITION = (1 << 23) 标志；
  - 改造 resume.c，在 tr_torrentSaveResume 中将 queuePosition 存入 .resume 字典，在 loadFromFile 中精准还原历史队列序号；
  - 增强 torrent.c 动态状态机，在 tr_torrentSetQueuePosition 与 freeTorrent 时自动为受影响的种子标记 dirty 脏标，保证关机/重启或 6 分钟定时器触发时批量安全落盘；
  - 在 session.c 启动加载期引入多级安全重排机制（按 queuePosition 升序与 addedDate 兜底），重新规整为连续的 0..n-1 序列，旧种子与新种子平滑沉底追加；
  - 更新 transmission-3.07.1.patch 并重新交叉编译验证，同步推送至 GitHub 独立仓库 Mightnire/transmission-og (commit: 26d2c3184)。
- 恢复 Transmission 为稳定性更高的 transmission-og (3.07.1)：
  - 针对原生 Transmission 3.00 存在的已知缺陷，切回成熟稳定的 transmission-og 维护分支（Mightnire/transmission-og 3.07.1）；
  - 严格保持已重构的 Web 控制台目录架构（web-new/web 与 web-control/web）及用户自研 WebUI 资源完全不受影响；
  - 持续保持 64 位大文件系统调用（LFS: _FILE_OFFSET_BITS=64）、静态 libstdc++ 内联以及 stage 动态库链接配置；
  - 编译并安装验证通过，生成完整的稳定版 transmission-daemon。
- 集成 Mightnire/transmission-web 最新深度定制前端构建产物：
  - 将 web-new 完整同步升级为最新编译的独立前端版本（Mightnire/transmission-web，产物源于 transmission-web-md1/dist）；
  - 引入最新暗黑深红主题、矢量 Logo 优化、重置列名本地化翻译修正、深浅色自适应及独立规则标记增强；
  - 资产体积全面精简瘦身（单 js 仅 468KB、单 css 仅 152KB），并采用相对路径引用（./assets/...），彻底规避路由子路径与反向代理下的 404 静态资源加载失效。

2026/11/21：
- Transmission Web (web-new) 优化与体验修复：
  - 修复状态排序错乱：重构任务状态排序权重判定机制，划分普通传输与强制传输细分层级（正在下载 -> 正在下载 [强制] -> 正在做种 -> 正在做种 [强制]），解决同状态下强制开始的种子与普通做种种子平手混杂、穿插乱序的问题，并增加名称二级稳定排序；
  - 强制开始视觉规范化：任务列表中状态文案规范统一为“正在做种 [强制]” / “正在下载 [强制]”，并将状态徽章调整为与闪电图标同款的明亮琥珀黄（.badge-forced / .pill-forced）；
  - 新增个性化特殊设置标识：针对覆盖了做种规则（独立空闲超时模式、自定义分享率）或单种独立限速的种子，在 PC 桌面端【名称】列后方展示 [独立规则] 徽章并支持 Tooltip 浮窗详情展示，在移动端卡片模式底部的【属性】按钮提供高亮着色与右上角精致角标反馈。

2026/11/21：
- 切换 Transmission 为原生经典 3.00 版本并重构 Web 控制台目录架构（分支 transmission-3.0）：
  - 恢复使用 Transmission 原生 3.00 源码包（https://github.com/transmission/transmission/releases/download/3.00/transmission-3.00.tar.xz）；
  - 全面保持 64 位大文件系统调用（LFS: -D_FILE_OFFSET_BITS=64 -D_LARGEFILE64_SOURCE -D_LFS64_LARGEFILE），确保 pwrite64/lseek64/stat64 正常生效，根治 >2GB 任务下载溢出；
  - 继承 Padavan 原版专属网络优化补丁（transmission-3.00.patch），保留默认关闭路由器本地 UPnP 冗余映射、默认关闭 RPC 外网白名单、UDP 缓冲区减半优化以节省嵌入式内存；
  - 重构并理顺 Web 控制台目录组织，消除多余嵌套与歧义：
    - 将原嵌套的 `new_web/transmission-control/web` 平行重命名为 `web-new/web`（现代 Vue3/TS 响应式前端 v0.1.9）；
    - 将原 `transmission-control/web` 平行重命名为 `web-control/web`（经典高级控制面板 1.6.1-update1）；
    - 同步更新 Makefile 复制路径，保持各选项构建复制逻辑清晰对称；
  - 保留 transmission-3.07.1.patch 作为参考备选；
  - 交叉编译验证通过，成功生成并安装 transmission-daemon 及全部相关组件。

2026/11/18：
- 修复 BW050-A microSD 卡被误判为只读、无法写入的问题：
  - 现象：任意 SD 卡插入卡槽后 udev/内核均报告只读，`dmesg` 出现
    `mmcblk0: mmc0:0001 SD 58.2 GiB (ro)`，`/sys/block/mmcblk0/ro = 1`，
    ext4 只能只读挂载，写入返回 `Read-only file system`；换卡无效。
  - 原因：BW050-A 使用 microSD(TF) 卡槽，没有机械写保护开关，SoC 的
    SD_WP 引脚悬空（默认上拉），`MSDC_PS` 寄存器 bit31 恒为 1。
    `mtk-sd` 驱动的 `msdc_ops_get_ro()` 将其作为写保护上报，mmc 核心
    调用 `mmc_card_set_readonly()` 在探测阶段就把卡标记为只读，
    与具体 SD 卡无关（卡 CSD 的 PERM/TMP write-protect 位均为 0）。
  - 新增内核编译选项 `CONFIG_MTK_MMC_IGNORE_WP`
    （drivers/mmc/host/mmc-mtk/Kconfig，默认 n）：开启后平台数据不再
    设置 `MSDC_WP_PIN_EN`（arch/mips/rt2880/dev-mmc.c），
    `msdc_ops_get_ro()` 恒返回 0，卡按可写处理。
  - BW050-A 板级内核配置 `configs/boards/BW050-A/kernel-3.4.x.config`
    默认启用该选项；其他机型（MT7621/MT7628 eMMC 等）保持默认 n，
    行为不变。
  - 实机验证：`dmesg` 不再出现 `(ro)`，`/sys/block/mmcblk0/ro = 0`，
    ext4 可 rw 挂载并正常写入、删除、sync。
- 文档：README.md 增加存储/写保护相关说明，BW050-A_SUMMARY.md 记录该
  选项与只读问题的排查结论。

2026/11/15：
- 在 WebUI 增加 Aria2 配置文件直接编辑与磁盘日志开关支持：
  - 需求与设计：
    1. 允许用户在 WebUI（Advanced_AiDisk_others.asp）直接查看并编辑 Aria2 配置文件 aria2.conf，免除 SSH 登录修改之繁琐；
    2. 提供“向磁盘写入日志（aria_log_disk）”独立开关，默认保持关闭（通过命令行传递 `--log=""` 彻底阻断对外置存储磁盘的追加写磨损），用户亦可按需显式启用磁盘日志文件（/mnt/aria/config/aria2.log）；
  - 核心实现：
    1. 前端交互（Advanced_AiDisk_others.asp）：
       - 增加 aria_log_disk iToggle 开关与 row_aria_log_disk 联动控制；
       - 采用可折叠手风琴结构（spoiler_toggle）嵌入 aria.aria2.conf 专属 textarea 编辑框；
       - 多语言字典（CN/EN/RU/UK）完整补全 StorageAriaLogDisk 与 StorageAriaConfig 词条；
    2. C 语言后端（httpd / web_ex.c / variables.c / defaults.c）：
       - 在 variables.c 注册 aria_log_disk 与 aria.aria2.conf（File 类型，绑定 EVM_RESTART_ARIA 掩码）；
       - defaults.c 增加 aria_log_disk 默认值 0；
       - web_ex.c 的 ej_dump() 接入 aria. 前缀支持，精准映射至 /mnt/aria/config/aria2.conf；
       - web_ex.c 的 write_textarea_to_file() 加入非空校验与进程停机防御（修改生效写入前先执行 aria.sh stop，彻底防止进程覆写并确保干净重启）；
    3. 启动守护脚本（aria.sh）：
       - 获取 nvram 变量 aria_log_disk：为 1 时若未配置 log 则默认使用 --log="$DIR_CFG/aria2.log" --log-level=notice，为 0 时强制传入 --log="" 彻底屏蔽磁盘日志；
       - 模板生成提升鲁棒性：将 [ ! -f "$FILE_CONF" ] 改造为 [ ! -s "$FILE_CONF" ]，出厂模板默认注释 log 与 log-level，杜绝 0 字节空文件致死。
- 在 WebUI 增加 Transmission 配置文件直接编辑与磁盘日志开关支持：
  - 需求与设计：
    1. 允许用户在 WebUI（Advanced_AiDisk_others.asp）直接查看并编辑 Transmission 配置文件 settings.json，免除 SSH 登录修改之繁琐；
    2. 提供“向磁盘写入日志（trmd_log_disk）”独立开关，默认保持关闭（零磁盘写磨损，安全输出至系统 syslog），用户亦可按需显式启用磁盘日志文件（/mnt/transmission/transmission.log）；
  - 核心实现：
    1. 前端交互（Advanced_AiDisk_others.asp）：
       - 增加 trmd_log_disk iToggle 开关与 row_trmd_log_disk 联动控制；
       - 采用可折叠手风琴结构（spoiler_toggle）嵌入 trmd.settings.json 专属 textarea 编辑框；
       - 多语言字典（CN/EN/RU/UK）完整补全 StorageTRMDLogDisk 与 StorageTRMDConfig 词条；
    2. C 语言后端（httpd / web_ex.c / variables.c / defaults.c）：
       - 在 variables.c 注册 trmd_log_disk 与 trmd.settings.json（File 类型，绑定 EVM_RESTART_TRMD 掩码）；
       - defaults.c 增加 trmd_log_disk 默认值 0；
       - web_ex.c 的 ej_dump() 接入 trmd. 前缀支持，精准映射至 /mnt/transmission/config/settings.json；
       - web_ex.c 的 write_textarea_to_file() 加入 JSON 内容合法性校验（防御用户误清空）与进程停机防御（修改生效写入前先停机，彻底防止 transmission-daemon 退出时将内存旧数据反向覆写回 settings.json）；
    3. 启动守护脚本（transmission.sh）：
       - 获取 nvram 变量 trmd_log_disk，为 1 时启动带 -e "${DIR_LINK}/transmission.log"，为 0 时走原生 syslog()；
       - 模板生成提升鲁棒性：将 [ ! -f "$DIR_CFG/settings.json" ] 改造为 [ ! -s "$DIR_CFG/settings.json" ]，自动覆盖并重建 0 字节损坏文件，杜绝异常断电后 daemon.c:787 报错退出。
- 优化 Transmission 默认配置并重构日志输出至系统原生 syslog：
  - 根因分析：
    1. 原版启动脚本 trunk/user/transmission/transmission.sh 强制指定 `-e "${DIR_LINK}/transmission.log"`，当日志级别为默认的 INFO (2) 时，DHT announce、做种统计与状态持久化产生海量小数据追加写入，使外置存储盘日志迅速膨胀至数十兆，并引发文件系统 I/O 拥堵与死锁风险；
    2. 首次生成的 settings.json 中并发下载队列偏大 (5)、做种队列无上限限制 (seed-queue-enabled: false)、开启了无实际收益且污染无线空口的内网发现 (LPD)，对 128MB 弱内存嵌入式设备极易造成内存耗尽与 I/O 争用；
  - 彻底修复：
    1. 启动命令行重构：移除 `-e "${DIR_LINK}/transmission.log"` 命令行参数，使 transmission-daemon 自动接入原生 syslog()，由内存环形缓冲统一管理，零磁盘磨损、零死锁隐患；
    2. 出厂默认配置优化（严格隔离于首次配置创建阶段，完全不影响用户既有配置）：
       - message-level：由 2 (INFO) 调整为 1 (ERROR)，杜绝无意义日常信息刷屏，仅在发生异常时输出；
       - lpd-enabled：由 true 改为 false（-Y 选项），关闭无用的本地对等节点多播广播；
       - download-queue-size：由 5 下调至 3，有效缓解 USB 随机写争用；
       - seed-queue-enabled 与 seed-queue-size：启用做种队列限制并设为 5，防止无节制累加活跃做种连接撑爆内核网络栈；
       - upload-slots-per-torrent：由 14 优化至 6，提升单连接上传效率并防止连接数过度碎片化。
- 重构 SYS（电源 LED）智能心跳律动指示逻辑为熄灭底色正向脉冲（默认为熄灭状态）：
  - 根因分析：
    1. 早期心跳律动系统（dl_update_power_led）在循环末尾调用 `LED_CONTROL(..., LED_ON)`，导致空闲待机与中高负载律动均为“常亮底色 + 反向暗脉冲（Active-Low）”；
    2. 路由器电源灯在两次 2 秒节拍之间 96%~100% 时间处于高电平点亮状态，夜间刺眼且违背经典生命心跳“平时黑暗、搏动亮起”的正向生理视觉认知；
  - 彻底修复：
    1. 改造 trunk/user/rc/detect_link.c 中的 dl_update_power_led() 脉冲电平极性：
       - 空闲待机（<20% / <0.3）：平时保持熄灭，每 2 秒温和眨眼微亮一次（亮 80ms 后长灭 1.92s）；
       - 中载活跃（20%~75% / 0.3~1.0）：平时保持熄灭，每 2 秒经典双心跳 Lub-Dub 亮脉冲（亮 80ms - 灭 150ms - 亮 80ms - 长灭）；
       - 满载警戒（>=75% / >=1.0）：平时保持熄灭，急促三脉冲快速闪亮点亮后长灭；
       - 所有心跳律动分支退出时均稳稳停留在 LED_OFF，使心跳模式的基底常态彻底变为熄灭状态。

2026/11/14：
- 修复 CI/CD 环境下 autotools 时间戳抖动引发 lrzsz 与 libiconv 递归重建导致 version mismatch / de-ANSI-fication 失败故障：
  - 根因分析：
    1. GitHub Actions 构建运行在现代 Linux（Ubuntu 22.04）上，自带新版 Automake 1.16.5；
    2. 代码树中历史老旧子模块（如 lrzsz 0.12.20 与 libiconv 1.16）自带由旧版 automake（如 1.16.1）生成的 Makefile.in，且依赖内部 gnulib 规则（如 srclib/Makefile.gnulib）；
    3. 在 Actions 运行环境检出时，未显式覆盖的隐式依赖项保持为当前时钟时间（0m），比经重置的 Makefile.in 更为超前，导致 make 误判依赖更新而擅自调用系统级 automake/aclocal，触发 `error: version mismatch. This is Automake 1.16.5, but definition comes from Automake 1.16.1` 及 lrzsz 的 `automatic de-ANSI-fication support has been removed` 致命错误；
    4. .github/workflows/build-firmware.yml 仅监听 workflow_dispatch 与 push tags，未将 master 分支纳入 push 触发范围，导致日常代码推送后无法自动触发固件持续集成构建。
  - 彻底修复：
    1. 完善 .github/workflows/build-firmware.yml 时间戳纠偏全景体系：
       - 将 trunk 树下所有普通文件统一初始化至过去 10 分钟（-10m），使所有源码、头文件与 gnulib 依赖处于绝对基线；
       - 按依赖拓扑递进顺序覆盖：aclocal.m4 (-5m) -> configure (-3m) -> config.h.in / stamp-h* (-2m) -> Makefile.in (-1m)，彻底杜绝任何隐式依赖超前于构建脚本；
       - 在 push 事件中加入 master 分支监听，默认自动构建 BW050-A 基础镜像校验全链路健康度，tag 推送或手动调度时保持全机型构建；
       - 规范 Publish to GitHub Releases 条件为仅在发布 tag 或显式勾选发布时执行；
    2. 改造 user/lrzsz/Makefile 与 libs/libiconv/Makefile：
       - 在 configure 阶段显式传入 AUTOMAKE=true ACLOCAL=true AUTOCONF=true AUTOHEADER=true；
       - 在 all 构建目标中向子 make 注入 AUTOMAKE=: ACLOCAL=: AUTOCONF=: AUTOHEADER=:，在 Makefile 层建立不可突破的空操作（no-op）绝缘防御。
- 校准 Transmission 客户端版本标识与 Peer ID 为正式发布版 3.07：
  - 根因分析：
    1. 上游分支 (transmission-og) 默认将版本宏与 Peer ID 前缀预设为未发布的开发版本 (3.08+ / -TR308Z-)，客户端名称附带 "OG" 后缀；
    2. PT (Private Tracker) 站点通常依赖严苛的正则表达式（如 ^-(?:TR)([0-9]{4})- 与 ^Transmission\/([0-9]+\.[0-9]+)）校验客户端合法性，3.08 对应未发布版本且 status 字符 'Z' 会直接导致种子汇报被站点识别为封禁或非法客户端而拒连；
    3. 源码包中自带静态预生成的 libtransmission/version.h，其优先级高于 CMake 构建动态生成的头文件，直接导致仅改动 CMakeLists.txt 无法在编译产物中生效。
  - 彻底修复：
    1. 完善 trunk/user/transmission/transmission-3.07.1.patch：
       - CMakeLists.txt：将 TR_USER_AGENT_PREFIX 设为 "3.07"，TR_PEER_ID_PREFIX 设为正式版前缀 "-TR3070-"（末尾 0 代表 stable release）；
       - libtransmission/version.h：同步覆盖静态头文件，将 PEERID_PREFIX 设为 "-TR3070-"，USERAGENT_PREFIX 设为 "3.07"，SHORT_VERSION_STRING 设为 "3.07"，TR_STABLE_RELEASE 设为 1；
       - libtransmission/session.h 与 daemon/daemon.c：将 TR_NAME 与输出信息中的 "Transmission OG" 统一还原为标准 "Transmission"，保证 LTEP 握手、HTTP User-Agent 及 RPC 标识完全规范；
    2. 重新交叉编译全套 Transmission 组件并剥离调试符号（strip），更新至 trunk/user/transmission/install/usr/bin/。
- 修复 Transmission 3.07.1 启动即段错误崩溃（Segmentation fault / Signal 11）导致服务无法运行与 WebUI 无法访问故障：
  - 根因分析：
    1. 在 libtransmission/port-forwarding.c 中，固件补丁通过 #if 0 屏蔽了 natPulse() 内的 UPnP 探测逻辑，导致 s->upnp 指针始终保持为 NULL；
    2. 当 transmission-daemon 启动初始化时（默认 port_forwarding_enabled=false），调用 tr_sharedTraversalEnable(s, false) 进入 stop_forwarding()；
    3. stop_forwarding() 中无条件调用 tr_upnpClose(s->upnp)，而 upnp.c 的 tr_upnpClose() 缺少 NULL 防御，入口直接解引用 handle->isMapped，引发 BadVA=0x0 空指针解引用段错误（SIGSEGV）；
    4. 3.00 旧版补丁曾在 stop_forwarding() 中 #if 0 屏蔽了关闭调用，升至 3.07.1 时遗漏。
  - 彻底修复：
    1. 完善 trunk/user/transmission/transmission-3.07.1.patch：在 stop_forwarding() 中同步对 tr_upnpClose 与 tr_natpmpClose 进行 #if 0 屏蔽；
    2. 在 libtransmission/upnp.c 的 tr_upnpClose() 开头加入防御性 if (handle == NULL) return; 校验；
    3. 重新构建并同步编译产物至 trunk/user/transmission/install/usr/bin/transmission-daemon。

2026/11/07：
- 修复 WPS/FN 按钮功能“打开/关闭 LED”（ez_action_led_toggle）未联动关闭网口指示灯缺陷：
  - 根因分析：
    1. 在 user/rc/watchdog.c 中，按钮短按/长按动作触发 ez_action_led_toggle() 时，仅调用了 show_hide_front_leds() 切换前面板 LED 状态（led_front_t），遗漏了对以太网指示灯控制函数 show_hide_ether_leds() 的调用；
    2. 导致通过物理按钮关闭整机 LED（隐身/夜间模式）时，内置交换机硬件 PHY 网口灯（MT7620 EPHY / MT7621 MT7530 / RTL8367）及离散 GPIO 端口指示灯仍持续闪烁常亮；
    3. user/rc/net_lan.c 的 update_ether_leds() 未同步判断 WebUI 总开关 front_led_all，且 rc.c 处理 RCN_RESTART_TWEAKS 通知时未调用 update_ether_leds()。
  - 彻底修复：
    1. 改造 user/rc/watchdog.c：ez_action_led_toggle() 统一结合 led_front_t 与 led_ether_t 状态进行反转，同步调用 show_hide_front_leds(is_show) 与 show_hide_ether_leds(is_show)，实现前面板与网口指示灯一键同步熄灭/点亮；
    2. 完善 user/rc/net_lan.c：update_ether_leds() 在判定熄灭模式时追加 nvram_get_int("front_led_all") == 0 条件，使 WebUI 总控开关与网口指示灯完美联动；
    3. 完善 user/rc/rc.c 与 Makefile：在 RCN_RESTART_TWEAKS 响应流程中增加 update_ether_leds() 调用；新增 /sbin/leds_all 命令行快捷总控指令并创建软链接，便于用户编写定时夜间模式脚本。

2026/10/25：
- 修复 samba36 构建缺失 include/version.h 头文件错误（No rule to make target include/version.h, needed by lib/version.o）：
  - 根因分析：samba-3.6.25 源码根目录 .gitignore 忽略了 source3/include/version.h，导致该头文件未被版本库检出；且 Makefile 仅有依赖规则未提供内联生成逻辑；
  - 彻底修复：
    1. 修正 trunk/user/samba36/samba-3.6.25/.gitignore，解除对 source3/include/version.h 的过滤并强制提交至版本库；
    2. 改造 trunk/user/samba36/Makefile：在解压校验中加入 include/version.h 完整性检查，并在配置前调用 script/mkversion.sh 脚本进行头文件自动生成兜底。
- 修复 samba36 服务组件构建中断（/bin/sh: ./configure: not found）：
  - 根因分析：samba-3.6.25 源码根目录 .gitignore 默认忽略了 source3/configure 与 source3/include/config.h.in，导致全新克隆场景下该脚本未被版本库检出；而 trunk/user/samba36/Makefile 的 configure 目标仅使用 test -d $(SRC_NAME) 判定目录是否存在，误将已存在的 source3 空壳目录视为已解压完毕，跳过了 tar 源码提取与补丁应用流程，直接引发执行 ./configure 报未找到文件故障；
  - 彻底修复：
    1. 修正 trunk/user/samba36/samba-3.6.25/.gitignore，解除对 source3/configure 与 source3/include/config.h.in 的屏蔽并提交至版本库；
    2. 改造 trunk/user/samba36/Makefile 的 configure 目标，将目录判断强化为关键执行文件存在性校验 test -f $(SRC_NAME)/configure，提供缺失自愈解压与补丁重入机制。
- 修复 socat 工具构建因调用缺失的 yodl2man 导致中断（yodl2man: No such file or directory）：
  - 根因分析：socat 源码 Makefile 默认 all 规则包含 doc 目标，时间戳抖动时会触发调用宿主机不存在的 yodl2man 尝试重新渲染 man 手册页；
  - 彻底修复：
    1. 改造 trunk/user/socat/Makefile：将构建目标精确定向为 progs，跳过全部无用的手册与文档构建；
    2. 在 configure 阶段对 doc/socat.1 和 doc/socat.html 进行时间戳兜底，防止意外触发规则；
    3. 修正源码下载目标文件名扩展名匹配错误（.tar.gz 修正为 .tar.bz2）。
- 修复 nano 文本编辑器构建配置缺失 curses 支持故障（No curses lib was found）：
  - 根因分析：
    1. trunk/libs/libncurses 在交叉编译配置中未传入 --disable-db-install，在 install 阶段尝试调用 tic 编译宿主机 terminfo 数据库报错中断，导致 misc 目录下的 ncursesw.pc 与 ncursesw6-config 未能正常安装至 stage 目录；
    2. trunk/user/nano/Makefile 在 ./configure 时未显式指定 NCURSESW_CFLAGS 与 NCURSESW_LIBS 环境变量，当 pkg-config 回退至旧版探测逻辑时无法定位跨平台 libncursesw 动态库；
  - 彻底修复：
    1. 优化 trunk/libs/libncurses/Makefile：追加 --disable-db-install 跳过终端数据库编译，精准调用 install.libs 和 install.includes，并确保 ncursesw.pc 与 ncursesw6-config 拷贝安装到 $(STAGEDIR)；
    2. 改造 trunk/user/nano/Makefile：显式注入 NCURSESW_CFLAGS 与 NCURSESW_LIBS 指向 stage 目录，确保 PKG_CHECK_MODULES 一键命中 ncursesw。
- 修复 libjson-c 在全新克隆环境及 CI 自动化构建中因缺失 AX_APPEND_COMPILE_FLAGS 导致的 configure 语法错误：
  - 根因分析：json-c 源码目录 .gitignore 规则忽略了 /autoconf-archive，导致 autoconf-archive/m4 宏文件未被检入；而其 Makefile 的 extract_test 仅在目录不存在时才解压源码，导致全新克隆场景下缺失 ax_append_compile_flags.m4，引发 autoreconf 无法解析展开该宏，向 ./configure 写入未展开文本导致 -Wall 语法错误；
  - 彻底修复：
    1. 修正 trunk/libs/libjson-c/json-c-json-c-0.13.1-20180305/.gitignore，解除对 /autoconf-archive 的过滤，补齐 ax_*.m4 宏依赖；
    2. 改造 trunk/libs/libjson-c/Makefile 的 extract_test 目标，增加 [ ! -d $(SRC_NAME)/autoconf-archive ] 依赖检查，具备宏目录缺失自动重解压机制；
    3. 在 GitHub Actions 工作流依赖列表中补充 autoconf-archive 软件包，双重保障 Autotools 宏解析。
- 重构并上线现代化 GitHub Actions 自动化编译工作流（.github/workflows/build-firmware.yml）：
  - 彻底淘汰已弃用的老旧 CI.yml 与 actions/upload-artifact@v2，全面迁移至 Ubuntu 22.04 LTS 运行环境与 actions/checkout@v4、upload-artifact@v4、action-gh-release@v2；
  - 修复云端构建工作目录路径不匹配缺陷：通过 sudo ln -sfn "$GITHUB_WORKSPACE" /opt/rt-n56u 将 GitHub Actions 默认工作目录软链接至 Padavan 源码与工具链强依赖的 /opt/rt-n56u 绝对路径；
  - 彻底解决 Autotools 时间戳抖动引发的 aclocal-1.15 缺失报错：
    1. 在工作流中注入时间戳阶梯回退校准指令（-10m ~ -1m），确保源文件与生成文件维持严格依赖时序的同时，所有分发文件时间戳均严格早于当前系统时钟，彻底规避 Autoconf AM_SANITY_CHECK 触发的 "newly created file is older than distributed files" 时钟越界阻断；
    2. 创建 aclocal-1.15 / automake-1.15 软链兼容补丁，满足旧模块工具链版本探测需求；
    3. 清理 trunk/libs/libusb-1.0 中残留的已构建 Makefile/libtool，并使 config_test 具备配置缺失自动重入机制；
  - 修复 tools/mksquashfs_xz 跨目录编译失败：移除仓库残留的已配置标记 config_xz_done，并在 Makefile 中加入工作路径校验，若检测到构建目录变动自动重新运行 configure_xz；
  - 支持交互式手动调度（workflow_dispatch）：提供机型下拉选择菜单（BW050-A、MI-R3G、MI-R3P-spi、PR2000、PSG1218、一键全选或自定义机型名），支持勾选一键直接发布至 GitHub Releases；
  - 支持 Git Tag (v*) 自动化触发与持续交付：打标签推送自动并行构建四大核心机型固件并自动计算校验和发布。
- 更新根证书库（CA Certificates）并全面移除不信任的印度 eMudhra (emSign) CA 证书：
  - 同步并引入 Mozilla 2026 年 10 月最新发布的根证书信任库，全面更新陈旧失效的根证书；
  - 彻底剥离并移除涉及严重弱私钥缺陷（“Key of 4”漏洞、已被 Google/Mozilla/Apple 紧急封杀）的印度 CA 机构 eMudhra / emSign 旗下全部根证书（emSign Root CA - G1/C1、emSign ECC Root CA - G3/C3）；
  - 新增 CONFIG_FIRMWARE_INCLUDE_CA_CERTIFICATES 编译选项：允许在模板配置中按需开启（大容量机型默认开启，8MB/nano 机型可裁减省出空间），开启时自动将 CA 证书信任链（/etc_ro/ca-certificates.crt）打包进 ROMFS，在 dev_init.sh 启动时自动软链至 OpenSSL 标准路径 /etc/ssl/cert.pem 与 Linux 标准路径 /etc/ssl/certs/ca-certificates.crt（支持 /etc/storage 优先覆写）；
  - 优化 libcurl 构建配置，将默认证书路径绑定至 /etc/ssl/cert.pem，并在用户环境中预设 SSL_CERT_FILE / CURL_CA_BUNDLE，彻底根治 curl、inadyn、aria2 等工具在 HTTPS 下的 SSL certificate problem 校验失败故障。
- 重构与更新主仓库 README.md：全面汇总项目关键优化特性（OpenSSL 1.1.1w、Transmission 3.07.1、Aria2 容错增强、智能负载心跳律动、多语言翻译补齐），整理全机型支持矩阵（补全 NETGEAR PR2000、MI-R3P-spi 等新型号），并更新源码克隆地址与环境构建说明。
- 优化 Aria2 初始配置与断点续传恢复能力：在 user/aria2/aria.sh 初始配置文件模板中新增 allow-piece-length-change=true，允许任务分片大小在重定向、连接数调整或控制文件不一致时平滑恢复，彻底消除 ErrorCode=27（分片大小不匹配）引发的任务中断故障。
- 升级 Transmission 至现代维护分支 3.07.1（Mightnire/transmission-og）：
  - 剥离上游分支引入的非标 -og 命令与安装目标前后缀，完全还原为原生标准命令集（transmission-daemon、transmission-remote 等），实现与 Padavan 守护进程及 WebUI 脚本无缝兼容；
  - 随包内联完整第三方库源码（dht, miniupnpc, libutp, libb64, libnatpmp, libevent），摆脱 Git 子模组与外部网络依赖，构建期自给自足；
  - 编写并应用 transmission-3.07.1.patch，保留 Padavan 专属网络微调（默认关闭 RPC 外网白名单、默认关闭路由器本地冗余 UPnP 映射、UDP 缓冲区减半优化以节省路由器内存）；
  - 全面支持 64 位 LFS（大文件偏移量系统调用），彻底解决单任务下载 >2GB 导致写入溢出中断问题。
- 修复 Transmission 无法下载大于 2GB 单文件缺陷（启用 LFS 64位大文件支持）：在 trunk/user/transmission/Makefile 与 cross-mipsel-linux.cmake 中显式定义 -D_FILE_OFFSET_BITS=64 并将 CMake 目标工具链文件调整为绝对路径，确保 pwrite/lseek/stat 等系统调用全面升级为 pwrite64/lseek64/stat64，彻底根治 32 位 MIPS 平台下单文件超过 2GB 偏移量溢出沦为负数导致的 EINVAL (Invalid argument) 写入中断。

2026/10/24：
- 修复 MI-R3P 系列编译失败（undefined reference to `dl_update_power_led`）：此前 CONFIG_FIRMWARE_INCLUDE_POWER_LED_HEARTBEAT 编译开关仅将 dl_update_power_led() 的定义包进 APP_PWR_HEARTBEAT，而 dl_on_timer()/dl_update_leds() 的调用点仍只判断 BOARD_GPIO_LED_POWER，导致所有定义了电源灯但未开启该特性的机型（MI-R3P-spi、MI-R3P、K2P、DIR-878 等约 50 款）在 user/rc 链接阶段报错；现将函数定义条件放宽为 BOARD_GPIO_LED_POWER，仅把 CPU 占用率采样与负载心跳/呼吸模式保留在 APP_PWR_HEARTBEAT 内，未启用心跳的机型回退到“关闭/常亮”逻辑；
- MI-R3P、MI-R3P-spi、MI-R3P-breed 启用 CONFIG_FIRMWARE_INCLUDE_POWER_LED_HEARTBEAT=y，电源灯支持按 CPU 负载的心跳/呼吸律动；
- 二次配置分区内核选项 CONFIG_MTD_CONFIG2_PART 除 PR2000 外全部在板级内核配置中显式写入 # CONFIG_MTD_CONFIG2_PART is not set（共 58 个配置文件，含 5.0 与 breed 变体），彻底消除其它机型构建时出现的 (NEW) 交互询问。
- MI-R3G 与 MI-R3P-spi 启用 CONFIG_FIRMWARE_INCLUDE_6RELAYD=y（支持 3 层 IPv6 动态中继）；
- MI-R3G 启用 CONFIG_FIRMWARE_INCLUDE_POWER_LED_HEARTBEAT=y，前面板蓝色电源灯支持基于 CPU 负载与系统平均负载的智能生命律动；
- 梳理澄清 MI-R3G 无线驱动架构，确认 MT76X3_AP 对应 MT7603E 2.4GHz 官方驱动模块，破除历史误判禁令。

2026/10/18：
- 新增 NETGEAR PR2000 便携式无线旅行路由器（MT7620N）全套板级适配与专属固件移植：
  - 硬件逆向与引脚映射：
    - 复位按键：BOARD_GPIO_BTN_RESET 映射至物理 GPIO 1（低电平有效）；
    - 指示灯体系：BOARD_GPIO_LED_POWER 映射至 GPIO 72（主状态灯，支持生命律动心跳），BOARD_GPIO_LED_USB 映射至 GPIO 0，BOARD_GPIO_LED_LAN 映射至 GPIO 44；
    - 交换机端口重排：黄色复合口定义为 WAN（Port 4），白色网口定义为 LAN1（Port 0），解决双口旅行路由网口映射与 duplicate case 冲突；
  - 核心缺陷修复与性能突破：
    - 修复原厂 EEPROM 0x36 错误置 0x04 导致的 2.4G 假外置 LNA 缺陷（OpenWrt 遗留大坑），修正为 0x00 强制启用 MT7620 内部高灵敏度 LNA，根治无线接收信号衰减至 <1MB/s 与芯片过载高热；
    - 突破非标 Flash 分区冲刷风险：将原厂藏于 0x300000 的射频标定参数迁移并固化至 Breed 标准 64KB Factory 分区（0x40000）；
  - 出厂贴纸凭据自动同步系统：
    - 从原厂 SC_Private_Data (mtd9) 提取真实出厂 SSID、WPA 密钥、WPS PIN 与硬件 MAC，封装进 Factory 扩展保留区（0x0400）；
    - 在 user/rc/rc.c 的 nvram_restore_defaults() 中加入 PR2000 专属恢复钩子，复位或初次启动时自动同步机身背部贴纸参数（SSID: NETGEAR66, PSK: festivesun652, WPA2-PSK AES），出厂体验无缝闭环；
  - 双配置分区（Config / Config2）与机身物理滑动开关硬件联动：
    - 在 16MB 闪存尾部开辟独立的 64KB 第二配置分区 Config2（mtdblock6，0x00FF0000 ~ 0x01000000），将 Storage 分区收缩至 192KB；
    - 改造 Linux 3.4.x 内核 NVRAM 驱动（nvram_linux.c），在 dev_nvram_init() 启动阶段采样机身物理滑动开关（GPIO 20）：低电平（ALT 档位）挂载 Config2，高电平（默认档位）挂载 Config；
    - 系统 syslog 服务启动时通过 /proc/nvram 自动探测当前生效分区并打印日志（active config partition: Config/Config2），终端与 WebUI 一目了然；
    - WebUI 界面徽标与备份文件名联动：WebUI 顶部固件版本后展示彩色模式徽标（Config 浅蓝 / Config2 绿色），导出配置文件自动命名为 Settings_PR2000_Config.CFG 或 Settings_PR2000_Config2.CFG；
    - 出厂主机名智能区分：Config 恢复默认为主机名 PR2000-Wired，Config2 恢复默认为主机名 PR2000-Wireless，贴纸无线凭据保持无缝同步；
  - SPI Flash 稳定读取模式修复与 SquashFS 解压根治：
    - 修复 MT7620 驱动在 48MHz 下执行双线读取（CONFIG_MTD_SPI_READ_DOR）缺少 Dummy Cycles 导致的位流偏移与 SquashFS xz_dec_run error；
    - 对齐 OpenWrt 官方 DTS (m25p,fast-read) 启用 CONFIG_MTD_SPI_READ_FAST=y（带 1 个 Dummy 哑周期字节采样等待，耐受达 104MHz），彻底根治滑动开关拨向 Wireless 天线侧时射频干扰引发的 SQUASHFS 读校验错误；
  - 指示灯体系精准重构与硬件交换机接管彻底根治：
    - 根治 WiFi 指示灯硬件交换机抢占缺陷：分析查明物理 WiFi 指示灯引脚为 GPIO 44（EPHY_LED4_N），开启内核 CONFIG_RALINK_GPIOMODE_EPHY=y 释放 bit 15，彻底解除内部硬件交换机（EPHY Port 4）对该引脚的硬件直驱锁定；
    - 启用 MT76X2 AP 软闪烁驱动：配置 CONFIG_MT76X2_AP_LED_SOFT=y 与 CONFIG_MT76X2_AP_LED_SOFT_GPIO=44，并在 board.h 中将 WiFi 灯重构为 BOARD_GPIO_LED_SW2G（44），实现无线开启常亮、数据传输软闪烁、无线关闭彻底熄灭；
    - 修复 Internet 指示灯（小地球图标）引脚控制：将 BOARD_GPIO_LED_WAN 修正映射至 GPIO 72，并在 rc.c 的 init_gpio_leds_buttons() 中动态将 GPIOMODE bit 13 切至纯 GPIO 模式，恢复完整的 WAN 连接与外网探测状态指示；
    - 确认 PR2000 主电源灯直连供电轨通电即亮，禁用冗余的 CONFIG_FIRMWARE_INCLUDE_POWER_LED_HEARTBEAT 编译选项并移除相关代码分支；
  - 豪华特性与 BW050-A 100% 对齐：集成 SFE 快捷转发加速、POWER 心跳律动、Transmission 3.00 (v0.1.9 WebUI)、Aria2+AriaNg、Samba 3.6、OpenSSH、KMS (vlmcsd) 及全格式存储驱动，16MB SPI Flash 镜像控制在 11.5MB 精巧区间。
- 完整实现三层 IPv6 中继代理架构（Relay 模式，基于 6relayd，编译宏 CONFIG_FIRMWARE_INCLUDE_6RELAYD=y|n）：
  - 引入极简嵌入式服务守护进程 6relayd（纯 C99 编写，仅依赖标准 C 库与 libresolv，ROMFS 体积仅 44KB）；
  - 完美解决无 DHCPv6-PD 前缀委派环境（单 /64 前缀）下的二级路由 IPv6 下发难题：
    - 保持 WAN 和 LAN 纯三层独立路由架构，IPv4 完整吃满 MTK 硬件 NAT (PPE 硬件加速) 与防火墙保护，局域网终端获取同网段原生公网 IPv6 地址；
    - 完整中继 Router Advertisement (RA 路由广播)、DHCPv6 消息中继以及 Neighbor Discovery Protocol (NDP Proxy 邻居发现代理与路由自动学习)；
    - 路由器自身在 WAN 侧拥有独立公网 IPv6 地址与默认路由，自带满血 PMTU 自动发现与 TCPMSS Clamping，从源头杜绝 MTU 1492 大包黑洞；
    - 联动 dnsmasq：在 Relay 模式下自动禁用 dnsmasq 本地 RA 广播（enable-ra）及地址池构造器，杜绝网段与网关冲突；
  - WebUI 精细化交互体验与严密表单校验：
    - IPv6 外网设置：在中继模式下保留外网 DHCPv6 模式选择（Stateless RA / Stateful DHCPv6 / Both），自动收敛隐藏静态网关/地址等冗余项；
    - IPv6 内网设置：在中继模式下智能隐藏整个内网配置表格（tbl_ip6_lan），杜绝误配本地广播导致网络异常；
    - NAPT66 页面归集、Tooltip 气泡交互与严格表单校验：
      - 将“启用 napt66”从原先杂乱的服务页面规范迁移至 IPv6 专属配置页；
      - 遵照 WebUI 规范在 help.js 中扩展 helpcontent[25]，将互斥说明封装为原生 help_tooltip 悬浮提示框（鼠标悬停即刻优雅弹出交互式气泡）；
      - 在 validForm 中实施严格表单校验，若在 Relay 模式下开启 NAPT66 则在提交时前端拦截并弹出警示，杜绝互斥配置；
  - 经技术验证与对比，彻底剔除二层网桥透传（Passthrough / ebtables broute）及相关试验性内核模块，保持系统内核纯净高效。
- 修复 Transmission Web UI (v0.1.9) 种子列表在拖高详情栏后缩放窗口导致高度塌陷与 Canvas 残影重叠异常：
  - 根因分析：当用户将底部详情面板（detailHeight）向上拉至最大（600px）并缩小窗口时，列表高度计算公式 bodyHeight - headerHeight - footerHeight - detailHeight 击穿为负数，导致详情面板通过 translateY 向上倒冲覆盖列表，同时 Canvas 画布高度非正数引发 clearRect 擦除失效、虚拟滚动坐标塌陷及旧帧残影无限叠加。
  - 修复方案：
    - 列表高度兜底防护：在 DashboardView 的 listheight 计算逻辑中加入 Math.max(120, ...) 最小高度保障，杜绝负数高度击穿。
    - 详情栏拖拽上限动态联动：将详情面板的 max-container-height 动态绑定至当前窗口可用高度（Math.max(120, bodyHeight - headerHeight - footerHeight - 120)），彻底防止拖拽挤压。
    - 虚拟列表与 Canvas 画布防负数：在 CanvasList 与 CanvasMobileList 的 setClientHeight 以及 CanvasTableBody 的 canvasHeight 增加 Math.max(0, ...) 防御，确保清屏与绘制几何坐标严格处于合法区间。

2026/10/17：
- 升级重构电源指示灯（BOARD_GPIO_LED_POWER）生命律动与负载感应系统（BW050-A 等机型支持）：
  - 在 detect_link 中实现多维度的智能心跳指示逻辑，完全复用原生 2 秒主事件循环，零系统唤醒开销：
    - 模式 2 (默认)：基于 CPU 瞬时使用率（/proc/stat）动态心跳（空闲 <20% 温和微闪眨眼、中载 20%~75% 经典 Lub-Dub 双心跳、重载 >=75% 警戒急促连闪）
    - 模式 3：基于系统 1 分钟平均负载（sysinfo loadavg）动态心跳（空闲 <0.3 微闪、中载 0.3~1.0 双心跳、重载 >=1.0 急促连闪）
    - 模式 4：极简均匀慢频呼吸灯（2s 亮 2s 灭）
    - 模式 1：传统常亮（按钮事件）
    - 模式 0：彻底禁用（关闭）
  - 全面联动 WebUI“系统微调”页面（Advanced_Tweaks_Content.asp）与多语言字典（CN/EN/RU/UK），提供全套模式下拉选单，默认值（defaults.c）切换为模式 2
  - 完美兼容夜间定时休眠机制（led_front_t），休眠期间与关闭模式下完全静默熄灭
  - 修复 BW050-A 内核配置缺失的 SFE 依赖占位项（# CONFIG_SHORTCUT_FE is not set、# CONFIG_NF_CONNTRACK_CHAIN_EVENTS is not set），消除 non-interactive Kconfig 提示中断
- 升级 Transmission Web UI 至最新版 v0.1.9（jianxcao/transmission-web）：
  - 彻底去除 PWA 相关后台服务与缓存文件（移除 sw.js、workbox、manifest），避免嵌入式环境缓存异常
  - 移除所有冗余的大体积位图图标（pwa-512.png、pwa-192.png、apple-touch-icon.png），仅保留 2.7KB 矢量 transmission.svg 作为通用图标
  - 为 ROMFS 净省约 330KB 存储空间，保持现代 WebUI 极致轻量与高响应度
- 优化与重构小米路由器 Pro（MI-R3P / MI-R3P-spi）LED 指示灯系统：
  - 修正原配置将网口速率灯误定义为 LAN/WAN/USB 指示灯（GPIO 13/14/16）的错误，移除无效的宏定义
  - 修正 BOARD_NUM_ETH_LEDS 为 1，对应网口单绿灯硬件 PHY 模式，消除 WebUI 幽灵黄灯配置项
  - 适配 4 端口自适应速率指示灯架构（WAN: GPIO 14, LAN1: GPIO 13, LAN2: GPIO 16, LAN3: GPIO 15）
  - 前面板 RGB 三色状态指示灯防混色支持：在 rc 中对 BOARD_MIR3P 启用红 (6)、黄 (10) 通道熄灭保护，确保运行阶段纯蓝发光
  - 补全 MI-R3P-spi 内核配置中缺失的 RALINK_CPUSLEEP、RT2880_FLASH_AUTO 依赖项与 EXT4_USE_FOR_EXT23 兼容项
- 优化与重构小米路由器 3G（MI-R3G）LED 指示灯系统：
  - 修正原配置将 LAN1 误定义为 USB 指示灯（GPIO 14）的错误，移除无效的 USB LED 宏
  - 修正 BOARD_NUM_ETH_LEDS 为 1，对应网口单绿灯硬件 PHY 模式，消除 WebUI 幽灵黄灯配置项
  - 增加通用网口速率指示灯框架（BOARD_GPIO_LED_*_SPEED）：
    - 采用方案1速率指示逻辑：1000M 全双工常亮、100M 熄灭、10M 慢速闪烁，半双工异常时快闪报警，未连线熄灭
    - 优化轮询开销：挂载至链路变动中断与阶段性时钟，仅在 link 变化或闪烁周期按需刷新，无链路变动时零性能开销
  - 解决前面板三色状态 LED（红 6 / 蓝 8 / 黄 10）混色问题：系统运行中关闭红/黄通道，纯净点亮主蓝灯
  - 调整与统一网口速率指示灯为 2 秒原生节拍体系（降速防眩光，原生 2s 轮询合并）：
    - 千兆全双工（1000M FD）：熄灭
    - 百兆全双工（100M FD）：常亮
    - 十兆全双工（10M FD）：慢闪（2s 亮 2s 灭，周期 4s）
    - 百兆半双工（100M HD）：慢闪（2s 亮 4s 灭，周期 6s）
    - 十兆半双工（10M HD）：慢闪（2s 亮 6s 灭，周期 8s）
    - 未插线（No Link）：熄灭
  - 简化 detect_link 架构，直接复用原版 2s（DL_POLL_INTERVAL）主事件循环计数器驱动 LED 闪烁周期，零额外唤醒开销
  - 扩充通用网口速率指示灯抽象（BOARD_GPIO_LED_*_SPEED），补齐 LAN3 / LAN4 宏定义与事件处理
  - 网口速率指示灯联动 WebUI “网卡端口 LED (绿)”配置：当 ether_led0 关闭（11）或处于定时休眠（!led_ether_t）时，速率指示灯（琥珀色）同步强制熄灭并不再亮起；并在 update_ether_leds 中增加即时刷新通知
- 优化 USB 指示灯（front_led_usb=3）联动机制：基于 USB 存储挂载状态控制，未插入设备或安全弹出存储设备后彻底熄灭，挂载就绪后常亮，读写数据传输时闪烁
- 在存储设备安全弹出（ejusb / safe_remove_stor_device）及热插拔事件中增加指示灯即时刷新通知（notify_leds_detect_link）
- 修复 WebUI 中文翻译（CN.dict）中 USB 指示灯模式描述颠倒的错误（模式2更正为“USB 设备已连接”，模式3更正为“USB 存储读写活动 (挂载常亮，读写闪烁)”）
- 将默认 front_led_usb 初始值由 1 调整为 3
----------------------------------------------------------

2026/07/18：
- 修复 MI-R3G 5G WiFi 异常（移除无效的 MT76X3_AP 驱动，避免抢走 5G 设备）
- 修正 MI-R3P-spi 内核配置：NAND→SPI 闪存、ETH_LEDS、移除无效 STORE_PART_SIZ
- 修复 MI-R3P-spi SPI 闪存 MTD_STORE_PART_SIZ 缺失导致编译报错
- 确认 BW050-A 5G FEM SKY85703-11 需使用 eeprom(1).bin 校准数据
- 修复 minidlna 缺 ffmpeg 共享库问题（libavformat/libavcodec/libavutil）
- BW050-A 启用 microSD 卡槽支持（MTK MMC 驱动）
- 创建 BW050-A_SUMMARY.md 设备配置总览文档
----------------------------------------------------------
- 升级 aria2 到 1.37.0
- 升级 AriaNg (aria2 网页控制台) 到 1.3.14
- 升级 Transmission Web Control 到 1.6.1-update1（最终版）
- 修复 transmission 静态链接 libstdc++（解决启动报错）
- 升级 OpenSSL 到 1.1.1w（1.1.1 系列最终版，修复多个 CVE 漏洞）
- 新增 Transmission 新版 Web UI 编译选项（CONFIG_FIRMWARE_INCLUDE_TRANSMISSION_WEB_NEW），来自 https://github.com/jianxcao/transmission-web
- 修复 transmission 缺 libstdc++.so.6 问题（将工具链库文件打包进固件）

2026/07/17：
----------------------------------------------------------
- 基于 RT-AC51U 配置文件适配 BW050-A 路由器（MT7620+MT7610），设备标签为 “专用设备BW050-A”

很久以前：
----------------------------------------------------------
- 适配 MAC2600R 路由器
- 适配 TCL-T1 路由器（MT7628）
