# SCENE BREAKDOWN

| # | Unidad narrativa | Dur. | Escenario | Personajes | Elementos 3D o datos | Verificación del dato en pantalla |
|---|---|---|---|---|---|---|
| 1 | Gancho | 4 s | Duela de estudio, fondo negro | — | 4 anillos, medalla de oro, bici infantil | 4 títulos y oro 2004: [Seguro] |
| 2 | Origen | 5 s | Gimnasio de un club de barrio, Bahía Blanca | MANU_TEEN, papá (de espaldas) | Pin de mapa | [Seguro] |
| 3 | Corte juvenil | 4 s | Vestuario | MANU_TEEN | Lista de convocados (nombres ficticios) | [Probable] |
| 4 | Estirón | 5 s | Marco de puerta en casa | MANU_TEEN → MANU_PRO | Regla 3D hasta 1,98 m | [Seguro] altura |
| 5 | Draft 1999 | 11 s | Salón de draft genérico de 1999 | Público de silueta | Tablero 57/58, sello "D", "GINOBILLI" tachado | [Seguro] |
| 6 | Superación | 7 s | Arena plata y negra | MANU_PRO | Anillos 2003/05/07/14, placa HOF 2022 | [Seguro] |
| 7 | Bici I | 8 s | Calle residencial al amanecer | MANU_40 | — | [Seguro]: palabras de Manu transcritas por La Nación |
| 8 | Bici II, tesis | 9 s | Misma calle, contraluz | MANU_40, 2 niños pequeños de espaldas | — | [Seguro] |
| 9 | CTA y loop | 6 s | Fondo gráfico de la marca | MISTER DATO | Un 57 gigante | — |

## Reglas de producción
- **Sin logos oficiales:** ni NBA, ni Spurs, ni Euroliga, ni FIBA, ni Salón de la Fama, ni ESPN. Se usan los colores (plata y negro) y objetos genéricos. Si se muestra la "D" de ESPN, va como texto plano en tipografía neutra, sin el logo de ESPN.
- **Estadísticas 3D:** solo las de la tabla, todas verificadas.
- **Continuidad:** zurdo en todas las escenas. Mismo color de pelo y ojos. MANU_TEEN no puede verse más alto que sus compañeros.
- **Menores:** los hijos siempre de espaldas o en silueta.

## ⚠️ Decisiones abiertas (requieren al usuario)
1. **Personaje oficial MISTER DATO:** no se encontró ningún asset en el repositorio. Hace falta subir su hoja de personaje (frente, perfil y paleta) a `MISTER_DATO/01_BRAND/` o indicar dónde está. Hasta entonces, los prompts usan el marcador `{{MISTER_DATO_REF}}`.
2. **Parecido con Manu Ginóbili:** generar con IA el rostro reconocible de una persona real tiene riesgo de derechos de imagen y de políticas de las plataformas. La skill de marca Míster Dato 3.0 indica "sin caras de deportistas reales", y este brief pide "respetar sus características reconocibles". Los prompts están escritos en modo **estilizado** (rasgos generales, zurdo, número 20 y colores, sin parecido fotográfico). Si la marca quiere más parecido, la decisión y el riesgo son suyos.
