# Regional Dashboard

The Regional Dashboard is your view of every chapter in your region, on COMPASS or not: what is waiting on you, which chapters are in trouble with SFI's reporting and command rules, and how much each ship uses COMPASS.

Go to **Regional Dashboard** under **Dashboards** in the left navigation. It appears for regional staff (RC, VRC, RCOS, RCOO, RAO and RCOC) and for fleet officers who oversee regions.

!!! info "Where the figures come from"
    db.sfi.org is SFI's official record, and COMPASS reads it every night: each chapter's MSRs and member count, and every member's training and rank. A chapter that has just joined, or a change made on db.sfi.org today, shows up after the next night's read.

---

!!! note "About the screenshots"
    The screenshots on this page come from a test copy of COMPASS. Member names are blurred.

---

## Header

![Region header, Regional Command and Region at a glance](../img/Regional Dashboard - Header.png)

The top of the page shows your region's name and the states it covers.

!!! tip "Fleet officers and admins"
    If you can see more than one region, a **region selector** appears beside the heading. Pick a region to switch the whole dashboard to it.

---

## Regional Command

What is waiting on **you**. Each tile shows a count and opens the place you deal with it:

| Tile | What it means |
|---|---|
| **Pending Promotions** | O-6 and above promotions waiting for RC action. Opens [Regional Promotions](promotions.md). |
| **Send to Fleet** | Flag promotion nominations you've recommended that still need sending to the fleet by hand. |
| **Ship Join Requests** | Established chapters asking to join COMPASS. |
| **Award Nominations** | Nominations waiting for regional action. See [Awards](awards.md). |
| **Annual Award Nominations** | Annual award nominations waiting for your regional selection. |

Only tiles with something waiting are shown. When nothing is, the panel says **Nothing is waiting on you right now.** While an Annual Awards cycle is open, a **Nominations Open** notice also appears here, with the fleet's target date.

---

## Region at a glance

Five figures for the whole region:

| Figure | What it shows |
|---|---|
| **Critical · Attention · Good** | How many chapters are at each level of [Chapter Standing](#chapter-standing). Click it to jump there. |
| **MSRs in** | How many chapters have filed last month's Monthly Status Report, out of those COMPASS has MSR data for, and the deadline (the 10th). |
| **Active members** | Members across the region's chapters. Uses db.sfi.org's count where COMPASS has it, otherwise the COMPASS roster. |
| **Chapters on COMPASS** | How many of the region's chapters use COMPASS, and how many of those are actively using it. Click it to open [COMPASS Use](#compass-use). |
| **Unassigned members** | Members in your region with no ship. Opens the unassigned members dashboard. A "+ *n* awaiting a ship" line counts members waiting for a chapter that isn't on COMPASS yet. |

If any CO or XO in the region has privacy training (SFDPP) running out soon, a line below the figures says how many still need to renew. This is a reminder only; it doesn't affect anyone's standing.

---

## Regional Actions

![Regional Actions tiles](../img/Regional Dashboard - Regional Actions.png)

Shortcuts to the regional tools, as tiles. Which tiles you see depends on your role, and a badge shows how many items are waiting.

| Tile | Use it to |
|---|---|
| **Promotions** | Review O-6 and above promotion requests. See [Promotions (RC)](promotions.md). |
| **Reports** | MSR history, crew, activity and the other [regional reports](reports.md). |
| **Regional Positions** | Assign the RC, VRC and regional staff positions. See [Regional Positions](positions.md). |
| **Unassigned** | Manage members in your region with no ship. See [Unassigned Members](unassigned-members.md). |
| **Chapters-in-Training** | Shakedown chapters and onboarding. See [Chapters-in-Training](chapters-in-training.md). |
| **Join Requests** | Review established ships asking to join COMPASS. |
| **Awards** | Review award nominations. See [Awards (RC)](awards.md). |
| **Regional Events** | View and manage regional events. See [Regional and Fleet Events](events.md). |
| **SFDPP Training** | Track crew privacy training. |
| **Manage Regional Awards** | Create and manage awards specific to your region. See [Creating Regional Awards](regional-awards.md). |

---

## Chapter Standing

Every chapter in your region, including chapters that don't use COMPASS, measured against SFI's own rule for a **Deployed** chapter (Member Handbook, section 05:01): it reports on time, has at least 10 active members, and has a CO and XO who hold OTS, OCC and current privacy training (SFDPP). A chapter that falls short of that rule can be placed on Stand-By.

![Chapter Standing cards](../img/Regional Dashboard - Chapter Standing.png)

Chapters are listed worst first, with COMPASS ships ahead of the rest at each level. The buttons at the top filter the list to one level.

| Level | Meaning |
|---|---|
| 🔴 **Critical** | At least one problem that is grounds for Stand-By. |
| 🟡 **Attention** | Close to a problem, but not there yet. |
| 🟢 **Good standing** | Meets every check COMPASS can see. |

### What is checked

| Check | Critical | Attention |
|---|---|---|
| **This month's MSR** (last month's activity, due by the 10th) | Not filed after the 10th | — |
| **MSRs in the last 12 months** | Two or more missed | One missed |
| **Active members** (db.sfi.org's count where known) | Under 10 (under 3 for a Reserve chapter) | 10 or 11: one lapse from falling under |
| **CO and XO** | Post vacant, or no OTS, OCC or SFDPP on record, or SFDPP lapsed | — |
| **Ship status** | On Stand-By or Dry-Dock with SFI | — |

Each card lists the reasons for its level in plain words, for example "October MSR not filed (was due Nov 10)" or "XO has no OCC on record", so you can see what the conversation with the CO should be about.

Some things are shown in grey as notes and never count against a chapter:

- An MSR that isn't due yet (before the 10th).
- A CO's or XO's SFDPP renewal coming up in the next 60 days.
- Information COMPASS hasn't read yet, such as MSR history that is still loading or training it hasn't checked.
- For a chapter not on COMPASS: its CO and XO qualifications, which COMPASS can't see.

**Chapters-in-training** aren't held to the 10-member rule; their card shows progress instead, such as "7 of 10 members needed to commission".

### On each card

- The chapter's name and registry, or **Not on COMPASS**, plus a tag for a non-standard status (In training, Stand-By, Dry-Docked, Restricted, Reserve) and its commission date where known.
- **Members**, this month's **MSR** (in, not in, or no data), and **Missed** MSRs out of the months counted. The count starts at the chapter's commission date, so a new chapter isn't marked down for months before it existed.
- For COMPASS ships: the **CO** and **XO** (or "Vacant") and links to the ship's **Roster**, **Events** and **Positions**, plus **Status** if you can manage ship status.

The **MSR history** link above the list opens the [month-by-month report](reports.md#msr-history).

!!! note "This is SFI's rule, not a COMPASS score"
    Chapter Standing says nothing about whether a chapter uses COMPASS. A chapter that meets every week, reports on time and keeps its command trained is in good standing even if it has never logged in.

### Non-Operational Ships

Withdrawn, decommissioned and other ships that are no longer operating don't get a card. If your region has any, a **Non-Operational Ships** button appears with a count. It opens a list of those ships and their status, with a **Manage Status** link for officers who can change it.

---

## COMPASS Use

A separate, folded section (click it to open) showing how much each COMPASS ship uses COMPASS, judged on what its command team does:

![COMPASS Use table](../img/Regional Dashboard - COMPASS Use.png)

| Use | Meaning |
|---|---|
| **Active** | Events logged in the last 60 days **and** the CO or XO signed in within 30 days |
| **Light** | One of those two |
| **Not using COMPASS** | Neither |

The table also shows each ship's events in the last 60 days, its last event, when the CO and XO last signed in, the share of crew who signed in during the last 90 days, and how many expired members are still on its roster. Chapters not on COMPASS are listed at the end.

Low use is never a problem with the chapter. It means the ship may want help with COMPASS.

---

## Region Overview

![Region Overview chart](../img/Regional Dashboard - Region Overview.png)

A chart with two tabs:

- **Crew Distribution**: active crew on each ship
- **Events (90 Days)**: events each ship has held in the last 90 days

---

## Regional Announcements

Active announcements for your region are listed here. Officers who can post announcements see a **Manage Announcements** button to create or edit them.

---

## Recent Activity

![Recent Activity feed](../img/Regional Dashboard - Recent Activity.png)

The five most recent promotions in your region, followed by the eight most recent events, with the ship each belongs to.

---

## If You're Also a CO

When you hold both a ship role (CO or XO) and a regional role, the left navigation shows both **Command Dashboard** and **Regional Dashboard**:

- **Command Dashboard**: your own ship only
- **Regional Dashboard**: every chapter in your region

You can move between them freely.
