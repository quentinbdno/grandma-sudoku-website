# Sudoku et mots croisés sur Android

Site statique en français de [Mamie Sudoku](https://play.google.com/store/apps/details?id=com.datatemplar.sudokuapp) (`com.datatemplar.sudokuapp`) et de l’application Les Mots de Mamie (`com.datatemplar.aidemamie`).

- [Accueil](https://quentinbdno.github.io/grandma-sudoku-website/)
- [Politique de confidentialité commune](https://quentinbdno.github.io/grandma-sudoku-website/privacy.html)

## Structure

- `index.html` présente les deux applications, les paramètres du sudoku et les captures de l’aide aux mots croisés.
- `privacy.html` contient le sommaire et les 14 rubriques de confidentialité. Garder ce fichier à la racine pour préserver l’adresse enregistrée dans Google Play.
- `css/style.css` regroupe les styles et les règles d’affichage pour les différentes tailles d’écran.
- `img/` contient les illustrations locales. Les 14 PNG de `img/mots-croises/` proviennent du dossier français de la fiche Google Play. Les trois séries de captures correspondent au téléphone et aux tablettes de 7 et 10 pouces.

Aucune compilation, police externe, bibliothèque JavaScript, publicité ou mesure d’audience. Les visiteurs peuvent consulter les pages sans compte. GitHub Pages [journalise les adresses IP pour la sécurité](https://docs.github.com/fr/pages/getting-started-with-github-pages/what-is-github-pages).

## Aperçu et vérifications

Ouvrir `index.html` dans un navigateur. Pour reproduire le chemin de GitHub Pages, lancer depuis le dossier parent du dépôt la commande suivante si Python est installé.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Ouvrir ensuite <http://127.0.0.1:8000/grandma-sudoku-website/>. Le serveur local n’est utile que pour les tests. Préserver les liens relatifs au dossier du site.

1. Tester les deux pages au clavier, sur écran étroit, sur tablette et sur ordinateur. Contrôler le zoom, le contraste, les images agrandies et le lien d’évitement.
2. Conserver les liens historiques de l’accueil vers `#description`, `#fonctionnalites`, `#parametres` et `#engagement`. Vérifier les liens du sommaire et les accès directs à `privacy.html#mamie-sudoku`, `#mots-croises`, `#intelligence-artificielle` et `#contact`.
3. Limiter les ajouts au site et aux visuels publics. Ne pas publier de fichiers de configuration Android, de clés, de mots de passe, de modèles ou de paquets Android.

## Avant diffusion

- Comparer le nom affiché et les captures « Les Mots de Mamie » avec la version distribuée. Les captures montrent la version d’essai. La [politique de confidentialité des mots croisés](https://quentinbdno.github.io/grandma-sudoku-website/privacy.html#mots-croises) décrit la version légère avec dictionnaire intégré et modèles facultatifs téléchargés depuis Hugging Face.
- Ajouter le lien Google Play des mots croisés une fois la fiche publique et vérifiée.
- Vérifier le contact de confidentialité, les pratiques de conservation des courriels et les paramètres de sauvegarde Android de Mamie Sudoku à chaque changement.
- Vérifier dans chacune des applications et dans chaque fiche Play Console la présence de la politique ou de son lien intégral. Renseigner séparément les deux formulaires « Sécurité des données » en tenant compte des versions distribuées et de leurs bibliothèques.
- Après publication sur GitHub Pages, vérifier la politique en navigation privée, sans authentification ni restriction géographique. Mettre à jour la date de révision lorsque le texte change.

Références consultées le 30 décembre 2026 · [Données utilisateur](https://support.google.com/googleplay/android-developer/answer/10144311?hl=fr) · [Sécurité des données](https://support.google.com/googleplay/android-developer/answer/10787469?hl=fr) · [Hugging Face](https://huggingface.co/privacy) · [Sauvegarde Android](https://developer.android.com/identity/data/autobackup?hl=fr).
