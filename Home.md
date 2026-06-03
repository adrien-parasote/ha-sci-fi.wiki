# 🛸 HA SCI-FI : La Collection de Cartes 🛸

Bienvenue sur la documentation officielle du projet **HA SCI-FI**.

Il ne s'agit pas d'un tableau de bord monolithique, mais d'une **collection de cartes Lovelace personnalisées et indépendantes** pour construire votre propre interface au look "sci-fi" minimaliste dans Home Assistant. L'objectif : créer un point d'entrée unique sur smartphone pour contrôler toute la maison.

Vous êtes libre de piocher uniquement la carte Météo, la carte Bridge ou la carte Hexa-Tiles selon vos besoins, et de les assembler comme bon vous semble !

<img src="https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/main/screenshot/bridge_1.jpeg" width="300"> <img src="https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/main/screenshot/hexa.jpeg" width="300">

---

## 🛠️ Installation

### Avec HACS (Recommandé)

1. Installez [HACS](https://hacs.xyz) si vous ne l'avez pas déjà.
2. Ouvrez HACS dans Home Assistant.
3. Cliquez sur le menu à 3 points → **Dépôts personnalisés (Custom repositories)**.
4. Ajoutez `https://github.com/adrien-parasote/ha-sci-fi`, choisissez la catégorie **Dashboard** (ou Lovelace), et cliquez sur **Ajouter**.
5. Cherchez `ha-sci-fi` dans les dépôts disponibles et cliquez sur **Télécharger**.
6. Cliquez sur **Recharger** si Home Assistant vous le demande.

### Sans HACS (Manuel)

1. Téléchargez la dernière version compilée : [dist/sci-fi.min.js](https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/refs/heads/main/dist/sci-fi.min.js)
2. Copiez le fichier dans le dossier de votre Home Assistant : `<config>/www/ha-sci-fi/`
3. Dans votre tableau de bord HA : icône en haut à droite → **Modifier le tableau de bord** → **Gérer les ressources**
4. **Ajouter une ressource** → `/local/ha-sci-fi/sci-fi.min.js?v=1.0` → Type : **Module JavaScript**
5. Rechargez la page web.
6. Après chaque mise à jour future, pensez à incrémenter le numéro `?v=` pour vider le cache du navigateur.

---

## 📖 Utilisation des cartes

Consultez le menu de droite pour voir la documentation détaillée de chaque carte disponible dans la collection (Bridge, Météo, Lumières, Prises, etc.).