# Vireo installer

Sets up Vireo, Invidious and a Cloudflare tunnel in a Proxmox container you already have (101 by default). Run in the Proxmox host's shell:

```bash
curl -fsSL https://raw.githubusercontent.com/max5038/vireo-deploy/main/vireo-deploy.sh -o /root/vireo-deploy.sh && bash /root/vireo-deploy.sh
```

Options, added at the end: `--ct 101`, `--domain video.example.com`, `--port 8480`. Running it again updates Vireo.

`cloudflared` must be signed in inside the container. Video plays on the home network only; the public address carries everything else.
