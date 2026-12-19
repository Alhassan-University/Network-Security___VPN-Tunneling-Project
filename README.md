# VPN Tunneling: Design, Implementation and Analysis of an IP-in-UDP Tunnel

Final project for **Network Security (CYS 3 106)** at the German University of Technology in Oman (GUtech), Cybersecurity Programme. It is based on the SEED Labs exercise [*VPN Lab: The Container Version*](https://seedsecuritylabs.org) by Wenliang Du.

We build a basic VPN from scratch in Python. IP packets are read from a TUN interface, wrapped in UDP datagrams (port 9090) and sent to a VPN server. The server unwraps them and routes them into a private network that the client cannot otherwise reach. The tunnel is **not encrypted**. It covers the tunnelling and routing half of a VPN only.

```
IP packet  ->  UDP datagram (port 9090)  ->  outer IP packet
[ outer IP | UDP | inner IP | payload ]
```

## Lab setup

Everything runs in Docker containers on a SEED Ubuntu 20.04 VM.

| Machine | Address(es) | Role |
|---------|-------------|------|
| Host U (VPN client) | 10.9.0.5 | Outside the private network |
| VPN server (router) | 10.9.0.11, 192.168.60.11 | Gateway with IP forwarding |
| Host V | 192.168.60.5 | Target inside the private network |

`10.9.0.0/24` is the simulated Internet, `192.168.60.0/24` is the private network, and `192.168.53.0/24` is the tunnel's TUN address range.

## What was done

| Task | Description |
|------|-------------|
| 1 | Set up the network and confirm Host U cannot reach Host V |
| 2 | Create, name, configure, read from and write to a TUN interface |
| 3 | Send IP packets through a UDP tunnel to the VPN server |
| 4 | Set up the VPN server (TUN interface, IP forwarding) |
| 5 | Handle traffic in both directions with `select()`, tested with `ping` and `telnet`, and captured in Wireshark |
| 6 | Tunnel-breaking experiment: a telnet session survives the tunnel going down and recovers when it is restored |
| 7 | Routing experiment on Host V |
| 8 (bonus) | Site-to-site VPN between two private networks (`192.168.50.0/24` and `192.168.60.0/24`) |
| 9 (bonus) | TAP interface experiment, including a spoofed ARP reply |

## Requirements

- SEED Ubuntu 20.04 VM, or any Linux host with Docker and Docker Compose
- Python 3 and [Scapy](https://scapy.readthedocs.io)
- Root inside the containers, which TUN/TAP devices need
- The SEED `Labsetup.zip` (`docker-compose.yml` and `docker-compose2.yml`)

## Usage

```bash
# Build and start the environment (from the Labsetup folder)
docker-compose build
docker-compose up

# In another terminal, open shells in the containers
dockps
docksh <container-id>

# On the VPN server
./tun_server.py

# On Host U
./tun_client.py

# On Host U: test the tunnel
ping -c 4 192.168.60.5
telnet 192.168.60.5
```

For the site-to-site VPN (Task 8), use the second compose file and run `tun_client.py` on Router A and `tun_server.py` on Router B:

```bash
docker-compose -f docker-compose2.yml build
docker-compose -f docker-compose2.yml up
```

## How it works

- **TUN interface:** each program opens `/dev/net/tun`, requests an `IFF_TUN | IFF_NO_PI` device with the `TUNSETIFF` ioctl, then assigns an address and brings the interface up.
- **Client:** `tun_client.py` adds a route for `192.168.60.0/24` through its TUN interface. It sends every packet it reads from TUN to the server over UDP, and writes packets that come back from the socket into TUN.
- **Server:** `tun_server.py` writes tunnelled packets into its own TUN interface so the kernel routes them to Host V. It sends replies from TUN back to the client's last-seen UDP address.
- **Both directions:** both programs use `select()` to wait on the UDP socket and the TUN interface at the same time.

## Key findings

- A TUN device only carries valid IP packets. Arbitrary bytes written to it are dropped.
- Routing decides what enters the tunnel. Without a route for `192.168.60.0/24` through the TUN interface, no packets reach it.
- On the wire, the tunnel shows only UDP traffic between the two endpoints. The inner ICMP and TCP packets appear only on the private networks.
- TCP state lives in the end hosts, so a broken tunnel does not close a telnet session. Retransmissions resume once the tunnel is back.
- A TAP interface carries Ethernet frames, so the kernel sends ARP requests first. A program can answer them with a forged reply.

## Limitations

The tunnel has no encryption, integrity protection or authentication. The server accepts UDP datagrams from any sender on the network, so anyone on `10.9.0.0/24` can read or inject traffic. Do not use it outside the isolated lab environment.

## Repository contents

```
├── Task2_tun.py ... Task5_tun_server.py   # Python source, named by task
├── Task9_tap.py                           # TAP experiment
├── report/                                # Full project report (.docx)
└── README.md
```

## Authors

- Alhassan Al Muharbi
- Ali Al Zeedy

Instructor: Dr. Abdelaziz Amara Korba. Submitted December 2026.

## References

- W. Du, "VPN Lab: The Container Version," SEED Labs, 2020.
- W. Du, *Computer & Internet Security: A Hands-on Approach*, 2nd ed., 2019, Chapter 19.
- Linux kernel documentation, "Universal TUN/TAP device driver."
