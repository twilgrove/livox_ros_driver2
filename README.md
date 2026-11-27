# livox_ros_driver2

Livox 激光雷达的 ROS 2 驱动，基于 [Livox-SDK/livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2) 精简：只保留 ROS 2（humble / jazzy），去掉 ROS 1、PCL 和 rviz，可以直接用 colcon 编译。

## 依赖

[Livox-SDK2](https://github.com/Livox-SDK/Livox-SDK2)，安装到 `/usr/local`（`liblivox_lidar_sdk_shared.so` 和头文件）。

## 编译

```bash
colcon build --packages-select livox_ros_driver2
```

## 启动

```bash
ros2 launch livox_ros_driver2 msg_MID360s_launch.py
```

| launch | 雷达 | 配置 |
|---|---|---|
| `msg_MID360s_launch.py` | Mid-360S | `config/MID360s_config.json` |
| `msg_MID360_launch.py` | Mid-360 | `config/MID360_config.json` |
| `msg_MID360l_launch.py` | Mid-360L | `config/MID360l_config.json` |
| `msg_HAP_launch.py` | HAP | `config/HAP_config.json` |
| `msg_AVIA2_launch.py` | Avia2 | `config/AVIA2_config.json` |

launch 里的参数：

| 参数 | 说明 |
|---|---|
| `xfer_format` | `0` PointCloud2（PointXYZRTLT），`1` Livox CustomMsg |
| `multi_topic` | `0` 所有雷达同一个话题，`1` 每个雷达一个话题 |
| `publish_freq` | 点云发布频率，0.5 ~ 100 Hz |
| `frame_id` | 点云的坐标系 |
| `user_config_path` | 雷达配置文件（IP、端口、外参等） |

话题：点云 `/livox/lidar`，IMU `/livox/imu`；`multi_topic=1` 时为 `/livox/lidar_<ip>`、`/livox/imu_<ip>`。

配置文件各字段的含义见 Livox-SDK2 的 [配置说明](https://github.com/Livox-SDK/Livox-SDK2/wiki/hap-config-file-description)。
