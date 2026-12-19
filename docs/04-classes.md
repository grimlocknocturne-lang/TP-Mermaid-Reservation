# Modèle métier

## Question traitée et périmètre

Ce diagramme décrit les objets métier liés à une réservation et leurs associations. Il ne représente ni l’API, ni le navigateur, ni la base de données.

Le montant est exprimé en centimes d’euro. `Date`, `StatutReservation` et `ResultatPaiement` sont des types conceptuels.

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String courriel
    }

    class Logement {
        +String identifiant
        +String nom
        +String adresse
    }

    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +StatutReservation statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }

    class Paiement {
        +String identifiant
        +int montantCentimes
        +ResultatPaiement resultat
    }

    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : concerne
    Reservation "1" --> "0..1" Paiement : tentative
```

## Lecture des multiplicités

- Chaque réservation est liée à **un seul client**. Un client peut avoir **zéro à plusieurs réservations**.
- Chaque réservation concerne **un seul logement**. Un logement peut être associé à **zéro à plusieurs réservations**.
- Une réservation a **zéro ou une tentative de paiement**. Chaque tentative de paiement appartient à **une seule réservation**.

## Préconditions des méthodes

| Méthode | Précondition | Effet attendu |
| --- | --- | --- |
| `confirmer()` | La réservation est `EN_ATTENTE` et le paiement est accepté. | Passe à `CONFIRMEE`. Les dates restent réservées. |
| `refuser()` | La réservation est `EN_ATTENTE` et le paiement est refusé. | Passe à `REFUSEE` et libère les dates. |
| `annuler()` | La réservation est `EN_ATTENTE` et le client abandonne. | Passe à `ANNULEE` et libère les dates. |
| `expirer()` | La réservation est `EN_ATTENTE` et aucune issue n’arrive après 15 minutes. | Passe à `EXPIREE` et libère les dates. |
| `terminer()` | La réservation est `CONFIRMEE` et le séjour est terminé. | Passe à `TERMINEE`. |

Une réservation `REFUSEE`, `ANNULEE`, `EXPIREE` ou `TERMINEE` n’a pas de transition sortante dans ce modèle. La présence d’une méthode ne signifie pas qu’elle est autorisée dans tous les états : sa précondition doit être vérifiée.

## Justifications et limites

Le **statut** indique où en est la réservation dans son cycle de vie, par exemple `EN_ATTENTE` ou `CONFIRMEE`. Le **résultat** indique la réponse de la tentative de paiement, par exemple accepté ou refusé. Ce sont deux informations différentes : le refus d’un paiement conduit une réservation en attente à l’état `REFUSEE`, mais ne transforme pas le résultat du paiement en statut de réservation.

Les associations décrivent les liens et leur nombre. Elles ne signifient pas automatiquement une composition : le contrat ne dit pas que la réservation doit être supprimée si le client, le logement ou le paiement disparaît. En particulier, les réservations refusées, annulées ou expirées restent des enregistrements même lorsque leurs dates sont libérées.

Ce diagramme décrit le modèle métier ; ce n’est pas un schéma de base de données.

## Vérification

Règles principalement couvertes : **R04 à R09**. Vérifier que les multiplicités indiquent un client et un logement par réservation, et au plus une tentative de paiement par réservation. Vérifier aussi que les préconditions des méthodes correspondent aux transitions du diagramme d’états.

Enregistre le fichier et ouvre l’aperçu Markdown avec **Ctrl+Shift+V** pour vérifier le rendu.