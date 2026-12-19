# Parcours de réservation

## Question traitée et périmètre

Ce diagramme décrit le parcours du client depuis la saisie du logement et des dates jusqu’à l’affichage du résultat du paiement. Il montre le contrôle des dates, la vérification de la disponibilité, la création d’une réservation en attente et les résultats possibles du paiement.

Cette vue couvre le parcours interactif avec une réponse immédiate du paiement. L’abandon du client et l’expiration après 15 minutes sont décrits dans le diagramme d’états, pas ici.

## Diagramme

```mermaid
flowchart TD
    A["Le client choisit un logement et saisit les dates"] --> B{"Départ strictement après arrivée ?"}
    B -->|Non| C["Afficher une demande de correction"]
    C --> A
    B -->|Oui| D{"Logement disponible sur ces dates ?"}
    D -->|Non| E["Refuser la demande — aucune réservation ni paiement"]
    D -->|Oui| F["Créer une réservation EN_ATTENTE et bloquer provisoirement les dates"]
    F --> G["Effectuer l'unique tentative de paiement"]
    G --> H{"Réponse du paiement acceptée ?"}
    H -->|Oui| I["Enregistrer CONFIRMEE"]
    I --> J["Afficher la confirmation au client"]
    H -->|Non| K["Enregistrer REFUSEE et libérer les dates"]
    K --> L["Afficher le refus au client"]
```

## Lecture et justification

Le client commence par choisir un logement et saisir ses dates. Si le départ n’est pas strictement postérieur à l’arrivée, le site demande une correction et aucune réservation ni aucun paiement ne sont créés. Si les dates sont valides, le système vérifie la disponibilité. Si le logement est indisponible, la demande est refusée sans réservation ni paiement.

Lorsque le logement est disponible, le système crée une réservation `EN_ATTENTE` et bloque provisoirement les dates. Une seule tentative de paiement est alors effectuée. Si le paiement est accepté, la réservation passe à `CONFIRMEE`, puis la confirmation est affichée au client. Si le paiement est refusé, la réservation passe à `REFUSEE`, les dates sont libérées et le refus est affiché. Un nouvel essai après un refus exige une nouvelle réservation.

La confirmation ne peut donc pas être atteinte avant la création de la réservation et l’acceptation du paiement. Les décisions du diagramme ont toutes leurs issues indiquées : `Oui` et `Non`.


## Vérification

Règles principalement couvertes : **R01 à R05**. Les dates invalides renvoient à la correction ; l’indisponibilité n’entraîne ni réservation ni paiement ; une réservation disponible est d’abord créée en `EN_ATTENTE` ; le paiement accepté confirme la réservation ; le paiement refusé la met à `REFUSEE` et libère les dates.

Chemins relus : dates invalides, logement indisponible, paiement accepté et paiement refusé. Le chemin du paiement refusé ne rejoint pas celui de la confirmation. L’abandon et l’expiration ne sont pas représentés dans ce parcours.

Après avoir collé le texte, ouvrir l’aperçu Markdown avec **Ctrl+Shift+V** et vérifier que le diagramme s’affiche correctement. Le rendu sur GitHub ou GitLab restera à vérifier après l’envoi sur cette plateforme.