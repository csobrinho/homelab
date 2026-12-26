# Tinyauth (Google OAuth on websecure-ext)

Config lives in `rules/tinyauth.properties`. Auth exemptions (`TINYAUTH_APPS_*_PATH_ALLOW`) only
go there: `TINYAUTH_LABELPROVIDER=none` ignores Ingress annotations. Google OAuth redirect URI:
`https://auth.sobrinho.pt/api/oauth/callback/google`.

Create the oauth secret:

```
kubectl -n traefik create secret generic middleware-auth-forward-secret \
  --from-literal="google-client-id=xxxxxxxxxx" \
  --from-literal="google-client-secret=xxxxxxxxxx" \
  --from-literal="whitelist=email1@gmail.com,email2@gmail.com"
```
