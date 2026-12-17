# SPEC-00 · Baseline Arquitectónico — Sabotage Táctico (D&D 5.5e)

> **Estado:** `Implementada` *(Baseline de ingeniería inversa sobre `main` `23bca9e` — `2026-12-16`)*
> **Regla para Agentes:** Documento de referencia del estado actual del repositorio. No modifica `index.html` ni los artefactos impresos/digitales existentes. Cualquier nueva funcionalidad, cambio de nivel o mejora técnica debe redactarse en una nueva `docs/specs/SPEC-XX-[nombre-corto].md` con estado `Borrador` siguiendo la skill `sdd-architect` antes de tocar archivos.

---

## 1. Propósito y Alcance

* **Problema a resolver:** Ofrecer un kit táctico y de consulta multi-formato (web interactiva, cuadernillos A5 imprimibles, ficha Nv. 4, EPUB y portadas 300 DPI) para jugar en mesa a **Sébastien Montblanc ("Sabotage")**, Pícaro Embaucador Arcano de Nivel 4 en **D&D 5.5e (2024)**, con estética victoriana de cuero y latón y sin depender de servidor ni tirador digital de dados.
* **Arquitectura y entregables vigentes:**
  * **Panel web estático (`index.html`, 1.531 líneas):** archivo único HTML + CSS + JS vanilla con persistencia en `localStorage` (`sabotage_grimorio_v1`), sin backend, sin servidor local asignado ni proceso de build.
  * **Imprimibles (`pdf/`, `assets/`, `ficha/`):** 3 portadas JPG a 300 DPI (`assets/`), 3 PDFs modulares para *Traveler's Notebook* A5 (`pdf/`) y ficha oficial de 2 páginas (`ficha/Ficha_Sabotage_Nivel4.pdf`).
  * **Lectura digital (`ebook/`):** `Grimorio_y_Guia_Sabotage_Nv4-v2.epub` (portada + 7 capítulos XHTML).
  * **Documentación y skills (`README.md`, `LEVEL_UP_PROMPT.md`, `skills/`, `.github/workflows/sync-readme.yml`):** guías reutilizables (`dnd-guia-personaje.md`, `dnd-panel-tactico.md`), prompt de subida de nivel y sincronización CI de `README.md` hacia Segundo Cerebro.
* **In-Scope (Qué cubre esta baseline):**
  * **Pestaña `Panel Táctico` (`#view-tactico`):** gestión de PG (`0..23`) y PG temporales, CA (`15` base / `20` con *Escudo* + gasto opcional de slot), 3 espacios de conjuro Nv. 1, Inspiración Heroica, `4d8` Dados de Golpe, Descanso Corto/Largo, trackers de Autómata Búho-Araña (`0..7 PG`), Fruta Copia-Copia (2 palmas + forma actual + Maldición del Océano) y Máscara Deku, referencia rápida Nv. 4, habilidades, monedero (`PO`) y notas de sesión.
  * **Pestaña `El Toque Sabo` (`#view-flavor`):** selector de 4 rangos por resultado de dado físico en mesa (`fail`, `narrow`, `great`, `crit`), filtro por 4 categorías (`combate`, `infiltracion`, `social`, `magia`), 12 tarjetas dinámicas y rotador de 6 citas/gestos.
  * **Pestaña `Grimorio y Guía` (`#view-grimorio`):** 6 capítulos HTML navegables con índice lateral fijo.
* **Out-of-Scope (Qué NO entra actualmente):**
  * Tirador digital de dados (prohibido explícitamente por `skills/dnd-panel-tactico.md`; se usan dados físicos en mesa).
  * Backend, base de datos remota, multi-personaje en `index.html` o pipeline automatizado en el repo para regenerar PDF/EPUB desde fuentes.
  * Soporte PWA instalable, Service Worker o estilos `@media print` en `index.html`.

---

## 2. Reglas de Dominio e Invariantes

*Verificadas directamente en [`index.html`](../../index.html), [`skills/dnd-guia-personaje.md`](../../skills/dnd-guia-personaje.md) y [`skills/dnd-panel-tactico.md`](../../skills/dnd-panel-tactico.md).*

1. **Sin tirador de dados:** `index.html` no contiene generadores aleatorios de tiradas; los rangos de *El Toque Sabo* (`1–9`, `10–14`, `15–19`, `20+`) se seleccionan manualmente tras tirar dados físicos.
2. **Reglas de combate y recursos Nv. 4 en `index.html`:**
   * **PG:** máximo fijo `23`, acotado estrictamente a `[0, state.maxHp]` en `changeHP(delta)`. Umbrales: `0` → `Inconsciente`, `pct <= 40` → `Crítico`, `< 100` → `Herido`, `100` → `Intacto`. `tempHp >= 0`.
   * **CA y Escudo:** base `15`; activar *Escudo* fija CA en `20` (`+5`) y muestra `#shield-slot-btn` para gastar 1 espacio de Nivel 1 disponible.
   * **Espacios de Nivel 1 y Dados de Golpe:** `slots` (`boolean[3]`) e `hitDice` (`boolean[4]` `d8`).
   * **Descansos:** `shortRest()` muestra toast informativo con los `d8` disponibles sin mutar estado; `longRest()` restaura `hp = 23`, `tempHp = 0`, `shieldActive = false`, `slots = [true, true, true]`, `inspiration = true` y recupera hasta **2** Dados de Golpe gastados.
   * **Stats fijos Nv. 4:** Iniciativa `+6` (*Alerta*), Velocidad `30 ft`, Ataque Furtivo `+2d6`, Estoque-bastón `+6 · 1d8+4 Perf. (Vex)`, Daga `20/60 ft · +6 · 1d4+4 Perf. (Nick)`, Magia INT `+2 · CD 12 · Ataque +4`.
3. **Trackers especiales:**
   * **Autómata Búho-Araña:** alternancia `Activo` / `En bolsillo dim.`, PG acotados `[0, 7]`, CA `15`, Percepción Pasiva `13`, *Lente de Precisión* (`Ayudar = Ventaja +2`), sin Vuelo Rasante.
   * **Fruta Copia-Copia (*Mane Mane no Mi*):** 2 nombres memorizados (`faceRight`, `faceLeft`), 3 formas (`sebastien | right | left`) y toggle *Maldición del Océano* con alerta roja.
   * **Máscara Deku:** toggle `Guardada` / `Puesta`; activa muestra alerta de Tamaño Pequeño, 25 % peso, **Vulnerabilidad al Fuego ×2** y *Planeo Flor*; guardada muestra *Burbuja de Savia*.
4. **Persistencia local resiliente:** cada interacción llama a `saveState()` sobre `localStorage` (`sabotage_grimorio_v1`) protegido con `try/catch`; no usa `alert()` ni `confirm()` nativos (feedback por toasts de `2.8 s`).
5. **Invariantes de impresión modular (`skills/dnd-guia-personaje.md`):** portada A4 apaisado a 300 DPI (`3508×2480 px`); Cuadernillo A permanente en 2 hojas A4 doble cara (8 pág. A5 impuestas `[8,1], [2,7], [6,3], [4,5]`); Cuadernillo B Nv. 4 actualizable en 1 hoja A4 doble cara (4 pág. A5 impuestas `[4,1], [2,3]`).

---

## 3. Modelo de Datos / Estructura de Contenidos y Almacenamiento

### 3.1 Esquema en `localStorage` (`STORAGE_KEY = 'sabotage_grimorio_v1'`)
```json
{
  "activeTab": "tactico",
  "activeChapter": "cap1",
  "flavorTier": "great",
  "flavorCategory": "all",
  "quoteIndex": 0,
  "hp": 23,
  "maxHp": 23,
  "tempHp": 0,
  "shieldActive": false,
  "slots": [true, true, true],
  "inspiration": true,
  "hitDice": [true, true, true, true],
  "familiarActive": true,
  "familiarHp": 7,
  "faceRight": "",
  "faceLeft": "",
  "currentForm": "sebastien",
  "oceanCurse": false,
  "dekuActive": false,
  "gold": 29,
  "notes": ""
}
```

### 3.2 Datasets embebidos en `index.html` y artefactos del repositorio
* **`saboQuotes` (`string[6]`):** 6 frases/gestos ciclando secuencialmente con `quoteIndex % 6`.
* **`flavorActions` (`Array[12]`):** objetos `{ title, category, tag, tip, tiers: { fail, narrow, great, crit } }` repartidos en `combate` (2), `infiltracion` (5), `social` (2) y `magia` (3).
* **Capítulos estáticos (`#chap-cap1`..`#chap-cap6`):** Identidad/Trasfondo, Roleo/Herramientas 5.5e, Tácticas 5.5e, Grimorio (4 trucos + 4 conjuros Nv. 1), Autómata Búho-Araña, y Objetos Especiales + Proyecto Reloj.
* **Artefactos binarios estáticos:**
  * `assets/`: `Portada_Sabotage.jpg` (`1752×2336 px`, 300 DPI), `Contraportada_Sabotage.jpg` (`1752×2336 px`, 300 DPI), `Portada_Contraportada_A4_Apaisado.jpg` (`3508×2480 px`, 300 DPI).
  * `pdf/`: `Cuadernillo_A_Manual_Permanente_Sabotage.pdf` (4p A4 apaisado), `Cuadernillo_B_Nivel4_Sabotage.pdf` (2p A4 apaisado), `Guia_Reloj_Bolsillo_Sabotage_A5.pdf` (1p A5 vertical).
  * `ficha/`: `Ficha_Sabotage_Nivel4.pdf` (2p A4 vertical).
  * `ebook/`: `Grimorio_y_Guia_Sabotage_Nv4-v2.epub` (portada + 7 capítulos XHTML).

---

## 4. Contratos de Interfaz / Entradas-Salidas / Workflows

* **Sin endpoints HTTP ni parámetros URL:** toda la lógica corre en cliente tras `DOMContentLoaded` (`switchMainTab`, `switchChapter`, `renderTactical`, `renderFlavor`).
* **Controles principales en `index.html`:**
  * Cabecera: `switchMainTab('tactico' | 'flavor' | 'grimorio')`.
  * Táctico: `#temp-hp-input`, `changeHP(-5|-1|1|5)`, `toggleShieldSpell()`, `spendSlotForShield()`, `toggleSpellSlot(0..2)`, `toggleInspiration()`, `toggleHitDie(0..3)`, `shortRest()`, `longRest()`, `toggleFamiliarState()`, `changeFamiliarHP(-1|1)`, `toggleOceanCurse()`, `#face-right`/`#face-left`, `setCurrentForm('sebastien'|'right'|'left')`, `toggleDekuMask()`, `#gold-input`, `#session-notes`.
  * Toque Sabo: `nextSaboQuote()`, `setFlavorCategory(...)`, `setFlavorTier(...)`.
  * Grimorio: `switchChapter('cap1'..'cap6')`.
* **Degradación de entradas y errores:**
  * `localStorage` bloqueado o corrupto en `JSON.parse`: cae en `catch` con `console.warn` y arranca con `defaultState` en memoria.
  * `spendSlotForShield()` con `0 / 3` disponibles: emite toast `'danger'` sin alterar `slots`.
  * Inputs numéricos negativos o vacíos se normalizan en estado con `Math.max(0, parseInt(..., 10) || 0)`.
* **Workflows del repo:** `.github/workflows/sync-readme.yml` sincroniza `README.md` con Segundo Cerebro en `push` a `main`; `LEVEL_UP_PROMPT.md` y `skills/dnd-*.md` guían actualizaciones futuras.

---

## 5. Casos Borde (*Edge Cases*) Explícitos

| Escenario límite | Comportamiento actual verificado |
| :--- | :--- |
| **`localStorage` no disponible** | `try/catch` en `loadState()` y `saveState()` permite usar la página en memoria sin romper la interfaz. |
| **Gasto de espacio con `0 / 3` slots** | `spendSlotForShield()` bloquea la acción y muestra toast de peligro. |
| **Fallo offline por dependencia de Tailwind CDN** *(Hueco crítico)* | `index.html` carga `https://cdn.tailwindcss.com` sin fallback CSS ni regla `.hidden { display: none; }` inline: abrirlo sin internet muestra las 3 pestañas, 6 capítulos y alertas a la vez (contradice `skills/dnd-panel-tactico.md`). |
| **`localStorage` con esquema parcial o corrupto** *(Hueco detectado)* | `loadState()` hace spread superficial sin validar tipos ni longitudes (`slots: null`, `activeTab` inválido o `maxHp: 0` rompen `renderTactical()`). `defaultState` tampoco clona arrays profundamente. |
| **Inconsistencias de reglas D&D 5.5e y stats** *(Hueco detectado)* | `longRest()` recupera máx. 2 Dados de Golpe (regla 2014 en vez de todos en 2024) y no cura `familiarHp`; `changeHP(-n)` no absorbe primero `tempHp`; `#shield-slot-btn` permite gastar varios slots por un mismo Escudo; `oceanCurse` no desactiva `setCurrentForm`; **discrepancia de texto**: panel de Habilidades indica `H. Ladrón: +6` mientras *Lente de Precisión* (`+2`) dice `+10` (debería ser `+8` o base `+8`). |
| **Falta botón Reset, accesibilidad móvil y `.gitignore`** *(Hueco detectado)* | Falta botón discreto de reinicio de `localStorage` (requerido en `skills/dnd-panel-tactico.md`); varios botones en móvil miden `< 44px` (`32×32` / `36×36 px`); faltan atributos ARIA, `@media print`, iconos PWA iOS y `.gitignore` (deja `.DS_Store` sin trackear); los stats Nv. 4 se sincronizan manualmente entre `index.html`, `pdf/`, `ficha/` y `ebook/`. |

---

## 6. Criterios de Aceptación (Given / When / Then)

*(Estado de verificación actual: **0 tests automatizados**; todos los criterios se encuentran actualmente en estado `[Manual / Pendiente de automatización]`.)*

* **CA-01 · Navegación de 3 pestañas y persistencia de vista (`[Manual]`):**
  * **Given** `index.html` abierto con conectividad al CDN de Tailwind,
  * **When** el usuario cambia entre `Panel Táctico`, `El Toque Sabo` y `Grimorio y Guía` y recarga la página,
  * **Then** solo la pestaña activa permanece visible y se restaura desde `sabotage_grimorio_v1`.
* **CA-02 · Límites de PG (`0..23`) y etiquetas de estado (`[Manual]`):**
  * **Given** `hp = 23` y `maxHp = 23`,
  * **When** se pulsa `-5` repetidamente hasta `0` y luego `+5`,
  * **Then** `hp` queda acotado en `[0, 23]`, actualiza la barra y la etiqueta (`Intacto`, `Herido`, `Crítico`, `Inconsciente`) y persiste al recargar.
* **CA-03 · Conjuro *Escudo* (+5 CA) y consumo de espacios (`[Manual]`):**
  * **Given** `CA = 15` y `3 / 3` espacios disponibles,
  * **When** se activa *Escudo* y se pulsa `Gastar 1 Espacio de Conjuro ahora`,
  * **Then** CA sube a `20` con halo cian y los espacios pasan a `2 / 3`; con `0 / 3` muestra toast de peligro sin corromper `slots`.
* **CA-04 · Descanso Corto y Descanso Largo (`[Manual]`):**
  * **Given** estado con PG reducidos, PG temporales > 0, Escudo activo, espacios gastados, Inspiración usada y 3 Dados de Golpe gastados,
  * **When** se pulsa `Descanso Corto` y luego `Descanso Largo`,
  * **Then** Descanso Corto informa de los `d8` restantes sin mutar estado, y Descanso Largo restaura PG `23`, `tempHp = 0`, `shieldActive = false`, `slots = [true,true,true]`, `inspiration = true` y recupera hasta `2` Dados de Golpe.
* **CA-05 · Trackers de Autómata, Fruta Copia-Copia y Máscara Deku (`[Manual]`):**
  * **Given** el Panel Táctico visible,
  * **When** se ajustan PG del Autómata (`0..7`), forma/palmas/maldición de la Fruta y toggle de la Máscara Deku,
  * **Then** se alternan las alertas visuales correspondientes y todo persiste en `localStorage`.
* **CA-06 · *El Toque Sabo* sin tirador de dados (`[Manual]`):**
  * **Given** la pestaña `El Toque Sabo` activa,
  * **When** se filtran categorías (`all`: 12, `combate`: 2, `infiltracion`: 5, `social`: 2, `magia`: 3), se cambia rango y se rota la cita,
  * **Then** las tarjetas muestran la variante del rango sin ofrecer ningún tirador de dados aleatorio.
* **CA-07 · Navegación por los 6 capítulos del Grimorio (`[Manual]`):**
  * **Given** la pestaña `Grimorio y Guía` activa,
  * **When** se selecciona cada capítulo `I`–`VI`,
  * **Then** solo ese capítulo es visible y persiste en `activeChapter`.
* **CA-08 · Degradación ante `localStorage` bloqueado (`[Manual]`):**
  * **Given** `localStorage` lanzando `SecurityError`,
  * **When** se carga e interactúa con `index.html`,
  * **Then** funciona en memoria con `defaultState` sin excepciones no capturadas.
* **CA-09 · Integridad de artefactos impresos y digitales (`[Manual]`):**
  * **Given** los archivos en `assets/`, `pdf/`, `ficha/` y `ebook/`,
  * **When** se inspeccionan sus formatos y páginas,
  * **Then** existen las 3 portadas JPG a 300 DPI, los 3 PDFs A5/A4 apaisado, la ficha de 2 páginas y el EPUB válido con 7 capítulos.
* **CA-10 · Monedero y notas de sesión (`[Manual]`):**
  * **Given** `#gold-input` y `#session-notes` visibles,
  * **When** se modifican y se recarga,
  * **Then** ambos valores persisten y `gold` nunca se almacena como negativo ni `NaN`.

---

## 7. Checklist de Auditoría (Estado de la Baseline)

* [x] Panel interactivo standalone funcional en un solo HTML sin servidor ni tirador digital de dados, con persistencia local y kit completo de PDFs/EPUB/portadas 300 DPI.
* [ ] **Deuda SDD crítica — Funcionamiento 100 % offline:** eliminar dependencia crítica de `https://cdn.tailwindcss.com` (compilar/inlinear utilidades CSS y `.hidden`) para garantizar uso offline real en mesa.
* [ ] **Deuda SDD — Robustez de `localStorage` y botón Reset:** validar esquema/tipos al hidratar `sabotage_grimorio_v1`, clonar profundamente `defaultState` y añadir botón discreto de reinicio con confirmación.
* [ ] **Deuda SDD — Corrección de reglas 5.5e y texto:** unificar bonificador `H. Ladrón` (`+6`/`+10`), absorber `tempHp` en `changeHP`, restaurar todos los `d8` y PG del familiar en `longRest()`, bloquear doble gasto de Escudo y formas bajo *Maldición del Océano*.
* [ ] **Deuda SDD — UX móvil, `.gitignore` y verificación:** ampliar botones `< 44px`, añadir ARIA, `@media print`, `.gitignore` para `.DS_Store` y una prueba automática básica (HTML/JS smoke test en Playwright o `node:test`).
