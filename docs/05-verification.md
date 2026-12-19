# Vérifications, cohérence et revue

## Questions de découverte

1. **Quelle différence entre l’identifiant `A` et le texte « Lire la demande » ?** `A` est l’identifiant utilisé dans le code Mermaid pour relier les étapes. « Lire la demande » est le texte affiché dans le diagramme.
2. **Pourquoi conserver la source textuelle plutôt qu’une capture d’écran seule ?** La source peut être modifiée, réutilisée et comparée dans l’historique Git. Une capture seule ne permet pas de corriger directement le code du diagramme.
3. **Quelle différence entre une erreur de syntaxe et une erreur métier ?** Une erreur de syntaxe empêche le moteur de lire correctement le diagramme, par exemple une accolade manquante. Une erreur métier peut s’afficher, mais représenter une règle incorrecte, par exemple confirmer une réservation après un paiement refusé.

## Diagnostics et corrections

### A. Erreur de syntaxe

**Code initial :**

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

**Diagnostic :** l’accolade fermante `}` manque à la fin du nœud de décision.

**Version corrigée :**

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

La correction ajoute uniquement le délimiteur manquant.

### B. Erreur métier

**Code initial :**

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Diagnostic :** le diagramme fait passer la réservation à `CONFIRMEE` après un paiement refusé. Cela contredit les règles métier : une réservation encore `EN_ATTENTE` devient `REFUSEE` et les dates sont libérées.

**Version corrigée :**

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    EN_ATTENTE --> REFUSEE: paiement refuse, dates liberees
    CONFIRMEE --> TERMINEE: fin du sejour
```

Ce fragment corrige la contradiction, mais ne montre pas tout le cycle de vie. Le diagramme complet se trouve dans `03-etats.md`.

### C. Multiplicités incorrectes

**Code initial :**

```mermaid
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

**Diagnostic :** ces multiplicités indiquent le mauvais nombre de liens : elles laisseraient entendre qu’une réservation peut avoir plusieurs clients et qu’un client n’a qu’une réservation.

**Version corrigée :**

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

Cela signifie qu’une réservation appartient à un seul client et qu’un client peut avoir zéro à plusieurs réservations.

## Scénarios de vérification

Ces scénarios décrivent ce qu’il faudrait vérifier sur une implémentation. **Aucun site web ni paiement réel n’a été exécuté.**

| ID | Règle | Précondition et événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 — Dates invalides | R01 | Le client saisit une date de départ égale ou antérieure à la date d’arrivée. | Un message demande de corriger les dates ; aucune réservation ni tentative de paiement n’est créée. | 01-parcours, 02-sequence |
| T02 — Logement indisponible | R02 | Les dates sont valides, mais le logement n’est pas disponible. | La demande est refusée ; aucune réservation ni tentative de paiement n’est créée. | 01-parcours, 02-sequence |
| T03 — Création disponible | R03 | Les dates sont valides et le logement est disponible lors du contrôle final. | Une réservation `EN_ATTENTE` est créée et les dates sont bloquées provisoirement avant toute demande de paiement. | 01-parcours, 02-sequence, 03-etats |
| T04 — Paiement accepté | R04 | Une réservation `EN_ATTENTE` reçoit une réponse de paiement acceptée. | Le statut `CONFIRMEE` est persisté avant l’affichage de la confirmation ; une seule tentative est associée à la réservation. | 02-sequence, 03-etats, 04-classes |
| T05 — Paiement refusé | R05 | Une réservation `EN_ATTENTE` reçoit une réponse de paiement refusée. | Le statut devient `REFUSEE`, les dates sont libérées et le refus est affiché ; la réservation ne devient pas confirmée. | 01-parcours, 02-sequence, 03-etats |
| T06 — Abandon | R06 | Le client abandonne une réservation `EN_ATTENTE`. | Le statut devient `ANNULEE` et les dates sont libérées. | 03-etats, 04-classes |
| T07 — Expiration | R07 | Une réservation reste `EN_ATTENTE` sans issue pendant 15 minutes. | Le statut devient `EXPIREE` et les dates sont libérées. | 03-etats, 04-classes |
| T08 — Fin du séjour | R08 | Une réservation `CONFIRMEE` atteint la fin du séjour. | Le statut devient `TERMINEE` ; l’enregistrement n’est pas supprimé. | 03-etats, 04-classes |
| T09 — Transition interdite | R04–R08 | On tente de confirmer une réservation déjà `REFUSEE`. | L’opération est rejetée ou n’a aucun effet ; le statut reste `REFUSEE` et les dates restent libérées. | 03-etats, 04-classes |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | `01-parcours.md` et `02-sequence.md` : dates invalides, demande de correction, sans réservation ni paiement. | T01 |
| R02 | `01-parcours.md` et `02-sequence.md` : indisponibilité refusée sans réservation ni paiement. | T02 |
| R03 | `01-parcours.md`, `02-sequence.md` et `03-etats.md` : création en `EN_ATTENTE` et blocage provisoire. L’atomicité est une hypothèse métier, pas une preuve technique. | T03 |
| R04 | `01-parcours.md`, `02-sequence.md`, `03-etats.md` et `04-classes.md` : une seule tentative ; acceptation menant à `CONFIRMEE`. | T04, T09 |
| R05 | `01-parcours.md`, `02-sequence.md`, `03-etats.md` et `04-classes.md` : refus, libération des dates et absence de nouvelle tentative sur l’ancienne réservation. | T05 |
| R06 | `03-etats.md` et `04-classes.md` : abandon d’une réservation en attente, suivie de la libération des dates. | T06 |
| R07 | `03-etats.md` et `04-classes.md` : expiration après 15 minutes sans issue, puis libération des dates. | T07 |
| R08 | `03-etats.md` et `04-classes.md` : une réservation confirmée devient terminée à la fin du séjour. | T08 |
| R09 | `04-classes.md` : associations et multiplicités entre client, logement, réservation et paiement. | T03–T05 |
| R10 | `02-sequence.md` : l’API orchestre ; le navigateur ne contacte directement ni le stockage ni le prestataire. | T01–T05 |

## Revue

Auto-revue effectuée en l’absence de binôme. Une ambiguïté possible était de laisser entendre qu’un paiement accepté confirme le séjour immédiatement. La documentation distingue donc la réponse du prestataire, la persistance du statut `CONFIRMEE`, puis l’affichage de la confirmation. Le chemin de paiement refusé persiste `REFUSEE` et libère les dates. À vérifier de nouveau lors d’une relecture par un binôme ou l’enseignant.

## Aides utilisées

Le sujet et les règles R01–R10 ont servi de référence. Une assistance par IA a aidé à préparer et relire le texte et les diagrammes ; vérifie que son utilisation est autorisée par ton enseignant et assure-toi de pouvoir expliquer tes choix. Les scénarios sont des préparations aux tests, pas des résultats d’exécution.