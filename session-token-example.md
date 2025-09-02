# Session Token Analysis Example

This example demonstrates how to use Burp Suite Sequencer to analyze the randomness of session tokens.

## Scenario

You want to test whether an application's session tokens are sufficiently random and unpredictable.

## Step-by-Step Process

### 1. Identify Token Location

First, identify where session tokens appear in requests:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: JSESSIONID=A1B2C3D4E5F6G7H8; Path=/
```

### 2. Capture Login Request

Intercept a login request that generates new session tokens:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=testuser&password=testpass
```

**Response:**
```http
HTTP/1.1 302 Found
Set-Cookie: JSESSIONID=X9Y8Z7W6V5U4T3S2; Path=/
Location: /dashboard
```

### 3. Send to Sequencer

1. Right-click the login request in Proxy
2. Select "Send to Sequencer"
3. Go to Sequencer tab

### 4. Configure Token Location

In the "Live Capture" tab:

1. **Select Token Location**: Highlight the session token in the response
   ```
   Set-Cookie: JSESSIONID=§X9Y8Z7W6V5U4T3S2§; Path=/
   ```

2. **Configure Request**: Ensure the request will generate new tokens
   - Modify credentials if needed for repeated logins
   - Or use a token refresh endpoint

### 5. Start Live Capture

1. Click "Start live capture"
2. Burp will automatically:
   - Send the request repeatedly
   - Extract tokens from responses
   - Begin statistical analysis

### 6. Monitor Collection

**Sample Collection Progress:**
```
Tokens captured: 150/1000
Current token: A7F3E9D2C8B4F1E6
Analysis status: In progress
Estimated time: 5 minutes
```

**Token Examples:**
```
Token 1: A1B2C3D4E5F6G7H8
Token 2: X9Y8Z7W6V5U4T3S2
Token 3: M5N6O7P8Q9R0S1T2
Token 4: F4G5H6I7J8K9L0M1
Token 5: Z3A4B5C6D7E8F9G0
```

### 7. Analyze Results

After collecting sufficient tokens (recommended: 100+), review the analysis:

#### Entropy Analysis
```
Overall result: POOR
Effective entropy: 32 bits
Theoretical maximum: 128 bits
Reliability: 99%
```

#### Statistical Tests Results
```
Test                    Result    Significance
Chi-squared            PASS      1%
Arithmetic mean        FAIL      5%
Monte Carlo Pi         PASS      1%
Serial correlation     FAIL      1%
Compression           FAIL      N/A
```

#### Character-level Analysis
```
Character position analysis:
Position 1: Limited to A-F (4 bits entropy)
Position 2: Limited to 0-9 (3.3 bits entropy)
Position 3-16: Good randomness (4 bits each)
```

### 8. Interpret Findings

**Poor Randomness Indicators Found:**
- Low effective entropy (32 bits vs 128 bits theoretical)
- Failed arithmetic mean test (bias detected)
- Failed serial correlation test (predictable patterns)
- High compression ratio (patterns detected)

**Specific Issues:**
- First character always A-F (hexadecimal limitation)
- Second character shows bias toward even numbers
- Some positions show correlation with previous tokens

### 9. Vulnerability Assessment

**Risk Level: HIGH**

**Impact:**
- Session tokens are predictable
- Attacker could potentially guess valid session IDs
- Brute force attacks more feasible due to low entropy

**Exploitation Scenario:**
```
If tokens have only 32 bits of entropy:
- 2^32 = ~4.3 billion possible values
- With good hardware: ~1 hour to brute force
- With patterns: Even faster prediction possible
```

## What This Demonstrates

- **Automated Analysis**: Systematic token collection and analysis
- **Statistical Validation**: Multiple tests for comprehensive assessment
- **Pattern Recognition**: Identifying subtle biases and correlations
- **Risk Quantification**: Converting analysis into actionable security findings

## Expected Results

**Secure Implementation:**
- High entropy (close to theoretical maximum)
- Passes all statistical tests
- No predictable patterns
- Low compression ratio

**Insecure Implementation:**
- Low entropy values
- Fails multiple tests
- Visible patterns or biases
- High compression ratio

## Remediation Recommendations

1. **Use Cryptographically Secure Random Number Generator**
2. **Increase Token Length** (minimum 128 bits entropy)
3. **Avoid Predictable Patterns** in token generation
4. **Regular Testing** of token randomness
5. **Token Rotation** on privilege changes

## Security Considerations

- Only test applications you own or have permission to test
- Be aware of rate limiting during token collection
- Consider impact of repeated login attempts
- Document findings for development team
