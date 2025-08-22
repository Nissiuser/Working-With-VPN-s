VPN Usage Report – ProtonVPN
📌 Project Overview

This project demonstrates how ProtonVPN was used to anonymize browsing activity by masking the real IP address and rerouting traffic through VPN servers. The report includes:

Original IP details (without VPN)

New IP details (with ProtonVPN)

Dynamic IP reassignment proof

VPN protocol used (WireGuard – UDP)

📂 Repository Contents

Report.pdf → Final detailed VPN usage report

README.md → Documentation (this file)

⚡ Steps Performed

Checked original IP using whatismyipaddress.com

Connected to ProtonVPN Netherlands server (NL-FREE#92) using WireGuard (UDP).

Verified new IP address (different ISP and location).

Reconnected to demonstrate dynamic IP reassignment.

Captured VPN traffic with Wireshark for protocol analysis.

Compiled findings into a structured report.

🔐 Key Findings

Real IP (India, Google LLC) was successfully masked.

VPN assigned Netherlands-based IPs (WorldStream B.V.).

Encrypted tunneling via WireGuard ensured data privacy.

VPN rotation of IPs enhances anonymity.

🚀 How to Use

Open Report.pdf for the full documentation.

🛡️ Conclusion

ProtonVPN successfully anonymized browsing activity by hiding the real IP address, changing ISP/location details, encrypting data, and rotating IP addresses.
