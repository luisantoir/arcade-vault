# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Idioma

**Todo en este proyecto se hace en español.** Esto aplica a:
- Las respuestas y los mensajes al usuario.
- Los prompts y los informes de los subagentes (Agent, Workflow): el prompt de cada agente se escribe en español y se le pide que responda en español.
- Las specs, la documentación, los comentarios de código, los mensajes de commit y las descripciones de PR.
- El texto visible en la interfaz de la aplicación.

Los identificadores de código (variables, funciones, componentes) y las APIs de librerías siguen las convenciones habituales en inglés.

## Proyecto

Arcade Vault es una plataforma para jugar online y competir por la mayor cantidad de puntos. Está en fase de esqueleto: en `app/` solo existe por ahora la plantilla inicial de Create Next App.

El trabajo sigue **Spec Driven Design** con los skills `/spec` (escribir una spec) y `/spec-impl` (implementar una spec) de `Klerith/fernando-skills`. Se instalan con `npx skills@latest add Klerith/fernando-skills`. Hay que escribir la spec antes de implementar una funcionalidad.

## Skills 
Usa siempre /frontend-desing, cuando quieras hacer diseños html

## Comandos

```bash
npm run dev      # next dev (Turbopack)
npm run build    # next build
npm run start    # sirve el build de producción
npm run lint     # eslint (config flat, next core-web-vitals + typescript)
npx tsc --noEmit # comprobación de tipos
```

Todavía no hay ningún runner de tests configurado.

## Stack y configuración no evidente

- **Next.js 16.5 (solo App Router), React 19.3, TypeScript estricto, Tailwind CSS v4.** Esta versión de Next.js es más reciente que tus datos de entrenamiento. Consulta `node_modules/next/dist/docs/` (`app/`, `architecture/`, `index.md`, `llms.txt`) antes de usar cualquier API de Next.
- `next.config.ts` activa `cacheComponents: true` y `partialPrefetching: true`. La caché es opcional mediante `"use cache"`, y los datos dinámicos tienen que ir dentro de límites `<Suspense>`. Lee la documentación sobre esto antes de escribir la obtención de datos.
- Tailwind funciona mediante una **regla de loader de Turbopack** (`@tailwindcss/turbopack` sobre `*.css`), no con PostCSS. No hay `postcss.config` ni `tailwind.config`. Los tokens del tema van en `app/globals.css`, dentro de `@theme inline`.
- Las props de rutas usan los tipos auxiliares generados globalmente (por ejemplo `LayoutProps<"/">` en `app/layout.tsx`) en lugar de interfaces de props escritas a mano.
- El alias `@/*` apunta a la raíz del repositorio.
- `experimental.agentFeedback` está activado. `next dev` reescribe `AGENTS.md`, así que haz commit de ese archivo junto con tu trabajo (ver AGENTS.md).
