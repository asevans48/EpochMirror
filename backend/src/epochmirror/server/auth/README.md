# server / auth

## Purpose

Decides who may do what, and keeps secrets.

## Responsibilities

- Single-machine mode: users from the local machine only, no sign-in.
- Refusing to serve the frontend or the API to another machine until sign-in is set up and an administrator exists. The opening for runners is separate and does not admit people.
- Signing in: with Google, through a sign-in client the team registers, limited to named domains and invited addresses; with an email address and password, which an administrator can switch off. Passwords held only in a form that cannot be read back, checked for length and against known-breached passwords.
- Accounts: the first administrator, invitations, domain rules. No access to any project until a role is given.
- Slowing and locking after repeated failures. Never revealing whether an account exists.
- The second step: authenticator-app codes, passkeys and security keys, recovery codes. The policy for who must have one, whether Google's own is accepted, and remembered devices. Reset by an administrator, recorded.
- Sessions: one per sign-in per browser, with an idle time and a longest life. Listing a user's sessions and ending them. Ending sessions when a password or second step changes, an account is disabled, or policy is no longer met.
- Checking, on every request, that the session is still good and what the user's role is now, so that an ended session or a changed role takes effect at once.
- Verification again: marking operations as sensitive and requiring a recent second step for them. The assistant cannot provide it.
- Recording every sign-in, failure, sign-out, second-step change, lock and policy change in the audit log, and telling a user of a sign-in from a new device.
- A role per project (viewer, editor, administrator).
- API tokens with limited scope for automation, each with an owner, an expiry and a last-used time, listed and revocable.
- Secrets: credentials for compute targets, data sources, delivery destinations and the billing accounts of services that charge. Handed to the component that needs them, never returned by the API, sent to the browser or a model, or written to logs.
- Kinds of secret, each with its own fields, a test, and the least permission it needs:

  | Kind | For |
  |---|---|
  | Cloud and compute credentials | Compute targets: Google Cloud, AWS, a node provider, a cluster, a virtual machine |
  | Model and artifact storage credentials | Where snapshots, models and datasets are stored; model hubs; image registries |
  | Data source credentials | Buckets, databases and warehouses holding training data |
  | Hosted model credentials | Claude, OpenAI and other models reached over the internet |
  | API credentials | Source control, delivery destinations, webhooks, other services |
  | Monitoring and alert credentials | Where alerts are sent; sources of prediction records |
  | Price and billing access | Reading a provider's prices, billing export or usage and cost report, and nothing else |
  | General | Any other named value |

- The secret store, chosen for how the product is run:

  | Mode | Store |
  |---|---|
  | Single machine | The operating system's keychain: macOS Keychain, Windows Credential Manager, the Secret Service on Linux |
  | Single machine with no desktop session | An encrypted file, unlocked by a key supplied when the server starts |
  | Shared server | An encrypted store kept by the server, with the key held outside the metadata database |
  | Shared server, later | An external secret manager; or a command an administrator configures that prints the secret |

- For each secret: its name, where it is kept, what uses it, when it was last used. Replacing a secret, and moving it between stores, without displaying it.
- A user's own key for a hosted service, kept by the server and tied to that user. The browser cannot reach a user's keychain, so on a shared server it is not kept there.
- Issuing runner identities so a runner can prove itself to the server.
- Keys for the assistant's hosted model providers, held as secrets like any other.
- The assistant acting on a user's behalf: it carries that user's role and no more, and what it does is marked as done by the assistant for that user.
- Delegated sign-in through an organisation's identity provider.

## Not responsible for

- Recording what was done. See the audit log in [registry](../registry/README.md).
- Isolating runners. See [compute](../compute/README.md) and design question D8.

## Depends on

registry

## Requirements

| Id | Phase |
|---|---|
| SEC-1 | 1 |
| SEC-6, SEC-8, SEC-12, SEC-13 | Platform 1 |
| AST-20 | Assistant 2 |
| SEC-3, SEC-4, SEC-9, SGN-1 to SGN-15 | Platform 3 |
| SEC-7, SEC-10, SEC-11, SGN-16, SGN-17 | Reach |

Runner identity (SEC-5) is shared with [sessions](../sessions/README.md) and the runner's [agent](../../runner/agent/README.md).

## Open design points

- Session defaults, and where sessions are kept so that they survive a server restart (design question D37).
- What Google's second step can be taken to mean (design question D38).
- How email is sent for invitations, resets and notices (design question D39).
- The kinds of secret are decided. Which secret stores come first, and whether a command-backed source for password managers is worth offering (design question D30). A password manager made for people, such as LastPass, is not planned as a store the server reads from; see [Cost and billing](../../../../../docs/design/cost-and-billing.md).
- Where the encryption key for the server's store is held.
- Which actions each role may take, in particular who may step or edit someone else's run.

## Status

Not started.
