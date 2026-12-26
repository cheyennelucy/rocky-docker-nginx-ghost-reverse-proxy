# Ghost on Docker Behind an Nginx Reverse Proxy (Rocky Linux)

I built a two-server lab where a **Ghost** blog runs in a Docker container on one Rocky Linux VM and is published through an **Nginx reverse proxy** on a second Rocky Linux VM. Users browse to the proxy at `http://10.10.229.10/blog`, and Nginx forwards the request to the container.

**Skills shown:** Linux administration over SSH, Docker CE installation and containers, Nginx installation and reverse-proxy configuration, SELinux and firewalld management, reading access and error logs.

## Architecture

```mermaid
flowchart LR
    C[Client browser<br/>Ubuntu VM, Firefox] -->|HTTP 80 /blog| N[Rocky 8 Nginx VM<br/>10.10.229.10<br/>reverse proxy]
    N -->|proxy_pass :3001| D[Rocky 8 Docker VM<br/>10.10.229.11<br/>Ghost container]
    F[Firewall VM<br/>10.10.229.1] --- N
    F --- D
```

| System | OS | Role | IP address |
| --- | --- | --- | --- |
| Firewall / gateway | Firewall VM | Router, DNS and gateway for the lab network | 10.10.229.1 |
| Rocky8-Nginx | Rocky Linux 8 | Reverse proxy | 10.10.229.10 |
| Rocky8-Docker | Rocky Linux 8 | Docker host running Ghost | 10.10.229.11 |
| Ubuntu client | Ubuntu | SSH jump point and browser used for testing | 10.10.229.12 |

Network: `10.10.229.0/24`, gateway and DNS `10.10.229.1`.

## Part 1: Docker host and Ghost container

1. Connected to the Docker VM with SSH and set its hostname with `nmtui`.
2. Installed the EPEL repository, then added the Docker CE repository and installed Docker CE.
3. Verified the install with `docker -v` and a `hello-world` container.
4. Set SELinux to `disabled` in `/etc/selinux/config`, rebooted, and confirmed with `sestatus`.
5. Started Ghost with `docker run -d --name ghost -p 3001:2368 -e url=http://10.10.229.11:3001 ghost` and confirmed it with `docker ps -a`.

![Add Docker repo](screenshots/04-add-docker-ce-repo.png)
![Install Docker CE](screenshots/05-install-docker-ce.png)
![Docker version](screenshots/06-docker-version.png)
![hello-world](screenshots/09-hello-world-test.png)
![SELinux config](screenshots/10-selinux-config-disabled.png)
![sestatus](screenshots/11-sestatus-disabled.png)
![Run Ghost](screenshots/12-run-ghost-container.png)
![docker ps](screenshots/13-docker-ps-ghost.png)

## Part 2: Nginx reverse proxy

1. Connected to the Nginx VM, installed EPEL and Nginx, then started and enabled the service.
2. Stopped and disabled `firewalld` for the lab and confirmed Nginx was `active (running)`.
3. Added a `location /blog` block that forwards traffic to the Ghost container ([full config](configs/nginx-ghost-proxy.conf)).
4. Reloaded Nginx, then stopped and removed the first Ghost container.
5. Recreated Ghost with its public URL set to the proxy path: `-e url=http://10.10.229.10/blog`, with a named volume (`-v ghost-data:/var/lib/ghost/content`) so content persists.
6. Browsed to `http://10.10.229.10/blog` from Firefox on the Ubuntu VM and confirmed Ghost loaded through the proxy.

![Stop firewalld](screenshots/15-stop-firewalld.png)
![Disable firewalld](screenshots/16-disable-firewalld.png)
![Install Nginx](screenshots/17-install-nginx.png)
![Nginx status](screenshots/18-nginx-status-active.png)
![Proxy config](screenshots/19-nginx-reverse-proxy-location-block.png)
![Reload Nginx](screenshots/20-reload-nginx.png)
![Recreate Ghost](screenshots/21-recreate-ghost-container-behind-proxy.png)

**Result:** Ghost served through the reverse proxy.

![Ghost through the proxy](screenshots/22-ghost-site-through-proxy.png)

The remaining setup screenshots (SSH client install, hostname change, EPEL, starting and enabling Docker, and the Nginx VM login) are in the `screenshots/` folder.

## Logs

I used `tail` on the proxy VM to read both Nginx logs. The access log shows client requests for `/blog` and its assets, and the error log shows the proxy's upstream connection attempts to the Ghost host.

![Access log](screenshots/23-nginx-access-log.png)
![Error log](screenshots/24-nginx-error-log.png)

## What I would do differently in production

- Keep SELinux in enforcing mode and create the proper policy for the proxy instead of disabling it.
- Keep `firewalld` running and open only ports 80 and 443 on the proxy and the container port on the Docker host, restricted to the proxy.
- Add HTTPS with a certificate, and set the Ghost `url` to the HTTPS address.
- Run Ghost with Docker Compose and a production database instead of the default SQLite file.
- Use a unique SSH key per server instead of password logins.
