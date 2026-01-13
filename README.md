# BBTz - Bug Bounty Toolz

A comprehensive collection of bug bounty and security testing tools developed by [@m4ll0k](https://github.com/m4ll0k).

> **Note**: These tools are examples/ideas for bug bounty hunting and security research.

## 📑 Table of Contents

- [Reconnaissance Tools](#reconnaissance-tools)
- [DNS & Domain Tools](#dns--domain-tools)
- [JavaScript Analysis](#javascript-analysis)
- [Parameter Discovery](#parameter-discovery)
- [Web Application Testing](#web-application-testing)
- [Cloud Security](#cloud-security)
- [Miscellaneous Tools](#miscellaneous-tools)

---

## 🔍 Reconnaissance Tools

### bufferover.py

Fetch subdomains and DNS information from BufferOver API.

**Usage:**

```bash
python3 bufferover.py <domain>
cat domains.txt | python3 bufferover.py
```

**Features:**

- Queries BufferOver TLS/DNS database
- Extracts unique subdomains
- Supports stdin input

---

### shodanfy.py

Extract comprehensive information from Shodan without API key (may result in IP blocking).

**Usage:**

```bash
python3 shodanfy.py <ip> [OPTIONS]
python3 shodanfy.py 111.111.111.111 --getports
python3 shodanfy.py 111.111.111.111 --getvuln
echo "111.111.111.111" | python3 shodanfy.py --stdin
```

**Options:**

- `--getports` - Get all open ports
- `--getvuln` - Get CVE vulnerabilities
- `--getinfo` - Get basic information
- `--getmoreinfo` - Get detailed service information
- `--getbanner` - Get service banners
- `--proxy` - Set HTTP proxy
- `--socks5` - Set SOCKS5 proxy

---

### whoxy.py

Query Whoxy API for domain information.

**Usage:**

```bash
python3 whoxy.py <domain>
```

---

### wbk.go

Enhanced Wayback URLs fetcher with advanced filtering capabilities.

**Usage:**

```bash
# Basic usage
wbk paypal.com

# Date range filtering
wbk -fromto "2010-2015" paypal.com

# Status code and MIME type filtering
wbk -filter "statuscode:200,mimetype:application/json" paypal.com
wbk -filter "!statuscode:404" paypal.com

# URL match scope
wbk -match "exact" paypal.com/signin
wbk -match "host" paypal.com

# From stdin or file
cat domains.txt | wbk
wbk domains.txt
```

**Features:**

- Date range filtering
- Regex filtering by status code, MIME type, digest
- URL match scope (exact, prefix, host, domain)
- Multiple input methods

---

## 🌐 DNS & Domain Tools

### altdns.py

Generate domain permutations for subdomain discovery.

**Usage:**

```bash
cat targets.txt | python3 altdns.py -w wordlist.txt
python3 altdns.py -w "stg,dev,prod" -d example.com
```

**Features:**

- Multiple insertion strategies
- Custom wordlist support
- Multithreaded processing
- Compatible with massdns

---

### dnswfilter.py

Detect and filter DNS wildcard domains.

**Usage:**

```bash
# Filter out wildcard domains
python3 dnswfilter.py -l domains.txt -n

# Show only wildcard domains
python3 dnswfilter.py -l domains.txt -y

# Custom DNS resolvers
python3 dnswfilter.py -r "1.1.1.1,8.8.8.8" -l domains.txt

# Single domain check
python3 dnswfilter.py -d example.com
```

**Options:**

- `-r, --resolvers` - Custom DNS resolvers
- `-l, --list` - List of targets
- `-d, --domain` - Single domain check
- `-n, --noWildcard` - Show only non-wildcard domains
- `-y, --yesWildcard` - Show only wildcard domains
- `-o, --output` - Output file
- `-t, --threads` - Number of threads (default: 50)

---

### availableForPurchase.py

Check if domains are available for purchase.

**Usage:**

```bash
cat urls.txt | python3 availableForPurchase.py
```

**Features:**

- Checks domain availability via registration APIs
- Color-coded output (green=available, red=unavailable)
- Removes duplicate domains

---

## 📜 JavaScript Analysis

### jsalert.py

Find interesting keywords and secrets in JavaScript files.

**Usage:**

```bash
python3 jsalert.py <js_url>
```

**Features:**

- Detects API keys, tokens, secrets
- Identifies sensitive endpoints
- Highlights credentials and authentication tokens
- Shows context around findings
- Extensive regex patterns for:
  - API keys (AWS, Google, Stripe, etc.)
  - OAuth tokens
  - Database credentials
  - Private keys
  - Session tokens
  - And 200+ more patterns

---

### jsbeautify.py

Beautify JavaScript files for easier analysis.

**Usage:**

```bash
python3 jsbeautify.py <js_url>
```

---

### dynamicjs.py

Detect dynamic JavaScript files (content changes on each request).

**Usage:**

```bash
python3 dynamicjs.py -i "url1.js,url2.js"
cat js_files.txt | python3 dynamicjs.py --stdin
python3 dynamicjs.py -i "url.js" -H "header:value" -c "cookie=value"
```

**Features:**

- Compares multiple requests to detect dynamic content
- Custom headers and cookies support
- Useful for finding CSRF tokens, nonces, etc.

---

### getjswords.py

Extract words from JavaScript files for wordlist generation.

**Usage:**

```bash
python3 getjswords.py <js_url>
```

---

### jsmonitor.py

Monitor JavaScript files for changes.

**Usage:**

```bash
python3 jsmonitor.py <js_url>
```

---

### collector.py

Organize LinkFinder output into categorized files.

**Usage:**

```bash
cat uber_js.txt | xargs -I @ bash -c 'python3 linkfinder.py -i @ -o cli' | python3 collector.py uber/output
cd uber/output
ls  # js.txt params.txt urls.txt paths.txt files.txt
```

**Output Files:**

- `js.txt` - JavaScript files
- `urls.txt` - Full URLs
- `files.txt` - File paths
- `paths.txt` - API paths
- `params.txt` - Query parameters

---

## 🔑 Parameter Discovery

### aron.go

Hidden parameter bruteforcer.

**Usage:**

```bash
# GET method
aron -u "https://example.com/page" -g -w dict.txt

# POST method
aron -u "https://example.com/api" -p -d "param1=value1" -w dict.txt

# With custom headers
aron -u "https://example.com" -g -H "Authorization:Bearer token,Cookie:session=123" -w dict.txt
```

**Features:**

- GET and POST method support
- Custom headers
- Response comparison to detect valid parameters
- Written in Go for performance

---

### paramsCFinder.py

Generate parameter name variations and combinations.

**Usage:**

```bash
echo "customer_id" | python3 paramsCFinder.py

# Generate URL parameters
echo "customer_id" | python3 paramsCFinder.py | tr '\n' '=' | sed 's/=/=\&/g'
```

**Output Examples:**

```
Customer
Id
customer_id
CUSTOMER_ID
CustomerId
customerid
_customer_id
_CustomerId
```

---

## 🌍 Web Application Testing

### antiburl.py

Advanced anti-burl tool for filtering HTTP responses.

**Usage:**

```bash
cat myurls.txt | python3 antiburl.py -A -X 400,404,403,401 -H 'header:value' -C "cookies=10" -T 50
```

**Options:**

- `-C, --cookie` - Set cookies
- `-H, --headers` - Add headers
- `-X, --exclude` - Exclude HTTP status codes
- `-A, --allowRedirect` - Allow redirects
- `-T, --threads` - Number of threads
- `-N, --nobanner` - No banner output

---

### csp-host-checker.py

Analyze Content Security Policy headers and enumerate hosts.

**Usage:**

```bash
# Check CSP and retrieve HTTP codes
python3 csp-host-checker.py -d "target1.com,target2.com" -c

# Enumerate subdomains from CSP
python3 csp-host-checker.py -d "target.com" -s "uber.com"

# From stdin
cat urls.txt | python3 csp-host-checker.py -S -c
```

**Features:**

- Extracts all hosts from CSP headers
- Checks HTTP status codes for CSP hosts
- Subdomain enumeration via CSP
- Supports multiple CSP header formats

---

### protoscanner.py

Scan for prototype pollution vulnerabilities.

**Usage:**

```bash
python3 protoscanner.py <url>
```

---

### checkReDOS.py

Check if regex patterns are vulnerable to ReDoS attacks.

**Usage:**

```bash
python3 checkReDOS.py "<regex_pattern>"
cat myregex.txt | python3 checkReDOS.py
```

**Features:**

- Uses regex.rip API
- Identifies vulnerable patterns
- Highlights problematic kleene stars
- Color-coded output

---

### ssrf.py

SSRF (Server-Side Request Forgery) testing tool.

**Usage:**

```bash
python3 ssrf.py <url>
```

---

### smbrute.py

SMB brute force tool.

**Usage:**

```bash
python3 smbrute.py <target>
```

---

## ☁️ Cloud Security

### awsgen.py

Generate AWS S3 bucket name permutations.

**Usage:**

```bash
python3 awsgen.py www.uber.com
```

**Output Examples:**

```
my-domain-hosted-in-aws.s3.amazonaws.com
my-domain-hosted-in-awsexample.s3.amazonaws.com
example-my-domain-hosted-in-aws.s3.amazonaws.com
com-example-my-domain-hosted-in-aws.s3.amazonaws.com
```

**Features:**

- 17 different permutation strategies
- Handles subdomains and TLDs
- Generates hundreds of variations

---

### awsgen.sh

Wrapper script for awsgen.py with HTTP status checking.

**Usage:**

```bash
bash awsgen.sh example.com
```

**Features:**

- Automatically checks bucket existence
- Shows 200 (public read) and 403 (exists but denied)
- Filters out non-existent buckets

---

### gctexposer.py

Google Cloud Storage bucket exposer.

**Usage:**

```bash
python3 gctexposer.py <target>
```

---

## 🛠️ Miscellaneous Tools

### bugmenot.py

Retrieve shared credentials from BugMeNot.

**Usage:**

```bash
python3 bugmenot.py <target_domain>
python3 bugmenot.py target1.com target2.com
```

**Features:**

- Fetches shared login credentials
- Useful for testing sites requiring registration
- Multiple target support

---

### dapk.py

Download all APK versions from APKMirror.

**Usage:**

```bash
python3 dapk.py "paypal" "paypal-apk"
```

**Features:**

- Downloads all available APK versions
- Organizes by version
- Useful for mobile app security testing

---

### favihash.py

Enumerate subdomains via favicon.ico hash comparison.

**Usage:**

```bash
# Prepare targets
cat my_targets.txt | xargs -I %% bash -c 'echo "http://%%/favicon.ico"' > targets.txt

# Compare hashes
python3 favihash.py -f https://reliable-domain/favicon.ico -t targets.txt -s
```

**Features:**

- Hash-based favicon comparison
- Identifies related infrastructure
- Supports local and remote favicons

---

### find-all-links.py

Extract all links from web pages.

**Usage:**

```bash
python3 find-all-links.py <url>
```

---

### getPaths.py

Extract paths from URLs.

**Usage:**

```bash
cat urls.txt | python3 getPaths.py
```

---

### getrelationship.py

Analyze relationships between domains.

**Usage:**

```bash
python3 getrelationship.py <domain>
```

---

### getsrc.py

Get source code from URLs.

**Usage:**

```bash
python3 getsrc.py <url>
```

---

### jefst.py

JavaScript endpoint finder and scanner tool.

**Usage:**

```bash
python3 jefst.py <js_url>
```

---

### jldc.py

JavaScript link and domain collector.

**Usage:**

```bash
python3 jldc.py <url>
```

---

### samldecoder.py

Decode SAML assertions.

**Usage:**

```bash
python3 samldecoder.py <saml_string>
```

---

### strtool.py

String manipulation and analysis tool.

**Usage:**

```bash
python3 strtool.py <string>
```

---

### swfpfinder.sh

SWF (Flash) potential parameter finder.

**Usage:**

```bash
bash swfpfinder.sh https://target.com/file.swf
```

**Features:**

- Extracts potential parameters from SWF files
- Uses swfmill for SWF analysis
- Useful for finding XSS in Flash files

**Requirements:**

```bash
# Linux
apt-get install swfmill

# macOS
brew install swfmill
```

---

### tojson.py

Convert data to JSON format.

**Usage:**

```bash
cat data.txt | python3 tojson.py
```

---

## 📋 General Usage Patterns

Most tools support multiple input methods:

1. **Direct argument:**

   ```bash
   python3 tool.py target.com
   ```

2. **Stdin (pipe):**

   ```bash
   cat targets.txt | python3 tool.py
   ```

3. **Multiple targets:**

   ```bash
   python3 tool.py target1.com target2.com
   ```

4. **File input:**

   ```bash
   python3 tool.py -l targets.txt
   ```

---

## 🔧 Installation & Requirements

Most tools require Python 3 and various dependencies:

```bash
# Common dependencies
pip3 install requests lxml tldextract urllib3 jsbeautifier colorama

# For specific tools
pip3 install dns Pillow random-user-agent
```

For Go tools:

```bash
go build aron.go
go build wbk.go
```

---

## ⚠️ Disclaimer

These tools are provided for educational and authorized security testing purposes only. Always obtain proper authorization before testing any systems you don't own. The author is not responsible for misuse of these tools.

---

## 👤 Author

**M'hamed (Momo) Outaadi**

- GitHub: [@m4ll0k](https://github.com/m4ll0k)
- Twitter: [@m4ll0k2](https://twitter.com/m4ll0k2)

---

## 📝 License

These tools are open source and provided as-is for the bug bounty and security research community.

---

## 🤝 Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

---

## 📚 Additional Resources

- [Wayback CDX Server Documentation](https://github.com/internetarchive/wayback/tree/master/wayback-cdx-server)
- [CSP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy)
- [Wildcard Domain Detection](https://0xpatrik.com/wildcard-domains/)
- [ReDoS Detection](https://blog.superhuman.com/how-to-eliminate-regular-expression-denial-of-service/)

---

**Happy Bug Hunting! 🐛🔍**
