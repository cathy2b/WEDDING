# La Gazette du Mariage, Cathy & Baptiste

Espace privé de préparation du mariage, pour la famille et les témoins.
Le site est hébergé sur GitHub Pages. Les données (tâches, invités, budget, notes, photos) sont dans Firebase, accessibles seulement aux adresses autorisées.

## Fichiers

- `index.html` : le site.
- `firebase-config.js` : la configuration Firebase, à remplir une fois.
- `firestore.rules` : les règles d'accès, avec la liste des adresses autorisées.
- `data-depart.json` : les données déjà préparées, importées à la première connexion.
- `img/` : les visuels créés pour le site (tables, clés, fleurs, bouquets, chats, aquarelles de Talasani et de Bastia, cadran solaire, volets, fenêtre).
- `book.bin` : le book en PDF, chiffré. Il s'ouvre dans l'onglet Réunions avec un code entré une seule fois et gardé dans la base privée.
- `tenues.bin` : le book des tenues de la famille en PDF, chiffré lui aussi, avec son propre code.
- `carnet.bin` : un carnet privé, chiffré. Son code se demande sur chaque appareil et n'est jamais gardé dans la base partagée.
- `pdfjs/` : le lecteur de PDF (Mozilla, licence Apache 2.0).

## Mettre en place Firebase (une seule fois, environ 10 minutes)

1. Allez sur https://console.firebase.google.com et cliquez sur **Créer un projet** (par exemple « mariage-cathy-baptiste »). Google Analytics n'est pas utile.
2. **Authentication** › Commencer › onglet **Sign-in method** › activez **Google** et **Adresse e-mail/Mot de passe** (pour les personnes sans compte Google).
3. Toujours dans Authentication › onglet **Paramètres** › **Domaines autorisés** › ajoutez `VOTRE-NOM.github.io`.
4. **Firestore Database** › Créer une base de données › emplacement **eur3 (Europe)** › mode production.
5. Firestore › onglet **Règles** : collez le contenu de `firestore.rules`, remplacez les adresses d'exemple par les vraies (en minuscules), puis **Publier**.
6. **Paramètres du projet** (roue dentée) › **Vos applications** › icône Web `</>` › donnez un nom › copiez l'objet `firebaseConfig` et recopiez ses valeurs dans `firebase-config.js`.

Le site utilise l'offre gratuite de Firebase (Spark) : pas de carte bancaire. Les photos sont réduites puis enregistrées dans Firestore.

## Ajouter une personne plus tard

Firestore › Règles › ajoutez son adresse dans la liste › Publier.

## Première ouverture

Connectez-vous avec Google, puis choisissez **Importer les données préparées**. Le rétroplanning, le budget, les lieux, les comparatifs et les idées du thème apparaissent alors.
