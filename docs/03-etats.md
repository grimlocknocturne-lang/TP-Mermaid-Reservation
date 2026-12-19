# Cycle de vie d’une réservation

## Objet suivi et périmètre

Ce diagramme suit **une seule réservation**, à partir du moment où elle est créée. La saisie et la vérification des dates ont lieu avant la création : elles ne sont donc pas des états de la réservation.

Les six états représentés sont `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`. Une réservation encore en attente peut être confirmée ou se terminer par un refus, un abandon ou une expiration.

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: réservation créée et dates bloquées

    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé, dates libérées
    EN_ATTENTE --> ANNULEE: abandon du client, dates libérées
    EN_ATTENTE --> EXPIREE: 15 minutes sans issue, dates libérées

    CONFIRMEE --> TERMINEE: fin du séjour

    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

## Blocage et libération des dates

| État ou transition | Situation des dates | Effet sur la réservation |
| --- | --- | --- |
| Création → `EN_ATTENTE` | Les dates sont bloquées provisoirement. | La réservation est créée. |
| `EN_ATTENTE` → `CONFIRMEE` | Le séjour reste réservé. | La réservation est confirmée après acceptation du paiement. |
| `EN_ATTENTE` → `REFUSEE` | Les dates sont libérées. | La réservation reste enregistrée comme refusée. |
| `EN_ATTENTE` → `ANNULEE` | Les dates sont libérées. | La réservation reste enregistrée comme annulée. |
| `EN_ATTENTE` → `EXPIREE` | Les dates sont libérées après 15 minutes sans issue. | La réservation reste enregistrée comme expirée. |
| `CONFIRMEE` → `TERMINEE` | Le séjour est terminé ; les dates sont passées. | La réservation reste enregistrée comme terminée. |

Une flèche vers la fin du diagramme signifie qu’aucune autre transition n’est prévue pour cet état dans le modèle. Cela ne veut pas dire que les données de la réservation sont supprimées.

## Réponses aux questions

**Pourquoi « Vérifier les dates » n’est-il pas un état de réservation ?**  
La vérification des dates se déroule avant la création de la réservation. Tant que les dates ne sont pas valides et que le logement n’est pas disponible, aucune réservation n’existe à faire passer d’un état à un autre.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?**  
Non. Une demande avec des dates invalides ne crée ni réservation ni paiement. `REFUSEE` décrit ici une réservation déjà créée en `EN_ATTENTE`, puis refusée à la suite d’un paiement refusé.

**Que se passe-t-il si le client veut réessayer après un refus ?**  
Il doit créer une nouvelle réservation. La réservation refusée reste `REFUSEE` et ne revient pas à `EN_ATTENTE` ; une nouvelle tentative de paiement doit être associée à la nouvelle réservation.

## Vérification

Règles principalement représentées : **R03 à R08**. Le cycle commence à la création de la réservation en `EN_ATTENTE`. Le paiement accepté mène à `CONFIRMEE`, tandis que le refus, l’abandon et l’expiration libèrent les dates. Une réservation confirmée devient `TERMINEE` à la fin du séjour. Les états `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` n’ont pas de transition sortante dans ce modèle.

Enregistre le fichier et ouvre l’aperçu Markdown avec **Ctrl+Shift+V** pour vérifier le rendu. Vérifie aussi ce fichier sur GitHub, dans la branche `docs/mermaid-reservation`, après l’avoir envoyé avec `git push`.