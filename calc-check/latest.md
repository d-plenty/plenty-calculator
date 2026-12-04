# calc-check: success

- commit: 21e4ae878782bef31417181a3d24207a283c26aa
- ref: checks
- run: https://github.com/plentysoftware/plenty-calculator/actions/runs/47240371460
- time: 2026-12-04T01:44:22Z

## Errors
```
```
## End of the log
```
# Calculator check: org.plentysoftware.calculator.debug

/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):

## Sums

- PROBLEM: answers as you type: 200 + 10% shows = 220 before Equals
- PROBLEM: 200 + 10% = 220
- ok: 0.1 + 0.2 = 0.3
- ok: carrying on from the answer reads "0.3 +" (screen: ['Earlier: 0.1 + 0.2 = 0.3', '0.3 +'])
- ok: 1 ÷ 0 says it can't divide by 0

## History

- PROBLEM: history shows the sums just worked out

## Turned on its side mid-sum

- ok: the screen really turned sideways
- ok: the sum is still there after turning sideways
- ok: its answer still shows as you type, sideways
- ok: the screen turned back upright
- ok: the sum is still there after turning back

## Killed in the background

/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:139: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
- ok: the sum is still there after Android closed the app in the background

## A very long sum

- ok: still working after 320 key presses
- ok: no crash
3 problems
```
