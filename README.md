# Mémo : Docker Sandboxes (sbx) + Ollama

## 1. Installer Docker sbx

### Linux (Ubuntu 24.04 ou plus, avec KVM)

```bash
curl -fsSL https://get.docker.com | sudo REPO_ONLY=1 sh
sudo apt install docker-sbx
sudo usermod -aG kvm $USER
newgrp kvm
sbx version
```

### Windows 11 (x86_64)

PowerShell **administrateur**, puis redémarrer :

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All
```

PowerShell normal :

```powershell
winget install -h Docker.sbx
```

Rouvrir le terminal, puis `sbx version`.

### Connexion à Docker (une seule fois)

```bash
sbx login
```

## 2. Installer Ollama

### Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Windows (PowerShell)

```powershell
irm https://ollama.com/install.ps1 | iex
```

### Télécharger les modèles

```bash
ollama pull qwen2.5-coder:7b
ollama pull ministral-3:8b
ollama list
```

## 3. Les sandboxes

Se placer d'abord dans le dossier du projet.
« Connexion » ouvre l'agent. Pour un simple shell : `sbx exec -it <nom> bash`.

### Claude Code

```bash
# Création
sbx create --name claude-dev claude .
# Connexion
sbx run --name claude-dev
# Login : taper dans Claude Code
/login
# (ou avec une clé API, sur l'hôte : sbx secret set anthropic)
# Suppression
sbx stop claude-dev
sbx rm claude-dev
```

### Mistral (Vibe)

```bash
# Login : clé API Mistral (https://console.mistral.ai/api-keys)
sbx secret set mistral
# Création
sbx create --name mistral-dev docker.io/sbx/vibe-kit:latest .
# Connexion
sbx run --name mistral-dev
# Suppression
sbx stop mistral-dev
sbx rm mistral-dev
```

### Codex

```bash
# Login : compte OpenAI (navigateur)
sbx secret set openai --oauth
# (ou avec une clé API : sbx secret set openai)
# Création
sbx create --name codex-dev codex .
# Connexion
sbx run --name codex-dev
# Suppression
sbx stop codex-dev
sbx rm codex-dev
```

### Ollama (Qwen2.5-Coder ou Ministral 3 8B, via OpenCode)

Ollama doit tourner sur la machine hôte, avec le modèle déjà téléchargé (voir section 2).
Aucun login n'est nécessaire pour un modèle local.
Fonction **expérimentale** de sbx, à activer une fois :

```bash
sbx settings set platform.allowExperimentalFeatures true
sbx settings set feature.model true
```

#### Qwen2.5-Coder

```bash
# Création + première connexion
sbx run --name qwen-dev --model qwen2.5-coder:7b --provider ollama opencode
# Reconnexion
sbx run --name qwen-dev
# Suppression
sbx stop qwen-dev
sbx rm qwen-dev
```

#### Ministral 3 8B

```bash
# Création + première connexion
sbx run --name ministral-dev --model ministral-3:8b --provider ollama opencode
# Reconnexion
sbx run --name ministral-dev
# Suppression
sbx stop ministral-dev
sbx rm ministral-dev
```

## 4. Policies réseau

Les exemples utilisent `claude-dev` : remplacer par le nom voulu.

### Initialiser (avant la première sandbox)

```bash
sbx policy init balanced    # recommandé : services de dev courants
# autres choix : allow-all (tout ouvert) | deny-all (tout bloqué)
```

### Autoriser / bloquer

```bash
# Toutes les sandboxes
sbx policy allow network api.anthropic.com
sbx policy allow network "*.npmjs.org,*.pypi.org"
sbx policy deny network ads.example.com

# Une seule sandbox
sbx policy allow network --sandbox claude-dev api.example.com
sbx policy deny network --sandbox claude-dev ads.example.com

# Blocage dès la création
sbx create --name claude-dev --deny-network ads.example.com claude .
```

Si une destination est à la fois autorisée et bloquée, le blocage l'emporte : il faut supprimer la règle de blocage (voir plus bas).

### Consulter / diagnostiquer

```bash
sbx policy ls                      # vue d'ensemble
sbx policy ls claude-dev           # règles d'une sandbox
sbx policy ls --wide               # détail (ID et ressources)
sbx policy check network --sandbox claude-dev api.example.com:443
sbx policy log claude-dev          # activité réseau
```

### Supprimer / réinitialiser

```bash
# Règle globale
sbx policy rm network --resource api.anthropic.com
# Règle d'une sandbox
sbx policy rm network --sandbox claude-dev --resource api.example.com
# Repartir de zéro (efface la configuration des policies)
sbx policy reset
```

## 5. Commandes utiles

```bash
sbx ls                # lister les sandboxes
sbx secret ls         # lister les secrets enregistrés
sbx rm --all --force  # TOUT supprimer, sans confirmation
```
