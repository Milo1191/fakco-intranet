# Screenshots needed for this guide

Each image in the README maps to a shot below. Capture from a clean
test environment where possible. **Redact before publishing:** blur or
crop out real domain names, real usernames and email addresses, user
IDs, and any internal hostnames. The guide uses placeholders
(`<your-okta-org>`, `corp.example.com`) in text — screenshots should
match that spirit.

| File | Screen to capture | What must be visible |
| --- | --- | --- |
| `images/01-ad-ous.png` | Active Directory Users and Computers | Department OUs (Finance, HR, IT, Sales) with users inside |
| `images/02-okta-add-ad.png` | Okta Admin → Directory → Directory Integrations → Add Directory | Active Directory option selected |
| `images/03-agent-installed.png` | Okta directory integration → Agents | Agent registered and connected |
| `images/04-import-settings.png` | Directory integration → Import settings | OUs selected, username format, attribute mappings |
| `images/05-import-results.png` | Import results after "Import Now" | Users imported, any failures listed |
| `images/06-user-profile.png` | Okta Directory → People → one imported user → Profile | Department, title, manager filled in from AD |
| `images/07-deactivated-user.png` | Okta Directory → People → test user | Status Deactivated after the AD disable |

## Tips

- Capture at a normal browser width; avoid ultra-wide screenshots.
- One idea per image — crop tight to the panel being described.
- If a screen contains a real username or email, blur it rather than
  cropping it out if the surrounding context matters.
- Name files exactly as listed so the README links work.
