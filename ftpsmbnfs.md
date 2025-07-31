# 🧰 Easy Enumeration Labs – FTP, SMB, NFS

## 📁 Target IP: `10.129.86.248`

---

## 1⃣ FTP Enumeration

### 🔹 Q1: What version of the FTP server is running?

Run an Nmap scan:

```bash
sudo nmap -sS -sC -sV 10.129.86.248
```

**Result:**  
FTP banner shows:  
`220 InFreight FTP v1.1`

---

### 🔹 Q2: Enumerate the FTP server and find `flag.txt`

Steps:

```bash
ftp anonymous@10.129.86.248 -p
```

Login succeeds with anonymous access.

FTP session:

```bash
ftp> ls
-rw-r--r--   1 ftpuser  ftpuser        39 Nov  8  2021 flag.txt

ftp> get flag.txt
```

Exit FTP and view the file:

```bash
cat flag.txt
```

👌 **Flag found in FTP directory.**

---

## 2⃣ SMB Enumeration

### 🔹 Q1: What version of the SMB server is running?

Use Nmap:

```bash
sudo nmap -sS -sC -sV 10.129.86.248
```

---

### 🔹 Q2: What is the name of the accessible share?

Use:

```bash
smbclient -N -L //10.129.86.248
```

**Discovered share:** `sambashare`

---

### 🔹 Q3: Connect and retrieve `flag.txt`

```bash
smbclient -N //10.129.86.248/sambashare
```

Then:

```bash
smb: \> cd contents
smb: \contents\> get flag.txt
```

Exit and:

```bash
cat flag.txt
```

👌 **Flag successfully retrieved.**

---

### 🔹 Q4: What domain does the server belong to?
### 🔹 Q5: What’s the customized name of the `sambashare`?

Use enumeration tool:

```bash
python3 enum4linux-ng.py 10.129.86.248
```

---

### 🔹 Q6: What is the full system path of that share?

```bash
rpcclient -U "" -N 10.129.86.248
rpcclient $> netshareenum
```

👌 **You will get full system path and customized share info here.**

---

## 3⃣ NFS Enumeration

### 🔹 Q1: Contents of `flag.txt` in `/var/nfs`

First, list NFS shares:

```bash
showmount -e 10.129.86.248
```

Create a mount directory and mount it:

```bash
mkdir target-NFS
sudo mount -t nfs 10.129.86.248:/var/nfs ./target-NFS/ -o nolock
cd target-NFS
ls
cat flag.txt
```

👌 **Flag found in `/var/nfs`.**

---

### 🔹 Q2: Contents of `flag.txt` in `/mnt/nfsshare`

Unmount the first share:

```bash
sudo umount target-NFS
```

Then mount the second one:

```bash
sudo mount -t nfs 10.129.86.248:/mnt/nfsshare ./target-NFS/ -o nolock
cd target-NFS
ls
cat flag.txt
```

👌 **Flag successfully retrieved from `nfsshare`.**
