# Calculator check: org.plentysoftware.calculator.debug

## Problems

- sideways, history opens all the way and shows the sums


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
- PROBLEM: sideways, history opens all the way and shows the sums
- ok: sideways, Settings opens
- ok: the screen turned back
- ok: the sum is still there after turning back

## Killed in the background

- ok: the sum is still there after Android closed the app in the background

## A very long sum

- ok: still working after 320 key presses
- ok: no crash
