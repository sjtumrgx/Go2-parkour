# Robot Parkour Learning（详细中文使用说明）

项目主页：<https://robot-parkour.github.io/>
论文：**Robot Parkour Learning**, CoRL 2023 Oral，Best Systems Paper Award Finalist
原作者：Ziwen Zhuang, Zipeng Fu, Jianren Wang, Christopher Atkeson, Sören Schwertfeger, Chelsea Finn, Hang Zhao

<p align="center">
  <img src="images/teaser.jpeg" width="80%"/>
</p>

---

## 目录

- [1. 这个仓库能做什么](#1-这个仓库能做什么)
- [2. 仓库结构与关键入口](#2-仓库结构与关键入口)
- [3. 先看清楚：当前开源版本的现实预期](#3-先看清楚当前开源版本的现实预期)
- [4. 环境要求](#4-环境要求)
- [5. 安装与基础配置](#5-安装与基础配置)
- [6. 当前代码里真正可用的 task / 日志路径 / 配置入口](#6-当前代码里真正可用的-task--日志路径--配置入口)
- [7. Go2 训练与蒸馏（当前最推荐、最完整的开源路径）](#7-go2-训练与蒸馏当前最推荐最完整的开源路径)
- [8. Go1 / A1 路线说明](#8-go1--a1-路线说明)
- [9. 仿真里 play / 评估 / 导出视频](#9-仿真里-play--评估--导出视频)
- [10. Go2 实机部署](#10-go2-实机部署)
- [11. Go1 实机部署](#11-go1-实机部署)
- [12. 常见问题与社区经验](#12-常见问题与社区经验)
- [13. 参考资料](#13-参考资料)
- [14. Citation](#14-citation)

---

## 1. 这个仓库能做什么

这个仓库包含三大块内容：

1. **仿真环境与任务定义**：`legged_gym/`
   - 基于 Isaac Gym 的地形、障碍赛道、观测、奖励、domain randomization、训练脚本。
2. **强化学习算法与网络模块**：`rsl_rl/`
   - PPO / teacher-student / recurrent policy / distillation 相关实现。
3. **实机部署代码**：`onboard_codes/`
   - Go1（ROS1）与 Go2（ROS2）部署脚本、视觉编码脚本、实机控制接口。

---

## 2. 仓库结构与关键入口

```text
.
├── README.md
├── legged_gym/
│   ├── setup.py
│   ├── legged_gym/
│   │   ├── envs/                 # 任务注册、各机器人配置
│   │   ├── scripts/train.py      # 训练入口
│   │   ├── scripts/play.py       # 仿真回放/可视化入口
│   │   ├── scripts/collect.py    # 蒸馏/DAgger 数据采集入口
│   │   └── utils/task_registry.py
├── rsl_rl/
│   ├── setup.py
│   └── rsl_rl/
├── onboard_codes/
│   ├── Deploy-Go1.md
│   ├── Deploy-Go2.md
│   ├── go1/
│   └── go2/
├── go1_ckpts/                    # 示例 Go1 ckpt / 相机支架 STEP 文件
└── images/
```

### 关键文件，建议先过一遍

- `legged_gym/legged_gym/envs/__init__.py`
  当前仓库里**真正注册**的 task 都在这里。
- `legged_gym/legged_gym/envs/go2/go2_config.py`
  Go2 平地 walking 基础配置。
- `legged_gym/legged_gym/envs/go2/go2_field_config.py`
  Go2 oracle/field parkour 配置。
- `legged_gym/legged_gym/envs/go2/go2_distill_config.py`
  Go2 student/distill 配置。
- `legged_gym/legged_gym/scripts/train.py`
  训练入口。
- `legged_gym/legged_gym/scripts/collect.py`
  采集 demonstration / DAgger 数据入口。
- `legged_gym/legged_gym/scripts/play.py`
  仿真里加载已训练策略做可视化、录屏、键盘交互。
- `onboard_codes/go2/go2_visual.py` 与 `onboard_codes/go2/go2_run.py`
  Go2 实机视觉编码与策略执行入口。
- `onboard_codes/go1/go1_visual_embedding.py` 与 `onboard_codes/go1/a1_ros_run.py`
  Go1 实机视觉编码与策略执行入口。

---

## 3. 先看清楚：当前开源版本的现实预期

这很重要，否则很容易在安装或复现实验时浪费几天时间。

### 3.1 这份代码是“研究代码 + 公开示例”

仓库里已经给出了：

- Go2 的完整仿真训练配置示例；
- Go1 / Go2 的部署脚本；
- Go1 的示例 checkpoint；
- skill / distillation 相关实现；
- camera extrinsic、teacher/student、dataset、trajectory collector 等真实训练链路代码。

但它**不保证**：

- 你直接按默认配置训练，就能复现论文展示的最终效果；
- 所有历史文档里的任务名称，在当前 `envs/__init__.py` 中都已经注册；
- 新机器、新 CUDA / 新 PyTorch / 新驱动环境下无修改即可跑通。

### 3.2 当前最稳的开源路径：优先走 Go2

从当前代码注册情况看：

- `go2`
- `go2_field`
- `go2_distill`
- `go1_field`
- `go1_distill`

这些 task 是在 `legged_gym/legged_gym/envs/__init__.py` 中实际注册的。

而历史教程里多次提到的：

- `a1_field`
- `a1_distill`
- `a1_climb`
- `a1_leap`
- `a1_crawl`
- `a1_tilt`

**当前这个公开仓库并没有在 task registry 里直接注册出来**。也就是说：

- 文档里可以把 A1 线索讲清楚；
- 但如果你要直接用这些 task 名称跑命令，需要你自己补注册，或参考 Go1/Go2 路线改造。

### 3.3 你应该把这个仓库当成一个“可跑通、可改造的研究基线”

更具体一点：

- **想快速上手**：优先跑 Go2 walking → Go2 field → Go2 distill。
- **想看实机部署**：优先看 `onboard_codes/go2/` 和 `onboard_codes/go1/`。
- **想深挖训练机制**：重点看 `go2_field_config.py`、`go2_distill_config.py`、`collect.py`、`rsl_rl/`。

---

## 4. 环境要求

## 4.1 仿真训练主机（推荐）

- Ubuntu Linux（社区最常见的是 **Ubuntu 20.04**）
- NVIDIA GPU（建议显存尽量大；distill / 多进程 collector 很吃资源）
- Python **3.8** 优先
- Isaac Gym **Preview 4**
- CUDA / 驱动与 PyTorch 版本要彼此匹配

### 关于 PyTorch 版本：请不要机械照抄单一版本号

这个仓库本身的 `legged_gym/README.md` 写过“测试过 `pytorch 2.4.1`”；
但上游 `legged_gym` 官方 README 历史上常见的是 **torch 1.10 + cu113** 这一套。

**实战经验：Isaac Gym 是一个很“版本敏感”的老栈。**
最稳的做法不是“追最新版”，而是：

1. 用一个**干净虚拟环境或 Docker**；
2. 先确认 Isaac Gym 示例能跑；
3. 再固定你当前机器上真正可用的一组 torch / CUDA / driver 组合；
4. 一旦训练开始，不要随便升级任何底层依赖。

## 4.2 实机部署端

### Go2

- Unitree Go2（Jetson Orin / Orin NX / 类似 ARM 平台）
- ROS2
- Unitree Go2 ROS2 / SDK2 相关依赖
- Intel RealSense D435i
- Python 环境 + PyTorch for Jetson

### Go1

- Unitree Go1（Jetson NX 之类常见平台）
- ROS1
- Go1 对应的 Unitree ROS 包
- Intel RealSense D435i
- Python 环境 + PyTorch for Jetson

---

## 5. 安装与基础配置

## 5.1 克隆仓库

```bash
git clone https://github.com/sjtumrgx/Go2-parkour.git
cd parkour
```

## 5.2 创建 Python 环境

推荐用 `venv` 或 conda，下面以 `venv` 为例：

```bash
python3.8 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip setuptools wheel
```

> 如果你的机器只有 Python 3.10/3.11，也不是绝对不能试，但 Isaac Gym 老栈兼容性会明显变差。优先准备一套 Python 3.8 环境。

## 5.3 安装 Isaac Gym Preview 4

1. 从 NVIDIA 官方页面下载 Isaac Gym Preview 4：
   <https://developer.nvidia.com/isaac-gym>
2. 解压后进入 Python 目录：

```bash
cd /path/to/isaacgym/python
pip install -e .
```

3. 运行一个官方示例确认图形/物理环境正常：

```bash
cd ../examples
python 1080_balls_of_solitude.py
```

如果这一步过不去，**不要继续装本仓库**，先把显卡驱动、CUDA、PyTorch、OpenGL/X11 之类问题处理完。

## 5.4 安装本仓库的 Python 包

回到仓库根目录：

```bash
cd /path/to/parkour
pip install -e ./rsl_rl
pip install -e ./legged_gym
```

当前 `setup.py` 里声明的关键依赖：

- `rsl_rl/setup.py`：`torch`, `torchvision`, `numpy`, `tensorboard`, `tabulate`
- `legged_gym/setup.py`：`isaacgym`, `rsl-rl`, `matplotlib`, `tensorboard`, `tensorboardX`, `debugpy`

## 5.5 约定：仿真脚本默认在 `legged_gym/` 目录下运行

这是这个仓库最容易踩的坑之一。

很多路径（尤其是 `logs/`、`config.json`、load/run 逻辑）默认假设你在这个目录运行：

```bash
cd /path/to/parkour/legged_gym
```

下面 README 中所有训练 / play 命令，**默认都假设你已经 `cd legged_gym`**。

---

## 6. 当前代码里真正可用的 task / 日志路径 / 配置入口

## 6.1 当前 `task_registry` 注册的关键 task

来自 `legged_gym/legged_gym/envs/__init__.py`：

| task | 作用 | 典型日志目录 |
| --- | --- | --- |
| `go2` | Go2 平地 walking / rough locomotion | `legged_gym/logs/rough_go2/` |
| `go2_field` | Go2 oracle parkour/field policy | `legged_gym/logs/field_go2/` |
| `go2_distill` | Go2 distillation / student policy | `legged_gym/logs/distill_go2/` |
| `go1_field` | Go1 field/oracle 训练 | `legged_gym/logs/field_go1/` |
| `go1_distill` | Go1 distillation | `legged_gym/logs/distill_go1/` |
| `a1` / `a1_remote` / `go1_remote` | 其他基线 / 遥控相关任务 | 对应实验名 |

## 6.2 每次训练会自动保存什么

`legged_gym/utils/task_registry.py` 中 `make_alg_runner()` 会：

- 自动创建 `logs/<experiment_name>/<timestamp>_<run_name>/`
- 在里面保存：
  - `config.json`
  - `model_*.pt`
  - tensorboard 日志

所以日常最重要的目录就是：

```text
legged_gym/logs/<experiment_name>/<具体run目录>/
```

之后：

- `play.py` 会从这里加载模型；
- `collect.py` 会依赖这些目录做蒸馏或 DAgger；
- 实机部署脚本也会要求你提供一个 `logdir`，里面至少要有 `config.json` 和 `model_*.pt`。

## 6.3 你最常需要手改的配置文件

| 文件 | 你要改什么 | 为什么要改 |
| --- | --- | --- |
| `legged_gym/legged_gym/envs/go2/go2_field_config.py` | `runner.load_run` | 指向你刚训练出来的 Go2 walking run |
| `legged_gym/legged_gym/envs/go2/go2_distill_config.py` | `algorithm.teacher_ac_path` | 指向 oracle/teacher 的 `model_*.pt` |
| `legged_gym/legged_gym/envs/go2/go2_distill_config.py` | `runner.load_run` | 指向你用来继续/初始化 distill 的 teacher run |
| `legged_gym/legged_gym/envs/go2/go2_distill_config.py` | `runner.pretrain_dataset.data_dir` | 多进程蒸馏时 collector 与 trainer 共享的数据目录 |
| `legged_gym/legged_gym/envs/go2/go2_distill_config.py` | `sensor.forward_camera.position / rotation` | 相机外参，决定 sim-to-real 成功率 |
| `legged_gym/legged_gym/envs/go1/go1_field_distill_config.py` | `sub_policy_paths`、`scan_dir`、`load_run` | Go1 skill / distill / resume 路线的关键入口 |
| `legged_gym/legged_gym/envs/a1/a1_field_distill_config.py` | `sub_policy_paths`、`scan_dir`、`load_run` | A1 历史流程说明用，但当前未默认注册 task |

---

## 7. Go2 训练与蒸馏（当前最推荐、最完整的开源路径）

下面这条路线是当前仓库里最适合直接照着做的：

1. 训练 Go2 walking policy（`go2`）
2. 基于 walking policy 训练 oracle parkour（`go2_field`）
3. 基于 oracle parkour 做蒸馏（`go2_distill`）
4. 用 `play.py` 验证
5. 复制蒸馏后的 `logdir` 到机器人上部署

---

### 7.1 第一步：训练 Go2 walking policy

进入 `legged_gym/`：

```bash
cd /path/to/parkour/legged_gym
python legged_gym/scripts/train.py --headless --task go2
```

日志默认在：

```text
legged_gym/logs/rough_go2/
```

训练完成后，记下你的 run 目录名，例如：

```text
Apr17_13-58-46_Go2Rough_...
```

---

### 7.2 第二步：训练 Go2 oracle parkour policy

打开：

```text
legged_gym/legged_gym/envs/go2/go2_field_config.py
```

把 `runner.load_run` 改成你上一步 walking run 的目录。

当前默认代码里类似这样：

```python
load_run = osp.join(logs_root, "rough_go2", "Apr17_13-58-46_...")
```

然后运行：

```bash
python legged_gym/scripts/train.py --headless --task go2_field
```

日志会存到：

```text
legged_gym/logs/field_go2/
```

这一步训练的是**oracle parkour teacher**，也就是后面蒸馏时要拿来当 teacher 的策略。

---

### 7.3 第三步：配置 Go2 distill

打开：

```text
legged_gym/legged_gym/envs/go2/go2_distill_config.py
```

至少确认下面几项：

#### A. `multi_process_`

```python
multi_process_ = True
```

- `True`：适合 **1 个 trainer + 1~N 个 collector 同时运行**。
- `False`：单进程蒸馏，配置简单，但显存/算力压力更大。

> **最关键的结论：**在这个仓库的 Go2 distill 配置里，通常不是只开一个训练脚本就够了。
> 你需要至少同时运行 **两个程序**：
>
> 1. `train.py --task go2_distill`：student/trainer
> 2. `collect.py --task go2_distill --load_run <当前distill run>`：collector

#### B. teacher checkpoint 路径

```python
teacher_ac_path = osp.join(logs_root, "field_go2", "你的teacher run", "model_2000.pt")
```

这必须指向**真实存在**的 teacher checkpoint。

#### C. 继续训练 / 初始化的 run

```python
load_run = osp.join(logs_root, "field_go2", "你的teacher run")
```

当前默认逻辑会基于这个 run 做初始化。

#### D. trainer 与 collector 共享的数据目录

```python
class pretrain_dataset:
    data_dir = "/your/shared/traj_dir"
    keep_latest_n_trajs = 1500
```

这个目录非常重要：

- trainer 和 collector 必须都能访问；
- 最好放在 **本地 NVMe / SSD**；
- 如果放 NFS 或慢盘，吞吐会非常难受；
- `keep_latest_n_trajs = 1500` 的意思是：**trainer 至少要看到 1500 个 `trajectory_*` 目录才会继续读数据**。

> 注意：不同 run 的 `config.json` 里可能记录了不同的 `data_dir`。
> 不要只凭记忆照抄旧教程里的 `/mnt/data3/traj`；请以**你当前正在跑的 distill 配置**或该 run 下保存的 `config.json` 为准。

你可以这样检查当前 run 实际在等哪个目录：

```bash
cd /path/to/parkour/legged_gym
cat logs/distill_go2/<当前run>/config.json | grep data_dir
```

#### E. 深度相机外参

```python
class forward_camera:
    position = ...
    rotation = ...
```

这是 sim-to-real 的关键之一。你真实机器人上 D435i 的安装位姿如果和这里差很多，蒸馏出来的策略在实机上通常会明显掉性能。

---

### 7.4 第四步：先启动 Go2 distill trainer

在第一个终端里运行：

```bash
cd /path/to/parkour/legged_gym
python legged_gym/scripts/train.py --headless --task go2_distill
```

默认日志目录：

```text
legged_gym/logs/distill_go2/
```

启动后，记下这次新生成的 run 名，例如：

```text
Apr20_19-24-37_Go2_10skills_fromApr20_12-17-55
```

这个 run 名在下一步 collector 里要用到。

---

### 7.5 第五步：再开一个终端启动 collector

在第二个终端里运行：

```bash
cd /path/to/parkour/legged_gym
python legged_gym/scripts/collect.py --headless --task go2_distill --log --load_run <distill_run目录名>
```

这里的 `<distill_run目录名>` 指的是你**刚刚启动 distill trainer 之后生成的 run 目录名**，不是 teacher 的 run，也不是旧的 distill run。

例如：

```bash
cd /path/to/parkour/legged_gym
python legged_gym/scripts/collect.py --headless --task go2_distill --log --load_run Apr20_19-24-37_Go2_10skills_fromApr20_12-17-55
```

如果你有多张 GPU，可以再开更多 collector。典型做法：

```bash
CUDA_VISIBLE_DEVICES=1 python legged_gym/scripts/collect.py --headless --task go2_distill --log --load_run <run>
CUDA_VISIBLE_DEVICES=2 python legged_gym/scripts/collect.py --headless --task go2_distill --log --load_run <run>
```

> 实战经验：Isaac Gym / 图形上下文 / 多 GPU 绑定经常不完全听 `CUDA_VISIBLE_DEVICES`。仓库旧 README 也提到过“明明设了设备，图形还是跑到 GPU0”的问题。遇到这种情况，**Docker 隔离每张 GPU** 往往比裸机硬怼更稳。

---

### 7.6 第六步：如何判断两个程序有没有配对成功

如果 trainer 和 collector 配对成功，你应该看到：

#### trainer 端

不再长期重复：

```text
RolloutDataset: 0 trajectories found. 0 timesteps in total.
RolloutDataset: trajectory not enough, need 1500 at least, waiting for 15 minutes...
```

而是逐渐看到 trajectory 数增长。

#### collector 端

会开始往 `data_dir` 里写目录，结构通常类似：

```text
<data_dir>/
└── <timestamp_run_name>/
    ├── metadata.json
    ├── trajectory_0/
    ├── trajectory_1/
    ├── trajectory_2/
    └── ...
```

你可以直接检查：

```bash
find <data_dir> -maxdepth 2 -type d | head -n 50
```

或者只看 trajectory 数量：

```bash
find <data_dir> -type d -name 'trajectory_*' | wc -l
```

---

### 7.7 如果一直提示 `0 trajectories found`，怎么排查

这是最常见的蒸馏卡住原因。

#### 情况 1：你只启动了 trainer，没有启动 collector

这是**最常见**的情况。
解决方法：按上一节再开一个终端启动 `collect.py`。

#### 情况 2：collector 的 `--load_run` 用错了

`collect.py` 的 `--load_run` 必须填：

- **当前这次 distill trainer 新生成的 run 名**

不能填：

- teacher 的 `field_go2/...`
- 上一次旧的 distill run
- 随便复制的历史 run

#### 情况 3：trainer 和 collector 看的不是同一个 `data_dir`

这是第二常见原因。

比如：

- trainer 正在等 `/path/A`
- collector 却往 `/path/B` 写

那 trainer 就会永远显示：

```text
0 trajectories found
```

所以请同时检查：

```bash
cd /path/to/parkour/legged_gym
cat logs/distill_go2/<当前run>/config.json | grep data_dir
```

以及 collector 启动时用到的配置是否一致。

#### 情况 4：`data_dir` 可写，但实际上没有生成 `trajectory_*`

这种情况要去 collector 端看是否已经报错、卡住或空跑。
只要目标目录里没有持续出现 `trajectory_*` 子目录，trainer 就不会继续往前走。

#### 情况 5：你在等 1500 条，但 collector 还没攒够

当前这套 Go2 distill 配置里：

```python
keep_latest_n_trajs = 1500
```

所以少于 1500 条时，trainer 会继续等待。
如果你只是想快速检查流程是否通，可以临时把这个阈值调低一些做 smoke test，确认 trainer / collector / data_dir 三者连通后，再改回大值正式训练。

---

### 7.8 第七步：如何判断 distill 是否“值得继续跑”

建议同时看这几件事，而不是只看 reward：

1. `logs/distill_go2/<run>/` 是否稳定生成 checkpoint；
2. `play.py` 可视化时动作是否平滑；
3. depth encoder 输入是否合理；
4. 实机用的相机外参是否和仿真配置一致；
5. `data_dir` 下面是否持续增长新的 `trajectory_*` 目录；
6. trainer 是否停止长期卡在 “trajectory not enough”。

**社区经验：**蒸馏阶段比 walking/oracle 更容易出现“看起来在训练，但实际没学对”的假象。
如果你发现 2～3 天后策略仍明显不对，优先排查：

- `teacher_ac_path` 是否正确；
- `data_dir` 是否可写且被 collector 真正在写；
- 相机位姿、depth range、crop / resized resolution 是否和实机一致；
- 是不是把一个旧 run 接着蒸馏到了不兼容的新配置上；
- 是否误把 trainer 的等待日志当成“训练已经在正常推进”。

---

## 8. Go1 / A1 路线说明

## 8.1 Go1：当前仓库里是可落地的

当前代码中 `go1_field` 与 `go1_distill` 是实际注册过的 task，相关配置在：

- `legged_gym/legged_gym/envs/go1/go1_field_config.py`
- `legged_gym/legged_gym/envs/go1/go1_field_distill_config.py`

你可以把 Go1 理解为：

- 一个更“老、更复杂”的 skill + distill 路线；
- 文档和配置里保留了更多实验历史痕迹；
- 对相机安装、遥控器逻辑、checkpoint 继承关系更敏感。

而且仓库里直接提供了：

- `go1_ckpts/*.zip`：示例模型
- `go1_ckpts/go1_camMount_30Down.step`：D435i 相机支架 3D 模型

如果你的目标是**先尽快实机跑起来**，Go1 反而可以先利用现成 checkpoint 跑部署验证。

## 8.2 A1：请把历史教程当“参考线索”，不是当前开箱即用路线

`legged_gym/README.md` 里仍然保留了 A1 skill policy / distillation 的说明，核心配置文件也还在：

- `legged_gym/legged_gym/envs/a1/a1_field_config.py`
- `legged_gym/legged_gym/envs/a1/a1_field_distill_config.py`

但**当前 task registry 并没有直接注册 `a1_field` / `a1_distill` / 各 skill task**。
所以如果你要走 A1 旧路线，通常需要：

1. 自己在 `envs/__init__.py` 里补注册；或
2. 参考 Go1/Go2 已注册任务做迁移。

如果只是阅读/迁移逻辑，A1 distill 配置里最值得看的是：

- `sub_policy_paths`：skill policy 路径列表
- `scan_dir` / `data_dir`：预训练 / DAgger 数据集目录
- `load_run`：恢复训练入口

---

## 9. 仿真里 play / 评估 / 导出视频

## 9.1 基本命令

```bash
cd /path/to/parkour/legged_gym
python legged_gym/scripts/play.py --task <task> --load_run <run_name>
```

例如：

```bash
python legged_gym/scripts/play.py --task go2_field --load_run Apr20_12-17-55_Go2_10skills_...
```

### `--load_run` 可以是什么

根据 `helpers.py` / `play.py` 的实现，它可以是：

- 相对 run 名（最常用）
- 绝对路径（只要该目录下有 `config.json` 和 `model_*.pt`）

## 9.2 常用参数

```bash
python legged_gym/scripts/play.py \
  --task go2_distill \
  --load_run <run> \
  --checkpoint 2000 \
  --load_cfg \
  --record
```

- `--checkpoint`：指定 `model_<n>.pt`
- `--load_cfg`：优先用该 run 保存下来的 `config.json` 重建环境
- `--record`：录帧，结束时会调用 `ffmpeg` 生成视频
- `--sample`：从策略分布采样动作，而不是只取均值
- `--no_throw`：更保守的初始状态，方便排查策略而不是一上来就“扔出去”

## 9.3 常用键盘交互（来自 `play.py`）

| 按键 | 作用 |
| --- | --- |
| `W/A/S/D` | 改变前后左右命令 |
| `F/G` | 左右转 |
| `↑/↓` | 加速 / 减速 |
| `P` | 手动 push robot |
| `R` | agent reset |
| `U` | full reset |
| `C` | 重采样 command |
| `[` `]` `-` `=` | 切换 terrain 位置 |
| `ESC` | 退出 |

## 9.4 一个非常重要的坑：蒸馏策略 play 前检查 `ckpt_manipulator`

仓库旧 README 已经专门提示过：

> 在仿真里回放 distilled policy 时，记得把 runner 相关配置中的 `ckpt_manipulator = None`。

对应位置通常在：

```text
legged_gym/legged_gym/envs/go2/go2_distill_config.py
```

如果你忘了这件事，常见结果是：

- 策略能加载，但表现很奇怪；
- 你会误以为模型训练坏了；
- 实际上是 checkpoint 装载方式还沿用了训练时的 manipulator。

---

## 10. Go2 实机部署

如果你最终只想把策略跑到 Go2 上，这一节最关键。

对应源码与文档：

- 文档：`onboard_codes/Deploy-Go2.md`
- 视觉编码：`onboard_codes/go2/go2_visual.py`
- 策略运行：`onboard_codes/go2/go2_run.py`
- 机器人接口：`onboard_codes/go2/unitree_ros2_real.py`

## 10.1 Go2 部署时，机器人上最少要准备哪些文件

原文档里写成了 `onboard_script/go2`，但当前仓库真实路径是：

```text
onboard_codes/go2/
```

**最省事的做法**是把 `onboard_codes/go2/` 里的“内容”拷到机器人项目根目录，而不是再套一层子目录。这样就可以直接执行原始命令：

```text
~/parkour/
├── rsl_rl/
├── your_go2_logdir/
├── go2_run.py
├── go2_visual.py
├── unitree_ros2_real.py
├── aarch64/crc_module.so
└── x86/crc_module.so
```

也就是说，你至少要准备：

1. `rsl_rl/`
2. 你的蒸馏模型目录（即一个完整 `logdir`，里面含 `config.json` + `model_*.pt`）
3. `onboard_codes/go2/` 下的脚本与二进制依赖

注意：`unitree_ros2_real.py` 会根据机器架构自动选择：

- `x86/crc_module.so`
- `aarch64/crc_module.so`

所以 Jetson 上必须保留 `aarch64` 版本。

## 10.2 机器人端依赖与安装顺序

从 Go2 部署代码的 import 看，至少需要这些东西：

- `rclpy`
- `unitree_go.msg`
- `std_msgs`
- `sensor_msgs`
- `pyrealsense2`
- `ros2_numpy`
- `torch`
- `rsl_rl`

推荐安装顺序：

### 1）先准备 Python 环境

```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-dev python3-venv
python3 -m venv ~/parkour_venv
source ~/parkour_venv/bin/activate
python -m pip install -U pip setuptools wheel
```

### 2）安装 Jetson 版 PyTorch

Jetson 上不要直接照抄 x86 的 PyTorch 安装命令。优先参考 NVIDIA 官方 Jetson 轮子帖子：
<https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048>

### 3）安装 `ros2_numpy`

原部署文档采用的是单独 colcon 工作区：

```bash
source ~/parkour_venv/bin/activate
pip install transformations pybase64
mkdir -p ~/ros2_numpy_ws/src
cd ~/ros2_numpy_ws/src
git clone https://github.com/nitesh-subedi/ros2_numpy.git
cd ..
colcon build
```

### 4）复制项目文件并安装 `rsl_rl`

```bash
cd ~/parkour
source ~/parkour_venv/bin/activate
pip install -e ./rsl_rl
```

## 10.3 Go2 部署前 checklist

在真正让机器人动起来之前，请逐项确认：

- [ ] 相机是 **Intel RealSense D435i**
- [ ] 相机安装位置与训练/蒸馏配置一致
- [ ] `logdir/config.json` 与 `model_*.pt` 完整
- [ ] 已关闭机器人内置运动服务（builtin sport service）
- [ ] 只使用你自己训练或可信来源、可校验哈希的 `config.json` / `model_*.pt`
- [ ] Go2 使用独立 ROS2/DDS 域与隔离网络，避免局域网内其他节点误发控制消息
- [ ] 机器人挂了安全绳 / 周围有缓冲空间，并准备独立于软件的人工断电/急停方案
- [ ] 先跑 dry-run，再放开实际电机

## 10.4 启动流程

原部署文档建议开两个终端：

- `T_visual`：跑视觉编码
- `T_run`：跑策略控制

### 终端 1：视觉编码

```bash
source /path/to/unitree_ros2/install/setup.bash
source ~/ros2_numpy_ws/install/setup.bash
source ~/parkour_venv/bin/activate
cd ~/parkour
python go2_visual.py --logdir /absolute/path/to/your_go2_logdir
```

这个脚本会：

- 从 D435i 取 depth 图；
- 做裁剪、滤波、resize；
- 发布 `/camera/forward_depth`；
- 提取 depth embedding 并发布 `/forward_depth_embedding`。

### 终端 2：策略控制

```bash
source /path/to/unitree_ros2/install/setup.bash
source ~/ros2_numpy_ws/install/setup.bash
source ~/parkour_venv/bin/activate
cd ~/parkour
python go2_run.py --logdir /absolute/path/to/your_go2_logdir
```

默认是 **dryrun 模式**，也就是：

- 会跑推理；
- 会发布 topic；
- **不会真的驱动电机**。

只有你显式加上：

```bash
source /path/to/unitree_ros2/install/setup.bash
source ~/ros2_numpy_ws/install/setup.bash
source ~/parkour_venv/bin/activate
cd ~/parkour
python go2_run.py --logdir /absolute/path/to/your_go2_logdir --nodryrun
```

它才会真正让机器人动。

> 强烈建议顺序是：先 `go2_visual.py`，再 `go2_run.py`，先 dry-run 看 topic / embedding / 模型加载是否正常，再考虑 `--nodryrun`。此外，`go2_run.py` 会用 `torch.load(...)` 直接加载 checkpoint，**不要在机器人上运行来源不明的 `.pt` 文件**。

## 10.5 Go2 遥控器逻辑（直接来自代码）

`go2_run.py` / `unitree_ros2_real.py` 里写死了一些逻辑：

- `L1`：从 stand policy 切换到 task policy
- `Y`：重置 policy
- `R2` 或 `L2`：紧急停止 / 关停

所以部署时建议先确认：

- 遥控器事件是否能正常收到；
- 先在 dry-run 下把控制状态机走通；
- 再放开真实电机。

---

## 11. Go1 实机部署

对应文件：

- 文档：`onboard_codes/Deploy-Go1.md`
- 视觉编码：`onboard_codes/go1/go1_visual_embedding.py`
- 策略运行：`onboard_codes/go1/a1_ros_run.py`
- 机器人接口：`onboard_codes/go1/a1_real.py`

## 11.1 Go1 需要准备什么

Go1 路线通常有两种用法：

1. **直接用仓库附带 ckpt 部署验证**；
2. 自己跑 `go1_field` / `go1_distill` 后，把新 `logdir` 拷到机器人上。

机器人端建议准备：

1. `rsl_rl/`
2. 一个完整的 Go1 模型目录（来自 `go1_ckpts/` 解压结果或你自己的 `distill_go1/<run>`）
3. `onboard_codes/go1/` 下的脚本内容
4. Go1 的 ROS1 工作空间

另外，仓库里还附带：

- `go1_ckpts/go1_camMount_30Down.step`
- `images/go1_camMount_30Down.png`

这两样就是相机支架相关资料。

## 11.2 Go1 机器人端依赖（从代码倒推）

- `rospy`
- `unitree_legged_msgs`
- `sensor_msgs`
- `geometry_msgs`
- `nav_msgs`
- `ros_numpy`
- `pyrealsense2`
- `torch`
- `rsl_rl`

一个常见安装顺序如下：

### 1）准备 Python 虚拟环境

```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-dev python3-venv
python3 -m venv ~/parkour_venv
source ~/parkour_venv/bin/activate
python -m pip install -U pip setuptools wheel
```

### 2）安装 Jetson 版 PyTorch

同样建议参考 NVIDIA 官方 Jetson PyTorch 帖子：
<https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048>

### 3）安装其余 Python 依赖并安装 `rsl_rl`

原部署文档给出的最小命令是：

```bash
source ~/parkour_venv/bin/activate
pip install numpy==1.16.4 numpy-ros
cd ~/parkour
pip install -e ./rsl_rl
```

## 11.3 标准启动顺序

### 终端 1：Go1 ROS

```bash
cd ~/parkour/unitree_ws
source devel/setup.bash
roslaunch unitree_legged_real robot.launch
```

默认不建议一上来就让电机真动；先确认 dryrun/调试链路正常。确认视觉、策略、遥控器链路都正常后，再切到真正驱动电机的命令：

```bash
cd ~/parkour/unitree_ws
source devel/setup.bash
roslaunch unitree_legged_real robot.launch dryrun:=False
```

### 终端 2：视觉 embedding

```bash
cd ~/parkour
source unitree_ws/devel/setup.bash
source ~/parkour_venv/bin/activate
python go1_visual_embedding.py --logdir /absolute/path/to/your_go1_logdir
```

如果加 `--enable_vis`，会把 depth 图像也发成 ROS topic，便于 rviz 检查输入是否正常。

### 终端 3：策略执行

```bash
cd ~/parkour
source unitree_ws/devel/setup.bash
source ~/parkour_venv/bin/activate
python a1_ros_run.py --mode upboard --logdir /absolute/path/to/your_go1_logdir
```

## 11.4 Go1 遥控器逻辑（代码中已写死）

- 站立完成后，按 `R1` 进入后续策略
- `R-Y` 前推：触发 parkour 模式
- `R2`：关闭脚本 / 紧急停止
- 如果使用 `--walkdir` 加载 walking policy，可以用摇杆控制线速度 / 角速度

---

## 12. 常见问题与社区经验

这一节不是“论文保证”，而是更接近你真的会踩到的坑。

### 12.1 Isaac Gym / PyTorch / CUDA 组合不稳

症状：

- Isaac Gym 示例跑不通
- `pip install -e` 成功，但训练一开就崩
- 图形窗口 / OpenGL / Vulkan / CUDA 交替报错

建议：

- 先确保 Isaac Gym 自带例子可跑；
- 用全新环境，不要把其他 RL 项目的旧 torch 混进来；
- 版本一旦验证通过，就锁住；
- 真要多 GPU 并行，Docker 往往比宿主机直接跑更稳。

### 12.2 `CUDA_VISIBLE_DEVICES` 设了也不听

仓库旧 README 已经点名过这个问题。经验上：

- 训练进程、collector、图形上下文可能并不会完全服从你想象中的 GPU 绑定；
- 最稳的是 **一个容器绑定一张 GPU**；
- 至少把 trainer 与 collectors 分开，避免互相抢图形上下文。

### 12.3 蒸馏数据目录太慢

`collect.py` / distill 阶段对磁盘吞吐很敏感。

建议：

- `pretrain_dataset.data_dir` / `scan_dir` 放 NVMe；
- 不要放机械盘；
- 不要边训练边移动 run 目录；
- 如果多机 collector 共享目录，优先保证延迟和带宽。

### 12.4 相机外参是 sim-to-real 的头号大坑之一

无论 Go1 还是 Go2：

- 相机高度、前后位置、俯仰角都直接影响 depth encoder 输入分布；
- 仓库配置里对这些量做了随机化，但随机化范围并不意味着“随便装都行”；
- 真实机器人上最好先做静态采图，对照仿真输入尺寸、crop、depth range 检查。

### 12.5 Play 出来的蒸馏策略不对，先别急着重训

优先检查：

1. `--load_cfg` 是否加了；
2. `load_run` / `checkpoint` 是否正确；
3. `ckpt_manipulator` 是否已经设成 `None`；
4. 当前环境配置是否被你改过但没同步到旧 run。

### 12.6 实机部署第一原则：先 dry-run，再上电机

这个仓库的 Go2 部署代码默认就帮你做了这件事：

- `go2_run.py` 默认 dryrun；
- 只有加 `--nodryrun` 才真正发控制。

Go1 也建议同样思路：

- 先确认 ROS、相机、embedding、模型加载、topic、遥控器都正常；
- 不要在机器人上加载来源不明的 checkpoint；
- 再放开实际运动。

---

## 13. 参考资料

下面这些资料对安装和部署很有帮助：

- 本项目主页：<https://robot-parkour.github.io/>
- NVIDIA Isaac Gym：<https://developer.nvidia.com/isaac-gym>
- 上游 legged_gym：<https://github.com/leggedrobotics/legged_gym>
- NVIDIA Jetson PyTorch 轮子与说明：<https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048>
- Intel RealSense Linux 安装文档：<https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md>
- Unitree SDK2（Go2 官方代码入口之一）：<https://github.com/unitreerobotics/unitree_sdk2>
- Go2 站立示例（用于理解关闭内置运动服务后如何接管低层控制）：<https://github.com/unitreerobotics/unitree_sdk2/blob/main/example/low_level/stand_example_go2.cpp>

> 说明：上面这些外部链接主要用于帮助你把本仓库跑起来；真正训练时，仍然请以本仓库内的配置文件和脚本为准。

---

## 14. Citation

如果这个项目对你的研究有帮助，欢迎引用：

```bibtex
@inproceedings{
    zhuang2023robot,
    title={Robot Parkour Learning},
    author={Ziwen Zhuang and Zipeng Fu and Jianren Wang and Christopher G Atkeson and S{\"o}ren Schwertfeger and Chelsea Finn and Hang Zhao},
    booktitle={Conference on Robot Learning {CoRL}},
    year={2023}
}
```
