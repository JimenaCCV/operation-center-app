# Guion sencillo del video · todo en la app (unos 2 min 30 s)

Todo se graba en el navegador, en http://localhost:5173. Para enseñar las peticiones a la API se usa la pestaña **Network** (Red) de DevTools, en el mismo navegador.

## Antes de grabar (5 min)

1. **La app tiene que estar corriendo.** Si no lo está: abre Docker Desktop, corre `docker compose up -d` y `npm run dev` en la raíz del repo, y `cd web && npm run dev` en otra terminal.
2. **Abre Chrome** en http://localhost:5173. Si ya hay una sesión abierta, presiona **Salir**.
3. **Abre DevTools** con `Cmd + Option + I`, ve a la pestaña **Network** y elige el filtro **Fetch/XHR** para que solo salgan las peticiones a la API. Acomoda DevTools abajo o a la derecha para que se vea la app.
4. **Ten a la mano la cuenta de demo**, que ya tiene 2 actividades:
   - Correo: `demo@example.com`
   - Contraseña: `demo12345`
5. **Graba la pantalla** con `Cmd + Shift + 5` → «Grabar parte de la pantalla», o con QuickTime. Pon el zoom del navegador en 110–125 % (`Cmd +`) para que se lea en YouTube.

**Tip:** en Network, al hacer clic en una petición se ve su **Status** (200, 409…). La pestaña **Response** muestra lo que contestó la API y **Payload** lo que se envió.

## Escenas

| # | Tiempo | Qué haces en la pantalla | Qué dices |
|---|---|---|---|
| 1 | 0:00–0:15 | Muestra la pantalla de login | «Hola, somos Jimena y Emiliano. Este es Centro de Operaciones AI: una API para estudiantes con muchas entregas. Guarda tus actividades con sus pasos y te dice qué hacer con el tiempo que tienes. Le hicimos esta interfaz web para probarla.» |
| 2 | 0:15–0:35 | Escribe el correo y la contraseña y presiona **Entrar**. En Network, haz clic en la petición `login` y muestra el Status **200** y en Response el `token` | «Para entrar, la app manda una petición POST a /api/auth/login con el correo y la contraseña. La API revisa la contraseña, que está guardada cifrada con bcrypt, y responde 200 con un token JWT. Ese token viaja en todas las peticiones que siguen; sin él, la API responde 401.» |
| 3 | 0:35–0:55 | En la bandeja, señala el panel **Tu carga** y luego elige **45 min** en «¿Cuánto tiempo tienes hoy?». En Network, muestra las peticiones `summary` y `plan?minutes=45` | «Esta es la bandeja. "Tu carga" viene de GET /api/summary: cuántas actividades tengo abiertas, cuántos pasos me faltan y cuánto tiempo suman. Si le digo que tengo 45 minutos, la app pide GET /api/plan y la API arma una sesión con los pasos más urgentes que caben en ese tiempo.» |
| 4 | 0:55–1:20 | Presiona **Nueva actividad**. Llena: título «Reporte final TDS», materia «TDS» y una fecha de mañana. Agrega 3 pasos: «Arquitectura» 30, «Resultados de Jest» 20, «Conclusiones» 20. Presiona **Crear actividad**. En Network, abre la petición `activities` (POST): Status **201** | «Ahora creo una actividad con tres pasos. La app manda POST /api/activities. La API valida los datos, la guarda en MongoDB y responde 201 Created. Calcula sola el estado, "pendiente", y los minutos que faltan: 70.» |
| 5 | 1:20–1:45 | En el detalle, presiona **Marcar como entregada**. Aparece en rojo «Faltan 3 paso(s) por completar». En Network, abre la petición (PATCH): Status **409** y el mensaje en Response | «¿Qué pasa si intento entregarla sin terminar? La app manda un PATCH con el estado "entregada" y la API responde 409 Conflict: faltan tres pasos. Es una regla de negocio: no se puede entregar una actividad con pasos pendientes. La revisa el servidor, no la página, así que aplica para cualquier cliente.» |
| 6 | 1:45–2:05 | Marca las 3 casillas de los pasos, una por una. Señala que el estado cambia a **En curso** y luego a **Lista para entregar**, y que la barra se llena | «Marco los pasos. Cada casilla es un PATCH al paso. La API recalcula el estado: en curso y después lista para entregar, y los minutos pendientes bajan a cero.» |
| 7 | 2:05–2:20 | Presiona otra vez **Marcar como entregada**. Ahora dice «Entregada» y «Esta actividad está cerrada: ya no se puede editar.». En Network: Status **200** | «Ahora el mismo PATCH responde 200: la actividad queda entregada y cerrada. Ya no se puede editar.» |
| 8 | 2:20–2:35 | Presiona **Hoy** para volver a la bandeja. El panel «Tu carga» ya cambió | «Si regreso a la bandeja, el resumen ya cambió, porque todo se guarda en MongoDB. Todo esto está probado con Jest: 120 pruebas, todas en verde. Gracias.» |

## Si algo sale mal mientras grabas

- **«Demasiados intentos»** al entrar: el login se bloquea tras varios intentos fallidos. Reinicia el back (`Ctrl + C` y otra vez `npm run dev`) y vuelve a intentar.
- **La bandeja sale vacía o la cuenta no existe**: entra a «Registrarme» y crea una cuenta nueva. Antes de grabar, crea 1 o 2 actividades para que el resumen tenga números.
- **Te equivocas al hablar**: no pasa nada. Pausa y repite la escena; luego recortas en iMovie o en el editor de YouTube.

## Qué pide la rúbrica y en qué escena aparece

| Lo que pide el enunciado | Escena |
|---|---|
| Funcionamiento del proyecto | 1, 3, 8 |
| Flujo principal de la API | 4 → 5 → 6 → 7 |
| Cómo se realiza una petición | 2, 4, 5 (Network: método, ruta y datos enviados) |
| Qué pasa internamente o cómo responde la API | 2 (bcrypt, JWT), 4 (validación y MongoDB), 5 (regla de negocio y 409) |
| Demostración funcional de resultados | 7, 8 |
