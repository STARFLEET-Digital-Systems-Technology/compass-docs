# SFI Eligibility Sync

The SFI Eligibility Sync pulls current membership status, OTS/OCC completions, academy records, and SFI affiliations directly from db.sfi.org for every crew member on a ship. This keeps COMPASS promotion eligibility calculations accurate without requiring manual data entry.

Go to **Command Dashboard → SFI Database Sync** to sync your own ship.

!!! info "COMPASS also syncs every member each week"
    You don't have to remember to sync. Every night COMPASS checks about 350 members against db.sfi.org, never-checked and longest-ago first, so every active member is refreshed about once a week. A manual sync still works at any time and is the quick way to pick up a change today. See [The nightly sync](#the-nightly-sync).

!!! note "Other ships in your region"
    The Regional Dashboard doesn't link to other ships' sync pages. To sync one member on another ship, open their record (Regional Dashboard → the ship's **Roster** → the member) and click **Sync SFI Data**. A full-ship sync for another chapter is run by that ship's CO or XO.

---

## What Gets Synced

Each sync pulls the following from db.sfi.org for every crew member:

| Field | Description |
|---|---|
| **SFI Status** | Active, expired, or suspended membership status |
| **OTS** | Officer Training School completion |
| **OCC** | Officer Candidate Course completion |
| **SFDPP** | Privacy training compliance status |
| **Courses** | Academy course completions and grades |
| **Affiliations** | SFI chapter affiliations on record |

The SFI Eligibility Overview shows a summary count across all these fields for the ship.

---

## Running a Sync

From the SFI Eligibility Overview page, click **Sync All Crew** in the top right corner.

![SFI Eligibility sync — credentials modal](../img/SFI Eligibility sync 2.png)

Enter your db.sfi.org credentials when prompted and click **Login & Sync**. COMPASS will authenticate against db.sfi.org and begin pulling eligibility data for each crew member.

![SFI Eligibility sync — authenticating](../img/SFI Eligibility sync 3.png)

The sync runs crew by crew and shows real-time progress. When complete, a summary banner shows how many records were synced, skipped, or failed.

![SFI Eligibility sync — complete with results](../img/SFI Eligibility sync 4.png)

A result of *"X synced, 0 failed, Y skipped"* is normal — **skipped** means the member's data was already up to date and no changes were needed.

---

## Reading the Eligibility Overview

The overview table shows each crew member with columns for:

| Column | Meaning |
|---|---|
| **SCC** | Member number |
| **Status** | SFI membership status (Active/Expired) |
| **OTS** | ✓ if completed, ✗ if not |
| **OCC** | ✓ if completed, ✗ if not |
| **SFDPP** | ✓ current, ⚠ expiring, ✗ not completed |
| **Courses** | Count of academy courses completed |
| **Affiliations** | SFI chapter affiliations on file |
| **Synced** | How recently data was pulled from db.sfi.org |

Members with warnings or missing requirements will stand out visually — use this view to identify who needs to complete training before their next promotion.

---

## The nightly sync

Each night COMPASS reads db.sfi.org's eligibility page for about 350 members, the ones it hasn't checked yet or checked longest ago, and skips anyone synced in the last six days (a manual sync counts). It updates the same things a manual sync does: membership expiration, OTS and OCC, affiliations, SFDPP, academy courses, awards and rank.

### Rank

db.sfi.org is the official record of rank, so the nightly sync brings COMPASS into line with it:

| db.sfi.org shows | What COMPASS does |
|---|---|
| **The same rank** | Takes db.sfi.org's date of rank if it differs. |
| **A higher rank** | Applies it as an approved promotion. The member is congratulated only if they're on a COMPASS ship and db.sfi.org dates the promotion within the last 14 days; an older promotion is COMPASS catching up, and is applied quietly. |
| **A lower rank**, member on a ship | Leaves the rank alone and asks the ship's CO and XO (the RC, if the ship has no CO) to decide on the **Rank Differences** page linked from the notice: accept db.sfi.org's rank, or keep COMPASS's and correct db.sfi.org. Each difference is asked about once. |
| **A lower rank**, member with no ship | Takes db.sfi.org's rank. |

A difference closes by itself as soon as the two ranks agree again.

---

## How Often to Sync

The nightly sync keeps everyone within about a week of db.sfi.org. Sync by hand when you need today's data: before processing a promotion, or when a member has just finished training.

!!! tip
    If a crew member just completed OTS or OCC, run an individual sync for that member rather than waiting for the nightly sync to reach them. The sync is fast for a single member.

---

## Individual Member Sync

To sync a single crew member rather than the whole ship, click the sync icon in the **Actions** column next to their row on the eligibility overview page. This is faster for spot-checking after a member completes training.

---

## Common Issues

**Sync failed for a specific member.**
The most common cause is a SCC mismatch — the SCC in COMPASS doesn't match what's on file in db.sfi.org. Check the member's profile and correct the SCC, then retry.

**Member shows OTS incomplete but they finished it.**
Run an individual sync for that member to pull the latest data. If it still shows incomplete after syncing, the completion may not yet be recorded in db.sfi.org — the member should contact their academy administrator.

**Sync completed but SFDPP still shows expired.**
SFDPP expiration is date-based. If the member completed recertification recently, confirm the completion date in db.sfi.org and sync again.
