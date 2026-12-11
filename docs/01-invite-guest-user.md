
# Exercise 1: Invite a Guest User

## Goal
Add an external vendor contact to the directory as a guest user so they can collaborate with my organization.

## Environment
Temporary training lab tenant. All identifiers below are placeholders.

## Steps
1. I signed in to the Microsoft Entra admin center as an account allowed to invite guests (a limited admin role, Guest Inviter, or Global Administrator).
2. In the left menu, I opened **Entra ID**, then **Users**, then **All users**.
3. I selected **+ New user**.
4. I chose **Invite external user**.
5. I entered the guest's details, using a placeholder address such as `guest.user@example.com`.
6. I reviewed the **Properties** tab.
7. I selected **Review + invite**, then **Invite**.
8. I went back to the user list and checked that the account appeared with **User type: Guest**.

> **Note for me:** The lab lists the "verify" step before the final Invite button. Double-check the order against what you actually saw in the portal and adjust this list.

## What I Observed
- Once I sent the invite, the guest account was added to the directory automatically.
- The user list showed the new account with the type **Guest**, separate from regular members.
- The invite form expects one individual's email, not a shared or group address.

## Lesson Learned
Guest onboarding is quick, which makes it easy to overdo. The access should be deliberate: right role to invite, right person, and a clear reason. Verifying the **User type** is a simple check that confirms the account was created the way I intended.

## Screenshots
*Add: (1) the invite form with the email blurred, (2) the user list showing Guest.*

## My Notes
*Add a sentence or two on anything that tripped you up.*
