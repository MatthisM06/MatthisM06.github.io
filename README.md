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

Passage du début du livre XV de l'Histoire naturelle de Pline l'Ancien, traduction française (É. Littré, Paris, Dubochet, 1848-1850), copié depuis https://remacle.org/bloodwolf/erudits/plineancien/livre15.htm le 28 décembre 2026. Annotations générées par Mistral (chat.mistral.ai).

## Méthodes de traitement des données :

Balisage des lieux (placeName) et des dates (date), inspiré de la TEI, avec deux demandes successives conservées dans le dossier prompts. Les réponses de Mistral sont gardées sans correction.

## Vérifications d'assurance-qualité faites sur les données :

Relecture et comparaison des réponses avec le texte de départ. Limite connue du deuxième résultat : la datation par les consuls Appius Claudius et L. Junius n'est pas balisée.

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
prompts/prompt-PlineXV.md
prompts/prompt-plineXV-02.md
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
| date | une date ou une datation |
