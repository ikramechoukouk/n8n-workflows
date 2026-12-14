# Smart Job Hunter

Workflow [n8n](https://n8n.io) qui récupère chaque matin les offres d'emploi à distance publiées sur [Remotive](https://remotive.com), garde celles qui concernent le développement logiciel, les enregistre dans un Google Sheet et envoie un email via Gmail.

![Aperçu du workflow](screenshot.png)

## Fonctionnement

1. **Schedule Trigger** : lance le workflow tous les jours à 8 h.
2. **HTTP Request** : récupère les offres depuis l'API publique de Remotive.
3. **Code in JavaScript** : filtre les offres dont le titre contient un des mots-clés (`java`, `backend`, `full stack`, `spring`, `quarkus`, `developer`...).
4. **Append row in sheet** : ajoute les offres retenues dans un Google Sheet.
5. **Code in JavaScript1** : regroupe toutes les offres dans un seul résumé.
6. **Send a message** : envoie l'email récapitulatif via Gmail.

## Installation

1. Dans n8n, importez le fichier `Smart Job Hunter.json`.
2. Créez un Google Sheet avec les colonnes `title`, `company`, `url`, `date`, `location` et `category`.
3. Dans **Append row in sheet**, connectez votre compte Google Sheets et remplacez `YOUR_GOOGLE_SHEET_ID` par l'identifiant de votre feuille.
4. Dans **Send a message**, connectez votre compte Gmail et remplacez `your-email@example.com` par votre adresse.
5. Testez le workflow, puis activez-le.

## Personnalisation

- **Mots-clés** : modifiez la liste `keywords` dans **Code in JavaScript**.
- **Horaire** : modifiez l'heure dans **Schedule Trigger**.
