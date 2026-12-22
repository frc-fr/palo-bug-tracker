---
type: Project Rules
title: Règles de palo-bug-tracker
description: Règles communes aux bug trackers et particularités de PAN-OS.
resource: https://github.com/frc-fr/palo-bug-tracker
tags: [rules, pan-os, palo-alto-networks, bug-tracker]
timestamp: 2026-12-22T18:00:00+01:00
product: PAN-OS
site: https://frc-fr.github.io/palo-bug-tracker/
---

# Critères communs

Section identique dans forti-, juni-, palo-, cisco- et f5-bug-tracker. Toute modification se reporte dans les cinq.

## Architecture

- Site statique : pas de serveur, pas de base de données.
- Python côté collecte, JavaScript sans framework côté navigateur.
- Paquet Python `<fournisseur>bugs`, une commande par étape :
  - `collect` : met à jour l'état des sources et télécharge ce qui a changé.
  - `extract` : lit les documents en cache et écrit le rapport de traitement ; n'échoue que sous le seuil de publication.
  - `build` : croise les données et génère `dist/`.
  - `check` : échoue tout de suite si le code est à adapter (document non compris ou suspect, note que rien ne suit) ; pour un document inaccessible, au bout de 7 jours ; pour une source en échec, au bout de 48 heures. Avant, un simple avertissement.
- Modules communs : `collect`, `parser`, `extract`, `normalize` (matériel), `build`, `feed`, `report` (identique partout), `cli`.
- Modules propres au fournisseur (dates de support, fin de vie du matériel, sources annexes) : nommés d'après ce qu'ils lisent, décrits dans ses particularités.

### Répertoires

- `sources/` : état des sources (adresses, ETag, lastmod, dates de support). Commité.
- `.cache/` : documents bruts. Non versionné, gardé par le cache de la CI.
- `data/extracted/` : un JSON par document, une ligne par bug pour des diffs lisibles. Commité.
- `data/changes.json` : journal des nouveautés. Absent au départ : la première extraction sert de référence.
- `data/report.json` : rapport du dernier traitement, une ligne par document. Commité. Il couvre tous les documents suivis, même absents du cache.
- `site/` : `index.html`, `app.js` (affichage), `logic.js` (règles de statut, testables), `i18n.js`, `theme.js`, `style.css`, mentions légales FR/EN.
- `dist/` : site généré, avec `data/*.json` compacts et `feed.xml`. Non versionné.

### Modèle de données

- Un bug = identifiant, description, contournement, matériel cité, événements.
- Un événement = version, statut (`r` corrigé, `k` connu, `l` limitation…), page officielle.
- Les statuts par version sont calculés dans le navigateur, à partir des notes de la branche.

### Tests

- `pytest` : tests unitaires, plus tests sur les vrais documents en cache.
- `node --test tests/site/logic.test.js` : règles de statut et de comparaison.
- Test des clés de traduction et de la CSP.

## Sources et collecte

- Sources officielles et publiques du fournisseur en priorité.
- Source communautaire (ex. endoflife.date) seulement à défaut d'équivalent officiel, citée comme telle dans les mentions légales.
- robots.txt respecté : un chemin interdit n'est jamais interrogé.
- 2 secondes minimum entre deux requêtes, User-Agent du projet.
- Ne recharger que ce qui a changé (ETag, Last-Modified, lastmod du sitemap).
- Résultats d'extraction commités dans `data/` : vider le cache CI ne relance pas tout.
- Un document non compris est publié pour ce qui est compris ; un document qui ne se lit plus ou perd plus de la moitié de ses bugs garde sa dernière lecture valide.
- La mise à jour ne s'arrête que si moins de 75 % des documents sont lus : le site garde alors sa version précédente plutôt qu'un site vide.
- Une source annexe (dates de support…) en échec garde ses dernières valeurs.
- Une erreur réseau n'arrête que le document ou l'étape concernés : le reste est collecté, et le document est repris au passage suivant.
- Le navigateur ne contacte jamais de service tiers.

## Contenu

- Objet : bugs connus et bugs corrigés. Jamais la sécurité.
- Entrées de sécurité écartées, références CVE retirées des descriptions.
- Chaque fait renvoie à la page officielle exacte qui le porte.
- Textes des bugs laissés en anglais, tels que publiés.
- Statuts déduits des notes, jamais inventés ; « Inconnu » expliqué et masqué par défaut.
- Un modèle cité ne veut pas dire « seul ce modèle est touché ». Filtre matériel inclusif : avec un modèle choisi, bugs qui le citent, ceux qui ne citent que sa famille et ceux qui ne citent aucun matériel.
- Un bug à la fois correction et changement de comportement n'est compté qu'une fois.
- Une version annoncée mais pas encore publiée est marquée « non publiée ».
- Toutes les branches restent consultables ; les branches supportées sont mises en avant.
- Une version choisie ne liste que les bugs cités dans les notes de sa branche ; les autres sont seulement comptés, avec un lien vers la recherche sans filtre de version.
- Pas d'affirmation générale ou trop assurée dans les textes.

## Interface

- Français et anglais, sans page /en/ séparée.
- Bandeau visible : « vos sélections ne sont ni enregistrées ni transmises ».
- Onglets : Rechercher, Comparer, Matériel, puis Quoi de neuf à droite de Matériel.
- Comparaison : pastilles triées par ordre alphabétique, « Tous » en premier.
- Libellé court « Correction » ; risques (nouveaux, toujours présents) mis en valeur.
- Panneau « À lire » replié par défaut, il ne s'ouvre que si l'utilisateur le déplie.
- Listes déroulantes filtrables à la frappe ; bouton Réinitialiser.
- Tableau sélectionnable en entier et bouton « Copier le tableau ».
- Bouton de retour en haut de page.
- Logos RSS puis GitHub, minimalistes et presque transparents, à gauche de « EN ».
- Thème clair et sombre ; pas de noir trop profond.
- Textes longs justifiés, sur toute la largeur.
- Cron et date de dernière mise à jour affichés.
- Placeholders neutres : ne jamais révéler le matériel de l'utilisateur.
- Même forme dans tous les sites, quelle que soit la façon de présenter du fournisseur : on cherche au même endroit.
- Données uniformes entre fournisseurs : pas d'information propre à un seul fournisseur si elle n'aide pas l'exploitation (ex. date de mise en vente).
- Plusieurs systèmes : sélecteur de logiciel, libellé visible « Logiciel », jamais un choix de matériel.

## État du traitement

- Page `etat.html`, liée en bas de page sur la ligne des mentions légales, en petit. Aucune pastille ailleurs.
- Même page, même `status.js`, même style et mêmes textes dans les cinq sites ; seuls les codes de règle propres au fournisseur diffèrent.
- Statuts : lu, écarté par règle, suspect, non compris, inaccessible. Seuls les quatre derniers sont détaillés.
- Chaque identifiant de bug listé par l'éditeur finit lu, écarté par règle ou non compris ; sinon il est « non compté » et le document est suspect.
- Chaque constat donne la page exacte de l'éditeur, l'endroit (section, légende), le nombre de bugs, quelques identifiants et la date depuis laquelle il dure.
- Contenus non exploités : sections jamais lues, identifiants cités hors des listes de bugs.
- Sources : chaque étape de la collecte, son dernier succès et ses erreurs.
- Spécification détaillée : `bug-trackers-status-spec.md` (hors dépôts).

## Matériel et nouveautés

- Onglet Matériel : pastilles « Tous », « Aucune fin annoncée », « Fin de vie annoncée », « Plus maintenu », dans cet ordre.
- « Plus maintenu » : le fournisseur ne publie plus de version pour ce modèle (dernière version avant la dernière branche, fin de maintenance logicielle ou fin de support passée). La note de l'onglet dit laquelle.
- Colonnes : Modèle, Première version, Dernière version, Statut <logiciel>, Version recommandée, Fin de support. Mêmes libellés partout.
- Filtre « Modèle ou famille » ; un modèle qu'aucun bug ne cite renvoie vers sa famille.
- Statut tiré d'une source officielle du fournisseur : il dit, sans le deviner, si le matériel est encore maintenu.
- Fin de vie annoncée par référence : variantes affichées séparément, pièces détachées et modules écartés.
- Pas de source : « Aucune fin annoncée », jamais « supporté ».
- Version recommandée seulement si le fournisseur la publie sans compte ; sinon la colonne est absente, et la note dit pourquoi. Libellé fidèle au mot du fournisseur (« suggérée », « actuelles ») : ne pas affirmer plus que lui.
- Rechercher : un modèle choisi affiche ce que le fournisseur dit de lui (statut, version recommandée, fin de support).
- Quoi de neuf : cartes « Dernière version publiée », « Dernière note mise à jour », puis la version recommandée du fournisseur si elle existe, avec son mot (« Recommandée par Fortinet », « Suggérée par Juniper »).

## Design

- Même structure et mêmes jetons de couleur dans les cinq sites.
- Couleur du fournisseur en touche seulement : bordure haute et nom du produit.
- Contraste professionnel, rien qui « pique les yeux ».
- Cohérence entre pages : mêmes pastilles partout, pas de tuiles géantes.

## Publication

- Cron du lundi au vendredi : 9 h 15, 14 h 15, 19 h 00, Europe/Paris.
- Horaire décrit dans `sources/schedule.yml` et affiché sur le site, qui le lit au build.
- Workflow GitHub sans déclencheur `schedule` (retardé ou oublié par GitHub) : lancé par `workflow_dispatch`.
- Ordre : tests, collecte, extraction, commit des données, build, GitHub Pages, puis tests sur le corpus réel et `check` : un passage rouge demande d'adapter le code, ou signale un incident qui dure ; le site est déjà à jour.
- Flux RSS/Atom des nouveautés.
- CSP stricte : aucun script, style ou service tiers.

## Mentions et licence

- Outil créé et maintenu par FR Consulting ; contact@fr-consulting.fr ; lien vers fr-consulting.fr.
- Site indépendant, non affilié au fournisseur. Jamais « approuvé par ».
- Mentions légales FR et EN, avec la liste des services et composants tiers. Lien « État du traitement » sur la même ligne.
- Code sous AGPL 3.0 ou ultérieure ; contenus du fournisseur exclus.
- README générique : rien de sensible ni de personnel.
- Plan unique des README : Fonctionnalités, Ce que disent les notes, Sources, Mise à jour, Liens utiles chez <fournisseur>, Développement, Licence, Contact.
- Plan unique des particularités de ce fichier : Logiciels (si plusieurs), Versions, Sources, Extraction, Matériel, Affichage, Citations.

# Particularités PAN-OS

## Versions

- Version de maintenance : `11.2.13`. Hotfix : `11.2.13-h3`.
- Hotfix -h : même logique que les -S de Junos.
- Une correction en `11.2.13-h3` vaut pour `11.2.13-h4`, pas pour `11.2.12-h9` ni pour `11.2.14`.
- Une correction dans une version de maintenance vaut pour les suivantes de la branche.
- Pas de Known Issues par hotfix : il reprend celles de sa version de maintenance, statut « Affecté ».
- Pas de date de publication dans les notes : version datée du jour où l'outil la découvre.
- Branches couvertes depuis 8.1.

## Sources

- Pages HTML de docs.paloaltonetworks.com, une par version et par hotfix.
- PDF jamais téléchargés : robots.txt interdit `/content/dam/techdocs/en_US/*.pdf`.
- Pages découvertes par le sitemap ; téléchargées seulement si nouvelles ou si le lastmod change.
- Encodage : le serveur n'annonce pas de charset, lire en UTF-8.
- 9.0 et 10.0 absentes du sitemap : parcourues une fois par leurs liens, plus jamais interrogées.
- Dates de support : page End-of-Life Summary, tableau « PAN-OS & Panorama ».
- Support standard pour « supportée » ; support étendu affiché à part.

## Extraction

- Pages lues : Addressed Issues, Known Issues, Limitations, Changes to Default Behavior, et pages CN-Series.
- Ligne sans identifiant listant des CVE : écartée, règle `security`.
- Ligne dont l'identifiant est un tiret, sans CVE : problème sans identifiant, écarté, règle `no_id`.
- « This issue is now resolved. See PAN-OS x Addressed Issues » : correction en x si absente ailleurs ; si x n'a pas de page, correction non placée, règle `resolved_unplaced`.
- Limitations et Known Issues de branche : valent pour chaque version jusqu'à la correction.
- Ne pas doubler un bug déjà dans les Known Issues d'une version précise : règle `known_repeated` sur la page de branche.
- Coquilles tolérées : identifiant collé au texte, `PAN- 155147`, `RLP—146384`, `254927` seul, titre `9-1-16-h3`.
- Non compris (`row_unknown`) : ligne dont la première cellule n'est pas un identifiant, ou identifiant sans description. Addressed Issues PAN-OS sans version dans le titre : `release_unknown`, non publiées.
- Identifiant listé : première cellule d'une ligne, aux préfixes connus (`PAN`, `WF500`, `PLUG`, `APL`, `APPORTAL`, `CN`, `DRS`, `GPC`, `RLP`, `WIF`) ; dans une ligne lue, seule la cellule d'identifiant compte. Un identifiant d'un tableau non lu (ligne d'une seule cellule dans une page de changements…) est « non compté ».
- Identifiants cités hors des tableaux (paragraphes, listes) : contenus non exploités ; ceux des descriptions ne comptent pas.
- Page sortie du sitemap : inaccessible, règle `unlisted` ; erreur HTTP à la collecte : `http`. Les deux gardent leur dernière lecture.
- Rapport complet à chaque passage : ce que le rapport dit d'un document est commité dans `data/summaries.json`, refait quand le document est relu.
- Sources du rapport : `sitemap`, `pages`, `lifecycle`, `hardware`.

### CN-Series

- Une page Known Issues et une page Addressed Issues par génération : « CN-Series 10.x », « 11.x ».
- Seules les pages sous `cn-series-<n>-x-release-notes/` sont lues ; les copies à la racine sont anciennes.
- Known Issues : valent pour chaque version de maintenance des branches de la génération, jusqu'à la correction.
- Addressed Issues : pas de version ; affichées « CN-Series 10.x (version non précisée) », sans événement. Règle `series_release`.
- Bugs de ces pages rattachés d'office à la famille CN-Series.

## Matériel

- Aucun chapitre par plateforme : modèle et famille connus seulement par le texte.
- Familles : PA-400, PA-1400, PA-3400, PA-5400… ; PA-5450 et PA-7500 à part ; M-Series, VM-Series, CN-Series, WF-500.
- « Panorama » seul n'est pas une famille : il désigne aussi le logiciel.
- Fin de vie : page Hardware End-of-Life Dates, colonnes End-of-Life Date et Last Supported OS.
- Lignes gardées : pare-feu et appliances (SKU `-SYS`, `-ZTP` compris). Cartes, disques, optiques, K2, ION, LightCyber écartés.
- « Arrêt après » : dernière version de PAN-OS avant la dernière branche publiée, ou fin de vie passée.
- M-100 : deux versions selon la mémoire, la plus récente est retenue.
- Pas de colonne ni de carte « version recommandée » : la page des versions préférées demande un compte client.

## Affichage

- Identifiants complets : `PAN-338608`, `WF500-6271`. Recherche aussi par numéro seul.
- Bugs PAN- en premier, du plus récent au plus ancien.
- Détail : description du problème, puis texte du correctif.
- Comparaison : Changes to Default Behavior rattachés à la version qu'ils citent, sinon à la première de la branche.
- Panneau « À lire : Changes to Default Behavior / Limitations », pages des branches traversées.
- Couleur de marque : orange Palo Alto, nettement orange pour ne pas se confondre avec le rouge de FortiOS.

# Citations

[1] [robots.txt de docs.paloaltonetworks.com](https://docs.paloaltonetworks.com/robots.txt)
[2] [End-of-Life Summary](https://www.paloaltonetworks.com/services/support/end-of-life-announcements/end-of-life-summary)
[3] [Hardware End-of-Life Dates](https://www.paloaltonetworks.com/services/support/end-of-life-announcements/hardware-end-of-life-dates)
[4] [Where to find the current preferred software versions?](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000PMViCAO)
