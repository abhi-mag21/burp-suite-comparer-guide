# Burp Suite Comparer Guide

A comprehensive guide to using the Comparer tab in Burp Suite for identifying differences between HTTP requests and responses during security testing.

## Overview

Burp Comparer is a utility for performing side-by-side comparisons of HTTP requests, responses, or any other data. It highlights differences to help identify subtle changes that might indicate vulnerabilities or application behavior patterns.

## Key Features

- **Side-by-Side Comparison**: Visual diff of two data sets
- **Syntax Highlighting**: Color-coded differences
- **Word-Level Differences**: Precise change identification
- **Multiple Comparison Types**: Requests, responses, or raw data
- **Copy Functionality**: Extract specific differences
- **Search Within Data**: Find specific content in compared items

## Comparison Types

### 1. HTTP Requests
- Compare different request variations
- Identify parameter differences
- Analyze header modifications
- Test payload variations

### 2. HTTP Responses
- Compare response variations
- Identify error message differences
- Analyze content changes
- Detect timing attack indicators

### 3. Raw Data
- Compare any text-based data
- Analyze decoded content
- Compare configuration files
- Review log entries

## Common Use Cases

- **Error Message Analysis**: Compare error responses for information disclosure
- **Blind SQL Injection**: Detect subtle response differences
- **Authentication Testing**: Compare authorized vs unauthorized responses
- **Parameter Analysis**: Identify which parameters affect responses
- **Time-Based Attacks**: Compare response timing patterns
- **A/B Testing**: Analyze different application behaviors

## Example Usage

See the [blind-sqli-example.md](./blind-sqli-example.md) file for a practical demonstration of using Comparer for blind SQL injection detection.

## Workflow

### Basic Comparison
1. **Send to Comparer**: Right-click requests/responses in other tools
2. **Load Data**: Items appear in Comparer queue
3. **Select Items**: Choose two items to compare
4. **View Differences**: Analyze highlighted changes
5. **Document Findings**: Copy relevant differences

### Advanced Analysis
1. **Multiple Comparisons**: Compare several related items
2. **Pattern Recognition**: Identify consistent differences
3. **Cross-Reference**: Use with other Burp tools
4. **Evidence Collection**: Save comparison results

## Difference Types

### Visual Indicators
- **Red Background**: Deleted content
- **Green Background**: Added content
- **Yellow Background**: Modified content
- **Line Numbers**: Reference specific locations

### Analysis Focus Areas
- **Response Length**: Significant size differences
- **Status Codes**: Different HTTP response codes
- **Headers**: Modified or additional headers
- **Content**: Body text changes
- **Timing**: Response time variations

## Best Practices

- Compare similar requests with single parameter changes
- Focus on meaningful differences, ignore cosmetic changes
- Use with Repeater for controlled testing
- Document patterns in difference analysis
- Cross-validate findings with other tools
- Save interesting comparisons for reporting

## Integration with Other Tools

- **Proxy**: Send intercepted traffic to Comparer
- **Repeater**: Compare modified request results
- **Intruder**: Analyze attack result variations
- **Scanner**: Compare scan results and baselines

## Tips for Effective Use

### Preparation
- Establish baseline responses first
- Use consistent request formatting
- Minimize unrelated variables
- Test one parameter at a time

### Analysis
- Look for subtle content changes
- Pay attention to response timing
- Check for error message variations
- Identify information disclosure patterns

## Resources

- [Official Burp Comparer Documentation](https://portswigger.net/burp/documentation/desktop/tools/comparer)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Blind SQL Injection Techniques](https://owasp.org/www-community/attacks/Blind_SQL_Injection)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
