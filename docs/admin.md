# Admins Guide

Manage your organization: team access, secrets/credentials and webhooks.

If you’re new: **invite a user**, **add provider credentials**, then have them run a simple workflow.

---

## Common tasks

- Invite a teammate → [Invite a user](#invite-a-user)
- Promote someone to admin → [Change a user’s role](#change-a-users-role)
- Remove access quickly → [Deactivate a user](#deactivate-a-user)
- Add an API key / OAuth connection → [Add provider credentials](#add-provider-credentials)
- Store a reusable secret (tokens, URLs) → [Create an organization secret](#create-an-organization-secret)
- Rotate keys safely → [Rotate a secret or credential](#rotate-a-secret-or-credential)
- Find “who changed what” → [Audit logs](#audit-logs)
- Create an inbound webhook URL → [Webhooks](#webhooks)
- Delete a finished instance → [Delete an instance](#delete-an-instance)
- Choose or change your plan → [Billing](#billing)

---

## Organization overview

Your org settings live at **Organization → Manage**.

- Dashboard: `/organization/manage`
- Settings: `/organization/manage/settings`
- Users: `/organization/manage/users`

### Update organization details

Use this when you want a clean name/slug/logo for your team.

1. Open **Organization → Manage** (`/organization/manage`)
2. Go to **Details**
3. Update:
   - **Name** (display name)
   - **Slug** (URL-safe identifier)
   - **Website** (optional)
   - **Logo** (optional)
4. Save

**Tip:** The slug often appears in webhook URLs and links. Choose it early and avoid changing it later.

### Organization settings

Org settings affect everyone.

- **Show image thumbnails**  
  Turn off on slow networks or when you want to reduce bandwidth.

- **Resource card size**  
  Controls how big file cards appear (grid views across the app).

---

## Team management

### Invite a user

1. Go to **Users** (`/organization/manage/users`)
2. Click **Add User**
3. Fill in:
   - Email
   - Username
   - Password, or leave it empty when your platform sends email
   - Role (start with **User** unless you have a reason not to)
4. Save

With a password, they can log in right away; if your platform sends email, they also get a welcome email with the sign-in link (never the password). With the password left empty, they get an invite email with a link to choose their own password. The link works for 7 days, and they count as a user from the moment you add them. Until they choose a password they show as **Invite pending**; **Resend invite** mails a new link and stops the old one. If an invite cannot be delivered, you get a notice in the bell.

### Change a user’s role

Use this when someone needs access to org-level settings or secrets.

1. Go to **Users** (`/organization/manage/users`)
2. Find the user
3. Change the **Role** dropdown
4. Save

Role guide:
- **User**: build and run workflows
- **Admin**: manage org resources, members, and credentials

Org admins can promote users to Admin. The Super Admin role is reserved for the platform operator and is not assignable from the org admin UI.

### Deactivate a user

This is the fastest, safest offboarding option.

1. Go to **Users** (`/organization/manage/users`)
2. Toggle **Active** → off
3. Save

Deactivation is usually better than deletion because it preserves history (instances, audit events, ownership).

### Reset a password

1. Go to **Users** (`/organization/manage/users`)
2. Edit the user
3. Set a new password
4. Save

If you’re doing this due to suspected compromise, rotate relevant secrets/credentials too.

When your platform sends email, anyone can also reset their own password with **Forgot password?** on the sign-in page.

---

## Secrets and credentials

Studio stores secrets encrypted and scoped to your organization.

There are two buckets:

- **Organization secrets**: reusable values you reference across workflows (tokens, URLs, shared secrets).
- **Provider credentials**: logins/API keys for external services (OpenAI, Google, Leonardo, etc).

### Create an organization secret

Use this for values you want to reuse in many workflows.

1. Go to **Secrets** (`/secrets`)
2. Open **Organization Secrets**
3. Click **New Secret**
4. Set:
   - **Name** (example: `SLACK_WEBHOOK_URL`, `WEBHOOK_SHARED_SECRET`)
   - **Type** (optional classification)
   - **Description** (helpful later)
   - **Value**
   - **Expiration** (optional)
5. Save

Naming tip: use uppercase + underscores. It’s easier to spot in mapping UIs and configs.

### Add provider credentials

Use this for provider authentication (most common reason workflows fail early).

1. Go to **Secrets** (`/secrets`)
2. Open **Provider Credentials**
3. Choose a provider
4. Enter what it asks for (API key / OAuth / etc.)
5. Save

If a user sees **“No credentials configured”** in a node, this is the fix most of the time.

### Rotate a secret or credential

Do this any time:
- someone leaves the team
- you suspect a leak
- a provider key was shared in plaintext
- a credential is expiring

Safe rotation sequence:

1. Create a **new** key/token in the external provider
2. Update the secret/credential in Studio
3. Run a small test workflow that uses it
4. Revoke the old key in the external provider

### Reveal, edit, and delete

Admins can reveal a credential's value, edit it, or delete it from `/secrets`. Regular users cannot - they can pick an existing credential when configuring a workflow node, but cannot view its value or modify it.

### Expiration and hygiene

- Use expiration dates when you can.
- Put real descriptions on secrets (“Used by: invoice webhook workflow”).
- Prefer provider credentials for provider auth (better organization and UI support).

---

## Workflow triggers

Workflows can start in several ways. Understanding the trigger types helps you configure workflows for your organization correctly.

### Trigger types

- **Manual** - a user clicks Run. The workflow starts immediately.
- **Form** - if any node parameter uses form mapping, or if an AI prompt has variables, Studio presents a form before the workflow runs.
- **Webhook** - an external system sends an HTTP request to trigger the workflow. See [Webhooks](#webhooks) for setup and authentication details.
- **Schedule** - the workflow runs automatically on a time interval.
- **Event** - the workflow runs when a specific event occurs in a connected provider (e.g. a new record, a form submission).
- **API** - the workflow is triggered programmatically via the Studio REST API.

### Form triggers

Any workflow with form-mapped parameters will present a form to users before running. If you're configuring workflows for non-technical users, be aware that the form is their entry point - they fill it out and click Submit to start the workflow. This is the same mechanism behind the Experience View.

### Schedule triggers

To configure a schedule trigger, set the workflow's trigger type to Schedule and define a cron expression or interval. The workflow must be set to **Active** for schedule triggers to fire. Schedule triggers run unattended - no user action is required.

### API triggers

Workflows can be triggered via the Studio REST API, which is useful for integrating Studio into external systems or automation pipelines. API keys are managed under **Secrets** (`/secrets`).

### Event triggers

Some workflows can be triggered by events from connected providers. Configuration depends on the provider - check the provider's documentation for supported event types and setup instructions.

### Human-in-the-loop (admin view)

Admins can see paused instances in the instance list. If an instance is stuck in a waiting state, it may be waiting for a human action (an approval node or notification acknowledgment). Admins can view and respond to approval nodes on behalf of users, or cancel the instance if it's stalled.

---

## Webhooks

Webhooks let outside systems trigger a workflow. Only admins can create or rotate webhooks.

### Create a webhook

Webhooks are configured per workflow inside the workflow editor:

1. Open the workflow editor (`/workflows/{id}/edit`)
2. Set the trigger type to **Webhook**
3. Pick an authentication type (see below)
4. Save the workflow

Studio will show:
- A full URL you can copy
- A secret or token (depending on auth type)
- Controls to regenerate or disable

### Webhook URL format

```

/webhooks/incoming/{org_slug}/{webhook_slug}

```

Example:

```

[https://studio.example.com/webhooks/incoming/acme-corp/process-orders](https://studio.example.com/webhooks/incoming/acme-corp/process-orders)

```

### Webhook authentication

Choose one:

- **HMAC_SHA256** (best): sender signs payload, Studio verifies signature
- **BEARER_TOKEN**: sender includes `Authorization: Bearer <token>`
- **API_KEY**: sender includes a known header value
- **NONE**: only for trusted internal networks

If you’re unsure, use **HMAC_SHA256**.

### Regenerate a webhook secret

Regenerating breaks existing senders until you update them.

1. Open the workflow editor
2. Click **Regenerate secret** in the trigger settings
3. Update the sending system with the new secret
4. Send a test request

---

## Audit logs

Audit logs are your "who did what" feed.

The audit page is at `/audit` (or within org management).

### What's tracked

The audit UI shows **business operations**:
- Credential create/update/delete/reveal
- User changes (role, deactivation)
- Organization settings and branding
- Template create/update/archive/delete
- Password changes

Each event includes:
- Who did it (actor)
- What resource was affected
- What changed (before/after values)
- When it happened
- Severity (info/warning/critical)

### Find a specific event fast

Start with filters:
- time range
- actor (user)
- event category
- severity (info/warn/error)

Then open the event detail to see the full change record.

### Security events (login/logout)

Authentication events (login success/failure, access denied) are logged separately to stdout for real-time monitoring. If you need to investigate login attempts, ask your super admin to check the container/pod logs for `SECURITY_AUDIT` entries.

### Security best practices

- Audit admin role changes
- Audit credential creation/updates
- Review critical severity events regularly
- Export audit data periodically if you have compliance requirements

---

## Instance management

Admins can delete any finished instance in the organization to reclaim storage.

### Delete an instance

Only terminal instances (completed, failed, or cancelled) can be deleted. Running or pending instances must finish or be cancelled first.

1. Go to **Instances** (`/instances/list`)
2. Find the instance row
3. Click **Delete**
4. Confirm

**What gets permanently removed:**
- All output files (images, video, audio, documents)
- All thumbnails
- All database records (nodes, jobs, queue entries, resources)
- The instance directory on disk

Regular users can only delete instances they created. Admins can delete any instance in the organization.

**This is permanent and cannot be undone.** Download any files you need before deleting.

---

## File management

Admins can delete any file in the organization from the Files page (`/files`). Regular users can only delete files attached to instances they created or files they uploaded.

Use admin-level deletion when:
- A user has left the org and you need to clean up their outputs
- An instance was retained for audit but its files are no longer needed
- A file was uploaded to the wrong workflow

Deletion removes the file and its thumbnails. It cannot be undone.

---

## Billing

When your Studio operator charges for access, Organization -> Billing shows your plan and what you have used.

- **Your plan** shows its price, when it renews, and a trial end if you are on a trial.
- **Usage** lists each quota with what you have used and your limit. Runs count in a monthly window that resets on the day your subscription started.
- **Plans** lets you choose a plan. You pay on a secure Stripe page and come back to Studio when it is done. Once you pay through Stripe, **Change plan** opens the Stripe portal, where your plan switches with the price adjusted for the days left. A free trial is offered once per organization.
- **Add-on packs** add more of a quota on top of your plan, such as more storage a month. A run pack is bought once and its runs are kept until used. If a pack's payment is disputed, its unused runs are held until the dispute is settled in your favor.
- **Extra runs** under Usage lists runs you hold beyond your plan, from packs and runs carried over, with what is left and when each expires. They are used after your period's runs run out.
- **Manage payment and invoices** opens the Stripe customer portal for your card, receipts and invoices.
- **Refresh** next to the Stripe sync time reads your subscription from Stripe right now. Stripe tells Studio about every change on its own, and Studio also checks on a schedule, so this is for the moment you want to see a change you just made in the portal.
- **Cancel subscription** stops renewal at the end of the period you have paid for.

When your operator changes the limits of a plan or pack you are on, every admin in your organization gets a notification listing what changed. A price change does not touch what you pay: you keep the price you signed up for.

A banner tells you when a quota is near its limit. When storage is full, uploads and new runs stop until you delete or download files to free up space, or buy more storage; your files stay available the whole time. If your organization has no plan when one is required, you have a grace period to choose one; after it, only the billing page is available until a plan is active.

---

## Quick reference

### Routes

- Org dashboard: `/organization/manage`
- Org settings: `/organization/manage/settings`
- Users: `/organization/manage/users`
- Secrets: `/secrets`
- Audit: `/audit`
- Files: `/files`
- Billing: `/organization/manage/billing`

---

## Next steps

- **[Users Guide](user.md)**: build workflows, run instances, debug failures
- **[Super Admin Guide](super-admin.md)**: deploy, secure, monitor, backup, upgrade
