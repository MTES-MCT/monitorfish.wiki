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

## Proposition de convention

### Réponse Backend

```ts
{
  type: ApiErrorCode | null
}
```

Pour les erreurs inattendues, gérées ou non, `type` doit être égal à `null`.  
Pour les erreurs attendues, `type` doit être égal à `ApiErrorCode`.

#### Frontend

##### Erreurs d'API



## Définitions

### Backend

- **Erreurs génériques inattendues**:
- **Erreur d'API**:

### Frontend

- **Erreurs génériques inattendues**: Erreurs inattendues provenant soit des librairies, soit déclenchées manuellement
- **Erreur d'API**:

## Sentry

|          | Erreurs génériques inattendues        | Erreurs d'API
| -------- | ------------------------------------- | ----------------------------------------- |
| Backend  | `{ side: "backend", type: "error" }`  | `{ side: "backend", type: "api_error" }`  |
| Frontend | `{ side: "frontend", type: "error" }` | `{ side: "frontend", type: "api_error" }` |