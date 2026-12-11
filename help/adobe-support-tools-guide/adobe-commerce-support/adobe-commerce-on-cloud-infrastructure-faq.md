---
title: Adobe Commerce on cloud infrastructure FAQ
description: Find answers to common questions about Adobe Commerce on cloud infrastructure, including service upgrades, maintenance, backups, scaling, and support.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---

## Adobe Commerce on cloud infrastructure FAQ

Find answers to common questions about service upgrades, maintenance, capacity, and connectivity for Adobe Commerce on cloud infrastructure. Requirements and potential downtime vary by project, environment, and requested change. Confirm any required maintenance window and next steps with Adobe Commerce Support before making changes.

### 1. Requesting and scheduling changes

#### How do I request a service installation or upgrade?

For Pro Staging and Production, submit an Adobe Commerce Support ticket with:

- Your project and environment.
- The service to change, such as MariaDB, Redis/Valkey, OpenSearch, or RabbitMQ, and the requested version.
- The updated project configuration files.
- For Production, your preferred maintenance window in UTC.

Adobe handles the infrastructure-side change. Your team must update `.magento/services.yaml` and `.magento.app.yaml` as required, then deploy the project configuration so the change takes effect.

See [Configure services](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### Can I schedule a Pro Staging service change in advance?

No. Pro Staging changes are handled on demand, not scheduled in advance like Production.

#### How much notice is needed for a Pro Production service upgrade?

Give Adobe Infrastructure at least 48 business hours' notice.

- Request your preferred maintenance window in UTC.
- Wait for Adobe Support's final confirmation before considering the change scheduled.
- Adobe recommends maintenance mode during the change.

See [Update services best practices](https://experienceleague.adobe.com/en/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### 2. Service upgrades and application responsibilities

#### What does Adobe upgrade, and what does my team upgrade?

Adobe upgrades infrastructure services such as MariaDB, Valkey/Redis, OpenSearch, and RabbitMQ in Pro Staging and Production. For service version upgrades, also update `.magento/services.yaml` with the target versions. On Pro Staging and Production, changing this file alone does not apply the service version change. See the [.magento/services.yaml example](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Your team manages the PHP version through `.magento.app.yaml` and Composer dependencies through `composer.json` and `composer.lock`, including dependency updates. Your team is also responsible for upgrading the Commerce application and extensions, and deploying required application and project configuration changes.

Before upgrading a service in Production, test the upgrade in a non-production environment, such as Pro Staging.

#### Can multiple services be upgraded at once?

Yes. Several services, such as MariaDB, Redis/Valkey, OpenSearch and RabbitMQ, can be upgraded in one Production maintenance window.

- The order depends on version compatibility.
- Some database upgrades require an operating-system upgrade first.
- Test the combined change in Pro Staging, then confirm the Production plan and maintenance window with Adobe Support.

See [Upgrade Commerce version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### Can I upgrade services in Pro Integration myself?

Yes. Service upgrades in Pro Integration are self-service.

1. Update the service versions in `.magento/services.yaml`.
1. Make any required changes to `.magento.app.yaml`.
1. Commit and deploy the changes to that Integration environment.

Use service versions compatible with your Adobe Commerce version.

#### Will a RabbitMQ upgrade preserve queued messages?

No. Pending messages are not guaranteed to survive a RabbitMQ upgrade, and the queues themselves may need to be recreated. Before the upgrade, let the consumers finish processing so the queues are empty, then enable maintenance mode and stop cron so no new messages are added. After the upgrade, redeploy the environment to recreate the queues, then confirm that your consumers are running and processing messages again.

#### Will an OpenSearch upgrade preserve search data?

Your product and catalog data is safe because it is stored in the Commerce database, not in OpenSearch. The search indexes, however, are not carried over reliably and must be rebuilt with a full reindex after the upgrade. Until the reindex finishes, products may be missing from search and category results, so schedule the upgrade and reindex during off-peak hours. Reindex time depends on catalog size, from minutes for small catalogs to a few hours for large ones.

See [Set up OpenSearch service](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### Will my sessions and cache be kept when moving from Redis to Valkey?

No. Treat the switch as creating a fresh cache. Existing cache and session data is not guaranteed to be kept, and users are logged out after the migration. Plan the change for a low-traffic window.

See [Set up Valkey service](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### 3. Downtime and upgrade preparation

#### Is zero downtime guaranteed?

No. Adobe does not guarantee zero downtime for service upgrades. Plan a maintenance window that allows time for the change, deployment, any required reindexing, and validation.

#### Who must be available during a Production upgrade?

An engineer from your team or implementation partner must remain online and available throughout the scheduled Production upgrade window to coordinate with Adobe Support, enable maintenance mode and deploy as required, and validate critical application and business workflows. Scheduling during a low-traffic period or enabling maintenance mode does not replace this requirement.

See [Customer availability during upgrades](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### Will the storefront and Admin remain available?

For planned service changes, enable maintenance mode before work begins, as coordinated with Adobe Support. While maintenance mode is enabled, customers cannot access the storefront. Admin access may also be affected by service restarts or deployments. Confirm the expected impact with Adobe Support. After the change, validate the storefront, Admin, and critical workflows before disabling maintenance mode.

#### How long will a service upgrade take?

There is no guaranteed upgrade duration. The following estimates can help you plan:

- **Database backup:** approximately 30 minutes to 1.5 hours, depending on database size.
- **One Production service upgrade, such as MariaDB:** approximately 1 to 1.5 hours in maintenance mode.
- **A combined service change involving MariaDB, Redis/Valkey, OpenSearch, and RabbitMQ:** may take several hours in one maintenance window. Your team manages any PHP version change, Composer dependency updates, Commerce application and extension upgrades, and required project configuration changes, coordinating deployment with the service change.
- **An operating-system upgrade, if required:** approximately 1 hour per node. Maintenance mode may need to start 2 to 3 hours earlier.

These are estimates, not guarantees. Use the timing from your Staging upgrade to help plan Production. Production service upgrades require advance notice; see the [scheduling requirements](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) above.

#### What should I do after a service upgrade?

Ensure `.magento/services.yaml` reflects the upgraded service versions and `.magento.app.yaml` contains any required relationship or application configuration changes. If you already updated these files for the upgrade request, verify they match the completed change.

Deploy the environment after Adobe completes the service change, even if the Commerce application version has not changed. For OpenSearch, plan a full reindex. For RabbitMQ, redeploy to reinitialize the message queues. Then have your team test the storefront, Admin, and critical application workflows before considering the upgrade complete.

See [Upgrade Commerce version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### 4. Operating-system maintenance

This section describes the standard cloud infrastructure operating-system maintenance process. AMS customers follow a different process, in effect since May 2026. Some Ultimate projects may follow the AMS process by exception; this is project-specific and should not be assumed. Confirm the applicable process, schedule, and notification timeline for your project with Adobe Commerce Support.

#### How are operating-system upgrades handled?

Under the standard process, Adobe performs routine operating-system, OS-dependent package, minor service, and security updates. Timing and advance notice depend on the applicable process and environment; Adobe Support confirms the maintenance window for your project.

- Staging and Production upgrades are scheduled separately.
- Upgrade duration depends on the applicable process, project configuration, and cluster size; Adobe Support will confirm the estimate for your project.
- The total duration depends on the size of your cluster.

#### Will I be notified about an operating-system upgrade?

The Cloud account owner receives advance email notification. The applicable notification lead time depends on the offering and environment; confirm the expected notice and completion communications with Adobe Support.

#### Can I skip or reschedule an operating-system upgrade?

Routine maintenance is required. If the proposed date presents a conflict, contact Adobe Support to discuss whether a different schedule is available; options depend on the applicable process and are not guaranteed.

#### Which packages are updated?

For security reasons, Adobe does not share the specific package details. All updates are validated against the Adobe Commerce system requirements.

See [System requirements](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements).

### 5. Backups and recovery

#### Can a service upgrade be rolled back on demand?

A downgrade or rollback is non-standard and considered a last resort. Adobe reviews whether it is technically feasible and appropriate after assessing the risks and recovery plan; submit a Support ticket to discuss options. A downgraded database service starts empty, so your team must restore the data from a customer-created database backup or dump. Before upgrading, create and validate your database and code backups, and enable maintenance mode as coordinated with Adobe Support.

See [Backup (snapshot) on Cloud: FAQ](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### How do I create a manual backup?

For Starter and Pro Integration, create a manual backup from the Cloud Console or a snapshot from the Cloud CLI. You must have an [Admin role](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/project/user-access) for the environment. A manual backup can be restored within seven days.

For Pro Staging and Production, create a database dump when you need a separate manual database backup. Your team is responsible for creating and restoring database dumps; Adobe/Platform does not perform these customer-managed dump/restore operations. See [Back up the database](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

You can also back up code directly on Pro Staging and Production clusters. The command below creates a compressed archive under `var/support` from the listed application and project paths, while excluding `pub/media`. It does not back up the database; create a separate database dump when needed. Review the included paths and exclusions for your project before relying on the archive. Run the command in the terminal, adjusting it for folders or paths you want to include or exclude:

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

See [Backup management](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### How can I request restoration from an automatic backup?

Where a disaster-recovery backup is available for Pro Staging or Production, open an Adobe Commerce Support case to request recovery. Include your project ID, environment, requested backup date and time in UTC, and the reason for recovery. Adobe Support will review the request, confirm the available backup details, and coordinate retrieval. These disaster-recovery backups are not a substitute for your own validated pre-upgrade backup.

#### How long does a database backup or restore take?

The time required for a database dump depends on database size and environment. Schedule Production dumps during off-peak hours and allow enough time for completion. During a dump, the application is placed in maintenance mode, queue consumers stop, and cron jobs are disabled. Plan to keep these functions paused until the dump completes.

For eligible manual snapshot restores, Experience League gives examples ranging from about one hour for a 60 GB database to five hours for a database over 200 GB. These are restore estimates, not guarantees, and manual snapshot restore is not available for Pro Staging or Production.

See [Back up the database](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### 6. Capacity, storage, and autoscaling

#### My Integration environment is slow. Can I increase its capacity?

If you use a standard-sized Pro Integration environment, you can request an upgrade to Enhanced Integration through Adobe Commerce Support.

Enhanced Integration provides more resources, but it may not resolve every performance issue. The benefit depends on your application's resource requirements. For Integration environment performance practices, see [Integration environment guidance](https://experienceleague.adobe.com/en/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

See [Integration Environment enhancement request](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### What is an upsize for Pro Staging and Production?

The upsize process described here applies to Pro Staging and Production cluster capacity. For Pro Integration, use the Enhanced Integration request described above. An upsize increases the vCPU and size of an existing cluster; it does not add nodes. Larger upsizes need additional approval before Adobe can make the change, which can add time, so submit the request as early as possible.

#### How do I request a temporary vCPU increase?

Submit a Support ticket with:

- The environment.
- The target size, if known.
- The start and end date and time in UTC.

Adobe schedules both the increase and the return to the original size, and asks you to confirm.

#### How do I prepare for a holiday or seasonal traffic peak?

Request additional capacity well before the event. Submit a Support ticket with the requested target capacity in vCPU or cluster size, the environment, and the requested start and end dates and times in UTC. Include your expected traffic and event details to help Adobe assess the request. Adobe coordinates and applies the temporary increase, then schedules the return to the original capacity. The increase uses your licensed overage capacity.

A planned capacity increase is handled as a P2 request, not a P1. If you need to extend the increase, request a later end date before the existing end date is reached.

#### How do I enable autoscaling?

Availability depends on your architecture:

- **Horizontal autoscaling** adds or removes web nodes. It requires Scaled Architecture, available for Pro 48 clusters or greater.
- **Vertical autoscaling** resizes existing nodes. It is available on standard Pro and Scaled Architecture.

To request enablement, submit a Support ticket with the contact reason **Infrastructure Change Request**. Adobe enables autoscaling on Staging first for load testing, then on Production at an agreed date and time.

Once autoscaling is enabled, outbound traffic comes from the service-node IPs. Update third-party allowlists accordingly. Continue to request capacity ahead of planned high-traffic events.

See [Scaled architecture](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) and [Autoscaling](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### How long does horizontal autoscaling enablement take, and what triggers scaling?

Horizontal autoscaling requires Scaled Architecture, available for Pro 48 clusters or greater. Request enablement through Adobe Commerce Support.

Enablement usually takes 1 to 2 business days. Adobe enables it on Staging first for load testing, then coordinates Production enablement with you.

Once enabled:

- **Nodes added:** CPUs/cores across all active web nodes are at 75% capacity for 1 minute, and traffic is increasing by 20% for 5 consecutive minutes.
- **Nodes removed:** CPUs/cores across all active web nodes are loaded at 60% for 20 minutes. Nodes are removed in the order they were added.

New nodes are not available immediately after a scaling event is triggered. For planned traffic peaks, request capacity ahead of the event rather than relying on autoscaling to react.

#### How do I increase disk or database storage?

The request process depends on the environment:

- **Pro Staging and Production:** submit a Support ticket with the environment, service (for example, MySQL), and additional storage needed.
- **Integration and Starter:** disk allocation is managed in your project configuration.

Check your contracted storage first:

- **Within your contracted allocation:** no further approval is needed.
- **Beyond your contracted allocation:** additional cost applies, and your account team must help approve the increase.

Successive disk increases may be subject to an AWS cooldown period. Confirm timing with Adobe Support before requesting another increase.

See [Manage disk space](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### 7. Domains and certificates

#### How do I add a domain?

Submit a Support ticket with your domain names and environment. For Production, agree on the date, time, and timezone, and specify whether the old domain should remain active for rollback.

After Adobe adds the domain, configure DNS with the record type required for each hostname. You do not need both record types for the same hostname:

- **Subdomain, such as `www.example.com`:** use a CNAME record pointing to `prod.magentocloud.map.fastly.net`.
- **Apex or root domain, such as `example.com`:** use A records pointing to `151.101.1.124`, `151.101.65.124`, `151.101.129.124`, and `151.101.193.124`.

If you are configuring both the apex domain and a subdomain, configure the appropriate record for each. If your DNS zone has a restrictive CAA policy, it must permit Let's Encrypt to issue the certificate.

See [Launch checklist](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/checklist).

#### How long does SSL certificate provisioning take?

Adobe provides a Domain-Validated Let's Encrypt certificate for Pro Staging, Pro Production, and Starter Production environments. Domain validation and certificate provisioning can take up to 12 hours after the required DNS records are in place. Adobe recommends completing DNS updates several days before launch.

For a Production domain that is not yet live, request ACME challenge CNAME records from Adobe Support and add them to DNS in advance. This allows Adobe to validate domain ownership and prepare the certificate before you route live traffic to the Production domain. Coordinate the final DNS change and launch timing with Support, and confirm certificate readiness before directing Production traffic.

If certificate validation fails, check that the DNS records match the values provided by Adobe. If your DNS zone has a restrictive CAA policy, confirm that it permits Let's Encrypt.

See [SSL (TLS) certificates FAQ](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### Can I use my own SSL certificate?

Yes. Obtain the certificate from your SSL vendor using a CSR for your domain.

Upload the certificate files by SFTP to a server folder that is not web-accessible, such as `var/ssl`, and provide the file path in a Support ticket.

Do not attach certificate files to the ticket. Files attached to a ticket are considered compromised.

- **Installation:** usually within approximately one business day, without planned downtime.
- **Renewal:** renew more than 30 days before expiration. Otherwise, Adobe's automation replaces the custom certificate with a Let's Encrypt certificate.
- **Wildcard certificates:** supported only as custom certificates.

See [Custom SSL certificate expiration information](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### 8. Access and connectivity

#### Can I get a read-only database user?

Yes, for Pro Staging and Production. Submit a Support ticket with the environment and intended use.

#### Where can I find my outbound IP addresses for a third-party allowlist?

It depends on the environment. For Integration, use the published regional IP addresses on [Regional IP addresses](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). For Pro Staging and Production, outbound traffic may use node addresses or NAT-based egress through core or service nodes, depending on the project architecture. Ask Adobe Support to confirm the outbound IP addresses applicable to your environment before updating third-party allowlists. If autoscaling is enabled, confirm whether service-node IPs are also required. If you need help, open a Support case.

#### Why am I getting 403 errors in the Admin?

A 403 Forbidden response means the request was understood but access was denied. The status alone does not identify which layer denied the request; possible sources include the application, authentication or authorization controls, CDN/WAF rules, or another platform layer. Do not treat the status alone as evidence of a Fastly ACL issue. If the cause is unclear, submit a Support case with the environment, affected URL, time of the request, and any request or correlation ID.

#### How do I set up AWS PrivateLink?

Submit a Support ticket with your project ID, AWS account ID, endpoint service name and the ports you need (for example, 3306 for MySQL). Adobe and your team each complete one side of the connection, then you accept the pending connection. Setup usually takes a few business days. For prerequisites and setup details, see [PrivateLink service](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### How do I get New Relic access?

Your project's New Relic account owner grants access. Being added to the Cloud project does not automatically provide New Relic access.

Ask the account owner to add you under **Administration** > **User management** in New Relic.

- **Multiple accounts:** use the account switcher to select the correct account. See [Multiple accounts found when logging in](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet not found:** the app may not be enabled, or your user may have only Basic access.
- **Project not configured, or the account owner cannot access it:** contact your Adobe Customer Technical Advisor (CTA) or submit a Support ticket for configuration assistance.

See [Cannot access New Relic on Adobe Commerce Cloud project](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### Can I get sudo or root access, or the server passwords?

No. Cloud environments are managed infrastructure, and access is limited to your project user's permissions. If a task seems to need elevated access, submit a Support ticket describing it, and Adobe will advise on the supported approach.

#### Can a third party without a project user get SSH access?

No. SSH access requires a project user with a role on the environment. If a vendor only needs to transfer files, use sFTP.

See [Secure connections](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### Why can't I connect over SSH?

Check that the user is added to the project with a role on that environment and that multi-factor authentication is set up. If you just added the SSH key or user, redeploy the environment.

See [SSH access denied after adding user or SSH key](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-34043).

### 9. Email (SendGrid)

#### How do I set up email sending for my domain?

Submit a Support ticket with the sending domain and the "from" address. For Pro Staging and Production, Adobe provides DNS records (DKIM and SPF) to add. Each environment needs its own records.

#### Emails are not arriving. What should I check?

For Integration and Starter Staging, use the Cloud Console's **Enable outgoing emails** setting: open your project, go to **Environments**, select the environment, open **Configure environment**, and check the toggle. This setting does not control Pro Staging or Production, where outgoing email is enabled by default; the Cloud Console may not reflect its actual status. If you need the Pro status confirmed, contact Adobe Commerce Support. See [Configure outgoing emails](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Verify that the sender address uses a domain you own and that the sender domain's DNS records are configured correctly. For Pro Staging and Production, confirm that any SendGrid authentication records provided by Support are published in DNS.

From the environment, send one controlled test message to an address you can check, then review the inbox and spam folder:

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

On Pro environments, inspect `/var/log/mail.log` for delivery errors, including messages that explicitly state that maximum SendGrid credits were exceeded. A successful send from the application does not by itself confirm inbox delivery.

If the issue continues, submit a Support ticket with the environment, affected recipient address, message subject, and approximate send time. Support can review SendGrid activity logs for the most recent 30 days.

See [SendGrid email service](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/project/sendgrid) and [Configure outgoing emails](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### Can I get email logs for the last 30 days?

Yes. Submit a Support ticket with the environment and date range. Adobe Support extracts the mail logs and shares them with you.

#### Can my SendGrid credits be reset or increased?

**Integration and Staging**

The published monthly threshold is 12,000 emails for the Integration and Staging branches. Credits renew automatically on the first day of each month. Staging credits cannot be increased.

**Production**

Production has no hard monthly cap while sender reputation remains at 95% or higher. The default daily allocation is 12,000 emails and may increase based on recent sending volume. If Production emails are rejected because credits were exceeded, submit a Support ticket with the error from `/var/log/mail.log` and request an increase. Approval depends on sender reputation and addressing the cause of the credit overage.

**Message size:** messages are limited to 30 MB in total. Keep attachments below 10 MB.

See [Emails not sent when SendGrid credits exceeded](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-25701), [SendGrid file limitation](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation), and [Emails going to spam](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-27596).

### 10. Credentials and deployments

#### How do I rotate a database password or Fastly API token?

**Planned rotation**

Request the change at least 48 hours in advance and provide a preferred time in UTC. At the agreed time, your team prepares the environment for maintenance and confirms readiness on the case. After Adobe rotates the credential, complete the required deployment and Fastly Admin configuration updates.

**Suspected compromise**

Notify Adobe Support immediately and mark the case urgent. Adobe will rotate the credential as soon as possible without the planned 48-hour notice.

#### My deployment is stuck or the site is in maintenance mode. What should I do?

A deployment that is still running can block a new deployment, and you may see "Waiting for other activities to complete". Check the deploy log and the current activity in the Cloud Console. If the activity cannot be cancelled through the Cloud Console, submit a Support ticket with the activity ID and relevant error details. If the deployment remains stuck or the environment reports planned maintenance, contact Support for guidance. Several issues can cause a deployment to stall, so use the deploy log and activity details to guide diagnosis rather than assuming a specific module or maintenance state.

#### How do I disable cron jobs?

Run the following before maintenance work such as reindexing:

```bash
vendor/bin/ece-tools cron:disable
```

When you are done, run:

```bash
vendor/bin/ece-tools cron:enable
```

See [Crons property](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### 11. Getting support

#### How do I reopen a closed case?

Within 14 days of closure, reply on the case.

#### When may a case be closed?

Support may close a case after follow-up attempts if you do not respond by the communicated deadline. The timing depends on the case context and next steps agreed with you. This is separate from the automatic case closure process; the timeline depends on the applicable case process, so do not assume a universal three-business-day closure timer.

#### How do I get notified about planned maintenance?

Subscribe to proactive notifications at [status.adobe.com](https://status.adobe.com/help/proactivesubscriptions) and select Adobe Commerce.
