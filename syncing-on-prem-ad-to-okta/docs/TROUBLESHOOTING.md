# Troubleshooting

## 1. The agent shows offline

- The agent makes an **outbound** HTTPS connection to your Okta org.
  Check the DC can reach `https://<your-okta-org>` in a browser.
- Check the proxy settings on the server if your network uses one.
- Restart the Okta AD Agent service on the DC and watch for errors in
  the agent logs.
- Confirm the agent registered to the right Okta org — a typo in the org
  URL during setup is easy to miss.

## 2. Import runs but brings in 0 users

- Check the OUs selected in the import settings. If you picked an OU
  with no users, nothing imports.
- Confirm the agent's service account has read access to those OUs.
- Make sure you are looking at the right directory integration — it is
  easy to configure one and run the import on another.

## 3. One user fails to import

- Open the import results and read the error for that user instead of
  re-running the whole import.
- Usual causes: missing email address, a UPN that is duplicated or
  badly formed, or required attributes left blank in AD.
- Fix the source data in AD, then re-import. Do not fix it in Okta —
  the next import will overwrite it.

## 4. Users are stuck Staged

- Staged is normal for a fresh import. Users become Active when you
  activate them or when they first sign in.
- **Free-plan limit:** the Developer plan allows 10 active users.
  Staged users do not use a license, so leave test users Staged until
  you need them. If you hit the cap, deactivate a user you no longer
  need before activating another.

## 5. Groups did not import

- Groups import from the OUs you selected. If a group's OU was not
  selected, the group will not appear.
- Check the group scope and type — distribution groups and security
  groups behave differently; security groups are the ones you want for
  access control.

## 6. Disabling a user in AD did not deactivate them in Okta

- Imports run on a schedule. Wait for the next one, or run an import
  manually and check again.
- Confirm the user is in an OU that is actually being imported.
- Check the import results for errors on that user.

## 7. Delegated authentication fails

- Delegated auth checks the password against AD at sign-in, so the
  agent must be online and the DC reachable at that moment.
- It cannot run together with password push — turn one of them off.
- The user must be Active in Okta, not Staged, to sign in.

## 8. One change at a time

If you change the OUs, the mappings, and the agent all at once, you
will not know which one fixed it. Change one thing, run an import, read
the results, then move on.
