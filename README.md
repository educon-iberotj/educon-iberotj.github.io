# EduCon IBERO Tijuana

**Liga de la app:** https://educon-iberotj.github.io

App de Educación Continua de IBERO Tijuana: clases del día, diplomados y sus generaciones, calendario, profesores, catálogo y precios, alumnos, cobranza, asistencia y pendientes del equipo.

- **Página:** `index.html` (un solo archivo, publicado con GitHub Pages cada vez que se sube un cambio a `main`).
- **Calendario para alumnos:** `calendario.html` es la página que abren al escanear el QR del calendario impreso; ahí agregan sus fechas al celular.
- **Datos y acceso:** Supabase (base de datos, inicio de sesión y cambios en vivo). La base ya está montada; los archivos de `supabase/` son el registro de cómo se armó, no hay que volver a correrlos.

## Dar acceso a alguien

En la app: **Equipo → + Agregar persona** (solo administradores). Se elige su rol y se le pasa la liga con su contraseña; ya dentro puede cambiarla dando clic a su nombre en el menú.

Si alguien se crea desde Supabase directamente, entra **sin permisos** hasta que un administrador le asigne un rol en Equipo.

## Roles

- **Administrador:** todo, asigna roles y descarga respaldos.
- **Coordinación:** todo, menos asignar roles.
- **Cobranza:** Alumnos, Cobranza y Pendientes.
- **Asistencia:** clases de hoy, pasar lista, QR y calendario. Solo ve nombre y matrícula de los alumnos (no pagos ni datos fiscales).
- **Visualización:** ve todo, no edita.
- **Sin permisos:** no ve nada hasta que le asignen rol.

Las reglas se aplican en la base de datos, no solo en la pantalla.

## Simuladores (propuestas económicas)

En **Simuladores** el asesor genera la propuesta económica de un aspirante y la descarga en PDF.

- **Diplomados y cursos:** el precio, las opciones de pago y los datos del programa (fechas, horario, sede, módulos) salen del Catálogo y de cada generación. Solo aparecen las opciones públicas, de menor a mayor descuento; las cortesías y las internas nunca salen. El primer pago vence un día antes del inicio y los demás el mismo día de cada mes en que inicia; la propuesta avisa que pagar tarde genera 6% de mora. Las opciones de egresado, socio COPARMEX o convenio llevan la nota de que están sujetas a confirmación.
- **Posgrados:** colegiaturas por trimestre con Beca Impulso – Magis o Descuento Vinculación. El costo por materia, la inscripción, los programas y las fechas límite de pago de cada trimestre se cambian en **Ajustes** (abajo de la propuesta), sin tocar código.
- Los asesores que aparecen en las propuestas también se editan en **Ajustes**. Se guardan en `config/simuladores`.

## Asistencia por QR

En Asistencia (o en Hoy) → «Mostrar QR», solo el día de la clase. El código cambia cada 30 segundos y solo funciona desde 45 minutos antes hasta 30 minutos después del horario de la clase, así que una foto del QR mandada por WhatsApp no sirve. El alumno lo escanea y escribe su matrícula, correo o teléfono. Los alumnos no necesitan cuenta.

Si alguien se unió después de iniciado el grupo, en las sesiones anteriores se le marca **No inscrito**: no cuentan ni como asistencia ni como falta.

## Alumnos y pagos

Se cargan desde el Excel de Control de pagos con **Alumnos → Importar desde Excel**; la app sugiere el grupo de cada hoja por su nombre. Los datos de alumnos nunca se suben a este repositorio.

## Respaldos

La base de datos se respalda sola todos los días y se guardan los últimos 30 días. Un administrador puede descargar el más reciente en **Equipo → Descargar respaldo**.

## Seguridad

- La llave que va en `index.html` es la **publishable / anon**: está hecha para ir en la página. Los datos solo se pueden leer o cambiar con sesión iniciada.
- La llave **service_role** nunca se pone en este repositorio.

## Aviso por correo de pendientes

Cuando asignas un pendiente a alguien del equipo, le llega un correo desde la cuenta de Gmail de EduCon con el título, la fecha límite y la liga para abrirlo (función `avisar-tarea` en Supabase). Necesita dos secretos en Supabase → Edge Functions → Secrets: `GMAIL_USER` (el correo de EduCon) y `GMAIL_APP_PASSWORD` (una contraseña de aplicación de esa cuenta de Google). Sin ellos la app funciona igual, solo no manda el aviso.
