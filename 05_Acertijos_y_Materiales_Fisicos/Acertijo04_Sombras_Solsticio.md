<div align="right">

<sub>[Inicio](../README.md) · [Trama principal](../01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](../02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](../03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](../04_PNJs/El_Viajero_Solitario.md) · **Acertijos** [ [Guía 3D](Guia_Impresion_3D_y_Manualidades.md) · [01 Cryptex](Acertijo01_Cryptex_Roscon.md) · [02 Villancicos](Acertijo02_Villancicos_Befana.md) · [03 Farolillo](Acertijo03_Farolillo_Posadas.md) · **04 Sombras** · [05 Doce Platos](Acertijo05_Logica_Doce_Platos.md) ]</sub>

</div>

# Acertijo 04 — Proyección de Sombras del Solsticio (Folclore Nórdico)

> [!NOTE]
> **Resumen técnico (óptica real verificada)**
> - **Capítulo asociado:** [Cap. 04 · Folclore Nórdico — El Solsticio y la Senda de Luz](../02_Capitulos/Cap04_Nordico_Solsticio_de_Luz.md)
> - **Principio físico:** **3 placas opacas en línea** con siluetas sólidas (sombra **aditiva**) proyectadas por **1 sola fuente puntual de luz** (flash de móvil o linterna LED pequeña).
> - **Resultado proyectado en la pared (`60 cm`):** un **Ciervo Blanco estilizado**, una **Estrella del Solsticio** sobre sus astas y **3 runas** del Futhark Antiguo (**`ᛊ` Luz · `ᚷ` Ofrecer · `ᛟ` Hogar**).

## 1. Geometría de proyección (exacta al milímetro)

Para que las tres placas tengan un tamaño cómodo en mano y proyecten una imagen nítida de aproximadamente **`18 × 18 cm`** sobre una pared blanca o una cartulina doblada en ángulo recto:

| Elemento | Distancia desde la luz (`z`) | Factor de aumento (`M = 60 / z`) | Qué contiene |
| :--- | :---: | :---: | :--- |
| **Fuente de luz** (flash móvil / linterna) | **`0 cm`** | — | Situada en el eje central (`y = 65 mm` sobre la mesa) |
| **Placa A** (*Astas y Cabeza*) | **`20 cm`** | `3,0 ×` | Silueta estilizada del ciervo y sus astas abiertas |
| **Placa B** (*Estrella Boreal*) | **`25 cm`** | `2,4 ×` | Estrella de 8 puntas sostenida por un tallo fino oculto |
| **Placa C** (*Las Tres Runas*) | **`30 cm`** | `2,0 ×` | Las tres runas **`ᛊ`**, **`ᚷ`**, **`ᛟ`** en la parte inferior |
| **Pantalla / Pared blanca** | **`60 cm`** | `1,0 ×` *(referencia)* | Superficie clara donde **se fusionan las 3 sombras** |

> [!TIP]
> **Por qué usar un solo LED puntual**
> Cuanto **más pequeño** sea el emisor de luz, **más nítida** saldrá la sombra. El **flash LED de un teléfono móvil** (sin difusor y apoyado verticalmente en un vaso o pinza a la altura exacta) es perfecto y genera bordes limpios como un bisturí.

## 2. Código OpenSCAD listo para exportar a STL

Copia y pega este script en **[OpenSCAD](https://openscad.org/)** (gratuito), cambia `pieza = "A";`, `"B"` o `"C"` (o `"ALL"` para ver la alineación en pantalla), pulsa `F6` y exporta cada pieza como `.stl` en **PLA negro mate** (`0,2 mm` de capa, `15 %` relleno, **sin soportes**):

```openscad
// El Banquete de las Cinco Luces — Acertijo 04: Placas de Sombras del Solsticio
// Selecciona: "A" (Ciervo), "B" (Estrella), "C" (Runas), o "ALL" (vista previa alineada)
pieza = "ALL";

grosor = 2.6;
marco_w = 68;
marco_h = 72;
eje_y = 40; // Centro optico desde la mesa (alinea el flash LED a 40 mm + grosor peana)

module peana_y_marco(etiqueta) {
    // Base estable en la mesa (24 mm de fondo)
    translate([-marco_w/2, -2, 0])
        cube([marco_w, 4, 2]);
    translate([-marco_w/2, -12, 0])
        cube([marco_w, 24, 2.2]);
    // Dos postes laterales finos (solo bordean el lienzo)
    translate([-marco_w/2, 0, 0]) cube([3, grosor, marco_h]);
    translate([marco_w/2 - 3, 0, 0]) cube([3, grosor, marco_h]);
    // Travesano superior e inferior
    translate([-marco_w/2, 0, marco_h - 3]) cube([marco_w, grosor, 3]);
    translate([-marco_w/2, 0, 2]) cube([marco_w, grosor, 2.5]);
    // Marca discreta en la base (1, 2 o 3 muescas) para orientar sin decir el secreto
    for (i = [1:etiqueta]) {
        translate([-marco_w/2 + 6*i, -10, 2]) cube([2.5, 4, 1.4]);
    }
}

module barra(p1, p2, w=2.2) {
    hull() {
        translate([p1[0], 0, p1[1]]) rotate([-90,0,0]) cylinder(h=grosor, d=w, $fn=12);
        translate([p2[0], 0, p2[1]]) rotate([-90,0,0]) cylinder(h=grosor, d=w, $fn=12);
    }
}

// PLACA A (z = 200 mm, M = 3.0): Ciervo y astas
module placa_A() {
    peana_y_marco(1);
    // Cuello/pecho conectado a la barra inferior
    barra([0, 4], [0, 34], 4.8);
    // Cabeza estilizada (rombo)
    barra([-4, 34], [0, 40], 4.0);
    barra([4, 34], [0, 40], 4.0);
    barra([-4, 34], [0, 26], 4.0);
    barra([4, 34], [0, 26], 4.0);
    // Astas simetricas
    barra([-2, 37], [-16, 48], 2.4);
    barra([-10, 43], [-12, 54], 2.0);
    barra([-16, 48], [-19, 57], 2.0);
    barra([2, 37], [16, 48], 2.4);
    barra([10, 43], [12, 54], 2.0);
    barra([16, 48], [19, 57], 2.0);
}

// PLACA B (z = 250 mm, M = 2.4): Estrella de 8 puntas del solsticio
module placa_B() {
    peana_y_marco(2);
    cx = 0; cy = 56;
    // Tallo fino de union al borde superior (minimiza sombra extra)
    barra([0, marco_h - 3], [0, cy + 9], 1.4);
    // Estrella central de 8 puntas
    for (a = [0:45:315]) {
        r = (a % 90 == 0) ? 10.5 : 6.0;
        barra([cx, cy], [cx + r*cos(a), cy + r*sin(a)], 1.9);
    }
    // Nucleo circular
    translate([cx, 0, cy]) rotate([-90,0,0]) cylinder(h=grosor, d=5.2, $fn=20);
}

// PLACA C (z = 300 mm, M = 2.0): 3 Runas (Sowilo, Gebo, Othala)
module placa_C() {
    peana_y_marco(3);
    // Runa 1: Sowilo (Luz) a la izquierda (x = -20)
    barra([-20, 4], [-20, 9], 1.5);
    barra([-23, 9], [-17, 15], 2.4);
    barra([-17, 15], [-23, 21], 2.4);
    barra([-23, 21], [-17, 27], 2.4);
    // Runa 2: Gebo (Ofrecer/Unir) al centro (x = 0)
    barra([0, 4], [0, 14], 1.5);
    barra([-6, 10], [6, 26], 2.4);
    barra([6, 10], [-6, 26], 2.4);
    // Runa 3: Othala (Hogar) a la derecha (x = +20)
    barra([20, 4], [20, 10], 1.5);
    barra([14, 10], [26, 20], 2.4);
    barra([26, 10], [14, 20], 2.4);
    barra([14, 20], [20, 27], 2.4);
    barra([26, 20], [20, 27], 2.4);
}

if (pieza == "A") rotate([90, 0, 0]) placa_A();
else if (pieza == "B") rotate([90, 0, 0]) placa_B();
else if (pieza == "C") rotate([90, 0, 0]) placa_C();
else {
    color("dimgray") translate([0, 200, 0]) placa_A();
    color("black")   translate([0, 250, 0]) placa_B();
    color("navy")    translate([0, 300, 0]) placa_C();
}
```

*(Nota: el eje `Y` del archivo representa la profundidad `z` de la línea de luz. En impresión, `rotate([90,0,0])` deja cada placa tumbada plana sobre la cama — solo separa o añade la peana plana en T si prefieres evitar soportes en la base de `24 mm`, o imprime con dos pequeñas bases ranuradas independientes.)*

## 3. Alternativa en cartulina negra (sin impresora 3D · 25 min)

1. Corta **3 marcos huecos** de cartulina negra de `7 × 7 cm` (borde de `0,5 cm`).
2. Recorta y pega sobre cada marco, usando tiras finas o acetato transparente de una carpeta/funda de plástico:
   - **Marco A (`20 cm`):** la silueta negra de la cabeza y astas del ciervo (¡sin la estrella ni las runas!).
   - **Marco B (`25 cm`):** la estrella negra de 8 puntas pegada con cinta transparente o un hilo fino arriba.
   - **Marco C (`30 cm`):** las tres runas negras **`ᛊ`**, **`ᚷ`**, **`ᛟ`** en la parte inferior.
3. Sujeta cada marco verticalmente en la mesa con **dos pinzas metálicas (*binder clips*)**.
4. Marca 4 puntitos discretos con lápiz o cinta sobre una tira de papel en la mesa (`0 cm`, `20 cm`, `25 cm`, `30 cm`) para que los jugadores puedan deslizar y alinear las piezas en directo.

## 4. Tabla de traducción de las Tres Runas (entrega a los jugadores cuando aparece la sombra)

| Runa proyectada | Nombre (Futhark Antiguo) | Significado narrativo | Gesto físico en mesa |
| :---: | :--- | :--- | :--- |
| **`ᛊ`** | *Sowilo* | **Luz / Sol** | Alzar el farol o la palma abierta a la altura del pecho. |
| **`ᚷ`** | *Gebo* | **Ofrecer / Unir** | Tender la mano hacia otro compañero. |
| **`ᛟ`** | *Othala* | **Hogar / Refugio** | Cerrar el gesto juntos diciendo: *«Luz, ofrenda y hogar»*. |

> [!TIP]
> **Consejo para el DM durante la prueba**
> Empieza entregando las **3 piezas mezcladas y desordenadas**. Pide a los jugadores que no enciendan aún el flash hasta repartirse los roles. Cuando por fin alineen `A → B → C` y **aparezca el ciervo coronado con la estrella y las tres runas**, la reacción en la mesa suele ser inolvidable.

---

<div align="center">

<sub>[Inicio](../README.md) · [Trama principal](../01_Trama_Principal/01_Sinopsis_y_El_Nexo.md) · [Capítulos](../02_Capitulos/Cap01_Espana_Reyes_y_Roscon.md) · [PJs](../03_Personajes_Jugadores/PJ01_Guia_Espana.md) · [PNJs](../04_PNJs/El_Viajero_Solitario.md) · **Acertijos** [ [Guía 3D](Guia_Impresion_3D_y_Manualidades.md) · [01 Cryptex](Acertijo01_Cryptex_Roscon.md) · [02 Villancicos](Acertijo02_Villancicos_Befana.md) · [03 Farolillo](Acertijo03_Farolillo_Posadas.md) · **04 Sombras** · [05 Doce Platos](Acertijo05_Logica_Doce_Platos.md) ]</sub>

</div>

<details>
<summary>Metadatos para Obsidian</summary>

- title:: Acertijo 04 — Proyección de Sombras del Solsticio (Folclore Nórdico)
- type:: acertijo
- region:: Folclore Nórdico
- status:: completo
- tags:: #tipo/acertijo #region/nordico #fisico/impresion-3d #sombras #openscad

</details>
