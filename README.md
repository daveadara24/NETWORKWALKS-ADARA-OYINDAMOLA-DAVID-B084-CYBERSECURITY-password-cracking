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

<img width="1362" height="696" alt="Screenshot 2026-12-06 081337" src="https://github.com/user-attachments/assets/66385ecb-0b79-4bf4-8859-da41d927a7ea" />
<img width="1328" height="677" alt="Screenshot 2026-12-06 081020" src="https://github.com/user-attachments/assets/a8313d02-80db-412b-9212-839f8519998a" />
<img width="1274" height="682" alt="Screenshot 2026-12-06 080955" src="https://github.com/user-attachments/assets/f30dc523-ac3d-4233-acaf-c493b89c9c6f" />
<img width="997" height="720" alt="Screenshot 2026-12-06 080759" src="https://github.com/user-attachments/assets/f154765c-151a-40b8-9eb1-b3ee9e72a9e3" />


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

