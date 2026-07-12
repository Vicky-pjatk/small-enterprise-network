#  Small Enterprise Network

Projekt sieci małego przedsiębiorstwa wykonany w środowisku Cisco Packet Tracer. Celem projektu było zaprojektowanie i skonfigurowanie logicznie podzielonej sieci z wykorzystaniem technologii VLAN, trunkingu oraz routingu między sieciami VLAN.

##  Założenia projektu

Sieć została podzielona na trzy niezależne działy firmy:

| Dział | VLAN | Sieć | Brama |
|-------|------|------|-------|
| Administracja | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Sprzedaż | 30 | 192.168.30.0/24 | 192.168.30.1 |

Każdy dział posiada własną podsieć oraz możliwość komunikacji z pozostałymi działami za pomocą routingu między VLAN-ami.

---

##  Wykorzystane technologie

- Cisco Packet Tracer
- Cisco IOS
- VLAN
- IEEE 802.1Q Trunking
- Inter-VLAN Routing (Router-on-a-Stick)
- DHCP
- TCP/IP

---

##  Topologia sieci

Projekt zawiera:

- 1 router Cisco 2911
- 1 przełącznik Cisco Catalyst 2960
- 6 stacji roboczych
- 3 logicznie wydzielone sieci VLAN

---

## ⚙️ Konfiguracja VLAN

### VLAN 10 — Administracja

```text
Sieć: 192.168.10.0/24
Brama: 192.168.10.1
```

### VLAN 20 — IT

```text
Sieć: 192.168.20.0/24
Brama: 192.168.20.1
```

### VLAN 30 — Sprzedaż

```text
Sieć: 192.168.30.0/24
Brama: 192.168.30.1
```

---

##  Routing między VLAN

Komunikacja pomiędzy sieciami została zrealizowana z wykorzystaniem metody:

```text
Router-on-a-Stick
```

Router wykorzystuje podinterfejsy:

```text
GigabitEthernet0/0.10
GigabitEthernet0/0.20
GigabitEthernet0/0.30
```

oraz trunk 802.1Q pomiędzy routerem i przełącznikiem.

---

## DHCP

Adresacja IP dla wszystkich VLAN-ów przydzielana jest dynamicznie przez serwer DHCP skonfigurowany na routerze Cisco.

Przykładowe adresy:

| VLAN | Zakres DHCP |
|------|------------|
| 10 | 192.168.10.21 - 192.168.10.254 |
| 20 | 192.168.20.21 - 192.168.20.254 |
| 30 | 192.168.30.21 - 192.168.30.254 |

---

##  Funkcjonalności projektu

- konfiguracja VLAN
- konfiguracja trunku 802.1Q
- routing między VLAN-ami
- dynamiczna adresacja DHCP
- segmentacja sieci
- komunikacja między działami przedsiębiorstwa

---

##  Screenshots

### Topologia sieci

![Topology](screenshots/topology.png)

### Konfiguracja VLAN

![VLANs](screenshots/vlans.png)

### Trunk 802.1Q

![Trunk](screenshots/trunk.png)

### Routing między VLAN

![Routing](screenshots/routing.png)

### Test komunikacji

![Ping](screenshots/ping-test.png)

---

##  Struktura projektu

```text
small-enterprise-network/
│
├── screenshots/
│   ├── topology.png
│   ├── vlans.png
│   ├── trunk.png
│   ├── routing.png
│   └── ping-test.png
│
├── small-enterprise-network.pkt
│
└── README.md
```

---

##  Autor

**Viktoriia Melnychuk**
