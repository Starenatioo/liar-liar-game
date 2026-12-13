LIAR LIAR — PLAY ON YOUR IPHONE

The game is a small static website. Keep index.html and both PNG files together.

PLAY ON THE SAME WI-FI
1. Extract this folder on your Windows PC.
2. Open PowerShell in the extracted liar-liar-mobile folder.
3. Run: python -m http.server 8765 --bind 0.0.0.0
4. On the PC, run ipconfig and note the IPv4 address for Wi-Fi or Ethernet (not Tailscale).
5. On your iPhone, join the same Wi-Fi and open Safari to http://PC-IP:8765/ (replace PC-IP with the address from ipconfig).
6. If Windows Firewall asks, allow Python on your private network.

Stop the server with Ctrl+C in PowerShell. The PC must stay on while you play.
