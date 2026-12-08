# Appendix: Worker code (for Part 6 of the walkthrough)

Copy this into a new Worker in the Cloudflare dashboard (Workers &
Pages → Create → paste → Deploy). Then attach your custom domain to the
Worker under Settings → Domains.

The Worker reads the Cloudflare Access JWT from the
`Cf-Access-Jwt-Assertion` header, decodes the payload, and shows the
signed-in email and groups. It checks `payload.groups` first, then
falls back to `payload.custom.group2` — that is where Cloudflare puts
the Okta group claim once you add it as an OIDC claim (Part 4 of the
walkthrough).

```js
export default {
  async fetch(request) {
    const escapeHtml = (s) =>
      String(s)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");

    let email = "unknown";
    let groups = [];
    let note = "";

    const assertion = request.headers.get("Cf-Access-Jwt-Assertion");
    if (assertion) {
      try {
        let payloadPart = assertion.split(".")[1].replace(/-/g, "+").replace(/_/g, "/");
        while (payloadPart.length % 4) payloadPart += "=";
        const payload = JSON.parse(atob(payloadPart));
        email = payload.email || "unknown";
        if (Array.isArray(payload.groups)) groups = payload.groups;
        else if (typeof payload.groups === "string") groups = [payload.groups];
        else if (payload.custom && Array.isArray(payload.custom.group2)) groups = payload.custom.group2;
        else if (payload.custom && typeof payload.custom.group2 === "string") groups = [payload.custom.group2];
      } catch (e) {
        note = "Could not read the Access token.";
      }
    } else {
      note = "No Access token found — you may have reached this page directly instead of through Cloudflare Access.";
    }

    const groupText = groups.length
      ? groups.map(escapeHtml).join(", ")
      : "no group info in token";

    const html = `<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>OIDC App - Lab</title></head>
<body style="font-family: sans-serif; max-width: 640px; margin: 80px auto; padding: 0 20px;">
<h1>OIDC App is live</h1>
<p>You signed in as <strong>${escapeHtml(email)}</strong>.</p>
<p>Group: <strong>${groupText}</strong></p>
${note ? `<p>${escapeHtml(note)}</p>` : ""}
<p>This is a placeholder page for the lab. The real work is the login and the access policy in front of it.</p>
</body>
</html>`;
    return new Response(html, { headers: { "content-type": "text/html" } });
  }
};
```
