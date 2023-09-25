## Global Structure

```txt
├── components/                                          # Components shared between multiple features but only in this project.
|   ├── ProjectComponent.tsx
├── features/
|   ├── Menu/
|   |   ├── components/
|   |   |   ├── MainWindowRightMenu/
|   |   |   |   ├── index.tsx
|   |   |   ├── SideWindowMenu/
|   |   |   |   ├── index.tsx                            # Import `ProjectComponent.tsx`
|   └── Vessel/
|       ├── components/
|       |   ├── VesselButton.tsx
|       |   ├── VesselAdministrationTable/
|       |   |   ├── Row
|       |   |   |   ├── constants.ts
|       |   |   |   ├── Label.tsx
|       |   |   |   ├── index.tsx                        # Import `ProjectComponent.tsx` & `VesselButton.tsx`
|       |   |   ├── index.tsx
|       |   ├── VesselListDialog/
|       |   |   ├── Item
|       |   |   |   ├── constants.ts
|       |   |   |   ├── index.tsx                        # Import `VesselButton.tsx`
|       |   |   ├── index.tsx
```