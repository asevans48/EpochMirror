# Sign-in and sessions

Status: Draft for review
Last updated: 2026-12-12

The product holds credentials that can spend a team's money and reach its data, and can start, change and promote models. Who is signed in, and for how long, matters as much as anything else in it. This note covers signing in, the second step, and sessions. It describes behaviour, not implementation.

## Short answer

- **Two ways to sign in at first:** with Google, and with an email address and password. An administrator chooses which are offered.
- **A second step (MFA)** with an authenticator app, or a passkey or security key. Recovery codes for when the second step is lost. Text-message codes are not offered.
- **Policy is the administrator's:** who must use a second step, whether Google's own second step is enough, how long a session lasts.
- **Sessions are visible and can be ended.** A user sees every place they are signed in and can sign any of them out. An administrator can end anyone's.
- **Sensitive actions ask again.** Replacing a secret, changing billing, changing roles, promoting a model: each asks the user to verify again if they have not done so recently.
- **An expired session does not cost the user their work.** They sign in again in place, and the screen, the selection and unsaved drafts are still there. Runs carry on regardless.
- **A server that other machines can reach never runs without sign-in.**

## When sign-in applies

| How the product is run | Sign-in |
|---|---|
| Single machine | None by default. The server accepts users from the local machine only (SEC-1). Sign-in can be switched on (P2). |
| Shared server | Always. The server will not serve the frontend or the API to another machine until sign-in is set up and an administrator exists. |

The second row is a rule, not a default. When remote runners arrive, the server has to accept their connections from other machines. That opening is for runners, which prove their identity separately (SEC-5). It does not open the frontend or the API to people.

## Signing in

| Method | How it works | Notes |
|---|---|---|
| Google | The user is sent to Google, signs in there, and comes back. The product receives who they are and nothing else. | Uses a Google sign-in client that the team registers itself; the product has no shared one, in keeping with running on the team's own infrastructure. An administrator limits it to named organisation domains, to invited addresses, or both. |
| Email and password | An account kept by the product | Can be switched off, so that Google is the only way in. Passwords are checked for length and against known-breached passwords, and are never stored in a readable form. |
| Another identity provider | Through OpenID Connect or SAML | Later (P2, SEC-7). |

Accounts:

- **The first administrator** is created when a shared server is set up.
- **Others arrive by invitation**, or by a domain rule ("anyone at this Google domain may sign in").
- **A new account can do nothing** until it is given a role in a project.
- **The sign-in screen gives nothing away.** It shows the installation's name and the ways to sign in. A failed sign-in does not say whether the account exists.
- **Repeated failures slow down and then lock.** After 5 failed attempts each further attempt waits longer; after 10 in 15 minutes the account is locked for 15 minutes and its owner and an administrator are told.

Two practical points for Google sign-in, to be confirmed when it is built: the server needs a proper address over HTTPS, since Google does not accept a bare numeric address other than the local machine; and the team needs a Google account that can register the sign-in client. Its secret is kept as an API credential.

## The second step

| Kind | What it is | Offered |
|---|---|---|
| Authenticator app | A six-digit code that changes every 30 seconds | Yes |
| Passkey or security key | A key held by the device or a hardware key, confirmed by fingerprint, face or touch | Yes. The strongest of the three against a fake sign-in page. |
| Recovery codes | Ten single-use codes, shown once when the second step is set up | Yes, as the way back in |
| Text message | A code sent to a phone | No. It is the weakest kind, and it would need a messaging service and a phone number for every user. |

Who must use one is policy:

| Policy | Choices | Proposed default |
|---|---|---|
| Who must have a second step | Everyone; administrators only; chosen projects | Everyone on a shared server |
| For people signing in with Google | Accept Google's own second step; or ask for the product's as well | Ask for the product's as well for administrators; accept Google's for others |
| Remember this device | Skip the second step on a device for a number of days | 30 days, off for administrators |
| Time allowed to set one up | A new account must set up a second step before doing anything, or within a number of days | Before doing anything |

**A limit to be clear about.** When someone signs in with Google, the product generally cannot tell whether Google asked them for a second step. "Accept Google's" therefore means trusting that the organisation enforces it in its Google settings. A team that needs certainty asks for the product's own second step as well. See design question D38.

Losing the second step:

1. A recovery code signs the user in once, and they set up a new second step.
2. With no recovery codes, an administrator resets the user's second step. The user sets up a new one at next sign-in. This is recorded.
3. The last administrator cannot be locked out by policy alone: setting up a shared server produces a set of recovery codes for the first administrator, to be kept somewhere safe.

## Asking again for sensitive actions

Being signed in is enough to step through a run. It is not enough to do the things below if the user last verified more than a set time ago (15 minutes by default). They are asked for their second step, or their password where they have none.

- Viewing or changing sign-in settings, session policy or the second-step policy
- Adding, replacing, moving or deleting a secret
- Changing billing accounts, prices entered by hand, or budgets
- Changing someone's role; inviting or removing a member
- Creating an API token
- Promoting or delivering a model; approving a gate
- Deleting a model, a dataset version, or snapshots in bulk
- Ending another user's sessions

The assistant cannot satisfy this on a user's behalf. An action it proposes from this list asks the user, as a person, at the moment of approval.

## Sessions

A session is one sign-in on one browser.

| Setting | Meaning | Proposed default |
|---|---|---|
| Idle time | A session ends after this long with no activity | 8 hours |
| Longest life | A session ends this long after sign-in, however active | 7 days |
| Sessions at once | How many a user may have | No limit |

The defaults are a starting proposal for a tool people keep open all day beside long training runs. They are for each team to set.

What a user can see and do, under "Account":

- Every session of theirs: the device and browser, roughly where it is, when it started, when it was last active, and which one is this one.
- Sign out of any one, or of all the others.
- Their sign-in history: the last sign-ins and failed attempts.
- A notice, by email where email is set up, when their account signs in from a device it has not used before.

What ends a session early:

- The user signs out, or signs out everywhere.
- Their password or second step changes: every other session ends.
- Their account is disabled, or an administrator ends their sessions.
- Policy changes in a way their session no longer meets, such as a second step becoming required.

**A change of role takes effect at once**, without waiting for a session to end. A user removed from a project loses it on their next action.

### When a session ends while someone is working

People leave the workspace open for hours with a run paused and a surgery plan half written. Sending them to a sign-in page and back to the home screen would lose that.

- The screen stays where it is, dimmed, with a sign-in panel over it.
- After signing in again, as the same user, everything is as it was: the screen, the selection, drafts not yet applied, the open assistant conversation.
- Live updates paused while the session was ended, and catch up.
- **Runs do not depend on anyone's session.** A run keeps training, a pipeline keeps going, and a paused run stays paused (and is parked after its idle time) whoever is or is not signed in.
- If a different user signs in on that screen, nothing of the previous user's is shown.

### Sessions are for people

| Who or what | How it proves itself | Lasts |
|---|---|---|
| A person in a browser | Sign-in, second step, a session | As above |
| A script or another system | An API token with limited scope (SEC-4) | Until it expires or is revoked; listed in settings with when it was last used |
| A runner | Its own identity, issued by the server (SEC-5) | For the life of the job |
| The assistant | Acts within the signed-in user's session, with that user's role (AST-20) | The conversation; it cannot outlive the session |

## What is recorded

Every sign-in, failed sign-in, sign-out, second-step set-up or reset, session ended by someone else, lock, and change to sign-in policy is in the audit log, with who, when, and from where.

## Limits to be honest about in the product

- **A session is as safe as the device.** A signed-in laptop left unlocked is signed in. Idle time and asking again for sensitive actions limit the damage; they do not remove it.
- **"Roughly where" is a guess** from the network address and is often wrong. It is shown to help a user recognise their own sessions, not as proof.
- **Resetting a password by email needs email.** Where the installation cannot send email, an administrator resets passwords, and new-device notices appear only inside the product.
- **Passkeys are tied to the server's address.** If the address changes, they must be set up again.
- **The defaults here are judgement**, not the result of testing with users.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| SGN-1 | No frontend or API for other machines until sign-in is set up | P1 |
| SGN-2 | Sign in with Google, limited to domains and invitations | P1 |
| SGN-3 | Sign in with email and password; can be switched off | P1 |
| SGN-4 | Accounts by invitation or domain rule; no access until given a role | P1 |
| SGN-5 | The sign-in screen reveals nothing; failures slow, then lock | P1 |
| SGN-6 | Second step by authenticator app or by passkey or security key; recovery codes | P1 |
| SGN-7 | Second-step policy set by an administrator | P1 |
| SGN-8 | Losing the second step: recovery codes, then reset by an administrator | P1 |
| SGN-9 | Sensitive actions ask the user to verify again | P1 |
| SGN-10 | Session idle time and longest life set by an administrator | P1 |
| SGN-11 | A user sees their sessions and can end them | P1 |
| SGN-12 | An administrator can end sessions; sessions end on security changes | P1 |
| SGN-13 | A change of role takes effect at once | P1 |
| SGN-14 | Signing in again in place, without losing the screen or drafts | P1 |
| SGN-15 | Sign-in events recorded; notice of a new device | P1 |
| SGN-16 | Accounts created and removed from an identity provider automatically | P2 |
| SGN-17 | Sign-in available in single-machine mode | P2 |

The full statements are in [02 — Requirements](../scope/02-requirements.md). Sign-in through other identity providers is SEC-7.

## Open design points

- The session defaults: idle time, longest life, and the window for asking again. Design question D37.
- Whether Google's second step can ever be verified, and so what "accept Google's" should be allowed to mean. Design question D38.
- How the installation sends email, and what happens to resets and notices without it. Design question D39.
- Whether the list of actions that ask again is right, and whether a project can add to it.
- Whether a limit on sessions at once is wanted.

## Related

- [The home screen and repositories](home.md): where a user arrives after signing in
- [Cost and billing](cost-and-billing.md): the secrets a session can reach
- [The assistant](assistant.md): acting on a signed-in user's behalf
- [Stitch prompts](stitch-prompts.md), prompts 57 to 59 and 62
- Server component: [auth](../../backend/src/epochmirror/server/auth/README.md)
- Frontend feature: [account](../../frontend/src/features/account/README.md)
