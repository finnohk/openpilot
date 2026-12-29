
---

## M4 (mici) 适配说明

此分支/tag（`__TAG__`）基于官方 openpilot `__VERSION__`，针对 M4/mici 硬件做了以下适配修改，其余代码与官方 `__VERSION__` 一致：

- **AGNOS boot 镜像**：`openpilot/common/hardware/comma/agnos.json` 中 boot 分区改为使用 [finnohk/agnos-builder](https://github.com/finnohk/agnos-builder) 的 `agnos-__AGNOS__-m4` Release 中的 M4 boot.img（内核包含触摸坐标反转、面板初始化序列、音频 DTS 修改），system 分区仍为官方 AGNOS __AGNOS__ 原版。
- **功放启用**：`openpilot/common/hardware/comma/hardware.py` 中 mici 不再跳过 Amplifier，按 tizi 的功放配置初始化。
- **音量参数**：`openpilot/selfdrive/ui/soundd.py` 中 mici 使用与 tizi 相同的环境噪声/音量基准。
- **相机内参**：`openpilot/common/transformations/camera.py` 中 os 相机焦距按 M4 镜头调整（主摄 1522 → 2666，鱼眼 567 → 520，均按原缩放系数）。
- **音频路由脚本**：新增 `mici-tizi-audio-agnos19.sh`，在设备上以 sudo 运行一次，将音频路由改为 TERT_MI2S 并按 tizi 配置功放；脚本同时支持 AGNOS 20.8（改 `/usr/comma/boot.sh`）和旧版 AGNOS（改 `/usr/comma/sound/sound_init.sh` 与 `amplifier.py`），运行后重启生效。
- **EC20 定位**。M4 在 AGNOS 初始化后、`manager` 启动前识别 USB 产品名 `EC20-CE-FILG`，自动创建 `/persist/comma/use-quectel-gps` 并恢复 `/persist` 只读，同时启用 `qcomgpsd` 的 EC20 报文解析。标记已有时直接沿用。EG25 和其他模组继续使用原有流程。

EC20 定位故障时，可先确认 `/persist/comma/use-quectel-gps` 存在，再进入 onroad 确认 `qcomgpsd` 在运行。EC20 与 EG25 的 USB VID/PID 和实测 `0x1476` 报文长度相同，适配通过 USB 产品名识别模组。

### 安装步骤（M4 设备）

以下命令在 M4 设备上通过 SSH 执行。安装或更新期间保持车辆静止、设备接通电源并连接网络，不要在行驶中操作。

先确认要安装的版本：本分支/tag 对应官方 openpilot `__VERSION__`，目标 AGNOS 为 `__AGNOS__`。

1. SSH 登录设备，并确认当前 AGNOS 版本：

   ```bash
   ssh comma@<设备IP>
   cat /VERSION
   ```

2. 以 `depth=1` 浅克隆 M4 分支到临时目录。主仓库和所有 submodule 都只克隆所需的一层：

   ```bash
   BRANCH=m4-__VERSION__
   rm -rf /data/openpilot.new
   GIT_LFS_SKIP_SMUDGE=1 git clone --depth=1 --branch "$BRANCH" --single-branch https://github.com/finnohk/openpilot.git /data/openpilot.new
   cd /data/openpilot.new
   git submodule update --init --recursive --depth=1 --jobs 4
   if [ -x tools/lfs.sh ]; then
     ./tools/lfs.sh pull
   else
     git lfs pull
   fi
   git branch --show-current
   git submodule status --recursive
   ```

   确认当前分支与所选版本一致，且 `git submodule status --recursive` 输出的每一行开头都不是 `-`。如果 clone、submodule 或 LFS 拉取失败，先解决网络或存储空间问题并重新执行本步，不要继续替换现有安装。

3. 备份现有 `/data/openpilot`，再把新克隆切换为正式安装目录，并确认开机启动脚本指向它：

   ```bash
   cd /data
   if [ -e openpilot ]; then
     mv openpilot "openpilot.bak-$(date +%Y%m%d-%H%M%S)"
   fi
   mv openpilot.new openpilot
   cat > /data/continue.sh <<'EOF'
   #!/usr/bin/env bash

   cd /data/openpilot
   exec ./launch_openpilot.sh
   EOF
   chmod +x /data/continue.sh
   cd /data/openpilot
   ```

4. 确认 AGNOS 已更新到目标版本，再执行音频路由脚本：

   ```bash
   cat /VERSION
   ```

   - 如果输出已经是目标 AGNOS `__AGNOS__`，直接执行：

     ```bash
     sudo ./mici-tizi-audio-agnos19.sh
     sudo reboot
     ```

   - 如果输出还不是目标 AGNOS `__AGNOS__`，先重启，让新安装的 openpilot 按 `agnos.json` 完成 AGNOS 更新。更新期间设备可能自动重启多次，不要断电；待设备重新启动并能 SSH 登录后，再执行：

     ```bash
     sudo reboot
     # 设备更新完成并重新上线后，重新 SSH 登录
     cd /data/openpilot
     cat /VERSION
     sudo ./mici-tizi-audio-agnos19.sh
     sudo reboot
     ```

   音频脚本成功时会输出 `Audio configuration installed. Reboot the device to apply it.`；如果输出 `Already configured`，说明对应配置已经存在。最后一次重启后，确认 openpilot 能正常启动、触摸和声音正常，再按需删除第 3 步生成的 `openpilot.bak-*` 备份。
