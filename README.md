# Smart IoT-Based Energy Meter
Group 6 | Integrated Design Project B

This source archive accompanies Appendices 4 to 6 of the project report.

- Modbus-Master reads five DDM18SD parameters and logs readings to microSD and ThingSpeak.
- Modbus-Slave monitors two MCB inputs and updates Firebase RTDB. Access rules are in firebase-mcb.
- Smart-Energy-Cloudflare-Upload contains the dashboard. The email-alerts directory contains the Cloudflare Workers for budget and circuit notifications.

## Configuration
These listings are for review. Replace REDACTED settings locally and restore the trusted CA bundle before running the firmware. Configure Worker secrets separately. Never commit working credentials.

The dashboard uses the project version before the experimental appliance prediction feature. The local-only preview helper is excluded.
