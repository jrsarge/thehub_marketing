# The Hub — Gear Room demo

A standalone, client-side prototype for showing prospective users the Gear Room and admin experience. Open `index.html` in a browser or run a static server, for example:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000. No installation, login, database, or backend is required. All sample inventory, requests, photos added in the demo, and admin changes live in memory and reset on refresh. Sample photos are included in `images/`.

Try requesting gear, then use **Admin view** to approve it, mark it picked up and returned, or manage inventory. Approved reservations are checked for overlapping dates and available quantity. This demo does not send messages or share data between visitors.
