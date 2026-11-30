# Contexto para Claude

## Qué es este proyecto
Inteligencia Prenatal: app móvil Expo / React Native (Expo 54, React Native 0.81) para seguir el embarazo con IA y sincronizar recomendaciones con el médico. Datos en Supabase.

## Comandos
- Instalar: `npm install`
- Correr: `npm start` (o `npm run android`, `npm run ios`, `npm run web`)
- Tests: `npm test` (Jest)

## Layout
- `App.tsx` — punto de entrada.
- `src/` — `screens/`, `components/`, `services/`, `data/`, `context/`, `hooks/`, `locales/`, `security/`, `types/`.
- `docs/` — seguridad y scripts de automatización.

## Convenciones
- Español e inglés en todo texto visible, por `src/locales/`.
- Reglas de desarrollo en `DIRECTRICES_DE_DESARROLLO.md`; tareas en `TAREAS.md` y `FUNCIONALIDADES_PENDIENTES.md`.

## Advertencias
- `.env` tiene la URL y la clave pública de Supabase; no se versiona. Plantilla en `.env.example`.
- Datos de salud: nada de datos reales de pacientes en ejemplos ni tests.
