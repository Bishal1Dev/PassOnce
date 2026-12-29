# PassOnce

PassOnce is a Python desktop app for issuing single-use QR visitor passes on campus. Each pass has one destination and an expiry time. A visitor who goes to the wrong desk can still use the pass at the right one.

![Reception sets the location and expiry. Staff scan the pass, verify it and record the decision.](docs/images/workflow.svg)

## One pass, three scans

Reception issues a 15-minute library pass. At the computer lab, the app denies entry and leaves the pass active. At the library, it grants entry and marks the pass as used. Scanning a copy of the same QR code now gives **Access denied**.

| First scan at the library | Same pass scanned again |
| --- | --- |
| ![The library admits the sample visitor](docs/images/granted.png) | ![The library rejects the used pass](docs/images/denied.png) |

## How check-in works

Staff can scan a QR code, open a saved QR image or type the code. All three options use the same checks.

![Check-in flowchart. Unknown, used, revoked and expired passes are denied. A wrong location leaves the pass active. Only the correct desk can use it.](docs/images/check-in.svg)

## Issuing and managing passes

| Issue a pass | Review the history |
| --- | --- |
| ![Reception generates a timed library pass](docs/images/ticket.png) | ![The history shows a wrong location, an admission, a repeat attempt and a revocation](docs/images/history.png) |

Reception can search by visitor name, pass number or result and revoke a lost pass. The history shows both the decision at the time of the scan and the pass's current status.

## Inside the prototype

Python handles the entry rules, Tkinter displays the three screens, and OpenCV generates and reads QR codes. The QR contains a random code. SQLite stores its hash alongside the visitor's name, destination, expiry and status in the `passes` table.

The `events` table records when and where each check happened. SQLite saves the admission and the change to **Used** in one transaction. If two scans arrive together, only one can grant entry.

This ST4017CMD classroom prototype simulates several desks on one computer. It checks the pass and leaves identity verification to staff. The screenshots use fictional visitors and a temporary database.
