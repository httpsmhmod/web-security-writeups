# 🥒 Pickle Rick | TryHackMe CTF Write-up

## 1. Overview

Pickle Rick is a beginner-friendly Rick and Morty themed room on TryHackMe. The goal is to exploit a web server and find three secret ingredients that Rick needs to turn himself back from a pickle.

| | |
|---|---|
| **Platform** | TryHackMe |
| **Room** | Pickle Rick |
| **Challenges** | 3 (three ingredients) |
| **Key techniques** | Source review, gobuster, robots.txt, command injection, sudo misconfiguration |

> **Note:** the target IP changes with every session (the screenshots and commands below were taken from different sessions), so replace it with your own machine IP.

## 2. Reconnaissance

### 2.1 Opening the target

We started by browsing to the target IP. The page is a Rick and Morty themed message: Rick turned himself into a pickle and needs us to log on to his computer and find the last three secret ingredients, but he has forgotten the password.

![Landing page of the target web server.](images/fig1.png)
*Figure 1: Landing page of the target web server.*

### 2.2 Viewing the page source

Viewing the page source reveals an HTML comment left by the developer, which discloses a username:

```bash
R1ckRul3s
```

![HTML comment in the page source leaking the username.](images/fig2.png)
*Figure 2: HTML comment in the page source leaking the username.*

### 2.3 Directory enumeration with gobuster

Having a username, we still need a password and a login page, so we enumerated hidden files and directories:

```bash
gobuster dir -u http://<TARGET_IP>/ \
  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
  -x php,html,txt
```

Interesting results: `/login.php`, `/portal.php` (redirects to login), `/assets/` and `/robots.txt`.

![Gobuster results.](images/fig3.png)
*Figure 3: Gobuster results.*

### 2.4 Finding the password in robots.txt

Opening `/robots.txt` shows a strange string, which is the password:

```bash
Wubbalubbadubdub
```

![The contents of robots.txt.](images/fig4.png)
*Figure 4: The contents of robots.txt.*

## 3. Gaining Access

Logging in at `/login.php` with `R1ckRul3s` / `Wubbalubbadubdub` redirects us to `portal.php`, which contains a **Command Panel** that executes system commands on the server.

![The Command Panel after logging in.](images/fig5.png)
*Figure 5: The Command Panel after logging in.*

## 4. Challenge 1: First Ingredient

Running `ls` in the Command Panel lists the web root. The file `Sup3rS3cretPickl3Ingred.txt` stands out (`robots.txt` is also highlighted, it was the password source).

```bash
ls
```

![Directory listing showing Sup3rS3cretPickl3Ingred.txt.](images/fig6.png)
*Figure 6: Directory listing showing Sup3rS3cretPickl3Ingred.txt.*

Reading it with `less`:

```bash
less Sup3rS3cretPickl3Ingred.txt
```

![Output of the first ingredient file.](images/fig7.png)
*Figure 7: Output of the first ingredient file.*

<details>
<summary>🧪 Ingredient 1 (spoiler)</summary>

`mr. meeseek hair`

</details>

## 5. Challenge 2: Second Ingredient

Next we looked in Rick's home directory:

```bash
sudo ls -la /home/rick
```

The file named `second ingredients` (with a space in the name) is there.

![Contents of /home/rick.](images/fig8.png)
*Figure 8: Contents of /home/rick.*

Because of the space in the file name, we escape it with a backslash. We used `egrep` to print the file, as simple commands like `cat` can be blocked by the panel:

```bash
egrep '.' /home/rick/second\ ingredients
```

![Reading the second ingredient.](images/fig9.png)
*Figure 9: Reading the second ingredient.*

<details>
<summary>🧪 Ingredient 2 (spoiler)</summary>

`1 jerry tear`

</details>

## 6. Challenge 3: Third Ingredient (Privilege Escalation)

The last ingredient is not in a user directory, so it is probably in `/root`. We first checked what our user (`www-data`) can run with sudo:

```bash
sudo -l
```

![Output of sudo -l.](images/fig10.png)
*Figure 10: Output of sudo -l.*

The output shows `(ALL) NOPASSWD: ALL`, meaning `www-data` can run **any command as root without a password**. This is a severe misconfiguration and gives us full root access.

We listed the root directory:

```bash
sudo ls -la /root
```

![Listing of /root showing 3rd.txt.](images/fig11.png)
*Figure 11: Listing of /root showing 3rd.txt.*

And read the file:

```bash
sudo less /root/3rd.txt
```

![Reading the third ingredient.](images/fig12.png)
*Figure 12: Reading the third ingredient.*

<details>
<summary>🧪 Ingredient 3 (spoiler)</summary>

`fleeb juice`

</details>

## 7. Attack Chain

1. Viewed the page source and found the username `R1ckRul3s`.
2. Ran gobuster and discovered `robots.txt`, `login.php` and `portal.php`.
3. Found the password `Wubbalubbadubdub` in `robots.txt`.
4. Logged in and used the Command Panel to execute commands.
5. Found ingredient 1 in the web root and ingredient 2 in `/home/rick`.
6. Abused sudo (`NOPASSWD: ALL`) to read `/root/3rd.txt` for ingredient 3.

## 8. Lessons Learned and Mitigations

- Never leave credentials or notes in HTML comments.
- Do not store passwords in public files such as `robots.txt`; it is not an access control mechanism.
- Do not expose a panel that executes raw system commands; use input validation and allow-lists if such a feature is truly needed.
- Apply the principle of least privilege: the web server user should never have `NOPASSWD: ALL` in sudoers.

---
📄 [PDF version](PickleRick.pdf)
