# NEC 飞牛 fnOS 更新后无法启动（initramfs）故障处理记录

- **日期**：2026-12-03
- **设备**：NEC（飞牛 fnOS NAS 主力机，局域网 192.168.1.19，Tailscale 节点 nec-1）
- **系统**：FNOS GNU/Linux，内核 Linux 6.18.18.c1274-trim

## 一、故障现象

- 在飞牛界面里更新系统之后，机器再也没有上线：局域网 ping 不通，SSH、飞牛管理界面（5666 端口）、Tailscale 全部无响应。
- 一度误判为「关机后无法开机 / 硬件故障」，远程无法重启（该机未配网络唤醒 WoL、无智能插座）。
- 给机器接上显示器后才看到真相：**机器能开机、硬件完好**，但启动停在 BusyBox 的 initramfs 急救 shell，进不了系统：

```
Booting 'FNOS GNU/Linux'
Loading Linux 6.18.18.c1274-trim ...
Loading initial ramdisk ...

BusyBox v1.35.0 (Debian 1:1.35.0-4+b5) built-in shell (ash)
Enter 'help' for a list of built-in commands.

(initramfs)
```

## 二、排查过程（在 initramfs 提示符下操作）

**1. 确认启动要找的根分区**

```
(initramfs) cat /proc/cmdline
BOOT_IMAGE=/boot/vmlinuz-6.18.18.c1274-trim root=UUID=2b67de06-ec2b-454c-a431-94c19872a509 ro ...
```

**2. 看实际能见到的分区**

```
(initramfs) blkid
/dev/nvme0n1p1: UUID="6934-214F" TYPE="vfat"
/dev/nvme0n1p2: UUID="2b67de06-ec2b-454c-a431-94c19872a509" TYPE="ext4"
...
```

根分区的 UUID 与启动参数**完全一致** —— 分区没丢、UUID 没变，不是「找不到盘」。

**3. 手动挂载试探**

```
(initramfs) mount /dev/nvme0n1p2 /root
mount: mounting /dev/nvme0n1p2 on /root failed: Invalid argument
```

注意这个坑：BusyBox 的 `mount` 不带 `-t` 自动识别文件系统时会误报 `Invalid argument`。写死类型即可正常挂载，`cat /proc/filesystems` 也能确认内核 ext4 支持完好：

```
(initramfs) mount -t ext4 /dev/nvme0n1p2 /root    # 成功，无报错
```

**4. 只读检查文件系统**

```
(initramfs) e2fsck -n /dev/nvme0n1p2
/dev/nvme0n1p2 contains a file system with errors, check forced.
Pass 2: Checking directory structure
Missing '..' in directory inode 2097205.
Pass 3: Checking directory connectivity
Unconnected directory inode 2097205 (was in /tmp)
Pass 4: Checking reference counts
Inode 2097153 ref count is 24, should be 23.
Inode 2097205 ref count is 3, should be 2.
Pass 5: Checking group summary information
Block bitmap differences: -10543288 -10958441
Inode bitmap differences: -(2097201--2097202)
Directories count wrong for group #256 (36, counted=35).
/dev/nvme0n1p2: ***** WARNING: Filesystem still has errors *****
```

## 三、根因

系统更新过程中，根文件系统（ext4，/dev/nvme0n1p2）出现元数据损伤：/tmp 中一个目录丢失 `..` 成为孤儿、引用计数与位图不一致。开机自检 fsck 无法通过，initramfs 于是把启动中断在急救 shell，系统起不来、网络自然全无响应。数据池（独立的 btrfs 卷）未受影响。

## 四、修复步骤

在 `(initramfs)` 提示符下依次执行（若此前手动挂载过根分区，先卸载）：

```
(initramfs) umount /root
(initramfs) e2fsck -y /dev/nvme0n1p2
(initramfs) e2fsck -n /dev/nvme0n1p2
(initramfs) reboot
```

要点：

- `e2fsck -n` 是**只读检查、不会修复**；`e2fsck -y` 才是真修复（对所有修复提问自动回答 yes）。
- 第 1 条跑完，结尾应出现 `FILE SYSTEM WAS MODIFIED`。
- 第 2 条复查应干净、不再有 `WARNING: Filesystem still has errors`，**确认后再重启**。
- 修复全程不要断电。

## 五、修复验证（2026-12-03 18:20 CST）

- 机器正常进入飞牛系统，不再掉入 initramfs。
- 局域网 ping 192.168.1.19 通；飞牛界面 `http://192.168.1.19:5666` 返回 200；8082 站点返回 200；外网隧道 `https://nec.2052013.xyz` 返回 200。

## 六、经验教训

1. **「开不了机」先接显示器看屏幕**：本例硬件完好，是软件层启动失败；只看网络侧会误判成硬件故障。
2. **`e2fsck -n` 只看病不治病**：本次曾因只跑了 `-n` 就重启，白绕一圈；修复必须跑 `-y`，且复查干净后再重启。
3. **BusyBox mount 要写死 `-t`**：不带 `-t` 的 `Invalid argument` 是自动识别的坑，不代表文件系统类型有问题。
4. **更新系统前先备份、更新后立即确认能正常重启**，避免损伤攒到下次开机才暴露。
