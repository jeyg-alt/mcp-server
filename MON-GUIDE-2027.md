# 🚀 MON GUIDE COMPLET : CLAUDE CODE + WEALTHSIMPLE (2027)

## PARTIE 1 : QUOI ACHETER LE JOUR DE LA SORTIE (PAS AVANT)
1. **Claude Pro** (~28 $ CAD/mois sur claude.ai) -> Pour avoir accès à Claude Code.
2. **Clé gratuite Financial Datasets** (sur financialdatasets.ai) -> Pour les prix en direct.
3. **Clé gratuite Brave Search** (sur https://brave.com) -> Pour lire les actualités en direct.

---

## PARTIE 2 : LES 3 COMMANDES POUR LANCER LE ROBOT SUR MON ORDI
Ouvrir le terminal de l'ordinateur et taper ces 3 lignes l'une après l'autre :

1. `git clone https://github.com`
2. `cd mcp-server`
3. `npm install -g @anthropic-ai/claude-code && claude`

*(Une fois dans Claude, lui dire : "Installe les outils de données et connecte mon compte Wealthsimple selon mes règles.")*

---

## PARTIE 3 : MES RÈGLES DE SÉCURITÉ (LE CERVEAU DU BOT)
- **Jamais d'achat automatique :** Toujours me demander confirmation avant d'envoyer un ordre sur Wealthsimple.
- **Risque maximum de 1 % :** Calculer le nombre d'actions pour que si le trade échoue, je ne perde jamais plus de 1 % de mon argent total.
- **Toujours 3 prix précis :** Prix d'entrée (ordre limite), Stop-Loss (protection), et Take-Profit (gain visé).
- **Vérifier les nouvelles :** Ne jamais acheter si l'entreprise annonce ses résultats financiers aujourd'hui.
- **Frais Canada / Québec :** Privilégier les actions canadiennes (en $ CAD) pour éviter les frais de change de 1,5 % à l'achat et 1,5 % à la vente. Utiliser un compte Non-Enregistré (pas le CELI) pour le trading fréquent.
- **Pause obligatoire :** Si 2 trades sont perdants dans la même journée, arrêter de trader pendant 24 heures.

---

## PARTIE 4 : MES 2 PHRASES MAGIQUES À DIRE À CLAUDE CHAQUE JOUR

**Le matin à 9 h 00 (avant l'ouverture de la bourse) :**
> *"Lis les nouvelles financières des dernières 24 heures au Canada et aux États-Unis. Trouve-moi 3 actions solides qui ont une bonne nouvelle aujourd'hui, sans annonce de résultats financiers prévue. Explique-moi pourquoi."*

**Avant d'acheter une action :**
> *"Analyse l'action [NOM DE L'ACTION]. Vérifie les nouvelles, calcule combien d'actions je peux acheter avec un capital de [MONTANT $] en risquant maximum 1 %, et donne-moi le prix d'entrée, le Stop-Loss et le Take-Profit."*

---

## PARTIE 5 : MON JOURNAL DE BORD (POUR QUE CLAUDE APPRENNE)
*(Claude remplira ce tableau après chaque trade pour corriger ses erreurs)*

| Date | Action | Prix Achat | Prix Vente | Gain ou Perte ($) | Ce que Claude a appris |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Exemple | VFV.TO | 145.00 $ | 148.00 $ | +30.00 $ | Bon rebond après une bonne nouvelle |
