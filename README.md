Ce fichier README a été généré le 2026-12-29 par MENCARELLI Matthis.

Dernière mise à jour le : 2026-12-29.

# INFORMATIONS GÉNÉRALES

## Titre du jeu de données : L'olivier chez Pline l'Ancien, livre XV : annotation des lieux et des dates

## DOI : Non applicable

## Adresse de contact : matthis.mencarelli@univ-lyon2.fr

# INFORMATIONS MÉTHODOLOGIQUES

## Conditions environnementales / expérimentales :

Non applicable.

## Description des sources et méthodes utilisées pour collecter et générer les données :

Deux premiers paragraphes du Livre XV de l'Histoire naturelle de Pline l'Ancien, traduction française (É. Littré, Paris, Dubochet, 1848-1850), copié depuis https://remacle.org/bloodwolf/erudits/plineancien/livre15.htm le 28 décembre 2026. Annotations générées par Mistral (chat.mistral.ai).
Virgile, Géorgiques, livre II, v. 89-108 Traduction : J. Delille dans Michaud 1819 (p. 109-147) copié depuis https://fr.wikisource.org/wiki/G%C3%A9orgiques_(trad._Delille)_-_II le 29 décembre 2026. Annotations générées par Mistral (chat.mistral.ai).

## Méthodes de traitement des données :

Balisage inspiré de la TEI : placeName (lieux) et date (dates) pour Pline ; placeName et rs type="vigne-ou-vin" pour Virgile. Les demandes sont conservées dans le dossier prompts et les réponses sont gardées sans correction.

## Vérifications d'assurance-qualité faites sur les données :

Relecture et comparaison avec les textes de départ. Limites connues :
- Pline, deuxième essai : la datation par les consuls Appius Claudius et L. Junius n'est pas balisée.
- Virgile, premier essai : « vigne » et « jus » ne sont pas balisés, alors que Mistral dit avoir balisé « jus ».

## Autres informations contextuelles :

TD M2 Antiquités numériques 2026-27, Université Lyon 2. Claude.ia pour certaines explications de base sur le logiciel afin de bien me remémorer comment il fonctionnais. 

# APERÇU DES DONNÉES ET FICHIERS

## Convention de nommage des fichiers :

type-plineXV pour le premier essai, puis -02 pour le deuxième.

## Arborescence des fichiers :

```
data/Pline-LivreXV.md
data/resultat-plineXV.md
data/resultat-plineXV-02.md
data/virgile-georgiques2-texte.md
data/resultat-virgile.md
prompts/prompt-PlineXV.md
prompts/prompt-plineXV-02.md
prompts/prompt-virgile.md
Journal
README.md
```

# INFORMATIONS SPÉCIFIQUES AUX DONNÉES

## Pline-LivreXV.md
Texte de départ, sans annotation.

## resultat-plineXV.md et resultat-plineXV-02.md
Texte annoté suivi des remarques de Mistral.

| Balise | Désigne |
|---|---|
| placeName | un lieu nommé |
| date | une date ou une datation (Pline) |
| rs type="vigne-ou-vin" | une vigne, un raisin ou un vin (Virgile) |
