# IoT

物联网入门练习：一个基于 MQTT 的智能夜灯（参考 Microsoft [IoT for Beginners](https://github.com/microsoft/IoT-For-Beginners) 课程）。

用 [CounterFit](https://github.com/CounterFit-IoT/CounterFit) 模拟光照传感器和 LED，设备端把光照数据发到公共 MQTT broker（`test.mosquitto.org`），服务端根据光照强度下发开关灯指令。

| 文件 | 作用 |
|---|---|
| `mqtt.py` | 本地直连版：读取光照，低于阈值就开灯 |
| `client.py` | 设备端：上报遥测数据，订阅服务端指令 |
| `server.py` | 服务端：订阅遥测数据，下发开关灯指令 |

## 运行

```bash
pip install counterfit-connection counterfit-shims-grove paho-mqtt
counterfit            # 启动模拟器，添加光照传感器（引脚 0）和 LED（引脚 5）
python server.py
python client.py
```
