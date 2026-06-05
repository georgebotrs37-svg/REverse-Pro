Reverse Engineering Tool
A comprehensive web-based reverse engineering and code analysis tool powered by Anthropic Claude API (Claude Sonnet 4). Built for cybersecurity professionals, malware analysts, and penetration testers.

Features
Tab	Description
Source Code	Analyze C, Assembly, JavaScript, Python, Java, Rust, Go, PHP — vulnerability hunting, explanation, algorithm extraction, code rewriting, execution flow
Hex / Binary	Analyze PE, ELF, shellcode, network packets — structure analysis, string extraction, imports, malware detection
API / Protocol	Analyze HTTP/REST, GraphQL, WebSocket, gRPC — documentation, authentication analysis, security audit, Python client generation
Deobfuscate	Decode Base64, minified/packed JavaScript, hex-encoded data, custom obfuscation — clean output with comments and explanation
Dynamic Option Menus
Options change automatically based on the active tab to match the content type and analysis goal.

Tech Stack
HTML5 / CSS3 — Dark UI with modern grid layout
Vanilla JavaScript — Zero external dependencies (except Google Fonts)
Anthropic Claude API — Model: claude-sonnet-4-20250514
LocalStorage — Persists API key locally
Responsive Design — Works on desktop and mobile
Setup & Usage
1. Requirements
Modern browser (Chrome, Firefox, Edge, Safari)
Anthropic API key from Anthropic Console — must have sufficient credits
2. Run Locally
3. bash
4. # No dependencies — just open the file
open index.html
# Or use any HTTP server
python3 -m http.server 8000
# Then open http://localhost:8000

3. Configuration
Enter your Anthropic API Key in the key field at the top
Click Save (stored in LocalStorage for future sessions)
Select the appropriate tab
Paste your content into the input area
Configure analysis options from the dropdown menus
Click Analyze Now or press Ctrl + Enter
Usage Examples
Tab: Source Code → Language: JavaScript → Goal: Vulnerabilities
javascript
app.post('/login', (req, res) => {
    const username = req.body.username;
    const query = `SELECT * FROM users WHERE name = '${username}'`;
    db.run(query);
});

Output: Detected SQL injection with exploitation path, severity rating, and OWASP-recommended fix (parameterized queries).

Tab: Binary → File Type: PE → Goal: Suspicious
Input:

4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00

Output: File structure breakdown, suspicious API imports (CreateRemoteThread, VirtualAllocEx), entropy analysis, and indicators of packed/encrypted sections.

Tab: API → Protocol: HTTP → Goal: Security
Input:

POST /api/v2/auth HTTP/1.1
Host: example.com
{"user":"admin","pass":"123456"}


Output: Authentication mechanism analysis, missing rate limiting, password in cleartext, JWT token handling issues, and remediation steps.

Tab: Deobfuscate → Type: Minified JS → Goal: Clean + Explain
Input:

javascript

var _0xabc1=['\x66\x6f\x6f','\x62\x61\x72'];(function(_0x1234,_0x5678){...})();

Architecture
┌─────────────────────────────────────────────┐
│                 index.html                   │
│  ┌───────────────────────────────────────┐  │
│  │        API Key Input (top bar)        │  │
│  ├───────────────────────────────────────┤  │
│  │  Tab Navigation (4 tabs)              │  │
│  ├───────────────────────────────────────┤  │
│  │  Dynamic Options (per tab)             │  │
│  ├──────────────────┬────────────────────┤  │
│  │  Input Panel     │  Output Panel      │  │
│  │  (Textarea)      │  (Result Display)  │  │
│  └──────────────────┴────────────────────┘  │
│  ┌───────────────────────────────────────┐  │
│  │        Analyze Button                  │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
        │
        ▼
  Anthropic Claude API
  (claude-sonnet-4-20250514)
Output: Deobfuscated readable code with detailed explanation of the obfuscation technique and what the code actually does.


Security
API Key is stored only in localStorage — never sent to any third party except Anthropic
All analysis is sent directly from your browser to Claude API — no backend server
Single HTML file — fully client-side operation
Authorized for legitimate penetration testing and reverse engineering as per HackerAI platform terms
No tracking, no analytics, no external requests beyond Anthropic API
Customization
Modify the TABS object in JavaScript to change prompts, add new tabs, or adjust analysis behavior:
javascript
const TABS = {
  code: {
    // Add new options
    options: [
      { id: 'lang', label: 'Language', opts: [...] },
      { id: 'goal', label: 'Analysis Goal', opts: [...] },
      // Add custom options here
    ],
    // Customize the prompt sent to Claude
    buildPrompt(content, opts) {
      return `Your custom prompt here... with ${content} and ${opts.goal}`;
    }
  },
  // Add new tabs
  myCustomTab: { ... }
};

API Cost Considerations
Each analysis sends a full prompt to claude-sonnet-4-20250514 with max_tokens: 1500. Monitor your Anthropic usage dashboard to manage costs.

Typical cost per analysis: ~$0.01–$0.05 depending on input size and response length.
ather
George 
