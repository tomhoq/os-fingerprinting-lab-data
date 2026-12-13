# OS fingerprinting lab captures

Packet captures from eight virtual machines with known operating systems, each
browsing the web for a few rounds, plus one labelled record per outgoing TCP
connection. They were collected for the passive OS fingerprinting work in
[tomhoq/OS-fingerprinting](https://github.com/tomhoq/OS-fingerprinting) and serve as
its lab test set.

## Contents

| Capture | OS | Kernel / build | Browser | Labelled connections |
|---|---|---|---|---|
| `raw/debian12-a` | Debian GNU/Linux 12 (bookworm) | 6.1.0-51-cloud-amd64 | Chrome | 6056 |
| `raw/fedora44-a` | Fedora Linux 44 (Cloud Edition) | 7.1.6-201.fc44 | Chrome | 2351 |
| `raw/ubuntu2604-a` | Ubuntu 26.04 LTS | 7.0.0-28-generic | Chrome | 6835 |
| `raw/macos15-a` | macOS 15.8.2 | Darwin 24.6.0 | Safari | 5219 |
| `raw/macos26-a` | macOS 26.6.2 | Darwin 25.6.0 | Safari | 4145 |
| `raw/server2019-a` | Windows Server 2019 Standard | build 17763 | Chrome | 6791 |
| `raw/server2022-a` | Windows Server 2022 Standard | build 20348 | Chrome | 5424 |
| `raw/server2025-a` | Windows Server 2025 Standard | build 26100 | Edge | 3528 |
| `ipv6_first_run/ubuntu2604-a` | Ubuntu 26.04 LTS, an earlier run with IPv6 | 7.0.0-28-generic | Chrome | none |

All runs are IPv4 only except `ipv6_first_run`. They were captured between
2026-10-30 and 2026-11-01.

`records/lab.jsonl.gz` holds one JSON object per connection the machines
opened: the connection id, the capturing host, the parsed SYN (window, MSS,
window scale, option order, TTL, DF, IP ID and more), how the handshake ended,
and the label (`family/version`, for example `linux/debian12`).

Captures are gzip compressed (`.pcap.gz`, `.pcapng.gz`); Wireshark, tshark and
scapy read them directly. They are stored with Git LFS, so clone with
`git lfs install` first, or download single files from the GitHub web page.

## Anonymisation

IP and MAC addresses are replaced with a keyed, prefix preserving mapping, the
same across every capture and in `lab.jsonl`, so captures and labels still
line up. Addresses inside ARP, ICMP errors, IPv6 neighbour discovery and DNS
answers are mapped too, and checksums are kept valid. pcapng files lose their
text metadata (interface names, OS strings, comments). Everything else, TTL,
IP ID, TCP options, window, sequence numbers and payload, is as captured. The
script is `scripts/anonymize_lab.py` in the OS-fingerprinting repository; the
key is not published.
