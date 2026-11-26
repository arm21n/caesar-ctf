# caesar-ctf

**Project Type:** Cryptography / Cryptanalysis / CTF Challenge Development  
**Version:** 0.1.0  
**Status:** Complete Learning Project  
**Primary Language:** C++  
**Platforms:** Fedora Linux (server and tools) and Android (Termux, attacker)  
**Communication:** Raw TCP over port 4444 (`ncat`)

> Grew out of my programming end-term prep, in one night. More of my notes: [cybersecurity-notes](https://github.com/arm21n/cybersecurity-notes).

## 1. Project Overview

This project is a Caesar cipher toolkit written in C++. It covers both sides: building the cipher, attacking it, and turning it into a CTF-style challenge that players connect to over the network.

It started with problem 812 on my Intro to Programming end-term prep list and turned into a full attack chain.

| File | Purpose |
|---|---|
| `caesar.cpp` | Encrypt or decrypt any sentence with a chosen key |
| `crack.cpp` | Brute force: try all 25 keys |
| `autocrack.cpp` | Frequency analysis: find the key automatically |
| `challenge.cpp` | CTF challenge served over the network with `ncat` |

The core workflow is:

**Plaintext → Caesar encryption → Intercepted ciphertext → Brute force / frequency analysis → Recovered key → Flag**

The full chain was tested end to end. The challenge was served from my Fedora laptop, reached from my Android phone over the network, cracked with `autocrack`, and the flag was captured from the phone.

## 2. Project Objectives

- Extend an exam-sized Caesar cipher solution into a tool that handles full sentences.
- Support both encryption and decryption with a single shift function.
- Recover the key without knowing it by brute-forcing all 25 keys.
- Find the correct key automatically using English letter frequencies.
- Find and document the cases where the automatic cracker fails.
- Build a CTF challenge that awards a flag for the correct plaintext.
- Serve the challenge over the network and attack it from another device.

## 3. Technologies Used

| Component | Technology |
|---|---|
| Operating system | Fedora Linux |
| Programming language | C++ |
| Compiler | `g++` |
| Network service | `ncat` (Nmap's netcat) |
| Attacker device | Android with Termux |
| Attacker client | `nc` |
| Firewall | `firewalld` |
| Terminal styling | ANSI escape codes |
| Network transport | TCP/IP |

## 4. System Architecture

```text
FEDORA LINUX (challenge server)
    |
    | ncat -l -k 4444 -e ./challenge
    v
TCP Port 4444
    |
    | Wi-Fi / hotspot network
    v
ANDROID / TERMUX (attacker)
    |
    | nc <laptop-ip> 4444
    v
Intercepted ciphertext shown on the phone
    |
    | Copied to the laptop
    v
./autocrack  (frequency analysis)
    |
    | Recovered key + plaintext
    v
Plaintext typed back on the phone
    |
    v
ACCESS GRANTED + FLAG
```

## 5. Background

Before the Intro to Programming end-term, the teacher put the exam scope on the screen: structs, strings, and functions/pointers from Assignments 4 and 5.

![Exam scope](screenshots/00-exam-scope.jpg)

While practising, I reached **problem 812: Caesar cipher (decrypt)**. The solution is only a few lines long, and its core is one line:

```cpp
*p = (*p - 'A' - k + 26) % 26 + 'A';
```

![Problem 812 in my exam trainer](screenshots/01-trainer-problem-812.jpg)

That raised two questions: is this a real cipher, and could it be attacked the way a pentester would? The exam prep turned into this project.

## 6. Encryption and Decryption Tool

The exam version only handles a single uppercase word. To support full sentences with lowercase letters, spaces and punctuation, the formula became a function:

![shift function](screenshots/02-shift-function.png)

`shift()` has three paths: uppercase letters wrap within `A–Z`, lowercase letters wrap within `a–z`, and every other character passes through unchanged.

The first attempt did not compile. The function had no closing brace, so the compiler treated `main` as if it were inside `shift`:

![Missing brace](screenshots/03-missing-brace.png)

The first run worked, even though I typed `Zrog` instead of `Zruog`. The program decrypted exactly what it was given:

![First decrypt](screenshots/04-first-decrypt.png)

An encrypt mode was then added. Shifting forward by `k` is the same as shifting back by `26 - k`, so one function handles both directions. `cin.ignore()` is needed so that `getline` does not read the leftover Enter, the same technique as Assignment 4, problem 618.

![Encrypt mode code](screenshots/05-encrypt-mode-code.png)
![Encrypt and decrypt test](screenshots/06-encrypt-decrypt-test.png)

## 7. Brute-Force Cracker

This is the attacker's side: the ciphertext is known, but the key is not. A Caesar cipher only has 25 possible keys, so every key can simply be tried.

It took four attempts. The bugs were passing a whole string to a function that takes one `char`, putting `return 0` inside the loop, and printing inside the inner loop:

![Attempt 1](screenshots/07-crack-attempt-1.png)
![Attempt 2](screenshots/08-crack-attempt-2.png)
![Attempt 3](screenshots/09-crack-attempt-3.png)
![Attempt 4](screenshots/10-crack-attempt-4.png)

The working structure is a **loop inside a loop**. The inner loop decrypts every character for one key, and the outer loop goes through all the keys. Each key works on a fresh copy of the ciphertext.

![Brute force success](screenshots/11-bruteforce-success.png)

`k = 3: Hello, World!` is the only line that is real English.

## 8. Frequency-Analysis Cracker

Reading 25 lines by eye is slow. In English, **E** makes up about 12.7% of letters, **T** 9.1% and **A** 8.2%, while **Z** is only 0.07%. `autocrack` scores every candidate by adding up how common its letters are, and the highest score wins.

Two bugs appeared along the way: `freq[0]` gave every letter the score of `a`, and a string was stored in a `double`:

![Score bug](screenshots/12-score-bug.png)
![bestScore bug](screenshots/13-bestscore-bug.png)
![Fixed](screenshots/14-bestscore-fixed.png)

After the fixes, it cracked a message without any manual reading:

![Autocrack success](screenshots/15-autocrack-success.png)

### Where it fails

To test its limits, `SOS. HELP.` was encrypted with key 5. `autocrack` confidently answered **`HDH. WTAE.`**:

![SOS HELP failure](screenshots/16-sos-help-failure.png)

| Candidate | Letter scores | Total |
|---|---|---|
| `SOS HELP` (correct) | 6.3 + 7.5 + 6.3 + 6.1 + 12.7 + 4.0 + 1.9 | **44.8** |
| `HDH WTAE` (garbage) | 6.1 + 4.3 + 6.1 + 2.4 + 9.1 + 8.2 + 12.7 | **48.9** |

With only 7 letters, there is not enough data for the statistics to work. The wrong candidate happens to contain T, A and E, so it scores higher. On long sentences, real English consistently wins. The tool only knows which letters are common, not what real words look like.

## 9. CTF Challenge

`challenge.cpp` shows an intercepted message, asks for the plaintext, and prints a flag if the answer is correct.

![Challenge code](screenshots/17-challenge-code.png)

To test it end to end, `autocrack` was run on the challenge's ciphertext. It found key 21, and the flag was printed:

![Challenge works](screenshots/18-challenge-works.png)

The challenge then received a terminal makeover: ANSI colours, a banner, a typewriter effect, and ACCESS GRANTED / ACCESS DENIED screens.

![Styled challenge](screenshots/19-styled-challenge.png)

## 10. Network Deployment

```bash
ncat -l -k 4444 -e ./challenge
```

`ncat` listens on port 4444 (`-l`), keeps listening after each player disconnects (`-k`), and runs `./challenge` for every connection (`-e`). The program's `cin` and `cout` are connected to the network socket instead of the keyboard and screen, which is why every output line needs `endl` or `flush`.

### Firewall finding

When I tried to open the port, Fedora reported that it was **already open**:

![Firewall check](screenshots/20-firewall-check.png)
![Open ports](screenshots/21-open-ports.png)

The default Fedora Workstation firewall zone opens **every port from 1025 to 65535**, TCP and UDP. Any program listening on a high port is reachable by every device on the same network. That is convenient at home but risky on university or café Wi-Fi.

### Network troubleshooting

The phone could not connect on the first Wi-Fi network. Switching to the phone's hotspot gave the laptop a new IP address, and the connection worked:

![Network switch](screenshots/22-network-switch.png)

*IP addresses are redacted in all screenshots.*

## 11. The Attack

From the phone, in Termux:

```bash
nc <laptop-ip> 4444
```

The challenge arrived over the network, colours and animation included:

![Phone connected](screenshots/23-phone-connected.jpg)

The intercepted message was copied to the laptop, and `autocrack` found key 21:

![Autocrack on the intercepted message](screenshots/24-autocrack-intercepted.png)

The plaintext was then typed back on the phone:

![Flag captured](screenshots/25-phone-flag.jpg)

**ACCESS GRANTED.** The message was intercepted, cracked without the key, and the flag was captured remotely.

## 12. Verified Results

| Functionality | Result |
|---|---|
| Encryption and decryption of full sentences | Verified |
| Brute force of all 25 keys | Verified |
| Automatic key recovery on long messages | Verified |
| Automatic key recovery on short messages | Fails (documented) |
| CTF challenge with flag | Verified |
| Challenge served over the network with `ncat` | Verified |
| Remote attack from Android / Termux | Verified |
| Multiple candidates or dictionary scoring | Not implemented |
| Random key per connection | Not implemented |

## 13. Security Considerations

The Caesar cipher provides no real security. Its 25-key space falls to brute force instantly, and frequency analysis breaks it without guessing.

`challenge.cpp` contains the answer and the flag in plain text. Anyone with the source code can read them, so the challenge is only meaningful when players connect over the network.

`ncat -e` connects a program directly to the network. It should only be run on trusted networks and stopped with `Ctrl+C` when finished.

Fedora Workstation's default firewall zone exposes ports 1025–65535. On untrusted networks, the connection should be moved to the stricter `public` zone:

```bash
sudo nmcli connection modify "<wifi-name>" connection.zone public
```

IP addresses in all screenshots have been redacted.

## 14. Known Limitations

`autocrack` returns a single best candidate and is unreliable on short messages, as shown with `SOS. HELP.`

Scoring is based on single-letter frequencies only. It has no knowledge of real words.

The challenge always uses the same ciphertext and key, so the answer is the same for every player.

The tools only shift English letters. Other alphabets and characters pass through unchanged.

## 15. Future Improvements

Potential enhancements include showing the top three candidates, dictionary-based scoring, a chi-squared test for frequency scoring, a random key for every connection, and a Vigenère cipher with its own cracker.

These are proposed improvements, not features of the current implementation.

## 16. Source Code

| File | Lines | Description |
|---|---|---|
| [`caesar.cpp`](caesar.cpp) | 19 | Encrypt / decrypt tool with the `shift()` function |
| [`crack.cpp`](crack.cpp) | 18 | Brute force over all 25 keys |
| [`autocrack.cpp`](autocrack.cpp) | 34 | Frequency-analysis cracker |
| [`challenge.cpp`](challenge.cpp) | 82 | Styled CTF challenge |

All programs use only the C++ standard library.

> ⚠️ Spoiler: `challenge.cpp` contains the answer and the flag. Try to crack the challenge before reading the source.

## 17. Installation and Usage

### Prerequisites

Install the compiler and `ncat` on Fedora if necessary:

```bash
sudo dnf install gcc-c++ nmap-ncat
```

On Android, install Termux, then inside Termux:

```bash
pkg install netcat-openbsd
```

### Compiling

```bash
g++ caesar.cpp    -o caesar
g++ crack.cpp     -o crack
g++ autocrack.cpp -o autocrack
g++ challenge.cpp -o challenge
```

### Running the tools

| Tool | Input |
|---|---|
| `./caesar` | Mode (`e` or `d`), a sentence and a key, each on its own line |
| `./crack` | A ciphertext line. Prints all 25 attempts |
| `./autocrack` | A ciphertext line. Prints the best key and plaintext |
| `./challenge` | Play locally |

### Serving the challenge

```bash
ncat -l -k 4444 -e ./challenge
```

Find the laptop's IP address:

```bash
hostname -I
```

Connect from another device on the same network:

```bash
nc <laptop-ip> 4444
```

To stop the server:

```text
Ctrl+C
```

## 18. Testing

Encrypt and decrypt a sentence with the same key and confirm the original text comes back.

Run `./crack` on a known ciphertext and confirm that exactly one line is real English.

Run `./autocrack` on a long sentence, then on a short one such as `SOS. HELP.`, and compare the results.

Serve the challenge with `ncat`, connect from a second device, crack the intercepted message, and submit the plaintext to receive the flag.

## 19. Conclusion

caesar-ctf turned a single exam problem into a complete attack chain: building a cipher, breaking it by brute force, breaking it automatically with frequency analysis, and capturing a flag from a challenge served over the network.

The project combined exam material (nested loops, the "best so far" pattern, `char` vs `string`, `cin` vs `getline`) with practical security concepts: weak key spaces, statistical cryptanalysis and its limits, turning console programs into network services, and checking firewall defaults.

Knowing where a tool fails, like `autocrack` on short messages, turned out to be as important as making it work.

The working toolkit provides a foundation for stronger classical ciphers such as Vigenère and for more advanced CTF challenge development.
