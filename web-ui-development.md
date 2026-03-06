# Web UI Development

The NUI is built with React + TypeScript + Vite + Tailwind CSS.

## Project Structure

```
web/
  src/
    components/
      App.tsx              -- Main application component
    hooks/
      useNuiEvent.ts       -- Hook for listening to NUI messages
      useCharacters.ts     -- Character data hook
      currentCharIndex.ts  -- Current selected character index
    slices/
      charactersSlice.ts   -- Character state management
      configSlice.ts       -- Config state
      localeSlice.ts       -- Localization state
    providers/
      VisibilityProvider.tsx -- Controls NUI visibility
    utils/
      fetchNui.ts          -- Fetch wrapper for NUI callbacks
      debugData.ts         -- Debug data for browser development
    store.ts               -- Redux/Zustand store
  build/                   -- Production build (served to game)
```

## Building the UI

```bash
cd web
npm install
npm run build
```

The build output goes to `web/build/` which is served by the fxmanifest.
