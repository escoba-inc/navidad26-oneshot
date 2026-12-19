<div align="right">

<sub>[Inicio](../README.md) · [Trama principal](../01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](../02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](../03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](../04_PNJs/El_Viajero_Solitario.md) · **Acertijos** [ [Guía 3D](Guia_Impresion_3D_y_Manualidades.md) · **01 Cryptex** · [02 Villancicos](Acertijo02_Villancicos_Befana.md) · [03 Farolillo](Acertijo03_Farolillo_Posadas.md) · [04 Sombras](Acertijo04_Sombras_Solsticio.md) · [05 Doce Platos](Acertijo05_Logica_Doce_Platos.md) ]</sub>

</div>

# Acertijo 01 — Cryptex del Roscón (España)

> [!NOTE]
> **Resumen técnico**
> - **Capítulo asociado:** [Cap. 01 · España — El Rastro de los Reyes y el Roscón](../02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md)
> - **Formato:** Cryptex cilíndrico de **6 discos giratorios** (3D en PLA o versión en tubo de cartón).
> - **Palabra clave exacta:** **`C - O - R - O - N - A`**
> - **Contenido oculto:** un mini *Roscón Sagrado* (con su *Haba de Plata* y *Figurita del Rey*) + un pergamino breve sobre *El Plato*.

## 1. Diseño lógico de los 6 anillos

Cada anillo muestra **8 letras equidistantes (45° entre cada letra)** para que las opciones parezcan ricas pero el texto de los enigmas sea limpio y justo. Una **estrella de ocho puntas grabada en el borde fijo izquierdo** marca la línea horizontal donde deben alinearse las letras correctas:

| Anillo | Orden sugerido de letras en el perímetro | Letra correcta |
| :---: | :--- | :---: |
| **1** | `B · C · D · E · L · M · R · S` | **`C`** |
| **2** | `A · E · I · M · N · O · R · U` | **`O`** |
| **3** | `C · G · L · N · O · R · S · T` | **`R`** |
| **4** | `A · E · I · L · M · O · S · U` | **`O`** |
| **5** | `A · B · D · G · L · N · R · S` | **`N`** |
| **6** | `A · E · I · M · N · O · R · Z` | **`A`** |

*(Verifica al montar que **no** sea posible formar sin querer otra palabra real en español que coincida con las seis pistas.)*

## 2. Los seis enigmas en verso (para repartir a los jugadores)

Entrega estas **6 tiras de papel** a la mesa. Cada verso señala inequívocamente la letra de un anillo (en orden del 1 al 6):

> [!TIP]
> **Verso 1 (Anillo 1 → `C`)**
> *«No soy rey ni soy camello, pero comienzo el camino; nací en medio de la **c**ima y abro el cofre del destino. Busca la inicial de aquello que se guarda en **C**astilla y se lleva en la **c**abeza cuando la fiesta brilla.»*
> *(Solución: **`C`**)*

> **Verso 2 (Anillo 2 → `O`)**
> *«El primero de los Magos llevó el metal del sol: sin él no hay brillo de reyes ni fulgor en el crisol. Toma su **primera letra**, redonda como un anillo, que abre el alba y termina el cariño.»*
> *(**O**ro → **`O`**)*

> **Verso 3 (Anillo 3 → `R`)**
> *«Ni en el oro ni en la estrella comienza la realeza: está en el nombre del pan que el horno dora y endereza. Es la primera de **R**ey, de **R**oscón y de **R**uta; la misma que suena fuerte en la miel y en la fruta.»*
> *(Solución: **`R`**)*

> **Verso 4 (Anillo 4 → `O`)**
> *«Soy el **centro** del invierno en la palabra “sol”, me encuentro **dos veces** en “Roscón” y una sola en “crisol”. Redonda como la mesa donde nadie come solo.»*
> *(Solución: **`O`**)*

> **Verso 5 (Anillo 5 → `N`)**
> *«La llevan **N**avidad y **N**ieve como bandera primera; sin ella no existe **N**orte ni **N**oche de primavera. Abre el nombre del cielo que la **n**eblina ilumina y va justo antes de la última letra divina.»*
> *(Solución: **`N`**)*

> **Verso 6 (Anillo 6 → `A`)**
> *«Soy el principio del **a**zahar y el final de la estrell**a**; sin mí no canta el **a**lba ni se enciende la centell**a**. Ponme al cierre de los seis y el oro dulce caerá.»*
> *(Solución: **`A`**)*

### Verificación en conjunto y pista extra de Don Gasparillo
Cuando juntan las 6 letras leen **`CORONA`** —que remite tanto a las **tres coronas de los Reyes Magos** como a la **corona escondida dentro del Roscón de Reyes**.

- *Pista suave si se atascan:* Don Gasparillo sonríe y golpea dos veces una corona de papel: *«Tres llevaban los Reyes en la frente… y una de papel espera dentro de cada pan de enero.»*

## 3. Especificaciones de impresión 3D (Paramétrico FDM)

Si vas a modelar o adaptar un Cryptex estándar descargable (p. ej., tipo *6-ring parametric cryptex*), aplica estas dimensiones para que sea **robusto, cómodo en mano y lo bastante amplio para guardar el mini Roscón**:

| Componente | Diámetro / Largo | Detalle mecánico |
| :--- | :--- | :--- |
| **Tubo interior (cámara secreta)** | Ext. `34 mm` · Int. `28 mm` · Largo útil `92 mm` | Incluye **fila de 6 dientes alineados** (`4 × 4 × 3 mm`) a lo largo del eje. |
| **Cilindro exterior / camisa** | Int. `34,6 mm` · Ext. `40 mm` | `6` ranuras longitudinales internas; tolerancia radial **`0,30 mm`** respecto al tubo interior. |
| **6 Anillos de letras** | Int. `40,6 mm` · Ext. `50 mm` · Alto `14 mm` c/u | Cada anillo tiene **1 muesca interior** alineada con la letra correcta (permite paso del diente solo en `CORONA`). |
| **Tapa lateral con Estrella** | Ext. `52 mm` · Largo `16 mm` | Relieve de estrella de 8 puntas alineado con el eje de lectura. |
| **Mini Roscón interior** | Ext. `25 mm` · Int. `10 mm` · Alto `12 mm` | Impreso en PLA beige/oro con bolitas pintadas simulando fruta escarchada; oculta una **cuenta plateada** (*haba*) y una **mini ficha dorada** (*rey*). |

- **Ajustes de laminador (slicer):** altura de capa `0,16–0,20 mm`, **costura alineada** en la parte trasera de los anillos, `sin soportes` (imprime los anillos planos en cama y el tubo vertical con falda/*brim* de `5 mm`).
- **Acabado rápido:** pinta únicamente las letras en relieve pasando un rotulador acrílico dorado o un pincel seco sobre filamento marrón nogal/negro.

## 4. Alternativa rápida sin impresora 3D (Tubo de cartón · 25 min)

1. Usa un **tubo vacío de papel de cocina** (recortado a `18 cm`) como cámara exterior y un **tubo ligeramente más fino** (envuelto en cartulina hasta ajustar con holgura) como núcleo interior.
2. Dibuja e imprime/escribe **6 tiras de cartulina** de `2,5 cm` de alto que rodeen el tubo con las 8 letras espaciadas cada una. Pega cada tira en bucle sin pegarla al tubo para que **giren libremente**.
3. Para el **mecanismo de bloqueo real**: traza una línea vertical de estrella en el extremo izquierdo y **pide a los jugadores que anuncien la palabra formada**; si dicen `CORONA`, quitas una cinta dorada oculta / retiras el tapón y les dejas abrir el tubo para sacar el mini Roscón (o un polvorón/rosquilla envuelta en papel de oro real).

## 5. Pergamino interior (recompensa narrativa)

Enrolla este mensaje dentro del Cryptex junto al mini Roscón:

> *«Quien guarda su corona solo para sí carga un peso frío. Quien parte su pan con cuatro desconocidos convierte la estrella del camino en su propia mesa. Llevad este **Pan de la Estrella** al Nexo y recordadle a quien espera en la escarcha que todavía tiene un sitio junto a todos.»*

---

<div align="center">

<sub>[Inicio](../README.md) · [Trama principal](../01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](../02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](../03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](../04_PNJs/El_Viajero_Solitario.md) · **Acertijos** [ [Guía 3D](Guia_Impresion_3D_y_Manualidades.md) · **01 Cryptex** · [02 Villancicos](Acertijo02_Villancicos_Befana.md) · [03 Farolillo](Acertijo03_Farolillo_Posadas.md) · [04 Sombras](Acertijo04_Sombras_Solsticio.md) · [05 Doce Platos](Acertijo05_Logica_Doce_Platos.md) ]</sub>

</div>

<details>
<summary>Metadatos para Obsidian</summary>

- title:: Acertijo 01 — Cryptex del Roscón (España)
- type:: acertijo
- region:: España
- status:: completo
- tags:: #tipo/acertijo #region/espana #fisico/impresion-3d #cryptex

</details>
