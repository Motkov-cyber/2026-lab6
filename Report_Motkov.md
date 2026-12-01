# Отчет по лабораторной работе №6
**Тема:** Исследование топологии сети с помощью протоколов CDP и LLDP  
**Выполнили:** Мотков М.Ю., Айдинян Г.Э., Макаров Е.А., группа И439

## Карта сети

| Устройство | Интерфейс | IP-адрес | Маска подсети | Подключенный сосед и интерфейс |
| :--- | :--- | :--- | :--- | :--- |
| Edge | Gi0/0 | 209.165.200.2 | /30 | ISP - Gi0/1 |
| | Gi0/1 | 192.168.3.1 | /24 | Admin PC - Fa0 |
| RBO-Edge | Gi0/0 | 192.168.3.1 | /30 | RBO-Firewall - Gi0/1 |
| | Gi0/1 | 209.165.200.10 | /30 | ISP - Gi0/0 |
| RBO-Firewall | Gi0/0 | 192.168.4.1 | /24 | sw-rbo-1 - Gi0/1 |
| | Gi0/1 | 192.168.3.2 | /30 | RBO-Edge - Gi0/0 |
| sw-rbo-1 | Vlan1 | 192.168.4.254 | /24 | — (SVI управления) |
| | Gi0/1 | — | — | RBO-Firewall - Gi0/0 |
| | Fa0/1 | — | — | sw-rbo-2 - Fa0/1 |
| | Fa0/2 | — | — | sw-rbo-3 - Fa0/1 |
| sw-rbo-2 | Vlan1 | 192.168.4.253 | /24 | — (SVI управления) |
| | Fa0/1 | — | — | sw-rbo-1 - Fa0/1 |
| | Fa0/2 | — | — | sw-rbo-3 - Fa0/2 |
| sw-rbo-3 | Vlan1 | 192.168.4.252 | /24 | — (SVI управления) |
| | Fa0/1 | — | — | sw-rbo-1 - Fa0/2 |
| | Fa0/2 | — | — | sw-rbo-2 - Fa0/2 |

## Ответы на вопросы

1. Собрать информацию о соседних устройствах не удалось, так как протокол CDP не вернул данных (отключен), а LLDP выключен на устройстве (`% LLDP is not enabled`).
```text
RBO-Edge#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
RBO-Edge#show lldp neighbors
% LLDP is not enabled
```

2. Да, после включения протокола LLDP обнаружены два соседних устройства:
- **ISP** (тип устройства — маршрутизатор, Capability `R`): подключен к локальному интерфейсу `Gi0/1` через свой интерфейс `Gi0/0`. Находится во **внешней сети** (`209.165.200.8/30`).
- **RBO-Firewall** (тип устройства — маршрутизатор / межсетевой экран, Capability `R`): подключен к локальному интерфейсу `Gi0/0` через свой интерфейс `Gi0/1`. Находится во **внутренней сети** удаленного офиса (`192.168.3.0/30`).
```text
RBO-Edge#show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
Device ID           Local Intf     Hold-time  Capability      Port ID
ISP                 Gig0/1         120        R               Gig0/0
RBO-Firewall        Gig0/0         120        R               Gig0/1

Total entries displayed: 2
```

3. В локальной подсети `192.168.4.0/24` (интерфейс `GigabitEthernet0/0`) обнаружены 3 активных IP-адреса соседних устройств:
- `192.168.4.252`
- `192.168.4.253`
- `192.168.4.254`
```text
RBO-Firewall#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.3.1             2   0009.7CB5.B201  ARPA   GigabitEthernet0/1
Internet  192.168.3.2             -   0001.96A3.2B02  ARPA   GigabitEthernet0/1
Internet  192.168.4.1             -   0001.96A3.2B01  ARPA   GigabitEthernet0/0
Internet  192.168.4.252           0   000D.BD0B.DAAD  ARPA   GigabitEthernet0/0
Internet  192.168.4.253           0   0090.2125.BDBC  ARPA   GigabitEthernet0/0
Internet  192.168.4.254           0   000C.CF38.01C9  ARPA   GigabitEthernet0/0
```

4. Да, по протоколу CDP обнаружен коммутатор **`sw-rbo-1`** (платформа `Cisco 2960`, Capability `S`). Он подключен к интерфейсу `GigabitEthernet0/0` маршрутизатора `RBO-Firewall` через свой порт `GigabitEthernet0/1`. Его IP-адрес управления — **`192.168.4.254`**, что полностью совпадает с одним из адресов, найденных ранее в ARP-таблице.
```text
RBO-Firewall#show cdp neighbors detail
-------------------------
Device ID: sw-rbo-1
Entry address(es): 
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: GigabitEthernet0/0, Port ID (outgoing port): GigabitEthernet0/1
```
