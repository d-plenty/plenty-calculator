# calc-check: success

- commit: 8467bfeafdc51b572d316b6b675605f2b3395e29
- ref: calc-0.4
- run: https://github.com/plentysoftware/plenty-calculator/actions/runs/47531325430
- time: 2026-12-05T15:00:47Z

## Errors
```
```
## End of the log
```
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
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
- ok: sideways, history opens all the way and shows the newest sum
- ok: sideways, Settings opens
- ok: the screen turned back
- ok: the sum is still there after turning back

## Killed in the background

/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
/home/runner/work/plenty-calculator/plenty-calculator/tools/calc_check.py:193: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  if find(desc="Equals"):
- ok: the sum is still there after Android closed the app in the background

## A very long sum

- ok: still working after 320 key presses

## Scientific: memory and fractions

- ok: M+ puts 5 in memory and the display shows M
- ok: MR puts 5 into the sum
- ok: a/b shows 3 ÷ 4 as 3/4

## Converter

- ok: 25.4 cm is 10 in (screen: ['25.4', '10', '7', '8'])
- ok: typing 1 in the inch box shows 2.54 cm
- ok: currency asks before going online
- ok: Keep off keeps currency off

## Tools

- ok: Percent and discount opens
- PROBLEM: Tip and split opens
- PROBLEM: no mode menu in the top bar (wanted Date maths)
- PROBLEM: no mode menu in the top bar (wanted Loan and interest)
- PROBLEM: no mode menu in the top bar (wanted Unit price)
- PROBLEM: no mode menu in the top bar (wanted Trip fuel cost)
- PROBLEM: no mode menu in the top bar (wanted Number bases)
- PROBLEM: no mode menu in the top bar (wanted GST)
- PROBLEM: no mode menu in the top bar (wanted Basic)
- PROBLEM: back to Basic from the menu
- PROBLEM: CRASH:
```
tSpecifierParser.<init>(Formatter.java:2778)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at java.util.Formatter.parse(Formatter.java:2711)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2660)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at java.util.Formatter.format(Formatter.java:2614)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at java.lang.String.format(String.java:4058)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.content.res.Resources.getString(Resources.java:573)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.content.Context.getString(Context.java:916)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.ToolScreens.s(ToolScreens.kt:33)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.ToolScreens.split(ToolScreens.kt:180)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.ToolScreens.view(ToolScreens.kt:43)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.MainActivity.build(MainActivity.kt:186)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.MainActivity.switchTo(MainActivity.kt:310)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.MainActivity.modeMenu$lambda$2$0(MainActivity.kt:278)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.MainActivity.$r8$lambda$sajum1AFtyFnt76rP-lJJtwFGKE(Unknown Source:0)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at org.plentysoftware.calculator.MainActivity$$ExternalSyntheticLambda37.onClick(D8$$SyntheticClass:0)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.view.View.-$$Nest$mperformClickInternal(Unknown Source:0)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.view.View$PerformClick.run(View.java:30156)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.os.Handler.handleCallback(Handler.java:958)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-05 15:00:14.024 18213 18213 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)

```
10 problems
```
