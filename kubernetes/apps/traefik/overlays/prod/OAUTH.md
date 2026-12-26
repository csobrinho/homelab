# Forward auth: oauth2-proxy (Google OAuth on websecure-ext)

Config lives in `rules/middleware-auth-forward.properties`. oauth2-proxy can't skip auth by host, so
the middleware is attached per route: every IngressRoute route on `websecure-ext` must list
`traefik/middleware-auth-forward` as its first middleware. The `ingressroute-auth-forward`
ValidatingAdmissionPolicy rejects routes that don't, except the exact hosts it exempts. Requests
from `OAUTH2_PROXY_TRUSTED_IPS` (LAN, pods) skip login, since route middlewares also run on
`websecure`. Google OAuth redirect URI: `https://auth.sobrinho.pt/oauth2/callback`.

Create the oauth secret (`secret` is the cookie secret: 16, 24 or 32 bytes):

```
kubectl -n traefik create secret generic middleware-auth-forward-secret \
  --from-literal="google-client-id=xxxxxxxxxx" \
  --from-literal="google-client-secret=xxxxxxxxxx" \
  --from-literal="secret=$(openssl rand -hex 16)" \
  --from-literal="whitelist=email1@gmail.com,email2@gmail.com"
```
