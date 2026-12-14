<!--
Бланк звіту до лабораторної роботи «Мережевий рівень».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 4. Мережевий рівень

| Поле | Значення |
|---|---|
| ПІБ | Примаченко Ксенія Анатоліївна |
| Група | КБЗІ-2.02 |
| Ідентифікатор | cs-202-20 |
| Дата виконання | |
| Середовище | GitHub Codespaces |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| `srv` | `203.0.113.44` |
| `vpn` | `192.168.102.109` |
| Корпоративна мережа | `172.26.0.0/16` |
| `intra` | `172.26.227.59` |
| Службова адреса стенда | `192.168.102.126` |
| T1 … T6 | T1 `203.0.113.5`, T2 `203.0.113.226`, T3 `203.0.113.240`, T4 `203.0.113.127`, T5 `192.0.2.204`, T6 `203.0.113.161` |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. Власна адреса і таблиця маршрутів

Вивід кроків 1.1, 1.3 і 1.4:

```text
root@pc:/lab/work# ip -br -4 addr
ip route
lo               UNKNOWN        127.0.0.1/8 
eth0@if13        UP             192.168.102.47/25 
default via 192.168.102.1 dev eth0 
192.168.102.0/25 dev eth0 proto kernel scope link src 192.168.102.47 
root@pc:/lab/work# ip route get $VPN
ip route get $SRV
ip route get $INTRA
ping -c 2 $VPN
ping -c 2 $SRV
192.168.102.109 dev eth0 src 192.168.102.47 uid 0 
    cache 
203.0.113.44 via 192.168.102.1 dev eth0 src 192.168.102.47 uid 0 
    cache 
172.26.227.59 via 192.168.102.1 dev eth0 src 192.168.102.47 uid 0 
    cache 
PING 192.168.102.109 (192.168.102.109) 56(84) bytes of data.
64 bytes from 192.168.102.109: icmp_seq=1 ttl=64 time=0.093 ms
64 bytes from 192.168.102.109: icmp_seq=2 ttl=64 time=0.058 ms

--- 192.168.102.109 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1062ms
rtt min/avg/max/mdev = 0.058/0.075/0.093/0.017 ms
PING 203.0.113.44 (203.0.113.44) 56(84) bytes of data.

--- 203.0.113.44 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1020ms

root@pc:/lab/work# lg home addr; lg home route
lg isp addr; lg isp route
lo               UNKNOWN        127.0.0.1/8 
lan0@if14        UP             192.168.102.1/25 
wan0@if17        UP             100.71.80.10/29 
default via 100.71.80.9 dev wan0 
100.71.80.8/29 dev wan0 proto kernel scope link src 100.71.80.10 
192.168.102.0/25 dev lan0 proto kernel scope link src 192.168.102.1 
lo               UNKNOWN        127.0.0.1/8 
dc0@if11         UP             203.0.113.1/24 
cust0@if15       UP             100.71.80.9/29 
100.71.80.8/29 dev cust0 proto kernel scope link src 100.71.80.9 
192.0.2.0/24 via 203.0.113.44 dev dc0 
203.0.113.0/24 dev dc0 proto kernel scope link src 203.0.113.1 
```

Розрахунок для власної адреси (крок 1.2), хід розрахунку:

| Показник | Значення |
|---|---|
| Адреса і префікс `pc` |  |
| Маска |  |
| Адреса мережі |  |
| Широкомовна адреса |  |
| Кількість адрес вузлів |  |
| Чи належить мережі адреса `vpn` |  |
| Чи належить мережі службова адреса |  |
| Шлюз за замовчуванням |  |

| Адреса | Маршрут, обраний ядром | Наступний вузол | TTL у відповіді `ping` |
|---|---|---|---|
| `vpn` |  |  |  |
| `srv` |  |  | — |
| `intra` |  |  | — |

| Маршрутизатор | Інтерфейс | Адреса і префікс | Мережа |
|---|---|---|---|
| home |  |  |  |
| home |  |  |  |
| isp |  |  |  |
| isp |  |  |  |

1. Чому для адреси `vpn` у виводі `ip route get` немає слова `via`, а для `srv` є?

2. Відповідь від `vpn` прийшла з TTL 64, від `srv` — з меншим. Скільки маршрутизаторів на шляху відповіді від `srv`? Покажіть розрахунок.

3. Скільки адрес вашої мережі залишаються вільними для нових вузлів? Які зайняті адреси ви врахували?

## Завдання 2. Шлях пакета

Вивід кроків 2.1 і 2.2:

```text
root@pc:/lab/work# for t in 1 2 3; do ping -c 1 -W 2 -t $t $SRV | sed -n 2p; done
From 192.168.102.1 icmp_seq=1 Time to live exceeded
From 100.71.80.9 icmp_seq=1 Time to live exceeded
64 bytes from 203.0.113.44: icmp_seq=1 ttl=62 time=0.078 ms
root@pc:/lab/work# traceroute -n $SRV
traceroute to 203.0.113.44 (203.0.113.44), 30 hops max, 60 byte packets
 1  192.168.102.1  0.058 ms  0.015 ms  0.012 ms
 2  100.71.80.9  0.038 ms  0.022 ms  0.089 ms
 3  203.0.113.44  0.051 ms  0.033 ms  0.029 ms
```

| Крок | Адреса з трасування | Маршрутизатор або вузол | Інтерфейс (`lan0`, `wan0`, …) |
|---|---|---|---|
| 1 | `192.168.102.1` | home | `lan0` |
| 2 | `100.71.80.9` | isp | `cust0` |
| 3 | `203.0.113.44` | srv | одержувач |

1. Чому на кроці 2 трасування показано адресу `isp` у каналі з `home`, а не його адресу в мережі сервера?

2. Пакет із TTL 3 отримав відповідь від самого сервера, а не повідомлення Time Exceeded. Чому?

3. Маршрутизатор `vpn` перебуває у вашій мережі. Чому його немає в трасуванні до `srv`?

## Завдання 3. Статичний маршрут і перетин підмереж

Вивід кроків 3.1 і 3.2:

```text
root@pc:/lab/work# ping -c 2 -W 2 $INTRA
traceroute -n -m 4 $INTRA
PING 172.26.227.59 (172.26.227.59) 56(84) bytes of data.
From 100.71.80.9 icmp_seq=1 Destination Net Unreachable
From 100.71.80.9 icmp_seq=2 Destination Net Unreachable

--- 172.26.227.59 ping statistics ---
2 packets transmitted, 0 received, +2 errors, 100% packet loss, time 1039ms

traceroute to 172.26.227.59 (172.26.227.59), 4 hops max, 60 byte packets
 1  192.168.102.1  0.054 ms  0.014 ms  0.011 ms
 2  * * *
 3  * * *
 4  * * *
root@pc:/lab/work# ip route add 172.26.0.0/16 via $VPN
ip route
ip route get $INTRA
ping -c 2 $INTRA
traceroute -n $INTRA
curl -s http://$INTRA/
default via 192.168.102.1 dev eth0 
172.26.0.0/16 via 192.168.102.109 dev eth0 
192.168.102.0/25 dev eth0 proto kernel scope link src 192.168.102.47 
172.26.227.59 via 192.168.102.109 dev eth0 src 192.168.102.47 uid 0 
    cache 
PING 172.26.227.59 (172.26.227.59) 56(84) bytes of data.
64 bytes from 172.26.227.59: icmp_seq=1 ttl=63 time=0.085 ms
64 bytes from 172.26.227.59: icmp_seq=2 ttl=63 time=0.067 ms

--- 172.26.227.59 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1055ms
rtt min/avg/max/mdev = 0.067/0.076/0.085/0.009 ms
traceroute to 172.26.227.59 (172.26.227.59), 30 hops max, 60 byte packets
 1  192.168.102.109  0.049 ms  0.015 ms  0.013 ms
 2  172.26.227.59  0.033 ms  0.021 ms  0.022 ms
intra 172.26.227.59
```

Вивід кроку 3.3:

```text
root@pc:/lab/work# ip link add ov0 type veth peer name ov1
ip addr add 203.0.113.0/24 dev ov0
ip link set ov0 up; ip link set ov1 up
ip route
ip route get $SRV
ping -c 3 -W 4 $SRV
ping -c 1 $INTRA | sed -n 2p
curl -sS -m 5 http://$SRV/
bash: адреса203.0.113.0/24: No such file or directory
default via 192.168.102.1 dev eth0 
172.26.0.0/16 via 192.168.102.109 dev eth0 
192.168.102.0/25 dev eth0 proto kernel scope link src 192.168.102.47 
203.0.113.44 via 192.168.102.1 dev eth0 src 192.168.102.47 uid 0 
    cache 
PING 203.0.113.44 (203.0.113.44) 56(84) bytes of data.
64 bytes from 203.0.113.44: icmp_seq=1 ttl=62 time=0.109 ms
64 bytes from 203.0.113.44: icmp_seq=2 ttl=62 time=0.101 ms
64 bytes from 203.0.113.44: icmp_seq=3 ttl=62 time=0.080 ms

--- 203.0.113.44 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2034ms
rtt min/avg/max/mdev = 0.080/0.096/0.109/0.012 ms
64 bytes from 172.26.227.59: icmp_seq=1 ttl=63 time=0.089 ms
srv 203.0.113.44
root@pc:/lab/work# ip link del ov0
ping -c 1 $SRV | sed -n 2p
64 bytes from 203.0.113.44: icmp_seq=1 ttl=62 time=0.079 ms
```

| Показник | До маршруту (3.1) | Після маршруту (3.2) | З інтерфейсом `ov0` (3.3) |
|---|---|---|---|
| Маршрут до `intra` за `ip route get` |  |  | — |
| Результат `ping` до `intra` |  |  |  |
| Хто надіслав повідомлення ICMP (якщо було) |  |  |  |
| Маршрут до `srv` за `ip route get` | — | — |  |
| Результат `ping` до `srv` | — | — |  |

Команда додавання маршруту (як виконано):

Адреса, призначена `ov0`, і чому її обрано:

1. Хто надіслав повідомлення Destination Net Unreachable у кроці 3.1? Поясніть за таблицями маршрутів кроку 1.4, чому саме цей вузол.

2. Чому після додавання маршруту трасування до `intra` має два кроки, а TTL відповіді — 63?

3. У кроці 3.3 повідомлення Destination Host Unreachable надійшло з адреси, що належить вашому вузлу. Чому?

4. Чому `srv` став недоступним, а `intra` і решта адрес — ні?

5. Запропонуйте, як повернути доступ до `srv`, не видаляючи `ov0` і не змінюючи його адресу. Яке правило вибору маршруту ви використали?

## Завдання 4. Трансляція адрес

Вивід кроків 4.1 і 4.2:

```text
root@pc:/lab/work# curl -s -w "local %{local_ip}:%{local_port}\n" http://$SRV/whoami
lg home conntrack | grep "dport=80 "
client 100.71.80.10:55362
server 203.0.113.44:80
local 192.168.102.47:55362
tcp      6 119 TIME_WAIT src=192.168.102.47 dst=203.0.113.44 sport=55362 dport=80 src=203.0.113.44 dst=100.71.80.10 sport=80 dport=55362 [ASSURED] mark=0 use=1
root@pc:/lab/work# lg home nat
-P PREROUTING ACCEPT
-P INPUT ACCEPT
-P OUTPUT ACCEPT
-P POSTROUTING ACCEPT
-A PREROUTING -i wan0 -p tcp -m tcp --dport 5886 -j DNAT --to-destination 192.168.102.47:5886
-A POSTROUTING -o wan0 -j MASQUERADE
```

Вивід кроку 4.3:

```text
root@pc:/lab/work# P=5886
timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2>/dev/null &
sleep 1
timeout 6 nc -l $P > nc1.txt &
timeout 6 nc -l $((P+1)) > nc2.txt &
sleep 0.5
curl -s "http://$SRV/connect?port=$P"
curl -s "http://$SRV/connect?port=$((P+1))"
wait
echo "nc1: $(cat nc1.txt)"; echo "nc2: $(cat nc2.txt)"
cat t4.txt
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2> /dev/null
[1] 128
[2] 131
[3] 132
connect 100.71.80.10:5886: connected
[2]-  Done                    timeout 6 nc -l $P > nc1.txt
connect 100.71.80.10:5887: refused
[1]-  Exit 124                timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2> /dev/null
[3]+  Exit 124                timeout 6 nc -l $((P+1)) > nc2.txt
nc1: srv 94f8997f
nc2: 
17:13:44.713306 IP 203.0.113.44.45464 > 192.168.102.47.5886: Flags [S], seq 1446028135, win 64240, options [mss 1460,sackOK,TS val 2803090695 ecr 0,nop,wscale 7], length 0
17:13:44.713316 IP 192.168.102.47.5886 > 203.0.113.44.45464: Flags [S.], seq 2781871499, ack 1446028136, win 65160, options [mss 1460,sackOK,TS val 2215735242 ecr 2803090695,nop,wscale 7], length 0
```

| Показник | Значення |
|---|---|
| Адреса і порт клієнта за `curl` (локально) |  |
| Адреса і порт клієнта за `srv` |  |
| Що змінено при трансляції |  |
| Переадресований порт `P` |  |
| Результат `/connect` на порт `P` |  |
| Рядок, отриманий `nc` на порту `P` |  |
| Результат `/connect` на порт `P + 1` |  |

Запис таблиці трансляцій з кроку 4.1:

| Четвірка | Адреса відправника | Порт відправника | Адреса одержувача | Порт одержувача |
|---|---|---|---|---|
| Перша |  |  |  |  |
| Друга |  |  |  |  |

1. Поясніть, що описує кожна з двох четвірок запису і як `home` використовує другу.

2. Сервер з'єднувався з адресою `home`, а в дампі кроку 4.3 сегмент SYN адресовано вашому вузлу. Де і за яким правилом змінено адресу одержувача?

3. Чому з'єднання на порт `P + 1` відхилено, хоча на `pc` цей порт прослуховувався? Який вузол відповів відмовою?

4. Зовнішня адреса `home` належить діапазону 100.64.0.0/10. Що це означає для абонента з такою адресою в реальній мережі?

## Завдання 5. Діагностика за повідомленнями ICMP

Вивід кроку 5.1 (дозволено скоротити повтори однакових рядків `ping`, позначивши пропуск `…`):

```text
root@pc:/lab/work# for t in $T1 $T2 $T3 $T4 $T5 $T6; do
  echo "=== $t"
  ping -c 3 -W 4 $t | grep -vE '^$|^PING|^rtt'
  curl -sS -o /dev/null --connect-timeout 5 -m 6 -w 'code=%{http_code} total=%{time_total}\n' http://$t/ 2>&1
  traceroute -n -q 1 -w 1 -m 6 $t | tail -n +2
done
=== 203.0.113.5
--- 203.0.113.5 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2025ms
curl: (28) Failed to connect to 203.0.113.5 port 80 after 5002 ms: Timeout was reached
code=000 total=5.002961
 1  192.168.102.1  0.058 ms
 2  100.71.80.9  0.049 ms
 3  *
 4  *
 5  *
 6  *
=== 203.0.113.226
From 100.71.80.9 icmp_seq=1 Destination Host Unreachable
From 100.71.80.9 icmp_seq=2 Destination Host Unreachable
From 100.71.80.9 icmp_seq=3 Destination Host Unreachable
--- 203.0.113.226 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2071ms
pipe 3
curl: (7) Failed to connect to 203.0.113.226 port 80 after 3066 ms: Couldn't connect to server
code=000 total=3.066894
 1  192.168.102.1  0.080 ms
 2  100.71.80.9  0.043 ms
 3  *
 4  *
 5  *
 6  *
=== 203.0.113.240
From 100.71.80.9 icmp_seq=1 Packet filtered
From 100.71.80.9 icmp_seq=2 Packet filtered
From 100.71.80.9 icmp_seq=3 Packet filtered
--- 203.0.113.240 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2064ms
curl: (7) Failed to connect to 203.0.113.240 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000147
 1  192.168.102.1  0.040 ms
 2  100.71.80.9  0.037 ms
 3  100.71.80.9  0.030 ms !X
=== 203.0.113.127
--- 203.0.113.127 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2034ms
code=200 total=0.000765
 1  192.168.102.1  0.039 ms
 2  100.71.80.9  0.034 ms
 3  203.0.113.127  0.060 ms
=== 192.0.2.204
From 100.71.80.9 icmp_seq=1 Time to live exceeded
From 100.71.80.9 icmp_seq=2 Time to live exceeded
From 100.71.80.9 icmp_seq=3 Time to live exceeded
--- 192.0.2.204 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2066ms
curl: (7) Failed to connect to 192.0.2.204 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000310
 1  192.168.102.1  0.045 ms
 2  100.71.80.9  0.034 ms
 3  203.0.113.44  0.039 ms
 4  100.71.80.9  0.036 ms
 5  203.0.113.44  0.042 ms
 6  100.71.80.9  0.039 ms
=== 203.0.113.161
64 bytes from 203.0.113.161: icmp_seq=1 ttl=62 time=0.084 ms
64 bytes from 203.0.113.161: icmp_seq=2 ttl=62 time=0.085 ms
64 bytes from 203.0.113.161: icmp_seq=3 ttl=62 time=0.098 ms
--- 203.0.113.161 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2050ms
code=200 total=0.000694
 1  192.168.102.1  0.033 ms
 2  100.71.80.9  0.023 ms
 3  203.0.113.161  0.028 ms
```

| Адреса | Результат `ping` | Помилка `curl` і `total` | Останній крок `traceroute` | Хто надіслав ICMP | Спосіб поведінки |
|---|---|---|---|---|---|
| T1 |  |  |  |  |  |
| T2 |  |  |  |  |  |
| T3 |  |  |  |  |  |
| T4 |  |  |  |  |  |
| T5 |  |  |  |  |  |
| T6 |  |  |  |  |  |

Маршрут, що спричиняє петлю (рядок з `lg … route`):

1. Дві адреси не відповідають на `ping` без жодного повідомлення. Як ви розрізнили, яка з них працює, а пакети до якої відкидаються?

2. Чому `curl` отримує відмову від адреси, якої немає в мережі, приблизно через 3 с, а від адреси з фільтрацією — одразу? Що відбувається протягом цих 3 с і на якому вузлі?

3. Для петлі маршрутизації всі повідомлення Time Exceeded у `ping` надходять від одного вузла. Поясніть чому, порахувавши значення TTL на кожному кроці.

4. Для однієї з адрес `traceroute` досягає одержувача, хоча `ping` відповідей не отримує. Чому це можливо? Підказка: чим `traceroute` у Linux перевіряє досягнення одержувача?

## Завдання 6. MTU шляху

Вивід кроків 6.1 і 6.2:

```text
root@pc:/lab/work# ping -c 1 -M do -s 1472 $SRV
ip route get $SRV
PING 203.0.113.44 (203.0.113.44) 1472(1500) bytes of data.
From 192.168.102.1 icmp_seq=1 Frag needed and DF set (mtu = 1460)

--- 203.0.113.44 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

203.0.113.44 via 192.168.102.1 dev eth0 src 192.168.102.47 uid 0 
    cache expires 599sec mtu 1460 
root@pc:/lab/work# ping -c 1 -M do -s 1432 $SRV | sed -n 2p
ping -c 1 -M do -s 1433 $SRV
tracepath -n $SRV
1440 bytes from 203.0.113.44: icmp_seq=1 ttl=62 time=0.174 ms
PING 203.0.113.44 (203.0.113.44) 1433(1461) bytes of data.
ping: local error: message too long, mtu=1460

--- 203.0.113.44 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.102.1                                         0.071ms 
 1:  192.168.102.1                                         0.022ms 
 2:  192.168.102.1                                         0.026ms pmtu 1460
 2:  100.71.80.9                                           0.050ms 
 3:  203.0.113.44                                          0.065ms reached
     Resume: pmtu 1460 hops 3 back 3 
root@pc:/lab/work# ping -c 2 -W 1 -M do -s 1472 $INTRA
PING 172.26.227.59 (172.26.227.59) 1472(1500) bytes of data.

--- 172.26.227.59 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1033ms
root@pc:/lab/work# ip route get $INTRA
tracepath -n -m 4 $INTRA
lg vpn link
lg vpn filter
172.26.227.59 via 192.168.102.1 dev eth0 src 192.168.102.47 uid 0 
    cache 
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.102.1                                         0.103ms 
 1:  192.168.102.1                                         0.021ms 
 2:  192.168.102.1                                         0.026ms pmtu 1460
 2:  no reply
 3:  no reply
 4:  no reply
     Too many hops: pmtu 1460
     Resume: pmtu 1460 
lo       mtu 65536  UNKNOWN
corp0    mtu 1360   UP
lan0     mtu 1500   UP
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
-A OUTPUT -p icmp -m icmp --icmp-type 3/4 -j DROP
```

Спроби пошуку межі для `intra`:

| № | Обсяг даних `-s` | Відповідь отримано (1 / 0) |
|---|---|---|
| 1 | 1400 |  |
|  |  |  |

| Показник | `srv` | `intra` |
|---|---|---|
| Найбільший обсяг даних, що проходить |  |  |
| MTU шляху |  |  |
| Вузол, на якому шлях звужується |  |  |
| Чи надійшло повідомлення Fragmentation Needed |  |  |
| Значення `mtu` у `ip route get` після перевірки |  |  |

Вивід кроків 6.3 і 6.4:

```text
root@pc:/lab/work# head -c 1000000 /dev/zero > up.bin
for u in http://$SRV/ http://$INTRA/; do
  curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" $u
done
curl: (28) Connection timed out after 10001 milliseconds
code=000 sent=0 time=10.001831
curl: (28) Connection timed out after 10002 milliseconds
code=000 sent=0 time=10.002350
root@pc:/lab/work# ip route change 172.26.0.0/16 via $VPN mtu <MTU>
ip route
curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" http://$INTRA/
bash: syntax error near unexpected token `newline'
default via 192.168.102.1 dev eth0 
192.168.102.0/25 dev eth0 proto kernel scope link src 192.168.102.47 
curl: (28) Connection timed out after 10002 milliseconds
code=000 sent=0 time=10.002240
```

1. Яке значення MTU має інтерфейс `home`, через який проходить пакет до `srv`? Підтвердіть виводом `lg`.

2. Чому команда з обсягом `M − 27` не надіслала жодного пакета в мережу, а одразу повідомила про помилку?

3. Чому до `intra` повідомлення Fragmentation Needed не надійшло? Наведіть рядок `lg`, що це пояснює.

4. Канал між `home` і `isp` теж вужчий за 1500 байтів, але надсилання 1 МБ на `srv` у кроці 6.3 вдалося. Чому?

5. Чому обмеження MTU маршруту на `pc` у кроці 6.4 усунуло проблему? Які два способи усунення на маршрутизаторі `vpn` були б кращими і чому?

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <!-- так / ні -->

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | | | |
