## Backend

### Structure et nommage des fichiers

```txt
├── domain
│   ├── config
│   │   └── FooConfig.kt
│   ├── entities
│   │   └── foo
│   │       └── Foo(Entity).kt
│   ├── exceptions
│   │       └── FooException.kt
│   ├── filters
│   │       └── FooFilter.kt
│   ├── mappers
│   │       └── FooMapper.kt
│   ├── repositories
│   │   └── (I)FooRepository
│   └── use_cases
│       └── foo
│           ├── dtos
│           │   └── FooDTO.kt
│           └── CreateOrUpdateFoo.kt
├── infrastructure
│   ├── api
│   │   ├── adapters
│   │   │   ├── bff
│   │   │   │   ├── inputs
│   │   │   │   │   └── foo
│   │   │   │   │       └── CreateOrUpdateFooDataInput.kt
│   │   │   │   └── outputs
│   │   │   │       └── foo
│   │   │   │           └── FooDataOutput.kt
│   │   │   └── publicapi
│   │   └── endpoints
│   │       ├── bff
│   │       │   ├── FooController,kt
│   │       │   └── BarControllerV[0-9].kt
│   │       ├── publicapi
│   │       └── ControllersExceptionHandler.kt
│   ├── config
│   │   └── FooConfig.kt
│   ├── database
│   │   ├── models
│   │   │   └── FooModel.kt
│   │   └── repositories
│   │       ├── interfaces
│   │       │       └── (I)DBFooRepository.kt
│   │       └── JpaFooRepository.kt
│   └── monitorenv/monitorfish/rapportnav
└── utils
    └── GlobalFooer.kt
```

_Générateur d'arbre utilisé : https://www.text-tree-generator.com._

#### Questions

- [ ] Mélange de différents types de nommage : parfois suffixes, parfois prefixes.
- [ ] Config : on ne pourrait pas avoir un dossier "global" config plutôt ? C'est un peu hors clean-archi non ?
- [ ] Confusion dans le nommage des repository domain et des repository infrastructure, même chose pour les interfaces. Les repository domain définissent les repository infrastructure et les `infrastructure/repositories/interfaces` représentent les query DB.
- [ ] Versioning via de sous-dossier, des suffixes, des sur-dossiers, ou internes en suffixant les noms des méthodes ?
- [ ] Acronymes all cap ou camel-cased ?
- [ ] Remise en question des dossiers `inputs/` et `outputs/` dans le `adapters/` => pourquoi ce dossier intermédiaire ?
- [ ] Suffixe des entités ?
- [ ] Utils / structure : par sous-dossier relatif, globaux ou les deux selon qu'ils soient globaux ou dédiés ?
- [ ] Utils / fonctions : rassemblés sous la même classe en plusieurs méthodes ou séparés en un fichier par fonction ?
- [ ] Exceptions : la séparation domain / infrastructure n'est pas clair.
- [ ] DTOs : on les garde bien dans les use cases ?

#### Suggestions

- Nommage :
  - On suffixe tous les fichiers par leur rôle à l'exception des :
     - entities
     - enums
     - types
     - use cases
     - utils
  - Singulier à l'exception des dossiers structurels (`entities/`, `utils/`, etc) et des fichiers dédiés à des collections (`GetFoos`). On avait déjà décidé de ça normalement.
- Confusion repo/interface, proposition de structure/nommage :
  ```txt
  /domain
    /repositories
       /FooRepository.kt
  /infrastructure
    /queries
      /FooQueryRepository.kt
    /repositories
      /JpaFooRepository.kt
  ```
- Config : Tout dans un `config/` au même niveau que `domain/` et `infrastructure/`.
- Versionning : en suffixant les méthodes des classes (`getAllV1()`, `executeV1()`) pour :
  - éviter de complexifier encore un peu plus la structure des dossiers ;
  - éviter d'avoir à faire le choix de "quand un sur-dossier, quand un sous-dossier ?" ;
  - pour simplifier le codage en évitant d'avoir à ouvrir plusieurs fichiers similaires (`v1/foo/FooController`, `v2/foo/MyController`).
- Acronymes all cap ou camel-cased : Camel-cased car je trouve ça plus lisible mais c'est peut-être une affaire de goût. => Quoique soit le choix, je suggère qu'on fasse le même choix pour le Frontend.
- Adapters : Supprimer les dossiers intermédiaires `inputs/` et `outputs/` car les suffixes et les sur-dossiers métiers qui les rassemblent me paraissent assez clairs pour en différencier l'usage.
- Suffixe des entités : Pas de suffixe.
- Utils / structure : Comme dans le Frontend, au niveau qui correspond à leur utilisation.
- Utils / fonctions : Comme dans le Frontend, en plusieurs fichiers pour les utils globaux, un seul fichier avec plusieurs méthodes lorsqu'ils sont localisés (pour éviter d'ajouter des sous-dossiers supplémentaires ?).
- Exceptions :
  - Dans la mesure du possible, les exceptions qui proviennent de l'infrastructure avant de passer par le domain, normalement dans un use case, devraient être converties en une domain exception. Ce qui permet de conserver les exceptions infrastructure séparées de exception domain.
  - `ControllersExceptionHandler` ne gère nominativement que les exceptions domain.
   - Pour les exceptions infrastructure qui remontent jusqu'au `ControllersExceptionHandler`, cela signifie qu'elles sont non-gérées/non-transformées et sont donc des erreurs internes => 5xx. `ControllersExceptionHandler` les gère via un "catch all".

Ce qui donnerait :

```txt
├── config # All configs, both for domain & infrastructure.
│   └── FooConfig.kt
├── domain
│   ├── entities
│   │   ├── foo
│   │   │   └── Foo.kt
│   │   └── Utils.kt # Example for entities-dedicated utils, all functions in the same file.
│   ├── exceptions # Only domain exceptions.
│   │       └── FooException.kt
│   ├── filters
│   │       └── FooFilter.kt
│   ├── mappers
│   │       └── FooMapper.kt
│   ├── repositories
│   │   └── (FooRepository
│   └── use_cases
│       └── foo
│           ├── dtos
│           │   └── FooDto.kt
│           └── CreateOrUpdateFoo.kt # Include methods suffixed by API version if necessary.
├── infrastructure
│   ├── api
│   │   ├── adapters
│   │   │   ├── bff
│   │   │   │   └── foo
│   │   │   │       ├── CreateOrUpdateFooDataInput.kt
│   │   │   │       └── FooDataOutput.kt
│   │   │   └── publicapi
│   │   └── endpoints
│   │       ├── bff
│   │       │   ├── FooController,kt
│   │       │   └── BarController.kt # Include methods suffixed by API version if necessary.
│   │       ├── publicapi
│   │       └── ControllersExceptionHandler.kt # Handle domain exceptions, catch-all infra exceptions.
│   ├── database
│   │   ├── models
│   │   │   └── FooModel.kt
│   │   ├── queries
│   │   │   └── FooQueryRepository.kt
│   │   └── repositories
│   │       └── JpaFooRepository.kt
│   ├── exceptions # Only infrastructure exceptions.
│   │       └── FooException.kt
│   └── monitorenv/monitorfish/rapportnav
└── utils # Global utils, one file per function.
    └── GlobalFooer.kt
```

## Frontend

### Structure et nommage des fichiers

```txt
├── components/                                   # Components shared between multiple features.
|   ├── ProjectComponent.tsx
├── features/
|   ├── Menu/
|   |   ├── components/
|   |   |   ├── MainWindowRightMenu/
|   |   |   |   ├── index.tsx
|   |   |   ├── SideWindowMenu/
|   |   |   |   ├── index.tsx                     # Import `ProjectComponent.tsx`.
|   └── Vessel/
|       ├── components/
|       |   ├── VesselButton.tsx
|       |   ├── VesselAdministrationTable/
|       |   |   ├── Row
|       |   |   |   ├── constants.ts
|       |   |   |   ├── Label.tsx
|       |   |   |   ├── index.tsx                 # Import `ProjectComponent.tsx` & `VesselButton.tsx`.
|       |   |   ├── index.tsx
|       |   ├── VesselListDialog/
|       |   |   ├── Item
|       |   |   |   ├── constants.ts
|       |   |   |   ├── index.tsx                 # Import `VesselButton.tsx`.
|       |   |   ├── index.tsx
```

_Générateur d'arbre utilisé : https://www.text-tree-generator.com._