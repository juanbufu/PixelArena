# PixelArena

**English (primary)** | [简体中文](README.zh-CN.md)

A multiplayer 2D shooting game built with Unity. Players choose heroes with different abilities and fight across a selection of maps.

The project uses frame synchronization and a MySQL-backed server. The original server was deployed on Tencent Cloud, with clients connecting by IP address and port. Local testing requires server-side configuration, including the server address.

## Development notes

The early version had better synchronization over LAN than WAN. The update history records a later switch from TCP to UDP for operation-code transmission.

### Update 1 — 2018-03-14

- Three heroes and three colorful maps.
- A fully designed UI.
- [Demo video](https://v.qq.com/x/page/d0604cm50ej.html).

### Update 3 — 2018-04-01

Operation-code transmission changed from TCP to UDP. The original update notes report that this largely resolved the earlier networking issues.

The original README describes the project as unfinished, with further roles, weapons, and maps planned.
