---
name: dnd-guia-personaje
description: Crea una guia tactica y grimorio imprimible personalizado para cualquier personaje de D&D 5.5e (reglas 2024) en formato modular Traveler's Notebook A5 (folios A4 apaisados listos para doblar). Genera portada y contraportada ilustradas a juego, Cuadernillo A (manual permanente) y Cuadernillo B (perfil y recursos actualizables por nivel). Usala cuando el usuario pida crear un librito, grimorio, manual de roleo o guia imprimible para su personaje o los de sus companeros de campana (picaro, clerigo, brujo, guerrero, mago u otra clase).
---

# dnd-guia-personaje

Genera un kit imprimible modular estilo Traveler's Notebook (formato A5 sobre folios A4 apaisados) adaptado a cualquier clase de D&D 5.5e, separando el contenido permanente del personaje de las estadisticas que cambian al subir de nivel.

## Cuando usar esta skill

- El usuario pide crear una guia de personaje, grimorio tactico o librito imprimible para un personaje de D&D 5.5e.
- El usuario quiere adaptar el formato modular (portada + Cuadernillo A permanente + Cuadernillo B actualizable) para companeros de campana de distintas clases (clerigo, brujo, guerrero, mago, picaro, etc.).
- El usuario sube una ficha de personaje (PDF o imagen) o describe a su personaje para maquetarlo en papel sin distracciones digitales.

## Pasos

### 1. Recopilar datos del personaje

Antes de generar archivos, extrae de la ficha adjunta o pregunta de forma breve solo lo que falte:

- Nombre, apodo, especie, clase, subclase, trasfondo y nivel actual.
- Estadisticas clave: PG, CA, Iniciativa, atributos, competencias, pericias, herramientas y maestrias de armas.
- Recursos de clase: conjuros/trucos (si lanza magia) o maniobras, canalizar divinidad, invocaciones, accion trepidante, etc.
- Objetos especiales, familiares, mascotas o rasgos homebrew de la campana.
- Apariencia, personalidad, trasfondo y estetica deseada para la portada (colores, materiales, simbolos).

### 2. Disenar portada y contraportada a juego (A4 apaisado)

Usa la herramienta de generacion de imagenes para crear dos ilustraciones planas a sangre completa (aspect ratio `3:4`, sin mockups ni perspectiva 3D):

1. **Portada:** Retrato o composicion tematica del personaje con sus objetos iconicos, enmarcada como tapa de libro (cuero, metal, pergamino o runas segun la clase) e incluyendo el nombre y titulo del personaje.
2. **Contraportada:** Pasa la portada como referencia visual para mantener exactamente la misma textura, marco y paleta. Incluye un emblema o escudo central sin texto que represente la clase y objetos del personaje.
3. **Montaje A4 apaisado (300 DPI):** Usa Python (PIL) para montar un lienzo A4 horizontal (`3508 x 2480 px`) con la contraportada en la mitad izquierda y la portada en la mitad derecha, rellenando los bordes con el color muestreado del marco y anadiendo dos pequenas marcas de pliegue en el centro superior e inferior. Exporta el montaje y ambas imagenes sueltas en un archivo `.zip`.

### 3. Generar el Cuadernillo A (Manual Permanente - 2 folios A4 / 8 paginas A5)

Crea un PDF en A4 apaisado impuesto para doblar por la mitad (orden de paginas A5 en 4 caras: `[8, 1]`, `[2, 7]`, `[6, 3]`, `[4, 5]`). Incluye solo informacion que no cambia con frecuencia al subir de nivel:

- **Pagina A-1:** Portadilla interior, cita del personaje y rasgos de especie/trasfondo/dotes fijas.
- **Pagina A-2:** Identidad, apariencia, historia, vinculos y brujula moral.
- **Pagina A-3:** Guia de roleo, exploracion, habilidades sociales y reglas utiles de herramientas o competencias en D&D 5.5e (como Ventaja automatica al combinar herramienta y habilidad).
- **Pagina A-4:** Tacticas de combate y economia de turno adaptadas a la clase (Accion, Accion Adicional, Reaccion, Maestrias de armas o gestion de concentracion).
- **Paginas A-5 y A-6:** Rasgos permanentes de clase/subclase, trucos fijos, invocaciones, juramentos o bloque completo de familiar/mascota si aplica.
- **Paginas A-7 y A-8:** Objetos magicos o especiales permanentes (con advertencias o maldiciones) y una pagina de registro a lapiz para notas fijas de campana.

### 4. Generar el Cuadernillo B (Perfil Actualizable - 1 folio A4 / 4 paginas A5)

Crea un PDF en A4 apaisado impuesto en un unico folio a doble cara (orden de paginas A5 en 2 caras: `[4, 1]`, `[2, 3]`) para que el jugador solo reimprima una hoja al subir de nivel:

- **Pagina B-1:** Resumen de nivel actual (PG, Dados de Golpe, CA, Iniciativa, Velocidad, Competencia), tabla de atributos/salvaciones y ataques principales con bonificadores y maestrias.
- **Pagina B-2:** Lista de habilidades con bonificadores actuales y recursos de descanso corto/largo con casillas marcables a lapiz (espacios de conjuro, Magia de Pacto, Canalizar Divinidad, Tomar Aliento, Recuperacion Arcana, etc.).
- **Pagina B-3:** Conjuros preparados/conocidos del nivel actual (o tabla de maniobras/dotes activas para clases marciales) con alcance, tiempo de lanzamiento y efecto resumido.
- **Pagina B-4:** Equipo, consumibles, monedas y espacio pautado para notas de sesion.

### 5. Adaptar el contenido segun la clase

- **Picaro:** Enfatiza Accion Astuta, Ataque Furtivo, Sigilo (CD 15 en 5.5e), Juego de Manos y uso de herramientas.
- **Guerrero:** Sustituye las secciones de magia por Maestrias de Armas, Estilo de Combate, Tomar Aliento, Accion Trepidante, Mente Tactica y maniobras de subclase.
- **Clerigo:** Destaca Canalizar Divinidad, conjuros de Dominio siempre preparados, concentracion y gestion de curacion/apoyo.
- **Brujo:** Destaca Magia de Pacto (recuperacion en descanso corto), Invocaciones Sobrenaturales, Pacto elegido y trucos potenciados.
- **Mago:** Destaca Recuperacion Arcana, rituales sin preparar desde el libro de conjuros, preparacion diaria y control de campo.

### 6. Entregar con instrucciones de impresion

Proporciona los archivos descargables (`.zip` de tapas, PDF del Cuadernillo A y PDF del Cuadernillo B) y recuerda al usuario la configuracion exacta:

- Papel A4 en orientacion **Horizontal / Apaisada**, escala al **100%**.
- **Doble cara: Voltear por el borde corto** (Flip on short edge).
- Doblar los cuadernillos por la linea central y sujetarlos dentro de las tapas con una goma elastica por el lomo.

## Errores comunes a evitar

- **No incrustar imagenes externas que fallen en PDF:** Genera siempre las tapas como JPG de alta resolucion en el montaje A4 independiente para garantizar que se impriman nitidas y en cartulina gruesa.
- **No mezclar datos volatiles en el Cuadernillo A:** Evita poner PG maximos, CD de conjuros o bonificadores numericos que suben por nivel en el manual permanente; reservalos para el Cuadernillo B.
- **No recortar contenido al editar:** Si el usuario pide anadir una seccion nueva a un cuadernillo ya generado, conserva integro el contenido previo y ajusta el espaciado o la tipografia para que quepa todo.
- **Respetar las reglas de D&D 5.5e (2024):** Usa terminologia actualizada (Especie, Dotes de Origen, Maestrias de Armas, accion Influenciar, Esconderse CD 15, Ventaja por herramienta + habilidad).
