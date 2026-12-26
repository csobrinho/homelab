# Forward auth: Tinyauth (Google OAuth on websecure-ext)

Global config lives in `rules/middleware-auth-forward.properties`; each auth exemption is one
`rules/middleware-auth-forward-apps-<name>.properties` file, listed in the
`middleware-auth-forward-config` generator. Exemptions only come from there:
`TINYAUTH_LABELPROVIDER=none` ignores Ingress annotations. Google OAuth redirect URI:
`https://auth.sobrinho.pt/api/oauth/callback/google`.

Create the oauth secret:

```
kubectl -n traefik create secret generic middleware-auth-forward-secret \
  --from-literal="google-client-id=xxxxxxxxxx" \
  --from-literal="google-client-secret=xxxxxxxxxx" \
  --from-literal="whitelist=email1@gmail.com,email2@gmail.com"
```
