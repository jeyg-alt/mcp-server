# 🚀 KIT COMPLET DE TRADING IA — CLAUDE CODE + WEALTHSIMPLE (2027)

Ce guide contient tout le nécessaire pour lancer le système dès l'ouverture officielle du connecteur Wealthsimple pour Claude.

---

## 1. CHECKLIST DES ABONNEMENTS (À activer UNIQUEMENT le jour du lancement)
- [ ] **Claude Pro** (~20 $ US / mois) — Pour utiliser Claude Code en terminal et les connecteurs MCP.
- [ ] **Wealthsimple** (Compte actif + accès connecté à Claude / Penny).
- [ ] **Financial Datasets API** (Clé gratuite sur financialdatasets.ai) — Pour les prix en direct et bilans.
- [ ] **Brave Search API** (Clé gratuite sur https://brave.com — 2 000 requêtes/mois gratuites) — Pour lire l'actualité mondiale en temps réel.

---

## 2. INSTALLATION SUR VOTRE ORDINATEUR (Lancement en 3 commandes)
Ouvrez votre terminal (Mac/Windows) et exécutez ces 3 étapes :

### Étape A : Télécharger votre dépôt GitHub
```bash
git clone https://github.com mon-trading-ia
cd mon-trading-ia
```

### Étape B : Installer Claude Code et les dépendances
```bash
npm install -g @anthropic-ai/claude-code
```

### Étape C : Lancer Claude Code
```bash
claude
```
*(Connectez-vous avec votre compte Claude Pro lorsque demandé).*

---

## 3. BRANCHEMENT DES OUTILS (À copier-coller DANS Claude Code)
Une fois dans votre terminal Claude Code, copiez-collez ce message exact pour que Claude configure lui-même tous ses outils (données + actualités + Wealthsimple) :

> **Prompt d'installation automatique :**
> *"Configure mes serveurs MCP dans ce projet :*
> *1. Installe et configure ce dépôt local (Financial Datasets MCP) avec ma clé API.*
> *2. Ajoute le serveur MCP officiel Brave Search (`@modelcontextprotocol/server-brave-search`) pour lire l'actualité boursière en direct.*
> *3. Aide-moi à connecter le serveur MCP officiel Wealthsimple dès que je te donne son URL ou mon jeton d'accès.*
> *4. Vérifie ensuite avec `/mcp` que tous les outils sont actifs et prêts."*

---

## 4. VOS 3 COMMANDES QUOTIDIENNES PRÊTES À L'EMPLOI

### ☀️ Routine 1 : Le Scan du Matin (Avant l'ouverture à 9 h 30)
> *"Applique mes règles de CLAUDE.md. Scanne l'actualité financière des dernières 24 heures sur le marché canadien (TSX) et américain (S&P 500). Identifie 3 titres avec un catalyseur fort (bonne nouvelle, contrat, secteur en hausse) qui n'ont PAS d'annonce de résultats aujourd'hui. Présente-moi un tableau comparatif."*

### 🎯 Routine 2 : Analyse Complète d'une Action (Avant d'acheter)
> *"Analyse [SYMBOLE, ex: VFV.TO ou NVDA] selon mes règles CLAUDE.md :*
> *1. Résume les dernières nouvelles et le sentiment du marché.*
> *2. Vérifie s'il y a un risque macroéconomique ou de résultats financiers cette semaine.*
> *3. Calcule ma taille de position exacte pour un capital de [MONTANT, ex: 2000 $ CAD] avec un risque max de 1 %.*
> *4. Donne-moi le prix d'entrée limite, le Stop-Loss et le Take-Profit (ratio min 2:1)."*

### 🛡️ Routine 3 : Audit de Portefeuille & Prise de Profits
> *"Regarde mes positions actuelles sur Wealthsimple. Y a-t-il une mauvaise nouvelle récente sur l'une d'elles ? Propose-moi des ajustements de Stop-Loss pour sécuriser mes gains sans déclencher d'ordres sans mon accord."*

---

## 5. RÈGLES DE SURVIE (NE JAMAIS MODIFIER)
1. **Jamais d'ordre automatique aveugle :** Toujours vérifier le résumé de Claude et valider manuellement dans Wealthsimple.
2. **Jamais de Day Trading dans le CELI :** Utiliser un compte Non-Enregistré (au comptant) pour les trades fréquents afin de respecter les règles de l'ARC au Canada.
3. **Attention au taux de change :** Sur Wealthsimple (sans compte USD à 10 $/mois), chaque achat/vente en USD coûte 1,5 % à l'aller et 1,5 % au retour (3 % total). Privilégier les titres en **CAD** pour les petits mouvements rapides.
