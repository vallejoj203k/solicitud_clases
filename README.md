# Reservas de clases — Running & Spinning

App web full-stack para reservar puesto en clases de gimnasio. Mobile-first: desde la
pantalla principal una reserva son **3 toques** (horario → puesto → confirmar), y entrando
por la disciplina, 4.

- **Cliente**: sin registro ni contraseña. Elige disciplina, día en un calendario, horario,
  puesto en un mapa tipo cine/avión, deja nombre y teléfono la primera vez y listo. Recibe un código + QR para el
  check-in en recepción y puede agregar la clase a su calendario (`.ics`).
- **Administrador**: entra con contraseña desde el candado de la pantalla principal.
  Resumen del día, gestión de horarios, lista de inscritos por clase, registro manual de
  pagos, reporte exportable a CSV e historial de clientes.

---

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | React 18 + Vite + TailwindCSS + React Router + TanStack Query |
| Backend | Node.js + Express (API REST) |
| Base de datos | PostgreSQL |
| ORM | Prisma |
| Auth | JWT (roles `CLIENTE` y `ADMIN`) |

Monorepo con npm workspaces: `client/` y `server/` tienen su propio `package.json` y se
instalan con un solo `npm install` desde la raíz.

---

## Puesta en marcha local

Requisitos: Node 20+ y un PostgreSQL accesible.

```bash
git clone <repo> && cd solicitud_clases
npm install                    # instala client + server y genera el Prisma Client

cp .env.example .env           # y edita DATABASE_URL
npm run db:migrate             # crea las tablas y los índices
npm run db:seed                # datos de prueba (clases, horarios, reservas)

npm run dev                    # API en :4000 y frontend en :5173
```

Abre <http://localhost:5173>.

**Credenciales del admin sembradas** (configurables en `.env`):

| Usuario | Contraseña |
| --- | --- |
| `3001234567` | `admin123` |

> El seed **borra todos los datos** antes de sembrar. Es para desarrollo, no lo corras en
> producción con datos reales.

### Scripts

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | API + frontend en paralelo |
| `npm run build` | Compila el frontend y genera el Prisma Client |
| `npm start` | Aplica migraciones pendientes y arranca el servidor (producción) |
| `npm run db:migrate` | Crea/aplica migraciones en desarrollo |
| `npm run db:deploy` | Aplica migraciones existentes (producción) |
| `npm run db:seed` | Reinicia y siembra datos de prueba |
| `npm run db:reset` | Borra la base, re-migra y siembra |
| `npm run db:studio` | Prisma Studio |
| `npm run admin:listar` | Muestra los administradores que existen en la base |
| `npm run admin:crear -- --telefono <tel> --password "<clave>"` | Crea un admin o le cambia la contraseña |
| `node server/scripts/admin.mjs revisar-puestos` | Busca reservas cuyo puesto ya no existe en su salón |
| `node server/scripts/admin.mjs revisar-nombres` | Busca personas distintas colapsadas bajo un mismo teléfono |
| `npm run db:backup` | Copia comprimida de la base en `respaldos/` (requiere `pg_dump`) |

> El `.env` vive en la raíz para compartirlo entre `client` y `server`. Como el CLI de
> Prisma solo busca el `.env` junto al schema, los scripts de base de datos pasan por
> `server/scripts/prisma.mjs`, que carga la configuración y luego delega en `prisma`.

---

## Modelo de datos

```
Usuario     id, nombre, telefono (único), email?, rol(CLIENTE|ADMIN), passwordHash?, notas
TipoClase   id, slug, nombre, descripcion, color, icono, layoutPuestos(JSON), precioCop, orden, activo
Instructor  id, nombre, foto?, activo
Clase       id, tipoClaseId, instructorId?, inicioEn(UTC), duracionMin, cupoMaximo,
            precioCop, layoutOverride(JSON)?, puestosBloqueados[], estado(ACTIVA|CANCELADA), notas
Reserva     id, codigo(único), claseId, usuarioId, puestoCodigo,
            estado(PENDIENTE_PAGO|CONFIRMADA|CANCELADA|EXPIRADA|ASISTIO|NO_SHOW),
            expiraEn?, avisoPagoEn?, notasPago?, nombreInvitado?,
            estadoPago(PENDIENTE|PAGADO|RECHAZADO), montoCop, metodoPago?, pagoRef?,
            pagoPayload?, pagoActualizadoEn?, creadoEn, canceladoEn?
Cancion       id, titulo, artista?, videoId(único)?, canal?, duracionSeg?, miniatura?,
              momento?, deLaCasa, activa, bloqueadaEn?, creadoEn
PedidoMusica  id, cancionId, claseId?, usuarioId?, dispositivoId?, nombre?, turno,
              estado(EN_FILA|SONANDO|SONO), creadoEn, sonoEn?
              (único parcial: cancionId donde estado IN (EN_FILA, SONANDO))
BusquedaYoutube id, texto(único, normalizado), resultado(Json), creadoEn
```

### No hay tabla `Puesto`

El mapa de puestos vive como JSON en `TipoClase.layoutPuestos` y la ocupación **se deriva
de las reservas activas**. Las razones:

1. **Una sola fuente de verdad.** Una columna `Puesto.estado = 'ocupado'` puede
   desincronizarse de la tabla `Reserva`; derivarla hace imposible esa inconsistencia.
2. **Menos filas.** No se generan 24 registros por cada clase creada.
3. **Sigue siendo flexible.** `Clase.puestosBloqueados` cubre "la bici B3 está dañada hoy",
   y `Clase.layoutOverride` cubre "esta clase se dicta en el salón grande".

Si más adelante hace falta metadata por puesto individual (precio distinto por fila, por
ejemplo), se puede añadir al JSON del layout sin migrar datos.

### Formato del layout

```jsonc
{
  "titulo": "TARIMA · INSTRUCTOR",     // rótulo que se dibuja arriba del mapa
  "numeracion": "porFila",             // "porFila" → A1, A2…  |  "continua" → 1, 2, 3…
  "pasilloDespuesDeCol": 3,            // separador visual entre la columna 3 y la 4
  "filas": [
    { "label": "A", "puestos": 6, "nota": "Primera fila" },
    { "label": "B", "puestos": 6, "offset": 1 }   // offset = columnas vacías al inicio
  ]
}
```

Los salones actuales: **Spinning** 18 bicicletas en 6 columnas × 3 filas (`A1`…`C6`) y
**Running** 6 trotadoras en 3 columnas × 2 filas (`1`…`6`). Se definen en
`server/src/config/catalogoInicial.js`; cambiarlos en una base que ya existe requiere una
migración de datos (ver `migrations/*_salon_real` y `*_salon_transpuesto`), porque el
bootstrap de arranque solo inserta lo que falta y nunca sobrescribe.

Cuando el cambio altera el **conjunto de códigos** —como al trasponer el salón de
Spinning, donde `A1`…`F3` pasa a ser `A1`…`C6`— la migración tiene que mover las reservas
o la mitad quedarían apuntando a un puesto inexistente. La transposición se hace en dos
pasos con un prefijo temporal: el índice único parcial de puesto activo se evalúa fila a
fila, y un intercambio directo (`A2`→`B1` mientras `B1`→`A2`) chocaría consigo mismo a
mitad de camino.

Al crear una clase, el campo **Cupo** se rellena solo con el tamaño del salón (18 o 6) y
se puede bajar; no se puede subir por encima del salón (`422 CUPO_EXCEDE_LAYOUT`).

El layout describe el **salón completo**; `Clase.cupoMaximo` decide cuántos de esos
puestos se ponen a la venta en cada clase. El mapa dibuja exactamente `cupoMaximo`
puestos: si el salón tiene 12 trotadoras y la clase abre 6, se ven 6 cuadros, no 12 con
la mitad apagada. Los ya reservados se muestran siempre y los bloqueados aparecen
marcados sin consumir cupo (ver `puestosEnJuego` en `disponibilidad.service.js`). La API
rechaza con `409 PUESTO_FUERA_DE_CUPO` un puesto que no esté entre los ofrecidos.

El componente `MapaPuestos` **no interpreta este JSON**: el servidor lo expande
(`server/src/utils/layout.js`) y envía las filas con el código y el estado de cada puesto
ya resueltos. Añadir un salón con otra distribución es cambiar el JSON, sin tocar código
del frontend. Para previsualizar un layout: `POST /api/admin/layouts/preview`.

---

## Concurrencia: dos personas tocando el mismo puesto

Hay dos candados, a propósito:

1. **Lock de fila sobre la clase.** `crearReserva` abre una transacción y hace
   `SELECT id FROM "Clase" WHERE id = $1 FOR UPDATE`. Eso serializa las reservas *de esa
   misma clase*, de modo que el conteo de cupo no queda obsoleto entre el `SELECT` y el
   `INSERT`. Reservas de clases distintas no se bloquean entre sí.

2. **Índice único parcial en Postgres** (`prisma/migrations/*_indice_puesto_unico`):

   ```sql
   CREATE UNIQUE INDEX "reserva_puesto_activo_unico"
     ON "Reserva" ("claseId", "puestoCodigo")
     WHERE "estado" <> 'CANCELADA';
   ```

   Es la línea de defensa real: aunque alguien escriba por fuera del servicio, la base
   rechaza el duplicado. Prisma reporta `P2002` y el middleware lo traduce a
   `409 PUESTO_OCUPADO`; el frontend refresca el mapa y muestra el puesto ya tomado.
   El `WHERE` hace que cancelar una reserva libere el puesto automáticamente.

Verificado con 10 peticiones simultáneas al mismo puesto: 1 × `201`, 9 × `409`, una sola
fila en la base.

---

## Operación

**El formulario se pide siempre.** Aunque el aparato ya tenga sesión de cliente, cada
reserva vuelve a pedir nombre, teléfono y la autorización de datos. Recordarlos ahorraba
escribir, pero en el caso real del gimnasio salía caro: la tablet del mostrador —o el
celular que se le pasa a un amigo— reservaba a nombre de quien lo hubiera usado antes.

Quien resuelve la identidad es el **teléfono**: `upsertCliente` busca por él, así que
volver a reservar con el mismo número reutiliza a la misma persona sin duplicarla, y si
escribe el nombre distinto se le respeta el nuevo. El dispositivo sigue guardando el
**token** —hace falta para ver y cancelar sin contraseña— pero ya no el nombre.

**Recuperar una reserva.** El cliente no tiene contraseña: su sesión vive en el navegador.
En `/recuperar` la recupera con **código + teléfono**. Se piden los dos a propósito: con el
teléfono solo se podrían enumerar números y ver quién va a qué clase; con el código solo,
bastaría con ver el QR de otra persona.

**Check-in.** `/admin/recepcion` abre con la agenda: todas las clases de la más cercana a
la más lejana (desde una hora atrás, para que la que está en curso no desaparezca),
agrupadas por día y marcadas con «En curso». Al abrir una clase se ve el mapa del salón con
los puestos reservados; tocando uno se despliega la ficha de quien lo reservó —nombre,
teléfono, código, estado y pago— y desde ahí se marca asistencia y se cobra en efectivo.
Arriba sigue la búsqueda por código, teléfono o nombre, con las mismas dos acciones, para
quien llega con su QR.

**Precios.** Hay dos y conviene no confundirlos. El de la **disciplina**
(`TipoClase.precioCop`) es la plantilla: el precio con el que nace cada clase nueva. Se
cambia en `/admin/clases`, en la tarjeta «Precio por disciplina», y el cliente nunca lo ve.
El de la **clase** (`Clase.precioCop`) es el que se cobra de verdad, se edita en el
formulario de esa clase y es el único que se le muestra al cliente: al abrir la clase,
junto al mapa de puestos, y otra vez en la confirmación. La pantalla principal **no anuncia
ningún precio**, precisamente porque cada clase puede tener el suyo y un número solo en la
portada terminaba contradiciendo lo que después se cobraba. Al subir el precio de una disciplina se ofrece aplicarlo a las clases ya
programadas: solo alcanza a las futuras que aún tenían el precio anterior, nunca a las que
ya pasaron —su precio es parte del historial de pagos— ni a las que tengan un precio propio,
que se cuentan aparte para que una promoción no desaparezca sin avisar.

**Varios puestos por persona.** Una pareja va junta y paga una sola: la misma persona
puede tomar hasta `MAX_PUESTOS_POR_PERSONA` puestos en una clase (4 por defecto). Cada
puesto es **una reserva independiente**, con su código y su pago —el tope existe para que
nadie acapare el salón—. Desde la pantalla de éxito, «Reservar otro puesto en esta clase»
lleva directo al mapa sin volver a pedir los datos, y pregunta el nombre del acompañante:
sin eso recepción vería el mismo nombre repetido y no sabría a quién está recibiendo. Ese
nombre es opcional y aparece en la ficha del puesto, en la lista de inscritos, en la
búsqueda y en el CSV, en la columna «Quién asiste».

**La agenda del mostrador mira 7 días, pero nunca dice que no hay clases.** Si en esa
ventana no hay ninguna, Recepción muestra las siguientes que existan con un aviso que lo
explica. Antes respondía «No hay clases programadas» mientras el calendario y la app del
cliente mostraban clases de dentro de dos semanas, y eso parecía que los datos estuvieran
rotos cuando solo eran dos horizontes distintos.

**Calendario del cliente.** Tras elegir disciplina, `/reservar/:slug` muestra un calendario
del mes en vez del carrusel de siete días: con la programación repartida en varias semanas,
el carrusel obligaba a arrastrar a ciegas para descubrir si había clase el jueves siguiente.
Los días sin clase no se pueden tocar, los que sí llevan un punto del color de la disciplina
y al entrar se preselecciona el primer día con cupo, así que en el caso normal no cuesta un
toque de más. La rejilla se arma con aritmética en UTC —construirla con fechas locales corre
un día en cuanto el navegador está en otra zona horaria que el gimnasio— y vive en
`components/CalendarioDias.jsx`.

**Calendario de clases.** `/admin/clases` abre en un calendario del mes con las clases de
cada día —en escritorio con sus horas, en el teléfono con un punto por disciplina y el
conteo—. Al tocar un día se elige disciplina (si ese día solo hay una, se salta el paso) y
después la clase, que abre el **mismo salón que usa Recepción**: tocando un puesto ocupado
sale quién lo reservó y se puede marcar asistencia o cobrar ahí mismo. Esa vista vive en
`components/SalonClase.jsx` justamente para que las dos pantallas compartan código. La
pestaña **Lista** es la de siempre: crear, editar, cancelar y borrar.

**Las reservas por la app abren en una fecha.** `RESERVAS_DESDE` (por defecto `2026-08-24`)
marca desde cuándo un CLIENTE puede tomar puesto. Las clases anteriores se siguen viendo, con
sus horarios, pero no se pueden reservar: sus cupos estaban repartidos en papel cuando el
gimnasio pasó su horario al software, y dejar reservar encima habría vendido dos veces la
misma bici.

- En el **inicio**, cada tarjeta de disciplina lo anuncia: «Reservas desde el 24 de agosto en
  adelante» **mientras esa fecha no haya llegado** (`lib/apertura.js`, `avisoApertura`). El
  día que llega, el aviso se apaga solo: no hace falta tocar Railway. Antes se mostraba con
  solo que `RESERVAS_DESDE` estuviera configurado, sin mirar la fecha de hoy, así que seguía
  diciendo "reservas desde el 24" el 24 mismo -y cualquier día después, para siempre, salvo
  que alguien recordara borrar la variable.
- En **reservar**, los días anteriores muestran sus horarios apagados y un aviso que remite a
  recepción.
- El servidor lo rechaza igual con `409 RESERVAS_NO_ABIERTAS`, aunque alguien llame la API
  directamente. Esta parte SÍ compara contra la fecha de cada clase, no contra la de hoy, y
  no necesitó ningún cambio: una clase del 24 de agosto en adelante ya era reservable ese
  mismo día, aunque el aviso de la pantalla no se enterara.
- **Recepción no tiene ese muro**: `crearReserva({ porAdmin: true })` se lo salta, que es
  justo para lo que existe.

Vacío = sin restricción, y sin aviso. Dejar `RESERVAS_DESDE` puesto para siempre tras la
fecha no es un problema: una vez pasado ese día, ni el aviso ni el bloqueo de reservas vuelven
a aparecer.

**Reservar desde recepción.** En la vista de la clase, **«Agregar reserva»** pide nombre,
apellido y un puesto de los libres, y lo da en el acto. Es la vía para quien llega al
mostrador, quien llama, y sobre todo para las clases anteriores a la fecha de apertura. Los
puestos se eligen de una rejilla y no de un desplegable: recepción está mirando el salón y
piensa en «la bici del fondo», no en un código de una lista de dieciocho.

**Reservar varias de una vez.** Llega alguien al mostrador y pide «los martes y jueves a las
6, por dos meses»: son dieciséis reservas, y hacerlas de a una en el mapa de puestos es media
hora. Desde el calendario, «Reservar varias» pide nombre, disciplina, días de la semana, hora
y rango de fechas, y **enseña el plan antes de crear nada** (`simular: true`): cuántas entran,
cuántas están llenas y en cuáles ya tiene puesto.

Tres decisiones que importan:

- **Una sola persona para todas.** El cliente se resuelve una vez y se le pasa su `usuarioId` a
  cada reserva. Dejando que cada una creara el suyo —que es lo que hace `crearReserva` sin
  teléfono— quedarían dieciséis clientes distintos con el mismo nombre.
- **El mismo puesto siempre que se pueda.** En spinning la gente se acostumbra a su bici: se
  intenta el de la clase anterior (o el `puestoPreferido`) y donde esté ocupado se toma otro
  libre en vez de fallar.
- **No se para en el primer hueco.** Una clase llena, o una donde ya tiene puesto, se salta y
  se informa; las demás se reservan igual. Rendirse entera por una llena obligaría a recepción
  a adivinar el rango.

Los días y las horas se filtran en memoria por la misma razón que en el borrado por rango:
`inicioEn` está en UTC y el gimnasio opera en `America/Bogota`.

**Borrar un rango.** Un lote semanal deja treinta clases y borrarlas de a una es absurdo,
así que el calendario tiene «Borrar rango»: fechas, disciplina opcional, **horarios**
opcionales y una **simulación** que dice en números qué va a pasar antes de tocar nada
(`simular: true`). Las que tengan reservas confirmadas o pagos no se borran nunca; se ofrece
cancelarlas, que las saca de la vista del cliente sin perder el registro.

El filtro de **horarios** evita el todo o nada: «borra los de las 6:00 de esta semana» sin
llevarse por delante los de la tarde. Sin ninguno marcado entran todos, que es como se
comportaba antes. Las horas que se ofrecen son las que **de verdad existen** en el rango
elegido, cada una con cuántas clases tiene —así se ve de un vistazo que filtrar por las 6:00
son 5 clases y no 30—, y una que deja de existir al mover las fechas se descarta sola: si se
quedara marcada, el filtro no coincidiría con nada y parecería que el borrado falló.

El filtro por hora se aplica **en memoria**, no en la consulta. `inicioEn` está en UTC y el
gimnasio opera en `America/Bogota`, así que «las 06:00» no es una franja fija de la columna;
sobre las clases de un rango —decenas, no miles— comparar la hora local ya calculada es más
simple y no puede desalinearse con lo que el administrador ve en pantalla, que sale de ese
mismo `horaLocal`.

**Nombre y apellido, en dos cajas y los dos obligatorios.** Con una sola caja la gente
escribe «Laura» a secas y en recepción hay tres Lauras. Se guardan juntos en `Usuario.nombre`
—una sola columna; partirla no aporta nada—, pero pedirlos por separado obliga a escribir el
apellido.

**Si ya hay un puesto a ese nombre en la clase, se avisa antes de agendar.** El servidor
compara el nombre del **asistente** (el del acompañante si lo hay, si no el de quien reserva)
contra los puestos ocupados de esa clase, ignorando tildes y mayúsculas, y responde
`409 YA_TIENES_RESERVA` diciendo en qué puesto está. La pantalla lo enseña como pregunta con
dos salidas —«Sí, agendar igual» / «No, cancelar»—, no como error.

**Se avisa, no se prohíbe**: repetir puede ser a propósito —apartar el puesto de al lado para
alguien— pero casi siempre es que se olvidó de que ya había reservado, sobre todo desde la
tablet del mostrador, donde cada quien escribe su nombre de cero. Al insistir, la reserva
viaja con `confirmarDuplicado: true` y entra. La comprobación es **por clase**: la misma
persona en otra clase no dispara nada.

**El teléfono ya no se pide.** El gimnasio no lo usa, y exigirlo salía caro: recepción
escribía un número de relleno igual para todos y, como el teléfono era la identidad, todas
esas personas acababan siendo el mismo cliente con el último nombre tecleado. Ahora el
formulario pide **solo el nombre** y la autorización de datos.

Sin teléfono, **cada reserva crea su propia persona**. No se agrupa por nombre a propósito:
dos «Juan Pérez» distintos acabarían siendo el mismo, que es exactamente el fallo que se
está corrigiendo. El precio es que un cliente habitual sale varias veces en la lista de
Clientes; a cambio, es imposible que dos desconocidos se fundan en uno.

`Usuario.telefono` pasa a ser nullable y **mantiene el índice único**: en Postgres varios
NULL no chocan entre sí, así que sigue impidiendo dos cuentas con el mismo número sin
estorbar a las que no tienen ninguno. Los admin sí necesitan uno para entrar, pero eso lo
exige la aplicación, no la columna.

**Recuperar una reserva** acepta el código más el **nombre o el teléfono** (sin distinguir
tildes ni mayúsculas). Antes solo valía el teléfono, y desde este cambio la mayoría de
reservas no tienen ninguno. El código solo no basta, a propósito.

**Cancelar también vale con el nombre.** Hasta ahora hacía falta la sesión del dispositivo, y
eso dejaba fuera a quien reservó en la tablet del mostrador o en el celular de un amigo: la
sesión se quedaba en aquel aparato. Ahora, desde la pantalla de la reserva, se escribe el
nombre con el que se reservó y el puesto se suelta. El nombre por sí solo no abre nada —hay
que estar en la página de esa reserva, o sea tener su código— y se compara ignorando tildes y
mayúsculas, porque nadie escribe su propio nombre dos veces igual.

El plazo es de **8 horas** antes del inicio (`HORAS_LIMITE_CANCELACION`, antes 2): da margen
a revender el puesto de una clase de la mañana avisando la noche anterior. Pasado ese punto
la pantalla ni siquiera ofrece el botón —explica el plazo y remite a recepción—, y el
servidor lo rechaza igual con `409 FUERA_DE_PLAZO`. El admin no tiene límite. Un puesto
apartado y **sin pagar** se suelta siempre, sin plazo: no hay nada que devolver y retenerlo
solo le quita el cupo a quien sí va a pagar.

**El teléfono era la identidad, y eso tuvo un filo.** `upsertCliente` hace un upsert sobre
`Usuario.telefono`, que es único. Si dos personas distintas entran con el mismo número —lo
típico al pasar al software reservas que estaban en papel, poniendo un número de relleno
porque el gimnasio no lo pide— **quedan colgando del mismo cliente**, y como el upsert
respeta el nombre nuevo que se escriba, cada reserva pisa el nombre de la anterior: al final
todos los puestos muestran el último nombre tecleado. Además, a partir del quinto puesto la
reserva se rechaza con `409 TOPE_POR_PERSONA`, porque para el sistema es una sola persona
acaparando.

`node server/scripts/admin.mjs revisar-nombres` diagnostica eso sin tocar nada. La señal que
busca es **misma persona + misma clase**: veinte reservas repartidas en veinte clases es un
cliente fiel, pero cuatro puestos en la clase del martes a las 6 son cuatro personas bajo un
mismo número. Informa también de si las reservas traen `nombreInvitado`, que es el único
sitio donde el nombre real de cada asistente sobrevive.

Cuando pasa, lo que se pierde son los **nombres**; la clase, el puesto y el **orden**
(`Reserva.creadoEn`) quedan intactos. Por eso **no hay que rehacer nada**: en la vista de la
clase, cada inscrito lleva un botón *editar* que corrige de quién es ese puesto
(`PATCH /api/admin/reservas/:id/asistente`), y **«Corregir nombres en lote»** deja pegar la
lista entera —un nombre por línea, en el orden en que se agregaron— para arreglar veinte
puestos de una vez (`PATCH /api/admin/clases/:id/asistentes`).

El emparejado **se ve antes de guardar**: cada línea con su puesto y el nombre que tenía.
Las parejas las decide la pantalla y viajan explícitas; el servidor no reparte por su
cuenta, porque equivocarse en el reparto sería repetir el problema que se está arreglando.
Se aplica en una transacción: o entran todas o ninguna.

El nombre se escribe en `Reserva.nombreInvitado` y **no** en `Usuario.nombre`, a propósito:
tocar el usuario volvería a arrastrar a todas las demás reservas que comparten ese teléfono,
que es justo el problema de origen. Así cada puesto lleva su nombre y son independientes.
Guardar con Enter, cancelar con Escape —son veinte puestos seguidos—, y vaciar el campo
devuelve el puesto al nombre de la cuenta.

**Las canceladas se ven en el panel, no en la app.** `listarClases` filtra por `ACTIVA`
salvo que se le pase `incluirCanceladas`, que solo hace la ruta del admin. Antes el panel
tampoco las veía, y como el botón «Eliminar» solo aparecía para las canceladas, borrar una
clase era imposible: al cancelarla desaparecía de la lista.

**Borrar una clase.** Lo que impide borrarla es el **historial**, no que existan filas:
se niega si tiene reservas confirmadas o con pago registrado (`409 CLASE_CON_HISTORIAL`) y
en ese caso lo correcto es cancelarla, que deja de verse para los clientes. Las canceladas,
expiradas y las que nunca se pagaron se van con la clase. Una clase activa **sin inscritos**
—la típica creada a la hora equivocada— se borra directo, sin tener que cancelarla primero.

**Plazo de cancelación.** El cliente cancela por su cuenta hasta `HORAS_LIMITE_CANCELACION`
horas antes (2 por defecto); después la app se lo dice y no le ofrece el botón. El
administrador puede cancelar siempre.

**Correos.** Confirmación (con el `.ics` adjunto) y aviso de cancelación. Si no hay
`SMTP_*` configurado, el servicio se apaga solo y avisa en los logs; nada más se rompe. Un
correo que falla nunca tumba una reserva.

**Habeas data (Ley 1581).** El formulario exige marcar la autorización antes de guardar
datos de alguien nuevo; queda sellada con fecha en `Usuario.aceptoDatosEn`. El texto está
en `/privacidad` y se alimenta de `GIMNASIO_NOMBRE`, `GIMNASIO_DIRECCION` y
`GIMNASIO_CONTACTO`.

**Respaldos.** Railway hace los suyos según el plan; `npm run db:backup` genera una copia
propia. Restaurar: `gunzip -c respaldos/ARCHIVO.sql.gz | psql "$DATABASE_URL"`.

---

## Tienda

**Catálogo informativo, no una tienda en línea.** `/tienda` muestra los productos que el
gimnasio vende en el mostrador (suplementos, snacks) con foto, descripción y precio -sin
categoría, ficha nutricional ni insignias: solo lo esencial para reconocer el producto y
saber cuánto cuesta-. No hay carrito, pago ni control de inventario: quien quiera comprar
lo hace en persona, ahí mismo. La tarjeta de la tienda aparece en el inicio para
**cualquiera**, no solo en la tablet del salón (a diferencia de Música).

El admin gestiona el catálogo completo en `/admin/tienda`: crear, editar, ocultar (sin
borrar) y borrar productos, con foto, nombre, descripción y precio.

**Mientras haya 4 productos o menos, el catálogo no se desplaza**: la rejilla se reparte
el alto disponible igual que el inicio (ver `Home.jsx`). Con 5 o más, encoger las
tarjetas ya no tiene sentido y la pantalla vuelve a ser una página normal, con scroll.

**La foto va embebida, sin bucket externo.** El navegador la reduce a máximo 1000px de
lado con `canvas` y la convierte a `image/webp` en base64
(`client/src/lib/imagen.js`), y esa cadena `data:image/webp;base64,...` se guarda
directo en `Producto.foto`. Es una simplicidad deliberada para un catálogo pequeño: nada
de credenciales de un servicio de imágenes ni de rutas de subida de archivos. Por eso el
límite del body de Express subió de 256kb a 2mb (`server/src/index.js`): una foto
codificada en base64 pesa más que el archivo original.

---

## Conteo de repeticiones con cámara

**El QR de la máquina lleva al conteo.** Cada ejercicio tiene su dirección
(`/ejercicio/sentadilla`, la del rack de sentadilla libre) y su código QR, que se imprime
desde `/admin/ejercicios` (solo en la barra lateral del computador) y se pega en la
máquina. La persona lo escanea, pone el celular vertical en el soporte, de lado a ella y
con el cuerpo entero en la imagen, toca **Empezar** y hace su serie. Al terminar ve:
«Total de repeticiones 10 · 8 bien hechas · 2 mal hechas», cuáles fallaron y por qué, y
uno o dos consejos. Puede hacer otra serie y ve las anteriores debajo.

**La cámara, sin recorte.** No se pide resolución ni proporción: lo que el celular da por
defecto (4:3) es el sensor entero, y pedir 16:9 recortaba los lados en muchos teléfonos.
Se quita el zoom si la cámara arranca con un poco, y el video se muestra entero
(`object-contain`), sin recortarlo para llenar la pantalla: lo que se ve es lo que analiza.

**Todo pasa en el celular.** La postura la detecta MediaPipe Pose Landmarker (Apache 2.0)
en el navegador; el motor (WebAssembly) y el modelo `lite` se sirven desde la propia app
(`client/public/ejercicio/pose_landmarker_lite.task` y los `.wasm` del paquete
`@mediapipe/tasks-vision`). La primera vez descarga unos 10 MB (el `.wasm` viaja
comprimido); el video no se guarda ni se envía a ninguna parte. Necesita WebGL: si el
detector falla cuadro tras cuadro, la página lo dice en vez de quedarse muda.

**Cómo cuenta** (`client/src/ejercicio/sentadilla.ts`, lógica pura con pruebas sobre
poses sintéticas):

- Se puede filmar **de perfil o de frente**. Para medir basta ver de los hombros a los
  pies (de un lado de perfil, de los dos de frente): si la cabeza sale de cuadro en
  medio de la serie, sigue contando. Pero el detector de MediaPipe encuentra a la
  persona por la cabeza, así que al empezar tiene que verse entera (la cabeza puede
  quedar en el borde): sin cabeza, en las pruebas tardó ~30 s en encontrarla.
- Al empezar, de pie, se mide la vertical (sirve aunque el celular quede torcido) y el
  largo del muslo y del torso en la imagen.
- Todo se mide **en la imagen**, que es mucho más exacta que la profundidad 3D que
  estima el detector. **De perfil**, la pierna y el torso quedan en el plano de la foto y
  los ángulos se miden directo. **De frente**, el muslo y el torso se inclinan hacia la
  cámara y se ven más cortos: la profundidad sale de la altura de la cadera respecto a la
  rodilla, en proporción al largo del muslo de pie (con el celular a la altura de la
  rodilla, en el paralelo quedan a la misma altura), y la inclinación del torso, de
  cuánto se acortó. De frente se revisa además si las rodillas se cierran respecto a los
  tobillos. Los talones no se revisan: con el detector real, en el fondo de una
  sentadilla profunda el punto del talón «sube» unos 8 cm aunque el pie esté apoyado.
- Una repetición es de pie → baja → de pie, siguiendo el muslo (grados sobre la
  horizontal: ~85-90 de pie, 0 en el paralelo; de pie es ≥ 75). **Media sentadilla y
  cuarto de sentadilla cuentan** (como mal hechas): solo se ignora doblar apenas las
  rodillas (si el muslo no baja de 65°, como doblar la rodilla a ~150°).
- **Bien hecha** = el muslo llega al paralelo (≤ 10° sobre la horizontal: cadera a la
  altura de la rodilla), el torso no pasa de 60° y las rodillas no se cierran (de
  frente). La profundidad se juzga solo por el muslo: con las rodillas muy adelante la
  rodilla se cierra aunque la cadera quede alta. Bajar en menos de 0,6 s no la marca
  mala, pero suma el consejo de bajar con control. Los umbrales están en `UMBRALES`.
- Si se deja de ver a la persona en medio de una repetición (alguien se cruzó) y vuelve,
  la repetición cuenta. Si fue más de 1,5 s y no se la vio llegar al paralelo, sale como
  mal hecha por «no se vio completa» (no se sabe si bajó; con el consejo de alejarse); si
  se la vio llegar, vale. Si no vuelve en 6 s, esa no cuenta.
- **Con gente alrededor, sigue a una sola persona** (`client/src/ejercicio/seguimiento.ts`).
  El detector busca una persona y la «sigue» de un cuadro al otro: es rápido, estable en
  el fondo de la sentadilla y quien pasa por detrás no lo desvía. (Buscar varias personas
  a la vez lo obligaba a re-detectar a todos en cada cuadro: más lento y perdía a quien
  estaba muy agachado, y las repeticiones buenas salían como poca profundidad.) Al
  preparar se fija a la persona de pie y quieta 1 s frente a la cámara (quien camina no
  cuenta). Desde ahí cada cuadro se valida **por los pies**, que en una sentadilla no se
  mueven: vale si los tobillos están donde estaban y se ve del mismo tamaño (0,8 a 1,25
  veces su último tamaño, que se va actualizando porque de frente la tibia se ve más
  corta al bajar). Lo que no coincide es:
  - una **falla del detector** (el esqueleto está donde estaba la persona pero con los
    pies mal ubicados, pasa en el fondo de la sentadilla): se ignora ese cuadro;
  - **otra persona** (su cuerpo está en otro lado): el detector se pasó a ella. Se la tapa
    con un rectángulo negro en una copia del cuadro durante 1 s para que el detector la
    suelte y vuelva a encontrar a quien entrena. Si está encima de quien entrena
    (tapándola de verdad), no se la tapa: la pantalla dice «Alguien se cruzó: te espero».
  Las demás personas se dibujan en gris. Cada serie fija de nuevo (si cambia quien entrena).
- **Termina sola** si, después de al menos una repetición, la persona se queda de pie 10 s
  (contando solo mientras se la ve) o deja de verse 4 s (10 s si se ve a otras personas:
  alguien la está tapando), con cuenta regresiva, o con el botón **Terminar serie**. Con voz
  (se puede apagar) dice el número de cada repetición y, si salió mal, qué corregir
  («3, más abajo»). La pantalla no se apaga durante la serie.

Para sumar otro ejercicio: su entrada en `client/src/ejercicio/ejercicios.ts` (aparece
solo en `/admin/ejercicios` con su QR) y su analizador, como el de la sentadilla.

---

## Música

**La música suena de verdad, desde YouTube.** El cliente busca en todo YouTube desde su
teléfono, la canción entra a una fila y suena en **una sola pantalla**: la del gimnasio,
conectada a los parlantes. De los teléfonos no sale sonido —con veinte celulares sonando a
destiempo no habría clase—, y por eso «si ya hay una sonando, la tuya espera» tiene
sentido: hay un único sitio donde suena.

La app **no aloja ni descarga audio**. Guarda el id del video y lo pone con el reproductor
incrustado oficial de YouTube (IFrame Player API), que va con su publicidad y sus reglas.

### Las tres pantallas

| Quién | Dónde | Qué hace |
|---|---|---|
| Cliente | La tablet del salón (ver abajo) | Busca en YouTube, manda a la fila y vuelve al inicio de la tablet |
| Gimnasio | `/musica/reproductor` | **Suena aquí.** Se deja abierta todo el día |
| Recepción | `/admin/musica` | Canciones de la casa; `/admin/recepcion` → clase → Música para ver la fila |

### Pedir música es cosa del salón, no de casa

Pedir canciones **no se hace desde el teléfono de cada quien**. El gimnasio lo quiso así:
la música es de quien está en la clase, no de quien la programa desde el sofá.

Por eso hay **dos inicios**, que son el mismo componente (`Home`) con un `tablet` distinto:

| | Qué tiene |
|---|---|
| `/` — el público | Solo las disciplinas. Sin Música. |
| `/salon-…` — el de la tablet | Las disciplinas **y** Música. No está enlazado desde ninguna parte. |

La dirección secreta vive en `client/src/lib/tablet.js`, que es también donde se cambia.
`/musica` a secas ya no lleva a la pantalla de pedir: redirige al inicio público.

Al entrar a pedir sale **un aviso que tapa la pantalla** («Salsa solo los viernes») y hay
que cerrarlo con la X antes de poder buscar. **No se recuerda**: la tablet la usa una
persona distinta cada vez, y recordarlo significaría que solo lo lee quien la estrene ese
día. Como al pedir se vuelve al inicio de la tablet, la pantalla se monta de nuevo para
cada quien y el aviso vuelve a salir.

**Hasta dónde protege eso:** hasta donde protege no estar enlazada, y ni un paso más. Las
rutas del cliente viajan dentro del JavaScript que se le manda a todo el mundo, así que
quien se ponga a mirarlo la encuentra. Es suficiente para lo que hay en juego —lo peor que
pasa es que alguien pida una canción— y a cambio no le pone ninguna puerta a quien sí está
en el salón. Si algún día hiciera falta de verdad, la forma correcta no es una dirección
más larga: es un PIN.

### El reproductor

Va en el televisor o la tablet conectada a los parlantes. El flujo es:

1. quien abre la pantalla **elige la primera canción** buscando en YouTube,
2. de ahí en adelante **encadena sola con la música del gimnasio**,
3. si un cliente pide algo, entra **en cuanto termine** la que está sonando,
4. si hay varias pedidas van una tras otra, y al agotarse vuelve la automática.

Elegir la primera a mano no es un paso de más: los navegadores no dejan iniciar audio sin
un gesto de quien está delante, así que ese toque hace falta igual. Aprovecharlo para
escoger por dónde empieza es mejor que un botón que no elige nada.

**No hace falta que nadie pida nada** para que la pantalla funcione, y tampoco hace falta
que haya una clase en curso: los pedidos son un añadido, no el motor.

#### Nada de mezclas «RD»

El primer intento fue `loadPlaylist({list: 'RD'+videoId})` —la mezcla que YouTube arma
alrededor de un vídeo, literalmente «lo que YouTube encadena»—. **No funciona incrustado**:
el reproductor responde *«Se produjo un error»* y la música se para. Además, una mezcla
`RD` empieza siempre por el vídeo que la siembra, o sea que repetía la canción que acababa
de sonar.

Lo que sigue ahora sale de `GET /api/admin/musica/sugeridas`: el reproductor manda todo lo
que ya puso y el servidor le devuelve canciones del catálogo del gimnasio. Todo lo que sale
**ya pasó el filtro** de incrustable, no bloqueado y de duración razonable, y no cuesta
cuota: sale de la base de datos.

#### Solo suena la música del gimnasio

**YouTube no propone nada por su cuenta.** Las sugerencias salen únicamente de lo que hay
en `/admin/musica`: lo que se importó pegando enlaces o listas de YouTube, más las listas
de `YOUTUBE_LISTAS`. Antes se mezclaban el ranking de Colombia y el canal de lo que estaba
sonando y el resultado era que la pantalla ponía música que el gimnasio no había elegido:
se cargaban canciones propias y no se notaban por ningún lado.

Para que la lista no se vuelva monótona, cada tanda respeta un **tope de dos canciones por
artista**. Es una preferencia, no una regla: si con el tope no se llena la tanda —una lista
de un solo artista es una decisión válida del gimnasio— se completa sin él, dejando lo
variado arriba, que es lo que se ve y lo primero que suena.

Esto vale para lo **automático**. El buscador del panel sigue yendo a todo YouTube, y lo que
pide un cliente suena sea del catálogo o no: son decisiones de una persona, no de la máquina.

#### La pantalla no se puede quedar muda

Un salón en silencio es peor que una canción repetida, así que si con las exclusiones no
sale nada se afloja en vez de rendirse:

1. el catálogo del gimnasio sin nada de lo ya sonado;
2. lo mismo **aflojando** las exclusiones a las últimas cinco: cuando ya sonó la lista
   entera hay que repetir, y que sea lo más viejo y nunca lo que acaba de sonar;
3. el catálogo entero sin exclusiones, o sea la lista **dando la vuelta**.

Solo hay una excepción, la del primer día: si no hay **ni una** canción guardada, se tira
del ranking de YouTube para que la pantalla no arranque muda. En cuanto el gimnasio importa
su primera lista, ese camino deja de usarse.

Y si aun así no hay nada —sin internet y sin una sola canción guardada—, el reproductor
repite lo más antiguo de la sesión y sigue reintentando por detrás. Solo se queda quieto
si nunca ha sonado nada, y para eso está la pantalla de elegir la primera.

La lista de «ya sonadas» está **acotada a 120**: sin tope acabaría excluyendo el catálogo
entero y las sugerencias volverían vacías por su propia culpa.

#### Repetir está permitido

**No hay ninguna prohibición de repetir.** La hubo —una canción no podía volver a pedirse
hasta tres horas después de sonar— y el gimnasio pidió quitarla: si alguien la quiere oír
otra vez, ese es justo el punto.

Lo que queda es una **preferencia**: el reproductor manda las últimas 20 que puso para que
la automática varíe, y el servidor las respeta *si puede*. Si con ellas no le sale nada,
las afloja. Nunca bloquea.

El único freno que sí es una regla: la misma canción no puede estar **dos veces a la vez**
en la cola (`409 CANCION_YA_EN_COLA`, respaldado por un índice único parcial). Dos veces
seguidas la misma no es repetir, es un error.

> Las 20 recordadas eran 120. Con una lista propia de treinta canciones eso significaba
> excluir el catálogo entero en cada tanda y andar siempre por el camino de emergencia.

#### Lo que YouTube dice que se puede incrustar… y luego no

`videos.list` trae un campo `status.embeddable` y se filtra por él, pero **miente de forma
sistemática con los sellos grandes**: *Muerte en Hawaii* (Calle 13) o *Bandolero* (Don
Omar) dicen que sí y después el reproductor incrustado responde con el error **150** —«el
propietario no permite reproducirlo en otros sitios»—. El síntoma es una canción que se
salta sola.

No hay forma de saberlo por adelantado, así que **se aprende del primer intento**: cuando
el reproductor recibe un error 100, 101 o 150 avisa a `POST /api/admin/musica/no-suena`, la
canción queda marcada con la fecha (`Cancion.bloqueadaEn`) y a partir de ahí no se propone,
no se puede pedir (`422 CANCION_BLOQUEADA`) y sale de la cola si estaba esperando. En el
panel aparece con la insignia *«YouTube no la deja sonar fuera de su página»*, y la pantalla
del gimnasio lo dice en un aviso que se retira solo al minuto.

Se guarda la **fecha** y no un booleano porque YouTube cambia de opinión: así se puede
revisar cuál se cayó y cuándo. Los demás códigos de error (2, 5) son pasajeros y solo hacen
pasar a la siguiente.

**No se puede evitar, pero se arregla solo.** Lo que el sello bloquea es *su* vídeo, no la
canción: la misma suele estar subida por el canal «— Topic» que genera YouTube, como audio
oficial o en vivo, y esas versiones normalmente sí se dejan incrustar. Así que al marcar una,
el servidor **elige el reemplazo y lo instala sin preguntar**:

1. busca la canción por título y artista, descartando la que acaba de fallar y cualquiera
   que ya hubiera fallado antes —proponer un reemplazo que también se va a saltar sería peor
   que no proponer nada—;
2. guarda la primera en el catálogo y le pasa el sitio de la bloqueada: si era **de la casa**,
   la nueva también, o el hueco en la lista se quedaría sin tapar;
3. si la bloqueada estaba **pedida**, mueve ese pedido a la nueva. Conserva turno, hora y
   quién lo pidió: para esa persona no cambia nada salvo que ahora sí suena;
4. la pantalla la reproduce. Lo único que se ve es un aviso contando qué pasó, que se retira
   solo al minuto y no pide nada.

Nadie está delante de la pantalla a media clase, y ese es justo el punto: antes esto ofrecía
las alternativas y esperaba un toque que nunca llegaba.

**El reemplazo es optimista**, porque tampoco hay forma de saber si suena sin ponerlo. Si
falla, se vuelve a entrar por aquí, esa queda marcada también y se prueba la siguiente
versión, hasta `MAX_REEMPLAZOS` (3) sin que ninguna llegue a sonar; el contador vuelve a cero
en cuanto un vídeo arranca de verdad. Como cada vuelta descarta una versión, la cadena
termina.

La búsqueda cuesta 100 unidades de cuota, pero solo ocurre cuando una canción falla de
verdad, y una vez por canción: a partir de ahí queda marcada y no se vuelve a intentar.

> Ninguna de estas dos cosas hace sonar el vídeo bloqueado. Eso no se puede desde la app —lo
> decide el dueño del vídeo y lo hace cumplir YouTube en sus servidores—, y los métodos que
> «lo logran» se saltan los términos de YouTube. Aparte, la música en un local abierto al
> público se licencia por su cuenta (en Colombia, Sayco/Acinpro).

#### Qué hace avanzar la fila

Solo dos cosas, las dos explícitas: **la canción terminó**, o **falló**. El sondeo del
estado no decide nada, solo pinta la cola.

Cuando sí decidía, traía una foto de hasta diez segundos antes y adelantaba la fila de
más: el servidor daba por sonada la canción que acababa de empezar y saltaba a la
siguiente. Se pedían dos y sonaba una.

### La cuota es el límite real

La API de datos de YouTube da **10.000 unidades al día**: una búsqueda cuesta **100** (unas
100 búsquedas diarias para todo el gimnasio) y pedir los datos de hasta 50 vídeos por su
enlace cuesta **1**. De ahí tres decisiones:

- **la búsqueda se dispara al enviar, nunca al teclear** —buscar mientras se escribe
  agotaría la cuota en una tarde—;
- **primero se mira en casa**: el catálogo local (todo lo importado y todo lo que alguien
  pidió alguna vez) no cuesta nada y va delante de lo de YouTube, así que las canciones
  que se piden a menudo terminan saliendo gratis;
- los resultados se **guardan en la base** (`BusquedaYoutube`, 30 días) además de en
  memoria, así que «bad bunny» se paga una sola vez;
- el catálogo que se ve al abrir sale de **listas de reproducción** (`YOUTUBE_LISTAS`), no
  de búsquedas, y la carga masiva va **por enlaces**, no por títulos: pegar 50 títulos
  costaría media cuota diaria; pegar 50 enlaces cuesta 1 unidad.

Buscar exige sesión de cliente, justamente para que la cuota no se la gaste cualquiera
desde internet.

**Por qué la caché está en la base y no solo en memoria.** Estaba solo en un `Map` del
proceso, y en Railway cada despliegue arranca un proceso nuevo y la vaciaba: en un día de
cambios no llegaba a servir de nada y la cuota se gastaba igual. El gimnasio se quedó una
tarde sin poder pedir música por eso.

**Y cuando la cuota se acaba de verdad**, `/api/musica/buscar` no falla: responde
`{ resultados, sinCuota: true }` con lo que haya en el catálogo local y la pantalla lo
avisa. Ojo con el motivo que manda Google: el tope diario de búsquedas llega como
`rateLimitExceeded`, no como `quotaExceeded`, y por no contemplarlo salía en pantalla el
texto crudo en inglés («Quota exceeded for quota metric 'Search Queries'…»).

### Qué se descarta y por qué

Ofrecer una canción que después no suena es peor que no ofrecerla, así que al buscar se
piden los detalles de cada vídeo (`videos.list`) y se dejan fuera:

- los que **no se dejan incrustar** (sonarían un cuadro negro);
- los **bloqueados en Colombia** (`YOUTUBE_REGION`);
- los que **duran más de 10 minutos** (`YOUTUBE_MAX_DURACION_SEG`) y las emisiones en
  directo: un mix de dos horas congela la fila hasta que alguien la salte a mano.

Los títulos se limpian de adornos —`(Official Video)`, `[4K]`, `| Lyrics`— porque en una
fila que se lee de reojo estorban.

### Pedir y volver

Al pedir una canción la pantalla enseña una confirmación —qué canción entró y que suena en
los parlantes cuando le toque— y **vuelve sola al inicio** a los 1,8 segundos. Pedir es el
final del recorrido: quien lo hace está en mitad de la clase y no tiene nada más que hacer
ahí. Antes se quedaba en la lista, sin señal clara de que hubiera funcionado.

El salto no es inmediato a propósito: saltar en el acto deja a la persona sin saber si su
canción entró. Se puede tocar la confirmación para no esperar, y ocupa la pantalla entera
también para que un segundo toque por inercia no pida otra canción de más.

**Si el cliente pide una canción bloqueada, se le cambia la versión por detrás.** No se le
devuelve el problema: quien está en la clase no tiene por qué saber que el sello bloqueó ese
vídeo ni ponerse a cazar cuál de las subidas funciona. La confirmación se lo cuenta —«pusimos
esta otra de *Bandolero*»— para que no parezca que se equivocó al elegir. Solo se rinde
(`422`) si de verdad no hay ninguna versión utilizable.

**Si el pedido falla no se va a ningún lado**: se queda con el motivo a la vista (`409` si ya
estaba en la cola) para poder elegir otra.

### La fila

Se ordena **por llegada**: la primera que se pidió suena primero y lo que se pide ahora se va
al final (`orderBy: { creadoEn: 'asc' }`).

Se repartió por rondas durante un tiempo —la primera de cada quien, luego la segunda de cada
quien— para que nadie acaparara. Sobre el papel era más justo; en el salón se veía al revés:
al empezar a sonar la primera canción de alguien, el siguiente que pedía entraba con `turno`
1 y se colaba delante de las que esa persona tenía esperando con turno 2 y 3. **El último en
pedir quedaba primero**, que es justo lo contrario de lo que se espera de una fila.

`PedidoMusica.turno` se sigue guardando —dice cuántas llevaba pedidas esa persona, que es lo
que delata a quien pide de más— pero ya no ordena nada.

Cada persona puede pedir **las que quiera** y quitar las suyas mientras no hayan sonado.
**No hace falta reserva ni sesión**: quien está en el salón quiere poner música sin haber
reservado por la app. Los frenos son otros: una canción no entra dos veces a la fila aunque
la pidan dos personas distintas, y los turnos se reparten por persona —o por navegador, si
no hay sesión—, de modo que quien pide diez no deja sin sonar a quien pidió una. Repetir
algo que ya sonó **sí** se puede.

Desde el **reproductor**, cada pedido lleva una **✕** para quitarlo. Va solo ahí —la
pantalla del gimnasio, que está detrás del mostrador— y no en el teléfono del cliente, donde
cada quien solo puede quitar lo suyo (`403 SIN_PERMISO`). Sin confirmación a propósito: quien
atiende está de pie delante de la pantalla y un diálogo por canción estorba más de lo que
protege; si se equivoca, quien la pidió la vuelve a pedir.

Estados de un pedido: `EN_FILA` → `SONANDO` → `SONO`. `SONANDO` existe como estado propio
—en vez de deducirlo de «la primera de la cola»— para que el reproductor sepa desde dónde
retomar si alguien recarga la pantalla a mitad de canción.

#### El panel de la derecha

Lleva un **buscador** arriba y debajo enseña **lo que viene**: las pedidas primero y, tras
ellas, una **lista del catálogo del gimnasio** de la que se puede escoger tocando.

El buscador va a **todo YouTube**, no solo al catálogo: es la vía para poner algo que
todavía no está en la lista del gimnasio. Se escribe, se toca **PONER** y suena en el acto. Mientras hay resultados a la vista
las sugeridas se ocultan, para no amontonar dos listas en una columna estrecha; al elegir
una, el buscador se limpia solo y vuelven. La primera lleva la marca `SIGUE` porque es la que sonará sola si
nadie hace nada; tocar cualquier otra la pone en el acto.

Las sugerencias se piden **por adelantado**, en cuanto arranca cada canción, por dos
motivos: se pueden enseñar, y el cambio de canción no tiene que esperar a la red. Excluyen
tanto lo ya sonado como **lo que está esperando en la cola** —sin eso proponían justo la
canción que un cliente acababa de pedir—.

**Mezclan fuentes a propósito y limitan a 2 canciones por canal.** Buscar por el canal de la
última mantiene el hilo, pero usado solo acababa poniendo el mismo artista una hora seguida;
por eso se junta con el ranking del momento y con las listas configuradas.

### Antes de encenderlo

Dos cosas que no dependen del código:

- **Licencia de música en público.** Poner música en un local comercial en Colombia
  normalmente requiere licencia de la OSA (Sayco & Acinpro), y los términos de YouTube son
  para uso personal, no para difusión en un negocio. Vale la pena resolverlo antes, no
  después de una visita.
- **La llave de la API.** Sin `YOUTUBE_API_KEY` la búsqueda se apaga sola y lo dice; el
  resto de la app sigue igual.

---

## Pagos

Tres modos, según `PAGO_MODO`:

- **`manual`** (por defecto): el cliente reserva y paga en recepción; el administrador
  marca el pago desde el panel.
- **`wompi`**: el cliente paga en la pasarela antes de que su cupo quede confirmado.
- **`transferencia`**: el cliente transfiere a la llave del gimnasio y recepción confirma.
  Comisión 0 % y le sirve a cualquier banco de Bre-B, a cambio de un toque manual.

Si el modo elegido no tiene con qué operar —faltan las llaves de Wompi, o falta
`TRANSFERENCIA_LLAVE`— se cae a `manual` en vez de dejar la app sin poder reservar.

### Una reserva sin pagar NO aparta el puesto

**El cupo es de quien paga primero.** Una reserva en `PENDIENTE_PAGO` no ocupa nada: el
puesto sigue verde en el mapa y otra persona lo puede tomar. Es una decisión del gimnasio,
tomada después de ver el caso real: quien empieza a pagar y se arrepiente dejaba un cupo
muerto durante quince minutos.

El precio de esa decisión es que **dos personas pueden pagar por el mismo puesto**. La app
no lo puede evitar —nadie avisa mientras alguien transfiere— así que lo detecta al
confirmar:

- Recepción intenta confirmar el segundo pago y el servidor lo frena con
  `409 PUESTO_YA_CONFIRMADO`, diciendo quién se quedó con el puesto.
- Si el pago llega por pasarela cuando el puesto ya es de otro, se registra igual y la
  reserva queda con una nota en `notasPago` («Reubicar o devolver»), **sin vencimiento**,
  para que no desaparezca de la cola del mostrador hasta que alguien la resuelva.

Por eso el índice único solo mira las reservas firmes: varias `PENDIENTE_PAGO` pueden
convivir sobre el mismo puesto.

**Con una excepción: avisar "ya transferí" sí aparta el puesto**, por dos horas
(`MINUTOS_PARA_CONFIRMAR_PAGO`, por defecto 120). Antes de ese aviso rige todo lo de arriba
sin cambios -el puesto sigue verde y cualquiera lo puede tomar-, pero desde el momento en
que alguien avisa, ESE puesto deja de estar en juego para los demás: no se puede volver a
reservar (`409 PUESTO_OCUPADO`), el mapa lo pinta ocupado, y cuenta para el cupo. Es lo que
le da a recepción margen real para revisar varios avisos seguidos -acumulados en una tarde
ocupada- sin que el primero se lo gane otro cliente mientras se atiende al segundo.

Dos piezas lo sostienen:

- `FILTRO_PUESTO_OCUPADO` (`config/estados.js`) es el mismo filtro de siempre
  (`CONFIRMADA`/`ASISTIO`/`NO_SHOW`) más `PENDIENTE_PAGO` con `avisoPagoEn` puesto. Se usa en
  todos los sitios que deciden si un puesto está físicamente disponible -mapa, cupos,
  choques, cascadas de cancelación-, no en los reportes de ingresos, que siguen midiendo
  solo lo firme.
- El **índice único parcial** se extendió para cubrir también ese caso
  (`PENDIENTE_PAGO AND "avisoPagoEn" IS NOT NULL`). No basta con la comprobación en memoria
  de `crearReserva` -esa solo evita crear una reserva nueva sobre un puesto ya apartado-: sin
  el índice, dos reservas que ya convivían sobre el mismo puesto -eso sigue permitido antes
  de avisar- podrían avisar "ya transferí" casi al mismo tiempo y las dos quedarían
  apartadas a la vez. El índice es lo único que Postgres garantiza de verdad bajo carrera: el
  segundo `UPDATE` choca con `P2002`, que el middleware ya traduce a `409 PUESTO_OCUPADO`.

`aviso-pago` extiende `expiraEn` a esas dos horas en el mismo momento en que sella
`avisoPagoEn`, así que el reloj de "tiempo para pagar" (`MINUTOS_PARA_PAGAR`, arriba) y el
de "tiempo para que recepción revise" son el mismo campo pero cuentan cosas distintas según
en qué momento del flujo esté la reserva. Si nadie confirma ni libera en esas dos horas, el
barrido de siempre la expira igual y el puesto vuelve a estar libre solo -no se queda
apartado para siempre por un aviso olvidado-.

1. Al confirmar, la reserva nace en **`PENDIENTE_PAGO`** con `expiraEn` a
   `MINUTOS_PARA_PAGAR` minutos. Ese plazo ya no aparta nada: solo decide cuándo se da por
   abandonada y deja de estorbar en la cola. Tampoco es una venta: no aparece en el reporte
   de pagos ni suma a los ingresos.
2. Se redirige a Wompi con una **firma de integridad**
   (`SHA256(referencia + centavos + moneda + secreto)`), que impide pagar $1.000 por una
   clase de $25.000 editando la URL.
3. El **webhook** (`POST /api/pagos/wompi/webhook`) confirma la reserva. La firma del
   evento se valida siempre: sin eso cualquiera podría anunciar un pago y llevarse un cupo.
   Es idempotente, porque Wompi reintenta.
4. Si el pago se rechaza o el plazo vence, la reserva pasa a **`EXPIRADA`** y el puesto
   vuelve al mapa. Lo liberan dos mecanismos: un barrido cada minuto y una expiración
   dentro de la propia transacción de `crearReserva`, para que un plazo vencido nunca
   bloquee a alguien que sí quiere pagar.

Al volver del checkout la app le pregunta a Wompi por la transacción en vez de esperar el
webhook, así la confirmación es inmediata; el webhook sigue siendo la fuente autoritativa
para quien cierra el navegador sin volver.

**Caso raro pero real:** si el pago entra después de expirar y el puesto ya se lo dieron a
otra persona, la reserva queda con el pago registrado y una nota en `notasPago` para que
recepción gestione la devolución. No se le quita el puesto a quien ya lo tenía.

**Con qué medio pagó.** Se guarda el medio real (`wompi-tarjeta`, `wompi-nequi`,
`wompi-bancolombia`, `wompi-pse`) y no un genérico «wompi», porque **cada medio tiene una
tarifa distinta**: la tarjeta lleva un costo fijo por transacción y el Botón Bancolombia y
Nequi no. En clases baratas ese fijo es la mayor parte de la comisión, así que el reporte
de pagos y el CSV muestran el medio y permiten calcular lo que se lleva la pasarela. Un
medio nuevo que Wompi agregue no rompe nada: cae en «En línea».

### Cobro por transferencia (llave Bre-B)

Con `PAGO_MODO=transferencia` la reserva nace igual que con la pasarela —mismo estado
`PENDIENTE_PAGO`, mismo `expiraEn` de `MINUTOS_PARA_PAGAR`— pero **nadie avisa que el pago
entró**: Bre-B le notifica al celular del gimnasio, no al servidor. Así que la confirmación es
humana:

1. El cliente ve la llave, el QR, el **monto exacto** y el **código de la reserva** para
   poner en la descripción. La llave se copia de un toque. Hasta aquí el puesto sigue
   disponible para cualquiera -ver "Una reserva sin pagar NO aparta el puesto", arriba-.
2. Toca **«Ya transferí»**. Eso no confirma nada, pero **desde ahí el puesto sí queda
   apartado**: sella `avisoPagoEn`, extiende `expiraEn` a `MINUTOS_PARA_CONFIRMAR_PAGO`
   (dos horas) y lo pone en la cola del mostrador. Es idempotente —tocarlo dos veces conserva
   la hora del primer aviso, que es la que ordena la cola.
3. En Recepción aparece **«Pagos por confirmar»** con nombre, clase (día y hora incluidos),
   monto y código. Recepción coteja **contra la notificación del banco, no contra la
   captura que muestre el cliente**, y decide: confirma de un toque, o libera el puesto si
   al final no era cierto.
4. Confirmar deja la reserva `CONFIRMADA`, borra `expiraEn` y dispara el correo con el
   `.ics`. La pantalla del cliente se actualiza sola, sin recargar.
5. Si nadie confirma ni libera en esas dos horas, el barrido de siempre la vence igual y el
   puesto vuelve a estar libre solo -no se queda apartado para siempre por olvido-.

**Y el admin se entera sin estar mirando esa pantalla.** En cuanto alguien toca «Ya
transferí» -en cualquier pantalla del panel, no solo en Recepción-, aparece un aviso flotante
arriba a la derecha con el nombre, la disciplina, el día y la hora de la clase, el puesto y el
monto, y suena un timbre corto (dos tonos generados con la API de audio del navegador, sin
archivo de sonido). Se dispara por **transición**, no por presencia: `pagosPorConfirmar()` trae
todas las reservas pendientes de pago desde que se crean, no solo las que ya avisaron, así que
lo que se vigila es que `avisoPagoEn` pase de vacío a puesto entre una consulta y la siguiente
-el instante exacto del botón-. La primera carga del panel nunca suena: es la base de
comparación, y si sonara ahí, abrir el panel con gente ya esperando desde antes haría sonar un
timbre por cada una. Ver `AdminLayout` en `pages/admin/Layout.jsx`.

Marcar pagada una reserva apartada **siempre** la confirma y le quita el vencimiento, venga
de la cola o del botón de cobro en efectivo. Sin eso, el barrido de vencidas liberaría más
tarde un puesto ya pagado.

**Cuando se arrepienten.** Una reserva sin pagar se descarta en cualquier momento, **sin el
plazo de cancelación**: no hay nada que devolver. Lo puede hacer el cliente —desde la
pantalla de pago o desde el mapa, donde se le recuerda que dejó un pago a medias— y también
recepción, desde la cola.

**El aviso en el panel.** La cantidad de pagos por confirmar se consulta desde el layout
del panel, no desde la pantalla de Recepción, así que el contador se ve en **cualquier**
sección. Se refresca cada 10 s, también con la pestaña en segundo plano —la tablet del
mostrador pasa el día abierta y sin que nadie la toque— y comparte clave de caché con la
pantalla de Recepción, de modo que abrirla no dispara una segunda consulta.

Variables: `TRANSFERENCIA_LLAVE` (obligatoria), `TRANSFERENCIA_TITULAR`,
`TRANSFERENCIA_ENTIDAD` y `TRANSFERENCIA_QR` (ruta a la imagen dentro de `/images`, que se
publica sola; por ejemplo `/images/qr.jpg`).

### Poner Wompi en marcha

1. Crea la cuenta de comercio en Wompi (requiere RUT y cuenta bancaria del gimnasio).
2. En *Desarrolladores* copia la llave pública, la privada, el secreto de integridad y el
   secreto de eventos. **Empieza con las de sandbox.**
3. Configúralas junto con `PAGO_MODO=wompi` y `WOMPI_AMBIENTE=sandbox`.
4. En el panel de Wompi registra la URL de eventos:
   `https://tu-app.up.railway.app/api/pagos/wompi/webhook`
5. Prueba el flujo completo con las tarjetas de prueba de Wompi antes de pasar a
   `WOMPI_AMBIENTE=produccion` con las llaves de producción.

`GET /api/configuracion` dice si el cobro en línea está activo; el frontend cambia el botón
a "Ir a pagar" según eso.

---

---

## Estructura

```
├── client/
│   └── src/
│       ├── api/client.js          Cliente HTTP + manejo de errores
│       ├── components/
│       │   ├── MapaPuestos.jsx    Mapa de puestos reutilizable (grid dinámico)
│       │   ├── SalonClase.jsx     Salón + fila de música, compartido admin/recepción
│       │   ├── FilaMusica.jsx     La fila, vista desde recepción
│       │   ├── PedirMusica.jsx    Hoja del cliente para pedir canciones
│       │   ├── CalendarioDias.jsx Calendario del mes para el cliente
│       │   ├── TarjetaHorario.jsx Horario con barra de ocupación
│       │   ├── Iconos.jsx         SVG en línea, sin dependencias
│       │   └── ui.jsx             Botón, Chip, Hoja inferior, Insignia, inputs…
│       ├── lib/{sesion,formato,youtube}.js
│       └── pages/
│           ├── Home · Reservar · Reserva · MisReservas · Musica · Reproductor
│           │   Recuperar · Privacidad
│           └── admin/ Login · Layout · Dashboard · Clases · Calendario · ClaseDetalle
│                      Recepcion · Musica · Pagos · Clientes
└── server/
    ├── prisma/{schema.prisma, migrations/, seed.js}
    └── src/
        ├── config/{env,prisma,estados}.js
        ├── middleware/{auth,errores}.js
        ├── routes/{public,auth,admin,musica}.routes.js
        ├── services/
        │   ├── reserva.service.js         Creación de reservas y concurrencia
        │   ├── disponibilidad.service.js  Cupos y expansión del mapa
        │   ├── clase.service.js           CRUD de horarios (lote y borrado por rango)
        │   ├── pago.service.js            Pagos (extensible a Wompi/Stripe)
        │   ├── musica.service.js          Fila por rondas y reproducción
        │   ├── youtube.service.js         API de datos de YouTube y caché de cuota
        │   └── reporte.service.js         Dashboard, reportes, clientes
        └── utils/{fechas,layout,ics,csv,codigo,errores}.js
```

### Zona horaria

Las clases se guardan en UTC y se muestran en `TZ_GIMNASIO` (por defecto
`America/Bogota`). `server/src/utils/fechas.js` calcula el desplazamiento con `Intl` en vez
de asumir `-05:00`, así que el código sigue siendo correcto si el gimnasio opera en una
zona con horario de verano.

---

## API

### Público

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/api/inicio` | Disciplinas con sus próximos horarios + los 7 días |
| `GET` | `/api/tipos-clase` | Catálogo de disciplinas |
| `GET` | `/api/clases?tipo=&desde=&hasta=` | Clases con cupos |
| `GET` | `/api/clases/:id/disponibilidad` | Mapa de puestos con el estado de cada uno |
| `POST` | `/api/reservas` | Crear reserva → devuelve la reserva y el token del cliente |
| `GET` | `/api/reservas/:codigo` | Detalle por código |
| `GET` | `/api/reservas/:codigo/calendario.ics` | Archivo de calendario |
| `GET` | `/api/mis-reservas` | Reservas del dispositivo (token de cliente) |
| `POST` | `/api/reservas/:codigo/cancelar` | Cancelar la propia reserva |
| `GET` | `/api/musica/buscar?q=` | Buscar: catálogo local + YouTube → `{ resultados, sinCuota }` |
| `GET` | `/api/musica/populares` | Lo más escuchado del momento (ranking de YouTube) |
| `GET` | `/api/musica/catalogo` | Listas configuradas + canciones de la casa |
| `GET` | `/api/musica/ahora` | Qué suena y qué viene |
| `GET` | `/api/musica/cola` | La cola completa |
| `GET` | `/api/canciones[?q=]` | Lo ya pedido alguna vez, sin gastar cuota |
| `GET` | `/api/canciones/de-la-casa` | Las que pone el gimnasio si nadie pide |
| `POST` | `/api/musica/pedir` | Pedir (`{videoId}`; sin reserva ni cuenta) |
| `DELETE` | `/api/musica/:pedidoId` | Quitar un pedido propio que no esté sonando |
| `GET` | `/api/productos` | Catálogo de la tienda (solo los productos activos) |
| `GET` | `/api/salud` | Healthcheck (lo usa Railway) |

### Admin — requiere `Authorization: Bearer <token>` de rol `ADMIN`

| Método | Ruta | Descripción |
| --- | --- | --- |
| `POST` | `/api/auth/admin/login` | Login |
| `GET` | `/api/admin/dashboard` | Métricas del día, próximas clases y alertas |
| `GET/POST` | `/api/admin/clases` | Listar / crear |
| `POST` | `/api/admin/clases/lote` | Crear una programación semanal completa |
| `POST` | `/api/admin/clases/eliminar-lote` | Borrar un rango (filtrable por disciplina y horarios; `simular` cuenta sin tocar) |
| `POST` | `/api/admin/reservas/lote` | Reservar la misma franja varias semanas (`simular` devuelve el plan) |
| `POST` | `/api/admin/clases/:id/reservar` | Dar un puesto desde recepción (sin el muro de la fecha de apertura) |
| `PATCH/DELETE` | `/api/admin/clases/:id` | Editar / eliminar (solo sin reservas) |
| `POST` | `/api/admin/clases/:id/cancelar` | Cancelar clase y sus reservas |
| `GET` | `/api/admin/clases/:id/reservas` | Inscritos con puesto y estado de pago |
| `PATCH` | `/api/admin/reservas/:id/pago` | Marcar pago |
| `POST` | `/api/admin/reservas/:id/cancelar` | Cancelar reserva |
| `PATCH` | `/api/admin/reservas/:id/asistente` | Corregir de quién es el puesto (vacío = nombre de la cuenta) |
| `PATCH` | `/api/admin/clases/:id/asistentes` | Corregir varios nombres de la clase de una vez |
| `POST` | `/api/admin/reservas/:id/asistencia` | Check-in |
| `GET` | `/api/admin/reportes/pagos[.csv]` | Reporte filtrable y exportación |
| `GET` | `/api/admin/clientes[/:id]` | Clientes e historial |
| `GET/POST` | `/api/admin/canciones` | Catálogo completo (incluye las desactivadas) / crear |
| `POST` | `/api/admin/canciones/importar` | Carga masiva pegando enlaces o una lista de YouTube |
| `PATCH/DELETE` | `/api/admin/canciones/:id` | Editar / sacar del catálogo |
| `GET` | `/api/admin/musica/buscar?q=` | Buscar en YouTube desde el panel |
| `GET` | `/api/admin/musica/sugeridas?excluir=&limite=` | Propuestas para el reproductor, del catálogo del gimnasio |
| `POST` | `/api/admin/musica/agregar` | Agregar un vídeo al catálogo (`{videoId}`) |
| `POST` | `/api/admin/musica/no-suena` | El reproductor avisa de un vídeo que YouTube rechaza |
| `POST` | `/api/admin/musica/siguiente` | **El reproductor avanza la fila** |
| `GET` | `/api/admin/musica/cola` | La cola, con lo ya sonado |
| `POST` | `/api/admin/musica/:pedidoId/sono` | Marcar que sonó (o devolverla a la fila) |
| `DELETE` | `/api/admin/musica/:pedidoId` | Quitar un pedido |
| `GET/POST` | `/api/admin/productos` | Catálogo completo de la tienda (incluye ocultos) / crear |
| `PATCH/DELETE` | `/api/admin/productos/:id` | Editar (foto, descripción, macros, precio, `activo`) / borrar |

### Sesiones

- **Cliente**: al reservar por primera vez recibe un JWT de larga duración (90 días) que
  queda en `localStorage`. No hay contraseña; ese token es lo único que le permite ver y
  cancelar *sus* reservas, y lo que evita volver a pedirle nombre y teléfono.
- **Admin**: JWT de 12 horas obtenido con usuario y contraseña.

Una persona no puede tener dos puestos activos en la misma clase (evita reservas
duplicadas por doble toque y el acaparamiento de bicicletas).

---

## Despliegue en Railway

La configuración por defecto es **un solo servicio**: Express sirve el build estático de
React. Un dominio, sin CORS, sin variable de API, más barato.

### Pasos

1. **Crea el proyecto** en Railway desde el repositorio de GitHub.
2. **Agrega PostgreSQL**: *New → Database → Add PostgreSQL*.
3. **Enlaza la base al servicio**. En las variables del servicio de la app:

   ```
   DATABASE_URL = ${{Postgres.DATABASE_URL}}
   ```

4. **Configura el resto de variables**:

   | Variable | Valor |
   | --- | --- |
   | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
   | `JWT_SECRET` | cadena larga y aleatoria (**obligatoria en producción**) |
   | `NODE_ENV` | `production` |
   | `APP_URL` | `https://tu-app.up.railway.app` |
   | `TZ_GIMNASIO` | `America/Bogota` |
   | `ADMIN_TELEFONO` | teléfono del administrador |
   | `ADMIN_PASSWORD` | contraseña del administrador |
   | `ADMIN_NOMBRE` | nombre del administrador |

   Genera el secreto con:

   ```bash
   node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
   ```

   `PORT` lo inyecta Railway; no lo definas a mano.

5. **Comandos**, en el panel del servicio (*Settings*). Railway retiró `railway.json`
   («Config as Code»): según el aviso del propio panel, los archivos existentes funcionan
   hasta el 1 de enero de 2027, y mientras el archivo está en el repositorio esos campos
   quedan bloqueados en el panel. Por eso el repositorio ya no lo trae y todo se configura
   en el panel:

   | Sección | Campo | Valor |
   | --- | --- | --- |
   | Build | Builder | Railpack (el de Railway por defecto; Nixpacks quedó obsoleto) |
   | Build | Custom Build Command | `npm run build` |
   | Deploy | Custom Start Command | `npm start` |
   | Deploy | Healthcheck Path | `/api/salud` (timeout 120 s) |
   | Deploy | Restart Policy | On Failure, 5 reintentos |

   `npm start` corre `prisma migrate deploy` antes de levantar el servidor, así que **cada
   despliegue aplica las migraciones pendientes solo**.

   > El build **no** debe repetir `npm ci`: el builder ya instala las dependencias en su
   > propia fase (con `postinstall` genera el cliente de Prisma), y un segundo `npm ci`
   > puede fallar con `EBUSY` al intentar borrar `node_modules/.cache` si el builder lo
   > tiene montado como caché.
   >
   > Vite y Tailwind son devDependencies y con `NODE_ENV=production` npm las omitiría, así
   > que el `.npmrc` de la raíz lleva `include=dev` para forzar su instalación.

6. **Genera el dominio**: *Settings → Networking → Generate Domain*.

7. **Listo.** En el primer arranque, si la base está vacía, la app crea sola las dos
   disciplinas y un usuario administrador. Las credenciales quedan impresas en los logs
   del servicio:

   ```
   ══════════════════════════════════════════════════════════════
    [inicio] No había ningún administrador: se creó uno.

      Usuario    : 3001234567
      Contraseña : EjWCGDQeLeZV
   ══════════════════════════════════════════════════════════════
   ```

   Si definiste `ADMIN_TELEFONO` y `ADMIN_PASSWORD` se usan esos valores; si no, la
   contraseña se genera al azar (nunca queda una contraseña por defecto conocida en un
   sitio público). Esta preparación es **solo-inserción**: se puede reiniciar las veces
   que sea sin duplicar ni sobrescribir nada.

   Con eso ya puedes entrar a `/admin` y crear tu programación. No hace falta el CLI de
   Railway ni correr el seed.

8. **Opcional — datos de demostración.** Si quieres las 40+ clases de prueba, con el CLI
   de Railway (`npm i -g @railway/cli && railway login && railway link`):

   ```bash
   railway run node server/prisma/seed.js
   ```

   ⚠️ El seed **borra todo** antes de sembrar. Solo sobre una base sin datos reales.

9. **Si no puedes entrar al panel**, revisa qué administradores existen:

   ```bash
   railway run node server/scripts/admin.mjs listar
   ```

   El login responde siempre "usuario o contraseña incorrectos" —tanto si el usuario no
   existe como si la clave está mal— para no revelar qué teléfonos hay registrados, así
   que este comando es la forma de saber cuál de los dos casos es. Para cambiar la
   contraseña sin borrar datos:

   ```bash
   railway run node server/scripts/admin.mjs crear \
     --telefono 3001234567 --password "TU_CLAVE" --nombre "Tu Nombre"
   ```

   `ADMIN_PASSWORD` solo se lee cuando **no existe todavía** ningún administrador:
   cambiar esa variable después no cambia la contraseña, porque el hash ya está en la base.

### Alternativa: dos servicios separados

Si prefieres escalar el frontend por su cuenta:

| | Servicio API | Servicio Frontend |
| --- | --- | --- |
| Root Directory | `server` | `client` |
| Build | `npm run build` | `npm run build` |
| Start | `npm start` | servir `dist/` como sitio estático |
| Variables | las de arriba + `CORS_ORIGINS=https://tu-frontend.up.railway.app` | `VITE_API_URL=https://tu-api.up.railway.app` |

El cliente ya está preparado: si `VITE_API_URL` está vacío usa rutas relativas (mismo
origen); si tiene valor, apunta ahí. El servidor solo envía cabeceras CORS a los orígenes
listados en `CORS_ORIGINS` y a su propio dominio.

---

## Variables de entorno

Ver `.env.example`. Las imprescindibles:

> El servidor se considera en producción si `NODE_ENV=production` **o** si detecta las
> variables que Railway inyecta (`RAILWAY_ENVIRONMENT` y compañía), y en ese caso **se
> niega a arrancar sin `JWT_SECRET`**. Es a propósito: sin esa variable firmaría los
> tokens con el secreto de ejemplo, que está en el repositorio, y cualquiera podría
> falsificar una sesión de administrador.

| Variable | Obligatoria | Por defecto |
| --- | --- | --- |
| `DATABASE_URL` | sí | — |
| `JWT_SECRET` | sí en cualquier despliegue | valor de desarrollo (solo en local) |
| `PORT` | no | `4000` |
| `NODE_ENV` | no | `development` |
| `APP_URL` | no | `http://localhost:5173` |
| `TZ_GIMNASIO` | no | `America/Bogota` |
| `CORS_ORIGINS` | solo con servicios separados | `http://localhost:5173` |
| `VITE_API_URL` | solo con servicios separados | vacío (mismo origen) |

---

## Imágenes

Las fotos del gimnasio van en `/images` (raíz del repositorio), con el **nombre del slug
de la disciplina**: `running.jpg`, `spinning.jpg`. La pantalla de reserva las usa como
fondo a pantalla completa según la clase que se esté reservando.

Sobre la foto va un velo oscuro (`OPACIDAD_VELO` en `FondoDisciplina.jsx`): las dos fotos
tienen mucho contraste y sin él los números de los puestos no se leen. Para que la foto se
vea más, ese es el único valor a tocar. Por lo mismo los cuadros del mapa son opacos, con
el color de la disciplina como capa encima y no como transparencia.

Vite solo publica lo que está en `client/public`, así que `client/scripts/copiar-imagenes.mjs`
copia esa carpeta antes de `dev` y de `build` (el destino está en `.gitignore`: el original
es lo que se versiona). Para una disciplina nueva basta con dejar `<slug>.jpg` ahí; si no
existe la foto, la pantalla queda con el fondo oscuro de siempre, sin imagen rota.

---

## Diseño

Paleta **Volt**: base carbón (`#0F1115`) con acento lima eléctrico (`#C8F751`) para
Running y cian (`#4CE0E0`) para Spinning. El color de cada disciplina viene de
`TipoClase.color` en la base de datos, así que se cambia sin tocar código.

**Semáforo del salón.** Los puestos no usan el color de la disciplina: **verde = libre,
rojo = ocupado**, y el puesto elegido es verde relleno (mismo color, lleno en vez de
contorneado). Es la convención que cualquiera entiende sin leer la leyenda. El tinte se
pinta como capa sobre un fondo opaco, no como color translúcido: detrás hay una foto y los
números tienen que leerse igual.

**La pantalla principal no se desplaza.** Son tres tarjetas —Spinning, Running y Música— y
nada más. La app se usa de pie, con una mano y muchas veces en la tablet del mostrador, así
que todo lo que se puede hacer tiene que estar a la vista. El alto es `h-dvh` y las
tarjetas se reparten el espacio sobrante (`grid-rows-3` + `min-h-0` en cada una) en vez de
tener alto propio: en un teléfono corto se encogen, pero siguen cabiendo las tres. En
tablet horizontal pasan a `grid-cols-3`, una al lado de la otra.

### Pantalla completa

En la cabecera del inicio hay un botón que pone la app a pantalla completa (`lib/pantalla.js`).
No es un adorno: la barra de direcciones de Chrome se come una franja de alto, y esta pantalla
está calculada al milímetro para caber sin desplazarse. En la tablet del mostrador y en el
televisor del salón, que pasan el día con la app abierta, esa franja sobra.

**Solo aparece donde el navegador lo soporta.** En Android existe la API; en el iPhone no
—Safari nunca la implementó fuera del vídeo—, así que ahí el botón no se dibuja: es mejor que
uno que no hace nada. La comprobación mira `fullscreenEnabled` y no solo si el método existe,
porque dentro de un iframe sin permiso el método está pero la llamada se rechaza.

El icono se mantiene sincronizado escuchando `fullscreenchange`, no solo con lo que hace el
botón: en Android se sale de pantalla completa con el botón atrás del sistema, y sin escuchar
el evento el icono se quedaría al revés.

El listado de horarios que antes vivía en esa pantalla se cambió por una sola pastilla con
la próxima clase, que salta directo al mapa de puestos: reservar sigue siendo un toque
desde el inicio. El resto de horarios está a un toque, en la disciplina. Las tarjetas
tampoco muestran precio: el que se cobra es el de **cada clase**, no el de la disciplina, y
anunciar el de la plantilla en la portada contradecía lo que el cliente veía después.

Decisiones pensadas para el uso con una mano:

- Objetivos táctiles de 44–52 px; los puestos del mapa nunca bajan de 38 px y no necesitan
  zoom.
- El CTA principal siempre fijo abajo, en la zona del pulgar, sobre un degradado.
- La confirmación es una hoja inferior, no otra pantalla: el flujo se siente más corto.
- Inputs de 16 px para que iOS no haga zoom automático al enfocarlos.
- `env(safe-area-inset-bottom)` para no quedar bajo la barra de gestos del iPhone.
- La barra de ocupación se llena y cambia de color (lima → ámbar → rojo) a la vez: largo y
  color dicen lo mismo.
- Se respeta `prefers-reduced-motion`.

### Tablet horizontal

El gimnasio la usa apoyada en el mostrador, así que en horizontal (variante
`md:landscape:`, desde 768 px de ancho) las pantallas se reorganizan **para que nada exija
desplazar la página**:

| Pantalla | En horizontal |
|---|---|
| Principal | Spinning, Running y Música en tres columnas que se estiran hasta llenar la ventana |
| Horarios | El calendario a la izquierda y las clases del día a la derecha |
| Puestos | Salón a la izquierda; puesto elegido, total y botón en un panel fijo a la derecha, en vez de la barra inferior |
| Recepción | Datos de la clase en una columna y el mapa del salón en la otra |

Los puestos crecen de 60 a 78 px (`--ancho-puesto` en `index.css`): con la tablet apoyada
se tocan con el brazo estirado, no con el pulgar. Verificado sin scroll —ni vertical ni
horizontal— en 1024×768 y 1280×800. La pantalla principal, además, en 360×640, 375×667 y
390×844: es la única que no se desplaza en ningún tamaño.
