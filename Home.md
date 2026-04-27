# Scratch Built OIDC SSO Demo

https://github.com/user-attachments/assets/bd43abca-537c-4d5d-9ae1-df1ec05362a9

## Source Files

**OIDC Endpoints**

| Endpoint | Source File |
|---|---|
| OIDC Discovery `/.well-known/openid-configuration` | [app/routes/[.]well-known.openid-configuration.tsx](../blob/main/app/routes/%5B.%5Dwell-known.openid-configuration.tsx) |
| JWKS `/.well-known/jwks.json` | [app/routes/[.]well-known.jwks[.]json.tsx](../blob/main/app/routes/%5B.%5Dwell-known.jwks%5B.%5Djson.tsx) |
| Authorization `/authorize` | [app/routes/authorize.tsx](../blob/main/app/routes/authorize.tsx) |
| Token `/token` (POST) | [app/routes/token.tsx](../blob/main/app/routes/token.tsx) |
| UserInfo `/userinfo` | [app/routes/userinfo.tsx](../blob/main/app/routes/userinfo.tsx) |
| Login UI `/login` | [app/routes/login.tsx](../blob/main/app/routes/login.tsx) |
| End Session `/logout` | [app/routes/logout.tsx](../blob/main/app/routes/logout.tsx) |

**Core Files**

| File | Role |
|---|---|
| [app/lib/oidc.server.ts](../blob/main/app/lib/oidc.server.ts) | OIDC helpers — ID token / access token construction |
| [app/lib/keys.server.ts](../blob/main/app/lib/keys.server.ts) | RSA key-pair generation and JWKS export |
| [app/lib/store.server.ts](../blob/main/app/lib/store.server.ts) | In-memory authorization code and profile store |
| [app/lib/session.server.ts](../blob/main/app/lib/session.server.ts) | Remix session management |
| [app/lib/admin-api.server.ts](../blob/main/app/lib/admin-api.server.ts) | Shopify Admin API helpers (GID → email, customer update) |

See [README](../blob/main/README.md) and [ARCHITECTURE.md](../blob/main/ARCHITECTURE.md) for setup and technical details.

## Shopify References

| Topic | Link |
|---|---|
| Custom SSO for New Customer Accounts (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts/custom-sso |
| New Customer Accounts overview (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts |

---

# Custom Login Page for OIDC Demo

https://github.com/user-attachments/assets/d8c95029-a021-49e2-bbb9-693a862bcebe

## Source Files

| File | Description |
|---|---|
| [theme/custom_liquid_for_custom_login_page.liquid](../blob/main/theme/custom_liquid_for_custom_login_page.liquid) | Custom Liquid block — renders a registration form (logged-out) or a welcome screen (logged-in) |
| [theme/header_liquid_for_custom_login_page.liquid](../blob/main/theme/header_liquid_for_custom_login_page.liquid) | Header section snippet — three variants for redirecting the account icon |

See [theme/README.md](../blob/main/theme/README.md) for setup and implementation details.

## Shopify References

| Topic | Link |
|---|---|
| Login with Shopify themes (Developer Docs) | https://shopify.dev/docs/storefronts/themes/login |
| New Customer Accounts overview (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts |
| Hydrogen with Account Component — BYOS (Developer Docs) | https://shopify.dev/docs/storefronts/headless/bring-your-own-stack/hydrogen-with-account-component |

---

# Redirect-Only Customization Demo

https://github.com/user-attachments/assets/13fa7853-f167-43f9-8488-9ac852bce80e

## Source Files

| File | Description |
|---|---|
| [theme/header_liquid_for_custom_login_page.liquid](../blob/main/theme/header_liquid_for_custom_login_page.liquid) | Header section snippet — variant 3: standard login UI with custom `return_to` redirect |

See [theme/README.md](../blob/main/theme/README.md) for setup and implementation details.

## Shopify References

| Topic | Link |
|---|---|
| Login with Shopify themes (Developer Docs) | https://shopify.dev/docs/storefronts/themes/login |
| New Customer Accounts overview (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts |
