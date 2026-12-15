---
name: dnd-panel-tactico
description: Crea un panel tactico interactivo y grimorio web en un unico archivo HTML autocontenido para cualquier personaje de D&D 5.5e (reglas 2024), sin tirador de dados para jugar con dados fisicos. Incluye trackers con autoguardado en localStorage, una seccion de narracion personalizada por resultado del dado (toque personal de roleo) y una guia integrada con la estetica visual de la portada del personaje. Usala cuando el usuario pida crear un panel tactico HTML, ficha interactiva, app web de mesa o grimorio digital para su personaje o sus companeros de campana.
---

# dnd-panel-tactico

Genera una aplicacion web interactiva en un unico archivo HTML autocontenido (`index.html`) pensada para usar en mesa o publicar directamente en GitHub Pages o Netlify Drop, adaptada a cualquier clase de D&D 5.5e.

## Cuando usar esta skill

- El usuario pide crear un panel tactico interactivo, ficha web o grimorio HTML para un personaje de D&D 5.5e.
- El usuario quiere replicar una interfaz con contadores persistentes (`localStorage`), guia integrada y descripciones narrativas de acciones para si mismo o para un companero de campana (clerigo, brujo, guerrero, mago, picaro, etc.).
- El usuario busca una herramienta sin tirador de dados digital, disenada para acompanar tiradas con dados fisicos en mesa.

## Pasos

### 1. Recopilar datos y estetica del personaje

Extrae de la ficha, guia previa o pregunta brevemente lo que falte:

- Nombre, apodo, especie, clase, subclase, trasfondo y nivel actual.
- Estadisticas y recursos trackeables: PG maximos, Dados de Golpe, CA base y modificadores temporales (como *Escudo*, *Furia* o *Postura*), espacios de conjuro o recursos de clase (Canalizar Divinidad, Magia de Pacto, Accion Trepidante, Inspiracion Heroica, etc.).
- Companeros, familiares, invocaciones, objetos especiales, maldiciones o mecanicas homebrew de la campana.
- Identidad narrativa: personalidad, muletillas, gestos caracteristicos y estilo visual deseado (paleta de colores, texturas y tipografia inspiradas en su portada o arquetipo).

### 2. Definir la arquitectura de 3 vistas

Construye la aplicacion en un unico archivo `.html` sin dependencias externas (excepto Google Fonts con fallback seguro) organizado en 3 pestanas claras:

1. **Panel Tactico (mecanica y contadores):**
   - Cabecera compacta con identidad del personaje y botones rapidos de **Descanso Corto** y **Descanso Largo** (que restauran automaticamente los recursos correspondientes de la clase).
   - Control de PG actuales, PG temporales y botones rapidos de dano/curacion.
   - Indicador de CA con interruptores interactivos para estados o conjuros defensivos frecuentes.
   - Contadores visuales marcables para espacios de conjuro, Dados de Golpe, Inspiracion Heroica y recursos propios de la clase.
   - Bloques dedicados para familiares, mascotas, objetos especiales con cargas o advertencias visibles (como vulnerabilidades o maldiciones).
   - Resumen de habilidades clave, oro y un area de notas de sesion.
   - **No incluyas tirador de dados:** el jugador tira dados fisicos en la mesa.

2. **Guia de Narracion ("Toque de Personaje"):**
   - Selector de rango del resultado obtenido en el dado fisico (**1-9 Fallo / Complicacion**, **10-14 Exito justo**, **15-19 Gran ejecucion**, **20+ Momento iconico**).
   - Filtros por categoria (Combate, Magia, Exploracion, Social o Rasgos de Clase).
   - Entre 10 y 12 tarjetas de acciones tipicas del personaje con descripciones cinematicas adaptadas a su personalidad y estilo, para evitar narraciones mecanicas.
   - Un generador o rotador de frases, gestos y detalles de roleo propios del personaje.

3. **Grimorio y Guia Integrada:**
   - Indice lateral o superior navegable con toda la documentacion del personaje: identidad y psicologia, tacticas de combate, economia de turno, trucos/conjuros o maniobras, reglas utiles de D&D 5.5e (como herramientas, maestrias de armas o concentracion) y proyectos/objetos especiales.

### 3. Adaptar trackers y estetica segun la clase

- **Picaro:** Accion Astuta, Ataque Furtivo, Sigilo (CD 15), Juego de Manos, herramientas y trucos/conjuros si es Embaucador Arcano.
- **Guerrero:** Tomar Aliento, Accion Trepidante, Indomable, Maestrias de Armas y dados de superioridad o maniobras de subclase.
- **Clerigo:** Canalizar Divinidad, indicador visual de Concentracion activa, conjuros de Dominio y espacios de conjuro por nivel.
- **Brujo:** Espacios de Magia de Pacto (restaurados en descanso corto), Invocaciones Sobrenaturales, Pacto y maldiciones/marcas activas.
- **Mago:** Recuperacion Arcana (1 vez por descanso largo), rituales disponibles, indicador de Concentracion y libro de conjuros.

### 4. Garantizar usabilidad en mesa y persistencia

- Guarda todo el estado editable (PG, espacios usados, estados activos, oro, notas, contadores de objetos) en `localStorage` bajo una clave unica con el nombre del personaje, e incluye un boton discreto de reinicio con confirmacion.
- Disena el layout 100% responsive para funcionar bien tanto en ordenador como en tablet o movil (sin barras de desplazamiento horizontales).
- Mantiene alto contraste y legibilidad incluso con luz tenue de mesa de rol.

### 5. Entregar listo para publicar

Entrega el archivo HTML listo para descargar y recuerda al usuario que puede abrirlo localmente con doble clic o subirlo como `index.html` a GitHub Pages o Netlify Drop para usarlo desde cualquier navegador o movil.

## Errores comunes a evitar

- **No anadir tiradores de dados digitales:** respeta la experiencia fisica de la mesa; usa el resultado del dado solo como selector de narracion.
- **No depender de CDNs criticos para la logica:** todo el CSS y JavaScript debe ir inline en el archivo HTML para que funcione incluso sin conexion a internet.
- **No olvidar el autoguardado:** cualquier clic en un contador o texto en notas debe persistirse al instante en `localStorage` para no perder datos al recargar la pagina.
- **Respetar las reglas de D&D 5.5e (2024):** emplea terminologia actualizada (Especie, Maestrias de Armas, Accion Influenciar, Esconderse CD 15, Ventaja por herramienta + habilidad).
