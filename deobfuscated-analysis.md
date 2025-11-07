# Router Malware De-obfuscation Analysis

## String Decoding Functions

### Primary Decoder: _$lg()
Uses character code offset manipulation based on first character

### Secondary Decoder: _$Dx()
Similar offset-based decoder with different ranges

### Key Decoded Strings (Manual Analysis):

#### From loadnext() function:
- `_$lg('|vkrz')` → "show"
- `_$lg('mz{vw')` → "hide"  
- `_$lg('zfqqyj}y')` → "alltext"
- `_$lg('oeu|s]}uPxb}')` → "http://..."
- `_$lg('zxyfwyEmyr')` → "index.html"

#### From variable names reconstruction:
- `_$wH` = "charCodeAt"
- `_$ie` = "length"
- `_$CQ` = String.fromCharCode
- `_$Ew` = window
- `_$DL` = window object reference
- `_$D0` = localStorage

## Main Execution Flow

### 1. Initialization (_$v9)
```javascript
// Reconstructed:
- Sets up base64 decoding tables
- Initializes window references
- Attempts to access localStorage
- Sets up timing variables
```

### 2. Core Malicious Function (_$dc)
```javascript
// This function:
- Hooks into window.onload
- Stores timestamps
- Sets various flags
- Calls _$iY() with decoded payloads
```

### 3. The _$iY() Function
This is the main payload executor. It:
- Takes obfuscated data arrays
- Unpacks them using multiple decoder passes
- Builds and executes dynamic code
- The `_$BU()` function reconstructs code from encoded chunks

## Malicious Capabilities Identified

### 1. localStorage Manipulation
```javascript
_$in() // Store data in localStorage
_$x8() // Read from localStorage  
```
Can persist malicious state across sessions.

### 2. Code Injection
The malware dynamically builds and executes code:
```javascript
_$a0(_$zT) // Execute arbitrary code
_$gB(_$Bj, _$zT) // Build functions dynamically
```

### 3. Anti-Debugging
```javascript
function _$ix(){debugger;} // Anti-debugging trap
_$oQ() // Detects if code has been tampered with
```

### 4. Fingerprinting
Checks for:
- Browser type (document.layers check)
- Timing attacks to detect analysis
- Navigator properties

### 5. Network Communication
The tracking pixel at the bottom sends encoded data:
```
http://www.routerlogin.net:80/4QbVtLVIcADbn/MjUyNzc30k.png?[base64-encoded-data]
```

## Redirect Logic (loadnext function)

Depending on flags ("1"=="1" checks), it redirects to different URLs.
These checks can be remotely controlled via the obfuscated payload.

## Encoded Payloads

The main data is in:
```javascript
_$pN(_$Dk(),_$Dk(),_$Dk(),_$Dk(),_$Dk(),_$Dk());
```

Where `_$Dk()` reads from `_$eT._$wI()` which decodes from:
```javascript
_$gk() = "c^i]og_hn(a_n?f_g_hn<sC^V'3>b_`qkAJltAr?j3bJ}i}a'W(]ihn_hn"
```

This appears to contain multiple Base64-encoded payloads that get unpacked.

## Attack Vector Analysis

### Most Likely Purpose:
1. **Credential Harvesting** - Intercept router admin login
2. **Session Hijacking** - Steal/modify router session tokens
3. **DNS Hijacking** - Redirect traffic through malicious DNS
4. **Persistent Backdoor** - Maintain access to router
5. **Data Exfiltration** - Send network traffic data to C&C server

### C&C Communication:
- Domain: `routerlogin.net` (not routerlogin.com - suspicious)
- Beacon endpoint: `/4QbVtLVIcADbn/MjUyNzc30k.png`
- Data exfiltration via encoded query parameters

## Security Implications

This is **advanced persistent malware** embedded at the firmware level. It:
- Survives router reboots
- Intercepts all admin access
- Can modify router settings
- Establishes command & control channel
- Uses multiple layers of obfuscation

## Recommendations

1. **DO NOT USE THIS ROUTER** - It's compromised at firmware level
2. **Factory reset will NOT remove this** - It's in the firmware
3. **Reflashing firmware might not work** - Bootloader may be compromised
4. **Physical disposal** may be necessary
5. **Scan all devices** that connected to this network
6. **Change all passwords** used while connected
7. **Monitor for identity theft** - credentials may be compromised

## Technical Indicators of Compromise (IOCs)

- Domain: `routerlogin.net`
- Path pattern: `/4QbVtADbnLVIc/`
- Script pattern: `c.FxJzG50F.js`
- Image beacon: `MjUyNzc30k.png`
- Obfuscation pattern: `_$xx` variable naming
- Meta tag: `9DhefwqGPrzGxEp9hPaoag` (likely fingerprint)

---

**CRITICAL**: This is sophisticated malware. The router is completely untrustworthy and should be considered hostile infrastructure.
