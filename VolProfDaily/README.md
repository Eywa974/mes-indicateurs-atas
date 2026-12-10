# 📊 VolProf Daily (Indicateur pour ATAS)

> **VolProf Daily** est un indicateur personnalisé pour la plateforme de trading ATAS. Il dessine le profil de volume de chaque séance, permet de fusionner des jours, et trace les niveaux vierges VAH, POC et VAL.

Version actuelle : **1.2.10**. Dans les paramètres, groupe **Vierges**, le champ **Version** affiche `1.2.10_Classic` ou `1.2.10_AtasX`.

---

## ✨ Fonctionnalités principales

* **Profil journalier :** histogramme de volume par séance, avec POC, VAH et VAL. Le volume hors value area, la value area et le delta achat / vente ont chacun leur couleur.
* **RTH ou ETH :** le bouton **RTH / ETH** du HUD bascule la séance. En RTH, le profil peut s'étirer sur la journée ETH tout en ne comptant que le volume RTH.
* **Groupage :** paliers 1, 2, 4 et 8 ticks. Le zoom du graphique ne change pas le groupage. Clic gauche sur le nombre du HUD pour grouper, clic droit pour dégrouper.
* **Fusion :** clic pour réunir des jours collés (**Merged**) ou des jours séparés (**Gap composite**). Les dates s'affichent au-dessus du profil, une ligne par mois.
* **Niveaux vierges :** VAH V, POC V et VAL V des séances déjà closes, tant qu'un cours ultérieur ne les a pas touchés. La séance du jour, encore ouverte, ne les retire pas.
* **Veille prioritaire :** YVAH, YPOC et YVAL de la dernière séance close remplacent le niveau vierge du même type situé à moins de 8 ticks.
* **Lignes déplaçables :** une ligne vierge se glisse à la souris. Le prix déplacé est mémorisé. Le bouton **V** masque ou recalcule les lignes.
* **HUD :** Δ, groupage, RTH/ETH et V. La poignée à gauche déplace le bloc. Les quatre coins l'agrandissent en gardant les proportions.
* **Partage :** **VolProf Daily (esclave)** reprend les lignes vierges sur un autre graphique du même instrument, via le canal de partage.
* **Multi-compatibilité :** `VolProfDaily_Classic.dll` pour ATAS Classic, `VolProfDaily_AtasX.dll` pour ATAS X (Windows et macOS).

---

## 📸 Aperçu

<img width="1928" height="1056" alt="VPD" src="https://github.com/user-attachments/assets/7cbb51c8-b501-430b-b5af-537f4b5497e7" />

---

## 📥 Téléchargement

Cliquez sur le bouton ci-dessous pour accéder à la **dernière version disponible** (sélectionnez toujours la release située tout en haut de la page, puis téléchargez le fichier `.dll` dans la section **Assets**) :

👉 **[Télécharger la dernière version de VolProf Daily](https://github.com/Eywa974/mes-indicateurs-atas/releases?q=VolProfDaily)**

Deux fichiers, un par plateforme. Chacun contient l'indicateur et son esclave.

| Plateforme | Fichier |
| :--- | :--- |
| ATAS Classic | `VolProfDaily_Classic.dll` |
| ATAS X (Windows et macOS) | `VolProfDaily_AtasX.dll` |

---

## 🛠️ Installation & Mise à jour

### 1. Première installation
1. Téléchargez le fichier qui correspond à votre version d'ATAS.
2. Fermez complètement la plateforme **ATAS**.
3. Copiez le fichier `.dll` dans le dossier des indicateurs personnalisés :
   * **ATAS Classic :** `Documents\ATAS\Indicators` (ou `%AppData%\ATAS\Indicators`)
   * **ATAS X :** `Documents\ATAS X\Indicators` (ou `%AppData%\ATAS X\Indicators`)
4. S'il reste un ancien `VolProfDaily.dll` sans suffixe dans ce dossier, retirez-le. ATAS charge chaque DLL du dossier, et les deux copies s'afficheraient ensemble.
5. Relancez **ATAS**, ouvrez un graphique, faites un clic droit ➡️ **Indicators** et recherchez **VolProf Daily**. Le champ **Version** doit afficher `1.2.10_Classic` ou `1.2.10_AtasX`.

### 2. Mettre à jour l'indicateur
1. Fermez **ATAS**.
2. Téléchargez la nouvelle `VolProfDaily_Classic.dll` ou `VolProfDaily_AtasX.dll`.
3. Collez-la dans le même dossier `Indicators` et acceptez de **remplacer le fichier existant**.
4. Relancez **ATAS**. Les fusions, les prix de lignes déplacés et les réglages du graphique sont conservés.

L'esclave se trouve dans la même catégorie, sous le nom **VolProf Daily (esclave)**.

---

## ⚙️ Paramètres principaux

| Paramètre | Description |
| :--- | :--- |
| **Version** | Lecture seule. `1.2.9_Classic` ou `1.2.9_AtasX`, selon la DLL chargée. |
| **Group ticks** | Hauteur d'une ligne de prix, en ticks. Paliers 1, 2, 4, 8. Le zoom du graphique ne le change pas. |
| **ETH profiles** | On : séance ETH (18:00–17:00, heure de New York). Off : RTH seulement. Le bouton du HUD fait la même chose. |
| **Stretch across ETH day** | En RTH seulement : le volume reste celui du RTH, la largeur du profil suit la journée ETH. |
| **Value area %** | Part du volume retenue autour du POC. |
| **Show deltas** | Barres de delta achat / vente à côté du volume. Le bouton **Δ** du HUD fait la même chose. |
| **Show merge labels** | Au-dessus d'une fusion : **Merged** ou **Gap composite**, puis les dates, une ligne par mois. Coupé par défaut. |
| **Cuts** | État des fusions, mémorisé. Vide : un profil par séance. |
| **Max jours vierges** | Nombre de séances passées examinées hors écran. Tout profil visible garde ses vierges. |
| **Masquer toutes les lignes** | Masque VAH V, POC V, VAL V, YVAH, YPOC et YVAL. Le bouton **V** les replace. |
| **VAH V, POC V, VAL V, YVAH, YPOC, YVAL** | Affichage, couleur, style, épaisseur, police et emplacement du libellé de chaque famille de lignes. |
| **Canal de partage** | Même valeur sur le maître et sur **VolProf Daily (esclave)** pour reprendre les lignes sur un autre graphique. |
| **Δ button X / Y** | Marge du HUD depuis la droite et le haut. La poignée les met à jour. |
| **Échelle** | Taille du HUD, de 0,5 à 3, proportions conservées. Les quatre coins la règlent. |

---

## ⚠️ Avertissement (Disclaimer)

*Cet outil est fourni à titre purement informatif et éducatif. Le trading sur les marchés financiers comporte des risques élevés de perte en capital. L'auteur ne saurait être tenu responsable des décisions d'investissement ou des pertes financières liées à l'utilisation de cet indicateur.*

