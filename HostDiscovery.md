# Name: Mate Szvercseg
# Klasse: 4AHITS
# Fach: ITSE-Praktisch 
# Aufgabe: Host Discovery


-----------------------------------------------------------------------------------------------------------------------

## Übung  2.1 (ping)


### ping Cheat Sheet

Mit `ping` wird die Erreichbarkeit von Hosts im Netzwerk mittels **ICMP** überprüft. Unter Linux läuft der Befehl standardmäßig endlos. Mit **Strg + C** kann man es abbrechen

| Befehl / Option | Beschreibung | Beispiel |
| :--- | :--- | :--- |
| `ping <Ziel-IP>` | Sendet kontinuierlich ICMP-Pakete an eine IP oder Domain. | `ping 192.168.9.52` |
| `-c <Anzahl>` | Begrenzt die Anzahl der gesendeten Pakete. | `ping -c 4 192.168.9.52` |
| `-i <Sekunden>` | Legt das Zeitintervall zwischen zwei Paketen fest (Standard: `1s`). | `ping -i 0.5 192.168.9.52` |
| `-n` | Deaktiviert die DNS-Namensauflösung (zeigt nur IP-Adressen an, beschleunigt die Ausgabe). | `ping -n 192.168.9.52` |
| `-t <TTL>` | Setzt den *Time-To-Live*-Wert (maximale Anzahl an Router-Hops). | `ping -t 64 192.168.9.52` |
| `-q` | *Quiet*-Modus: Zeigt nur die Startzeile und die abschließende Zusammenfassung an. | `ping -c 5 -q 192.168.1.1` |
| `-f` | *Flood*-Ping: Sendet Pakete so schnell wie möglich (erfordert `sudo`, nur für Stresstests). | `sudo ping -f 192.168.9.52` |




```ping <Ziel-IP>```

```bash
┌──(kali㉿kali)-[~]
└─$ ping 192.168.9.52     
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
64 bytes from 192.168.9.52: icmp_seq=1 ttl=64 time=12.6 ms
64 bytes from 192.168.9.52: icmp_seq=2 ttl=64 time=1.60 ms
64 bytes from 192.168.9.52: icmp_seq=3 ttl=64 time=0.692 ms
64 bytes from 192.168.9.52: icmp_seq=4 ttl=64 time=0.629 ms
64 bytes from 192.168.9.52: icmp_seq=5 ttl=64 time=1.54 ms
^C
--- 192.168.9.52 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4050ms
rtt min/avg/max/mdev = 0.629/3.418/12.628/4.622 ms
```

```ping -c <Ziel-IP```

```bash
┌──(kali㉿kali)-[~]
└─$ ping -c 4 192.168.9.52
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
64 bytes from 192.168.9.52: icmp_seq=1 ttl=64 time=0.497 ms
64 bytes from 192.168.9.52: icmp_seq=2 ttl=64 time=0.375 ms
64 bytes from 192.168.9.52: icmp_seq=3 ttl=64 time=0.787 ms
64 bytes from 192.168.9.52: icmp_seq=4 ttl=64 time=1.69 ms
 
--- 192.168.9.52 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3057ms
rtt min/avg/max/mdev = 0.375/0.836/1.685/0.512 ms

```


```ping -i <Ziel-IP```
```bash
┌──(kali㉿kali)-[~]
└─$ ping -c 4 -i 0.5 192.168.9.52 
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
64 bytes from 192.168.9.52: icmp_seq=1 ttl=64 time=0.498 ms
64 bytes from 192.168.9.52: icmp_seq=2 ttl=64 time=1.47 ms
64 bytes from 192.168.9.52: icmp_seq=3 ttl=64 time=0.468 ms
64 bytes from 192.168.9.52: icmp_seq=4 ttl=64 time=0.649 ms
 
--- 192.168.9.52 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 1548ms
rtt min/avg/max/mdev = 0.468/0.770/1.465/0.407 ms
```

```ping -n <Ziel-IP```
```bash
┌──(kali㉿kali)-[~]
└─$ ping -c 4 -n 192.168.9.52
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
64 bytes from 192.168.9.52: icmp_seq=1 ttl=64 time=0.573 ms
64 bytes from 192.168.9.52: icmp_seq=2 ttl=64 time=1.68 ms
64 bytes from 192.168.9.52: icmp_seq=3 ttl=64 time=1.69 ms
64 bytes from 192.168.9.52: icmp_seq=4 ttl=64 time=1.56 ms
 
--- 192.168.9.52 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3017ms
rtt min/avg/max/mdev = 0.573/1.374/1.691/0.465 ms
```

```ping -q <Ziel-IP```
```bash
┌──(kali㉿kali)-[~]
└─$ ping -c 4 -q 192.168.9.52 
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
 
--- 192.168.9.52 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3010ms
rtt min/avg/max/mdev = 0.537/1.357/1.786/0.500 ms
```
```ping -t <Ziel-IP```
```bash
┌──(kali㉿kali)-[~]
└─$ ping -c 4 -t 64 192.168.9.52
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
64 bytes from 192.168.9.52: icmp_seq=1 ttl=64 time=0.378 ms
64 bytes from 192.168.9.52: icmp_seq=2 ttl=64 time=0.747 ms
64 bytes from 192.168.9.52: icmp_seq=3 ttl=64 time=1.08 ms
64 bytes from 192.168.9.52: icmp_seq=4 ttl=64 time=1.62 ms
 
--- 192.168.9.52 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3055ms
rtt min/avg/max/mdev = 0.378/0.956/1.617/0.455 ms
```
```ping -f <Ziel-IP```
```bash
┌──(kali㉿kali)-[~]
└─$ sudo ping -f 192.168.9.52
PING 192.168.9.52 (192.168.9.52) 56(84) bytes of data.
.^C 
--- 192.168.9.52 ping statistics ---
230866 packets transmitted, 230866 received, 0% packet loss, time 128713ms
rtt min/avg/max/mdev = 0.150/0.514/19.860/1.227 ms, pipe 2, ipg/ewma 0.557/0.374 ms
```

## Übung 2.4 (Host Discovery)

Anleitung von [Find All live Hosts IP addresses connected on network in Linux](https://www.geeksforgeeks.org/linux-unix/find-all-live-hosts-ip-addresses-connected-on-network-in-linux/)

nmap tool installieren: 

```bash 
┌──(kali㉿kali)-[~]
└─$ sudo apt update 
 ```

dann 

```bash 
┌──(kali㉿kali)-[~]
└─$ sudo apt install nmap 
 ```


mit 

```bash                                   
┌──(kali㉿kali)-[~]
└─$ ip addr 
```

den IP der Netzwerk heraus finden in unseren fall **192.168.112.141/24**

```bash                                   
┌──(kali㉿kali)-[~]
└─$ nmap -sn 192.168.112.141/24
```

ausgabe: 

```bash                                   
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-14 04:03 -0500
Nmap scan report for 192.168.112.1
Host is up (0.00021s latency).
MAC Address: 00:50:56:C0:00:08 (VMware)
Nmap scan report for 192.168.112.2
Host is up (0.00035s latency).
MAC Address: 00:50:56:F0:40:DE (VMware)
Nmap scan report for 192.168.112.254
Host is up (0.00028s latency).
MAC Address: 00:50:56:F9:4E:F3 (VMware)
Nmap scan report for 192.168.112.141
Host is up.
Nmap done: 256 IP addresses (4 hosts up) scanned in 3.04 seconds

```

# Nicht erledigte Aufgaben 

- Übung 2.2 (ping-Skript)
- Übung 2.3 (ping-Skript – Erweiterungen)
- Übung 2.4 (Host Discovery)
- Übung 2.5 (Host Discovery mit ARP)
- Übung 2.6 (Alternativen)
- Übung 2.7 (Firewall)

Grund: Organisarische Mangel im Infotech Labor (unerwarteter gemeinsame unterricht mit der 2AHITS)


