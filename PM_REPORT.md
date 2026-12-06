# Pollux — PM_REPORT

**Actualizado:** 2026-09-25 por el PM de Pollux · levantamiento en modo solo lectura (sin commit, push ni deploy).
**Producto:** Pollux, la app B2B para navieras y crew managers. Prod: `pb-pollux` en `pollux-app-507503`. Local: `localhost:4001`.

## Resumen en una línea
El dev cerró **toda su cola** el 2026-09-16 (notas 34, 34.1, 35 y 36). **Nadie revisó esas cuatro entregas**, y el trabajo sigue **sin commitear**. Desde entonces no hubo más actividad: el dev no está trabado, está esperando que el PM le dé una orden.

## Git (medido hoy)
- `main` local = `origin/main` según las refs locales. **No pude comprobar el remoto en vivo:** `git fetch` devuelve "Repository not found" porque la cuenta de gh activa no es RichoX-Hub.
- Último commit que toca Pollux: `3d595471` (2026-09-15, E-1 embarques). Ese build está en producción de **Castor** (rev 00029), **no en la de Pollux**.
- **Sin commitear en Pollux:** 23 archivos modificados (+1844/−160) y 7 sin trackear (pantallas de admin Embarques/Detalle, `NotificationBell` ×2, `ForgotPassword`/`ResetPassword`, `CLAUDE.md`). Son E-2 y E-3, las mitades de E-4 y las notas 34 a 36. **Es la única copia que existe.**
- `Project_Manager.md` §3 está desactualizado: dice "0 archivos trackeados", pero hoy hay 1553.

## Hecho
| Nota | Qué | Verificación |
|---|---|---|
| 36 | La tabla del admin se cortaba: arreglado en las **7 pantallas** (Companies, Compliance, Documents, Embarkations, Fleet, Relationships, Seafarers). El sidebar se colapsa bajo 1024px y el logo dice "Pollux". | ✅ PM, en código: las 7 tienen `overflow-x-auto` y `AdminShell` tiene `w-14 lg:w-60`. **Falta la prueba visual en el navegador.** |
| 34.1 | `getCrewDocs()` ya no fabrica certificados: el código se borró, no se ocultó. | Según el dev. Sin revisión del PM. |
| 34 | Mitad de E-4: badge "en revisión" en la vista de empresa, con su endpoint. | Según el dev. Sin revisión del PM. |
| 31–33 | E-3: campanita de empresa y de admin con acuse de lectura. Gate de admin. | Aprobado por el PM (75). |

## A medias / abierto
1. **Datos fabricados en la SPA de empresa (nota 35), sin tocar:**
   - 🔴 `MetaPreview.js` inventa buques y navieras en el perfil del marino, junto al badge real.
   - 🟠 "My Files" simula que sube el archivo: solo lo guarda en `localStorage` y le confirma al usuario algo que no pasó.
   - 🟠 El calendario mezcla eventos inventados con los reales y no hay forma de distinguirlos.
2. **Las dos copias del backend divergen:** 11 archivos distintos entre `pollux/backend` y `castor/backend` (auth, company, admin, documents, config, seeds, drive, entre otros). Se incumple la regla §4.
3. **Verificación visual pendiente:** los checklists de E-2 (nota 32) y de la 78 siguen aparcados. El dev no tiene navegador.
4. **Bug de `.gcloudignore`/`.dockerignore`** encontrado en Castor (nota 91 del lado de Castor): el mismo problema existe hoy en Pollux.
5. **Cola vieja del 04-sep todavía abierta:** #7 (`Dockerfile.prod` reproduce prod), #11 (fallback de rol en `RegisterModal`).

## Bloqueado
- **Cualquier redeploy de `pb-pollux`:** hacen falta el gate local de Rick en `:4001` (R6) y la verificación de `Dockerfile.prod` (#7).
- **Dominio `pollux-app.com`:** espera a que se replique el procedimiento de Castor, que ya está cerrado (notas 83/84 de Castor).

## Decisiones que necesitan a Rick
1. **Commit del trabajo sin commitear**, para que deje de existir una sola copia. ¿Se autoriza?
2. **Prioridad de la nota 35:** ¿se eliminan ya los datos fabricados (MetaPreview, My Files, Calendario) o antes va el dominio y el deploy?
3. **Backend duplicado:** ¿se sincronizan ahora las dos copias o se extrae un paquete común? (Es el #9, abierto desde el 04-sep.)
4. **Gate visual:** Rick tiene que probar en `localhost:4001/admin` a 744px y a ancho completo para cerrar la nota 36 y E-2.
5. **gh:** para ver el remoto hay que ejecutar `gh auth switch --user RichoX-Hub`.
