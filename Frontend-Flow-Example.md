## File Structure

```txt
src/
  api/
    alert/
      alert.ts                          # API Calls for Alert
      types.ts                          # API Types for Alert
  domain/
    shared_slices/
      alert/
        index.ts                          # Redux Slice for Alert
        types.ts                          # Redux Types for Alert
    use_cases/
      alert/
        index.ts                          # Redux Actions Cases for Alert
  features/
    backoffice/
      AlertEditor/
        index.tsx                       # Alert Editor Component
        types.ts                        # Alert Editor Component Types
      AlertList/
        index.tsx                       # Alert List Component
        types.ts                        # Alert List Component Types
```
