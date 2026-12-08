# Troubleshooting

When the group does not show up, do not guess — read the token. The chain
has three links and the token tells you exactly which one is broken.

## 1. Decode the real Access token

The token that matters is the **Cloudflare Access JWT**, not the Okta
token. Get it from the browser:

1. Sign in to the app in a private window.
2. Open DevTools → **Application → Cookies** (or Storage) and find the
   `CF_Authorization` cookie. Its value is the JWT.
3. Paste it into a JWT decoder (e.g. jwt.io) and read the payload.

What to look for:

```json
{
  "email": "user@example.com",
  "iss": "https://<your-team-domain>",
  "custom": { "group2": ["test_FS_Sales"] }
}
```

### If `custom.group2` is present but the page shows no group

The pipeline is fine — the app is not reading the right claim. The
Worker in this repo reads `payload.groups` first, then falls back to
`payload.custom.group2`. Check your Worker code reads the claim where it
actually lives in the token.

### If `custom` is missing entirely

Cloudflare is not pulling the claim from Okta. Check:

- The OIDC claim is added on the Okta identity provider integration in
  Zero Trust (Settings → Authentication → Okta → Edit → OIDC Claims).
- The claim name there matches what Okta sends (`group2`).
- You tested with a **fresh login** after saving — old sessions keep the
  old token.

### If the claim is there but empty (`"group2": []`)

Okta is sending the claim but no groups matched. Check in Okta:

- **Token Preview** for that user — if it is empty there too, the
  problem is the Okta claim, not Cloudflare.
- The group type in the expression: `APP_GROUP` for AD-synced groups,
  `OKTA_GROUP` for groups created in Okta.
- The filter actually matches the user's groups (prefix, operator).
- The `.![profile.name]` projection is in the expression — without it
  the claim saves empty.
- The user is assigned to the Okta app.

## 2. Login fails before the app loads

- **Redirect URI error at Okta:** the Cloudflare callback
  `https://<your-team-domain>/cdn-cgi/access/callback` must be in the
  Okta app's sign-in redirect URIs, exactly.
- **Access denied / policy error:** check the Access application policy —
  is the user (or their email domain) in an Allow rule, and is the Okta
  identity provider selected on the policy?
- **User not assigned in Okta:** assign the user or a group to the Okta
  app under Assignments.

## 3. The Cloudflare Access log

Zero Trust → **Logs → Access** shows each login: app, decision, user,
connection (`okta`), timestamp. It confirms the login reached Cloudflare
and which policy allowed it — but it does **not** show the token payload.
For the payload, decode the `CF_Authorization` cookie as above.

## 4. One change at a time

If you change the Okta claim, the Cloudflare OIDC claim, and the Worker
all at once, you will not know which one fixed it. Change one thing,
fresh login, decode the token, then move on.
