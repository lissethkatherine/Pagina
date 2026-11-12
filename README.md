# DEV EMERGENCY KIT ⚡

Aplicación web de productividad personal diseñada para organizar actividades, priorizar tareas y registrar el avance diario desde un solo lugar.

## Descripción

**DEV EMERGENCY KIT** reúne herramientas sencillas para planificar el trabajo y mantener el enfoque. La aplicación permite crear actividades, asignarles prioridad y categoría, controlar su estado mediante un tablero Kanban y registrar las acciones realizadas.

Los datos se guardan automáticamente en el almacenamiento local del navegador (`localStorage`), por lo que no es necesario crear una cuenta ni configurar una base de datos.

## Funcionalidades

- **Panel de inicio:** muestra el total de actividades, las pendientes, las terminadas y el porcentaje de progreso.
- **Gestión de tareas:** permite crear, editar, eliminar, buscar y marcar actividades como terminadas.
- **Prioridades y categorías:** organiza las actividades por prioridad (alta, media o baja) y categoría (estudio, proyecto, personal o equipo).
- **Misiones RPM:** reúne las actividades de prioridad alta para facilitar la identificación de lo más importante.
- **Tablero Kanban:** visualiza y cambia las actividades entre los estados pendiente, en progreso y terminada.
- **Zona de enfoque:** incluye un temporizador Pomodoro de 25 minutos que puede vincularse con una actividad.
- **Activity Log:** registra acciones con fecha y hora, y permite exportar el historial junto con las tareas en formato JSON.
- **Diseño adaptable:** interfaz oscura que se ajusta a pantallas de escritorio y dispositivos móviles.

## Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript
- `localStorage` para la persistencia de datos en el navegador
- `BroadcastChannel` y el evento `storage` para sincronizar cambios entre pestañas compatibles

No requiere frameworks, instalación de dependencias ni servidor backend.

## Estructura del proyecto

```text
DEV_EMERGENCY_KIT/
├── index.html
├── style.css
├── app.js
├── calendario_de_misiones/
│   ├── code.html
│   └── screen.png
├── inicio_dev_emergency_kit/
│   ├── code.html
│   └── screen.png
├── mi_progreso/
│   ├── code.html
│   └── screen.png
├── mis_tareas/
│   ├── code.html
│   └── screen.png
├── nueva_misi_n_rpm/
│   ├── code.html
│   └── screen.png
├── zona_de_enfoque/
│   ├── code.html
│   └── screen.png
├── dev_emergency_kit/
│   └── DESIGN.md
└── dev_emergency_kit_logo/
    └── screen.png
```

Los archivos `index.html`, `style.css` y `app.js` conforman la aplicación principal. Las carpetas adicionales contienen pantallas, imágenes y referencias visuales del diseño.

## Cómo ejecutar el proyecto

1. Descarga o clona el repositorio.
2. Abre la carpeta `DEV_EMERGENCY_KIT`.
3. Abre el archivo `index.html` en un navegador actualizado.

También puedes abrir la carpeta en Visual Studio Code y ejecutar `index.html` con la extensión **Live Server**.

> La aplicación funciona directamente en el navegador. No es necesario ejecutar comandos de instalación ni iniciar un backend.

## Uso básico

1. En **Inicio** o **Mis tareas**, selecciona **Nueva actividad** o **Agregar**.
2. Escribe el nombre de la actividad y completa, si lo deseas, su fecha, hora, prioridad, categoría y notas.
3. Cambia su estado desde **Mis tareas** o muévela en el tablero **Kanban**.
4. En **Zona de enfoque**, selecciona una actividad e inicia el temporizador Pomodoro.
5. Consulta **Activity Log** para revisar las acciones registradas.
6. Usa **Exportar JSON** para descargar una copia de las tareas y del historial.

## Almacenamiento y datos

La información se almacena en el navegador mediante la clave `dek-v3` de `localStorage`.

- Los datos permanecen en el navegador y dispositivo donde se creó la información.
- Borrar los datos del sitio o del navegador puede eliminar las actividades guardadas.
- La aplicación no sincroniza información mediante una cuenta o servidor remoto.
- Se recomienda exportar periódicamente el historial como respaldo.

## Personalización

- Modifica `style.css` para cambiar colores, tipografías, distribución y estilos.
- Modifica `app.js` para ajustar las funcionalidades y la lógica de la aplicación.
- Modifica `index.html` para cambiar la estructura inicial de la interfaz.

## Estado del proyecto

Proyecto frontend de productividad personal. La versión principal se ejecuta localmente en el navegador y utiliza almacenamiento local; no incluye autenticación ni una API/backend.

---

**DEV EMERGENCY KIT** · Organiza, ejecuta y registra tu progreso.
