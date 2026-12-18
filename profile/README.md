# Shipsho

**Push-to-deploy on your own servers.** Shipsho turns any VPS, from any provider or at home, into your own Heroku or Vercel: deploy from Git, Docker images or Docker Compose, with databases and encrypted backups, HTTPS, pull-request previews, logs, alerts, and AI that explains failed deploys.

- Website: [shipsho.com](https://shipsho.com)
- Docs: [shipsho.com/docs](https://shipsho.com/docs/)
- Pricing: [shipsho.com/pricing](https://shipsho.com/pricing/): free for one server and 3 services; Pro $5 a month (or $50 a year) for 3 servers and 3 members, plus $1 per extra server and $3 per extra member; Agency $79 for agencies
- Compare: [Coolify](https://shipsho.com/compare/coolify/) · [Dokploy](https://shipsho.com/compare/dokploy/) · [Kamal](https://shipsho.com/compare/kamal/) · [Heroku](https://shipsho.com/compare/heroku/) · [Render](https://shipsho.com/compare/render/)

## How it works

The dashboard is hosted at app.shipsho.io. On each server you run one command, and a small agent connects *out* to Shipsho: no management port is opened, Shipsho never holds your SSH keys or root password, and the agent only runs signed, short-lived commands from a fixed list. Your apps, data and visitors' traffic stay on your server.

Works on Ubuntu 22.04+, Debian 12+, Rocky Linux, AlmaLinux, RHEL, CentOS Stream 9+ and Fedora 41+ (x86-64 or ARM), with 1 GB of memory or more.

## Is Shipsho open source?

Shipsho plans to open source its code in the future.

## Can I leave?

Yes. Your apps already run on your own servers, and any project can be exported to Docker Compose and run without Shipsho. Businesses that must run everything themselves can [ask about a self-hosted license](mailto:sales@shipsho.com).

Questions: [hello@shipsho.com](mailto:hello@shipsho.com)
