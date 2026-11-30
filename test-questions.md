# Test Questions and Starter Code

This document collects the questions and starter formats shared in the images and
messages. It contains no solutions or answer key. Examples include the inputs
shown, but their expected outputs are omitted for practice.

## 1. FIX-Style Order Validation

Given an array of simplified FIX-style order messages and an integer
`maxNotional`, validate each order and return the valid order IDs followed by
counts of invalid messages.

### Input format

Each message is a string of fields separated by `|`. Each field has the form
`tag=value`.

```text
35=D|11=ORD1|55=VOD.L|54=1|38=100|44=120.5
```

Required tags:

| Tag | Meaning |
| --- | --- |
| `35` | Message type |
| `11` | Order ID |
| `55` | Symbol |
| `54` | Side: `1` for buy, `2` for sell |
| `38` | Quantity |
| `44` | Price |

### Validation rules

An order is valid only if all of the following hold:

- Tag `35` is exactly `D`.
- Every required tag appears exactly once.
- The order ID and symbol are non-empty.
- Side is `1` or `2`.
- Quantity is a positive integer.
- Price is a positive decimal number.
- Quantity multiplied by price is less than or equal to `maxNotional`.

Unknown extra tags should be ignored. A malformed field, such as a field
without `=`, makes the message invalid.

Each invalid message contributes to at most one reason. Apply this precedence:

1. `MISSING_FIELD`
2. `DUPLICATE_FIELD`
3. `INVALID_VALUE`
4. `NOTIONAL_EXCEEDED`

### Output format

Return a string array containing:

1. One `VALID:<order_id>` element per valid order, in input order.
2. Exactly four count elements, in this order:
   - `MISSING_FIELD:<count>`
   - `DUPLICATE_FIELD:<count>`
   - `INVALID_VALUE:<count>`
   - `NOTIONAL_EXCEEDED:<count>`

### Example input

```text
messages = [
    "35=D|11=ORD1|55=VOD.L|54=1|38=100|44=120.5",
    "35=D|11=ORD2|55=BARC.L|54=3|38=100|44=50",
    "35=D|11=ORD3|55=LSEG.L|54=2|38=100000|44=90"
]
maxNotional = 500000
```

### C++ function format

```cpp
vector<string> solution(vector<string>& A, int Y);
```

`A` contains the messages and `Y` is `maxNotional`.

### Rough C++ outline shared

This is the original rough outline, not a completed or corrected solution.

```cpp
// you can use includes, for example:
// #include <algorithm>
#include<bits/stdc++.h>

// you can write to stdout for debugging purposes, e.g.
// cout << "this is a debug message" << endl;

void findValid(string s) {
    unordered_map<string,int> tagCount;
    bool invalid = false;
    size_t equals = s.find('=');

    if(equals == string::npos || equals == 0) invalid = true;
    else {
        string tag = s.substr(0,equals);
        string value = s.substr(equals+1);

        tagCount[tag]++;
    }
}

void solution(string &s) {
    while(true) {
        string part;
        size_t fbar = s.find('1', start);

        if(fbar == string::npos) {
            part = message.substr(start);

        } else {
            part = s.substr(start, fbar-start);
        }

        // we call the above function

        if(fbar == string::npos) break;
    }
}

vector<string> solution(vector<string> &A, int Y) {
    // Implement your solution here
    vector<string> ans;
    int mf = 0;
    int df = 0;
    int iv = 0;
    int ne = 0;
    vector<int> ans(4,0);

    int n = A.size();

    for(int i=0;i<n;i++) {

    }
}
```

## 2. Service Deployment Dependencies

A deployment pipeline must roll out a set of services. A dependency is given
as:

```text
[service, depends_on]
```

`service` cannot be deployed until `depends_on` has already been deployed.

A service cannot be deployed if it:

- Is part of a dependency cycle; or
- Depends directly or indirectly on a service that is part of a cycle.

A dependency on itself, `[service, service]`, is also a cycle.

### Required result

Return:

```text
[blocked_services, deployment_waves]
```

- `blocked_services` contains every service that cannot be deployed, sorted
  alphabetically and without duplicates.
- `deployment_waves` is a list of lists. Each wave contains every service
  that can be deployed in parallel after all earlier waves have finished.
- A service joins a wave as soon as every service it depends on was deployed
  in an earlier wave.
- Blocked services never appear in a wave.
- Services within each wave are sorted alphabetically.

### Additional rules

- A service mentioned only as someone else's `depends_on` has no dependencies
  of its own.
- Duplicate dependency pairs do not change the result.
- An empty dependency list means there are no services; return `[[], []]`.

### Example inputs

```text
[
    ["A", "B"],
    ["B", "C"],
    ["C", "A"],
    ["D", "E"],
    ["E", "F"]
]
```

```text
[
    ["X", "X"],
    ["Y", "X"],
    ["Z", "W"],
    ["Z", "W"],
    ["P", "Q"]
]
```

### Constraints

- `0 <= length(dependencies) <= 2,000`.
- There are at most 1,000 distinct services, and zero exactly when
  `dependencies` is empty.
- Every service name is a single whitespace-free token.

### C++ starter

```cpp
#include <vector>
#include <string>
#include <utility>
using namespace std;

using Dependency = pair<string, string>;
using Result = pair<vector<string>, vector<vector<string>>>;

Result solution(vector<Dependency>& dependencies) {
    // Write your solution here
    return {};
}
```

### Python starter

```python
def solution(dependencies):
    # dependencies: list of [service, depends_on] pairs
    # Write your solution here
    return [[], []]
```

## 3. Order Book Best Bid/Ask (Bugfix)

The supplied implementation maintains an order book from a stream of update
events, but contains a bug. Fix it without changing the function name or
signature.

### Input format

`events` is a list of `(side, price, quantity)` records:

- `side` is `BID` or `ASK`.
- If `quantity` is zero, remove that price level from the corresponding side.
  Removing a level that is not present is a no-op.
- Otherwise, set the price level to the supplied quantity. This can create a
  new level or replace the quantity of an existing level.

### Output format

Return `[best_bid, best_ask]`:

- `best_bid` is the highest bid price with an active quantity greater than
  zero, or `None` if there is no active bid.
- `best_ask` is the lowest ask price with an active quantity greater than
  zero, or `None` if there is no active ask.

### Constraints

- `0 <= length(events) <= 3,000`.
- Prices and quantities are non-negative and fit comfortably in a standard
  double-precision floating-point number.

### Python starter as shared

The following is the original buggy starter, not a solution.

```python
def solution(events):
    # events: list of (side, price, quantity) -- side is "BID" or "ASK"
    # returns: [best_bid, best_ask] -- highest active bid price and lowest
    #   active ask price (each None if that side has no active levels)
    bids = {}
    asks = {}
    for side, price, quantity in events:
        book = bids if side == "BID" else asks
        book[price] = quantity
    best_bid = max(bids.keys()) if bids else None
    best_ask = min(asks.keys()) if asks else None
    return [best_bid, best_ask]
```

## 4. Corporate Trade Reconciliation with Tolerance (Bugfix)

Two back-office systems, A and B, record trades they believe were executed.
Fix the supplied implementation without changing its name or signature.

A trade in system A matches system B if and only if:

1. System B has a record with the same `trade_id`.
2. That `trade_id` occurs exactly once in system B. An ID appearing more than
   once in B is unreliable and cannot match.
3. `abs(price_a - price_b) <= tolerance`.

### Input and output

- `system_a` and `system_b` are lists of `(trade_id, price)` records.
- `trade_id` is a whitespace-free token. A price may be positive, negative, or
  fractional.
- `tolerance` is one non-negative number applied to every comparison.
- Return the sorted list of trade IDs from A that match B.
- IDs found only in A or only in B are absent from the output; they are not
  errors.
- Trade IDs are unique within A.

### Constraints

- `0 <= length(system_a), length(system_b) <= 5,000`.
- `tolerance >= 0`.
- Prices and tolerance fit comfortably in standard double precision.

### Python starter as shared

The following is the original buggy starter, not a solution.

```python
def solution(system_a, system_b, tolerance):
    # system_a, system_b: list of (trade_id, price)
    # tolerance: matches allowed within abs(price_a - price_b) <= tolerance
    # returns: sorted list of trade_ids matched between the two systems (see README)
    b_by_id = {trade_id: price for trade_id, price in system_b}
    matched = []
    for trade_id, price in system_a:
        if trade_id in b_by_id:
            if abs(price - b_by_id[trade_id]) < tolerance:
                matched.append(trade_id)
    return sorted(matched)
```

## 5. Monitoring Windows and SLA Breaches

A monitoring system records one sample per minute:

```text
[requests, errors, p95_latency]
```

Consider every window of `k` consecutive minutes and return the starting
indices of all windows that breach the SLA, in ascending order. There are
`length(metrics) - k + 1` such windows when `length(metrics) >= k`.

A window breaches the SLA if either condition is true:

1. Its total error rate is greater than `error_threshold`, where:

   ```text
   error rate = sum(errors in window) / sum(requests in window)
   ```

   If the total requests are zero, define the error rate as zero. Such a
   window never breaches on error rate alone.

2. The maximum `p95_latency` in the window is greater than
   `latency_threshold`.

Both comparisons are strict: equality with a threshold is not a breach. If
`length(metrics) < k`, return an empty list.

### Example input: boundaries and zero requests

```text
metrics = [
    [0, 0, 100],
    [0, 0, 100],
    [4, 1, 500],
    [4, 1, 500]
]
k = 2
error_threshold = 0.25
latency_threshold = 500
```

The first example in the screenshots is only partially visible, so its
complete input is not reproduced here.

### Constraints and comparison requirement

- `0 <= length(metrics) <= 200,000`.
- `1 <= k <= 200,000`.
- Requests, errors, and p95 latency are integers.
- `0 <= requests <= 1,000,000`, `0 <= errors <= requests`, and
  `0 <= p95_latency <= 1,000,000`.
- Both thresholds are non-negative decimal numbers given with at most four
  decimal digits.
- Compare the divided rate using ordinary double-precision arithmetic:
  `sum(errors) / sum(requests) > error_threshold`. The rearranged
  multiplication comparison can produce a false breach at a tie.
- The solution should run in approximately `O(length(metrics))` time;
  recomputing each window from scratch may time out.

### C++ starter

```cpp
#include <vector>
#include <tuple>
using namespace std;

using Metric = tuple<long long, long long, double>;   // requests, errors, p95_latency (all integral; latency just arrives typed double)

vector<int> solution(vector<Metric>& metrics, int k, double error_threshold, double latency_threshold) {
    // Write your solution here
    return {};
}
```

### Python starter

```python
def solution(metrics, k, error_threshold, latency_threshold):
    # metrics: list of [requests, errors, p95_latency]
    # Write your solution here
    return []
```

## 6. Posterior Probability from Alert Signals

Given multiple independent alert signals, return the posterior probability that
an issue is real. Probabilities are scaled by 1,000,000: `0.1` is represented
as `100000`, and `0.8` as `800000`.

The arrays `fired`, `truePositiveRateScaled`, and
`falsePositiveRateScaled` have the same length:

- `fired[i]` is `1` if the signal fired; otherwise it is `0`.
- `truePositiveRateScaled[i]` is
  `P(signal fires | issue is real)`, scaled by 1,000,000.
- `falsePositiveRateScaled[i]` is
  `P(signal fires | issue is not real)`, scaled by 1,000,000.

### Prior and likelihoods

The prior is not provided directly. Derive it as:

```text
baseRateScaled =
    average(truePositiveRateScaled) - average(falsePositiveRateScaled)
```

Clamp `baseRateScaled` to `[0, 1000000]`, then convert the scaled values back
to decimals.

For a fired signal:

- Likelihood if real = true positive rate.
- Likelihood if not real = false positive rate.

For a signal that did not fire:

- Likelihood if real = `1 - true positive rate`.
- Likelihood if not real = `1 - false positive rate`.

Apply Bayes' rule after each signal. Return the final posterior scaled by
1,000,000 and rounded to the nearest integer.

- If there are no signals, return the derived base rate.
- If both observed likelihoods for a signal are zero, leave the posterior
  unchanged for that signal.

The shared statement does not specify how to calculate an average of an empty
array or how to handle every other possible zero-denominator case.

### Example input

```text
fired = [1]
truePositiveRateScaled = [800000]
falsePositiveRateScaled = [200000]
```

### C++ starter

```cpp
int solution(vector<int> &A, vector<int> &B, vector<int> &C) {
    // Implement your solution here
}
```

Here, `A` is `fired`, `B` is `truePositiveRateScaled`, and `C` is
`falsePositiveRateScaled`.

## 7. Classification Model Calibration

A classification model outputs scores between 0 and 1. Last year, among cases
scored around 0.8, approximately 80% were positive. This year, among cases
scored around 0.8, only 55% are positive.

Which statements are appropriate?

- [ ] **A:** The model may be miscalibrated under current conditions.
- [ ] **B:** The model is still valid because the score is mathematically between 0 and 1.
- [ ] **C:** Data drift or population shift should be investigated.
- [ ] **D:** Thresholds may need review.
- [ ] **E:** The issue can be ignored if training accuracy was high.
- [ ] **F:** Segment-level calibration should be checked.
- [ ] **G:** Input data quality changes could be a cause.
- [ ] **H:** A score of 0.8 always guarantees 80% correctness.
