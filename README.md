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
```bash'''
john --wordlist=/usr/share/wordlists/rockyou.txt pdfhash.txt

###CHEAT SHEET

# Navigate to the downloads directory
cd ~/Downloads

# Crack the hash using John the Ripper and rockyou.txt
john --wordlist=/usr/share/wordlists/rockyou.txt pdfhash.txt

# Display the cracked password
john --show pdfhash.txt

