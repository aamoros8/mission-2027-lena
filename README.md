# Mission Chronomobile

Petit jeu d'évasion de 5 minutes, à ouvrir sur iPhone en scannant un QR code.
Léna résout 4 énigmes, choisit sa séance, un plan B et son copilote, puis envoie son choix à Adrien.

Tout le jeu tient dans `index.html` : pas de framework, pas de dépendance, pas d'image ni de police externe.
La seule requête réseau est l'envoi final.

## 1. Les réglages

Ouvre `index.html` et cherche `const CONFIG` (tout en haut du script, vers la fin du fichier).

| Réglage | À faire |
| --- | --- |
| `ACCUEIL` | Déjà rempli : ton message à Léna, une ligne par page (5 pages). Le bouton « Suite » passe à la page suivante. Garde des pages courtes : 130 caractères au plus. |
| `ENIGME1.question` | Déjà remplie : le quiz Disney. La 1re ligne est la phrase, chaque ligne suivante (après un `\n`) devient une ligne du tableau, sous la forme `Film : ce qu'il faut compter`. |
| `ENIGME1.code` | Déjà rempli : `"6243"`. Exactement 4 chiffres, **entre guillemets** (`"0412"`, pas `0412`). |
| `ENIGME1.indices` | Déjà remplis : 2 indices, le premier léger, le second presque la réponse. |
| `WEB3FORMS_KEY` | Déjà remplie. Le message part vers l'adresse liée à cette clé sur web3forms.com. |
| `PENALITE_SECONDES` | 20 par défaut : secondes ajoutées au chrono à chaque erreur. |
| `SESSIONS` | Les séances proposées, au format `"2027-09-25T15:00"`. Vérifie-les avant d'envoyer le jeu. |

Rien n'est obligatoire : tout est rempli. Relis surtout `ACCUEIL`, c'est ton message.

Le code `6243` vient du quiz de l'énigme 1 : 6 nains barbus (Simplet n'a pas de barbe), 2 crocodiles (Brutus et Néron), 4 Aristochats (Duchesse et ses 3 chatons), 3 enfants Russo (Alex, Justin, Max). Si tu changes la question, change le code et les 2 indices avec elle.

Les phrases d'ouverture des écrans 2 à 5 sont dans le HTML, dans le `<p class="question">` de chaque écran. La consigne de jeu, en bleu, est dans le `<span class="consigne-jeu">` qui suit.

Garde les apostrophes droites à l'intérieur des guillemets doubles : `"C'est parti"` fonctionne tel quel.

## 2. Tester en local

Dans le dossier du projet :

```
python3 -m http.server 8000
```

Puis ouvre <http://localhost:8000/> dans un navigateur.
Pour tester sur ton téléphone (même Wi-Fi) : `http://ADRESSE-IP-DE-TON-ORDI:8000/`.

### Outils de test

| Adresse | Effet |
| --- | --- |
| `?test=1` | Mode test : l'envoi est simulé (aucun appel réseau), un bouton « Passer l'énigme » apparaît, et le message qui serait envoyé s'affiche à la fin. Un bandeau jaune signale aussi un texte « À REMPLIR » ou un code mal formé dans `CONFIG`. Cette partie est rangée à part : elle ne touche pas à la vraie. |
| `?reset=1` | Efface la sauvegarde (y compris « déjà envoyé ») et recharge la page sans paramètre. |

Exemples : <http://localhost:8000/?test=1> et <http://localhost:8000/?reset=1>.

### Avant de donner le QR code à Léna

1. Joue une partie entière en `?test=1` pour relire tes textes.
2. Joue une vraie partie sur ton téléphone et envoie-la : tu dois recevoir le mail « Mission 2027 : Léna a choisi ! ». C'est le seul test qui vérifie la clé Web3Forms.
3. Sur ce même téléphone, ouvre l'adresse avec `?reset=1` pour effacer ta partie.

La sauvegarde est propre à chaque téléphone : tes essais n'apparaissent pas sur celui de Léna.

## 3. Mettre en ligne avec GitHub Pages

1. Pousse la branche `main` sur GitHub.
2. Sur la page du dépôt : **Settings**, puis **Pages**.
3. Dans « Build and deployment », **Source** : **Deploy from a branch**.
4. **Branch** : `main`, dossier `/ (root)`, puis **Save**.
5. Attends une à deux minutes.

Adresse finale, à mettre dans le QR code :

**<https://aamoros8.github.io/mission-2027-lena/>**

Le fichier `.nojekyll` (vide) demande à GitHub de servir les fichiers tels quels.
Le dossier `refs/` (planches de style) est listé dans `.gitignore` : il n'est pas publié.

## 4. Ce que fait le jeu

1. **Accueil** : ton message en 5 pages (« Suite »), puis « Lancer le décompte » : 3, 2, 1, et le chrono démarre. Une fois le message lu en entier, les parties suivantes rouvrent directement sur la dernière page.
2. **La portière** : le quiz Disney donne un code à 4 chiffres (6243).
3. **Le courant** : 5 objets numérotés, deux vont ensemble. Réponse : 37 (fusible 14 + boîtier à fusibles 23).
4. **La destination** : 4 chiffres colorés cachés dans le cockpit (2027) et un mois (SEP ou OCT). Chaque objet touché ouvre une fenêtre avec un indice détourné (textes dans `OBJETS`, sous `3. LA DESTINATION`).
5. **La séance et l'équipage** : une séance, un plan B, le prénom du copilote.
6. **Le décollage** : 3 niveaux, un appui dans la zone verte par niveau, affichés par les pastilles 1, 2, 3. Niveau 1 : seule la barre jaune bouge. Niveau 2 : la zone verte bouge aussi. Niveau 3 : tout va plus vite. Un raté renvoie au niveau 1 : il faut 3 réussites d'affilée. Les vitesses sont dans `NIVEAUX`, sous `5. LE DÉCOLLAGE`.
7. **La révélation** : l'affiche du spectacle en grand, qui arrive en tournoyant (intégrée dans `index.html`, aucune requête réseau), puis la carte de la séance juste en dessous, puis « Envoyer définitivement à Adrien ». Si l'envoi échoue, l'affiche disparaît pour que la capture d'écran montre tout le récapitulatif.

Règles communes :

- Le chrono compte le temps écoulé, sans limite, seulement quand la page est visible. Chaque erreur ajoute 20 secondes.
- « Indice » donne 2 indices par énigme, gratuits. Après 4 erreurs, le jeu propose « Voir la solution » : Léna ne peut pas rester bloquée.
- La partie est sauvegardée sur le téléphone à chaque action : si Léna ferme la page, elle reprend au même écran avec le même chrono.
- « Rejouer » n'envoie jamais rien. L'envoi ne part qu'après la confirmation « Tu es sûre ? C'est ton choix final. ».
- Après un envoi réussi, chaque visite ouvre le récapitulatif. Il n'y a plus de bouton d'envoi, seulement « Rejouer pour le plaisir ».
- Si l'envoi échoue 3 fois de suite, le récapitulatif reste affiché avec « Envoie une capture d'écran à Adrien » et un bouton pour réessayer.

Le son (petits bips) est coupé par défaut : le bouton haut-parleur l'active.

## 5. Le mail reçu

Objet : `Mission 2027 : Léna a choisi !`

```
Séance choisie : Sam 25 sept. · 15h (2027-09-25T15:00)
Plan B : Ven 1er oct. · 20h (2027-10-01T20:00)
Copilote : Prénom
Temps de mission : 06:42
Envoyé le : 25/12/2026 à 11h30
```
