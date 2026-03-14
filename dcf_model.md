# DCF Model: Constellation Software (CSU.TO)

## Current Market Data

| Field | Value |
|-------|-------|
| **Stock Price (CAD)** | _[filled at setup]_ |
| **Shares Outstanding** | 21.2M |
| **Market Cap** | _[calculated at setup]_ |

---

## Assumptions

### Revenue

| Year | Growth Rate | Revenue (CAD B) |
|------|------------|-----------------|
| **Base (TTM)** | — | 9.8 |
| **Y1** | 20% | _[calculated]_ |
| **Y2** | 18% | _[calculated]_ |
| **Y3** | 16% | _[calculated]_ |
| **Y4** | 14% | _[calculated]_ |
| **Y5** | 12% | _[calculated]_ |

### Free Cash Flow Margins

| Year | FCF Margin |
|------|-----------|
| **Y1** | 25% |
| **Y2** | 25% |
| **Y3** | 24% |
| **Y4** | 24% |
| **Y5** | 23% |

### Fixed Parameters

| Parameter | Value |
|-----------|-------|
| **WACC (Discount Rate)** | 8% |
| **Terminal Growth Rate** | 2% |

---

## Calculation

_[Filled each session with full arithmetic. Example format below.]_

### Revenue Projections
```
Base:  $9.8B
Y1:    $9.8B × 1.20 = $__B
Y2:    $__B × 1.18  = $__B
Y3:    $__B × 1.16  = $__B
Y4:    $__B × 1.14  = $__B
Y5:    $__B × 1.12  = $__B
```

### Free Cash Flow
```
Y1 FCF: $__B × 0.25 = $__B
Y2 FCF: $__B × 0.25 = $__B
Y3 FCF: $__B × 0.24 = $__B
Y4 FCF: $__B × 0.24 = $__B
Y5 FCF: $__B × 0.23 = $__B
```

### Present Value of FCFs
```
PV Y1: $__B / 1.08^1 = $__B
PV Y2: $__B / 1.08^2 = $__B
PV Y3: $__B / 1.08^3 = $__B
PV Y4: $__B / 1.08^4 = $__B
PV Y5: $__B / 1.08^5 = $__B
Sum PV FCFs: $__B
```

### Terminal Value
```
Terminal FCF:    $__B × 1.02 = $__B
Terminal Value:  $__B / (0.08 - 0.02) = $__B
PV of Terminal:  $__B / 1.08^5 = $__B
```

### Valuation
```
Enterprise Value:          $__B
Intrinsic Value Per Share: $__B / 21.2M = $__
Current Stock Price:       $__
Margin of Safety:          (_% )
```

---

## Change Log

| Session | Change | Rationale |
|---------|--------|-----------|
| 0 | Initial assumptions | Baseline — reasonable estimates before research |
| _[updated each session]_ | | |
