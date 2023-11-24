# Cas d'erreurs

## Erreurs inattendues et non gérées

Erreur internes ou provenant d'une librairie dont on ne gère pas le cas :
- soit parce qu'on ne l'attrape pas,
- soit parce qu'on l'attrape mais de manière générique,
- soit parce qu'on l'attrape de manière ciblée mais ne la transformons pas.

## Erreurs inattendues et gérées

Erreurs internes ou provenant d'une librairie dont on gère le cas en la transformant en une erreur typée et manipulée.

## ~~Erreurs attendues et non gérées~~

Il ne devrait pas exister d'erreurs attendues et non gérées. S'il y en a, elles tomberont dans le cas **Erreurs inattendues et non gérées** qu'il faudra alors corriger pour qu'elles deviennent des **Erreurs attendues et gérées** .

## Erreurs attendues et gérées

Erreurs qui ne sont pas des erreurs de code mais représentent des actions impossibles (ex: tentative de suppression d'une entité liée à une autre et protégée par une clé étrangère).

# Proposition de conventions

## Réponse Backend

```ts
{
  type: ApiErrorCode | null
}
```

Pour les erreurs inattendues, gérées ou non, `type` doit être égal à `null`.  
Pour les erreurs attendues, `type` doit être égal à `ApiErrorCode`.

`ApiErrorCode` peut être :

> [!NOTE]  
> À compléter !

- `CHILD_ALREADY_ATTACHED` : Tentative de ré-attachement d'un enfant à une entité qui a déjà cet enfant.
- `FOREIGN_KEY_CONSTRAINT` : Tentative de suppression d'une entité liée à d'autres entités.
- `UNARCHIVED_CHILD` : Tentative d'archivage d'une entité dont les enfants ne sont pas tous archivés.

### Sentry

|          | Erreurs génériques inattendues        | Erreurs d'API
| -------- | ------------------------------------- | ----------------------------------------- |
| Backend  | `{ side: "backend", type: "error" }`  | `{ side: "backend", type: "api_error" }`  |
| Frontend | `{ side: "frontend", type: "error" }` | `{ side: "frontend", type: "api_error" }` |

## UX & UI

### Erreur d'usage

- Modal affichée à l'utilisateur expliquant pourquoi l'action est impossible.
- Pas de log console.
- Pas de log Sentry.

### Erreur inattendue d'API

- Modal **ou** Toast affichée à l'utilisateur explicitant quelle action a échouée.
- Log console.
- Log Sentry.

### Erreur inattendue interne au code Frontend

- ??? (=> décider de comment gérer ça).
- Log console.
- Log Sentry.

# Implémentation

## Backend

```kt
class ControllersExceptionHandler {
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(ForeignKeyConstraintException::class)
    fun handleForeignKeyConstraintException(e: ForeignKeyConstraintException): ApiError {
        return ApiError(ErrorCode.FOREIGN_KEY_CONSTRAINT)
    }

    // TODO À compléter !
}


class ApiError(val errorCode: ErrorCode) {
    // TODO À compléter !
}

enum class ErrorCode {
    /** Thrown when attempting to attach the same child to an entity. */
    CHILD_ALREADY_ATTACHED,
    /** Thrown when attempting to delete an entity linked to other entities. */
    FOREIGN_KEY_CONSTRAINT,
    /** Thrown when attempting to archive an entity linked to non-archived children. */
    UNARCHIVED_CHILD,

    // TODO À compléter !
}
```

## Frontend

### Erreur générique

```ts
class FrontendError extends Error {
  /** Technical error message for logs and debugging purpose. */
  public override message: string,
  /** Originally thrown error. */
  public originalError?: any,
  /** Sentry `Scope` object (tags, context, extras, etc). */
  public scope?: Scope
}
```

### Erreur d'API

```ts
class FrontendApiError extends FrontendError {
  /** User-friendly message describing which operation failed. */
  public userMessage: string,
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

### Erreur d'usage

```ts
class UsageError {
  /** User-friendly message explaining why the operation couldn't be processed. */
  public userMessage: string
}
```

### Gestion des erreurs dans RTK

> [!IMPORTANT]  
> **TOUTES** les fonctions d'endpoint doivent renvoyer soit une `FrontendApiError` soit une `UsageError`.

```ts
// Unexpected errors
const CREATE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE = "Nous n'avons pas pu créer ce moyen."
const CAN_DELETE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE = "Nous n'avons pas pu vérifier si ce moyen est supprimable."
const DELETE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE = "Nous n'avons pas pu supprimé ce moyen."
const GET_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE = "Nous n'avons pas pu récupérer ce moyen."
const GET_CONTROL_UNIT_RESOURCES_ERROR_MESSAGE = "Nous n'avons pas pu récupérer la liste des moyens."
const UPDATE_CONTROL_UNIT_CONTACT_ERROR_MESSAGE = "Nous n'avons pas pu mettre à jour ce moyen."

// Usage errors
const IMPOSSIBLE_CONTROL_UNIT_RESOURCE_DELETION_ERROR_MESSAGE =
  "Ce moyen est rattaché à des missions. Veuillez l'en détacher avant de le supprimer."

export const monitorenvControlUnitResourceApi = monitorenvApi.injectEndpoints({
  endpoints: builder => ({
    canDeleteControlUnitResource: builder.query<boolean, number>({
      transformErrorResponse: response =>
        new FrontendApiError(CAN_DELETE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE, response),
    }),

    createControlUnitResource: builder.mutation<void, ControlUnit.NewControlUnitResourceData>({
      transformErrorResponse: response =>
        new FrontendApiError(CREATE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE, response)
    }),

    // Deux cas ici : l'erreur d'usage attendu et gérée, ainsi que l'erreur inattendue
    deleteControlUnitResource: builder.mutation<void, number>({
      transformErrorResponse: response => {
        if (response.responseData.type === ApiErrorCode.FOREIGN_KEY_CONSTRAINT) {
          return new UsageError(IMPOSSIBLE_CONTROL_UNIT_RESOURCE_DELETION_ERROR_MESSAGE)
        }

        return new FrontendApiError(DELETE_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE, response)
      }
    }),

    getControlUnitResource: builder.query<ControlUnit.ControlUnitResource, number>({
      transformErrorResponse: response =>
        new FrontendApiError(GET_CONTROL_UNIT_RESOURCE_ERROR_MESSAGE, response)
    }),

    getControlUnitResources: builder.query<ControlUnit.ControlUnitResource[], void>({
      transformErrorResponse: response =>
        new FrontendApiError(GET_CONTROL_UNIT_RESOURCES_ERROR_MESSAGE, response)
    }),

    updateControlUnitResource: builder.mutation<void, ControlUnit.ControlUnitResourceData>({
      transformErrorResponse: response =>
        new FrontendApiError(UPDATE_CONTROL_UNIT_CONTACT_ERROR_MESSAGE, response)
    })
  })
})
```