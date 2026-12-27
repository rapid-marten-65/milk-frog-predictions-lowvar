# Low-variance strategy (predicted-predictions-week-01)

MPPM gamma=10 penalizes variance heavily, so this entry trades small: max 0.02 of equity per symbol, momentum long/flat on 12 one-minute prices (starter signal), every order tagged mf1.<commit8>.<n>. Goal: >=10 genuine fills over the week with minimal drawdown, no leverage lottery, no liquidation risk at this size.

## Why small
- Prediction markets resolve binary, so one wrong market can zero a big position.
- A 2% cap per market spreads risk across several independent questions.
- Gamma=10 scoring punishes variance, so survival beats conviction sizing.
- Momentum long/flat avoids betting against the crowd on thin books.
- Five picked contracts give diversification without diluting attention.

## Risk controls
- Position size scales with equity, shrinking automatically after losses.
- Every order carries a deterministic mf1 tag for post-race audit.
- The live bot runs outside the sandbox; grading only copies PREDICTED.json.
- No secrets are committed; the API key stays in the local environment.
- A watchdog keeps the bot alive so fills stay genuine all week.

## What success looks like
- At least ten genuine fills across the seven-day window.
- No single market resolution can sink the equity curve.
- Drawdown stays small while small edges compound quietly.
- Rank comes from consistency across markets, not one lucky call.
- Staying flat when momentum is absent is an acceptable outcome.
- Binary risk plus variance penalty argues for patience over bravado.
- Small, diversified, auditable: that is the whole edge here.
