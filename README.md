# 🎮 Valorant RR Tracker Bot

Bot Discord qui détecte automatiquement chaque partie jouée et affiche les RR restants avant Ascendant.

---

## 📁 Fichiers du projet

```
valorant-bot/
├── bot.py            # Code principal du bot
├── requirements.txt  # Dépendances Python
├── railway.toml      # Config Railway
└── README.md
```

---

## 🚀 Déploiement sur Railway (étape par étape)

### 1. Créer le bot Discord

1. Va sur https://discord.com/developers/applications
2. Clique **"New Application"** → donne un nom (ex: `Valorant Tracker`)
3. Va dans **"Bot"** → clique **"Add Bot"**
4. Copie le **Token** (tu en auras besoin plus tard)
5. Dans **"OAuth2" → "URL Generator"** :
   - Coche `bot`
   - Coche les permissions : `Send Messages`, `Embed Links`, `View Channels`
6. Copie l'URL générée, ouvre-la dans ton navigateur, et ajoute le bot à ton serveur

### 2. Activer le mode développeur Discord (pour l'ID du salon)

1. Paramètres Discord → Avancés → **Mode développeur** ON
2. Clic droit sur le salon → **"Copier l'identifiant"**

### 3. Mettre le projet sur GitHub

1. Crée un repo GitHub (public ou privé)
2. Upload les 3 fichiers : `bot.py`, `requirements.txt`, `railway.toml`

### 4. Déployer sur Railway

1. Va sur https://railway.app et connecte-toi avec GitHub
2. Clique **"New Project"** → **"Deploy from GitHub repo"**
3. Sélectionne ton repo
4. Va dans **"Variables"** et ajoute :
   ```
   DISCORD_TOKEN = ton_token_ici
   ```
5. Railway détecte automatiquement `railway.toml` et lance le bot ✅

---

## ⚙️ Configuration

Dans `bot.py`, tu peux modifier :

| Variable | Valeur par défaut | Description |
|---|---|---|
| `RIOT_NAME` | `zawn` | Ton pseudo Riot |
| `RIOT_TAG` | `7627` | Ton tag Riot |
| `CHANNEL_ID` | `1310677185169850452` | ID du salon Discord |
| `CHECK_INTERVAL` | `60` | Vérification toutes les 60s |

---

## 📊 Exemple de message envoyé

```
💎 zawn#7627 — Mise à jour du rang

🎯 Rang actuel       📊 Dernière partie
Diamond 2 — 85 RR    ✅ Victoire (+22 RR)

🏆 Avant Ascendant
315 RR restants
🟩🟩🟩⬛⬛⬛⬛⬛⬛⬛ 30%
```

---

## ❓ FAQ

**Le bot ne détecte pas mes parties ?**
→ L'API vérifie toutes les 60 secondes. Les parties apparaissent généralement 2-5 min après la fin.

**Erreur 429 (rate limit) ?**
→ Augmente `CHECK_INTERVAL` à `120` dans `bot.py`.

**Je suis déjà Ascendant ou plus ?**
→ Le bot affichera "Tu es déjà Ascendant ou plus ! GG 🎉" à la place.
