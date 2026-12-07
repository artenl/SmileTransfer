# SmileTransfer

Transfert de fichiers d'un écran vers une webcam, par **QR codes animés**, **sans aucun réseau**.

Une page HTML autonome, une seule dépendance à des CDN publics, zéro backend. Pensée pour les
cas où deux machines ne peuvent pas se parler directement : poste isolé, air gap, VPN qui coupe
le réseau local, clé USB interdite. Le fichier traverse l'espace sous forme de lumière, d'un
écran vers une caméra.

## Utilisation

Ouvre `index.html` dans un navigateur récent.

- **Onglet « Envoyer »** — choisis un fichier, règle les paramètres, *Démarrer l'émission*.
  La page affiche une boucle de QR codes qui défilent. Bouton *Plein écran* pour un code bien lisible.
  Cet onglet marche partout, y compris en `file://`.
- **Onglet « Recevoir »** — *Activer la caméra*, puis mets-la face à l'écran émetteur. La grille
  se remplit au fur et à mesure ; dès que tout est reçu, l'intégrité est vérifiée (CRC32) et le
  téléchargement se déclenche.

### La caméra exige un contexte sécurisé

Un navigateur ne donne accès à la webcam qu'en **HTTPS** ou sur **localhost**. Un simple
double-clic en `file://` bloque donc l'onglet « Recevoir ». Deux solutions :

```bash
# Depuis le dossier de la page :
python3 -m http.server 8000
# puis ouvre http://localhost:8000/
```

ou bien héberge la page en HTTPS (voir GitHub Pages ci-dessous), ce qui règle le problème
définitivement.

## Paramètres

| Réglage | Effet |
|---|---|
| Taille des paquets | Plus petit = QR moins denses, plus faciles à lire, mais plus de frames |
| Vitesse | Images par seconde de la boucle |
| Correction d'erreur | L / M / Q / H — monter vers H si l'éclairage ou l'angle sont mauvais |

Si la lecture accroche : baisse la taille des paquets ou la vitesse, monte la correction d'erreur,
et éloigne un peu la caméra (souvent plus net à 30–40 cm qu'collée à l'écran).

## Protocole

Chaque QR code porte une ligne de texte ASCII, séparée par des `|`. Deux types de trames :

```
En-tête :  QRX1H | <sid> | <nbPaquets> | <tailleTotale> | <crc32hex> | <nomFichierBase64>
Données :  QRX1D | <sid> | <index>     | <donnéesBase64>
```

- `sid` — identifiant de session (4 caractères), pour ne pas mélanger deux transferts.
- L'émetteur **boucle** en continu sur l'ensemble des trames et réinjecte l'en-tête
  régulièrement, donc le récepteur rattrape les paquets manqués aux tours suivants.
- Le récepteur reconstitue le fichier dès qu'il a tous les index, puis vérifie le CRC32.

## Débit et limites

C'est de l'optique à basse densité : compte quelques Ko à quelques dizaines de Ko utilement
(texte, config, un skill zippé). Pour des gros fichiers, un transfert réseau classique reste des
ordres de grandeur plus rapide — SmileTransfer n'a d'intérêt que quand aucun canal numérique
n'existe entre les deux machines.

## Dépendances

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) — génération des QR
- [jsQR](https://github.com/cozmo/jsQR) — lecture des QR depuis le flux webcam

Chargées depuis jsDelivr. Pour un usage hors ligne total, télécharge ces deux fichiers à côté
de `index.html` et adapte les deux balises `<script>`.
