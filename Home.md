# Scratch Built OIDC SSO Demo

This sample implements an **OpenID Connect (OIDC) Identity Provider** from scratch using Node.js + Remix, for testing Shopify's [Customer Account SSO](https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts/custom-sso) integration.

https://github.com/user-attachments/assets/bd43abca-537c-4d5d-9ae1-df1ec05362a9

## OIDC Endpoints

| Endpoint | Source File |
|---|---|
| OIDC Discovery `/.well-known/openid-configuration` | [app/routes/[.]well-known.openid-configuration.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/%5B.%5Dwell-known.openid-configuration.tsx) |
| JWKS `/.well-known/jwks.json` | [app/routes/[.]well-known.jwks[.]json.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/%5B.%5Dwell-known.jwks%5B.%5Djson.tsx) |
| Authorization `/authorize` | [app/routes/authorize.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/authorize.tsx) |
| Token `/token` (POST) | [app/routes/token.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/token.tsx) |
| UserInfo `/userinfo` | [app/routes/userinfo.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/userinfo.tsx) |
| Login UI `/login` | [app/routes/login.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/login.tsx) |
| End Session `/logout` | [app/routes/logout.tsx](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/routes/logout.tsx) |

Core OIDC logic (JWT signing with RS256, key generation, token building) lives in:

| File | Role |
|---|---|
| [app/lib/oidc.server.ts](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/lib/oidc.server.ts) | OIDC helpers — ID token / access token construction |
| [app/lib/keys.server.ts](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/lib/keys.server.ts) | RSA key-pair generation and JWKS export |
| [app/lib/store.server.ts](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/lib/store.server.ts) | In-memory authorization code store |
| [app/lib/session.server.ts](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/app/lib/session.server.ts) | Remix session management |

> **Authentication is intentionally dummy** — any email and password are accepted. This is a testing tool only.

## Shopify References

| Topic | Link |
|---|---|
| Custom SSO for New Customer Accounts (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts/custom-sso |
| New Customer Accounts overview (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts |

---

# Custom Login Page for OIDC Demo

This sample shows how to build a **branded login/registration page** inside a Shopify theme, using the New Customer Accounts `/customer_authentication/login` endpoint with pre-filled hints — without touching the OIDC provider.

https://github.com/user-attachments/assets/d8c95029-a021-49e2-bbb9-693a862bcebe

## Source Files

| File | Description |
|---|---|
| [theme/custom_liquid_for_custom_login_page.liquid](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/theme/custom_liquid_for_custom_login_page.liquid) | Custom Liquid block — renders a registration form (logged-out) or a welcome screen (logged-in) |
| [theme/header_liquid_for_custom_login_page.liquid](https://github.com/shopify-apac-ts/open_id_connect_sso_sample/blob/main/theme/header_liquid_for_custom_login_page.liquid) | Header section snippet — three variants for redirecting the account icon |

## How It Works

1. The **header snippet** redirects the account icon to `/pages/custom-login-page` (a theme page).
2. The **Custom Liquid block** checks `{% if customer %}`:
   - **Logged in** → shows the customer's name, email, and links to their profile and logout.
   - **Not logged in** → shows a registration form.
3. On form submit, JavaScript redirects to `/customer_authentication/login` with:
   - `login_hint` — pre-fills the email in the New Customer Accounts flow
   - `login_hint_mode=submit` — auto-advances past the email entry step
   - `return_to` — brings the customer back to `/pages/custom-login-page` after login/signup

> **Prerequisite**: The store must have **New Customer Accounts** enabled. The `/customer_authentication/login` endpoint is only available when New Customer Accounts is active.

## Shopify References

| Topic | Link |
|---|---|
| Login with Shopify themes (Developer Docs) | https://shopify.dev/docs/storefronts/themes/login |
| New Customer Accounts overview (Help Center) | https://help.shopify.com/en/manual/customers/customer-accounts/new-customer-accounts |
| Hydrogen with Account Component — BYOS (Developer Docs) | https://shopify.dev/docs/storefronts/headless/bring-your-own-stack/hydrogen-with-account-component |
