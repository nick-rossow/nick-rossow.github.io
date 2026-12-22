---
title: Sunday Roll User Manual
---

# Sunday Roll User Manual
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

[Open web app on device] (https://nick-rossow.github.io/index.html)

The navigation tabs are:

| Tab | Purpose |
| --- | --- |
| **Roll** | Record morning and afternoon attendance of members and visitors. |
| **Members** | Add, edit members. |
| **Inactive** | Review and reactivate inactive members. |
| **Visitors** | Review visitor histories and repeat visits. |
| **History** | Look up past attendance and view tallies. |
| **Data** | Import records, configure sync and manage backups. |

### First-time setup

1. Open **Data** tab - **See Nick for details.**
2. Enter URL for google sheet webapp using the link provided - should start with https://script.google.com and end with /exec
3. Enter Access Code 

> **Important:** Records are saved in the browser's local storage IF Google Sheet connection not setup. Clearing website data or changing browsers/devices may remove access to local records. Ensure you press the SYNC button frequently to avoid data loss. 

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
7. Ensure you click the **Sync** button to save the records to the google drive.
8. Use **Zoom −** and **Zoom +** to adjust the display size.

The summary box at the top of the page shows **Members Present**, the in-person/online breakdown and **Visitors Today**.


## Managing members

### Add a member

1. Open **Members**.
2. Enter **First Name** and **Last Name**.
3. Choose a **Status**: **Bro**, **Sis** or **Youth**.
4. If appropriate, choose **Married to** or **Child of**, then select a **Linked Member** already in the directory.
5. Choose **Active** or **Inactive**.
6. Optionally add a comment eg. Transferrred from, Baptised 
7. Tap **Add Member** and check the member list.

> The form does not enforce every field. For reliable records, always enter both names and a status.

### Edit a member

1. Find the person on **Members**, using **Search Name** if necessary.
2. Tap **Edit**.
3. Update details eg adding a comment such as Baptised on date and tap **Save Changes**, or tap **Cancel**.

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

> **Caution:** Deletion of the only visit for a visitor deletes the record of the visitor, and will need to be all details will need to be entered again. 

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
#### Caution - See Nick before doing this!!

1. Open **Data**.
2. Paste saved JSON into **Paste A Backup Here To Restore**.
3. Tap **Restore Backup**.
4. Check members and attendance history.

> **Warning:** Restoring replaces the currently loaded local records. Save a separate backup first. Backup content includes personal and attendance information.

## Best practice use

- Verify the **date** and **Morning/Afternoon** selection before marking attendance.
- Check member and visitor totals at the end of each session.
- Keep regular backups outside the iPad by pressing the sync button frequently.
- Limit access to member and attendance information eg Ensure iPad has passcode set, don't share setup Access Code etc.
- Confirm a successful sync before changing devices.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A new member is not visible | Clear **Search Name**, check **Inactive**, refresh and confirm the record persists. |
| Attendance appears missing | Confirm the selected **date** and **Morning/ Afternoon** session, then check **History**. |
| Import fails | Use `.csv` or `.xlsx` with a header row; convert old `.xls` files. |
| Sync is unavailable | Configure the **Web App URL** and **Access Code** on **Data**. |
| Sync reports an error | Check the `/exec` URL, Apps Script deployment access, code and exact tab names. |
| Records disappear after clearing browser data | Restore a saved backup or retrieve records from the configured Google sheet if available. |---

