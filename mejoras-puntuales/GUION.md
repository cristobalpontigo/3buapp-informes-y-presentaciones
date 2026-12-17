# Guion de exposición · Mejoras al programa
### 3Buapp · Siete mejoras puntuales de operación y confianza — y cómo las implementamos
**Asignatura:** Proyecto Integrado (TIHV43) · INACAP Santiago Sur
**Duración:** ~10 minutos + preguntas
**Láminas:** 10 (`index.html` en esta carpeta) · visor con cronómetro y filtro: `guion.html`
**Expositores:** Diego (láminas 01–03) y Ale (láminas 04–10)

---

## Roles y tiempos

| # | Expositor | Tema | Láminas | Tiempo |
|---|---|---|---|---|
| 1 | Diego | Apertura, mapa de mejoras y Reportes para corredoras (ya mejorado) | 01 – 03 | ~3:00 |
| 2 | Ale | Filtros, Panel, calificaciones recuperables, aprobar desde la web, auditoría, acceso y cierre | 04 – 10 | ~6:30 |

**Tiempos sugeridos por lámina (referencia de ensayo):** 01 → 0:20 · 02 → 0:50 · 03 → 1:20 · 04 → 1:00 · 05 → 1:00 · 06 → 0:55 · 07 → 0:50 · 08 → 1:00 · 09 → 0:50 · 10 → 0:45.

Regla para ambos: las láminas tienen poco texto a propósito. Primero la idea en palabras simples y después se señala la tarjeta que la respalda. Lo que está en cursiva es acción, no se lee al público.

---

## Diego · Láminas 01–03

### 01 · Portada · ~0:20
> "Buenas tardes. Somos Diego y Ale, y hoy presentamos siete mejoras puntuales para 3Buapp. Cada una dice qué cambia, por qué importa y cómo la vamos a implementar. Una de ellas ya está hecha y verificada."

### 02 · Mapa de mejoras · ~0:50
> "Este es el mapa de las siete mejoras. Cinco sirven a la operación diaria: reportes, filtros, panel, calificaciones recuperables y aprobar desde la web. Dos sirven a la confianza y la seguridad: la auditoría legible y recuperar el acceso sin soporte.
>
> La primera, Reportes para corredoras, ya está implementada y verificada con las once cuentas del sistema. El resto son propuestas acotadas, cada una con su criterio de aceptación. Empezamos por las dos que exigen menos esfuerzo y tienen efecto más inmediato: los filtros y el panel."

### 03 · Reportes para corredoras (ya mejorado) · ~1:20
> "La primera mejora ya es realidad. Reportes antes mostraba solo cinco cifras generales y dos descargas: no decía de qué corredora era cada carga, qué fila había fallado ni por qué se rechazó. Para revisar un archivo con error había que descargar el CSV y cruzar a mano.
>
> Ahora cada corredora ve su resumen con tasa de error, la tabla «Por corredora», el registro de cargas con estado y motivo de rechazo, y los errores por fila agrupados por carga, con enlace directo desde Cargas. Los CSV también quedaron ampliados: cargas, errores y calificaciones con columna de corredora.
>
> Lo verificamos con las once cuentas: cada corredora ve solo lo suyo —por ejemplo, Andes con 5 cargas y 13 errores— y el supervisor y el administrador ven las tres corredoras con sus totales. Lo que no se ve, no se corrige; ahora se ve."

**Pase (Diego → Ale):**
> "Para continuar con la segunda mejora, los filtros, le paso la palabra a Ale."

---

## Ale · Láminas 04–10

### 04 · Filtros mínimos en Reportes · ~1:00
> "El registro de cargas y errores ya muestra todo lo que cada rol puede ver, pero sin filtros: en la vista global entran las tres corredoras y todas las cargas, y con más volumen la tabla, los totales y los errores dejan de ser legibles.
>
> Proponemos filtros mínimos: corredora —solo para supervisor y administrador—, estado y rango de fechas. El mismo filtro alimenta la pantalla, el resumen y los tres CSV; viaja en la URL para compartir o refrescar; y RLS sigue mandando: la corredora nunca puede pedir otra corredora.
>
> Criterio: elegir una corredora y un estado deja en pantalla y en CSV exactamente esas filas, y los totales del resumen coinciden con lo listado."

### 05 · Panel que dice qué hacer · ~1:00
> "El Panel muestra el flujo completo, un contador de pendientes y las últimas cargas, pero no cuáles están pendientes ni por qué se rechazó una carga: para eso hay que entrar a Cargas o a Reportes.
>
> Proponemos que el Panel muestre tareas y avisos: para el supervisor, una tarjeta de «Pendientes por aprobar» con enlace directo a cada carga; para el administrador, las solicitudes de ingreso pendientes; y para la corredora, avisos de cargas aprobadas o rechazadas con su motivo. Cada ítem enlaza a la carga o al error exacto en Reportes, y si no hay nada pendiente la tarjeta no se muestra.
>
> Criterio: cada rol ve en el Panel su siguiente acción con un solo clic, y un rechazo se entiende sin abrir otra pantalla."

### 06 · Calificaciones recuperables · ~0:55
> "Hoy, eliminar una calificación borra el registro físicamente: la auditoría guarda el antes y el después, pero recuperarla exige intervenir la base a mano. Un dato tributario no debería perderse por un clic equivocado.
>
> Proponemos eliminación lógica con motivo —quién, cuándo y por qué—, una papelera para supervisor y administrador con filtros, y un botón «Restaurar» que devuelve la calificación a la grilla vigente. Eliminar y restaurar también quedan registrados en la auditoría.
>
> Criterio: eliminar y restaurar devuelve la calificación idéntica a la vista, y ambos movimientos aparecen en la auditoría con su motivo."

### 07 · Aprobar cargas desde la web · ~0:50
> "La web ya permite consultar, subir cargas y ver Reportes, pero aprobar o rechazar solo se hace en la app de escritorio: si el supervisor no la tiene instalada, el circuito se frena.
>
> Proponemos una bandeja de «Pendientes por aprobar» en la web, con las filas válidas y los errores de cada carga, y las acciones de aprobar o rechazar con motivo desde el navegador, conservando las reglas de la base: cuatro ojos, RLS, doble factor y auditoría. La app de escritorio sigue funcionando igual y ve el mismo resultado.
>
> Criterio: un supervisor aprueba o rechaza una carga desde el navegador y la app muestra el mismo estado, con el motivo en la auditoría."

### 08 · Auditoría legible por carga · ~1:00
> "La auditoría existe y es inalterable, pero hoy no responde quién cambió qué. Cada cambio genera un evento por fila y por campo: aprobar una carga de diez filas produce cientos de eventos; hoy hay más de diez mil quinientos eventos, equivalentes a doscientas once páginas de cincuenta. El actor de otras cuentas aparece como un código, y el filtro de acción solo ofrece Creó, Modificó y Eliminó.
>
> Proponemos agrupar por carga o transacción —«Carga CM-0012 aprobada por Camila Soto · 15 filas grabadas · 5 con error»— con detalle desplegable; mostrar el nombre del actor en todas las cuentas; agregar filtros útiles como Aprobación, Rechazo y Aprobar ingreso; y usar los últimos siete días por defecto, con enlace directo desde cada carga.
>
> Criterio: revisar una aprobación completa —quién, cuándo, cuántas filas y con qué motivo— entra en una sola pantalla."

### 09 · Recuperar el acceso sin soporte · ~0:50
> "Hoy la contraseña inicial de una cuenta nueva es el dominio del correo, por ejemplo nuam.cl. La web ya obliga a cambiarla en el primer ingreso, pero hasta entonces cualquiera que conozca el correo puede entrar con esa clave y enrolar su propio autenticador. Y si alguien olvida su contraseña no hay forma de recuperarla desde la web: hay que pedirle a soporte.
>
> Proponemos generar una clave inicial aleatoria, mostrada una sola vez al administrador que crea la cuenta, y agregar «Olvidé mi contraseña» con un enlace por correo de un solo uso y vencimiento. Se mantienen el cambio obligatorio en el primer ingreso, el mínimo de doce caracteres y el segundo factor.
>
> Criterio: nadie puede entrar con el dominio del correo, y una cuenta puede recuperar su acceso sola con el segundo factor obligatorio."

### 10 · Cierre · ~0:45
> "Para cerrar: las siete mejoras son acotadas, cada una tiene su criterio de aceptación y ninguna cambia el circuito de carga y aprobación. Empezamos por filtros y panel —esfuerzo bajo y efecto inmediato— y después continuamos módulo por módulo: papelera, aprobación web, auditoría y acceso.
>
> Gracias. Quedamos atentos a sus preguntas."

---

## Preguntas probables

**¿Por qué empezar por 02, 03 y 07?** Porque combinan esfuerzo bajo con efecto inmediato: los filtros completan lo que Reportes ya hace, el panel muestra qué hacer sin buscar, y la clave inicial aleatoria más el correo de recuperación cierran el hueco más sensible sin tocar el circuito de cargas.

**¿Por qué la auditoría de una aprobación ocupa tantas páginas?** Porque se registra un evento por cada fila y cada campo que cambia. Agrupar por carga y mostrar el nombre del actor reduce la revisión a una sola pantalla.

**¿La web ya no obliga a cambiar la clave inicial?** Sí: la obliga a cambiar en el primer ingreso, después del segundo paso. El problema es la ventana previa: hasta ese momento la clave es el dominio del correo y quien conozca el correo puede entrar y enrolar su autenticador. Por eso proponemos una clave inicial aleatoria.

**¿Qué pasa si alguien pierde el acceso?** Con «Olvidé mi contraseña», la misma persona recibe un enlace de un solo uso y define una contraseña nueva; el segundo factor sigue siendo obligatorio.

**¿Una corredora puede ver datos de otra corredora?** No. RLS en la base filtra por corredora en las dos apps; los filtros propuestos operan siempre dentro de lo que cada rol ya puede ver.

**¿La web y la app de escritorio comparten las mismas reglas?** Sí. Las reglas de negocio viven en la base (funciones SQL y RLS) y el TypeScript compartido se copia del repo web y se verifica con `verificar:compartido`.

**¿Cómo sabremos que una mejora quedó bien?** Cada lámina tiene un criterio de aceptación verificable: que lo que se ve en pantalla coincida con lo que sale en el CSV, que un rechazo se vea en el Panel, que eliminar y restaurar devuelva la calificación idéntica.