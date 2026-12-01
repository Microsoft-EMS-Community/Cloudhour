# CloudHour - December 2026

> [!WARNING]
> **ACTION REQUIRED - CloudHour Moderators & Administrators**
>
> Before each CloudHour session, ensure the
> **agenda in the Discord event description is updated**
> to reflect the topics listed in this document.
>
> If topics are added, removed, or changed,
> the Discord event information must also be updated
> so attendees know what to expect.
>
> **The GitHub agenda and Discord event description
> should always remain aligned.**

---

**Community:** Microsoft EMS Community
**Session:** December 2026
**Status:** Draft

> This document is the source of truth for
> generating the monthly CloudHour presentation.

---

# 1. Today's Agenda

## On the Table

Our first CloudHour after Ignite: two starting points,
with plenty of room for the community's own questions,
announcements and experiences.

### Topic 1

- **Title:** Microsoft Baseline security mode 2026
- **Workload Area:** Microsoft 365 · Security configuration
- **Date:** 2026-11-17
- **Link:** https://techcommunity.microsoft.com/blog/microsoft_365blog/ignite%E2%80%9926-spotlight-announcing-microsoft-baseline-security-mode-2026-general-ava/4572694
- **Context:** Generally available with a phased rollout. The 2026 release adds 24 settings; administrators can simulate each setting to evaluate its impact before applying it. Access requires a Global Administrator account.

### Topic 2

- **Title:** Project Perception
- **Workload Area:** Microsoft Defender · Agentic security
- **Date:** 2026-11-17 (Ignite update)
- **Link:** https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started
- **Context:** Jonas' pick: explore setup, security agents and the access controls needed to use them. [What's new at Ignite](https://techcommunity.microsoft.com/blog/perception-blog/whats-new-with-microsoft-perception-at-ignite-2026/4571834).

### Open Floor

Bring your own questions, announcements, Ignite takeaways
and discussion points. We are deliberately leaving the
remaining time open for the table.

---

# 2. Links to Share

## Worth a Bookmark

Optional reading from the December topic list, not additional
scheduled discussions.

### Link 1

- **Title:** Device-code phishing and ClickFix
- **URL:** https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975
- **Description:** Ignite updates on Defender detections for device-code phishing and protection against ClickFix attacks.

### Link 2

- **Title:** Intune CIS benchmark auditing
- **URL:** https://techcommunity.microsoft.com/blog/microsoftintuneblog/what%E2%80%99s-new-in-microsoft-intune-at-microsoft-ignite/4570003
- **Description:** CIS auditing in Intune Advanced Analytics, announced for public preview in November, assesses device groups without changing their settings.

### Link 3

- **Title:** Windows Server management in Intune
- **URL:** https://techcommunity.microsoft.com/blog/microsoftintuneblog/what%E2%80%99s-new-in-microsoft-intune-at-microsoft-ignite/4570003
- **Description:** Insider preview for managing eligible Windows Server scenarios using Intune.

### Link 4

- **Title:** Intune software compliance policy
- **URL:** https://techcommunity.microsoft.com/blog/microsoftintuneblog/what%E2%80%99s-new-in-microsoft-intune-at-microsoft-ignite/4570003
- **Description:** Public preview for marking Windows devices with specified unsanctioned software noncompliant and using Conditional Access to block access.

### Link 5

- **Title:** Conditional Access policy plans
- **URL:** https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policy-plans
- **Description:** Public preview for grouping related access rules under shared assignments and conditions. The [announcement](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/scale-access-controls-with-microsoft-entra-conditional-access-policy-plans/4569647) lists Microsoft Entra ID P1 or P2 licensing.

### Link 6

- **Title:** Vulnerability Remediation Agent in Intune
- **URL:** https://techcommunity.microsoft.com/blog/IntuneCustomerSuccess/microsoft-perception-helps-it-drive-outcomes-and-scale/4573285
- **Description:** Combines Defender vulnerability intelligence with Intune context to build prioritized remediation plans for IT review. Perception in Intune is in public preview with onboarding requirements.

### Link 7

- **Title:** Purview DLP for Copilot and local agents
- **URL:** https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266
- **Description:** New controls for sensitive data used by Copilot and local agents are planned for public preview in January 2027; see the radar below.

---

# 3. On the Radar

## Next 90 Days

Upcoming changes and planned previews relevant to the community,
from the December 2 session through March 2, 2027. Dates shown as
a month are not confirmed to a specific day.

### Identity & Access

*Microsoft Entra, authentication, identity
governance and access management.*

#### Radar Item 1

- **Date:** 2026-12 (end of month)
- **Title:** Exchange Online SMTP AUTH Basic authentication disabled by default
- **Link:** https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835
- **Impact:** Existing tenants can still re-enable it if needed; inventory affected clients and plan a move to modern authentication.

#### Radar Item 2

- **Date:** 2027-02
- **Title:** Entra self-service password reset requires registered methods
- **Link:** https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-authenticationdata
- **Impact:** Directory contact properties that were never registered as authentication methods will no longer work for SSPR verification.

### Endpoints - Windows / Android / iOS

*Microsoft Intune, Windows, Android,
Apple and endpoint management.*

#### Radar Item 3

- **Date:** 2027-01-15
- **Title:** Intune ends CNAME auto-discovery for Windows MDM-only enrollment
- **Link:** https://techcommunity.microsoft.com/blog/intunecustomersuccess/preparing-for-end-of-support-for-cname-auto-discovery-in-windows-mdm-only-enroll/4564973
- **Impact:** Windows MDM-only enrollment remains supported; only CNAME-based auto-discovery for that scenario is affected.

### Defender & Data

*Microsoft Defender, Sentinel, Purview,
SIEM, XDR and data protection.*

#### Radar Item 4

- **Date:** 2027-01-06
- **Title:** Defender for Cloud Apps file policies retire
- **Link:** https://learn.microsoft.com/en-us/defender-cloud-apps/migrate-file-policies-to-purview
- **Impact:** Recreate affected file policies in Microsoft Purview DLP or auto-labeling before retirement to maintain coverage.

#### Radar Item 5

- **Date:** 2027-01 (planned public preview)
- **Title:** Purview DLP for sensitive data used by Copilot
- **Link:** https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266
- **Impact:** Planned controls include preventing Copilot from processing sensitive content in unlabeled files and in attached or linked files.

#### Radar Item 6

- **Date:** 2027-01 (planned public preview)
- **Title:** Purview DLP for local agents on Windows
- **Link:** https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266
- **Impact:** Planned controls cover sensitive data in local agent prompts and tool calls, with policies scoped to specific agents.

---

*CloudHour | Microsoft EMS Community | December 2026*
