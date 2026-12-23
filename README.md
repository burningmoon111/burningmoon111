![burningmoon111 · Robotics, control and perception](assets/robotics.png)

机器人专业本科生，关注移动机器人如何感知环境、规划路线，并在传感器失效时做出可靠的控制决策。

[机器人实验室](https://github.com/burningmoon111/robotics-lab) · [Kaggle 实验笔记](https://www.kaggle.com/burnmoon/code) · [全部仓库](https://github.com/burningmoon111?tab=repositories)

## 路径规划实验 · 为什么越朝终点走，越容易卡住？

在交错挡板地图上，RRT 需要先绕开墙壁。把直接采样终点的概率从 10% 提到 60%，400 次尝试内找到路线的次数从 **23/30 降到 0/30**。维持 60% 的概率，把预算增加到 1,200 次，30 组随机种子又都找到了路线。

[![同一张地图上，不同目标采样概率下的 RRT 搜索过程](https://raw.githubusercontent.com/burningmoon111/robotics-lab/main/assets/goal-bias.gif)](https://github.com/burningmoon111/robotics-lab)

动画展示种子 0 的搜索过程，各面板按自身进度播放。下方数字汇总了 30 次实验。

[查看 Python 规划器](https://github.com/burningmoon111/robotics-lab/blob/main/lab/planners.py) · [在线调整参数](https://www.kaggle.com/code/burnmoon/path-planning-a-star-dijkstra-and-rrt) · [查看逐次结果](https://github.com/burningmoon111/robotics-lab/blob/main/results/goal_bias.csv)

## 从仿真到硬件

| 项目 | 主要内容 | 技术 |
|---|---|---|
| [MSP432 循迹小车](https://github.com/burningmoon111/msp432-line-following-robot) | 读取循迹传感器，用 PID 调整电机转速 | C · PWM · PID |
| [ZZPET-BOT 陪伴机器人](https://github.com/burningmoon111/zzpet-ai-companion-robot) | 双控制器原型，分担运动控制、传感器采集与无线通信 | STM32F103 · ESP32-S3 |
| [沿墙导航](https://www.kaggle.com/code/burnmoon/robot-wall-following-24-readings-or-two-distances) | 复现测距故障，比较空房间与立柱场景中的碰撞情况 | Python · scikit-learn |
| [交通标志识别](https://www.kaggle.com/code/burnmoon/gtsrb-when-50-looks-like-30) | 检验降采样和模糊对八类限速牌识别的影响 | GTSRB · SVM |
| [控制系统课程实验](https://github.com/burningmoon111/matlab-control-systems-coursework) | 从根轨迹分析到状态空间建模与反馈控制 | MATLAB |

## 公开贡献

**49 次公开仓库提交** · GitHub 近一年贡献快照（2026 年 12 月 23 日） · [查看最新贡献日历](https://github.com/burningmoon111#year-list-container)

Robotics Lab 的代码和实验说明使用 OpenAI Codex 辅助制作，仿真结果与实物项目分别展示。
