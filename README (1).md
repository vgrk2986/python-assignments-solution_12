# DHCP Analyzer

Скрипт для анализа DHCP пакетов из .pcapng файлов в Google Colab. Извлекает типы сообщений (Discover, Offer, Request, ACK) и MAC-адреса клиентов.

## Использование:
```python
!apt-get install -y wireshark tshark && pip install pyshark
from google.colab import files
uploaded = files.upload()

import pyshark
cap = pyshark.FileCapture(list(uploaded.keys())[0])
for p in cap:
    if hasattr(p, 'dhcp'):
        print(p.sniff_time, getattr(p.dhcp, 'option_dhcp_message_type', '?'), getattr(p.dhcp, 'chaddr', '?'))
cap.close()
```