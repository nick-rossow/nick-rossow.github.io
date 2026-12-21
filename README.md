---
title: Sunday Roll User Manual
---

# Sunday Roll User Manual

**iPad attendance register | User guide**

> This guide describes the supplied `index.html` application. Features have been reviewed in the source code but not tested on an iPad.

## Contents

- [Getting started](#getting-started)
- [Recording attendance](#recording-attendance)
- [Managing members](#managing-members)
- [Recording visitors](#recording-visitors)
- [Looking up attendance history](#looking-up-attendance-history)
- [Attendance reports](#attendance-reports)
- [Importing and exporting members](#importing-and-exporting-members)
- [Backup and restore](#backup-and-restore)
- [Optional Google Sheets synchronisation](#optional-google-sheets-synchronisation)
- [Troubleshooting](#troubleshooting)
- [Good practice](#good-practice)

## Getting started

Open Sunday Roll in Safari on your iPad using the URL where it has been hosted. The application opens on the **Roll** tab.

The navigation tabs are:

| Tab | Purpose |
| --- | --- |
| **Roll** | Record morning and afternoon attendance and visitors. |
| **Members** | Add, edit, import and export members. |
| **Inactive** | Review and reactivate inactive members. |
| **Visitors** | Review visitor histories and repeat visits. |
| **History** | Look up past attendance and view tallies. |
| **Data** | Import records, configure sync and manage backups. |

### First-time setup

1. Open **Members** and add members individually or import a CSV/XLSX file.
2. Check member names, statuses and family relationships.
3. Open **Roll** and choose the date and session.
4. Record attendance and visitors.
5. Open **Data** and use **Copy Backup** to save a copy outside the iPad.

> **Important:** Records are saved in the browser's local storage. Clearing website data or changing browsers/devices may remove access to local records. Keep separate backups.

## Recording attendance

1. Open **Roll**.
2. Tap the **date** field and select the date to record or review.
3. Select **Morning** (AM) or **Afternoon** (PM). Each session has a separate roll.
4. Tap a member's name to cycle through:
   - **First tap:** Present in person.
   - **Second tap:** Attending online.
   - **Third tap:** Clear attendance (not marked present).
5. Use **Search Name** to filter the list.
6. Choose **Families** or **Z–A List** to change the arrangement.
7. Use **Zoom −** and **Zoom +** to adjust the display size.

The summary shows **Members Present**, the in-person/online breakdown, **Visitors Today**, and **Visitors, Running Total**.

There is no separate attendance Save button: changes are saved as you tap.

## Managing members

### Add a member

1. Open **Members**.
2. Enter **First Name** and **Last Name**.
3. Choose a **Status**: **Bro**, **Sis** or **Youth**.
4. If appropriate, choose **Married to** or **Child of**, then select a **Linked Member** already in the directory.
5. Choose **Active** or **Inactive**. If inactive, enter a reason and date.
6. Tap **Add Member** and check the member list.

> The form does not enforce every field. For reliable records, always enter both names and a status.

### Edit a member

1. Find the person on **Members**, using **Search Name** if necessary.
2. Tap **Edit**.
3. Update details and tap **Save Changes**, or tap **Cancel**.

### Make a member inactive or active

- To deactivate, edit the member, select **Inactive**, provide a reason and **Date Made Inactive**, then save.
- To reactivate, open **Inactive** and tap **Make Active**.

### Delete a member

On **Members**, tap **Delete**, then **Tap Again To Delete** to confirm.

> **Caution:** Deletion also removes that member's recorded attendance references. Use **Inactive** instead when you want to preserve the member's history.

## Recording visitors

1. On **Roll**, tap **Jump To Visitors** or scroll down.
2. Enter **Visitor Name** and optionally **Home Ecclessia**.
3. Select **Bro**, **Sis** or **Youth**.
4. Select **In Person** or **Online**.
5. Tap **Add Visitor**.

For returning visitors, select their name under **Previous Visitors**. You can sort suggestions by **Surname** or **Most Frequent**.

For a visitor already recorded in the current session, use the **In Person / Online** button to change attendance mode, or **Remove** to remove that visit.

The **Visitors** tab lists visitors, visit counts and dates. Repeat visitors are matched by name, so use consistent spelling.

## Looking up attendance history

### By date

1. Open **History**.
2. Under **Look Up A Date**, select a date.
3. Review the separate **Morning** and **Afternoon** summaries, including totals, member/visitor categories and name lists.

### By person

1. In **History**, open **Choose A Member Or Visitor**.
2. Select a name.
3. Review the recorded attendance dates and whether attendance was online or in person.

Member history shows sessions attended out of sessions with recorded attendance. Visitor history shows recorded visits.

## Attendance reports

1. Open **History** and scroll to **Running Tally**.
2. Select the required year.
3. Read the **Morning Tally** and **Afternoon Tally** tables.

Each table shows monthly counts for **Bro**, **Sis**, **Youth**, **Visitors** and **Audio**, plus quarterly and yearly totals.

- **Audio** counts online members and visitors.
- The other columns count in-person attendance.
- Monthly and yearly totals add attendances across sessions, not unique individuals.

The supplied version displays these reports on screen but has no dedicated CSV or PDF report-download button.

## Importing and exporting members

### Import CSV or Excel

1. Open **Members** or **Data**.
2. Choose a file under **Import From CSV Or Excel** / **Import Members**.
3. Select a `.csv` or `.xlsx` file containing a header row.
4. Review the import message and check the member list.

Recommended columns:

| Column | Example |
| --- | --- |
| First name | Alex |
| Last name | Example |
| Status | Bro |
| Married to / child of | Married to Sam Example |

The importer skips existing members with matching first and last names (case-insensitive). Save older `.xls` files as `.xlsx` before importing.

### Export members

1. Open **Members**.
2. Tap **Export Members To CSV**.
3. Save or share `roll-members.csv` through your browser.

This export contains names, statuses and relationship text. It does **not** export attendance history.

## Backup and restore

### Create a backup

1. Open **Data**.
2. Tap **Copy Backup**.
3. Paste the copied JSON text into a secure document or note and keep it outside the iPad.

### Restore a backup

1. Open **Data**.
2. Paste saved JSON into **Paste A Backup Here To Restore**.
3. Tap **Restore Backup**.
4. Check members and attendance history.

> **Warning:** Restoring replaces the currently loaded local records. Save a separate backup first. Backup content includes personal and attendance information.

## Optional Google Sheets synchronisation

Sunday Roll can work offline without Google Sheets. Sync is optional and **manual**, using the orange **Sync** button.

### Connect a spreadsheet

1. Create a Google spreadsheet with three tabs named exactly **Members**, **Attendance** and **Visitors**.
2. Open **Data** in Sunday Roll and expand **Setup Steps And Script**.
3. Tap **Copy Script**.
4. In Google Sheets, select **Extensions → Apps Script** and paste the script.
5. Change `ACCESS_CODE` from the default to a private code and save.
6. Deploy the script as a **Web app**, using **Execute as: Me** and **Who has access: Anyone**, as specified in the app's setup instructions.
7. Copy the deployed Web app URL ending in `/exec`.
8. Back in **Data**, enter the **Web App URL** and matching **Access Code**, then tap **Save And Connect**.
9. Tap **Sync** and check the status message.

**Administrator note:** The code expects **Members A–K**, **Attendance A–F** and **Visitors A–H**. Its visible setup instructions do not provide all spreadsheet header names. Verify the sheet layout and access permissions before using real member data. A deployment accessible to **Anyone** presents a privacy/security risk even when an access code is required.

When using more than one device, sync before and after edits and avoid simultaneous changes to the same records.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A new member is not visible | Clear **Search Name**, check **Inactive**, refresh and confirm the record persists. |
| Attendance appears missing | Confirm the selected **date** and **Morning/ Afternoon** session, then check **History**. |
| Import fails | Use `.csv` or `.xlsx` with a header row; convert old `.xls` files. |
| Sync is unavailable | Configure the **Web App URL** and **Access Code** on **Data**. |
| Sync reports an error | Check the `/exec` URL, Apps Script deployment access, code and exact tab names. |
| Records disappear after clearing browser data | Restore a saved backup or retrieve records from the configured Google sheet if available. |

## Good practice

- Verify the **date** and **Morning/Afternoon** selection before marking attendance.
- Check member and visitor totals at the end of each session.
- Keep regular backups outside the iPad.
- Limit access to member and attendance information.
- Confirm a successful sync before changing devices.

---

*Source: supplied `index.html` Sunday Roll application code. This manual documents its visible interface and implemented logic.*
