# 🔓 PDF Password Cracking with John the Ripper & NetworkWalks

This repository contains a walkthrough of extracting a hash from a password-protected PDF and cracking it using **John the Ripper (JtR)** on Kali Linux, utilizing the famous `rockyou.txt` wordlist. It also demonstrates using online tools like the **NetworkWalks Hash Calculator** and **Dictionary Attack Lab**.

## 🛠️ Tools & Environment Used
*   **OS:** Kali Linux (running in VirtualBox)
*   **Tool:** John the Ripper (JtR)
*   **Wordlist:** `rockyou.txt` (`/usr/share/wordlists/rockyou.txt`)
*   **Web Tools:** [NetworkWalks Hash Calculator](https://networkwalks.com/hash-calculator/) & [Password Cracker](https://networkwalks.com/password-cracker/)
*   **Target:** `My Locked PDF1.pdf`

---

## 🚀 Step-by-Step Walkthrough

### Step 1: Extract the Hash from the PDF
First, we need to extract the crackable hash from the encrypted PDF. Using the NetworkWalks Hash Calculator, we upload the PDF and extract the `$pdf$` hash format, which is compatible with John the Ripper.

![Hash Extraction](images/2-hash-extraction.png)
*The extracted hash begins with `$pdf$4*4*128*...`*

### Step 2: Alternative Online Dictionary Attack
As an alternative to local cracking, you can use the NetworkWalks Password Cracker. By pasting the extracted hash, it performs a dictionary attack and successfully matches the password: **`good-luck`**.

![NetworkWalks Dictionary Attack](images/3-networkwalks-cracker.png)

### Step 3: Cracking Locally with John the Ripper
To do this locally on Kali Linux, save the extracted hash into a text file named `pdfhash.txt`. Then, run John the Ripper using the `rockyou.txt` wordlist.

Open your terminal and run:
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt pdfhash.txt

###CHEAT SHEET

# Navigate to the downloads directory
cd ~/Downloads

# Crack the hash using John the Ripper and rockyou.txt
john --wordlist=/usr/share/wordlists/rockyou.txt pdfhash.txt

# Display the cracked password
john --show pdfhash.txt

<img width="1328" height="677" alt="Screenshot 2026-12-06 081020" src="https://github.com/user-attachments/assets/3b107ba9-f2df-4077-9932-bdf74848322b" />
<img width="1274" height="682" alt="Screenshot 2026-12-06 080955" src="https://github.com/user-attachments/assets/d423340d-a6fb-4b9b-aa7d-9ace9650ed1e" />
<img width="997" height="720" alt="Screenshot 2026-12-06 080759" src="https://github.com/user-attachments/assets/947bf285-868b-4b41-bb0a-3b60501a366f" />
<img width="1362" height="696" alt="Screenshot 2026-12-06 081337" src="https://github.com/user-attachments/assets/017e5828-24f6-4698-932c-b2c982ed0408" />
