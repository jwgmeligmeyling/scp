---
"@scp-dev/cli": patch
---

`swarm kimi` and a `kimi -p` worker of `swarm spawn` leave out `-y`, `--yolo` and `--auto`, which Kimi's print mode refuses, so such a worker no longer fails at startup.
