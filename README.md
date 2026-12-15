[下载六个归档包和校验清单](https://github.com/Krist21a/scene1-dp3-backup/releases/tag/archive-20261215)

# Scene1 DP3 核心归档 · 2026-12-15

下载本页的自定义附件。GitHub 自动生成的 Source code 只对应仓库目录，不包含这些归档。

| 文件 | 保留范围 |
| --- | --- |
| scene1-core.zip | software 全部源码快照与训练工具、checkpoints 模型及 PPO 权重、specs、progress.json、项目日志与原汇报资料 |
| scene1-training.zip | converted 下的全部转换数据，含入选的 6 条示范、43,011 个控制步。按 progress.json 中的 imitation_split 选择训练和验证集 |
| scene1-policies.zip | 历次策略目录及配置，包含 run_scene1.py、启动脚本与管线参数 |
| scene1-evidence.zip | 回合审核、校准与入箱证据、评估及编排代码、运行清单 |
| scene1-rgbd.zip | 头部相机左右对照短片、5 组彩色及原始 16 位深度图 |
| scene1-final-report.zip | 六阶段汇报、第三人称演示和答辩资料 |
| SHA256SUMS.txt | 上述六个压缩包的 SHA-256 |

## 恢复步骤

在空目录中运行 `gh release download archive-20261215 -R Krist21a/scene1-dp3-backup`。使用 `sha256sum -c SHA256SUMS.txt` 或 PowerShell 的 Get-FileHash 校验下载。将 core、training、policies 和 evidence 解压到同一父目录，自动合并为 scene1-dp3。各包根目录另附逐文件清单。两个汇报素材包独立解压。

按实验种子和 progress.json 的哈希关联策略与模型。此次保留实验产物，未打包 ROS/MuJoCo 系统环境或外部依赖。若原配置使用 /mnt/scene1-dp3，需挂载或调整路径。

按结题范围排除原始传感器 bag、逐帧调试轨迹、批量仿真录屏、缓存、临时锁与冗余运行日志等。不能从此归档完整重建所有相机流，也不能重新执行原始 bag 转换。原始视频中选出的汇报素材另见两个独立资料包。
