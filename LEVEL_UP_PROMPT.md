Quiero actualizar el repositorio `sabotage-tactico` porque mi personaje **Sébastien Montblanc («Sabotage»)** ha subido a **Nivel [NUEVO NIVEL]** en D&D 5.5e (reglas 2024).

### 1. Novedades de esta subida de nivel (rellenar solo lo que cambie)
- **Nivel anterior → Nuevo nivel:** Nivel [X-1] → Nivel [X]
- **PG máximos y Dados de Golpe:** [ej. 29 PG / 5d8]
- **Bonificador de Competencia:** [ej. +3 (si aplica)]
- **Atributos / CA / Iniciativa / Habilidades:** [ej. Destreza 18 (+4), Sigilo +9, o "Sin cambios"]
- **Ataque Furtivo:** [ej. 3d6]
- **Nuevos rasgos de clase / subclase / dotes:** [ej. Esquiva Asombrosa, Golpe Astuto (5.5e)...]
- **Magia (espacios, trucos o conjuros nuevos/cambiados):** [ej. +1 espacio de nv. 1, nuevo conjuro: ...]
- **Objetos nuevos o cambios en el familiar/equipo:** [ej. "Reloj de bolsillo terminado", o "Sin cambios"]
- **Nueva ficha PDF en Descargas (opcional):** `~/Downloads/Ficha_Sabotage_Nivel[X].pdf` (si no existe, omite este paso).

---

### 2. Archivos que debes actualizar en el repositorio
1. **`index.html` (Panel Táctico Interactivo):**
   - Actualiza el nivel en la cabecera y el título, PG máximos, Dados de Golpe, Ataque Furtivo, bonificadores, espacios de conjuro y lista de conjuros/rasgos.
   - Si hay nuevos rasgos activos o tácticas (como *Esquiva Asombrosa* o *Golpe Astuto*), añádelos al Panel Táctico y a la Guía Integrada.
   - Si procede, añade 1 o 2 tarjetas nuevas en **El Toque Sabo** para narrar los nuevos poderes.
   - **Importante:** Mantén la compatibilidad con `localStorage` para no borrar mis notas de sesión ni los rostros guardados de la *Fruta Copia-Copia* (actualiza solo los valores base/máximos por defecto).

2. **`pdf/Cuadernillo_B_Nivel[X]_Sabotage.pdf` (Cuadernillo actualizable):**
   - Genera la nueva versión del Cuadernillo B manteniendo el diseño y formato **Traveler's Notebook A5 sobre 1 único folio A4 apaisado a doble cara** (orden de páginas A5: `[4, 1]` y `[2, 3]`).
   - Reemplaza el `Cuadernillo_B` del nivel anterior (o muévelo a `archive/` si quieres conservar histórico).

3. **`pdf/Cuadernillo_A_Manual_Permanente_Sabotage.pdf` (Cuadernillo permanente):**
   - Actualízalo **solo si** he indicado nuevos rasgos permanentes, objetos fijos o reglas nuevas.
   - Si lo editas, **no recortes contenido previo**; ajusta el espaciado para mantener el formato de folios A4 apaisados doblables.

4. **`ebook/Grimorio_y_Guia_Sabotage_Nv[X].epub` (Grimorio en ePub):**
   - Toma como base el `.epub` del nivel anterior (`ebook/Grimorio_y_Guia_Sabotage_Nv*.epub`) para conservar intactos la portada, la hoja de estilos CSS y la estructura de capítulos.
   - Actualiza todos los valores numéricos, rasgos de clase, conjuros, equipo y nuevas secciones de forma coherente con `index.html` y los cuadernillos PDF.
   - Empaqueta el nuevo archivo como `ebook/Grimorio_y_Guia_Sabotage_Nv[X].epub` (asegurando que `mimetype` sea el primer archivo sin compresión dentro del ZIP del ePub) y elimina la versión anterior.

5. **`ficha/` (si hay ficha nueva):**
   - Copia `Ficha_Sabotage_Nivel[X].pdf` desde `~/Downloads` a `ficha/` y reemplaza el archivo anterior.

6. **`README.md`:**
   - Actualiza el nivel del personaje en la descripción, los nombres de archivo en la tabla de recursos (PDFs, ePub y ficha) y el árbol de carpetas.
   - Comprueba que todos los enlaces relativos del `README.md` apuntan a archivos existentes.

---

### 3. Verificación y subida con Git
1. Verifica que `index.html` no tiene errores de sintaxis JS/HTML.
2. Verifica que `Cuadernillo_B_Nivel[X]_Sabotage.pdf` tiene exactamente 2 páginas (1 folio A4 apaisado a doble cara) y que el nuevo `.epub` es válido y se abre correctamente.
3. Ejecuta `git status` para confirmar que no hay archivos temporales ni `.DS_Store`.
4. Haz `git add .`, commit con el mensaje `Subida de nivel: Sabotage Nivel [X]` y `git push` a `main`.
