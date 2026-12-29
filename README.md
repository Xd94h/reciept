![Manual Entry Portal](banner.svg)

```diff
+ [BOOT] Manual Entry Portal
+ [INFO] Single HTML file. No server. No install.
+ [INFO] Data stays in your browser, on your PC.
```

## `> ./run`

```diff
+ 1. Open receipt-portal.html in Chrome
+ 2. Login ID : admin
+ 3. Password : admin
+ 4. Tick "Remember me" only on your own PC
```

## `> ls features/`

```diff
+ dashboard/      stats and recent receipts
+ new-entry/      applicant form, editable fee (default ₹350)
+ receipts/       search, sort, Copy, Excel, CSV, PDF, Ack Slip upload
+ receipt-editor/ text, images, fields, colours, background
+ share/          JPEG, PDF, WhatsApp
```

## `> backup --help`

```diff
+ Design : Edit Receipt > Export Design  (receipt-design.mep)
+ Restore: Edit Receipt > Import Design
+ Entries: Receipts > Excel / CSV  (export only, no import)
```

## `> cat warnings.log`

```diff
- Clearing browser site data deletes your saved entries.
- The admin login only hides the screen. It is not real security.
- Stored data is not encrypted. Do not use a shared computer.
- Excel export needs an internet connection.
- Receipts are private service slips, not official UIDAI acknowledgements.
```

```diff
+ root@portal:~$ exit
```
