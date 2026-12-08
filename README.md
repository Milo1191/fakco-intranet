# FACO — a fake enterprise you can build yourself

FACO is a fictional company with a real identity setup. Build it yourself,
in your own environment, and learn enterprise IAM by running it — not by
reading about it.

Every guide in this repo is a walkthrough with screenshots, not a code
dump. You build each piece yourself and prove it works before moving on.

## The layout

```mermaid
flowchart TB
    subgraph OnPrem["On-prem — FACO HQ"]
        AD["Active Directory<br/>fakco.lab<br/>Finance / HR / IT / Sales"]
        DC["Domain Controller<br/>+ Okta AD Agent"]
        AD --- DC
    end
    subgraph Okta["Okta — Identity Provider"]
        DIR["Directory<br/>Users • Groups"]
        POL["Sign-on Policies<br/>MFA"]
        PROV["Provisioning<br/>SCIM • JIT"]
    end
    DC -->|"AD Agent sync<br/>(one-way)"| DIR
    subgraph Apps["Applications"]
        OIDC["OIDC App<br/>Cloudflare Worker + Access"]
        SAML["SAML App<br/>JIT provisioning"]
        SCIM["SCIM App<br/>Lifecycle sync"]
        SAML2["SAML App 2<br/>Group mapping"]
    end
    DIR --> POL
    POL --> OIDC
    POL --> SAML
    POL --> SAML2
    PROV --> SCIM
    DIR --> PROV
    SAML -.->|"JIT: user created<br/>on first login"| DIR
    SCIM -.->|"SCIM: create / update<br/>/ deactivate"| DIR
```

The idea: one company, one directory, one identity provider, and a
handful of apps that each use identity differently. If you can run FACO,
you understand how enterprise SSO and provisioning actually fit together.

## What is in this repo

| Area | Guide | What you build |
| --- | --- | --- |
| SSO | [sso/part-1-oidc-app](sso/part-1-oidc-app/) | A Cloudflare Worker behind Zero Trust Access with Okta as the identity provider, proving group membership flows through to the app. |
| Directory sync | [syncing-on-prem-ad-to-okta](syncing-on-prem-ad-to-okta/) | On-prem Active Directory synced one-way into Okta with the AD Agent. |

## The phases

Build in order. Each phase ends with a proof — something you can see
working — before you move on.

### Phase 0 — Foundation

Set up the company itself: the AD forest (`fakco.lab`), department OUs,
users, and security groups. This is the source of truth everything else
reads from.

### Phase 1 — Directory sync ✅

Sync on-prem AD into Okta with the AD Agent.
**Guide:** [syncing-on-prem-ad-to-okta](syncing-on-prem-ad-to-okta/)
**Proof:** disable a test user in AD and watch Okta deactivate them.

### Phase 2 — SSO with OIDC ✅

Put an app behind Cloudflare Access with Okta as the identity provider,
and prove the group claim makes it all the way through to the app.
**Guide:** [sso/part-1-oidc-app](sso/part-1-oidc-app/)
**Proof:** the app page shows your group, e.g. `Group: test_FS_Sales`.

### Phase 3 — SSO with SAML + JIT (planned)

A second app that signs in with SAML instead of OIDC, with
just-in-time provisioning: the first time a user signs in, their account
is created in the app automatically from the SAML assertion — no manual
account creation, no import.

**Proof:** a brand-new user signs in once and lands in the app with an
account that did not exist five minutes earlier.

### Phase 4 — SCIM provisioning (planned)

A third app that Okta manages over its whole lifecycle with SCIM: Okta
creates the account when the user is assigned, updates it when their
department changes, and deactivates it when they are unassigned or leave.

**Proof:** move a user to a different department in AD, sync it, and
watch the app account update. Unassign them and watch it deactivate.

### Phase 5 — Policies and access (planned)

- Sign-on policies per app and per group.
- MFA: who has to use it, and when.
- Group mapping: AD groups → Okta groups → app roles, and what happens
  when the mapping is wrong.
- A second SAML app that only works when the group mapping is right.

### Phase 6 — MFA and Conditional Access (planned)

- MFA enrollment for everyone — and what happens when someone loses
  their factor.
- Phishing-resistant options where they fit.
- Conditional Access policies: per group, per app, per risk level, per
  location.
- Sign-in frequency and session controls.

**Proof:** a user with no MFA enrolled gets blocked at sign-in; a
sign-in from outside the usual location triggers step-up
authentication.

### Phase 7 — Detection (planned)

- Reading the sign-in logs and the System Log like an investigator.
- Risky sign-ins: impossible travel, unfamiliar locations, password
  spray patterns.
- Alerting on the identity changes that matter: admin role grants,
  group membership changes, MFA resets.
- Building a detection: alert when someone grants themselves privileged
  access.

**Proof:** trigger a risky sign-in and watch the alert fire — then
trace it back through the logs to the exact event.

### Phase 8 — Joiner, Mover, Leaver (planned)

- Joiner: a new hire in AD flows to Okta and gets birthright access
  automatically.
- Mover: a department change moves access — new department access
  granted, old access removed.
- Leaver: disable in AD, revoke sessions, remove app access —
  everywhere, at once.

**Proof:** a mover keeps only their new department's access; a leaver
cannot sign in anywhere, and their sessions are dead.

### Phase 9 — Break-it labs (planned)

Deliberate breakage, so learners practice troubleshooting the way it
actually happens:

- The group claim is missing from the token — find where it got lost.
- The AD Agent goes offline — nothing syncs and nobody knows why.
- A user fails to import — read the error instead of re-running.
- The free-plan license cap is hit — who stays Staged and who gets in.
- Broker mode is on — the tile flow breaks in a confusing way.
- Delegated auth and password push are both on — sign-in fails.
- MFA fatigue: an attacker spams push approvals — does anyone approve?
- A Conditional Access policy accidentally excludes the admin group.
- A mover keeps their old department's access — a toxic combination
  nobody notices.
- A detection alert fires and nobody is watching.

Each lab states the symptom and nothing else. The fix is yours to find,
starting from the token or the import results — never by guessing.

### Phase 10 — Capstone: run FACO end to end (planned)

Put all of Phases 0–9 together and run the company: a new hire joins,
moves departments, gets MFA and Conditional Access, triggers a detection,
and leaves — with everything working.

**Proof:** the full lifecycle runs without a manual fix anywhere.

## Phases 11–20 — Advanced IAM: governance, PKI, and privileged access (planned)

The deeper IAM ground — the stuff that separates an admin from an
engineer:

- Access certifications: managers and owners review who has access,
  and prove it.
- PKI and certificate lifecycle: AD CS, issuing and revoking
  certificates, certificate-based authentication, and what happens when
  a cert expires.
- Privileged access management: vaulting admin credentials, session
  recording, and least privilege for the people who hold the keys.
- Just-in-time admin: standing access goes away — admins elevate for a
  task, for a limited time, with approval and an audit trail.
- Secrets management: where apps and services keep their credentials,
  and how they rotate.
- Workload identity: service accounts, managed identities, and apps
  talking to apps without a human password in the middle.
- Identity governance: entitlement management, separation of duties,
  and proving the right people have the right access.
- Directory health: finding and cleaning up the orphans, the stale
  groups, and the direct access that should not exist.

## Phases 21–30 — The Azure Entra level (planned)

The same company, rebuilt bigger on Microsoft Entra ID. Entra ID
replaces Okta as the identity provider, and every phase from 0–9 gets
its enterprise-scale counterpart:

- Hybrid identity: AD Connect syncing on-prem AD to Entra ID.
- Entra enterprise apps with SAML and OIDC, and SCIM provisioning from
  Entra.
- Conditional Access in Entra, including risk-based policies.
- Identity Protection and risky sign-in detection.
- Privileged Identity Management (PIM) for just-in-time admin access.
- Access reviews and entitlement management.
- Detection with Microsoft Sentinel, built on the Entra sign-in logs.
- Joiner, mover, leaver at enterprise scale, with lifecycle workflows.

## Phases 31+ — Automation (planned)

Once the company works by hand, make it run itself:

- Lifecycle automation: joiner, mover, leaver flows that run without a
  ticket.
- Provisioning and deprovisioning driven by HR and directory changes.
- Certificate renewal and secrets rotation on a schedule, not a memory.
- Detection response: an alert fires, and the response starts
  automatically.
- Infrastructure as code: the whole FACO setup described in Terraform
  and PowerShell, so it can be rebuilt from scratch.

Same ground rules: build it yourself, prove each phase, placeholders
instead of real values.

## Who this is for

Anyone learning IAM hands-on: students, career changers, and engineers
who want a lab that behaves like a real company instead of a toy demo.
If you can build FACO, you can explain SSO, SAML, OIDC, SCIM, JIT, and
directory sync from experience, not from slides.

## Ground rules

- **Build it yourself.** The guides walk you through every step with
  screenshots. Nothing here is a script you run blind.
- **Use placeholders.** Every guide uses `<your-okta-org>` and example
  domains instead of real values, so nothing in this repo is tied to
  anyone's real company.
- **Prove each phase.** If you cannot show the proof step working, do
  not move on — the next phase builds on it.

## License

MIT — do what you want with it, just keep the license notice.
