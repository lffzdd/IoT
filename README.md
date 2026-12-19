# IoT

跟着微软的 [IoT for Beginners](https://github.com/microsoft/IoT-For-Beginners) 做的一个夜灯：房间暗了就开灯。

传感器和 LED 都是用 [CounterFit](https://github.com/CounterFit-IoT/CounterFit) 模拟的。`client.py` 是设备端，把光照读数发到公共 broker `test.mosquitto.org`；`server.py` 收到读数后决定开关灯，再把指令发回去。`mqtt.py` 是最早不走服务端、直接在本地判断的版本。

```bash
pip install counterfit-connection counterfit-shims-grove paho-mqtt
counterfit            # 在模拟器里加光照传感器（引脚 0）和 LED（引脚 5）
python server.py
python client.py
```
