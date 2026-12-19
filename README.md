# DES7TOYER 🚀

**Multi-Vector DDoS Tool | L3/L4/L7 | Async Engine**

A fast, multi-vector stress-testing tool written in Python. Supports HTTP GET/POST floods, Slowloris, UDP floods, and TCP SYN floods — with a live stats dashboard and optional proxy rotation.

> ⚠️ **Disclaimer:** This tool is intended for educational purposes and authorized load testing only. Do not use it against targets you don't own or have permission to test. The author takes no responsibility for misuse.

---

## ✨ Features
- 🔥 **Multiple vectors** — HTTP GET/POST, Slowloris, UDP, TCP SYN
- ⚡ **Async HTTP engine** powered by `aiohttp`
- 🎭 **Random User-Agent rotation** and spoofed `X-Forwarded-For` headers
- 🧵 **Multi-threaded** UDP/TCP floods
- 📊 **Real-time stats** (requests, errors, bytes transferred)
- 🌐 **Proxy support** via a text file (one proxy per line)
- ⏱️ **Optional duration** (auto-stop after N seconds)
- 🎨 **Colored output** via `colorama`

---

## 📦 Requirements
- Python 3.7+
- Dependencies:
  ```shell
  pip install aiohttp requests colorama
  ```

---

## 🛠️ Installation

```shell
# Clone the repo
git clone [https://github.com/Des7royer303/DDOS-ATTACK.git](https://github.com/Des7royer303/DDOS-ATTACK.git)
cd DDOS-ATTACK

# Install dependencies
pip install -r requirements.txt
```

Or simply:
```shell
pip install aiohttp requests colorama
```

---

## 🚀 Usage

```shell
python des7toyer.py <target> [options]
```

### Arguments

| Flag | Description | Default |
| :--- | :--- | :---: |
| `target` | Target URL or hostname (e.g. `http://example.com` or `example.com`) | `required` |
| `-v`, `--vector` | Attack vector: `http`, `post`, `slowloris`, `udp`, `tcp` | `http` |
| `-t`, `--threads` | Number of concurrent workers / threads | `200` |
| `-p`, `--port` | Target port (used by `udp` / `tcp`) | `0` |
| `-d`, `--duration` | Attack duration in seconds (`0` = infinite) | `0` |
| `--proxies` | Path to a proxy list file (one per line) | `—` |
| `--size` | UDP payload size in bytes | `1400` |
| `--sockets` | Number of Slowloris sockets | `200` |

---

## 💥 Examples

**HTTP GET flood**
```shell
python des7toyer.py [http://example.com](http://example.com) --vector http --threads 500 --duration 60
```

**HTTP POST flood with proxies**
```shell
python des7toyer.py [http://example.com](http://example.com) --vector post --threads 300 --proxies proxies.txt -d 120
```

**Slowloris**
```shell
python des7toyer.py [http://example.com](http://example.com) --vector slowloris --sockets 400 --duration 90
```

**UDP flood**
```shell
python des7toyer.py example.com --vector udp --port 53 --threads 200 --size 1400
```

**TCP SYN flood**
```shell
python des7toyer.py example.com --vector tcp --port 80 --threads 300 --duration 60
```

---

## 🌐 Proxy File Format
`proxies.txt` — one proxy per line:
```text
[http://1.2.3.4:8080](http://1.2.3.4:8080)
[http://user:pass@5.6.7.8:3128](http://user:pass@5.6.7.8:3128)
[http://9.10.11.12:8888](http://9.10.11.12:8888)
```

---

## 📊 Live Stats
While running, **DES7TOYER** displays real-time counters:
```text
Requests: 12450 | Errors: 32 | Bytes: 18.34 MB
```
Press **`Ctrl + C`** at any time to stop cleanly.

---

## 🧠 Vectors Explained

| Vector | Layer | Description |
| :--- | :---: | :--- |
| `http` | L7 | Async HTTP GET flood with random headers/UA |
| `post` | L7 | Async HTTP POST flood with random payload |
| `slowloris` | L7 | Holds many half-open connections to exhaust server sockets |
| `udp` | L3/L4 | Sends random UDP datagrams to the target port |
| `tcp` | L4 | Repeated TCP connect + request + close cycles |

---

## 📁 Project Structure
```text
DDOS-ATTACK/
├── des7toyer.py      # Main script
├── requirements.txt  # Dependencies
├── proxies.txt       # (optional) proxy list
└── README.md
```

---

## 📄 License
MIT License — free to use, modify, and distribute.

---

## 🙏 Credits
Made with ❤️ by **des7toyer**
