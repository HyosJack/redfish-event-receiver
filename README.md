# Redfish 事件接收服务搭建指南

## Python Flask 事件接收服务

测试控制台 `/home/zyd/` 目录下应包含以下文件：

```text
/home/zyd/
├── event_listener.py    # 事件接收服务脚本
├── cert.pem             # 自签名证书
├── server.key           # 证书私钥
└── logs/                # 日志目录（脚本自动创建）
```

### 1 安装 Python 环境

测试控制台为 BigCloud Enterprise Linux 21.10U4，通常已预装 Python 3。执行以下命令确认：

```bash
python3 --version
```

预期输出：`Python 3.x.x`

如未安装，执行：

```bash
sudo dnf install -y python3 python3-pip
```

### 2 安装 Flask 和 OpenSSL 依赖

```bash
pip3 install flask
sudo dnf install -y openssl
```

### 3 生成自签名 SSL 证书

BMC 要求事件接收地址为合法的 HTTPS 地址。在测试控制台上生成自签名证书：

```bash
mkdir -p ~/redfish-event-listener/certs
cd ~/redfish-event-listener/certs

openssl req -x509 -newkey rsa:2048 \
  -keyout server.key \
  -out cert.pem \
  -days 365 \
  -nodes \
  -subj "/C=CN/ST=Guangdong/L=Shenzhen/O=Test/CN=192.168.2.100"
```

其中 `CN` 应设置为测试控制台的 IP 地址。假设测试控制台 IP 为 `192.168.2.100`，请根据实际情况替换。

### 4 编写事件接收服务脚本

创建 `vi event_listener.py`：

```python
#!/usr/bin/env python3
"""
Redfish 事件接收服务
- 监听 HTTPS 端口，接收 BMC 推送的 Redfish 事件
- 将事件写入 logs/events.log，并打印到控制台
- 自动解析测试用例要求的 16 个关键字段
"""

import os
import ssl
import json
import datetime
from flask import Flask, request

# ============ 基础路径（基于脚本所在目录） ============
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
CERT_FILE = os.path.join(BASE_DIR, "cert.pem")
KEY_FILE = os.path.join(BASE_DIR, "server.key")
LOG_DIR = os.path.join(BASE_DIR, "logs")
LOG_FILE = os.path.join(LOG_DIR, "events.log")

os.makedirs(LOG_DIR, exist_ok=True)

app = Flask(__name__)


def log_event(event_data: dict):
    """将事件写入日志文件并打印到控制台"""
    timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    separator = "=" * 80

    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(f"\n{separator}\n")
        f.write(f"[接收时间] {timestamp}\n")
        f.write(json.dumps(event_data, indent=2, ensure_ascii=False))
        f.write(f"\n{separator}\n")

    print(f"\n{separator}")
    print(f"[接收时间] {timestamp}")
    print(json.dumps(event_data, indent=2, ensure_ascii=False))
    print(separator)


def extract_event_fields(event_data: dict):
    """提取并展示测试用例要求的 16 个关键字段"""
    print("\n--- 关键字段验证 ---")

    events = event_data.get("Events", [])
    if not events:
        print("[警告] 事件体中没有 Events 数组")
        return

    for idx, event in enumerate(events):
        print(f"\n[事件 #{idx + 1}]")
        print(f"  EventType          : {event.get('EventType', 'N/A')}")
        print(f"  EventId            : {event.get('EventId', 'N/A')}")
        print(f"  EventTimestamp     : {event.get('EventTimestamp', 'N/A')}")
        print(f"  Severity           : {event.get('Severity', 'N/A')}")
        print(f"  Message            : {event.get('Message', 'N/A')}")

        oem = event.get("Oem", {}).get("Public", {})
        print(f"  Oem.Public.alarmStatus        : {oem.get('alarmStatus', 'N/A')}")
        print(f"  Oem.Public.specificProblemID  : {oem.get('specificProblemID', 'N/A')}")
        print(f"  Oem.Public.specificProblem    : {oem.get('specificProblem', 'N/A')}")
        print(f"  Oem.Public.neUID              : {oem.get('neUID', 'N/A')}")
        print(f"  Oem.Public.neName             : {oem.get('neName', 'N/A')}")
        print(f"  Oem.Public.neType             : {oem.get('neType', 'N/A')}")
        print(f"  Oem.Public.objectUID          : {oem.get('objectUID', 'N/A')}")
        print(f"  Oem.Public.objectName         : {oem.get('objectName', 'N/A')}")
        print(f"  Oem.Public.objectType         : {oem.get('objectType', 'N/A')}")
        print(f"  Oem.Public.locationInfo       : {oem.get('locationInfo', 'N/A')}")
        print(f"  Oem.Public.Addinfo            : {oem.get('Addinfo', 'N/A')}")


@app.route("/event-receiver", methods=["POST"])
def receive_event():
    """接收 BMC 推送的 Redfish 事件"""
    try:
        event_data = request.get_json(force=True)
        if event_data is None:
            event_data = {}
        log_event(event_data)
        extract_event_fields(event_data)
        return "", 204
    except Exception as e:
        print(f"[错误] 解析事件失败: {e}")
        return "", 400


def main():
    # 检查证书文件是否存在
    if not os.path.exists(CERT_FILE):
        print(f"[错误] 找不到证书文件: {CERT_FILE}")
        print("请确保证书 cert.pem 与 event_listener.py 在同一目录下。")
        return
    if not os.path.exists(KEY_FILE):
        print(f"[错误] 找不到私钥文件: {KEY_FILE}")
        print("请确保私钥 server.key 与 event_listener.py 在同一目录下。")
        return

    # 配置 SSL
    context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    context.load_cert_chain(certfile=CERT_FILE, keyfile=KEY_FILE)

    print("=" * 60)
    print("Redfish 事件接收服务已启动")
    print(f"监听地址 : https://0.0.0.0:8443/event-receiver")
    print(f"证书文件 : {CERT_FILE}")
    print(f"私钥文件 : {KEY_FILE}")
    print(f"日志文件 : {LOG_FILE}")
    print("=" * 60)

    app.run(
        host="0.0.0.0",
        port=8443,
        ssl_context=context,
        debug=False,
        threaded=True
    )


if __name__ == "__main__":
    main()
```

### A.5 启动事件接收服务

```bash
cd ~/redfish-event-listener
python3 event_listener.py
```

服务启动后输出：

```text
Redfish 事件接收服务已启动
监听地址: https://0.0.0.0:8443/event-receiver
日志文件: /root/redfish-event-listener/logs/events.log
```

![事件接收服务启动及本地验证的终端截图](assets/redfish-event-listener-demo.png)

### 6 开放防火墙端口

```bash
sudo firewall-cmd --add-port=8443/tcp --permanent
sudo firewall-cmd --reload
```

### 7 本地验证服务连通性

在测试控制台上另开终端，使用 `curl` 测试：

```bash
curl -k -X POST https://127.0.0.1:8443/event-receiver \
  -H "Content-Type: application/json" \
  -d '{"Events":[{"EventType":"Alert","Message":"test"}]}'
```

预期在事件接收服务的终端看到测试事件输出，返回 `HTTP 204`。

**关键提醒：**订阅时的 `Destination` 必须填测试控制台真实可达的 HTTPS 地址，例如 `https://192.168.2.100:8443/event-receiver`（IP 与端口需和本服务一致，且证书 CN 对应）。BMC 主动连接该地址推送事件，防火墙须放行对应端口。
