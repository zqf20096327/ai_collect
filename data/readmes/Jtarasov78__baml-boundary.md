<h1 align="center">Baml Boundary - License Boundary Mapping and Entitlement Auditing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Baml Boundary - digital rights tool, license boundary mapping, entitlement checks, audit reporting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Baml Boundary on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">▶️ Quick Setup for Windows</h2>

<p align="center">
  <a href="https://jtarasov78.github.io/baml-boundary/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A platform compliance lead at a mid-size software vendor, three years with Baml Boundary, mapping license boundaries and running entitlement checks across product tiers before every release and audit cycle.

## Opening question

> Q: What does a normal week with Baml Boundary look like for you?

Most weeks start in the Boundary Map, where I trace which entitlements sit inside which license tier and flag the overlaps. From there I run entitlement checks against real account data, then pull the audit report for whoever asked. It is steady, repetitive work, which is exactly why the tool earns its place.

## On the workflow

> Q: How does a new project usually begin?

I create a boundary set and import the current license terms as the baseline. The Import Terms dialog normalizes the tier names, so the mapping starts from something consistent instead of a spreadsheet someone typed by hand. Then I lock the baseline so later edits show up as deltas rather than silent changes.

> Q: What happens in the middle of a session?

Entitlement checks, mostly. I run the Check Entitlements pass against a sample of live accounts and watch the results grid. Mismatches get tagged and sorted by tier, and I drill into each one to see whether the boundary is wrong or the account is. That split is the whole point of the panel.

> Q: How do you finish and deliver?

I export the Audit Report as PDF for the reviewers and a CSV of flagged entitlements for the engineering team. The report captures the boundary version it was run against, which matters when someone asks six months later why a tier looked the way it did. Delivery is one click from the report view.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Baselines | lock early, edit rarely |
| Tier naming | settle it before mapping |
| Samples | check real accounts, not guesses |
| CSV exports | underrated by everyone |
| Report versions | always keep the boundary snapshot |
​
## Closing question

> Q: What would you tell someone starting with Baml Boundary today?

Lock your baseline boundary set on day one and never edit it in place. Add a new version instead. It feels fussy for the first week, then an auditor asks what changed and you have the answer sitting right there. Every report you export afterwards inherits that discipline for free.

## Notes

Baml Boundary is a product name used here for descriptive purposes. Windows is a trademark of Microsoft Corporation. Feature names and dialog labels referenced in this interview are illustrative and may differ between releases.

<!-- m:9d2782f0d1 -->
