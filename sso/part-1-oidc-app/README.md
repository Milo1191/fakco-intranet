# SSO Part 1: OIDC App — Okta + Cloudflare Access + Worker

*Part 1 of the fakco-intranet lab series: build a connected OIDC app.*

A visual, step-by-step walkthrough. By the end you will have a small app
that only lets in people who sign in with Okta, and proves their group
membership made it all the way through to the app.

No code to clone. You build every piece yourself, in your own Okta org
and your own Cloudflare account, following the screenshots.

```
User → Cloudflare Access → Okta sign-in → Access token → Your app
```

## What you will build

A page that says:

```
OIDC App is live
You signed in as you@example.com
Group: Your-Group-Name
```

That one line — the group — is the whole lesson. Getting the login
working is the easy half. Getting the group from Okta, through Cloudflare,
and into your app is the part that trips everyone up. This guide shows
you exactly where each piece lives.

## What you need before you start

- A Cloudflare account (free tier works) with a domain on Cloudflare.
- An Okta org — the free Developer edition works.
- A group in Okta with at least one test user in it.

## The walkthrough

### Part 1 — Okta: create the OIDC app

![Okta — create app integration](images/01-okta-create-app.png)

1. In the Okta Admin Console, go to **Applications → Create App
   Integration**.
2. Choose **OIDC - OpenID Connect**, then **Web Application**.
3. Name it something clear, like `Cloudflare Web App`.

![Okta — sign-in redirect URI](images/02-okta-redirect-uri.png)

4. Set the **Sign-in redirect URI** to your Cloudflare Access callback.
   This is the address Cloudflare sends the user back to after login:

   ```
   https://<your-team-domain>/cdn-cgi/access/callback
   ```

   Your team domain looks like `your-team.cloudflareaccess.com`. You
   find it in Zero Trust → Settings → General.

5. Save, and note the **Client ID** and **Client secret** — Cloudflare
   needs them in Part 3.
6. Assign people or groups to the app under **Assignments**. Anyone not
   assigned cannot sign in.

### Part 2 — Okta: add a groups claim

This is what makes the group show up on the page later.

![Okta — add groups claim](images/03-okta-groups-claim.png)

1. In the app, go to **Sign On → OpenID Connect ID Token** and add a
   claim.
2. Name it `group2` (any name works — remember it, Cloudflare needs the
   same name later).
3. Set the value type to **Expression** and use an expression that
   returns group names, for example groups whose names start with a
   prefix:

   ```
   user.getGroups({'group.type': {'APP_GROUP'}}, {'group.profile.name': 'FS', 'operator': 'STARTS_WITH'}).![profile.name]
   ```

   Three things that matter here:

   - `APP_GROUP` is the type for groups synced in from Active Directory.
     Groups created inside Okta are `OKTA_GROUP`. Use the type that
     matches your groups.
   - The `.![profile.name]` at the end is required. Without it the claim
     saves but comes back empty.
   - Include it in the **ID token**, **Always**.

![Okta — Token Preview showing the group](images/04-okta-token-preview.png)

4. Prove it works before touching Cloudflare: open **Token Preview**,
   pick a user who is in a matching group, and confirm the claim returns
   names:

   ```json
   "group2": ["test_FS_Sales"]
   ```

   If Token Preview is empty, the problem is here in Okta — fix it now,
   because nothing downstream can fix it.

### Part 3 — Cloudflare: add Okta as an identity provider

![Zero Trust — add Okta identity provider](images/05-cloudflare-add-idp.png)

1. In Cloudflare, go to **Zero Trust → Settings → Authentication**.
2. Add an identity provider of type **Okta**.
3. Fill in your Okta account URL (`https://<your-okta-org>`), plus the
   Client ID and Client secret from Part 1.
4. Save and test the connection.

### Part 4 — Cloudflare: tell it to pull the groups claim

This is the step everyone misses. Cloudflare does **not** copy your
Okta groups into its Access token by itself. You have to ask for the
claim.

![Zero Trust — OIDC claims on the Okta provider](images/06-cloudflare-oidc-claims.png)

1. Go to **Zero Trust → Settings → Authentication → your Okta provider
   → Edit**.
2. Find **OIDC Claims** and add a custom claim:
   - **Name:** `group2` — same name Okta sends, keeps it simple.
   - **Claim:** `group2`.
3. Save.

Cloudflare now puts the group under `custom` in the Access token it
issues:

```json
"custom": { "group2": ["test_FS_Sales"] }
```

### Part 5 — Cloudflare: create the Access application

![Zero Trust — create Access application](images/07-cloudflare-access-app.png)

1. Go to **Zero Trust → Access → Applications → Add an application**.
2. Choose **Self-hosted**.
3. **Application domain:** your domain, e.g. `app.example.com`.
4. Add a policy — for example **Allow** with an Include rule for your
   email domain or specific users.
5. Make sure the policy uses your Okta identity provider.
6. Save.

### Part 6 — Cloudflare: deploy the Worker

The Worker is a tiny page that reads the Access token and shows who
signed in and which group they are in. The full code is in
[docs/appendix-worker-code.md](docs/appendix-worker-code.md) — copy it,
paste it into a new Worker in the Cloudflare dashboard (Workers & Pages
→ Create), and deploy.

![Workers — paste the code and deploy](images/08-cloudflare-worker-deploy.png)

Then attach your custom domain to the Worker (Settings → Domains), the
same domain you used in Part 5.

### Part 7 — Test it

![The finished page showing the signed-in user and group](images/09-finished-page.png)

1. Open a private/incognito window and go to `https://<your-domain>`.
2. You should be redirected to Okta, sign in, and land back on the app.
3. The page should show your email and your group.

If the group line says "no group info in token", the login chain works
but the claim is not flowing. Work through
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — it shows you how to
decode the real token and find exactly which link in the chain is broken.

## How the pieces fit

| Piece | Job |
| --- | --- |
| Okta app | Authenticates the user, sends the group in a claim. |
| Cloudflare Access | Front door. Enforces the policy, issues the Access token. |
| OIDC claims setting | Tells Cloudflare to copy the Okta group claim into its token. |
| Worker | Reads the token, displays email and group. |

## More detail

- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — decode the token
  and find where the group got lost.
- [docs/appendix-worker-code.md](docs/appendix-worker-code.md) — the
  Worker code to paste in Part 6.
- [docs/screenshots-needed.md](docs/screenshots-needed.md) — shot list
  for this guide (for contributors).

## License

MIT — do what you want with it, just keep the license notice.
