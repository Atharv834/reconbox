# 🧰 ReconBox-Full

[![Docker Image](https://img.shields.io/badge/docker-lordofheaven%2Freconbox--full-blue?logo=docker)](https://hub.docker.com/r/lordofheaven/reconbox-full)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Atharv834/reconbox?style=social)](https://github.com/Atharv834/reconbox/stargazers)

> **All-in-one Dockerized Reconnaissance Toolkit** — Everything you need for web reconnaissance, bug bounty, and red teaming, pre-installed in one container. No setup headaches. No dependency issues. Just pull and run.

---

## 📑 Table of Contents

- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Included Tools](#-included-tools-and-usage)
  - [APT-Based Tools](#-apt-based-tools)
  - [Go-Based Tools](#-go-based-tools)
- [Example Workflow](#-example-workflow)
- [Docker Image](#-docker-image)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 🚀 Features

✅ Pre-installed **APT-based tools** (nmap, ffuf, gobuster, sqlmap, etc.)  
✅ Pre-installed **Go-based recon tools** (subfinder, httpx, nuclei, etc.)  
✅ Comes with **KXSS, GF-Patterns, WaybackURLs**, and more  
✅ Uses `tee` to log results on-the-fly during scans  
✅ All tools ready to use — **No extra installation or setup needed**  
✅ Just mount your working directory and you're ready to go  

---

## 📋 Prerequisites

Before using ReconBox-Full, ensure you have:

- **Docker** installed on your system ([Installation Guide](https://docs.docker.com/get-docker/))
- Basic understanding of Docker commands
- Sufficient disk space for the Docker image (~2-3 GB)

---

## 🚀 Quick Start

### Step 1: Install Docker (if not already installed)

```bash
# For Ubuntu/Debian
sudo apt-get update
sudo apt-get install docker.io

# For macOS (using Homebrew)
brew install --cask docker

# For Windows, download from https://docs.docker.com/desktop/install/windows-install/
```

### Step 2: Pull the Prebuilt Image

```bash
docker pull lordofheaven/reconbox-full
```

### Step 3: Run Your First Command

```bash
# Example: Run subfinder to find subdomains
docker run --rm -v $PWD:/data lordofheaven/reconbox-full subfinder -d example.com | tee subdomains.txt
```

---

## 🧩 Included Tools and Usage

### 📦 APT-Based Tools

| Tool               | Purpose                           | Docker Usage Example                                                                                                                          |
| ------------------ | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **nmap**           | Port scanning / service discovery | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full nmap -Pn example.com`                                                              |
| **ffuf**           | Fuzzing / Directory brute-force   | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full ffuf -u https://site.com/FUZZ -w /data/wordlist.txt \| tee /data/ffuf.txt`         |
| **gobuster**       | Directory and DNS enumeration     | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full gobuster dir -u https://site.com -w /data/wordlist.txt \| tee /data/gobuster.txt`  |
| **sqlmap**         | SQLi exploitation                 | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full sqlmap -u 'https://site.com?id=1' --batch \| tee /data/sqlmap.txt`                 |
| **dnsutils (dig)** | DNS resolution                    | `docker run --rm lordofheaven/reconbox-full dig example.com`                                                                                 |
| **jq**             | JSON parsing                      | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full jq '.' /data/file.json`                                                            |
| **ping**           | ICMP ping                         | `docker run --rm lordofheaven/reconbox-full ping example.com`                                                                                |
| **awscli**         | S3 bucket checks, AWS tools       | `docker run --rm lordofheaven/reconbox-full aws s3 ls s3://bucket-name`                                                                      |

---

### 🦫 Go-Based Tools

| Tool            | Purpose                                    | Docker Usage Example                                                                                           |
| --------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **subfinder**   | Passive subdomain enumeration              | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full subfinder -d example.com \| tee /data/subs.txt`     |
| **httpx**       | HTTP probing                               | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full httpx -l /data/subs.txt \| tee /data/httpx.txt`     |
| **nuclei**      | Vulnerability scanning                     | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full nuclei -l /data/httpx.txt \| tee /data/nuclei.txt`  |
| **katana**      | Web crawler                                | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full katana -u https://site.com \| tee /data/katana.txt` |
| **dnsx**        | Subdomain DNS resolution                   | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full dnsx -l /data/subs.txt \| tee /data/dnsx.txt`       |
| **naabu**       | Fast port scanning                         | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full naabu -l /data/subs.txt \| tee /data/ports.txt`     |
| **assetfinder** | Subdomain enumeration (alternative)        | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full assetfinder example.com \| tee /data/asset.txt`     |
| **waybackurls** | Fetch archived URLs                        | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full waybackurls example.com \| tee /data/wayback.txt`   |
| **kxss**        | Reflected XSS discovery                    | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full kxss < /data/urls.txt \| tee /data/kxss.txt`        |
| **gf**          | Pattern-based URL grep (xss, lfi, ssrf...) | `docker run --rm -v $PWD:/data lordofheaven/reconbox-full bash -c "gf xss /data/urls.txt \| tee /data/xss.txt"` |

---

## 💡 Example Workflow

Here's a complete reconnaissance workflow using ReconBox-Full:

```bash
# 1. Find subdomains
docker run --rm -v $PWD:/data lordofheaven/reconbox-full \
  subfinder -d target.com | tee /data/subs.txt

# 2. Probe for live domains
docker run --rm -v $PWD:/data lordofheaven/reconbox-full \
  httpx -l /data/subs.txt | tee /data/httpx.txt

# 3. Run vulnerability scan
docker run --rm -v $PWD:/data lordofheaven/reconbox-full \
  nuclei -l /data/httpx.txt | tee /data/nuclei.txt

# 4. Crawl and extract links
docker run --rm -v $PWD:/data lordofheaven/reconbox-full \
  katana -u https://target.com | tee /data/katana.txt

# 5. Check for XSS patterns
docker run --rm -v $PWD:/data lordofheaven/reconbox-full \
  bash -c "cat /data/katana.txt | kxss | tee /data/kxss.txt"
```

### Using Interactive Shell

For complex workflows, you can enter the container's shell:

```bash
docker run -it --rm -v $PWD:/data lordofheaven/reconbox-full bash
```

Then run commands directly inside the container:

```bash
# Inside the container
subfinder -d target.com | tee /data/subs.txt
httpx -l /data/subs.txt | tee /data/httpx.txt
nuclei -l /data/httpx.txt | tee /data/nuclei.txt
```

---

## 📦 Docker Image

📍 **Image**: [`lordofheaven/reconbox-full`](https://hub.docker.com/r/lordofheaven/reconbox-full)

No extra configuration required. Just pull the image, mount a working directory, and start recon.

### Volume Mounting

The `/data` directory inside the container is the working directory. Mount your local directory to it:

```bash
docker run --rm -v $PWD:/data lordofheaven/reconbox-full <command>
```

- `--rm`: Automatically remove the container when it exits
- `-v $PWD:/data`: Mount current directory to `/data` inside container
- Use absolute paths for volume mounting if needed: `-v /path/to/your/dir:/data`

---

## 🛠️ Troubleshooting

### Permission Issues

If you encounter permission issues with files created by Docker:

```bash
# Fix ownership of files created by Docker
sudo chown -R $USER:$USER .
```

### Docker Not Found

If `docker` command is not found:

```bash
# Add your user to the docker group (Linux)
sudo usermod -aG docker $USER
# Log out and log back in for changes to take effect
```

### Container Can't Access Network

If tools can't reach the internet:

```bash
# Use host network mode (Linux only)
docker run --rm --network host -v $PWD:/data lordofheaven/reconbox-full <command>
```

### Large Image Size

The image is approximately 2-3 GB due to all pre-installed tools. Ensure you have sufficient disk space:

```bash
# Check Docker disk usage
docker system df

# Clean up unused images if needed
docker image prune -a
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Report Issues**: Found a bug or have a feature request? [Open an issue](https://github.com/Atharv834/reconbox/issues)
2. **Submit Pull Requests**: Want to add a tool or improve documentation? PRs are welcome!
3. **Share Feedback**: Let us know how you're using ReconBox-Full

### Adding New Tools

If you'd like to suggest a new tool to be included:

1. Open an issue with the tool name and purpose
2. Explain why it would be valuable for reconnaissance
3. Provide installation instructions

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

Created with ❤️ by **[@Atharv834](https://github.com/Atharv834)**

Toolbox for bug bounty hunters, pentesters, and red teamers.

---

## ⭐ Star History

If you find this project useful, please consider giving it a star! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=Atharv834/reconbox&type=Date)](https://star-history.com/#Atharv834/reconbox&Date)

---

## 📞 Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/Atharv834/reconbox/issues)
- **Discussions**: [Join the discussion](https://github.com/Atharv834/reconbox/discussions)

---

**Happy Hacking! 🎯**
