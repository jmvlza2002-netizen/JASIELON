
# Cosechadores - Demo (Mock Firebase)

Proyecto demo listo para abrir en Visual Studio Code.

Características:
- React + Vite + TypeScript + Tailwind
- Módulos: Dashboard, Inventario, Maquinaria, Calendario, Clima (simulado), Reportes
- Demo en modo *mock* (no necesita claves Firebase). Si quieres conectar Firebase, añade tus variables en `.env`.

## Uso rápido
1. Descomprime la carpeta.
2. En la terminal, ejecuta:
   ```bash
   npm install
   npm run dev
   ```
3. Abre http://localhost:5173

## Notas
- El proyecto incluye una implementación de demo que usa `localStorage` cuando no encuentra variables de entorno de Firebase.
- Para conectar Firebase: crea proyecto en Firebase y añade las variables en un archivo `.env` con `VITE_FIREBASE_*`.
