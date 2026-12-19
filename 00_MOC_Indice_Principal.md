<div align="right">

<sub>[Inicio](README.md) [ **Índice MOC** ] · [Trama principal](01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](04_PNJs/El_Viajero_Solitario.md) · [Acertijos](05_Acertijos_y_Materiales_Fisicos/Guia_Impresion_3D_y_Manualidades.md)</sub>

</div>

# Mapa de Contenido Maestro (MOC)

> [!TIP]
> **Optimizado para Obsidian Graph View y GitHub**
> Abre este archivo como nodo central en Obsidian para visualizar todas las conexiones entre capítulos, personajes, PNJs y acertijos físicos. Todos los enlaces emplean rutas Markdown relativas estándar para funcionar idénticamente en GitHub y en Obsidian.

## Estructura de conexiones de la campaña

```mermaid
flowchart TD
    MOC["00_MOC_Indice_Principal"] --> Trama["01_Trama_Principal"]
    Trama --> C1["Cap 1: España (Plato)"]
    Trama --> C2["Cap 2: Italia (Melodía)"]
    Trama --> C3["Cap 3: México (Luz)"]
    Trama --> C4["Cap 4: Nórdico (Gesto)"]
    Trama --> C5["Cap 5: Europa del Este (Recuerdo)"]

    C1 --> C6["Cap 6: Clímax (El Viajero Solitario)"]
    C2 --> C6
    C3 --> C6
    C4 --> C6
    C5 --> C6

    PJ1["PJ01: Alonso (Copiloto)"] -.-> C1
    PJ2["PJ02: Fiore (Copiloto)"] -.-> C2
    PJ3["PJ03: Xóchitl (Copiloto)"] -.-> C3
    PJ4["PJ04: Eirik (Copiloto)"] -.-> C4
    PJ5["PJ05: Zofia (Copiloto)"] -.-> C5

    C1 --- A1["Acertijo 01: Cryptex"]
    C2 --- A2["Acertijo 02: Villancicos"]
    C3 --- A3["Acertijo 03: Farolillo"]
    C4 --- A4["Acertijo 04: Sombras 3D"]
    C5 --- A5["Acertijo 05: Doce Platos"]
```

## 1. Núcleo de la trama

Documentos esenciales para comprender el arco completo, las reglas de relevos culturales y el control del ritmo durante la sesión:

- [Portada principal (README)](./README.md) — Resumen ejecutivo, tabla global y guía de inicio rápido.
- [01 · Sinopsis y El Nexo](./01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) — Visión onírica compartida, cosmología del Nexo, los cinco portales y tono visual.
- [02 · Guía del DM y Relevos](./01_Trama_Principal/02_Guia_del_DM_y_Relevos.md) — Protocolo de Copilotos Culturales, control del tiempo, adaptaciones para 4 jugadores o partidas cortas y herramientas de seguridad en mesa.
- [03 · Línea Temporal y Recompensas](./01_Trama_Principal/03_Linea_Temporal_y_Recompensas.md) — Cronograma minuto a minuto, el *Reloj del Solsticio* y tabla de las 5 Esencias de Hogar.

## 2. Capítulos y matriz de vínculos cruzados

Cada capítulo vincula una **región mágica**, un **copiloto cultural**, una **esencia de hogar**, un **PNJ clave** y un **acertijo tangible**:

| Capítulo | Copiloto | Esencia | PNJ Principal | Acertijo Físico |
| :--- | :--- | :--- | :--- | :--- |
| [Cap. 01 · España](./02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) | [Alonso de Estrellalba](./03_Personajes_Jugadores/PJ01_Guia_Espana.md) | **El Plato** (*Pan de la Estrella*) | [Don Gasparillo y los Serenos](./04_PNJs/PNJs_Secundarios_por_Region.md#1-españa-el-rastro-de-los-reyes) | [Cryptex del Roscón](./05_Acertijos_y_Materiales_Fisicos/Acertijo01_Cryptex_Roscon.md) |
| [Cap. 02 · Italia](./02_Capitulos/Cap02_Italia_La_Befana.md) | [Fiorenza «Fiore» Bellini](./03_Personajes_Jugadores/PJ02_Guia_Italia.md) | **La Melodía** (*Canción del Carbón Tibio*) | [La Befana](./04_PNJs/La_Befana.md) | [Villancicos de La Befana](./05_Acertijos_y_Materiales_Fisicos/Acertijo02_Villancicos_Befana.md) |
| [Cap. 03 · México](./02_Capitulos/Cap03_Mexico_Las_Posadas.md) | [Xóchitl Tlahui](./03_Personajes_Jugadores/PJ03_Guia_Mexico.md) | **La Luz** (*Chispa de Siete Puntas*) | [Los Guardianes del Umbral](./04_PNJs/PNJs_Secundarios_por_Region.md#2-méxico-las-posadas-y-los-umbrales) | [Farolillo de las Posadas](./05_Acertijos_y_Materiales_Fisicos/Acertijo03_Farolillo_Posadas.md) |
| [Cap. 04 · Nórdico](./02_Capitulos/Cap04_Nordico_Solsticio_de_Luz.md) | [Eirik «Farol» Sólsson](./03_Personajes_Jugadores/PJ04_Guia_Nordico.md) | **El Gesto** (*La Mano Tendida*) | [Astrid la Vigía del Alba](./04_PNJs/PNJs_Secundarios_por_Region.md#3-folclore-nórdico-el-bosque-boreal) | [Sombras del Solsticio](./05_Acertijos_y_Materiales_Fisicos/Acertijo04_Sombras_Solsticio.md) |
| [Cap. 05 · Europa del Este](./02_Capitulos/Cap05_Europa_del_Este_Doce_Platos.md) | [Zofia Kwiatkowska](./03_Personajes_Jugadores/PJ05_Guia_Europa_del_Este.md) | **El Recuerdo** (*Eco de la Silla Vacía*) | [Marek el Anfitrión de Invierno](./04_PNJs/PNJs_Secundarios_por_Region.md#4-europa-del-este-la-cabaña-de-los-doce-platos) | [Lógica de los Doce Platos](./05_Acertijos_y_Materiales_Fisicos/Acertijo05_Logica_Doce_Platos.md) |
| [Cap. 06 · Clímax](./02_Capitulos/Cap06_Climax_El_Viajero_Solitario.md) | *Los 5 unidos* | **El Banquete Compartido** | [El Viajero Solitario](./04_PNJs/El_Viajero_Solitario.md) | Combate ([Bestiario](./04_PNJs/Bestiario_Simbolico_Nv1.md)) + Diplomacia |

## 3. Directorio de personajes jugadores (Nivel 1)

Entrega cada archivo **por separado** al jugador correspondiente antes de la sesión:

- [PJ01 · Alonso de Estrellalba (España)](./03_Personajes_Jugadores/PJ01_Guia_Espana.md) — Guerrero Humano Nv. 1 · Vanguardia / Protector.
- [PJ02 · Fiorenza «Fiore» Bellini (Italia)](./03_Personajes_Jugadores/PJ02_Guia_Italia.md) — Barda Mediana Piesligeros Nv. 1 · Apoyo / Canción.
- [PJ03 · Xóchitl Tlahui (México)](./03_Personajes_Jugadores/PJ03_Guia_Mexico.md) — Clériga de la Luz Semielfa Nv. 1 · Sanación / Refugio.
- [PJ04 · Eirik «Farol» Sólsson (Folclore Nórdico)](./03_Personajes_Jugadores/PJ04_Guia_Nordico.md) — Explorador Enano de las Montañas Nv. 1 · Percepción / Guía.
- [PJ05 · Zofia Kwiatkowska (Europa del Este)](./03_Personajes_Jugadores/PJ05_Guia_Europa_del_Este.md) — Maga Alta Elfa Nv. 1 · Investigación / Memoria.

## 4. PNJs y criaturas

- [El Viajero Solitario](./04_PNJs/El_Viajero_Solitario.md) — Entidad central de la historia y objetivo del encuentro diplomático final.
- [La Befana](./04_PNJs/La_Befana.md) — Sabia guardiana de la chimenea del Capítulo 2.
- [PNJs Secundarios por Región](./04_PNJs/PNJs_Secundarios_por_Region.md) — Secundarios memorables con ganchos de rol y pistas para los acertijos.
- [Bestiario Simbólico (Nivel 1)](./04_PNJs/Bestiario_Simbolico_Nv1.md) — *Eco de Escarcha* (VD 1/8) y *Centinela del Vacío Menor* (VD 1/4).

## 5. Taller de acertijos físicos y manualidades

- [Guía Maestra de Impresión 3D y Manualidades](./05_Acertijos_y_Materiales_Fisicos/Guia_Impresion_3D_y_Manualidades.md) — Lista de la compra, tiempos de impresión, alternativas en cartulina y checklist del día anterior.
- [Acertijo 01 · Cryptex del Roscón](./05_Acertijos_y_Materiales_Fisicos/Acertijo01_Cryptex_Roscon.md) — Diseño 3D/cartón de 6 discos (clave `CORONA`) + enigmas de los Reyes.
- [Acertijo 02 · Villancicos de La Befana](./05_Acertijos_y_Materiales_Fisicos/Acertijo02_Villancicos_Befana.md) — 3 rondas musicales + mazo recortable de carbón y dulces.
- [Acertijo 03 · Farolillo de las Posadas](./05_Acertijos_y_Materiales_Fisicos/Acertijo03_Farolillo_Posadas.md) — Letanía en 4 puertas + plantilla ensamblable que revela la palabra `HOGAR`.
- [Acertijo 04 · Sombras del Solsticio](./05_Acertijos_y_Materiales_Fisicos/Acertijo04_Sombras_Solsticio.md) — Código OpenSCAD de 3 siluetas + prueba de linterna y runas de luz.
- [Acertijo 05 · Lógica de los Doce Platos](./05_Acertijos_y_Materiales_Fisicos/Acertijo05_Logica_Doce_Platos.md) — 12 fichas recortables/3D + 12 pistas verificadas de solución única.

## 6. Galería de ilustraciones (`assets/images/`)

| Archivo | Uso principal |
| :--- | :--- |
| [portada_nexo_navideno.png](./assets/images/portada_nexo_navideno.png) | Portada en `README.md` y `01_Sinopsis_y_El_Nexo.md` |
| [pjs_grupo_cinco_aventureros.png](./assets/images/pjs_grupo_cinco_aventureros.png) | Retrato grupal en `README.md` y fichas de PJ |
| [reg01_espana_magica.png](./assets/images/reg01_espana_magica.png) | [Capítulo 1 — España](./02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) |
| [reg02_italia_befana.png](./assets/images/reg02_italia_befana.png) | [Capítulo 2 — Italia](./02_Capitulos/Cap02_Italia_La_Befana.md) |
| [reg03_mexico_posadas.png](./assets/images/reg03_mexico_posadas.png) | [Capítulo 3 — México](./02_Capitulos/Cap03_Mexico_Las_Posadas.md) |
| [reg04_nordico_solsticio.png](./assets/images/reg04_nordico_solsticio.png) | [Capítulo 4 — Nórdico](./02_Capitulos/Cap04_Nordico_Solsticio_de_Luz.md) |
| [reg05_este_doce_platos.png](./assets/images/reg05_este_doce_platos.png) | [Capítulo 5 — Europa del Este](./02_Capitulos/Cap05_Europa_del_Este_Doce_Platos.md) |
| [climax_viajero_solitario.png](./assets/images/climax_viajero_solitario.png) | [Capítulo 6 — Clímax](./02_Capitulos/Cap06_Climax_El_Viajero_Solitario.md) y [El Viajero Solitario](./04_PNJs/El_Viajero_Solitario.md) |
| [npc_befana_retrato.png](./assets/images/npc_befana_retrato.png) | [La Befana](./04_PNJs/La_Befana.md) |

## 7. Etiquetas sugeridas para Obsidian

Usa la búsqueda de Obsidian con `tag:` para filtrar contenido rápidamente:

- `#tipo/capitulo` · `#tipo/pj` · `#tipo/pnj` · `#tipo/acertijo` · `#tipo/regla`
- `#region/espana` · `#region/italia` · `#region/mexico` · `#region/nordico` · `#region/europa-este` · `#region/nexo`
- `#fisico/impresion-3d` · `#fisico/manualidad` · `#fisico/musica` · `#fisico/logica`

---

<div align="center">

<sub>[Inicio](README.md) [ **Índice MOC** ] · [Trama principal](01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](04_PNJs/El_Viajero_Solitario.md) · [Acertijos](05_Acertijos_y_Materiales_Fisicos/Guia_Impresion_3D_y_Manualidades.md)</sub>

</div>

<details>
<summary>Metadatos para Obsidian</summary>

- title:: Índice Maestro (MOC) — El Banquete de las Cinco Luces
- type:: moc
- region:: Global
- status:: completo
- tags:: #moc #indice #obsidian #dnd5e #oneshot

</details>
