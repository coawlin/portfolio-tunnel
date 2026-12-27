# portfolio-tunnel

Puts my self-hosted portfolio on the internet through [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), with no open ports at home. The website and its AI backend are in [ai-portfolio](https://github.com/coawlin/ai-portfolio), and both run on k3s on a mini PC.

**Live:** https://beta.coawlin.dev

## How a visit gets there
```
visitor ── HTTPS ──> Cloudflare ── tunnel ──> cloudflared ──> Traefik ──┬─ /api ──> portfolio-api
                                              └────────── k3s ──────────┴─ /    ──> portfolio-web
```
`cloudflared` connects out to Cloudflare and visits come back over that connection, so the router forwards nothing.

## Files
| File | What it does |
|---|---|
| `cloudflared.yaml` | Runs the connector as a non-root user with a read-only filesystem. It restarts after a minute without a connection. |
| `beta-ingress.yaml` | Sends `beta.coawlin.dev` to the app and asks search engines not to list it. |
| `www-ingress.yaml` | Redirects `www.coawlin.dev` to `coawlin.dev`. |
| `kustomization.yaml` | Applies everything with one command. |

## Set it up
You need k3s with [ai-portfolio](https://github.com/coawlin/ai-portfolio#deploy-to-k3s) deployed, and a domain on Cloudflare.

1. In Cloudflare, open **Networking > Tunnels**, create a tunnel and copy its token.
2. Store the token in the cluster. This asks for it without showing it or saving it in the shell history:

   ```bash
   kubectl create namespace cloudflared
   read -rsp 'Paste the tunnel token, then press Enter: ' T
   printf %s "$T" | kubectl -n cloudflared create secret generic tunnel-token --from-file=token=/dev/stdin; unset T
   ```

3. Start the tunnel from this folder:

   ```bash
   kubectl apply -k .
   kubectl -n cloudflared rollout status deploy/cloudflared
   ```

4. On the tunnel's **Routes** tab, add a published application with your hostname and the service URL `http://traefik.kube-system.svc.cluster.local:80`. The site is public from this moment.

A domain that already has a website can't be added while its old DNS record exists. Write the record down, delete it, and add the published application straight away. To go back, remove the published application and its DNS record, and add the old record again.

To take it offline: `kubectl -n cloudflared scale deploy/cloudflared --replicas=0`

## Security
- The token exists only as a Kubernetes secret and is never committed. If it leaks, replace it in Cloudflare.
- The API limits messages per visitor using the address Cloudflare puts in `CF-Connecting-IP`. Through the tunnel, requests that try to set that header themselves are refused by Cloudflare. Anyone who can reach Traefik directly could fake it, so ports 80 and 443 stay closed on the router.
