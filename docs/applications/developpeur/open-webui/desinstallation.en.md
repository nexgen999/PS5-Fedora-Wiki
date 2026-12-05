---
title: "Uninstallation"
order: 24
---

These commands remove Open WebUI. Careful: deleting the volume also erases every account and conversation.

## With Podman

```bash
# Stop and remove the container
podman stop open-webui
podman rm open-webui

# Remove the image (several GB)
podman rmi ghcr.io/open-webui/open-webui:main

# Remove the data (accounts, conversations, documents)
podman volume rm open-webui
```

Check that nothing is left:

```bash
podman ps -a
podman volume ls
```

If `podman volume rm` refuses because the volume is in use, stop the container first, then run the command again.

## With Python (pip)

```bash
# Remove the environment and the data in one go
rm -rf ~/.local/share/open-webui
```

If you started the interface from another folder, also delete the `.webui_secret_key` file there: it holds the session signing key.

## Keeping the conversations

Before deleting the volume, export what matters from the interface (**Settings → Database → Export**, or the per-conversation export). The Podman volume is not meant to be read by hand.
