# Wazuh Lab Notes - Task 04
## Phase 1 - Q1: Log Lifecycle
1. wazuh-agent log file read karta hai
2. Encrypt karke manager ko bhejta hai port 1514
3. wazuh-analysisd receive karta hai
4. Pre-decoder: timestamp, hostname, program_name extract karta hai
5. Custom decoder fields parse karta hai
6. Rule engine rules evaluate karta hai
7. Alert generate hota hai alerts.log mein save hota hai
## Phase 1 - Q2: Pre-Decoding Fields
timestamp, hostname, program_name, log_location
## Phase 1 - Q3: Sibling Decoders
Same parent ke saath multiple formats handle karne ke liye use hote hain
## Phase 1 - Q4: Performance
Bina if_sid ke har rule har log ke against evaluate hota hai
## Phase 2.1 Output
Decoder: sshd, srcip: 192.168.10.50, srcuser: admin, Rule ID: 5710, Level: 5

## Demo Video
https://drive.google.com/file/d/1TPqMCdWqr25n1ekT2C1X_Cc81NiAaZ3X/view?usp=drivesdk
