# Configurer BC + ShipPolars

## Sur Linux

### Sur la machine sur laquelle est exécuté BC  

Ajouter votre client ssh via la commande ssh-sopy-id : 

`ssh-copy-id uset@host`

Aller dans Settings Main --> Network, ajouter votre user, l'adresse ou s’exécute ShipPolars et le chemin ou doit être sauvegardé la polaire.

<img width="1197" height="255" alt="image" src="https://github.com/user-attachments/assets/647806d3-f0ed-4585-a3b9-d8838c5d04cc" />

### Sur la machine sur laquelle est exécuté ShipPolars

Vérifier que SSH server est lancé  

## Sur Windows

### Sur la machine sur laquelle est exécuté BC  

Installer Client OpenSSH : Système --> Fonctionnalités facultatives --> Afficher les fonctionnalités 

Ouvrir un PowerShell en administrateur : 

`ssh-keygen -t ed25519`

`New-Item -ItemType File -Force "C:\ProgramData\ssh\administrators_authorized_keys"`

Via un éditeur de texte, copier la clé publique ed25519.pub dans "C:\ProgramData\ssh\administrators_authorized_keys"

`icacls "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r`

`icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "Administrators:F"`

`icacls "C:\ProgramData\ssh\administrators_authorized_keys" /grant "SYSTEM:F"`

`Restart-Service sshd`

Aller dans Settings Main --> Network, ajouter votre user, l'adresse ou s’exécute ShipPolars et le chemin ou doit être sauvegardé la polaire.

<img width="1195" height="266" alt="image" src="https://github.com/user-attachments/assets/320cbc41-de37-4291-91eb-87851dfaa500" />

### Sur la machine sur laquelle est exécuté ShipPolars

Installer OpenSSH Server : Système --> Fonctionnalités facultatives --> Afficher les fonctionnalités 

Lancer `services.msc` et démarrer OpenSSH Server
