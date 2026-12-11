---
title: Federated Guest Access
description: Learn about Federated Guest Access in Adobe Admin Console. Onboard external partners as federated users with the same SSO and security controls as employees.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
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

# Federated Guest Access

Federated Guest Access lets enterprise admins onboard external agency, vendor, and consultancy workers in Adobe Admin Console with the same SSO and security standards that apply to internal employees.

>[!NOTE]
>
>Federated Guest Access is available only to organizations that purchased an enterprise plan directly from Adobe and have at least one active federated directory. If the organization meets these criteria but the feature is missing in Admin Console, contact [Adobe Support](https://adminconsole.adobe.com/support).

## Overview

Creating a Federated ID user previously required ownership of the email domain. That requirement blocked the onboarding of users on external domains, including personal email domains that cannot be claimed and domains claimed by other organizations.

With Federated Guest Access, admins can add a user with any email address as a federated user of the organization. SSO is then enforced the same way for internal employees and external partners. The feature supports a limited set of products. See [Supported products](#supported-products).

## Supported products

Federated guests can be assigned only the following products:

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

Assigning any other product to a federated guest [fails without consuming a license](https://helpx.adobe.com/business/enterprise/products-entitlements/manage-products/assign-products.html). To give external partners other products, use an [alternative onboarding method](https://helpx.adobe.com/business/enterprise/users/users-and-groups/manage-users-individually.html) that provides proper license entitlement.

## Benefits of Federated Guest Access

Federated Guest Access provides these benefits:

- **Seamless collaboration.** External partners get access to Adobe tools without friction.
- **Unified security.** Admins enforce consistent SSO and authentication policies for all users.
- **Operational efficiency.** Workarounds for onboarding vendors are no longer needed.
- **Controlled access.** Federated guest accounts stay isolated from internal accounts, so entitlements and assets remain separate.

## Business scenarios and use cases

Federated Guest Access suits organizations that rely on outside expertise, such as marketing teams working with agencies, IT departments hiring consultants, and companies collaborating across organizations.

Consider a contractor from vendor.com who joins a company for a short project. Previously, the company could onboard the contractor only through an existing federated account controlled by the contractor's employer. With Federated Guest Access, the company adds the contractor as a federated guest in its own directory. The contractor signs in through the company SSO to use apps such as Workfront or AEM Assets, without needing an email address on the company domain.

The guest account is independent of the employer account, with separate entitlements and assets. The contractor can switch between the two accounts with the account switcher. Each switch requires signing out and re-authenticating with the other account's login method. Neither organization can see the other's accounts, and the employer needs to make no changes.

## Federated guest accounts

A federated guest is a variation of the Federated ID account type that supports email domains the enterprise does not own or claim. Admins can onboard external partners to a federated directory and authenticate them through the organization identity provider (IdP).

Each federated guest account is scoped to the organization that created it, with its own entitlements, assets, and federation. It stays separate from any other account that uses the same email address in another organization.

## Domain management

Admins add external domains on the **[!UICONTROL Guest domains]** tab in [Admin Console](https://adminconsole.adobe.com/). Guest domains do not require proof of ownership, and both claimable and non-claimable domains can be added. Owners of claimed domains control whether other organizations can use their domains as guest domains.

By default, all claimed domains allow guest domain usage. When a domain owner blocks usage, other organizations cannot add the domain as a guest domain or create new federated guests with it. Existing federated guests on that domain cannot sign in until the owner allows usage again.

### Add guest domains

Add a guest domain to a federated directory so that users on that domain can be onboarded as federated guests.

1. Sign in to [Admin Console](https://adminconsole.adobe.com/) and go to **[!UICONTROL Settings]**.
1. From the **[!UICONTROL Directories]** list, open the directory to add guest domains to.
1. Open the **[!UICONTROL Guest domains]** tab and add the domains.

### Review guest domain usage

Domain owners can see which organizations use their claimed domains as guest domains. Guest domain usage does not affect domain ownership or the owner's users.

To review what other organizations in Adobe are using your claimed domains as a guest domain:

1. Sign in to [Admin Console](https://adminconsole.adobe.com/) and go to **[!UICONTROL Settings]** > **[!UICONTROL Identity Settings]**.
1. Open the **[!UICONTROL Domains]** tab.
1. Select **[!UICONTROL More options (...)]**, and then select **[!UICONTROL Download federated guest access report]**.

### Block or allow guest domain usage

To block or allow all organizations from using a claimed domain as a guest domain, contact [Adobe Support](https://adminconsole.adobe.com/support). Adobe applies the change per domain.

After a block, no organization can add the domain as a guest domain. Organizations that already added the domain lose access to it, and existing federated guests on that domain cannot sign in.

## Security and safeguards

The IdP remains the source of truth. External partners must already have an account in the organization IdP before they can be onboarded as federated guests, which mirrors how employees are onboarded as Federated ID users.

Before the first sign-in, each federated guest completes a one-time verification. Adobe sends a verification code to the guest email address, and the guest reviews and consents to joining the inviting organization. Guests who have not completed the flow are prompted to do so at first sign-in.

## Admin experience

Onboarding federated guests mirrors onboarding regular federated users:

- **Set up domains:** Admins [configure guest domains](https://helpx.adobe.com/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html) in Admin Console.
- **Add users:** Federated guests are added the same way as regular federated users.
- **Assign products:** Products are [assigned](https://helpx.adobe.com/business/enterprise/products-entitlements/manage-products/assign-products.html) the same way, but only [supported products](#supported-products) can be assigned. Unsupported products, such as Photoshop, fail without consuming licenses.
- **Send collaboration invites:** Invitation emails include the name of the organization that owns the asset or instance, which reduces confusion when users switch profiles or accounts.

To make the federated guest's login experience easier, consider providing directory-specific login links. You can find the login links in the Admin Console:

1. Sign in to [Admin Console](https://adminconsole.adobe.com/) and go to **[!UICONTROL Settings]** > **[!UICONTROL Identity Settings]**.
1. Open the **[!UICONTROL Guest domains]** tab.
1. Copy the login link to share with federated guests.

Any user in the directory can use these login links, whether or not the user is a federated guest.

## End user experience

At first sign-in, federated guests verify their email address and consent to join the inviting organization. After that, they sign in through the IdP of the inviting company, like employees, including through IdP-initiated login.

Entering an email address on the standard Adobe sign-in page does not open a federated guest account. Instead, use [IdP-initiated login](https://helpx.adobe.com/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html) or a login link from the admin.

When one email address is linked to multiple Adobe accounts, the account switcher lists all of them after sign-in. Unlike profile switching, switching accounts requires re-authentication because each account has its own federation or authentication method.

## Global Admin Console hierarchy

Only organizations with Federated Guest Access enabled can add guest domains. A guest domain added by a parent organization is visible to all child organizations in the hierarchy. The owning organization can form trust relationships with other organizations in the hierarchy to use the domain like any other claimed domain.

Only one directory in the hierarchy can add a given guest domain. Organizations outside the hierarchy cannot see or use these guest domains, even with trust relationships, and their users are added as business IDs managed by Adobe or the domain owner. When the same email address is registered in multiple organizations, separate federated guest accounts are created, so users must switch between accounts.

## Frequently asked questions

**Why don't I see the Guest domains tab?**

If you don't see the **[!UICONTROL Guest domains]** tab, your organization may not be eligible for Federated Guest Access. To be eligible, you must have an enterprise plan purchased directly from Adobe and at least one active federated directory. If you meet these criteria but still don't see the tab, contact [Adobe Support](https://adminconsole.adobe.com/support) to request enablement.

**I can see the Guest domains tab, but I am unable to add the domain I want. Is something wrong?**

The external domain you're trying to add may fail during the guest domain addition process due to several reasons, including:

* The domain owner blocked guest access to that domain.
* The domain was already added as a guest domain in a directory within your organization.
* The domain was already added as a guest domain by another organization in your Global Admin Console hierarchy.
* The domain is invalid or incomplete.

**What if I already added external partners to my organization?**

If you have already onboarded external partners to your organization, update those accounts rather than creating new federated guest accounts. This avoids asset or data loss.

If you added external partners using their original email addresses, you must update their authenticating accounts. See [Change user's identity type](https://helpx.adobe.com/business/enterprise/manage-users/switch-user-identity.html).

If you added external partners as a Federated ID under a different email address with your claimed domain, you must update their email addresses. For more information, see [Edit user details](https://helpx.adobe.com/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html).

**Why is product assignment failing for my federated guests?**

Only [supported products](#supported-products) can be assigned to federated guests. Any other product assignment results in a **[!UICONTROL no-access]** provisioning status for federated guests.

To review the complete provisioning status across your users, download the license status report:

1. Sign in to [Adobe Admin Console](https://adminconsole.adobe.com/) and go to **[!UICONTROL Users]**.
1. Select **[!UICONTROL More options (...)]**, and then select **[!UICONTROL License status report]**.

**My guest domain just got its access revoked by the domain owner. What's going to happen?**

* When the domain owner blocks guest domain access for their claimed domain, you can no longer use that guest domain for federated guest access.
* You cannot add any new federated guests with that guest domain.
* Your existing federated guests with that guest domain are placed in a *revoked federated guest* status. Under this status, revoked federated guests are blocked from signing in to their accounts. Any entitlements previously assigned to them are placed in a **[!UICONTROL no-access]** provisioning status.
* When the domain owner restores guest domain access, previously revoked federated guests are reactivated. Each federated guest can sign in once more, and the entitlement provisioning status updates to **[!UICONTROL completed]**, allowing continued use of the assigned products.

**Can I use UMAPI to manage federated guests?**

Yes, all existing user management capabilities apply to federated guests. To see whether a user is a federated guest, add `federatedGuestInfo=true` to your request and opt in to fetch this additional detail.

**I'm a federated guest but I cannot sign in to my federated guest account.**

Before you can sign in to your federated guest account, you must complete the one-time verification flow.

You cannot access a federated guest account by entering your email directly on the standard Adobe sign-in pages. Instead, use one of the following methods:

* Via the organization's IdP portal or intranet (if set up by your admin)
* Using a login link provided by your admin
* Signing in to a different account (Business/Personal) linked to your email, and then using the account switcher to sign in to your federated guest account

**I'm a domain owner and I don't want others using my claimed domain as a guest domain.**

Contact [Adobe Support](https://adminconsole.adobe.com/support). Adobe updates the setting on your behalf, and the change is applied on a per-domain basis.