# MeaFolia Examples

Minimal runnable examples for MeaFolia's public anonymous scheduling capability (`schedule.find_slots@1.0.0`).

## 1. Call the live public API (zero dependencies, Python 3.8+)

```bash
python3 -B find-slots/discover.py https://meafolia.com --list
python3 -B find-slots/discover.py https://meafolia.com --stdin < find-slots/request.json
python3 -B find-slots/discover.py https://meafolia.com --minutes 61
```

See [find-slots/HTTP.md](find-slots/HTTP.md) for the full RFC 9727 discovery flow.

## 2. Run offline without network access

```bash
python3 -B find-slots/find_slots.py
```

Compare the output with `find-slots/expected.json` (`09:30–10:00 UTC` for 30 minutes, `09:30–10:30 UTC` for 60 minutes, `no_overlap` for 61 minutes). Inputs use anonymous integer UTC minute offsets on a single day; no bookings or invitations are created.

## Links

- Site & docs: [https://meafolia.com/developers](https://meafolia.com/developers)
- Module reference: [https://meafolia.com/modules/find-slots](https://meafolia.com/modules/find-slots)
- License: MIT ([LICENSE](LICENSE))
