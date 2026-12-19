# Bibi Séjours — Documentation de réservation

Auteur : Killian CAMBRIN

## Objectif

Ce dépôt documente le fonctionnement du parcours de réservation du site fictif Bibi Séjours. Les diagrammes présentent le parcours client, les échanges entre composants, le cycle de vie d’une réservation et les objets métier.

## Navigation

- [Parcours de réservation](docs/01-parcours.md)
- [Échanges entre composants](docs/02-sequence.md)
- [Cycle de vie d’une réservation](docs/03-etats.md)
- [Modèle métier](docs/04-classes.md)
- [Vérifications, cohérence et revue](docs/05-verification.md)

## Environnement de rendu

Les diagrammes sont écrits en Mermaid dans des fichiers Markdown. Pour les afficher dans VS Code, ouvrir un fichier `.md`, puis l’aperçu Markdown avec **Ctrl+Shift+V**. Les fichiers sont également consultables sur la branche GitHub du projet. Vérifier le rendu sur la plateforme de remise après l’envoi des dernières modifications.

## Limites du modèle

Le système et les données sont fictifs. Aucun site ni paiement réel n’est implémenté ou testé. Le montant est fourni en centimes d’euro ; le calcul du tarif est hors périmètre. Les diagrammes décrivent une opération de disponibilité et de création supposée atomique, mais ne prouvent pas qu’une base de données réelle empêche les doubles réservations. Les pannes, remboursements et réponses tardives de paiement ne sont pas couverts par le scénario principal.

Les scénarios de `docs/05-verification.md` préparent de futurs tests ; ils ne sont pas des résultats de tests exécutés.