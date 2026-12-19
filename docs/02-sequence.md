# Échanges entre composants

## Question traitée et périmètre

Ce diagramme montre les échanges entre le client, le navigateur, l’API, le stockage et le prestataire de paiement lors d’une demande de réservation. Il détaille l’ordre des contrôles et des messages jusqu’à l’affichage du résultat au client.

Le scénario suppose une réponse immédiate du paiement et des événements traités l’un après l’autre. Le stockage est représenté comme un service de persistance abstrait : `creerSiDisponible` vérifie la disponibilité et crée la réservation en attente avec le blocage des dates dans une seule opération métier. Les pannes, les réponses tardives et les détails SQL sont hors périmètre.

## Diagramme

```mermaid
sequenceDiagram
    participant Client
    participant Navigateur
    participant API
    participant Stockage
    participant Paiement

    Client->>Navigateur: Saisir le logement et les dates
    Navigateur->>API: Envoyer la demande
    API->>API: Vérifier que le départ est après l'arrivée

    alt Dates invalides
        API-->>Navigateur: Signaler l'erreur, sans créer de réservation
        Navigateur-->>Client: Demander de corriger les dates
    else Dates valides
        API->>Stockage: creerSiDisponible(logement, dates, montantCentimes)

        alt Logement indisponible
            Stockage-->>API: Indiquer l'indisponibilité, sans créer de réservation
            API-->>Navigateur: Refuser la demande, sans paiement
            Navigateur-->>Client: Afficher l'indisponibilité
        else Logement disponible
            Stockage-->>API: Confirmer la création EN_ATTENTE et le blocage des dates
            API->>Paiement: Effectuer l'unique tentative de paiement

            alt Paiement accepté
                Paiement-->>API: Retourner le résultat accepté
                API->>Stockage: Persister la tentative et le statut CONFIRMEE
                Stockage-->>API: Confirmer la persistance
                API-->>Navigateur: Confirmer que la réservation est enregistrée
                Navigateur-->>Client: Afficher la confirmation
            else Paiement refusé
                Paiement-->>API: Retourner le résultat refusé
                API->>Stockage: Persister la tentative, le statut REFUSEE et la libération des dates
                Stockage-->>API: Confirmer la persistance et la libération des dates
                API-->>Navigateur: Confirmer que le refus est enregistré
                Navigateur-->>Client: Afficher le refus
            end
        end
    end
```

## Responsabilités et justification

Le **Client** choisit le logement et les dates, puis reçoit le résultat. Le **Navigateur** transmet la demande à l’API et affiche ses réponses ; il ne contacte directement ni le stockage ni le prestataire de paiement. L’**API** contrôle les dates et orchestre les opérations. Le **Stockage** conserve les données et réalise l’opération métier `creerSiDisponible`. Le **Paiement** retourne une réponse acceptée ou refusée.

Le prestataire n’est contacté qu’après la création d’une réservation `EN_ATTENTE`. Si le paiement est accepté ou refusé, l’API fait d’abord persister le résultat et le nouvel état, puis informe le navigateur et le client. En cas de refus, les dates sont également libérées avant que le résultat ne soit communiqué. Pour les dates invalides et le logement indisponible, aucune réservation n’a été créée ; il n’y a donc pas d’état de réservation à persister.

Le flowchart du fichier `01-parcours.md` présente les étapes et décisions du point de vue du parcours. Ce diagramme de séquence ajoute les participants, les messages échangés et leur ordre.

## Vérification

Le diagramme comporte exactement cinq participants : Client, Navigateur, API, Stockage et Paiement. Le navigateur ne communique directement ni avec le stockage ni avec le prestataire. Les branches « dates invalides » et « logement indisponible » ne déclenchent aucun paiement. Le paiement est demandé après la création de la réservation en `EN_ATTENTE`. Dans les branches de paiement accepté et refusé, le stockage confirme la persistance avant que le navigateur et le client ne reçoivent le résultat. Toutes les alternatives sont fermées par `end`.

Règles principalement couvertes : **R01 à R05 et R10**. L’atomicité de `creerSiDisponible` est une hypothèse métier du modèle ; le diagramme ne prouve pas qu’une base de données réelle l’assure.

Après avoir collé le texte, enregistre le fichier et ouvre l’aperçu Markdown avec **Ctrl+Shift+V** pour vérifier que le diagramme s’affiche.