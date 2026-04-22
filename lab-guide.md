 ## 🧪 Lab Guide: Linux Commands Used

### 🔹 1. Creating Project Directory

mkdir ransomware
cd ransomware


Explanation:

* mkdir ransomware → Creates a new directory named *ransomware*
* cd ransomware → Moves into the created directory



### 🔹 2. Creating Text Files

 
echo "Hi i am new in this state" > new.txt
echo "Report: Implementation of ransomware" > report.txt
echo "Project: CDAXX" > project.txt


Explanation:

* echo → Used to write text into files
* > → Redirects output into a file (creates or overwrites file)



### 🔹 3. Listing Files

 
ls


Explanation:

* Displays all files in the current directory



### 🔹 4. Viewing File Content


cat project.txt
cat report.txt


Explanation:

* cat → Displays content of a file



### 🔹 5. Creating Python File


nano prg.py


Explanation:

* Opens Nano text editor to create/edit Python script


### 🔹 6. Running Python Script


python3 prog.py


Explanation:

* Executes the Python ransomware simulation script



### 🔹 7. Checking Network Interfaces


ifconfig


Explanation:

* Displays network configuration details such as IP address



### 🔹 8. Listing Available Capture Interfaces


tshark -D


Explanation:

* Shows all available network interfaces for packet capture



### 🔹 9. Capturing Network Traffic


sudo tshark -i eth0 -w ransomware_capture.pcap


Explanation:
* sudo → Runs command with admin privileges
* -i eth0 → Selects network interface
* -w → Saves captured packets into a file


### 🔹 10. Viewing Encryption Key

cat thekey.key


Explanation:

* Displays the generated encryption key used in the project
 

## 📌 Summary of Commands

| Command  | Purpose            |
| -------- | ------------------ |
| mkdir    | Create directory   |
| cd       | Change directory   |
| echo     | Create/write files |
| ls       | List files         |
| cat      | View file content  |
| nano     | Edit files         |
| python3  | Run script         |
| ifconfig | Network info       |
| tshark   | Packet capture     |

 
All commands were executed in a Linux environment to simulate real-world cybersecurity scenarios involving file handling and network analysis.

 