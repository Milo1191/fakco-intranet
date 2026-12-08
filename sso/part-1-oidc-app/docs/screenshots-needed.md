# Screenshots needed for this guide

Each image in the README maps to a shot below. Capture from a clean
test org/account where possible. **Redact before publishing:** blur or
crop out real org URLs, real email addresses, user IDs, client secrets,
and IP addresses. The guide uses placeholders (`<your-okta-org>`,
`<your-domain>`) in text — screenshots should match that spirit.

| File | Screen to capture | What must be visible |
| --- | --- | --- |
| `images/01-okta-create-app.png` | Okta Admin → Applications → Create App Integration | OIDC - OpenID Connect, Web Application selected |
| `images/02-okta-redirect-uri.png` | Okta app → General → Sign-in redirect URIs | The `https://<team-domain>/cdn-cgi/access/callback` entry |
| `images/03-okta-groups-claim.png` | Okta app → Sign On → OpenID Connect ID Token → Add Claim | Claim name `group2`, Expression value with `.![profile.name]` |
| `images/04-okta-token-preview.png` | Okta app → Sign On → Token Preview | The `group2` claim returning a group name for the test user |
| `images/05-cloudflare-add-idp.png` | Zero Trust → Settings → Authentication → Add identity provider | Okta selected, account URL / Client ID fields |
| `images/06-cloudflare-oidc-claims.png` | Zero Trust → Okta provider → Edit → OIDC Claims | The `group2` custom claim added |
| `images/07-cloudflare-access-app.png` | Zero Trust → Access → Applications → Add application | Self-hosted selected, application domain, Allow policy |
| `images/08-cloudflare-worker-deploy.png` | Workers & Pages → Worker editor | Pasted worker code, Deploy button |
| `images/09-finished-page.png` | The live app in a browser | "OIDC App is live", signed-in email, Group line |

## Tips

- Capture at a normal browser width; avoid ultra-wide screenshots.
- One idea per image — crop tight to the panel being described.
- If a screen contains a secret or a real user email, blur it rather
  than cropping it out if the surrounding context matters.
- Name files exactly as listed so the README links work.
