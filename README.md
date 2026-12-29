# CachyOS Server Edition : déploiement sur Proxmox VE

![CachyOS](https://img.shields.io/badge/CachyOS-Server_Edition-00AA88)
![Arch Linux](https://img.shields.io/badge/base-Arch_Linux-1793D1?logo=archlinux&logoColor=white)
![Proxmox VE](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-blue)
[![Licence](https://img.shields.io/badge/licence-CC_BY--NC_4.0-lightgrey)](https://creativecommons.org/licenses/by-nc/4.0/deed.fr)
![Dernier commit](https://img.shields.io/github/last-commit/valorisa/cachyos-server-proxmox-fr)

Fiche en français sur l’édition serveur de [CachyOS](https://cachyos.org/), distribution basée sur Arch Linux et axée sur la performance.

> Dépôt non officiel, sans lien avec le projet CachyOS. Les commandes proviennent de l’article source et n’ont pas été testées par l’auteur de ce dépôt. État des informations : 29 décembre 2026.

## Sommaire

- [En bref](#en-bref)
- [Images disponibles](#images-disponibles)
- [Sécurité](#sécurité)
- [Déploiement sur Proxmox VE](#déploiement-sur-proxmox-ve)
- [Conteneurs](#conteneurs)
- [Sources](#sources)

## En bref

- Premières images publiées sur GitHub les 29 et 30 novembre 2026 ; disponibilité confirmée dans le bilan de l’équipe du 23 décembre.
- Pas d’ISO dédiée : des images prêtes à l’emploi, ou l’installateur en ligne de commande depuis l’ISO classique.
- Rolling release, sans version LTS.

## Images disponibles

| Cible | Format | Remarque |
|---|---|---|
| VM et cloud (Proxmox VE, KVM, Hetzner Cloud, DigitalOcean) | `.qcow2`, `.raw.zst` | Configuration par cloud-init, noyau `linux-cachyos-server` |
| Conteneurs (Proxmox LXC, Incus, Docker, Podman) | archive rootfs | Importée par le moteur de conteneurs |
| Serveurs physiques | `cachyos-installer` | Profils serveur (Nginx, Docker, Cockpit, etc.) |

Chaque image existe en quatre variantes : x86-64 générique, v3, v4 et znver4 (AMD Zen 4 et 5).

## Sécurité

> [!WARNING]
> Les images de VM et de conteneurs n’activent **aucun pare-feu**. Filtrez avant toute exposition sur Internet.

- Compte root verrouillé. Connexion SSH avec l’utilisateur `cachyos` et une clé.
- `sudo` ne demande **pas de mot de passe** : la clé SSH donne donc un accès administrateur complet. Protégez-la par une phrase de passe.
- Des modèles nftables et de durcissement SSH sont fournis dans `/usr/share/cachyos-server-settings/`. Ils ne sont pas appliqués d’office.
- Les profils serveur de l’installateur, eux, activent ufw (SSH et ports utiles au profil).
- Sans LTS, prévoyez des sauvegardes ou des instantanés avant chaque mise à jour en production.

## Déploiement sur Proxmox VE

Valeurs d’exemple à adapter : VM `9000`, bridge `vmbr0`, stockage `local-lvm`.

### 1. Envoyer la clé publique

Depuis votre poste :

```bash
scp ~/.ssh/id_ed25519.pub root@<ip-serveur-pve>:/root/fb-cle.pub
```

La suite s’exécute sur le nœud Proxmox, en root.

### 2. Vérifier le processeur

```bash
/lib64/ld-linux-x86-64.so.2 --help | grep supported
```

Si `x86-64-v3 (supported, searched)` apparaît, utilisez l’image v3. Sinon, prenez `cachyos-server-x86-64.qcow2` et adaptez les commandes suivantes.

### 3. Télécharger et vérifier l’image

```bash
cd /var/tmp
wget https://github.com/CachyOS/Server-Edition/releases/latest/download/cachyos-server-x86-64-v3.qcow2
wget https://github.com/CachyOS/Server-Edition/releases/latest/download/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
```

`sha256sum` contrôle l’intégrité, pas l’origine. Vérifiez aussi la signature avec la clé de publication indiquée dans le [dépôt officiel](https://github.com/CachyOS/Server-Edition) :

~~~bash
wget https://github.com/CachyOS/Server-Edition/releases/latest/download/SHA256SUMS.sig
gpg --keyserver keyserver.ubuntu.com --recv-keys F3B607488DB35A47
gpg --verify SHA256SUMS.sig SHA256SUMS
~~~

La sortie doit indiquer `Good signature`, avec une empreinte principale se terminant par `F3B6 0748 8DB3 5A47`. Sinon, n’utilisez pas l’image.

### 4. Créer la VM et importer le disque

```bash
qm create 9000 --name cachyos-server --memory 2048 --cores 2 --cpu host --machine q35 --bios ovmf
qm set 9000 --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci --agent enabled=1
qm set 9000 --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0
qm set 9000 --scsi0 local-lvm:0,import-from=/var/tmp/cachyos-server-x86-64-v3.qcow2
```

`--cpu host` expose l’AVX2, requis par la variante v3.

### 5. Configurer cloud-init et démarrer

```bash
qm set 9000 --ide2 local-lvm:cloudinit --boot order=scsi0 --serial0 socket --vga serial0
qm set 9000 --ciuser cachyos --ipconfig0 ip=dhcp --sshkeys /root/fb-cle.pub
qm disk resize 9000 scsi0 +20G
qm start 9000
```

La partition s’étend automatiquement au démarrage.

### 6. Se connecter

```bash
qm guest cmd 9000 network-get-interfaces | grep '"ip-address"'
```

Puis, depuis votre poste :

```bash
ssh -i ~/.ssh/id_ed25519 cachyos@<ip-vm-cachyos>
```

## Conteneurs

Pour LXC, l’archive s’importe avec `pct create`. Voir l’exemple de la [documentation officielle](https://github.com/CachyOS/Server-Edition#proxmox-ve-lxc-container).

## Sources

- Florian Burnel, [CachyOS Server Edition est disponible](https://www.it-connect.fr/cachyos-server-edition-images-proxmox-cloud/), IT-Connect, 28 décembre 2026 (CC BY-NC 4.0). Contenu reformulé et complété.
- [Releases de CachyOS/Server-Edition](https://github.com/CachyOS/Server-Edition/releases)
- [Bilan 2026 de CachyOS](https://cachyos.org/blog/2026-christmas-new-year/)
- [Article de Linuxiac](https://linuxiac.com/cachyos-quietly-releases-its-first-server-edition-images/) (dates des premières images)

## Licence

Texte diffusé sous [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.fr), comme la source.
