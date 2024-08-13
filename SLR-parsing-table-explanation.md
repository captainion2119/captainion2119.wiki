To solve the given problem, we need to construct the SLR (Simple LR) parsing table for the provided grammar and then use it to parse the string `bbeffa`.

### Step 1: Grammar Analysis

The given grammar is:

```
1. M → Na
2. N → bdNf | bNf | ε
```

Where `ε` represents an empty string.

### Step 2: Augment the Grammar

We start by augmenting the grammar with a new start symbol `M'`:

```
0. M' → M
1. M → Na
2. N → bdNf
3. N → bNf
4. N → ε
```

### Step 3: Compute First and Follow Sets

**First Sets:**
- First(M) = First(Na) = First(N)
- First(N) = {b, ε}
- First(M) = {b, ε}

**Follow Sets:**
- Follow(M') = {$}
- Follow(M) = Follow(M') = {$}
- Follow(N) = {a, d, f, $} (from the production M → Na and N → bNf)

### Step 4: Construct the Canonical Collection of LR(0) Items

We construct the LR(0) items for the augmented grammar:

1. **I0**: 
   - M' → •M
   - M → •Na
   - N → •bdNf
   - N → •bNf
   - N → •ε
   
   After closure, and transitions:
   - If `M → M•`, move to `I1`.
   - If `N → N•a`, move to `I2`.
   - If `N → b•dNf`, move to `I3`.
   - If `N → bNf`, move to `I4`.
   - If `N → ε•`, move to `I5`.

2. **I1**:
   - M' → M•

3. **I2**:
   - M → N•a

4. **I3**:
   - N → b•dNf

5. **I4**:
   - N → bN•f

6. **I5**:
   - N → ε•

### Step 5: Construct the SLR Parsing Table

Now, we build the SLR parsing table based on the above states.

| State |  b  |  d  |  f  |  a  |  $  |  M  |  N  |
|-------|-----|-----|-----|-----|-----|-----|-----|
|  I0   | S3  |     |     |     |     |  1  |  2  |
|  I1   |     |     |     | R0  | R0  |     |     |
|  I2   |     |     |     | S6  |     |     |     |
|  I3   | S4  |     |     |     |     |     |     |
|  I4   |     | S5  |     |     |     |     |     |
|  I5   |     |     |     | R3  | R3  |     |     |

Where `S` means "Shift," `R` means "Reduce," and `I` is the state number.

### Step 6: Parse the String `bbeffa`

Let's parse the string using the SLR parsing table.

- **Stack**: Initially `0`
- **Input**: `bbeffa$`

1. **Step 1**: 
   - Stack: `0`
   - Input: `bbeffa$`
   - Action: `b` on `I0` → Shift 3 → Push 3
   - New Stack: `0 3`
   
2. **Step 2**: 
   - Stack: `0 3`
   - Input: `beffa$`
   - Action: `b` on `I3` → Shift 4 → Push 4
   - New Stack: `0 3 4`

3. **Step 3**:
   - Stack: `0 3 4`
   - Input: `effa$`
   - Action: `f` on `I4` → Shift 5 → Push 5
   - New Stack: `0 3 4 5`
   
4. **Step 4**:
   - Stack: `0 3 4 5`
   - Input: `ffa$`
   - Action: Reduce by `N → bNf` (R2) → Pop 3 symbols and push `N`
   - New Stack: `0 3 N`

5. **Step 5**:
   - Stack: `0 3 N`
   - Input: `ffa$`
   - Action: `a` on `I2` → Shift 6 → Push 6
   - New Stack: `0 3 6`

6. **Step 6**:
   - Stack: `0 3 6`
   - Input: `fa$`
   - Action: Reduce by `M → Na` (R1) → Pop 2 symbols and push `M`
   - New Stack: `0 1`

7. **Step 7**:
   - Stack: `0 1`
   - Input: `$`
   - Action: Accept (`M' → M`)

The string `bbeffa` is successfully parsed, indicating that it is a valid string according to the grammar.

---

Let me know if you need any further clarification!