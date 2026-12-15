# Teacher Smart Actas — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Plataforma web multi-escuela para que secretaría arme mesas de examen y los docentes carguen notas desde el celular, generando en PDF el Form. 884 EX (acta volante) y el Form. 884 B (acta individual de desaprobados).

**Architecture:** Next.js (App Router) en `actas/` dentro del repo. Toda regla de permisos y de estado de mesa vive en Postgres (Supabase): RLS por escuela + funciones RPC para transiciones de estado + triggers de auditoría; la app es una capa delgada encima. Reglas puras (letras, totales, paginación, validación de entrega) se duplican en TypeScript solo para feedback inmediato en pantalla; la base es la autoridad.

**Tech Stack:** Next.js 15, TypeScript, Tailwind CSS 4, `@supabase/ssr` + `@supabase/supabase-js`, `pdf-lib`, `xlsx` (SheetJS), `idb-keyval`, Vitest + Testing Library + `fake-indexeddb`, `pg` + Postgres 16 local para tests de base, `pdfjs-dist` para leer texto de PDFs en tests.

**Spec:** `docs/superpowers/specs/2026-12-15-actas-examen-design.md`

## Global Constraints

- Todo el texto visible en español rioplatense ("Cargá", "Terminé la mesa").
- Tipos de mesa exactos: `complementario` → "Examen complementario", `coloquio` → "Coloquio", `previo_regular` → "Previo regular", `previo_libre` → "Previo libre".
- Notas enteras 1 a 10. Nota de aprobación por escuela, por defecto **7**. Definitiva ≥ nota de aprobación ⇒ aprobado.
- Valoraciones 884 B: `muy_bien | bien | regular | mal | no_contesto` → "Muy Bien", "Bien", "Reg.", "Mal", "No Contestó".
- Acta volante: **24 renglones por hoja**, folio consecutivo por hoja extra. Papel **A4**.
- Estados de mesa: `borrador → abierta → entregada → cerrada`; `entregada → abierta` (devolver) y `cerrada → abierta` (reabrir con motivo) solo secretaría.
- Form. 884 B solo para alumnos con definitiva desaprobada (no ausentes).
- PDF con marca de agua "BORRADOR" mientras la mesa no esté cerrada.
- Supabase región `sa-east-1`. RLS activado en **todas** las tablas de `public`.
- Marca: negro `#0A0A0A`, amarillo `#FFD700`, rojo `#CC1111`, verde aprobado `#15803D`; títulos Bebas Neue, texto Nunito; texto base 18px, objetivos táctiles ≥ 48px.

## Review Focus

1. **Docente en dos escuelas / escuela suspendida:** al entrar a la escuela A no ve nada de la B; si la escuela está suspendida, ningún miembro (salvo el dueño) lee ni escribe nada de ella. → Task 3, `aislamiento.test.ts`.
2. **Nota cargada sin conexión que llega después del cierre:** el cambio se rechaza, se informa al docente y no queda reintentándose para siempre ni se pierde en silencio. → Task 6.
3. **Excel real de secretaría:** DNI como número o con puntos ("45.123.456"), filas vacías, encabezados con tildes/mayúsculas distintas, DNI repetido en el archivo. → Task 5.
4. **Nombres con caracteres fuera de la fuente estándar del PDF** (ej. "Gülşen", emojis): el PDF se genera igual. → Task 4.
5. **Nota corregida de desaprobada a aprobada:** el 884 B que se había cargado deja de exigirse para entregar y no se imprime. → Task 2 (`validarEntrega`) y Task 4 (`generarActasIndividuales` recibe solo desaprobados) y Task 3 (`entregar_mesa`).

---

## Estructura de archivos

```
actas/
  package.json, next.config.ts, tsconfig.json, vitest.config.ts, .env.example
  supabase/migrations/
    20261215000001_esquema.sql        tablas, enums, checks
    20261215000002_permisos.sql       funciones es_miembro/es_superadmin/es_tribunal + RLS
    20261215000003_auditoria.sql      trigger de auditoría + protección de inscripciones
    20261215000004_flujo_mesa.sql     RPC de estados + siguiente_folio
  tests/db/
    harness.ts                         Postgres efímero + stub de auth + helpers
    aislamiento.test.ts, flujo-mesa.test.ts, auditoria.test.ts, folio.test.ts
  src/lib/dominio/
    tipos.ts, notas.ts, mesa.ts       reglas puras
  src/lib/pdf/
    texto.ts, acta-volante.ts, acta-individual.ts
  src/lib/importar/alumnos.ts
  src/lib/offline/cola.ts
  src/lib/supabase/servidor.ts, navegador.ts, admin.ts
  src/components/                     CasilleroNota, SelectorValoracion, TarjetaMesa, ...
  src/app/
    login/, elegir-escuela/
    e/[escuelaId]/docente/...
    e/[escuelaId]/secretaria/...
    e/[escuelaId]/directivo/...
    dueno/...
    api/pdf/[mesaId]/volante/route.ts, api/pdf/[mesaId]/individuales/route.ts
```

---

### Task 1: Proyecto base + reglas de notas

**Files:**
- Create: `actas/` (Next.js + Tailwind + Vitest), `actas/src/lib/dominio/tipos.ts`, `actas/src/lib/dominio/notas.ts`
- Test: `actas/src/lib/dominio/notas.test.ts`

**Interfaces:**
- Produces:
  - `type TipoMesa = 'complementario'|'coloquio'|'previo_regular'|'previo_libre'`, `TIPO_MESA_ETIQUETA: Record<TipoMesa,string>`
  - `type Valoracion = 'muy_bien'|'bien'|'regular'|'mal'|'no_contesto'`, `VALORACION_ETIQUETA: Record<Valoracion,string>`
  - `type EstadoMesa = 'borrador'|'abierta'|'entregada'|'cerrada'`
  - `notaEnLetras(n: number): string`
  - `parsearNota(texto: string): number | null`
  - `resultado(definitiva: number|null, ausente: boolean, notaAprobacion: number): 'aprobado'|'desaprobado'|'ausente'|'pendiente'`

- [ ] **Step 1: Crear el proyecto**

Run: `npx create-next-app@latest actas --ts --tailwind --app --src-dir --eslint --no-turbopack --import-alias "@/*" --use-npm` y luego `cd actas && npm i -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom`. Agregar `"test": "vitest run"` en `package.json` y `vitest.config.ts` con `environment: 'jsdom'` y alias `@` → `src`.

- [ ] **Step 2: Escribir tests que fallan** (`notas.test.ts`)

```ts
expect(notaEnLetras(1)).toBe('uno'); expect(notaEnLetras(7)).toBe('siete'); expect(notaEnLetras(10)).toBe('diez')
expect(() => notaEnLetras(0)).toThrow(RangeError); expect(() => notaEnLetras(7.5)).toThrow(RangeError)
expect(parsearNota(' 7 ')).toBe(7); expect(parsearNota('10')).toBe(10)
for (const t of ['', '0', '11', '7.5', '7,5', 'abc', '-3']) expect(parsearNota(t)).toBeNull()
expect(resultado(7, false, 7)).toBe('aprobado'); expect(resultado(6, false, 7)).toBe('desaprobado')
expect(resultado(6, false, 6)).toBe('aprobado'); expect(resultado(null, true, 7)).toBe('ausente')
expect(resultado(9, true, 7)).toBe('ausente'); expect(resultado(null, false, 7)).toBe('pendiente')
expect(VALORACION_ETIQUETA.no_contesto).toBe('No Contestó'); expect(TIPO_MESA_ETIQUETA.previo_libre).toBe('Previo libre')
```

- [ ] **Step 3: Correr** `npm test` → FAIL (módulo inexistente).
- [ ] **Step 4: Implementar** `tipos.ts` y `notas.ts` con las firmas de arriba.
- [ ] **Step 5: Correr** `npm test` → PASS.
- [ ] **Step 6: Commit** `git add actas && git commit -m "actas: proyecto base y reglas de notas"`

---

### Task 2: Reglas de mesa (totales, paginación, validación de entrega)

**Files:**
- Create: `actas/src/lib/dominio/mesa.ts`
- Test: `actas/src/lib/dominio/mesa.test.ts`

**Interfaces:**
- Consumes: Task 1 (`resultado`, `Valoracion`)
- Produces:
  ```ts
  type ItemValorado = { texto: string; valoracion: Valoracion | null }
  type ActaIndividual = { temaElegido: ItemValorado; temaTribunal: ItemValorado; preguntas: ItemValorado[]; observaciones: string }
  type Inscripcion = { id: string; nroOrden: number; nroPermiso: string; dni: string; apellido: string; nombres: string;
    notaEscrito: number|null; notaOral: number|null; notaDefinitiva: number|null;
    unidadesEscrito: number|null; unidadesOral: number|null; ausente: boolean; actaIndividual: ActaIndividual|null }
  type Totales = { total: number; aprobados: number; aplazados: number; ausentes: number }
  calcularTotales(ins: Inscripcion[], notaAprobacion: number): Totales
  paginarActa(ins: Inscripcion[], folioInicial: number): { folio: number; filas: Inscripcion[] }[]
  validarEntrega(ins: Inscripcion[], notaAprobacion: number): string[]
  desaprobados(ins: Inscripcion[], notaAprobacion: number): Inscripcion[]
  ```

- [ ] **Step 1: Tests que fallan**

```ts
// helper ins(n, overrides) arma inscripciones de prueba
expect(calcularTotales([def(7), def(4), aus(), def(10)], 7)).toEqual({ total: 4, aprobados: 2, aplazados: 1, ausentes: 1 })
expect(paginarActa(lista(0), 12)).toEqual([{ folio: 12, filas: [] }])
expect(paginarActa(lista(24), 12).map(p => p.folio)).toEqual([12])
expect(paginarActa(lista(25), 12).map(p => [p.folio, p.filas.length])).toEqual([[12, 24], [13, 1]])
expect(paginarActa(lista(3), 1)[0].filas.map(f => f.nroOrden)).toEqual([1, 2, 3]) // ordena por nroOrden
expect(validarEntrega([], 7)).toEqual(['La mesa no tiene alumnos inscriptos.'])
expect(validarEntrega([sinNota('PÉREZ', 'Juan')], 7)).toEqual(['PÉREZ, Juan: falta la nota definitiva o marcar Ausente.'])
expect(validarEntrega([def(4, { apellido: 'GÓMEZ', nombres: 'Ana', actaIndividual: null })], 7))
  .toEqual(['GÓMEZ, Ana: falta completar el acta individual (tema elegido y su valoración).'])
expect(validarEntrega([def(4, { actaIndividual: actaConTemaElegido() })], 7)).toEqual([])
// Review Focus 5: corregida a aprobada, el acta individual vieja no se exige
expect(validarEntrega([def(8, { actaIndividual: null })], 7)).toEqual([])
expect(desaprobados([def(8, { actaIndividual: actaConTemaElegido() }), def(3), aus()], 7)).toHaveLength(1)
```

- [ ] **Step 2: Correr** `npm test -- mesa` → FAIL.
- [ ] **Step 3: Implementar** `mesa.ts`. Un acta individual está completa si `temaElegido.texto.trim() !== ''` y `temaElegido.valoracion !== null`.
- [ ] **Step 4: Correr** → PASS.
- [ ] **Step 5: Commit** `"actas: reglas de mesa (totales, paginación, entrega)"`

---

### Task 3: Base de datos, permisos, auditoría y flujo de estados

**Files:**
- Create: las 4 migraciones de `actas/supabase/migrations/`, `actas/tests/db/harness.ts`, `actas/tests/db/{aislamiento,flujo-mesa,auditoria,folio}.test.ts`, `actas/vitest.db.config.ts`
- Modify: `actas/package.json` (script `"test:db": "vitest run -c vitest.db.config.ts"`; dev dep `pg`, `@types/pg`)

**Interfaces:**
- Produces (tablas `public`): `escuelas(id uuid, nombre, numero, localidad, logo_url, nota_aprobacion int default 7 check 1..10, activa bool default true)`, `perfiles(id uuid = auth.users.id, apellido, nombres, dni, es_superadmin bool)`, `membresias(perfil_id, escuela_id, rol text check in ('secretaria','docente','directivo'), unique(perfil_id,escuela_id,rol))`, `espacios_curriculares(id, escuela_id, nombre, unique(escuela_id,nombre))`, `alumnos(id, escuela_id, dni, apellido, nombres, anio int check 1..7, division, turno check in ('mañana','tarde','noche'), unique(escuela_id,dni))`, `mesas(id, escuela_id, tipo tipo_mesa, espacio_id, anio, division, turno, fecha date, hora time, libro_nro int, folio_nro int, presidente_id, vocal1_id, vocal2_id, estado estado_mesa default 'borrador', cerrada_por, cerrada_en)`, `inscripciones(id, mesa_id, alumno_id, nro_orden, nro_permiso text, nota_escrito/oral/definitiva int check 1..10, unidades_escrito/oral int, ausente bool, unique(mesa_id,alumno_id))`, `actas_individuales(inscripcion_id pk, tema_elegido text, tema_elegido_val valoracion, tema_tribunal text, tema_tribunal_val valoracion, preguntas jsonb default '[]' check jsonb_array_length <= 5, observaciones text)`, `auditoria(id bigserial, escuela_id, tabla, registro_id, campo, valor_anterior, valor_nuevo, perfil_id, motivo, creado_en)`.
- Produces (RPC, todas `security definer`, `raise exception` con mensaje en español si no corresponde): `abrir_mesa(p_mesa uuid)`, `entregar_mesa(p_mesa uuid)`, `devolver_mesa(p_mesa uuid)`, `cerrar_mesa(p_mesa uuid)`, `reabrir_mesa(p_mesa uuid, p_motivo text)`, `siguiente_folio(p_escuela uuid, p_libro int) returns int`.
- Produces (helpers SQL): `es_superadmin() bool`, `es_miembro(p_escuela uuid, p_roles text[]) bool` (falso si la escuela está inactiva), `es_tribunal(p_mesa uuid) bool`.

- [ ] **Step 1: Harness** (`harness.ts`): `initdb` en un dir temporal con `/usr/lib/postgresql/16/bin`, `pg_ctl start` en el puerto 54329; crear roles `anon`, `authenticated`, `service_role`; schema `auth` con `auth.users(id uuid pk, email text)` y `auth.uid()` = `nullif(current_setting('request.jwt.claim.sub', true), '')::uuid`; aplicar migraciones en orden. Exportar `crearEscuela(opts)`, `crearUsuario(rol, escuelaId)`, `comoUsuario<T>(uid: string, fn: (c: PoolClient) => Promise<T>)` (transacción con `set local role authenticated` y `set_config('request.jwt.claim.sub', uid, true)`), `comoAdmin(fn)`.

- [ ] **Step 2: Tests que fallan**

`aislamiento.test.ts`:
- docente con membresía en A y B: `select * from alumnos where escuela_id = B` como él devuelve solo lo de B; un usuario solo de A no ve ninguna fila de B en `alumnos`, `mesas`, `inscripciones`, `auditoria`.
- docente ve mesas donde es tribunal y estado ≠ `borrador`; no ve mesas donde no es tribunal.
- docente no puede `insert` en `alumnos` ni `mesas` (error de RLS).
- **Review Focus 1:** `update escuelas set activa=false` (como admin) ⇒ secretaria de esa escuela lee 0 filas de `alumnos` y su `insert` falla; el superadmin sigue leyendo.

`flujo-mesa.test.ts`:
- `abrir_mesa` por secretaria: borrador→abierta; por docente: error `'Solo secretaría puede abrir la mesa.'`.
- con mesa abierta, vocal actualiza `nota_definitiva`: ok; docente que no es tribunal: 0 filas afectadas.
- `entregar_mesa` por vocal: error `'Solo el presidente del tribunal puede entregar la mesa.'`.
- `entregar_mesa` con un alumno sin nota: error que contiene `'falta la nota definitiva'`; con mesa sin inscriptos: error `'La mesa no tiene alumnos inscriptos.'`.
- desaprobado (nota 4, aprobación 7) sin acta individual: error que contiene `'acta individual'`; corregida a 8 ⇒ entrega ok (**Review Focus 5**).
- `cerrar_mesa` desde abierta: error; desde entregada: ok, setea `cerrada_por`/`cerrada_en`.
- con mesa cerrada, `update inscripciones` por cualquiera (incluida secretaria): error `'El acta está cerrada.'`; `update actas_individuales`: mismo error.
- `reabrir_mesa(m, '  ')`: error `'Indicá el motivo de la reapertura.'`; con motivo: estado abierta y fila en `auditoria` con `motivo`.
- docente no puede cambiar `alumno_id`, `nro_permiso` ni `nro_orden` de una inscripción (error `'Solo secretaría puede modificar ese dato.'`).
- tribunal con dos integrantes iguales o con alguien que no es docente de la escuela: `insert` en `mesas` falla.

`auditoria.test.ts`: cambiar `nota_definitiva` 4→8 genera fila `(tabla='inscripciones', campo='nota_definitiva', valor_anterior='4', valor_nuevo='8', perfil_id=<uid>)`; un update sin cambios no genera fila; directivo puede leer auditoría, docente no.

`folio.test.ts`: libro sin mesas ⇒ `siguiente_folio = 1`; mesa en folio 1 con 30 inscriptos (2 hojas) ⇒ 3; mesa en otro libro no cuenta; mesa sin inscriptos ocupa 1 hoja.

- [ ] **Step 3: Correr** `npm run test:db` → FAIL.
- [ ] **Step 4: Implementar migraciones.** RLS en todas las tablas. Escritura de `estado` solo por RPC (policy de `update` en `mesas` permite a secretaría editar datos solo en `borrador` y un trigger impide cambiar `estado` fuera de las RPC usando `current_setting('actas.transicion', true)`). Trigger `before update` en `inscripciones`/`actas_individuales` para cerrada y columnas restringidas; trigger `after update` de auditoría (`security definer`) que recorre columnas cambiadas con `jsonb_each` sobre `to_jsonb(new)`/`to_jsonb(old)`.
- [ ] **Step 5: Correr** `npm run test:db` → PASS.
- [ ] **Step 6: Commit** `"actas: esquema, RLS, auditoría y flujo de mesas"`

---

### Task 4: PDF Form. 884 EX y Form. 884 B

**Files:**
- Create: `actas/src/lib/pdf/texto.ts`, `actas/src/lib/pdf/acta-volante.ts`, `actas/src/lib/pdf/acta-individual.ts`
- Test: `actas/src/lib/pdf/pdf.test.ts` (environment `node`)

**Interfaces:**
- Consumes: Task 1 (`notaEnLetras`, etiquetas), Task 2 (`Inscripcion`, `paginarActa`, `calcularTotales`, `desaprobados`)
- Produces:
  ```ts
  type DatosMesaPdf = { establecimiento: string; tipo: TipoMesa; espacio: string; anio: number; division: string; turno: string;
    fecha: string /* YYYY-MM-DD */; libroNro: number|null; folioNro: number|null; localidad: string;
    presidente: string; vocal1: string; vocal2: string; notaAprobacion: number; borrador: boolean }
  sanitizarWinAnsi(s: string): string
  generarActaVolante(mesa: DatosMesaPdf, ins: Inscripcion[]): Promise<Uint8Array>
  generarActasIndividuales(mesa: DatosMesaPdf, ins: Inscripcion[]): Promise<Uint8Array> // filtra con desaprobados()
  ```

- [ ] **Step 1: Tests que fallan** (leer texto con `pdfjs-dist/legacy/build/pdf.mjs`, helper `textoPorPagina(bytes): Promise<string[]>`)

```ts
expect(sanitizarWinAnsi('Gülşen 😀 Ñuñez')).toBe('Gülsen  Ñuñez') // ş→s por NFD, sin emoji
const v = await textoPorPagina(await generarActaVolante(mesa({ folioNro: 12 }), lista(25)))
expect(v).toHaveLength(2)
expect(v[0]).toContain('Acta volante de exámenes'); expect(v[0]).toContain('Form.884 EX.')
expect(v[0]).toContain('12'); expect(v[1]).toContain('13')
expect(v[1]).toContain('A continuación del último alumno deberá firmar el Secretario')
expect(v[1]).toMatch(/Total de alumnos\s*25/)
expect(v[0]).not.toContain('Total de alumnos') // totales y firmas solo en la última hoja
expect(textoDe(await generarActaVolante(mesa(), [aus()]))).toContain('AUS.')
expect(textoDe(await generarActaVolante(mesa({ borrador: true }), lista(1)))).toContain('BORRADOR')
expect(textoDe(await generarActaVolante(mesa({ borrador: false }), lista(1)))).not.toContain('BORRADOR')
// Review Focus 4
await expect(generarActaVolante(mesa(), [def(7, { apellido: 'YILMAZ', nombres: 'Gülşen 😀' })])).resolves.toBeInstanceOf(Uint8Array)
const b = await textoPorPagina(await generarActasIndividuales(mesa(), [def(4, { actaIndividual: actaCompleta('Funciones', 'bien') }), def(8), aus()]))
expect(b).toHaveLength(1)
expect(b[0]).toContain('Acta individual de examen'); expect(b[0]).toContain('Form. 884 B.')
expect(b[0]).toContain('Funciones'); expect(b[0]).toContain('cuatro')
expect(b[0]).toContain('PRIMERA PARTE DEL EXAMEN GENERAL ORAL'); expect(b[0]).toContain('Firma Presidente')
```

- [ ] **Step 2: Correr** → FAIL.
- [ ] **Step 3: Implementar.** A4 (595.28 × 841.89 pt), Helvetica/Helvetica-Bold estándar; todo texto pasa por `sanitizarWinAnsi` (NFD, quitar marcas combinantes solo si el carácter base resultante no es WinAnsi; conservar á é í ó ú ñ Ñ ü). Layout siguiendo campo por campo §10 del spec y las fotos de los formularios. En 884 B, la columna elegida lleva "X" y las demás una línea diagonal. Fecha impresa como día/mes/año separados en 884 EX y "Lugar y Fecha: <localidad>, <d> de <mes> de <aaaa>" en 884 B. Marca de agua "BORRADOR" en diagonal, gris claro.
- [ ] **Step 4: Correr** → PASS.
- [ ] **Step 5: Verificación visual.** Script `actas/scripts/pdf-muestra.ts` escribe `muestra-volante.pdf` y `muestra-individual.pdf`; renderizar a PNG con Playwright (abrir el PDF con pdf.js) y comparar a ojo contra las fotos de los formularios. Corregir posiciones hasta que coincidan.
- [ ] **Step 6: Commit** `"actas: PDF Form. 884 EX y 884 B"`

---

### Task 5: Importación de alumnos desde Excel

**Files:**
- Create: `actas/src/lib/importar/alumnos.ts`
- Test: `actas/src/lib/importar/alumnos.test.ts`

**Interfaces:**
- Produces:
  ```ts
  type AlumnoNuevo = { dni: string; apellido: string; nombres: string; anio: number; division: string; turno: 'mañana'|'tarde'|'noche' }
  parsearAlumnos(archivo: ArrayBuffer): { validos: AlumnoNuevo[]; errores: { fila: number; mensaje: string }[] }
  ```

- [ ] **Step 1: Tests que fallan** (armar libros con `XLSX.utils.aoa_to_sheet` → `XLSX.write(..., {type:'array'})`)

```ts
// encabezados tolerantes: 'dni', 'APELLIDO', 'Nombres', 'Año'/'anio'/'Curso', 'División'/'division'/'Div', 'Turno'
validos[0] === { dni: '45123456', apellido: 'PÉREZ', nombres: 'Juan Ignacio', anio: 3, division: 'B', turno: 'mañana' }
// DNI numérico 45123456, '45.123.456' y ' 45 123 456 ' → '45123456'
// filas totalmente vacías: ignoradas, sin error
// fila 4 con DNI '123' → { fila: 4, mensaje: 'DNI inválido: debe tener 7 u 8 números.' }
// DNI repetido en filas 2 y 5 → error en fila 5: 'DNI repetido en el archivo (ya está en la fila 2).'
// turno 'TM'/'M'/'Manana' → 'mañana'; 'TT'/'T' → 'tarde'; 'TN'/'N'/'vespertino' → 'noche'; 'xyz' → error 'Turno no reconocido: xyz.'
// año 0 u 8 → error 'Año inválido: debe ser de 1 a 7.'
// falta la columna DNI → errores = [{ fila: 1, mensaje: 'Falta la columna DNI.' }], validos = []
// apellido se guarda en MAYÚSCULAS; nombres con trim y espacios colapsados
```

- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar** con `xlsx`, primera hoja, fila 1 = encabezados (comparar sin tildes, minúsculas). **Step 4: Correr** → PASS.
- [ ] **Step 5: Commit** `"actas: importación de alumnos desde Excel"`

---

### Task 6: Cola de cambios sin conexión

**Files:**
- Create: `actas/src/lib/offline/cola.ts`
- Test: `actas/src/lib/offline/cola.test.ts` (con `import 'fake-indexeddb/auto'`)

**Interfaces:**
- Produces:
  ```ts
  type CambioNota = { inscripcionId: string; campo: 'nota_escrito'|'nota_oral'|'nota_definitiva'|'unidades_escrito'|'unidades_oral'|'ausente'|'acta_individual'; valor: unknown; creadoEn: number }
  class ErrorPermanente extends Error {}
  encolar(c: CambioNota): Promise<void>                // clave inscripcionId+campo: el último valor reemplaza al anterior
  pendientes(): Promise<CambioNota[]>
  procesarCola(enviar: (c: CambioNota) => Promise<void>): Promise<{ enviados: number; pendientes: number; rechazados: { cambio: CambioNota; motivo: string }[] }>
  ```

- [ ] **Step 1: Tests que fallan**
  - encolar dos veces el mismo `inscripcionId+campo` ⇒ `pendientes()` tiene 1 con el último valor.
  - `enviar` ok ⇒ `{ enviados: 1, pendientes: 0 }` y cola vacía.
  - `enviar` lanza `TypeError('Failed to fetch')` ⇒ queda pendiente.
  - **Review Focus 2:** `enviar` lanza `ErrorPermanente('El acta está cerrada.')` ⇒ sale de la cola y aparece en `rechazados` con ese motivo.
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar** con `idb-keyval` (store `actas-cola`). **Step 4: Correr** → PASS.
- [ ] **Step 5: Commit** `"actas: cola de cambios sin conexión"`

---

### Task 7: Ingreso, elección de escuela y estructura de la app

**Files:**
- Create: `actas/src/lib/supabase/{servidor,navegador,admin}.ts`, `actas/src/middleware.ts`, `actas/src/lib/sesion.ts`, `actas/src/app/login/page.tsx`, `actas/src/app/elegir-escuela/page.tsx`, `actas/src/app/e/[escuelaId]/layout.tsx`, `actas/src/app/globals.css` (tema), `actas/.env.example`
- Test: `actas/src/lib/sesion.test.ts`

**Interfaces:**
- Produces:
  - `type Membresia = { escuelaId: string; escuelaNombre: string; rol: 'secretaria'|'docente'|'directivo' }`
  - `destinoTrasLogin(m: Membresia[], esSuperadmin: boolean): string`
  - `rutaInicio(escuelaId: string, rol: Membresia['rol']): string` → `/e/{id}/secretaria` | `/e/{id}/docente` | `/e/{id}/directivo`
  - `crearClienteServidor()`, `crearClienteNavegador()`, `crearClienteAdmin()` (service role, solo servidor)
  - `requerirRol(escuelaId: string, roles: Membresia['rol'][]): Promise<{ perfilId: string; rol: Membresia['rol'] }>` (redirige a `/login` o `/elegir-escuela`)

- [ ] **Step 1: Tests que fallan:** `destinoTrasLogin([], false)` → `'/sin-acceso'`; `([], true)` → `'/dueno'`; una membresía docente en X → `'/e/X/docente'`; dos membresías (o dos roles en la misma escuela) → `'/elegir-escuela'`.
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar** `sesion.ts`, clientes Supabase, middleware que refresca sesión y protege `/e/*` y `/dueno`. Login: email + contraseña, botón grande "Entrar", enlace "Olvidé mi contraseña" (`resetPasswordForEmail`). Elegir escuela: una tarjeta grande por escuela+rol. Layout `/e/[escuelaId]`: barra superior con nombre de escuela y "Salir". Tema Tailwind con los colores y fuentes de Global Constraints (`next/font/google` para Bebas Neue y Nunito). Página `/sin-acceso` con texto "Tu usuario todavía no está asignado a ninguna escuela. Pedile a secretaría que te agregue."
- [ ] **Step 4: Correr** `npm test` y `npm run build` → PASS.
- [ ] **Step 5: Commit** `"actas: ingreso, elección de escuela y estructura"`

---

### Task 8: Secretaría — alumnos, espacios curriculares y docentes

**Files:**
- Create: `actas/src/app/e/[escuelaId]/secretaria/{page,alumnos/page,alumnos/importar/page,espacios/page,docentes/page}.tsx`, `actas/src/app/e/[escuelaId]/secretaria/acciones-personas.ts`
- Test: `actas/src/app/e/[escuelaId]/secretaria/acciones-personas.test.ts`

**Interfaces:**
- Consumes: Task 5 `parsearAlumnos`, Task 7 `requerirRol`, clientes Supabase.
- Produces (server actions, devuelven `{ ok: true } | { ok: false; error: string }`):
  - `importarAlumnos(escuelaId: string, alumnos: AlumnoNuevo[])` → upsert por `(escuela_id, dni)`, devuelve también `{ creados, actualizados }`
  - `guardarAlumno(escuelaId, a: AlumnoNuevo & { id?: string })`
  - `guardarEspacio(escuelaId, nombre: string)`
  - `invitarDocente(escuelaId, d: { email: string; apellido: string; nombres: string; dni: string; rol: 'docente'|'directivo'|'secretaria' })`

- [ ] **Step 1: Tests que fallan** (cliente admin simulado con `vi.fn()`): `invitarDocente` con email ya registrado en otra escuela **no** llama a `inviteUserByEmail` y solo inserta la membresía; con email nuevo llama a `inviteUserByEmail` con `redirectTo` a `/login` y crea perfil + membresía; email inválido ⇒ `{ ok: false, error: 'Email inválido.' }`; `importarAlumnos` separa creados/actualizados según DNI existente.
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar** acciones y páginas. Importar: subir archivo → vista previa con tabla de válidos y lista de errores por fila → botón "Importar N alumnos". Plantilla descargable `plantilla-alumnos.xlsx` con los encabezados. Panel de secretaría: accesos grandes a Mesas, Alumnos, Materias, Docentes, Para el SGE.
- [ ] **Step 4: Correr** `npm test` → PASS.
- [ ] **Step 5: Commit** `"actas: secretaría gestiona alumnos, materias y docentes"`

---

### Task 9: Secretaría — mesas, inscripción, revisión, cierre, PDF y vista SGE

**Files:**
- Create: `actas/src/app/e/[escuelaId]/secretaria/mesas/{page,nueva/page,[mesaId]/page}.tsx`, `.../mesas/acciones-mesas.ts`, `.../sge/page.tsx`, `actas/src/app/api/pdf/[mesaId]/volante/route.ts`, `actas/src/app/api/pdf/[mesaId]/individuales/route.ts`, `actas/src/lib/datos/mesa.ts`
- Test: `actas/src/lib/datos/mesa.test.ts`

**Interfaces:**
- Consumes: Task 2, Task 3 (RPC y `siguiente_folio`), Task 4 generadores.
- Produces:
  - `filaAInscripcion(fila: FilaInscripcionDb): Inscripcion` y `filaADatosMesaPdf(mesa: FilaMesaDb, escuela: FilaEscuelaDb, tribunal: Record<string,string>): DatosMesaPdf` en `lib/datos/mesa.ts` (mapeo snake_case → camelCase; `borrador = estado !== 'cerrada'`)
  - `obtenerMesaCompleta(cliente, mesaId): Promise<{ mesa: FilaMesaDb; escuela: FilaEscuelaDb; inscripciones: Inscripcion[]; tribunal: Record<string,string> }>`
  - server actions: `crearMesa`, `inscribirAlumnos(mesaId, alumnoIds: string[])` (asigna `nro_orden` alfabético), `actualizarInscripcion(id, { nroPermiso?, nroOrden? })`, `abrirMesa`, `devolverMesa`, `cerrarMesa`, `reabrirMesa(mesaId, motivo)` — cada una llama a su RPC y traduce el mensaje de error de Postgres a `{ ok:false, error }`.
  - Rutas PDF: `GET` devuelve `application/pdf` con `Content-Disposition: inline; filename="acta-volante-<espacio>-<fecha>.pdf"`; 404 si RLS no devuelve la mesa.

- [ ] **Step 1: Tests que fallan:** `filaAInscripcion` mapea `acta_individual` nula y con preguntas; `filaADatosMesaPdf` pone `borrador: true` para `entregada` y `false` para `cerrada`; usa nombres de tribunal "APELLIDO, Nombres".
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar.** Nueva mesa: un formulario en un solo paso — tipo (4 botones grandes), materia, año/división/turno, fecha, hora, tribunal (3 selectores de docentes, sin repetir), libro y folio (prellenado con `siguiente_folio`). Detalle de mesa: estado con color, lista de inscriptos editable (agregar/quitar alumnos con buscador por apellido o DNI, Nº de permiso por fila), totales, botones según estado (Abrir para el tribunal / Devolver al tribunal / Cerrar acta / Reabrir con motivo), descargas "Acta volante (PDF)" y "Actas individuales (PDF)" (esta última deshabilitada si no hay desaprobados). Vista SGE: mesas cerradas filtrables por fecha, tabla DNI · Apellido y nombres · Definitiva/AUS en el orden del acta, botón "Copiar" por mesa.
- [ ] **Step 4: Correr** `npm test` y `npm run build` → PASS.
- [ ] **Step 5: Commit** `"actas: secretaría arma, cierra e imprime mesas"`

---

### Task 10: Docente — carga de notas y acta individual

**Files:**
- Create: `actas/src/components/{CasilleroNota,SelectorValoracion,TarjetaMesa,EstadoConexion}.tsx`, `actas/src/app/e/[escuelaId]/docente/{page,mesa/[mesaId]/page,mesa/[mesaId]/alumno/[inscripcionId]/page}.tsx`, `.../docente/acciones-docente.ts`
- Test: `actas/src/components/{CasilleroNota,SelectorValoracion}.test.tsx`, `actas/src/app/e/[escuelaId]/docente/acciones-docente.test.ts`

**Interfaces:**
- Consumes: Task 1 (`parsearNota`, `notaEnLetras`, `resultado`), Task 2 (`validarEntrega`, `calcularTotales`), Task 6 cola, Task 9 `obtenerMesaCompleta`.
- Produces:
  - `<CasilleroNota etiqueta valor={number|null} notaAprobacion onCambio={(n:number|null)=>void} esDefinitiva? />`
  - `<SelectorValoracion valor={Valoracion|null} onCambio={(v)=>void} etiqueta />` (radiogroup de 5 botones)
  - server action `guardarCambio(c: CambioNota): Promise<void>` — lanza `ErrorPermanente` si Postgres responde `'El acta está cerrada.'` o error de permisos; lanza `Error` común en fallas de red.
  - `entregarMesa(mesaId)` → RPC `entregar_mesa`.

- [ ] **Step 1: Tests que fallan**
  - `CasilleroNota`: escribir "4" con `esDefinitiva` y aprobación 7 ⇒ muestra "cuatro" y `data-resultado="desaprobado"`; "8" ⇒ "ocho" y `aprobado`; "11" ⇒ texto "Nota de 1 a 10" y `onCambio` no se llama; input con `inputMode="numeric"`.
  - `SelectorValoracion`: 5 botones con las etiquetas exactas; click en "Bien" ⇒ `onCambio('bien')` y `aria-checked="true"` en ese botón.
  - `guardarCambio`: error Postgres `'El acta está cerrada.'` ⇒ rechaza con `ErrorPermanente`.
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar.** Inicio docente: secciones "Hoy", "Próximas", "Entregadas" con `TarjetaMesa` (materia, curso, tipo, hora, "12 de 18 cargados"). Mesa: lista de alumnos, cada fila con Escrito / Oral / Definitiva y botón "Ausente"; una fila arriba "Unidades evaluadas" (escrito/oral) que se copia a todos. Cada cambio: `encolar` → `procesarCola(guardarCambio)`; reintento al volver `online` y cada 15 s; `EstadoConexion` muestra "Guardado ✓", "Guardado en el teléfono, se enviará al volver la conexión" o, por cada rechazado, "No se pudo guardar la nota de PÉREZ, Juan: El acta está cerrada.". Al poner definitiva desaprobada, la fila muestra el botón rojo "Completar acta individual" que abre la pantalla del 884 B (tema elegido, tema del tribunal, preguntas 1 a 5 con "+ Agregar pregunta", observaciones), con sugerencias de temas usados antes en el mismo espacio curricular (`select distinct tema_elegido ...` limitado a 20). "Terminé la mesa" solo visible para el presidente; antes de llamar a la RPC muestra la lista de `validarEntrega` si no está vacía. Mesa entregada o cerrada: todo en solo lectura.
- [ ] **Step 4: Correr** `npm test` y `npm run build` → PASS.
- [ ] **Step 5: Commit** `"actas: docente carga notas y actas individuales"`

---

### Task 11: Directivo (reportes) y panel del dueño

**Files:**
- Create: `actas/src/app/e/[escuelaId]/directivo/page.tsx`, `actas/src/lib/dominio/reportes.ts`, `actas/src/app/dueno/{page,escuelas/nueva/page}.tsx`, `actas/src/app/dueno/acciones-dueno.ts`
- Test: `actas/src/lib/dominio/reportes.test.ts`, `actas/src/app/dueno/acciones-dueno.test.ts`

**Interfaces:**
- Produces:
  - `resumenPorEspacio(filas: { espacio: string; anio: number; division: string; definitiva: number|null; ausente: boolean }[], notaAprobacion: number): { espacio: string; curso: string; inscriptos: number; aprobados: number; aplazados: number; ausentes: number }[]` ordenado por espacio y curso
  - `crearEscuela(d: { nombre; numero; localidad; notaAprobacion?: number; emailSecretaria; apellido; nombres; dni })`, `cambiarEstadoEscuela(id: string, activa: boolean)` — ambas verifican `es_superadmin` y si no, `{ ok:false, error:'No autorizado.' }`.

- [ ] **Step 1: Tests que fallan:** `resumenPorEspacio` agrupa por espacio+curso ("3° B") y cuenta con aprobación 7; `crearEscuela` sin superadmin ⇒ No autorizado; con superadmin crea escuela con `nota_aprobacion` 7 por defecto e invita a secretaría.
- [ ] **Step 2: Correr** → FAIL. **Step 3: Implementar.** Directivo: listado de mesas (solo lectura, mismas vistas de detalle y PDF que secretaría sin botones de acción) + tabla de resumen con filtro por fecha. Dueño: lista de escuelas con estado y botón Activar/Suspender (con confirmación), formulario de alta.
- [ ] **Step 4: Correr** `npm test` y `npm run build` → PASS.
- [ ] **Step 5: Commit** `"actas: reportes del directivo y panel del dueño"`

---

### Task 12: Puesta en línea (requiere aprobación del usuario)

**Files:**
- Create: `actas/README.md` (cómo correr, variables, cómo dar de alta el dueño), `actas/supabase/seed-dueno.sql`
- Modify: ninguno de código.

- [ ] **Step 1:** Pedir al usuario confirmación para crear el proyecto Supabase (región `sa-east-1`) y el proyecto Vercel en su cuenta; sin confirmación, detenerse acá.
- [ ] **Step 2:** Aplicar las 4 migraciones al proyecto Supabase; correr los advisors de seguridad y verificar que ninguna tabla figure sin RLS.
- [ ] **Step 3:** Configurar en Vercel `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `NEXT_PUBLIC_SITE_URL`; desplegar con root `actas/`.
- [ ] **Step 4:** Crear el usuario dueño y marcar `es_superadmin`; dar de alta "Rosarito Vera Peñaloza" con aprobación 7.
- [ ] **Step 5: Prueba de punta a punta en producción** con Playwright (viewport de celular): dueño crea escuela → secretaría importa 30 alumnos de un Excel de prueba, crea una mesa y la abre → presidente carga notas (una desaprobada con su 884 B, un ausente) y entrega → secretaría cierra → descargar ambos PDF y verificar 2 hojas en el volante con folios consecutivos. Luego borrar los datos de prueba.
- [ ] **Step 6: Commit** `"actas: documentación y puesta en línea"`
