I got this router (NETGEAR Nighthawk AC1750 R6700v3) from my friend who got it from his brother, who claimed it stopped serving IPs or something like that.

I gave it the classic 30sec reset -> 30sec powered off with reset held -> 30sec on while reset is still held. I noticed there was an LED startup sequence that seemed to be looping every couple of seconds.

I did not connect it to my modem or anything like that, just connected to its WIFI. I went to configure it on its admin page, which is when it got really weird. There'd be a message that flashed briefly about ensuring JavaScript is enabled but then it goes away and I'm left with a blank page.

I took a look at the page source via devtools and that's when things got freaky. I saw it was intensely obfuscated, and also had a image tracking beacon. I've never seen anything like this on a router's page, but then again I haven't seen the source of many router pages.

So my primary question is: **is this normal?** I've included the original file as `sketchy_router_page.html`

Out of curiosity I showed this to Claude and asked its opinion and if it could deobfuscate it. I have included it's analysis. I understand that I might have fed into it suspecting it's malicious, and I can *imagine* a valid use case where you'd want security through obscurity...but I've never seen this stuff at this level on something non-malicious, sooooo...

I'm not a security guy so I don't know how (or have the time to dig deep enough) whether these claims are true, but here's what it had to say in addition to the `deobfuscated-*` files it produced:

------

**This router contains sophisticated malware at the firmware level.** Here's what makes it definitively malicious:

### Red Flags That Scream Malware:

1. **Extreme Obfuscation** - Legitimate router pages have readable code. This has 5+ layers of encoding with variable names like `_$zT`, `_$BU`, designed solely to hide functionality.

2. **External C&C Server** - Beacons to `routerlogin.net` (NOT routerlogin.com). Sends encrypted telemetry via: `http://www.routerlogin.net:80/4QbVtADbnLVIcADbn/MjUyNzc30k.png?[encrypted-data]`

3. **Anti-Debugging** - Has `debugger;` traps and timing checks to detect security researchers

4. **localStorage Persistence** - Stores malicious state across sessions with keys like `_$13`, `_$7`

5. **Dynamic Code Assembly** - Builds malicious JavaScript at runtime from encrypted payloads to evade detection

6. **Conditional Redirects** - Can send you to credential-harvesting fake login pages based on remote flags

### What This Malware Does:

- **Credential Harvesting** - Steals router admin passwords
- **DNS Hijacking** - Can redirect all your internet traffic
- **Traffic Interception** - Man-in-the-middle attacks on your network
- **Persistent Backdoor** - Survives reboots, maintains attacker access
- **Network Surveillance** - Sends your browsing data to attackers

### Technical Capabilities Identified:

- Multi-layer string encoding (offset-based, shuffle-based, custom base64)
- Dynamic function generation using `Function.constructor`
- Bytecode-like opcode system for code assembly
- PRNG-based encryption with seed 7698
- Stack trace analysis to detect DevTools
- Timing-based anti-analysis (12-second threshold)
