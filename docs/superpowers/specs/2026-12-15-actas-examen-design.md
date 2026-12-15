# Teacher Smart Actas — Diseño

Fecha: 2026-12-15 · Estado: borrador para aprobación

## 1. Intención

Digitalizar el registro de mesas de examen del nivel secundario de Córdoba, que hoy se
completa a mano en los formularios **Form. 884 EX (Acta volante de exámenes)** y
**Form. 884 B (Acta individual de examen, para alumnos aplazados y reprobados)**.

Es un producto **para vender a escuelas** (bajo la marca Teacher Smart). Escuela piloto:
**Rosarito Vera Peñaloza (Córdoba)**.

El valor no es reemplazar el papel firmado (el acta firmada por el tribunal sigue siendo el
documento oficial que se archiva), sino:

- que el docente cargue las notas en el celular durante la mesa, sin escribir a mano;
- que secretaría arme las mesas una sola vez y reciba todo prolijo y completo;
- que el PDF salga **idéntico al formulario oficial**, listo para imprimir y firmar;
- que quede historial consultable y trazabilidad de cada cambio.

## 2. Usuarios y roles

| Rol | Qué hace |
|---|---|
| **Dueño (superadmin)** | Da de alta escuelas, crea el primer usuario de secretaría, activa/suspende escuelas. |
| **Secretaría** | Carga alumnos y espacios curriculares, arma mesas, inscribe alumnos, asigna tribunal, libro y folio; revisa, cierra e imprime actas. Da de alta docentes. |
| **Docente** | Ve solo las mesas donde integra el tribunal. Carga notas y actas individuales. |
| **Directivo** | Solo lectura de todo lo de su escuela + reportes. |

Un mismo usuario puede pertenecer a varias escuelas con roles distintos (docente en dos
escuelas es lo habitual). Al entrar elige escuela si tiene más de una.

## 3. Objetivos, no-objetivos, anti-objetivos

**Objetivos**
- Un docente sin experiencia con computadoras carga una mesa completa desde el celular
  sin capacitación.
- PDF de 884 EX y 884 B fiel al papel (mismos campos, mismo orden, misma estructura).
- Datos de cada escuela completamente aislados.
- Ninguna nota se pierde si se corta la conexión mientras se carga.

**No-objetivos (v1)**
- Integración con el SGE de la Provincia. En su lugar, una vista de "notas para pasar al SGE".
- Cobro automático dentro de la plataforma (el dueño cobra por fuera y activa/suspende).
- Funcionamiento 100% sin internet con sincronización.
- Firma digital con validez legal.
- Otras provincias (el modelo deja configurables los puntos que cambian, pero no se
  construyen formularios de otras jurisdicciones).

**Anti-objetivos (sería un fracaso aunque funcione)**
- Que el docente necesite un tutorial o se pierda en menús.
- Que el PDF no sea aceptado por la escuela por diferir del formulario.
- Que un usuario de una escuela vea datos de otra.
- Que se pueda modificar un acta cerrada sin dejar rastro.

## 4. Restricciones

- Nivel secundario, Provincia de Córdoba.
- Tipos de mesa (los del SGE provincial): **Examen complementario, Coloquio, Previo regular,
  Previo libre**.
- Escala de calificación numérica 1 a 10 (enteros). **Nota de aprobación configurable por
  escuela** — valor por defecto a confirmar con la escuela piloto (ver §11).
- Datos personales de menores (Ley 25.326): base de datos en región São Paulo
  (`sa-east-1`), acceso solo autenticado, aislamiento por escuela en la base de datos.
- Uso principal desde celular, con wifi escolar inestable.

## 5. Enfoques considerados

| Enfoque | Ventaja | Desventaja |
|---|---|---|
| **A. Web en la nube (elegido)** — Next.js + Supabase + Vercel | Sin instalación, multi-escuela real, se vende dando de alta escuelas, costo bajo al inicio | Requiere conexión (mitigado con guardado local de borradores) |
| B. Google Sheets + formularios | Casi gratis, rápido | No vendible, aislamiento débil entre escuelas, frágil con uso concurrente |
| C. App offline-first con sincronización | Funciona sin internet | Doble de tiempo y complejidad; se pospone hasta que un cliente lo pida |

Elegido **A** por el usuario.

## 6. Tecnología (decisiones del constructor, aprobadas en conjunto con A)

- **Next.js (App Router) + TypeScript + Tailwind CSS**, diseño mobile-first.
- **Supabase**: Postgres, Auth (email + contraseña), **Row Level Security** por `escuela_id`
  en todas las tablas.
- **PDF**: generado en el servidor con `pdf-lib` dibujando la grilla del formulario
  (control exacto de posiciones), tamaño A4/oficio según el formulario (ver §11).
- **Importación de alumnos**: Excel/CSV con SheetJS.
- **Borradores locales**: cada cambio de nota se guarda en el dispositivo (IndexedDB) y se
  envía al servidor; si falla, se reintenta y se muestra "Guardado en el teléfono, se
  enviará al volver la conexión".
- **Deploy**: Vercel.
- Identidad visual: la de Teacher Smart (negro #0A0A0A, amarillo #FFD700, rojo #CC1111,
  Bebas Neue para títulos, Nunito para texto), con fondos claros en las pantallas de carga
  para legibilidad.

## 7. Modelo de datos

- **escuelas**: nombre, número/CUE, localidad, logo, nota_aprobacion, activa.
- **perfiles**: usuario (auth), apellido, nombres, DNI, es_superadmin.
- **membresias**: perfil, escuela, rol (`secretaria | docente | directivo`).
- **espacios_curriculares**: escuela, nombre.
- **alumnos**: escuela, DNI (único por escuela), apellido, nombres, año, división, turno.
- **mesas**: escuela, tipo, espacio_curricular, año, división, turno, fecha, hora,
  libro_nro, folio_nro, presidente, vocal_1, vocal_2 (perfiles), estado, cerrada_por,
  cerrada_en.
- **inscripciones**: mesa, alumno, nro_orden, nro_permiso, nota_escrito, nota_oral,
  nota_definitiva, unidades_escrito, unidades_oral, ausente.
- **actas_individuales** (1 por inscripción desaprobada): tema_elegido + valoración,
  tema_tribunal + valoración, preguntas (hasta 5, cada una texto + valoración),
  observaciones. Valoración ∈ `muy_bien | bien | regular | mal | no_contesto`.
- **auditoria**: tabla, registro, campo, valor_anterior, valor_nuevo, usuario, fecha.

## 8. Ciclo de vida de una mesa

```
Borrador ──► Abierta ──► Entregada ──► Cerrada
(secretaría   (tribunal     (presidente      (secretaría; inmutable;
 prepara)      carga)        marca           PDF definitivo)
                             "Terminé")
```

- En **Borrador** solo secretaría ve y edita la mesa.
- En **Abierta** cualquiera de los tres integrantes del tribunal puede cargar notas.
- **Entregada**: el presidente confirma; el sistema valida que cada alumno tenga nota
  definitiva o "Ausente", y que cada desaprobado tenga su acta individual con al menos el
  tema elegido y su valoración. Secretaría puede devolverla a Abierta.
- **Cerrada**: nadie edita. Secretaría puede **reabrir indicando un motivo** (decisión del
  constructor), que queda en la auditoría.
- Toda modificación de nota, en cualquier estado, queda en `auditoria`.

## 9. Pantallas

**Docente (celular primero)**
1. *Inicio*: tarjetas grandes "Hoy" / "Próximas" / "Entregadas" con materia, curso, tipo,
   hora y avance (ej. "12 de 18 cargados").
2. *Mesa*: lista de alumnos (orden, apellido y nombre, DNI). Por alumno, casilleros grandes
   Escrito / Oral / Definitiva con teclado numérico, botón "Ausente". La definitiva se
   muestra en verde (aprobado) o rojo (desaprobado), con su nota en letras.
   Unidades escrito/oral: campos opcionales que se completan una vez para toda la mesa y
   se copian a cada alumno (editable por alumno).
3. *Acta individual* (se abre al marcar desaprobado, o con botón "Completar acta"):
   réplica del 884 B — tema elegido, tema del tribunal, hasta 5 preguntas, cada una con
   botones MB / B / R / M / NC; observaciones. Sugerencias de temas usados antes en el
   mismo espacio curricular.
4. Botón final "Terminé la mesa" (solo presidente).

**Secretaría (computadora primero, usable en celular)**
1. *Panel*: mesas por estado y fecha.
2. *Alumnos*: listado, búsqueda, alta manual, **importar desde Excel** (columnas: DNI,
   Apellido, Nombres, Año, División, Turno), con vista previa y errores por fila.
3. *Espacios curriculares* y *Docentes* (alta por email → invitación).
4. *Nueva mesa*: tipo, espacio, año/división/turno, fecha y hora, tribunal (3 docentes),
   libro y folio (el sistema sugiere el siguiente folio libre del libro), inscripción de
   alumnos (búsqueda y selección múltiple; Nº de permiso por alumno; orden alfabético
   automático editable).
5. *Revisión y cierre*: vista del acta, totales, botón Cerrar, descargas PDF.
6. *Para el SGE*: tabla de notas de mesas cerradas en orden de carga del SGE, con copiar.

**Directivo**: mismas vistas en solo lectura + reporte por espacio curricular y curso
(inscriptos, aprobados, aplazados, ausentes).

**Dueño**: escuelas (alta, editar, activar/suspender), crear usuario de secretaría inicial.

## 10. Documentos PDF

**Form. 884 EX — Acta volante de exámenes**
- Encabezado: Establecimiento; Exámenes de alumnos (tipo de mesa); Espacio Curricular /
  Disciplina; Año; División; Turno; Día; Mes; Año; Libro de Actas Nº; Folio Nº.
- Tabla de 24 renglones: Nº de orden, Nº del permiso, D.N.I. Nº, Apellido y Nombres,
  Calificaciones (Escrito, Oral, Definitiva), Nº Unidades (Escrito, Oral).
- Ausentes: "AUS." en Definitiva.
- Tras el último alumno, línea "A continuación del último alumno deberá firmar el
  Secretario" y espacio de firma.
- Pie: Presidente, Vocal, Vocal (apellido y nombres impresos + espacio para firma);
  Total de alumnos, Aprobados, Aplazados, Ausentes.
- Más de 24 alumnos: hojas adicionales con folio consecutivo; totales y firmas en la última.

**Form. 884 B — Acta individual de examen** (una hoja por desaprobado)
- Establecimiento; Espacio Curricular; Curso; Div.; Turno; Apellido y Nombres del alumno;
  Tribunal examinador.
- Primera parte (Tema elegido por el alumno, Tema propuesto por el tribunal) y Segunda
  parte (Interrogatorio 1 a 5), cada fila con columnas Muy Bien / Bien / Reg. / Mal /
  No Contestó: se imprime una X en la elegida y diagonal en las restantes (como indica el
  formulario).
- Calificación final en números y en letras; Observaciones; Lugar y Fecha; Firma
  Presidente, Vocal, Vocal.
- Se puede descargar una sola o todas las de la mesa en un PDF.

Antes del cierre los PDF llevan marca de agua "BORRADOR".

## 11. Pendiente de confirmar con la escuela piloto

- **Nota de aprobación** para previas/coloquios/complementarios (6 o 7). Queda
  configurable; se carga al dar de alta la escuela.
- Tamaño de papel en que imprimen (A4 u oficio). Por defecto A4.

## 12. Decisiones del constructor (revisables)

- Login con email + contraseña; secretaría invita docentes por email.
- Cualquier integrante del tribunal carga notas; solo el presidente entrega.
- Reapertura de actas cerradas solo por secretaría, con motivo registrado.
- Notas enteras 1–10; la definitiva la escribe el docente (no se calcula de escrito/oral).
- Nota en letras automática ("uno" … "diez").
- Unidades evaluadas: opcionales.
- Orden de alumnos en el acta: alfabético por apellido, editable por secretaría.

## 13. Fuera de alcance de v1, para después

Integración SGE (si la Provincia la habilita), cobro online, modo 100% offline, firma
digital, formularios de otras provincias, notificaciones a familias.
