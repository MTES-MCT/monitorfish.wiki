## Cas d'erreurs

### Erreurs inattendues et non gérées

Erreur internes ou provenant d'une librairie dont on ne gère pas le cas :
- soit parce qu'on ne l'attrape pas,
- soit parce qu'on l'attrape mais de manière générique,
- soit parce qu'on l'attrape de manière ciblée mais ne la transformons pas.

### Erreurs inattendues et gérées

Erreurs internes ou provenant d'une librairie dont on gère le cas en la transformant en une erreur typée et manipulée.

### ~~Erreurs attendues et non gérées~~

Il ne devrait pas exister d'erreurs attendues et non gérées. S'il y en a, elles tomberont dans le cas **Erreurs inattendues et non gérées** qu'il faudra alors corriger pour qu'elles deviennent des **Erreurs attendues et gérées** .

### Erreurs attendues et gérées

Erreurs qui ne sont pas des erreurs de code mais représentent des actions impossibles (ex: tentative de suppression d'une entité liée à une autre et protégée par une clé étrangère).

## Proposition de conventions

### Réponse Backend

```ts
{
  type: ApiErrorCode | null
}
```

Pour les erreurs inattendues, gérées ou non, `type` doit être égal à `null`.  
Pour les erreurs attendues, `type` doit être égal à `ApiErrorCode`.

`ApiErrorCode` peut être :

- `CHILD_ALREADY_ATTACHED` : Tentative de ré-attachement d'un enfant à une entité qui a déjà cet enfant.
- `FOREIGN_KEY_CONSTRAINT` : Tentative de suppression d'une entité liée à d'autres entités.
- `UNARCHIVED_CHILD` : Tentative d'archivage d'une entité dont les enfants ne sont pas tous archivés.

### Sentry

|          | Erreurs génériques inattendues        | Erreurs d'API
| -------- | ------------------------------------- | ----------------------------------------- |
| Backend  | `{ side: "backend", type: "error" }`  | `{ side: "backend", type: "api_error" }`  |
| Frontend | `{ side: "frontend", type: "error" }` | `{ side: "frontend", type: "api_error" }` |

### UX & UI

#### Erreur d'usage

- Modal affichée à l'utilisateur expliquant pourquoi l'action est impossible.
- Pas de log console.
- Pas de log Sentry.

#### Erreur inattendue d'API

- Modal **ou** Toast affichée à l'utilisateur explicitant quelle action a échouée.
- Log console.
- Log Sentry.

#### Erreur inattendue interne au code Frontend

- ??? (=> décider de comment gérer ça).
- Log console.
- Log Sentry.

## Implémentation

### Backend

### Frontend

#### Erreur d'API

```ts
class FrontendApiError {
  public userMessage: string
  public error: CustomRTKResponseError
}

class UsageError {
  public userMessage: string
}

interface CustomRTKResponseError {
  path: string
  requestData: AnyObject | undefined
  responseData: BackendApiErrorResponse
  status: number | 'FETCH_ERROR' | 'PARSING_ERROR' | 'TIMEOUT_ERROR' | 'CUSTOM_ERROR'
}

interface BackendApiErrorResponse {
  type: ApiErrorCode | null
}

enum ApiErrorCode {
  /** Thrown when attempting to attach the same child to an entity. */
  CHILD_ALREADY_ATTACHED = 'CHILD_ALREADY_ATTACHED',
  /** Thrown when attempting to delete an entity linked to other entities. */
  FOREIGN_KEY_CONSTRAINT = 'FOREIGN_KEY_CONSTRAINT',
  /** Thrown when attempting to archive an entity linked to non-archived children. */
  UNARCHIVED_CHILD = 'UNARCHIVED_CHILD'
}
```