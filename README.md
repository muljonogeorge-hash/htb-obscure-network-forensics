# Network Forensics Investigation of an Obfuscated PHP Web Shell Attack

> **Platform:** Hack The Box  
> **Challenge:** Obscure  
> **Category:** CTF – Forensics  
> **Focus:** Network Forensics, PHP Web Shell Analysis, Data Exfiltration, Password Recovery  
> **Status:** Completed

## 1. Overview

This report documents a network forensics investigation of an Apache web server compromised through an arbitrary PHP file upload vulnerability.

The attacker uploaded an obfuscated PHP web shell named `support.php` and used it to execute commands on the server. Network traffic captured in a PCAP file was analyzed to reconstruct the attacker's activities and identify potentially compromised data.

The investigation revealed that the attacker discovered a KeePass password database belonging to the `developer` user, extracted it through an HTTP response, and recovered its master password using John the Ripper.

**Recovered flag:**

```text
HTB{pr0tect_y0_shellZ}
```

## 2. Objectives

- Analyze the provided PCAP file to identify suspicious HTTP traffic.
- Identify commands executed through the uploaded PHP web shell.
- Determine the execution context of the attacker.
- Identify sensitive files accessed by the attacker.
- Reconstruct the data extraction process.
- Recover the KeePass database password and retrieve the challenge flag.

## 3. Challenge Scenario

According to the challenge description, an attacker exploited an arbitrary PHP file upload vulnerability in an Apache web server.

The attacker uploaded an obfuscated PHP shell named `support.php` into the server's upload directory. The server's network traffic was captured using `tcpdump` before the HTTP service was terminated for investigation.

The provided evidence included:

| File | Description |
|---|---|
| `19-05-21_22532255.pcap` | Network traffic capture |
| `support.php` | Obfuscated PHP web shell |
| `to-do.txt` | Additional challenge file |

The ZIP archive password was `hackthebox`.

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic inspection |
| TShark | Command-line PCAP analysis |
| Python 3 | Decoding web shell responses |
| Base64 | Decoding encoded data |
| zlib | Decompressing web shell output |
| XOR | Reversing the web shell's XOR encoding |
| John the Ripper | Recovering the KeePass master password |
| `keepass2john` | Converting the KeePass database into a crackable hash |
| KeePassXC | Opening and inspecting the KeePass database |

## 5. Investigation Methodology

### 5.1 Identifying Suspicious HTTP Requests

The PCAP file was opened in Wireshark. The following display filter was used to identify HTTP POST requests:

```wireshark
http.request.method == "POST"
```

Four suspicious POST requests to the following endpoint were identified:

```text
/uploads/support.php
```

The requests originated from:

```text
Source IP:      23.129.64.207
Destination IP: 10.132.0.2
HTTP Host:      34.76.8.86
```

The requests were selected for further investigation using Wireshark's **Follow TCP Stream** feature.

### 5.2 Analyzing the Obfuscated PHP Web Shell

The provided `support.php` source code was inspected to understand its encoding mechanism.

The web shell used:
- XOR encryption with a repeating key.
- Base64 encoding.
- zlib compression and decompression.
- Custom markers to identify the encoded payload.
- Dynamic execution using PHP `eval()`.

The relevant values recovered from the PHP source were:

| Parameter | Value |
|---|---|
| XOR key | `80e32263` |
| Prefix | `0UlYyJHG87EJqEz6` |
| Start marker | `6f8af44abea0` |
| End marker | `351039f4a7b5` |

The response decoding process was reconstructed as follows:

1. Extract the HTTP response body.
2. Remove the prefix and custom markers.
3. Decode the Base64 payload.
4. Reverse the XOR operation.
5. Decompress the resulting data using zlib.

This process allowed the original command output to be recovered from the captured HTTP traffic.

### 5.3 Reconstructing the Attacker's Commands

Four significant HTTP POST requests were identified:

| Frame | Time (UTC) | Reconstructed command | Purpose |
|---|---|---|---|
| 20 | 20:54:04 | `id` | Identify the execution user |
| 426 | 20:54:18 | `ls -lah /home/*` | Discover files in home directories |
| 442 | 20:54:41 | `chdir('/home/developer')` | Change the working directory |
| 462 | 20:55:01 | `base64 -w 0 pwdb.kdbx` | Extract the KeePass database |

The commands were reconstructed from the decoded HTTP request payloads and their corresponding responses.

## 6. Findings

### 6.1 Command Execution Under `www-data`

The first command executed by the attacker was:

```bash
id
```

The decoded HTTP response revealed:

```text
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

This indicates that the web shell executed commands under the Apache web server's `www-data` account. The observed execution context was not root.

### 6.2 Discovery of Sensitive Data

The attacker subsequently executed:

```bash
ls -lah /home/*
```

The decoded response revealed the following directory:

```text
/home/developer/
```

Among the files listed was:

```text
pwdb.kdbx
```

The file details showed:

```text
-rw-r--r-- 1 developer developer 1.6K pwdb.kdbx
```

This indicated that a KeePass password database was present in the developer's home directory.

### 6.3 Accessing the Developer Directory

The attacker then changed the web shell's working directory:

```php
chdir('/home/developer');
```

The corresponding response confirmed the new working directory:

```text
/home/developer
```

Changing the working directory does not change the operating system user. The shell's execution context remained `www-data`.

### 6.4 KeePass Database Extraction

The final observed command was:

```bash
base64 -w 0 pwdb.kdbx
```

The command converted the KeePass database into a Base64 string. The encoded output was returned through the HTTP response generated by the web shell.

The response contained:

```http
HTTP/1.1 200 OK
Content-Length: 2240
```

The response payload was extracted from the TCP stream and decoded using the reverse-engineered PHP web shell encoding mechanism.

The resulting file was saved as:

```text
pwdb.kdbx
```

The file was verified using:

```bash
file pwdb.kdbx
```

Output:

```text
pwdb.kdbx: Keepass password database 2.x KDBX
```

The extracted database was approximately 1.6 KB in size.

### 6.5 KeePass Password Recovery

The extracted KeePass database was converted into a password hash using `keepass2john`:

```bash
keepass2john pwdb.kdbx > pwdb.hash
```

John the Ripper was then used with the RockYou wordlist:

```bash
john pwdb.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

The recovered master password was:

```text
chainsaw
```

The password was subsequently used to open the database in KeePassXC.

### 6.6 Flag Recovery

After successfully opening the KeePass database, the challenge flag was recovered:

```text
HTB{pr0tect_y0_shellZ}
```

This completed the investigation.

## 7. Attack Timeline

| Time (UTC) | Activity |
|---|---|
| 20:54:04 | Executes `id` through the PHP web shell |
| 20:54:18 | Lists files under `/home/*` |
| 20:54:41 | Changes working directory to `/home/developer` |
| 20:55:01 | Reads and Base64-encodes `pwdb.kdbx` |

The timeline was reconstructed from the HTTP traffic captured in the provided PCAP file.

## 8. Evidence and Screenshots

Place the screenshots in an `evidence/` directory in this repository.

| No. | Screenshot | Description |
|---|---|---|
| 1 | `01-wireshark-post.png` | Four suspicious POST requests to `support.php` |
| 2 | `02-command-id.png` | Decoded command output identifying `www-data` |
| 3 | `03-discover-keepass.png` | Discovery of `pwdb.kdbx` |
| 4 | `04-http-response.png` | HTTP response containing encoded database output |
| 5 | `05-extract-database.png` | Verification of the extracted KDBX file |
| 6 | `06-john-cracked.png` | John the Ripper recovering the master password |
| 7 | `07-keepass-open.png` | Successfully opened KeePass database |
| 8 | `08-flag.png` | Recovered HTB challenge flag |

To display the screenshots directly in this README, add these lines after uploading the images:

```markdown
### Evidence 1 — Suspicious HTTP POST Requests
![Wireshark POST requests](evidence/01-wireshark-post.png)

### Evidence 2 — Command Execution as www-data
![Decoded id output](evidence/02-command-id.png)

### Evidence 3 — Discovery of the KeePass Database
![KeePass discovery](evidence/03-discover-keepass.png)

### Evidence 4 — Encoded HTTP Response
![HTTP response](evidence/04-http-response.png)

### Evidence 5 — Extracted KDBX Database
![KDBX verification](evidence/05-extract-database.png)

### Evidence 6 — Password Recovery
![John the Ripper result](evidence/06-john-cracked.png)

### Evidence 7 — KeePassXC Database
![KeePassXC opened](evidence/07-keepass-open.png)

### Evidence 8 — Recovered Flag
![Recovered flag](evidence/08-flag.png)
```

## 9. Security Impact

The investigation demonstrated several security issues:

1. **Arbitrary PHP file upload:** An attacker could upload and execute a PHP web shell through the application's upload functionality.
2. **Remote command execution:** The web shell allowed an attacker to execute operating system commands on the server.
3. **Sensitive file exposure:** The attacker could discover a password database stored in a user's home directory.
4. **Data exfiltration:** The KeePass database was returned through an HTTP response.
5. **Credential compromise:** The database's master password was recovered through offline password cracking using a dictionary attack.

Although the observed shell operated as `www-data`, it was still able to access and extract the discovered database in this environment.

## 10. Recommendations and Mitigations

### File Upload Security

- Validate uploaded files using an allowlist of permitted file types.
- Do not rely solely on file extensions or client-provided MIME types.
- Store uploaded files outside the web root whenever possible.
- Disable PHP execution in upload directories.
- Generate server-side filenames rather than trusting user-provided filenames.

### Server Hardening

- Apply the principle of least privilege to web server accounts.
- Restrict access to sensitive user directories and files.
- Avoid storing sensitive credentials or password databases in locations accessible to web applications.
- Regularly update Apache, PHP, and related components.

### Monitoring and Detection

- Monitor unusual HTTP POST requests and suspicious PHP execution.
- Detect unexpected command execution by web server processes.
- Monitor unusual outbound traffic and large HTTP responses.
- Maintain centralized application and server logs.

### Credential Protection

- Use strong, unique master passwords for password databases.
- Protect password database files with restrictive permissions.
- Avoid exposing password databases to web server processes.
- Rotate credentials if a password database is suspected to have been compromised.

## 11. Conclusion

The investigation successfully reconstructed an attack involving an obfuscated PHP web shell uploaded to an Apache web server.

By analyzing the provided PCAP file, the web shell's encoding mechanism was reverse-engineered, allowing the attacker's commands and their responses to be recovered.

The attacker executed commands as `www-data`, discovered a KeePass database in `/home/developer/`, and extracted the database through an HTTP response.

The extracted database was subsequently analyzed using `keepass2john`, John the Ripper, and KeePassXC. This led to the recovery of the master password and the final challenge flag:

```text
HTB{pr0tect_y0_shellZ}
```

This challenge demonstrates how network forensics can be used to reconstruct attacker activity, identify exposed sensitive data, and recover evidence of data exfiltration from captured network traffic.

## 12. Disclaimer

This report was produced for educational purposes as part of a Hack The Box CTF challenge. All investigation activities were conducted within the authorized challenge environment.
