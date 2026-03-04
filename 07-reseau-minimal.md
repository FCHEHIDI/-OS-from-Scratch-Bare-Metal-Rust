# Projet 07 — Stack réseau TCP/IP minimale

## Contexte

Un OS sans réseau c'est une île. On implémente une stack TCP/IP minimaliste
en `no_std` : Ethernet → IP → TCP, suffisante pour recevoir et envoyer des
paquets HTTP simples. Pas de `lwIP`, pas de `smoltcp` — on comprend chaque
octet. Ce projet est la passerelle vers l'IoT industriel et les systèmes
connectés sécurisés.

**Cible** : STM32F411 + ENC28J60 (SPI Ethernet)
**Alternative** : simulation sur QEMU avec tap device  
**Environnement** : `#![no_std]`, base des projets 01–06  
**Rôle** : Connectivité réseau bare-metal

---

## Objectifs du projet

1. Implémenter le **driver ENC28J60** (SPI) : send/receive frames Ethernet
2. Implémenter **ARP** : résolution MAC/IP
3. Implémenter **IPv4** : parsing + routing minimal (1 interface)
4. Implémenter **ICMP** : répondre aux pings
5. Implémenter **TCP** : handshake 3-way + send/receive + close
6. Valider avec un `ping` puis une requête HTTP GET depuis le PC

---

## Spécifications techniques

### Pile de protocoles

```
┌────────────────────────────────┐
│  Application (HTTP echo)       │
├────────────────────────────────┤
│  TCP  — ports, seq/ack, flags  │
├────────────────────────────────┤
│  IPv4 — adresse, TTL, checksum │
├────────────────────────────────┤
│  ARP  — résolution MAC         │
├────────────────────────────────┤
│  Ethernet II — frames, CRC32   │
├────────────────────────────────┤
│  ENC28J60 driver (SPI)         │
└────────────────────────────────┘
```

### Structures de trames

```rust
#[repr(C, packed)]
pub struct EthernetFrame {
    pub dst_mac: [u8; 6],
    pub src_mac: [u8; 6],
    pub ether_type: u16,    // 0x0800=IPv4, 0x0806=ARP
    // payload suit
}

#[repr(C, packed)]
pub struct Ipv4Header {
    pub version_ihl: u8,    // version=4, IHL=5
    pub dscp_ecn:    u8,
    pub total_length: u16,
    pub identification: u16,
    pub flags_offset:   u16,
    pub ttl:            u8,
    pub protocol:       u8, // 1=ICMP, 6=TCP
    pub checksum:       u16,
    pub src_ip:         [u8; 4],
    pub dst_ip:         [u8; 4],
}

#[repr(C, packed)]
pub struct TcpHeader {
    pub src_port:   u16,
    pub dst_port:   u16,
    pub seq_num:    u32,
    pub ack_num:    u32,
    pub data_offset_flags: u16,
    pub window:     u16,
    pub checksum:   u16,
    pub urgent:     u16,
}
```

### State machine TCP

```rust
pub enum TcpState {
    Closed,
    Listen,
    SynReceived,
    Established,
    FinWait1,
    CloseWait,
    Closed,
}
```

---

## Livrables attendus

- [ ] `src/net/enc28j60.rs` : driver SPI Ethernet
- [ ] `src/net/arp.rs` : table ARP + résolution
- [ ] `src/net/ipv4.rs` : parsing + checksum + routing
- [ ] `src/net/icmp.rs` : ping reply
- [ ] `src/net/tcp.rs` : state machine + handshake
- [ ] Test : ping 192.168.1.x → réponse ICMP
- [ ] Test : connexion TCP port 80 → réponse "HTTP/1.0 200 OK\r\n\r\nHello"

---

## Critères de qualité

- Checksum IPv4 et TCP validés sur des paquets Wireshark de référence
- Aucun buffer overflow sur paquet malformé (fuzzing basique)
- TCP half-open nettoyé après timeout (pas de leak de socket)
- Wireshark capture documentée dans le README du projet
