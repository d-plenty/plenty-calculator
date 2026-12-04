# Calculator check: org.plentysoftware.calculator.debug

## Problems

- answers as you type: 200 + 10% shows = 220 before Equals
- 200 + 10% = 220
- history shows the sums just worked out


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

- ok: the sum is still there after Android closed the app in the background

## A very long sum

- ok: still working after 320 key presses
- ok: no crash
