# 🎩 Sébastien Montblanc «Sabotage» — Kit Táctico y Grimorio (D&D 5.5e)

<p align="center">
  <img src="assets/Portada_Contraportada_A4_Apaisado.jpg" alt="Portada y Contraportada de Sabotage" width="85%" />
</p>

Repositorio con todo el ecosistema de mesa (digital e imprimible) para **Sébastien Montblanc («Sabotage»)**, Pícaro Humano Nivel 4 (*Embaucador Arcano*) bajo las reglas de **D&D 5.5e (2024)**, además de las **skills reutilizables** para que el resto de la campaña (clérigo, brujo, guerrero, mago...) pueda generar sus propias guías y paneles tácticos.

🌐 **Panel Táctico en vivo (GitHub Pages):** [https://kres29.github.io/sabotage-tactico/](https://kres29.github.io/sabotage-tactico/)

---

## Ficha de estado

| Campo | Detalle |
| :--- | :--- |
| **Objetivo** | Kit digital e imprimible para personaje de D&D 5.5e (*Sébastien Montblanc «Sabotage»*, Pícaro Embaucador Arcano Nivel 4) más *skills* reutilizables para la campaña. |
| **Estado actual** | Publicado y en uso en mesa (Nivel 4 completo: panel táctico web, EPUB, cuadernillos A5, *skills* y plantilla de subida de nivel) · Actualizado `2026-12-15` |
| **Despliegue y puerto** | Web estática en GitHub Pages (`https://kres29.github.io/sabotage-tactico/`), sin servidor ni puerto local. |
| **Stack y datos** | HTML/CSS/JS autocontenido (`index.html`) con persistencia en `localStorage`, PDFs A5, EPUB y *skills* Markdown. |
| **Pendiente / Próximos pasos** | Usar `LEVEL_UP_PROMPT.md` para actualizar panel interactivo, Cuadernillo B, EPUB y ficha cuando el personaje suba a Nivel 5. |

---

## 📦 Contenido del repositorio

| Recurso | Archivo | Descripción |
| :--- | :--- | :--- |
| 🖥️ **Panel Táctico Interactivo** | [`index.html`](index.html) | App web autocontenida (sin tirador de dados) con contadores guardados en `localStorage`, guía integrada y narraciones personalizadas (*El Toque Sabo*). |
| 📖 **Grimorio en Ebook** | [`ebook/Grimorio_y_Guia_Sabotage_Nv4-v2.epub`](ebook/Grimorio_y_Guia_Sabotage_Nv4-v2.epub) | Versión completa para Kindle o e-reader con perfil, tácticas, conjuros, familiar y objetos. |
| 📓 **Cuadernillo A (Permanente)** | [`pdf/Cuadernillo_A_Manual_Permanente_Sabotage.pdf`](pdf/Cuadernillo_A_Manual_Permanente_Sabotage.pdf) | Manual fijo para *Traveler's Notebook A5*: trasfondo, roleo, reglas de herramientas (Ladrón y Manitas), tácticas, trucos, Autómata Búho-Araña y objetos especiales. |
| 🔄 **Cuadernillo B (Actualizable)** | [`pdf/Cuadernillo_B_Nivel4_Sabotage.pdf`](pdf/Cuadernillo_B_Nivel4_Sabotage.pdf) | Un único folio A4 con estadísticas, habilidades, conjuros y equipo de Nivel 4. Solo se reimprime esta hoja al subir de nivel. |
| ⏱️ **Proyecto: Reloj de Bolsillo** | [`pdf/Guia_Reloj_Bolsillo_Sabotage_A5.pdf`](pdf/Guia_Reloj_Bolsillo_Sabotage_A5.pdf) | Hoja A5 con reglas de *crafting* (Herramientas de Manitas), modificaciones y combos con la Moneda de Retorno. |
| 📜 **Hoja de Personaje** | [`ficha/Ficha_Sabotage_Nivel4.pdf`](ficha/Ficha_Sabotage_Nivel4.pdf) | Ficha oficial actualizada a Nivel 4. |
| 🎨 **Portada y Contraportada** | [`assets/Portada_Contraportada_A4_Apaisado.jpg`](assets/Portada_Contraportada_A4_Apaisado.jpg) | Tapas a 300 DPI listas para imprimir en A4 horizontal (también disponibles por separado en `assets/`). |
| 🧩 **Skill: Guía Imprimible** | [`skills/dnd-guia-personaje.md`](skills/dnd-guia-personaje.md) | Instrucciones reutilizables para generar portadas + Cuadernillo A + Cuadernillo B para cualquier clase. |
| ⚡ **Skill: Panel Táctico HTML** | [`skills/dnd-panel-tactico.md`](skills/dnd-panel-tactico.md) | Instrucciones reutilizables para crear una app web interactiva como esta para cualquier personaje. |
| ⬆️ **Plantilla de Subida de Nivel** | [`LEVEL_UP_PROMPT.md`](LEVEL_UP_PROMPT.md) | Prompt reutilizable para actualizar todo el ecosistema (`index.html`, Cuadernillo B, EPUB, ficha y `README.md`) al subir de nivel. |

---

## 🖨️ Cómo imprimir el librito (Formato *Traveler's Notebook* A5)

El sistema está dividido en **tapas fijas + dos cuadernillos independientes** para no tener que reimprimir todo el libro cada vez que subes de nivel:

1. **Tapas:** Imprime `assets/Portada_Contraportada_A4_Apaisado.jpg` en una cartulina fina (160–200 g) en **A4 Horizontal (escala 100%)** y dóblala por las marcas doradas centrales.
2. **Cuadernillo A y Cuadernillo B:** Imprime ambos PDFs en **A4 Horizontal**, escala **100%**, **doble cara — Voltear por el borde corto (*Flip on short edge*)**.
3. **Montaje:** Dobla cada cuadernillo por la mitad y sujétalos dentro de las tapas pasando una goma elástica fina por el lomo central.

---

## 🛠️ Cómo usar las Skills (para compañeros de campaña)

Si juegas en la campaña (o en cualquier otra mesa de D&D 5.5e) y quieres crear tu propio **librito imprimible** o tu propio **panel táctico interactivo** adaptado a tu clase (Clérigo, Brujo, Guerrero, Mago, Pícaro...):

### Opción 1: Guardarla como Skill en tu cuenta de Gemini
1. Abre [`skills/dnd-guia-personaje.md`](skills/dnd-guia-personaje.md) o [`skills/dnd-panel-tactico.md`](skills/dnd-panel-tactico.md) y copia todo su contenido.
2. Pégalo en un chat nuevo y escribe:
   > *"Guarda estas instrucciones como una skill."*
3. Una vez guardada, sube tu ficha de personaje (PDF o foto) y pide:
   > *"Crea mi guía imprimible de D&D para mi [clase]"* o *"Crea mi panel táctico HTML para mi [clase]"*.

### Opción 2: Uso directo sin guardar skill (en cualquier IA)
1. Copia el contenido del archivo `.md` de la skill que quieras usar.
2. Pégalo al principio del chat junto con tu ficha de personaje (o un resumen de estadísticas, conjuros/maniobras, historia y estilo visual que quieres para tu portada).
3. Añade al final: *"Sigue estas instrucciones paso a paso para crear el kit de mi personaje."*

---

## 📁 Estructura de carpetas

```text
sabotage-tactico/
├── index.html                                         # Panel táctico interactivo (GitHub Pages)
├── README.md                                          # Esta guía del repositorio
├── LEVEL_UP_PROMPT.md                                 # Plantilla para futuras subidas de nivel
├── assets/
│   ├── Portada_Contraportada_A4_Apaisado.jpg          # Montaje listo para imprimir
│   ├── Portada_Sabotage.jpg                           # Portada individual (300 DPI)
│   └── Contraportada_Sabotage.jpg                     # Contraportada individual (300 DPI)
├── ebook/
│   └── Grimorio_y_Guia_Sabotage_Nv4-v2.epub           # Versión Kindle / e-reader
├── ficha/
│   └── Ficha_Sabotage_Nivel4.pdf                      # Hoja de personaje oficial
├── pdf/
│   ├── Cuadernillo_A_Manual_Permanente_Sabotage.pdf   # Manual permanente (A5)
│   ├── Cuadernillo_B_Nivel4_Sabotage.pdf              # Perfil actualizable Nv. 4 (A5)
│   └── Guia_Reloj_Bolsillo_Sabotage_A5.pdf            # Proyecto de relojería (A5)
└── skills/
    ├── dnd-guia-personaje.md                          # Skill: Librito Traveler's Notebook A5
    └── dnd-panel-tactico.md                           # Skill: Panel Táctico HTML
```
