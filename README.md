# Samarth & Apurva — Ring Ceremony & Sangeet Sandhya Invitation

**Monday, 8 February 2027, 5:00 PM onwards** — Ring Ceremony, followed by Sangeet Sandhya & Dinner.  
**Venue:** Paradise Banquet Lawn, Devidas Lane, Opp. Raghunath Tower, Borivali (West), Mumbai – 400092 (valet parking).

## Preview

Open `dist/index.html` in a browser. No build step or dependencies.

## Server deployment

Requires a running Nginx. Creates its own site (`/etc/nginx/conf.d/ring-ceremony-invitation.conf`, files in `/var/www/ring-ceremony-invitation`) for **samarthapurva.publicvm.com** and leaves other sites untouched. Point the domain's DNS A record to `136.244.85.226` first.

```bash
git clone https://github.com/Aamir1055/samarthapurva.git /root/samarthapurva
cd /root/samarthapurva
bash deploy/install.sh
bash deploy/https.sh
```

`https.sh` needs Certbot and asks for an email address and terms acceptance. For later updates:

```bash
cd /root/samarthapurva && git pull && bash deploy/install.sh
```
