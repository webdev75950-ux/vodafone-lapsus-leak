# 3. Vodafone Source Code Dump by Lapsus$

## Classification
- **Category:** Source Code Leak (extortion gone public)
- **Date:** May 11, 2026
- **Size:** ~7.1 GB
- **Actor:** Lapsus$ hacking group
- **Source:** Leak site (public dump after failed extortion)

## What Happened

Lapsus$ breached Vodafone, one of the world's largest telecommunications providers, and publicly dumped **internal source code** after the company allegedly refused to pay. The group's statement:

> "Time expired. Vodafone refused to pay. Data is now public."

The extracted dataset weighs **~7.1 GB** and contains a mixture of source code and repository structure information from multiple Vodafone applications.

## What Was Exposed

- Source code for **Vodafone OnePortal** and **Cyberhub** applications
- Testing environment repositories (often contain internal configs and infra references)
- **Hardcoded PostgreSQL database credentials** found embedded in the codebase
- Complete directory tree structure of the repositories
- ~5,000 repos breached in total (2022 incident), with this dump being a subset

## Attack Vector

Based on leak structure analysis, researchers believe the attackers compromised an **internal GitHub account** that had access to Vodafone repositories. This is the **second** Lapsus$ breach of Vodafone -- they previously claimed 200GB of source code in 2022.

## Significance

1. **Telecom infrastructure blueprints** now public -- could enable targeted attacks on Vodafone's backend
2. **Hardcoded credentials** -- the most dangerous software security mistake, could give direct database access
3. **Vodafone has been breached at least 30 times** between 2022-2025 across subsidiaries
4. Lapsus$ continues to be one of the most active source-code-targeting groups

## Where to Find

- **Original leak**: Lapsus$ leak site (dark web)
- **Analysis**: Cybernews research team
- **Dataset structure**: Available from various OSINT sources (search "Vodafone Lapsus$ 2026 leak")

## Related Incident (Tokoparts, May 2026)

Similar pattern: **79GB** "total compromise" of Indonesian auto parts company Tokoparts:
- Complete source code with hardcoded, still-active database credentials
- Financial records, KTP (national ID) scans, employee data
- Root cause: outdated Magento plugin (CVE-2024-3412) + no MFA + default creds on backup server
- Credentials also found in a **public GitHub repository**
- Source: Brinztech breach alerts

## Key Lessons

- Hardcoded credentials in source code are an immediate critical risk
- Testing repos are often less secure than production repos but contain equally sensitive data
- GitHub account compromise can cascade to full org-level exposure
- Extortion refusal leads to public dump -- organizations should prepare incident response for both scenarios
