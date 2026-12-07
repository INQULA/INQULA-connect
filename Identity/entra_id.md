# Microsoft Entra ID authentication and user provisioning for INQULA

This document is intended for the customer's IT administrator or technical contact. It describes the two supported identity models for accessing INQULA and what the customer must do in each model.

## Choose the identity model

INQULA can use either:

1. **Customer Microsoft Entra ID** — recommended when the customer has its own Microsoft Entra ID tenant and wants to manage INQULA users through its existing identity environment.
2. **INQULA External ID** — available when the customer does not have, or does not want to integrate, its own Microsoft Entra ID tenant. INQULA provisions the users in INQULA's shared Microsoft Entra External ID customer directory.

The identity model is configured per INQULA tenant.

---

# Option 1: Customer Microsoft Entra ID

With this model, users authenticate with their existing work account. The customer remains responsible for managing user identities in Microsoft Entra ID.

## What you approve and create in your directory

| | Application | Owned by | What the customer does | When |
|---|---|---|---|---|
| 1 | **INQULA sign-in application** | INQULA (multi-tenant) | Grants admin consent once (Step 2) | Always |
| 2 | **Customer synchronization application** | The customer (single tenant) | Creates the app and sends its client secret to INQULA (Steps 3–5) | Always |
| 3 | **INQULA MCP** | INQULA (multi-tenant) | Grants admin consent once. Claude connects as a public client without a secret; Microsoft Copilot needs a client secret, which INQULA issues | Only when AI assistants are used. See [Connecting Claude](../ai/claude.md) and [Connecting Microsoft Copilot](../ai/copilot.md) |

The customer does not create the INQULA sign-in application or INQULA MCP; they are INQULA's applications and only need the customer's approval. INQULA uses the synchronization application to read the users and, where applicable, the group membership required for synchronization through Microsoft Graph. It uses Microsoft Graph **application permissions** and does not require an interactive user.

Integrations between INQULA and the customer's own business systems use a fourth application, **INQULA Integrations**, which is approved only when such an integration is set up. It is described in [system_to_system.md](system_to_system.md). It does not require the customer to create an application or hand over a secret.

## Select the synchronization scope

Agree with INQULA on one of these models.

### A. All users

Use this option when all users in the customer tenant should be synchronized to INQULA.

No dedicated INQULA group is required.

All user objects in the directory are included, also guest users, shared mailboxes and resource accounts. Disabled accounts are created as inactive users in INQULA. If the customer does not want that, option B is recommended.

### B. One Entra ID group

Use this option when the customer wants Entra ID to determine which users are made available to INQULA.

The customer creates or selects **one** group and provides the group's **Object ID** to INQULA. Only one group can be used. Both direct and nested membership count: members of groups placed inside the agreed group are included. To combine several existing groups, add them as members of the one agreed group.

Example:

- `INQULA-Users`

A user is added to or removed from the agreed group in Microsoft Entra ID. A change takes effect from the next nightly synchronization: new members get access, and users who have left the group are deactivated in INQULA.

With group-based synchronization, users whose email is not on the INQULA tenant's sign-in domain (see Step 1) are skipped.

> Group membership and application roles inside INQULA are separate concepts unless a specific group-to-role mapping has been agreed and implemented.

### Users in another organization's directory

If the customer's users are in another organization's Entra ID directory (for example a parent company's), group-based synchronization (option B) is required. Only group members with an email on the customer's sign-in domain are synchronized.

## Step 1: Record tenant information

In the Microsoft Entra admin center, record:

- Tenant ID / Directory ID
- Primary domain
- **Sign-in domain** for INQULA

INQULA identifies the customer from the domain in the email address the user types when signing in, and one INQULA tenant has one sign-in domain. Each user's `mail` attribute, or the user principal name (UPN) when `mail` is empty, must be on this domain.

## Step 2: Grant consent to the INQULA sign-in application

Users sign in through INQULA's multi-tenant sign-in application. The customer does not create this application.

An administrator who can grant consent on behalf of the whole organization (for example a Cloud Application Administrator) approves it once, using the admin consent link provided by the customer's INQULA contact together with the application's ID. The application then appears under **Enterprise applications**.

Without this approval, users may be stopped with **"Need admin approval"** at sign-in, depending on the tenant's user consent settings.

The customer's Conditional Access policies and MFA requirements apply to the sign-in.

## Step 3: Create the synchronization app

Go to **Identity > Applications > App registrations > New registration**.

Use:

| Setting | Value |
|---|---|
| Name | `INQULA - User Synchronization` |
| Supported account types | Accounts in this organizational directory only (single tenant) |
| Redirect URI | Leave blank |

After registration, record:

- Application (client) ID
- Directory (tenant) ID

The background synchronization application does not need an exposed API scope for the INQULA synchronization process described here.

## Step 4: Create a client secret

Under **Certificates & secrets**, create a client secret using an expiry period that complies with your organization's policy.

Copy the secret **Value** immediately. Do not send INQULA the Secret ID.

Store the credential in the customer's approved secrets-management solution and transmit it to INQULA through an agreed secure channel, together with its expiry date. INQULA records the expiry date on the stored secret and is alerted 30 days before it expires.

## Step 5: Configure Microsoft Graph permissions

Under **API permissions**, select:

**Microsoft Graph > Application permissions**

| Synchronization model | Permissions |
|---|---|
| A. All users | `User.Read.All` |
| B. One group | `User.Read.All` and `GroupMember.Read.All` |

`Group.Read.All` also works instead of `GroupMember.Read.All`, but grants more than is needed.

Grant admin consent for the customer tenant and verify that the required permissions show **Granted**.

Microsoft Graph cannot limit these permissions to a single group. INQULA reads only the agreed group. It never reads anything else, and never writes to the directory: it does not create, edit or delete Entra ID users or groups.

## Step 6: Configure the group, when applicable

When group-based synchronization is selected:

1. Create or select the group to use for INQULA access.
2. Add the relevant users, or groups whose members should have access.
3. Open the group overview.
4. Copy its **Object ID**.
5. Send the group name and Object ID to INQULA.

Both direct and nested membership count.

## Step 7: Send the configuration to INQULA

Send:

- Tenant ID / Directory ID
- Primary domain
- Sign-in domain
- Application (client) ID of the synchronization app
- Selected synchronization model: all users or one group
- Group name and Object ID, when applicable
- Confirmation that consent to the INQULA sign-in application has been granted (Step 2), and to INQULA MCP when AI assistants will be used
- Name and email of the first INQULA administrator. The email must match the user's `mail` or UPN in Entra ID
- Technical contact

Send separately through an agreed secure channel:

- Client secret **Value**
- Client secret expiry date

Never put secrets in this GitHub repository.

## Renewing the client secret

1. Before the current secret expires, create a new client secret in the same synchronization app.
2. Send the new secret **Value** and its expiry date through the agreed secure channel.
3. INQULA replaces the stored secret. The new secret is used from the next synchronization, without downtime.
4. Delete the old secret only when INQULA has confirmed the replacement.

If the secret expires, synchronization stops: new employees do not get access, and users who leave are not deactivated in INQULA until the secret is renewed. Entra ID still stops their sign-in.

## Ongoing administration

The customer's Entra ID remains the source for user identity and group membership. Synchronization runs every night.

Typical administration is therefore performed in Microsoft Entra ID:

- add a new employee in Entra ID. The employee can sign in to INQULA after the next synchronization, or earlier if INQULA runs a manual synchronization;
- add or remove membership in the agreed INQULA group when group-based synchronization is used;
- disable the Entra account when the user must no longer be able to authenticate;
- maintain name and email information in Entra ID; and
- renew the client secret before it expires (see [Renewing the client secret](#renewing-the-client-secret)).

---

# Option 2: INQULA External ID

Use this model when the customer does not have its own Microsoft Entra ID tenant, or when INQULA and the customer agree not to integrate the customer's directory.

INQULA uses a shared **Microsoft Entra External ID (CIAM)** directory for customer identities.

The customer does **not** need to:

- create an Entra tenant;
- create the INQULA synchronization app registration;
- configure Microsoft Graph application permissions for INQULA; or
- provide a client secret to INQULA.

## What INQULA does

INQULA:

1. provisions the agreed user with email address, name, INQULA role and company access;
2. configures the INQULA tenant to use **INQULA External ID** authentication;
3. maintains the External ID integration used by the INQULA Portal; and
4. binds the External ID identity to the pre-provisioned INQULA user when the user signs in.

The authentication mode applies to the INQULA tenant.

## What the customer must provide

For each user to be provisioned, provide:

- Name
- Email address
- Required INQULA role
- Company/access scope, where applicable

Also identify the customer's administrative contact who is authorized to request user additions, access changes and removals.

Do not send passwords to INQULA.

## First sign-in

With the current INQULA External ID configuration:

1. the user is provisioned by INQULA;
2. the user opens the INQULA Portal;
3. the user signs up/signs in using the provisioned email address;
4. the user sets a password as part of first use where required by the sign-up flow;
5. the configured External ID flow performs the required verification/MFA step; and
6. INQULA binds the External ID identity to the provisioned INQULA user.

## User changes and offboarding

Because the customer is not supplying an Entra directory in this model, user provisioning is handled through INQULA rather than an automatic customer-directory synchronization.

Contact INQULA through the agreed support/administrative channel when a user must be:

- added;
- assigned different INQULA access;
- removed; or
- otherwise changed in the External ID model.

---

# Which model should we use?

| Customer situation | Recommended model |
|---|---|
| Customer has Microsoft Entra ID and wants existing work accounts | Customer Microsoft Entra ID |
| Customer wants an Entra group to control synchronization scope | Customer Microsoft Entra ID with one group |
| Customer does not have its own Microsoft Entra ID | INQULA External ID |
| Customer does not want to establish a directory integration | INQULA External ID, subject to agreement with INQULA |

---

# Security and operational notes

## Customer Entra ID

- Grant only the Microsoft Graph permissions required for the agreed synchronization model.
- Do not commit client secrets, certificates or customer-specific credentials to GitHub.
- Renew credentials before expiry (see [Renewing the client secret](#renewing-the-client-secret)).
- Remove unused integration credentials and permissions when the integration is terminated.

## INQULA External ID

- The customer does not receive INQULA's External ID credentials or application administration access as part of normal onboarding.
- Never send user passwords to INQULA.
- User additions, access changes and removals must come through the agreed administrative process.
- INQULA application roles remain separate from authentication.

---

# Troubleshooting

## Customer Entra ID: no users are synchronized

Verify:

- `User.Read.All` is an **Application** permission;
- admin consent has been granted;
- Tenant ID and Application (client) ID are correct;
- the client secret is valid and has not expired; and
- the user is included in the agreed synchronization scope.

## Customer Entra ID: group users are missing

Verify:

- `GroupMember.Read.All` (or `Group.Read.All`) is an **Application** permission with admin consent;
- INQULA has the correct group Object ID;
- the user is a member of the agreed group, directly or through a nested group;
- the user's email (`mail`, or UPN when `mail` is empty) is on the agreed sign-in domain; and
- the Entra ID user account is active.

## Customer Entra ID: "Need admin approval" at sign-in

Consent to the INQULA sign-in application is missing. Ask an administrator to grant it with the admin consent link from INQULA (Step 2).

## Customer Entra ID: the user signs in, but is told they are not synchronized

The user authenticated with Entra ID but does not yet exist in INQULA. Either:

- the user was added after the last synchronization: wait for the next nightly synchronization, or ask INQULA to run a manual synchronization; or
- the user is outside the agreed synchronization scope, for example not a member of the agreed group.

## Customer Entra ID: `AADSTS7000215` / invalid client secret

Create a new client secret and provide the secret **Value**, not the Secret ID, through the agreed secure channel.

## External ID: user cannot start or complete sign-in

Confirm first that the email address has been provisioned for the correct INQULA tenant. Send the affected email address and the exact error message to INQULA support. Never include a password or authentication code.

---

# Information to include when contacting INQULA

For **Customer Entra ID** issues:

- tenant/company name;
- Application (client) ID;
- affected group Object ID, where applicable;
- affected user's email address; and
- exact error message.

For **INQULA External ID** issues:

- tenant/company name;
- affected user's email address; and
- exact error message.

Never include passwords, one-time codes or client secrets in an ordinary support message or GitHub issue.
