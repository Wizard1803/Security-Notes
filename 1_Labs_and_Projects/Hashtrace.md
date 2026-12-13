---

title: "HashTrace: Looking at Password Security Like an Attacker"

subtitle: "Why normal password meters lie, how HashTrace works, and what I learned building it."

tags: ["cybersecurity", "python", "infosec", "redteam", "security"]

---

  

Lately, I have been spending a lot of time learning different cybersecurity attack vectors. While going through password attacks, one thing kept bugging me: compared to complex exploits, guessing passwords looks almost too simple on paper, yet it still works everywhere.

  

Think about the last time you signed up on a website. You added a capital letter, swapped an `a` for `@`, threw `2024!` at the end, saw the little strength bar turn green, and thought your account was safe.

  

That is when it clicked for me: password attacks are mostly an awareness problem. Once you look inside leaked wordlists like `rockyou.txt` (14.3 million real passwords from a single 2009 breach) or breach databases like HaveIBeenPwned (tracking over 1 billion leaked passwords), you see the exact same predictable human habits over and over. Even Verizon's Data Breach Investigations Report (DBIR) shows stolen credentials appear in **88% of basic web application attacks**, and people are **more than 4 times more likely to reuse an already leaked password** than one that is just "weak."

  

With predictable habits like these, a brute-force attack can guess a password in seconds. If people actually knew how attackers test passwords and used genuinely strong ones, a huge chunk of these password attacks could easily be prevented. That thought gave me the idea for **HashTrace**.

  

---

  

## Why Most Password Meters Lie

  

So why do people still think passwords like `thisisaverylongpassword` are safe in the first place? Because normal password strength meters lie to you.

  

Most signup forms only check basic rules like length or having one symbol. A meter will happily tell you `thisisaverylongpassword` is **"Very Strong"** just because it is 22 characters long, ignoring that:

1. It is made of regular dictionary words.

2. There is no real randomness in it.

3. A basic dictionary attack can crack it in seconds.

  

Real attackers do not sit and guess random characters from scratch. They check breach lists, try common leet-speak tricks (`p@ssw0rd`), test keyboard patterns (`qwertyuiop`), and look for years added at the end (`2024!`).

  

I built HashTrace as a terminal tool to check passwords using those exact attacker habits, calculate real entropy, and show how long a password would actually last across four real-world scenarios.

  

---

  

## How HashTrace Works (and How to Use It)

  

HashTrace is not just a bunch of math formulas. It has three modes you can run straight from the terminal: **Interactive Mode**, **Bulk Audit**, and **Hash Cracking**.

  

Here is what happens behind the scenes in each one.

  

### 1. Interactive Mode: Checking a Password Like an Attacker

  

When you run `python main.py` and enter a password, it goes through a simple step-by-step pipeline:

  
![[hashtrace_flow_diagram.webp]]

  

Here is why I built each part this way:

  

* **Leet-speak and Mutation Checks:** Most people do not use plain words like `password`, they tweak them into things like `Admin123!` or `p@ssw0rd`. HashTrace swaps common leet characters back (`@` to `a`, `0` to `o`, `1` to `i`), strips symbols/numbers from the start and end, and checks the base word against `rockyou.txt`.

* **Pattern Detection:**

  * *Keyboard Walks:* It scans for 4-letter horizontal keyboard runs (`qwerty`, `asdfgh`). I kept the minimum at 4 characters because 3-letter checks trigger too many false alarms on normal English words.

  * *Year Patterns:* After looking at how Hashcat rulesets are built from real leaks, adding a 4-digit year at the start or end is one of the most common habits, so HashTrace flags 4-digit years (1900–2030).

* **Honest Entropy (With Penalties):** Normal entropy is just `length * log2(charset)`. But predictable patterns kill real randomness. If you type `Summer2024!`, HashTrace reduces the entropy score for every weakness it finds, and caps lowercase-only strings at 45 bits max.

* **4 Real Threat Tiers:** Instead of showing one fake crack-time number, HashTrace splits it into four realistic setups:

  1. **Online (Throttled):** ~10 guesses/sec (like a login page with rate limiting).

  2. **Offline (Slow Hash):** ~10,000 guesses/sec (modern hashing like bcrypt or Argon2).

  3. **Offline (Fast Hash):** ~10 billion guesses/sec (older/fast hashes like MD5, NTLM, or SHA-1). For context, a single RTX 4090 GPU can test around **160 billion MD5 hashes/sec (160 GH/s)** and **285 GH/s for NTLM**.

  4. **GPU Cluster:** ~100 trillion guesses/sec (big multi-GPU cracking rigs).

* **No Fake Numbers for Leaked Passwords:** If your password is already in `rockyou.txt` or HaveIBeenPwned, HashTrace skips the crack-time table completely. Telling someone "this takes 300 years to crack" when it is already leaked online makes no sense.

* **Better Suggestions (Diceware Passphrases):** If a password is weak or leaked, HashTrace uses Python's `secrets.choice()` to suggest two 4-word passphrases from the EFF Long Wordlist (7,776 words). Each random word adds about **12.9 bits** of entropy, giving a solid **~51.6-bit** base just from the words alone before adding random separators and caps.

  

---

  

### 2. Bulk Audit Mode: Checking Password Lists Safely

  

If you want to check a whole list of passwords at once (like an exported user dump for an audit), you can run:

  

```bash

python main.py --bulk passwords.txt report.csv --skip-hibp

```

  

I kept two things in mind while building this:

1. **Never save raw passwords in the report:** A security audit tool should not create a new leak. HashTrace automatically detects whether your file has bare passwords or `username,password` pairs, and the output CSV only writes the username (or line number), never the actual password.

2. **Why `--skip-hibp` exists:** HaveIBeenPwned limits public API calls to about 1 request every 1.5 seconds. Checking 1,000 passwords over the API would take almost 30 minutes. HashTrace adds a 1.6-second pause between calls by default so your IP does not get blocked, and `--skip-hibp` lets you skip the network check and finish big audits locally in seconds.

  

---

  

### 3. Hash Cracking Mode: Testing Unknown Hashes

  

If you have an unsalted hash and want to see if it can be recovered from `rockyou.txt`, you can run:

  

```bash

python main.py --crack 5d41402abc4b2a76b9719d911017c592

```

  

* **Auto-detects hash types:** Checks hash length to identify MD5, NTLM, SHA-1, SHA-256, and SHA-512.

* **Handles the MD5 vs NTLM confusion:** Both MD5 and NTLM are 32 hex characters long. Instead of guessing, HashTrace asks if you know which one it is, and tries both if you don't.

* **In-memory cracking:** Saving precomputed hashes for 14 million words on disk takes 500MB+ per algorithm. HashTrace hashes the wordlist in memory on the fly in around 25–30 seconds, keeping the repo light.

* **Honest result if it misses:** If it doesn't crack the hash, it clearly tells you that a miss does not mean the password is safe, just that it wasn't in `rockyou.txt`.

  

---

  

### 4. Custom Org Rules (`policy.json`)

  

If you want to test passwords against specific company rules, you can edit `policy.json` in the root folder:

  

```json

{

    "min_length": 12,

    "require_uppercase": true,

    "require_lowercase": true,

    "require_numbers": true,

    "require_symbols": true

}

```

  

If any setting is missing or typed wrong, HashTrace safely falls back to default values for that rule instead of crashing.

  

---

  

## Problems I Faced While Building This

  

A few real issues came up during development that forced me to rethink parts of the tool:

  

### 1. Python 3.13 / OpenSSL 3.0+ Broke NTLM Cracking

While adding NTLM hash cracking, I hit a `ValueError: unsupported hash type md4`. Newer OpenSSL 3.0+ setups and Python 3.13 disable MD4 by default.

* **How I fixed it:** Instead of telling users to install extra C libraries or edit system OpenSSL configs, I wrote a small pure-Python RFC 1320 MD4 implementation right inside `cracker.py`. Now NTLM cracking works out of the box on any machine.

  

### 2. One "Crack Time" Number Is Dishonest

At first, I only wanted to show a single estimated crack time. Then I realized that makes no sense. The exact same password might take centuries against `bcrypt` or `Argon2`, and less than a minute against raw `MD5`.

* **How I fixed it:** Splitting the output into 4 threat tiers made the risk clear because safety depends on how the password is stored too, not just the password itself.

  

### 3. Why Not Just "Fix" the User's Password?

Early on, I thought about taking whatever weak password the user typed and mutating it to make it stronger (like changing `password` into `P@ssw0rd1!`).

* **The issue:** That completely goes against what the tool teaches. Mutating weak words creates the exact predictable patterns that tools like Hashcat look for first.

* **What I did instead:** Generating completely independent 4-word Diceware passphrases gives people something they can actually remember while keeping real entropy high.

  

### 4. Skipping Levenshtein Similarity (For Now)

I wanted HashTrace to also catch passwords that are 1 or 2 edits away from a leaked password using Levenshtein distance.

* **Why I skipped it:** Dynamic programming is still something I need more practice with. Rather than copying code I can't explain properly in an interview or pulling in a quick library just to tick a box, I left it out for now. Once I get comfortable with DP, I will add it in a future update.

  

---

  

## What I Learned

  

1. **Security checks should match how attackers work:** Simply checking "has 1 uppercase and 1 symbol" doesn't stop real attacks, because humans turn those rules into predictable habits.

2. **Privacy matters even in security tools:** Using k-Anonymity for HaveIBeenPwned (only sending the first 5 characters of the SHA-1 hash) and never writing raw passwords into bulk CSV outputs keeps the tool safe to use.

3. **Keep things simple to run:** A CLI tool shouldn't break across Windows, Linux, and macOS over messy dependencies.

  

---

  

## What's Next?

  

Things I plan to add next:

* **Levenshtein similarity checking** to catch typos/small edits of leaked passwords (after brushing up on DP).

* A simple web dashboard to view bulk audit reports visually.

* A **non-tech user-friendly web app** to help everyday users understand password security and learn good password habits.

  

---

  

## Try It Out

  

If you want to test your own passwords, audit a wordlist, or try cracking a sample hash from your terminal:

  

⭐ **GitHub Repo:** [wizard1803/hashtrace](https://github.com/wizard1803/hashtrace)

  

Feel free to check it out, drop feedback in the comments, or star the repo if you found it useful!