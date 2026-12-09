# 在 macOS 27（Apple Silicon）上刷 A6400-Extra-Menu：实测记录与可行路径

> **这不是官方文档，也不构成教程。** 下面只是我这台机器上的一次实测记录，包含失败路径和证据，供遇到同样问题的人少走弯路。
> 刷机本身有风险（会改写机身 `/etc` 与 flash、掉保修），**请自己判断**。项目作者明确禁止任何形式的商业倒卖。

- 实测日期：2026-12-09 ~ 12-10
- 相机：Sony **ILCE-6400**，FW **2.00**，**2021 出厂批次**（机内 `viewUnified2.so` = 11530508 B）
- 模组版本：**A6400-Extra-Menu V5.4.5**（`package_id = b594a73f5c5f3c24`）
- 宿主：Mac mini（Apple **M4**），macOS **27.2.1（26B131）**

---

## 一、结论速览

| 路径 | 结果 | 卡在哪 |
| --- | --- | --- |
| macOS 上直接跑（官方 `skills/macos-install` 流程） | ❌ | `libusb_claim_interface` 抢不到接口，`IOCreatePlugInInterfaceForService: out of resources` |
| Windows 11 **ARM** 虚拟机 + 官方 exe | ❌ | ARM64 Windows 装不了 x86 的 libusb-win32 内核驱动 |
| **Linux 虚拟机 + 官方 Python 脚本** | ✅ | 需要给虚拟机做 USB 直通 |

**唯一通的本地路径是 Linux 客人。** 不是脚本问题，是 macOS 26+ 的系统限制。

---

## 二、为什么 macOS 直刷不行

设备能被枚举、能打开、能 `set_configuration`，**只有 claim 接口这一步失败**：

```text
libusb: debug [libusb_open] open 0.14
libusb: debug [darwin_open] device open for access
libusb: debug [libusb_set_configuration] configuration 1
libusb: debug [libusb_claim_interface] interface 0
libusb: error [darwin_claim_interface] IOCreatePlugInInterfaceForService: out of resources
```

对上层是 `usb.core.USBError: [Errno None] Other error`。

原因是 Apple 的 `IOUSBMassStorageDriver` 在枚举时就独占了接口（`ioreg` 里 `IOUSBHostInterface@0` 处于 `matched`）。

libusb 官方把这类问题关成「known macOS limitation」：

- [libusb#1720](https://github.com/libusb/libusb/issues/1720) — 维护者原话：*"If it is macOS 26, then you can basically forget about using libusb with your device."*
- [libusb#1851](https://github.com/libusb/libusb/issues/1851) — 关闭为 *"known limitations of macOS"*

**试过、都无效的绕法**（省得别人重复）：

1. 同一 handle 重试 claim 20 次 —— libusb 只在设备层重试，接口层没有
2. 先 `set_configuration(1)` 再 claim
3. `dev.reset()` 后重新取句柄
4. `detach_kernel_driver(0)` —— 返回成功但无效（macOS 不是 Linux 语义）
5. `diskutil unmount` / `diskutil eject` 卸载或弹出相机卷 —— 接口不释放
6. 直接发 EP0 厂商请求 `StartSenser` `(1, 0x37ff, 0xd7aa)` 想先进服务模式 —— 相机回 `Pipe error`；而且 `SonySenserAuthDevice.authenticate()` 走 bulk，仍要 claim

> ⚠️ 不要试图 `kextunload com.apple.iokit.IOUSBMassStorageDriver`。它会把**所有 USB 移动硬盘**一起强制卸载——如果你的系统目录软链在外接盘上，会连带打断正在运行的程序。

---

## 三、为什么 Windows ARM 虚拟机也不行

官方 Win-NoWSL 包里 `a6400_win_deploy.exe`、`wdi-simple.exe`、`libusb0.dll` 都是 **x86-64**。

- 用户态 exe 靠 Windows 的 x64 模拟能跑起来（界面都正常）
- 但 `wdi-simple` 要装的是 **libusb0.sys 内核驱动**，而 ARM64 Windows 只能加载 ARM64 驱动

实测报错（设备已确认连上、VID/PID 正确）：

```text
Installing driver(s)...
USB\VID_054C&PID_0CA8&REV_0200: Operation not supported or not implemented
[!] wdi-simple (054C:0CA8) 返回 rc=4294967284
Looking for Sony devices
No devices found. Please make sure that the camera is connected.
```

另外脚本自己写明：**PMCA 不支援 WinUSB，选 WinUSB 会显示 No devices found**。所以「用 Zadig 改成 WinUSB」也不是出路——libusb-win32 从来没有 ARM64 版本。

---

## 四、可行路径：Linux 虚拟机

### 4.1 前提

- VMware Fusion（实测 26.0.1）在 Apple Silicon 上可以把相机**整体**交给虚拟机。宿主侧 `IOUSBMassStorageDriver` 接口数会归零，虚拟机日志出现 `connected to usb_xhci port N`。
- Linux 侧 libusb 不需要绑任何驱动，中途切服务模式（`054C:0CA8` → `054C:0336`）也不用重新绑。

### 4.2 无人值守安装 Ubuntu（可选，但省事）

准备一个 cloud-init 种子盘，卷标必须是 `CIDATA`：

```bash
mkdir -p seed
cat > seed/meta-data <<'EOF'
instance-id: a6400-flash-1
local-hostname: a6400
EOF

cat > seed/user-data <<'EOF'
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  identity:
    hostname: a6400
    username: <user>
    password: "<SHA-512 crypt hash>"     # ← 必填，漏了会报 Malformed autoinstall
  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - ssh-ed25519 AAAA... 
  storage:
    layout:
      name: direct
  packages:
    - openssh-server
    - python3-venv
    - python3-pip
    - git
    - curl
    - unzip
  late-commands:
    - curtin in-target -- sh -c "echo '<user> ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/90-<user>; chmod 440 /etc/sudoers.d/90-<user>"
EOF

hdiutil makehybrid -o seed.iso -iso -joliet -default-volume-name CIDATA seed
```

两个坑：

- `identity.password` 是**必填项**，漏掉会 `Malformed autoinstall in 'identity' section`
- macOS 自带的 `openssl passwd` **不支持 `-6`**，SHA-512 哈希要用 Python 的 `passlib` 生成

### 4.3 手写 vmx 时注意 PCIe 插槽

Apple 芯片上高编号插槽必须挂在 `pciBridge` 上，否则开机会报：

```text
No PCIe slot available for Ethernet0.  Remove Ethernet0 and try again.
```

能用的分配（照着一台正常运行的 ARM Windows 虚拟机抄）：

```ini
pciBridge4.present = "TRUE"
pciBridge4.virtualDev = "pcieRootPort"
pciBridge4.functions = "8"
pciBridge4.pciSlotNumber = "21"
# pciBridge5/6/7 → 22 / 23 / 24
nvme0.pciSlotNumber = "224"
sata0.pciSlotNumber = "19"
usb.pciSlotNumber = "16"
usb_xhci.pciSlotNumber = "192"
ethernet0.pciSlotNumber = "160"
```

### 4.4 让虚拟机开机自动抓相机

Fusion 的 USB 菜单很难脚本化，直接写进 vmx 更可靠：

```ini
usb.autoConnect.device0 = "vid:054c pid:0ca8"
usb.autoConnect.device1 = "vid:054c pid:0336"
```

### 4.5 宿主给客机传文件

Fusion 的共享文件夹如果宿主路径在开机时不存在，会**静默失效**（客机访问 UNC 报「指定的网络名不再可用」）。改用 HTTP 更省事：

```bash
# 宿主
cd /path/to/package && python3 -m http.server 8000 --bind 0.0.0.0
# 客机（Fusion NAT 网关在 bridge101 上，用 ifconfig bridge101 看 IP）
curl -o pkg.zip http://<网关IP>:8000/pkg.zip
```

注意：Windows 客机里 `C:\` 根目录无写权限，要写用户目录。

### 4.6 部署

```bash
cd <解压后的包目录>
python3 -m venv venv
./venv/bin/pip install -r Sony-PMCA-RE/requirements.txt
./venv/bin/pip install construct          # requirements.txt 里漏了这个
sudo ./venv/bin/python tools/pmca_deploy_v3_clite.py local-boot-package \
    --pmca-dir Sony-PMCA-RE --auto-hook-stub hook-stub.bin --safe-serial
```

成功标志：

```text
Verified up.b64: 1905 lines / 230453 B
V3_CLITE_DEPLOY_OK package=b594a73f5c5f3c24 version=...V5.4.5
Done
```

---

## 五、验收：怎么确认「真的生效」

光看「第 7 页打得开」不够。项目自己的硬标准是：**切 LUT 时 `isp_apply` 变化、`isp_fc_pa` 恒定**。

本次实测数据：

```text
换片前： isp_apply 09011216     isp_fc_pa 03e8f154
换片后： isp_apply 0501115e     isp_fc_pa 03e8f154
```

完整 diag 三段：

```text
TAB7_MLV2_BOOT_BEGIN  package=b594a73f5c5f3c24  pid=702
TAB7_MLV2_VU          sz=11530508              ← 2021 批次（2019 为 11530552）
TAB7_MLV2_BOOT_GUARD_ARMED  try=1  free_kb=6640
MLV2_RESULT=0  changed=1
TAB7_MLV2_INSTALLED        pid=149
TAB7_MLV2_BOOT_GUARD_OK    pid=149
TAB7_MLV2_BOOT_OK          package=b594a73f5c5f3c24  rev=2021
```

`package=` 必须与本次部署的 `package_id` 一致，否则说明跑起来的是旧包。

---

## 六、踩过的坑（按遇到顺序）

1. **数据线**：能供电不等于能传数据。表现是「认出设备 → 立刻掉线」，`ioreg` 里能看到 `DisconnectTag=3`。换一根能导照片的线。
2. **SD 卡必须插着**：没卡开机会自动回原厂，看起来像「没装上」。
3. **macOS 26+ 的 libusb 限制**（见第二节）——这是最终死因，不是脚本问题。
4. **Win-NoWSL 包缺 `tools/build_autoexec_hook.py`**：全新未改机身会在「生成开机挂勾」这步报 `No module named 'build_autoexec_hook'`。从仓库取同名文件放进 `tools/` 即可，失败是干净的（相机退回 `054C:0CA8`，直接重跑）。
5. **Fusion 共享文件夹静默失效**：宿主路径开机时不存在就整个不挂载。
6. **cua / 自动化输入虚拟机的限制**：合成字符（Unicode 输入）Fusion 不转发，只有组合键有效；文字要走剪贴板粘贴。

---

## 七、边界与未验证

诚实说明这份记录覆盖到哪：

- ✅ 已验证：**2021 出厂批次** + **V5.4.5** + **macOS 27.2.1** + **VMware Fusion 26.0.1** + **Ubuntu 24.04 arm64**
- ❌ 未验证：2019 批次、macOS ≤ 15 或 26、Intel Mac、Windows x64 实体机、A6100/A6600
- ❌ 未验证：`--rollback` 在 Linux 侧的实际效果（脚本支持，本次没跑）

如果你的组合不在「已验证」里，请把上面的失败判定当成参考，不要当成结论。

---

## 八、致谢与授权

- 模组作者 [@PCIEARIA](https://github.com/PCIEARIA)，项目：[A6400-Extra-Menu](https://github.com/PCIEARIA/A6400-Extra-Menu)（PolyForm Noncommercial 1.0.0）
- macOS 路线由 `@wenxixixi-miao` 打通（[#16](https://github.com/PCIEARIA/A6400-Extra-Menu/issues/16) / [#17](https://github.com/PCIEARIA/A6400-Extra-Menu/pull/17)）
- 本文只记录过程与证据，**不含任何项目源码**；安装包请从官方 release 下载并自行校验 SHA-256
