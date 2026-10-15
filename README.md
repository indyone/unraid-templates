# indyone's Unraid Templates

Unraid Community Applications templates maintained by [@indyone](https://github.com/indyone).

## Available templates

### ageLANServer

[![ageLANServer icon](ageLANServer/icon.png)](templates/ageLANServer.xml)

LAN server emulator for the Age of Empires Definitive Edition family. Lets you
play multiplayer over your local network without an internet connection or Xbox Live.

| Game | Value |
|------|-------|
| Age of Empires: DE | `age1` |
| Age of Empires II: DE | `age2` |
| Age of Empires III: DE | `age3` |
| Age of Empires IV | `age4` |
| Age of Mythology: Retold | `athens` |

Each container instance runs **one game**. For multiple games run one container per
game using an **ipvlan L2** custom network so each gets its own LAN IP.

Upstream project: [luskaner/ageLANServer](https://github.com/luskaner/ageLANServer)

---

## Support

- **Unraid setup** (these templates, the Docker image, volumes, networking, installing on Unraid):
  [open an issue here](https://github.com/indyone/unraid-templates/issues).
- **The server software itself** (game behaviour, launcher, bugs, feature requests) is developed and
  supported by its original author: [luskaner/ageLANServer issues](https://github.com/luskaner/ageLANServer/issues).

---

*More templates coming soon.*
