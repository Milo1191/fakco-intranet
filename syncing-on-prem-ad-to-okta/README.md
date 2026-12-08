# Syncing on-prem AD to Okta

*A guide in the fakco-intranet lab series: connect your on-prem directory
to Okta.*

A visual, step-by-step walkthrough. By the end, the users and groups in
your on-prem Active Directory will flow one-way into Okta — and you will
have proved it by disabling a test user in AD and watching Okta
deactivate them.

```
On-prem AD DS → Okta AD Agent → Okta (imported users & groups)
```

## What you will build

- An Okta directory integration backed by your Active Directory.
- Users imported from your OUs, with department, title, and manager
  mapped.
- Groups imported from AD, usable for app assignments and sign-on rules.
- A one-way sync: AD is the source of truth, Okta follows it.

## What you need before you start

- A Windows Server domain controller with Active Directory Domain
  Services (AD DS) installed and a domain up and running, e.g.
  `corp.example.com`.
- An Okta org — the free Developer edition works. You need an Okta admin
  account.
- Admin rights on the domain controller.
- The domain controller needs outbound internet access to your Okta org
  (HTTPS). The agent makes an outbound connection — no inbound firewall
  holes needed.
- A test user you can safely disable later (do not test on your own
  admin account).

> **Know the free-plan limit up front:** the Okta free Developer plan
> allows **10 active users**. Imported users who have never signed in
> stay **Staged** and do not use a license. Only users you activate count
> against the 10. Plan your test users accordingly.

## The walkthrough

### Step 1 — Prepare Active Directory

![AD Users and Computers showing the OUs](images/01-ad-ous.png)

1. On the domain controller, open **Active Directory Users and
   Computers**.
2. Create an OU for each department you want to sync, e.g. `Finance`,
   `HR`, `IT`, `Sales`.
3. Create your users inside those OUs — give each one a first and last
   name, a logon name (UPN), and an email address. Okta needs the email
   and UPN to match users up.
4. Create your security groups, e.g. `FS-Finance`, `FS-HR`, `FS-IT`,
   `FS-Sales`, and add members. Groups are what you will use later for
   app assignments and sign-on rules.
5. Fill in **Department** and **Title** on the users — those map into
   Okta and make the directory actually useful.

### Step 2 — Add Active Directory in Okta

![Okta — Directory Integrations, add Active Directory](images/02-okta-add-ad.png)

1. In the Okta Admin Console, go to **Directory → Directory
   Integrations → Add Directory → Active Directory**.
2. Give it a name and confirm the import settings. Okta will offer the
   **AD Agent** download — this is the small service that runs on your
   domain controller and does the syncing.
3. Download the agent installer.

### Step 3 — Install the agent on the domain controller

![Okta AD Agent installed and registered](images/03-agent-installed.png)

1. Copy the installer to the domain controller and run it. The agent is
   **Windows-only** — it must run on a domain-joined Windows server,
   normally the DC itself.
2. During setup, enter your Okta org URL
   (`https://<your-okta-org>`) and sign in with an Okta admin account so
   the agent can register itself.
3. Back in Okta, confirm the agent shows as registered and connected
   under the directory integration. If it says offline, the DC cannot
   reach Okta — check outbound HTTPS and the proxy settings on the
   server before anything else.

### Step 4 — Configure the import

![Import settings — OUs and attribute mappings](images/04-import-settings.png)

1. In the directory integration, open **Import** settings.
2. Choose which OUs to import. Only import the OUs you prepared — do
   not import built-in OUs like `Users` or `Computers` unless you mean
   to.
3. Check the **username format** — usually the UPN, which should match
   the user's Okta username.
4. Review the **attribute mappings**. The ones that matter most:

   | AD attribute | Okta field |
   | --- | --- |
   | Distinguished name | DN |
   | mail | email |
   | objectSid | objectSid |
   | sAMAccountName | sAMAccountName |
   | userPrincipalName | userName |
   | department | department |
   | title | title |
   | manager | managerUpn |

5. Save. Imports can run on a schedule; for the lab, run one manually
   first so you can watch it.

### Step 5 — Run the import and verify

![Import results — users imported](images/05-import-results.png)

1. Run **Import Now**.
2. When it finishes, open **Directory → People** in Okta and confirm
   your users are there. New imports arrive as **Staged** — that is
   normal. They become Active when you activate them (or when they first
   sign in, depending on your setup).
3. Open one user and check the **Profile** tab: department, title, and
   manager should be filled in from AD.
4. Check **Directory → Groups**: your AD groups should be listed with
   members.

![An imported user profile in Okta](images/06-user-profile.png)

> If a user failed to import, do not re-run the whole import hoping it
> fixes itself. Open the import results, find the error for that user,
> and fix the source data in AD — usually a missing email, a duplicate
> UPN, or a bad character. Then re-import.

### Step 6 — Prove the sync: disable a test user

This is the step that proves the sync is real and one-way.

![User deactivated in Okta after AD disable](images/07-deactivated-user.png)

1. Pick your test user — never your admin account.
2. In Active Directory, **disable** the test user account.
3. Wait for the next import (or run one manually).
4. In Okta, the user should now show as **Deactivated**.

That is the proof: AD changed, Okta followed. And it only goes one way
— disabling in Okta does not disable in AD.

> **Deleting is different from disabling:** if you delete a user in AD,
> Okta only deactivates them on import — it does not delete the Okta
> profile. That is by design, so you keep the history. Clean up the
> Okta side separately if you need the account gone.

### Step 7 — Delegated authentication (optional)

By default, imported users sign in to Okta with an Okta password. If
 you want them to sign in with their **AD password** instead, turn on
**delegated authentication** on the directory integration. Okta then
checks the password against AD at sign-in time.

One rule: delegated authentication and password push cannot both be
enabled. Pick one. For a lab, delegated auth is the simpler thing to
test — sign in as a test user with their AD password and confirm it
works.

## How the pieces fit

| Piece | Job |
| --- | --- |
| Active Directory | Source of truth for users, groups, and status. |
| Okta AD Agent | Runs on the DC, reads AD, pushes changes to Okta. |
| Directory integration | Holds the connection, import settings, and mappings. |
| Import | One-way AD → Okta. Staged users cost no license until activated. |

## More detail

- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — agent offline,
  empty imports, failed users, and the license cap.
- [docs/screenshots-needed.md](docs/screenshots-needed.md) — shot list
  for this guide (for contributors).

## License

MIT — do what you want with it, just keep the license notice.
