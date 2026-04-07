# GWN Manager — Налаштування VPN-тунелів

GWN Manager дозволяє централізовано керувати VPN-тунелями на всіх
Grandstream GWN-маршрутизаторах з одного веб-інтерфейсу.

## 1. Підключення всіх маршрутизаторів до GWN Manager

1. Увійти в GWN Manager (http://GWN_MANAGER_SERVER_IP або https)
2. **Devices → Add Device**
3. Ввести MAC-адресу кожного маршрутизатора
4. На маршрутизаторі: **System → GWN Manager** → вказати IP сервера
5. Підтвердити провізіонування

## 2. Налаштування Site-to-Site IPsec через GWN Manager

### Шлях: Networks → VPN → IPsec → + Add

| Поле                  | HQ→Branch1              | HQ→Branch2              |
|-----------------------|-------------------------|-------------------------|
| Name                  | HQ_to_Branch1           | HQ_to_Branch2           |
| Local Device          | HQ router               | HQ router               |
| Remote Gateway        | BRANCH1_WAN_IP          | BRANCH2_WAN_IP          |
| Local Subnet          | 192.168.1.0/24          | 192.168.1.0/24          |
| Remote Subnet         | 192.168.2.0/24          | 192.168.3.0/24          |
| IKE Version           | IKEv2                   | IKEv2                   |
| Auth Method           | Pre-Shared Key          | Pre-Shared Key          |
| PSK                   | (унікальний ключ)       | (унікальний ключ)       |
| Encryption            | AES-256                 | AES-256                 |
| Hash                  | SHA-256                 | SHA-256                 |
| DH Group              | 14 (2048-bit)           | 14 (2048-bit)           |
| DPD                   | Enabled, 30s interval   | Enabled, 30s interval   |

Повторити для **Branch1→Branch2** (прямий тунель між філіалами).

## 3. Налаштування WireGuard Remote Access через GWN Manager

### Шлях: Networks → VPN → WireGuard → + Add Server

| Поле            | Значення                          |
|-----------------|-----------------------------------|
| Device          | HQ router                         |
| Interface name  | wg0                               |
| Listen Port     | 51820                             |
| VPN IP          | 10.10.0.1/24                      |
| DNS             | 192.168.1.1                       |

### Додавання клієнтів: + Add Peer

| Поле       | Значення                                                      |
|------------|---------------------------------------------------------------|
| Name       | User_Name                                                     |
| Public Key | (з клієнтського пристрою)                                     |
| Allowed IP | 10.10.0.101/32 (унікальний для кожного клієнта)               |

### Генерація QR-коду для мобільного клієнта
GWN Manager може генерувати QR-код конфігурації:
**VPN → WireGuard → Peers → Generate QR / Export Config**

## 4. Перевірка стану тунелів

### У GWN Manager:
- **Networks → VPN → Status** — стан кожного тунелю (UP/DOWN)
- **Monitoring → Devices** — трафік через тунелі

### На маршрутизаторі через SSH (якщо доступно):
```bash
# IPsec стан
ipsec status

# WireGuard стан
wg show

# Перевірка маршрутів
ip route show table main | grep -E "192.168|10.10"

# Ping до віддаленої LAN
ping -c 4 192.168.2.1   # шлюз Branch-1
ping -c 4 192.168.3.1   # шлюз Branch-2
```

## 5. Firewall правила (необхідні на всіх маршрутизаторах)

### Для IPsec:
- UDP 500 (IKE) — дозволити IN/OUT
- UDP 4500 (NAT-T) — дозволити IN/OUT
- ESP протокол (50) — дозволити IN/OUT

### Для WireGuard:
- UDP 51820 — дозволити IN на HQ WAN інтерфейсі

### Для міжсайтового трафіку:
- Між підмережами 192.168.1.0/24 ↔ 192.168.2.0/24 ↔ 192.168.3.0/24 — дозволити
- VPN-клієнти 10.10.0.0/24 → всі LAN — дозволити

## 6. Порядок розгортання

1. **Налаштувати HQ** — додати обидва IPsec-тунелі (до Branch-1 і Branch-2)
2. **Налаштувати Branch-1** — додати тунелі до HQ і до Branch-2
3. **Налаштувати Branch-2** — додати тунелі до HQ і до Branch-1
4. **Перевірити ping** між усіма LAN
5. **Налаштувати WireGuard** на HQ для remote users
6. **Розповсюдити клієнтські конфіги** (QR або .conf файл)
7. **Тест remote access** — перевірити доступ до всіх трьох LAN з клієнта
