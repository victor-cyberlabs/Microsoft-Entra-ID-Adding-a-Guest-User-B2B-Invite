# Microsoft Entra ID: Adding a Guest User (B2B Invite)

A short, hands-on lab where I invited an external user into a Microsoft Entra ID directory as a guest.

> **Environment note:** This was done in a temporary training lab tenant. The account, tenant, and email address were disposable and have been replaced with placeholders in this repo.

## Table of Contents
- [Summary](#summary)
- [Skills Demonstrated](#skills-demonstrated)
- [Tools Used](#tools-used)
- [Repo Contents](#repo-contents)
- [Key Takeaways](#key-takeaways)
- [What I'd Do Differently in Production](#what-id-do-differently-in-production)
- [Screenshots](#screenshots)
- [My Reflections](#my-reflections)

## Summary
The scenario: my company works with outside vendors, and sometimes I need to give a vendor access to our directory without creating a full internal account. I used the Microsoft Entra admin center to invite an external person as a guest user, then confirmed the account showed up with the user type "Guest."

## Skills Demonstrated
- Navigating the Microsoft Entra admin center
- Onboarding external identities (B2B collaboration)
- Understanding which admin roles can invite guests
- Verifying account type and status after creation
- Documenting an identity task clearly

## Tools Used
- Microsoft Entra admin center
- A Microsoft 365 admin account (training lab)

## Repo Contents
| File | What it covers |
|---|---|
| [docs/01-invite-guest-user.md](docs/01-invite-guest-user.md) | Walkthrough of the guest invitation |
| [docs/glossary.md](docs/glossary.md) | Key terms in plain language |

## Key Takeaways
- A guest user is an external person who gets a limited presence in my directory, which is different from an internal member account.
- Inviting a guest does not require Global Administrator. Limited admin roles or the Guest Inviter role can do it, which fits least privilege.
- The invite needs an email address for one individual. Group mailboxes don't work.
- Plus-addressing (e.g. name+tag@domain) isn't supported for invites, so I should use the plain address to avoid delivery problems.
- Always check the **User type** column afterward to confirm the account is a Guest.

## What I'd Do Differently in Production
- Use the **Guest Inviter** role (or another limited role) instead of Global Administrator for day-to-day invites.
- Confirm the vendor's identity and business need with a manager or ticket *before* sending an invite.
- Put guests into a dedicated group and give them only the access they need.
- Apply Conditional Access and MFA requirements to guest accounts.
- Set up periodic access reviews so old vendor accounts are removed.
- Restrict who is allowed to invite guests through external collaboration settings.
- Log and review invitation activity in the audit logs.

## Screenshots
Add your own screenshots in `screenshots/` and link them here. Blur or crop any real tenant names, emails, and IDs.
- Invite external user form
- Users list showing User type = Guest

## My Reflections
*Add 3-5 sentences in your own voice: what surprised you, what was confusing, and how this connects to the role you want.*
