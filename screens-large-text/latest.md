# screens-large-text: success

- commit: 792591aa38a1fb2fc315b98381fcff0817811c9d
- ref: main
- run: https://github.com/plentysoftware/plenty-calculator/actions/runs/47450302078
- time: 2026-12-05T00:30:29Z

## Errors
```
```
## End of the log
```
/home/runner/work/plenty-calculator/plenty-calculator/plenty-apps/tools/screens.py:284: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calculator/plenty-calculator/plenty-apps/tools/screens.py:284: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calculator/plenty-calculator/plenty-apps/tools/screens.py:284: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calculator/plenty-calculator/plenty-apps/tools/screens.py:284: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back

## light

- light: tab 1: opened AC
- Settings > Numbers and keys, Degrees: opened a new screen or dialog
- Settings > Angles, Degrees: opened a new screen or dialog
- Settings > About Angles: opened a new screen or dialog
- Settings > Decimal places, Auto: opened a new screen or dialog
- Settings > About Decimal places: opened a new screen or dialog
- Settings > Commas in big numbers: changed something on the page
- Settings > About Commas in big numbers: opened a new screen or dialog
- Settings > Vibrate on each key: changed something on the page
- Settings > About Vibrate on each key: opened a new screen or dialog
- Settings > Scientific keys open: changed something on the page
- Settings > About Scientific keys open: opened a new screen or dialog
- Settings > Keep history: changed something on the page
- Settings > About Keep history: opened a new screen or dialog

## dark

- dark: main screen: opened ( )
- dark: tab 4: opened AC
- dark: tab 1: opened AC
- dark: tab 3: opened AC
- dark: tab .: opened AC
- Settings > Numbers and keys, Degrees: opened a new screen or dialog
- Settings > Make it yours: opened a new screen or dialog
- Settings > Accessibility: opened a new screen or dialog
- Settings > Language and region: opened a new screen or dialog
- Settings > Your data: opened a new screen or dialog
- Settings > Privacy and security: opened a new screen or dialog
- Settings > Advanced: opened a new screen or dialog
- Settings > Help: opened another app (com.android.chrome)
- Settings > About: opened a new screen or dialog

## The icon on the home screen

0 problems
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
- ok: carrying on from the answer reads "0.3 +" (screen: ['0.3 +', '+'])
- ok: 1 ÷ 0 says it can't divide by 0

## History

- ok: history shows the sums just worked out

## Turned on its side mid-sum

- ok: the screen really turned
- ok: the sum is still there after turning sideways
- ok: its answer still shows as you type, sideways
- ok: sideways, history opens all the way and shows the newest sum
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
