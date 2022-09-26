## File Structure

```txt
src/
  api/
    alert/
      alert.ts              # API Calls for Alert (perfect reflection of the Backend API)
      types.ts              # API Types for Alert (perfect reflection of the Backend API types)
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
