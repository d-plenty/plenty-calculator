# calc-check: success

- commit: 9e5f1cb4d34fd7d024dfe5559cbab4790f373be3
- ref: main
- run: https://github.com/plentysoftware/plenty-calculator/actions/runs/47248447131
- time: 2026-12-04T02:28:24Z

## Errors
```
```
## End of the log
```
# Calculator check: org.plentysoftware.calculator.debug

/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):

## Sums

- ok: answers as you type: 200 + 10% shows = 220 before Equals
- ok: 200 + 10% = 220
- ok: 0.1 + 0.2 = 0.3
- ok: carrying on from the answer reads "0.3 +" (screen: ['Earlier: 0.1 + 0.2 = 0.3', '0.3 +'])
- ok: 1 ÷ 0 says it can't divide by 0

## History

- ok: history shows the sums just worked out

## Turned on its side mid-sum

- ok: the screen really turned
- ok: the sum is still there after turning sideways
- ok: its answer still shows as you type, sideways
- ok: sideways, history opens all the way and shows the sums
- ok: sideways, Settings opens
- ok: the screen turned back
- ok: the sum is still there after turning back

## Killed in the background

/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:140: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
- ok: the sum is still there after Android closed the app in the background

## A very long sum

- ok: still working after 320 key presses
- ok: no crash
0 problems
```
