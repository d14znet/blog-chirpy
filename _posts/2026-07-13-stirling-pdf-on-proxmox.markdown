---
layout: post
title:  "Stirling PDF on Proxmox"
date:   2026-07-13 22:18:00 +0200
categories: how-to docker proxmox
tags: ["docker", "proxmox"]
---

The best thing about my job is being surrounded by colleagues that inspire you with tiny, nifty projects. This is one of them.

Using [Kwellkorn's post](https://kwellkorn.de/2026/04/08/stirling-pdf-der-neue-weg/) as reference, I'll install a Stirling PDF instance as LXC container on my homelab.

* Use ProxMox Script for installation, select advanced installation if you want to customize the installation settings: ```bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/stirling-pdf.sh)"```
* I ran into a package dependency problem while installing, but could resolve it choosing option 4 (repair and re-run install):

![Choose option 4 to resolve apt dependency problem while installing](assets/img/stirling-apt-dependency-error.png)

* You should be able to access Stirling PDF on <container-IP>:8080. If your container is also running behind a reverse proxy, remember to set up forwarding accordingly. This will imply setting the following variable on ```/opt/Stirling-PDF/.env``` : ```SYSTEM_PUBLIC_URL=http://<container-FQDN>``` as well as setting up a proxy redirect **AND** allowing WebSocket Support!

```console
client_max_body_size 500M;

# Explicitly pass the original host header during redirects
proxy_redirect http://<container-IP>:8080/ /;
proxy_set_header X-Forwarded-Host $host;

# Force a clean redirect to login if the app drops the connection at root
error_page 401 403 404 = @redirectToLogin;
```

* Login into Stirling PDF and start customizing it!
* You can also use your **Reverse Proxy to terminate SSL Connections** to the host. In that case, generate a certificate and edit your config files / proxy settings accordingly:
    * Generate and upload your certificate to your proxy manager. Remember to toggle advanced SSL options to avoid redirect/HSTS problems:

    ![Toggle advanced SSL options for enhanced compatibility](assets/img/stirling-ssl-proxy-config.png)

    * Adjust ```/opt/Stirling-PDF/.env```: ```SYSTEM_PUBLIC_URL=https://<container-FQDN>```
    * Adjust the proxy redirect block: [...]```proxy_redirect https://<container-IP>:8080/ /;```[...]


> When logged into your Proxmox Server via SSH, you can jump into your LXC container by simply typing ```pct enter <container-ID>```. Something new I learnt today.
{: .prompt-info }

That's all! Remember to change the default password, enable MFA and check out the [documentation](https://docs.stirlingpdf.com/) for more information and download links for Desktop Clients.
