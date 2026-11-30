This project is part of my DevOps learning journey.

The goal of this project is to automate the installation and configuration of an Nginx web server on RPM-based Linux distributions using Bash scripting.

The script installs and configures:
- Nginx web server
- Firewall rules for HTTP access
- Custom web page
- Service startup and boot persistence

---

## Technologies Used

- Linux
- Bash
- Nginx
- RPM
- YUM
- DNF
- Firewalld
- Systemctl
- Git

## Run the lab

Use a disposable RPM-based VM with systemd. The setup replaces the default Nginx index page and opens HTTP when firewalld is available.

```bash
sudo ./setup_nginx.sh
systemctl is-active nginx
curl -fsS http://localhost/
```

`setup_nginx.sh` calls `install_packages.sh nginx`. The installer detects `dnf` or `yum` and skips packages already installed. Run `sudo ./install_packages.sh` by itself to install the original lab tools: curl, wget, vim, git, and tree.
