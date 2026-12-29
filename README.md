## M4 (mici) 适配说明

本仓库是 [commaai/openpilot](https://github.com/commaai/openpilot) 的 fork，针对 M4/mici 硬件做适配。每个官方 release 版本对应一个 M4 分支和 tag，代码基于该版本并应用 M4 适配 patch：

| 官方版本 | 分支 | Tag | AGNOS boot |
|---|---|---|---|
| v1.0 | `m4-v1.0` | `v1.0-m4` | [agnos-20.8-m4](https://github.com/finnohk/agnos-builder/releases/tag/agnos-20.8-m4) |
| v0.11.2 | `m4-v0.11.2` | `v0.11.2-m4` | [agnos-19.9-m4](https://github.com/finnohk/agnos-builder/releases/tag/agnos-19.9-m4) |

### 适配内容

- **AGNOS boot 镜像**：`openpilot/common/hardware/comma/agnos.json` 中 boot 分区改为使用 [finnohk/agnos-builder](https://github.com/finnohk/agnos-builder) 对应版本的 M4 boot.img（内核包含触摸坐标反转、面板初始化序列、音频 DTS 修改），system 分区仍为官方原版。
- **功放启用**：`openpilot/common/hardware/comma/hardware.py` 中 mici 不再跳过 Amplifier，按 tizi 的功放配置初始化。
- **音量参数**：`openpilot/selfdrive/ui/soundd.py` 中 mici 使用与 tizi 相同的环境噪声/音量基准。
- **相机内参**：`openpilot/common/transformations/camera.py` 中 os 相机焦距按 M4 镜头调整（主摄 1522 → 2666，鱼眼 567 → 520，均按原缩放系数）。
- **音频路由脚本**：新增 `mici-tizi-audio-agnos19.sh`，在设备上以 sudo 运行一次，将音频路由改为 TERT_MI2S 并按 tizi 配置功放；脚本同时支持 AGNOS 20.8（改 `/usr/comma/boot.sh`）和旧版 AGNOS（改 `/usr/comma/sound/sound_init.sh` 与 `amplifier.py`），运行后重启生效。
- **EC20 定位**。M4 在 AGNOS 初始化后、`manager` 启动前检查诊断串口所属 USB 模组。识别到 `EC20-CE-FILG` 时自动创建 `/persist/comma/use-quectel-gps`，恢复 `/persist` 只读，并启用 `qcomgpsd` 的 EC20 定位报文解析。标记已有时直接沿用。EG25 和其他模组继续使用原有流程。

EC20 可以正常上网却收不到定位时，可先确认 `/persist/comma/use-quectel-gps` 存在，再进入 onroad 确认 `qcomgpsd` 在运行。EC20 与 EG25 实测使用相同的 USB VID/PID（`2c7c:0125`）和相同长度的 `0x1476` 报文，适配通过 USB 产品名识别模组。

`master` 保存各版本的硬件补丁 `patches/m4-hardware-<版本>.patch`。手动运行 `M4 bootstrap` workflow 后，公用的 `patches/m4-ec20.patch` 会应用到 `m4-v1.0` 和 `m4-v0.11.2`。

### 安装步骤（M4 设备）

以下命令在 M4 设备上通过 SSH 执行。安装或更新期间保持车辆静止、设备接通电源并连接网络，不要在行驶中操作。

先按官方版本选择分支和目标 AGNOS：

| 官方版本 | 安装分支 | 目标 AGNOS |
|---|---|---|
| v1.0 | `m4-v1.0` | 20.8 |
| v0.11.2 | `m4-v0.11.2` | 19.9 |

1. SSH 登录设备，并确认当前 AGNOS 版本：

   ```bash
   ssh comma@<设备IP>
   cat /VERSION
   ```

2. 以 `depth=1` 浅克隆 M4 分支到临时目录。主仓库和所有 submodule 都只克隆所需的一层：

   ```bash
   # v1.0 使用 m4-v1.0；v0.11.2 改为 m4-v0.11.2
   BRANCH=m4-v1.0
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

   - 如果输出已经是目标 AGNOS `20.8（v1.0）或 19.9（v0.11.2）`，直接执行：

     ```bash
     sudo ./mici-tizi-audio-agnos19.sh
     sudo reboot
     ```

   - 如果输出还不是目标 AGNOS `20.8（v1.0）或 19.9（v0.11.2）`，先重启，让新安装的 openpilot 按 `agnos.json` 完成 AGNOS 更新。更新期间设备可能自动重启多次，不要断电；待设备重新启动并能 SSH 登录后，再执行：

     ```bash
     sudo reboot
     # 设备更新完成并重新上线后，重新 SSH 登录
     cd /data/openpilot
     cat /VERSION
     sudo ./mici-tizi-audio-agnos19.sh
     sudo reboot
     ```

   音频脚本成功时会输出 `Audio configuration installed. Reboot the device to apply it.`；如果输出 `Already configured`，说明对应配置已经存在。最后一次重启后，确认 openpilot 能正常启动、触摸和声音正常，再按需删除第 3 步生成的 `openpilot.bak-*` 备份。

---

<div align="center" style="text-align: center;">

<h1>openpilot</h1>

<p>
  <b>openpilot is an operating system for robotics.</b>
  <br>
  Currently, it upgrades the driver assistance system in 325+ supported cars.
</p>

<h3>
  <a href="https://docs.comma.ai">Docs</a>
  <span> · </span>
  <a href="https://docs.comma.ai/contributing/roadmap/">Roadmap</a>
  <span> · </span>
  <a href="https://github.com/commaai/openpilot/blob/master/docs/CONTRIBUTING.md">Contribute</a>
  <span> · </span>
  <a href="https://discord.comma.ai">Community</a>
  <span> · </span>
  <a href="https://comma.ai/shop">Try it on a comma four</a>
</h3>

Quick start: `bash <(curl -fsSL openpilot.comma.ai)`

[![openpilot tests](https://github.com/commaai/openpilot/actions/workflows/tests.yaml/badge.svg)](https://github.com/commaai/openpilot/actions/workflows/tests.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![X Follow](https://img.shields.io/twitter/follow/comma_ai)](https://x.com/comma_ai)
[![Discord](https://img.shields.io/discord/469524606043160576)](https://discord.comma.ai)

</div>

<table>
  <tr>
    <td><a href="https://youtu.be/NmBfgOanCyk" title="Video By Greer Viau"><img src="https://github.com/commaai/openpilot/assets/8762862/2f7112ae-f748-4f39-b617-fabd689c3772"></a></td>
    <td><a href="https://youtu.be/VHKyqZ7t8Gw" title="Video By Logan LeGrand"><img src="https://github.com/commaai/openpilot/assets/8762862/92351544-2833-40d7-9e0b-7ef7ae37ec4c"></a></td>
    <td><a href="https://youtu.be/SUIZYzxtMQs" title="A drive to Taco Bell"><img src="https://github.com/commaai/openpilot/assets/8762862/05ceefc5-2628-439c-a9b2-89ce77dc6f63"></a></td>
  </tr>
</table>


## Using openpilot in a car

To use openpilot in a car, you need four things:
1. **Supported Device:** a comma four, available at [comma.ai/shop/comma-four](https://comma.ai/shop/comma-four).
2. **Software:** The setup procedure for the comma four allows users to enter a URL for custom software. Use the URL `openpilot.comma.ai` to install the release version.
3. **Supported Car:** Ensure that you have one of [the 325+ supported cars](docs/CARS.md).
4. **Car Harness:** You will also need a [car harness](https://comma.ai/shop/car-harness) to connect your comma four to your car.

We have detailed instructions for [how to install the harness and device in a car](https://comma.ai/setup). Note that it's possible to run openpilot on [other hardware](https://blog.comma.ai/self-driving-car-for-free/), although it's not plug-and-play.


### Branches

Running `master` and other branches directly is supported, but it's recommended to run one of the following prebuilt branches:

| comma four branch      | comma 3X branch        | URL                                    | description                                                                         |
|------------------------|------------------------|----------------------------------------|-------------------------------------------------------------------------------------|
| `release-mici`         | `release-tizi`         | openpilot.comma.ai                     | This is openpilot's release branch.                                                 |
| `release-mici-staging` | `release-tizi-staging` | openpilot-test.comma.ai                | This is the staging branch for releases. Use it to get new releases slightly early. |
| `nightly`              | `nightly`              | openpilot-nightly.comma.ai             | This is the bleeding edge development branch. Do not expect this to be stable.      |
| `nightly-dev`          | `nightly-dev`          | installer.comma.ai/commaai/nightly-dev | Same as nightly, but includes experimental development features for some cars.      |

For [chestnut](https://comma.ai/shop/chestnut), use the following installer URLs:

| branch                       | URL                                                        | description                                                                         |
|------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `nightly-chestnut`           | installer.comma.ai/commaai/nightly-chestnut                | This is the bleeding edge development branch. Do not expect this to be stable.      |
| `nightly-chestnut-dev`       | installer.comma.ai/commaai/nightly-chestnut-dev            | Same as nightly, but includes experimental development features for some cars.      |

## To start developing openpilot

openpilot is developed by [comma](https://comma.ai/) and by users like you. We welcome both pull requests and issues on [GitHub](https://github.com/commaai/openpilot).

* Join the [community Discord](https://discord.comma.ai)
* Check out [the contributing docs](docs/CONTRIBUTING.md)
* Check out the [openpilot tools](tools/)
* Code documentation lives at [docs.comma.ai](https://docs.comma.ai)
* Information about running openpilot lives on the [community wiki](https://github.com/commaai/openpilot/wiki)

Want to get paid to work on openpilot? [comma is hiring](https://comma.ai/jobs#open-positions) and offers lots of [bounties](https://comma.ai/bounties) for external contributors.

## Safety and Testing

* openpilot observes [ISO26262](https://en.wikipedia.org/wiki/ISO_26262) guidelines, see [SAFETY.md](docs/SAFETY.md) for more details.
* openpilot has software-in-the-loop [tests](.github/workflows/tests.yaml) that run on every commit.
* The code enforcing the safety model is written in C, see [opendbc](https://github.com/commaai/opendbc#code-rigor) and [panda](https://github.com/commaai/panda#code-rigor) code rigor for more details.
* opendbc has software-in-the-loop [safety tests](https://github.com/commaai/opendbc/tree/master/opendbc/safety/tests) for every supported car.
* Internally, we have a hardware-in-the-loop [test suite](alfred.toml) that builds and tests openpilot on device.
* panda has additional hardware-in-the-loop [tests](https://github.com/commaai/panda/tree/master/tests/hitl).
* We run the latest openpilot in a testing closet containing 10 comma devices continuously replaying routes.

<details>
<summary>MIT Licensed</summary>

openpilot is released under the MIT license. Some parts of the software are released under other licenses as specified.

Any user of this software shall indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders, affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands, damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without limitation attorneys’ fees and costs) which arise out of, relate to or result from any use of this software by user.

**THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT.
YOU ARE RESPONSIBLE FOR COMPLYING WITH LOCAL LAWS AND REGULATIONS.
NO WARRANTY EXPRESSED OR IMPLIED.**
</details>

<details>
<summary>User Data and comma Account</summary>

By default, openpilot uploads driving data to our servers. You can also access your data through [comma connect](https://connect.comma.ai/). We use your data to train better models and improve openpilot for everyone.

openpilot is open source software, and users can disable data collection if they wish.

openpilot logs the road-facing cameras, CAN, GPS, IMU, magnetometer, thermal sensors, crashes, and operating system logs.
The driver-facing camera and microphone are only logged if you explicitly opt-in in settings.

By using openpilot, you agree to [our Privacy Policy](https://comma.ai/privacy). You understand that use of this software or its related services will generate certain types of user data, which may be logged and stored at the sole discretion of comma. By accepting this agreement, you grant an irrevocable, perpetual, worldwide right to comma for the use of this data.
</details>
