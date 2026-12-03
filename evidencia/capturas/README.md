# Capturas · Entregable 4

Tomadas el 3 de diciembre de 2026 siguiendo [`GUION-CAPTURAS-E4.md`](../GUION-CAPTURAS-E4.md).

**Entorno:** MongoDB 7 en Docker (`docker compose up -d`), el back con `RATE_LIMIT_MAX=5 npm run dev` y el front con `cd web && npm run dev`. Las capturas de navegador se tomaron con Chrome a 1440 px de ancho (la 4b a 390 px) y escala 2×.

**Capturas de terminal:** la 1, 2, 9 y 10 son la salida real de cada comando, renderizada como ventana de terminal. El texto completo está en [`jest-final-e4.txt`](../jest-final-e4.txt), [`demo2-salida-e4.txt`](../demo2-salida-e4.txt) y [`jest-f4-verbose-e4.txt`](../jest-f4-verbose-e4.txt).

| # | Archivo | Qué muestra | Sección sugerida del reporte |
|---|---|---|---|
| 1 | `01-build.png` | `npm run build` (`tsc -p tsconfig.build.json`) termina sin errores | 16 · Resultados / reproducibilidad |
| 2 | `02-test.png` | `npm test` con Jest: 11 suites y 122 pruebas en verde (120 + 2 de la política de sobretiempo) | 16 · Resultados de Jest |
| 3 | `03-bandeja.png` | Bandeja: «Tu carga» (3 abiertas, 7 pasos, 3 h 25 min) y planificador con 45 min | 17 · Evidencias (features 5 y plan) |
| 4a | `04a-detalle-1440.png` | Detalle con 1 de 3 pasos hecho, estado «En curso» y «Faltan unos 50 min» | 17 · Evidencias (feature 4) |
| 4b | `04b-detalle-390.png` | El mismo detalle a 390 px, sin scroll horizontal | 17 · Evidencias (responsive) |
| 5 | `05-entregar-409.png` | «Marcar como entregada» con pasos pendientes: el 409 «Faltan 2 paso(s) por completar» | 11 · Reglas de negocio / 12 · Manejo de errores |
| 6 | `06-entregada.png` | Todos los pasos hechos y estado «Entregada». Solo queda «Eliminar» y aparece «Esta actividad está cerrada: ya no se puede editar.» | 11 · Reglas de negocio |
| 7a | `07a-confirmar-eliminar.png` | Confirmación antes de eliminar | 17 · Evidencias (feature 4) |
| 7b | `07b-bandeja-sin-actividad.png` | Al recargar, la bandeja ya no muestra la actividad eliminada | 17 · Persistencia |
| 7c | `07c-url-vieja-404.png` | La URL vieja muestra «Esa actividad no existe.» (la API respondió 404) | 12 · Manejo de errores / persistencia |
| 8 | `08-login-429.png` | 6 logins fallidos: «Demasiados intentos. Intenta de nuevo en 15 minuto(s).» | 12 · Manejo de errores (feature 6) |
| 9 | `09-demo2-borrar-y-429.png` | `npm run demo2`, bloques 8 (DELETE 204 y luego GET 404) y 9 (cinco 401 y el 429 con `Retry-After`) | 9 · Flujos / 10 · API |
| 10 | `10-jest-feature4.png` | Las pruebas de la feature 4 en modo verbose, con sus IDs HP/ER/ED: 48 pasan | 14–15 · Casos de prueba |
| 11 | `11-plan-sobretiempo.png` | Política de sobretiempo (retroalimentación del E2): con 20 min y un primer paso de 90, el plan lo propone como arranque y avisa en color de advertencia que excede por 1 h 10 min y conviene dividirlo. La API responde `overBudget: true, overMin: 70` | 11 · Reglas de negocio / retroalimentación del E2 |

Los datos que aparecen (materias, actividades y el usuario `jimena.demo+…@example.com`) son de ejemplo y se crearon solo para estas capturas.
