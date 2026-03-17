# 💬 Discord DM Manager

Un bot Discord avec interface graphique pour gérer plusieurs conversations en DM simultanément — comme une vraie boîte de messagerie.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![discord.py](https://img.shields.io/badge/discord.py-2.0+-5865F2?style=flat-square&logo=discord)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-orange?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

---

## ✨ Fonctionnalités

- 📥 **Réception des DMs en temps réel** — chaque nouvelle conversation apparaît automatiquement dans le panneau gauche
- 💬 **Multi-chat** — gère plusieurs conversations en même temps, switch entre elles en un clic
- 🔍 **Recherche dans les messages** — surligne tous les résultats en jaune dans la conversation active
- 🖱️ **Clic droit** sur une conversation → Renommer ou Fermer
- ✏️ **Renommer** une conversation (surnom personnalisé)
- ✕ **Fermer** un chat — il disparaît de la liste, mais réapparaît automatiquement si la personne re-DM
- 🔔 **Notification visuelle** — le nom passe en orange quand un nouveau message arrive
- 🔑 **Token via fichier `token.txt`** — créé automatiquement au premier lancement

---

## 📋 Prérequis

- Python **3.10+**
- pip

---

## ⚙️ Installation

**1. Clone le repo**
```bash
git clone https://github.com/ton-user/discord-dm-manager.git
cd discord-dm-manager
```

**2. Installe les dépendances**
```bash
pip install discord.py
```

> `tkinter` est inclus nativement avec Python, aucune installation supplémentaire nécessaire.

---

## 🤖 Créer le bot Discord

1. Va sur [discord.com/developers/applications](https://discord.com/developers/applications)
2. Clique **New Application** → donne un nom
3. Va dans **Bot** (menu gauche) → clique **Add Bot**
4. Dans **Privileged Gateway Intents**, active :
   - ✅ `MESSAGE CONTENT INTENT`
5. Va dans **OAuth2 → URL Generator** :
   - Coche le scope `bot`
   - Génère le lien et invite le bot sur ton serveur
6. Retourne dans **Bot** → **Reset Token** → copie ton token

---

## 🚀 Lancement

```bash
python bot.py
```

Au **premier lancement**, un fichier `token.txt` est créé automatiquement avec une popup d'explication.  
Ouvre `token.txt`, colle ton token Discord dedans, puis relance.

```
token.txt
─────────
TON_TOKEN_DISCORD_ICI
```

---

## 🖥️ Utilisation

| Action | Comment |
|---|---|
| Voir un DM entrant | Le nom apparaît en **orange** dans la liste |
| Ouvrir une conversation | Clique sur le nom |
| Répondre | Tape dans la barre en bas → **Entrée** ou bouton **ENVOYER** |
| Rechercher | Tape dans la barre de recherche en haut du chat |
| Fermer un chat | Bouton **✕** ou clic droit → Fermer |
| Renommer un chat | Clic droit → Renommer |
| Rouvrir un chat fermé | La personne re-DM → réapparaît automatiquement |

---

## 📁 Structure du projet

```
discord-dm-manager/
├── bot.py        # Code principal (bot + interface)
├── token.txt     # Ton token Discord (créé automatiquement, NE PAS commit)
└── README.md
```

> ⚠️ **Ajoute `token.txt` dans ton `.gitignore`** pour ne pas exposer ton token publiquement.

---

## 🔒 .gitignore recommandé

```
token.txt
__pycache__/
*.pyc
```

---

## 📄 License

MIT — libre d'utilisation et de modification.
