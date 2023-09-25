## File Structure

```txt
src/
  api/
    alert/
      alert.ts              # API Calls for Alert (perfect reflection of the Backend API)
      types.ts              # API Types for Alert (perfect reflection of the Backend API types)
    index.ts                # API Calls Index for all APIs (useful to namespace API calls from Redux Slices)
  domain/
    shared_slices/
      alert/
        index.ts            # Redux Slice for Alert
        types.ts            # Redux Types for Alert
    use_cases/
      alert/
        index.ts            # Redux Actions for Alert
        utils.ts            # Specific Utilities for Alert (e.g. mappers, transformers)
  features/
    backoffice/
      AlertEditor/
        index.tsx           # Alert Editor Component
        types.ts            # Alert Editor Component Types
      AlertList/
        index.tsx           # Alert List Component
        types.ts            # Alert List Component Types
  ui/
    ...                     # Shared UI Components
  utils/
    ...                     # Shared Utilities
  types.ts                  # Shared Types
```


```txt
├── components/ # ???
|   ├── ProjectComponent.tsx # ???
├── features/
|   ├── Menu/
|   |   ├── components/
|   |   |   ├── MainWindowRightMenu/
|   |   |   |   ├── index.tsx
|   |   |   ├── SideWindowMenu/
|   |   |   |   ├── index.tsx # importe `ProjectComponent.tsx`
|   ├── Vessel/
|   |   ├── components/
|   |   |   ├── VesselButton.tsx
|   |   |   ├── VesselAdministrationTable/
|   |   |   |   ├── Row
|   |   |   |   |   ├── constants.ts
|   |   |   |   |   ├── Label.tsx
|   |   |   |   |   ├── index.tsx # importe `ProjectComponent.tsx` & `VesselButton.tsx`
|   |   |   |   ├── index.tsx
|   |   |   ├── VesselListDialog/
|   |   |   |   ├── Item
|   |   |   |   |   ├── constants.ts
|   |   |   |   |   ├── index.tsx # importe `VesselButton.tsx`
|   |   |   |   ├── index.tsx
```

## Code Example

The goal of this code example is to cover all kind of tricky cases we can meet in Monitorfish/env.

### `src/api/alert/alert.ts`

```ts
/**
 * Get one pending alert
 *
 * @throws {@link ApiError}
 */
export async function getPendingAlert(): Promise<PendingAlert> {
  try {
    return await ky.get(`/bff/v1/alerts/${id}`).json<PendingAlert[]>()
  } catch (err) {
    throw new ApiError(GET_PENDING_ALERT_ERROR, err)
  }
}

/**
 * Get a list of pending alerts
 *
 * @throws {@link ApiError}
 */
export async function getPendingAlertList(): Promise<PendingAlert[]> {
  try {
    return await ky.get('/bff/v1/alerts').json<PendingAlert[]>()
  } catch (err) {
    throw new ApiError(GET_PENDING_ALERT_LIST_ERROR, err)
  }
}

/**
 * Create one pending alert
 *
 * @throws {@link ApiError}
 */
export async function createPendingAlertAsSilencedAlert(data: Partial<PendingAlert>): Promise<void> {
  try {
    await ky.post(`/bff/v1/alerts/silenced`, {
      json: data
    })
    }).json<SilencedAlert[]>()
  } catch (err) {
    throw new ApiError(UDPATE_PENDING_ALERT_ERROR, err)
  }
}

/**
 * Update one pending alert
 *
 * @throws {@link ApiError}
 */
export async function updatePendingAlertAsSilencedAlert(id: string, data: Partial<PendingAlert>): Promise<void> {
  try {
    await ky.put(`/bff/v1/alerts/silenced/${id}`, {
      json: data
    })
    }).json<SilencedAlert[]>()
  } catch (err) {
    throw new ApiError(UDPATE_PENDING_ALERT_ERROR, err)
  }
}

/**
 * Update one pending alert to a silenced one
 *
 * @throws {@link ApiError}
 */
export async function updatePendingAlertAsSilencedAlert(id: string): Promise<void> {
  try {
    return await ky.get('/bff/v1/alerts/silenced').json<SilencedAlert[]>()
  } catch (err) {
    throw new ApiError(UDPATE_PENDING_ALERT_AS_SILENCED_ALERT_ERROR, err)
  }
}

/**
 * Get one silenced alert
 *
 * @throws {@link ApiError}
 */
export async function getSilencedAlert(): Promise<SilencedAlert> {
  try {
    return await ky.get(`/bff/v1/alerts/silenced/${id}`).json<SilencedAlert[]>()
  } catch (err) {
    throw new ApiError(GET_SILENCED_ALERT_ERROR, err)
  }
}

/**
 * Get a list of silenced alerts
 *
 * @throws {@link ApiError}
 */
export async function getSilencedAlertList(): Promise<SilencedAlert[]> {
  try {
    return await ky.get('/bff/v1/alerts/silenced').json<SilencedAlert[]>()
  } catch (err) {
    throw new ApiError(GET_SILENCED_ALERT_LIST_ERROR, err)
  }
}

/**
 * Delete one silenced alert
 *
 * @throws {@link ApiError}
 */
export async function deleteSilencedAlert(id: string): Promise<void> {
  try {
    await ky.delete(`/bff/v1/alerts/silenced/${id}`)
  } catch (err) {
    throw new ApiError(DELETE_SILENCED_ALERT_ERROR, err)
  }
}
```

### `src/api/alert/types.ts`

```ts
export type PendingAlert {
  ...
}

export type SilencedAlert {
  ...
}
```

### `src/api/index.ts`

```ts
import * as alert from './alert'

export {
  alert
}
```

### `src/shared_slices/alert/index.ts`

```ts
const INITIAL_STATE: AlertState = {
  pendingAlerts: []
  draftedPendingAlert: undefined
  editedPendingAlert: undefined
  checkedPendingAlertIds: []
  checkedSilencedAlertIds: []
  focusedPendingAlertId: undefined
  focusedSilencedAlertId: undefined
  isFocusedPendingAlertVesselSelected: boolean
  silencedAlerts: []
}
```

### `src/shared_slices/alert/type.ts`

```ts
export type AlertState = {
  pendingAlerts: PendingAlert[]
  draftedPendingAlert: Partial<PendingAlert> | undefined // Could represent a new pending alert partial data
  editedPendingAlert: Partial<PendingAlert> | undefined // Could represent an edited pending alert new partial data
  checkedPendingAlertIds: string[]
  checkedSilencedAlertIds: string[]
  focusedPendingAlertId: string | undefined
  focusedSilencedAlertId: string | undefined
  isFocusedPendingAlertVesselSelected: boolean
  silencedAlerts: SilencedAlert[]
}
```

### `src/use_cases/alert/index.ts`

```ts
...
```

### `src/use_cases/alert/utils.ts`

```ts
...
```

### `src/use_cases/alert/index.ts`

```ts
...
```
