# Burp Suite Sequencer Guide

A comprehensive guide to using the Sequencer tab in Burp Suite for analyzing the randomness and predictability of session tokens and other security-critical values.

## Overview

Burp Sequencer performs statistical analysis on tokens to assess their randomness and predictability. It helps identify weak session management implementations that could lead to session hijacking or prediction attacks.

## Key Features

- **Token Analysis**: Statistical analysis of session tokens
- **Entropy Calculation**: Measures randomness quality
- **Pattern Detection**: Identifies predictable patterns
- **Live Capture**: Real-time token collection
- **Manual Analysis**: Import token lists for analysis
- **Detailed Reports**: Comprehensive randomness assessment

## Analysis Types

### 1. Live Capture
- Automatically requests new tokens from the application
- Analyzes tokens in real-time
- Suitable for session tokens, CSRF tokens, etc.

### 2. Manual Load
- Import pre-collected token samples
- Analyze existing token datasets
- Useful for offline analysis

## Statistical Tests

- **Entropy**: Measures information content
- **Compression**: Tests for patterns and redundancy
- **Chi-squared**: Tests for uniform distribution
- **Arithmetic Mean**: Checks for bias in numeric values
- **Monte Carlo Pi**: Tests for correlation between bits
- **Serial Correlation**: Identifies sequential dependencies

## Common Use Cases

- **Session Token Analysis**: Testing session ID randomness
- **CSRF Token Testing**: Analyzing anti-CSRF token strength
- **Password Reset Tokens**: Checking reset link predictability
- **API Key Analysis**: Testing API key generation
- **Captcha Analysis**: Analyzing captcha randomness
- **Nonce Validation**: Testing cryptographic nonces

## Example Usage

See the [session-token-example.md](./session-token-example.md) file for a practical demonstration of analyzing session token randomness.

## Interpretation Guidelines

### Good Randomness Indicators
- High entropy (close to theoretical maximum)
- Passes statistical tests
- No obvious patterns in visual analysis
- Low compression ratio

### Poor Randomness Indicators
- Low entropy values
- Fails multiple statistical tests
- Visible patterns in token structure
- High compression ratio
- Predictable incremental values

## Best Practices

- Collect sufficient sample size (minimum 100 tokens)
- Test different application states
- Analyze tokens from different user sessions
- Consider token format and encoding
- Document findings with evidence
- Test after application updates

## Resources

- [Official Burp Sequencer Documentation](https://portswigger.net/burp/documentation/desktop/tools/sequencer)
- [NIST Randomness Testing](https://csrc.nist.gov/projects/random-bit-generation)
- [OWASP Session Management](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
