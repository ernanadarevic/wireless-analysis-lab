# Wireless Frame Analysis Lab

**Goal:** Analyze an 802.11 packet capture to identify devices, access points and signal details.

**Tools:** Wireshark

## Frequencies and Channels
The capture included both 2.4 GHz and 5 GHz traffic. I filtered for channel 6 (2437 MHz).

<img width="496" height="421" alt="Screenshot 2026-12-24 at 6 08 34 PM" src="https://github.com/user-attachments/assets/6dc2e61e-3f98-4186-a54d-657e3734c890" />


*Wireshark filtered to traffic on channel 6.*

## Clients and Access Points
I used probe request and beacon frames to identify 8 client devices and 4 access points.



<img width="495" height="422" alt="Screenshot 2026-12-24 at 6 09 31 PM" src="https://github.com/user-attachments/assets/b03cb0dd-f951-4d7f-9073-a02c7702a489" />



*Probe request frames from client devices.*



<img width="521" height="440" alt="Screenshot 2026-12-24 at 6 11 30 PM" src="https://github.com/user-attachments/assets/e9eca0c2-2338-4d79-a348-350084331712" />


*Endpoints sending beacon frames.*

## Security Risks
- **Evil twin:** a fake network imitates a real one to capture traffic or logins
- **Deauthentication:** forged disconnect messages kick devices off Wi-Fi

## What I Learned
Filters make it much easier to sort wireless traffic by channel and frame type.
