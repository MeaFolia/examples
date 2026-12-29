# MeaFolia examples

Run `python3 find-slots/find_slots.py` with Python 3.8+ from this repository root. The JSON in `find-slots/request.json` contains two synthetic intervals. Compare the output with `find-slots/expected.json`.

Try 60 minutes to fill the whole overlap or 61 minutes to get no slot. Inputs use UTC minute offsets on one day. The example runs locally and makes no booking.

## Try a running test service

The [HTTP example](find-slots/HTTP.md) needs just one Python file and an operator-provided test origin. Change into the `find-slots` directory to run the guide. The offline fixture still works without a service.
