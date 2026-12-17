# 你好，我是 LiuKe23

我关注飞机装配中的三个问题。工艺数据怎样关联？装配顺序怎样确定？机器人执行轨迹时，怎样衡量偏差？

这里按这三个问题整理了我的项目。每个项目都可以先看结果，再读实现。

## 飞机装配与机器人

| 研究问题 | 项目与方法 | 直接看结果 |
| --- | --- | --- |
| 如何从装配任务追溯到设备和孔位？ | [装配数据管理](https://github.com/LiuKe23/aircraft-assembly-data-management) · Neo4j 关联实体，MySQL 查询明细 | [联合查询报告](https://github.com/LiuKe23/aircraft-assembly-data-management/blob/main/neo4j_mysql_joint_report.md) |
| 满足工艺约束的序列中，哪种方案更好？ | [前缘舱装配规划](https://github.com/LiuKe23/knowledge-improve) · 从知识图谱生成候选序列，比较多种优化算法 | [算法对比表](https://github.com/LiuKe23/knowledge-improve/blob/master/front_cabin_planning_results/algorithm_summary.csv) |
| 机械臂实际走过的路径与目标相差多少？ | [ABB IRB120 轨迹跟踪](https://github.com/LiuKe23/ABB-Robotic-Arm-Trajectory-Tracking) · C++ 与 RAPID 通过 Socket 交换目标点和反馈 | [跟踪指标](https://github.com/LiuKe23/ABB-Robotic-Arm-Trajectory-Tracking/blob/master/logs/current_result_metrics_cn.csv) |

### RobotStudio 仿真中的轨迹跟踪

![IRB120 轨迹与误差分析](https://raw.githubusercontent.com/LiuKe23/ABB-Robotic-Arm-Trajectory-Tracking/master/logs/current_result_analysis_cn.svg)

## 材料与试验数据

[复合材料高低温性能数据库](https://github.com/LiuKe23/composite-db)把材料牌号、制备工艺、试验工况和附件关联起来。可以从一个牌号出发，比较不同温度下的性能，再回查对应的试验记录。项目包含 Flask 与 MySQL 实现、Excel 导入导出和备份恢复说明。
