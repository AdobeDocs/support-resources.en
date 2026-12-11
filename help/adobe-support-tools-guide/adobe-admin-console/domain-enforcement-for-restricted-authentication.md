---
title: Domain Enforcement for Restricted Authentication
description: Learn about domain enforcement in Adobe Admin Console. Restrict organization email domains to your identity provider and prevent personal Adobe ID creation.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---

# Domain enforcement for restricted authentication

Domain enforcement limits organization email addresses to the identity system that the organization manages in Adobe Admin Console. With domain enforcement, administrators can stop users from creating personal Adobe ID accounts with work emails, which gives the organization more control and visibility and reduces security risk.

## Benefits of restricting domains

Domain enforcement provides several advantages:

- **Block creation of new Adobe ID accounts:** Restrict personal accounts that use company emails.
- **Create a consistent sign-in workflow:** Send all sign-ins through the organization's identity provider.
- **Limit user accounts and profiles:** Remove shadow and duplicate accounts.
- **Improve collaboration among end users:** Keep asset sharing inside the managed environment.
- **Block purchase of software for personal use:** Stop unauthorized purchases made with company emails.

## Manage domain enforcement

Domain enforcement is turned on by default for newly created Enterprise and Federated directories. Administrators can use domain enforcement to:

- Restrict the creation of Adobe ID accounts on organization-owned domains.
- Move existing Adobe ID users to Enterprise ID or Federated ID accounts, which require secure sign-in for license and storage access.
- Generate reports of users who have Adobe ID accounts on enforced domains.
- Require existing Adobe ID accounts to change to a personal email address.

## Domain enforcement best practices

Configure domains and directories to match the authentication and security requirements of the organization.

**Link domains to directories:** To stop users on a domain from creating accounts or using organization email for personal purposes, [link the domain to a directory that has domain enforcement enabled](https://helpx.adobe.com/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html).

**Transfer domains to a different directory:** To allow personal use of organization email on one or more domains, [transfer the domains to one target directory](https://helpx.adobe.com/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html), then turn off domain enforcement for that directory.

**Allow automatic account creation:** To let users create a [!DNL Federated ID] with only an email address, enable both domain enforcement and [automatic account creation](https://helpx.adobe.com/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html).