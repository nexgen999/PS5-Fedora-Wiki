---
title: "Désinstallation"
order: 72
---

Les commandes ci-dessous retirent l'application. Vos jeux et vos fichiers personnels ne sont pas touchés, sauf mention contraire.

## Retirer la couche Vulkan MAKO Renderer

Supprime la couche Vulkan, ses lanceurs et l'override Remote Play. Vos profils et les extensions Flatpak sont conservés. Dans Decky, le même bouton s'appelle **Remove MAKO Renderer**.

```bash
~/.local/bin/mako-installer --uninstall
```

Le plugin MAKO lui-même se retire depuis Decky Loader (menu du plugin, **Uninstall**) : la couche Vulkan reste alors en place, d'où la commande ci-dessus.
