Secure Network Design 

project links:https://docs.google.com/document/d/1e784RB81NJ3WVWwGAQi6GAT8HC6vj0UzP_CzwLmY2-g/edit?usp=drive_link
https://drive.google.com/file/d/13vRxgw4ika634AtcBDtF-LLUrW5nJufX/view?usp=drive_link
https://drive.google.com/file/d/1d5vXVrueMeYDSr__0Cl4WRc8Pl7owbez/view?usp=drive_link
https://docs.google.com/document/d/13Oal_EKwg7r8uqF5ghQl0Km-TySBgaPMV0TCbAS-jjg/edit?usp=drive_link
https://docs.google.com/document/d/1lnTGsb-GGWMsYbXcOhFCA-y2kpKTIgBk9_QtYkMRcfU/edit?usp=drive_link


Focus: Network Hardening, Segmentation, and Firewall Configuration.

Overview: Designed a secure network topology for a small office using Network Segmentation principles to isolate critical assets from guest users.

Key Implementations:

Zone Segmentation: Created two distinct VLANs:

Secure Office Zone: For internal servers and workstations.

Guest Wi-Fi Zone: Completely isolated (192.168.50.x) to prevent visitors from accessing company data.

Vulnerability Scanning: Used Nmap to simulate an external attacker performing reconnaissance, identifying open ports (HTTP/SSH).

Firewall Hardening: Configured "Default Deny" policies and Access Control Lists (ACLs) to block unauthorized Telnet/SSH attempts.