# Pantalla Informativa de Cursos

Este proyecto es una página web diseñada para mostrar información dinámica de un centro (como un CPR), incluyendo el horario diario, una imagen aleatoria y datos adicionales como la temperatura.

## 📋 Características

- 📅 **Horario dinámico por día**
  - Obtiene los datos automáticamente desde Google Sheets
  - Detecta el día de la semana y muestra la pestaña correspondiente
  - Formatea el contenido en una tabla clara y legible

- 🖼️ **Imagen aleatoria**
  - Carga automáticamente una imagen desde una carpeta local
  - Selección aleatoria en cada carga

- 🌡️ **Panel informativo**
  - Espacio preparado para mostrar temperatura u otros datos

- 🔄 **Actualización automática**
  - La página se recarga cada 5 minutos

- 🎵 **Música de fondo**
  - Reproducción automática en bucle

- 📊 **Interfaz visual**
  - Diseño oscuro moderno
  - Barra lateral con contenido adicional
  - Mensajes de estado (cargando, error, éxito)

## ⚙️ Configuración

Antes de usar el proyecto, debes configurar lo siguiente en el archivo HTML:

### 1. Google Sheets

```js
var SPREADSHEET_ID = 'TU_ID_AQUI';
var API_KEY = 'TU_API_KEY_AQUI';
```

- La hoja debe tener pestañas con los nombres:
  - `Lunes`, `Martes`, `Miércoles`, `Jueves`, `Viernes`
- La primera fila se usa como encabezado

### 2. Imágenes

Configura la carpeta y formato:

```js id="gyiyvd"
var CARPETA_IMAGENES = 'imagenes';
var PREFIJO = 'IMG_';
var EXTENSION = '.jpg';
var NUMERO_MAXIMO_IMAGENES = 3;
```

Ejemplo de estructura:

```
/imagenes
  IMG_1.jpg
  IMG_2.jpg
  IMG_3.jpg
```

## 🚀 Uso

1. Descarga el archivo HTML.
2. Configura:
   - ID de Google Sheets
   - API Key
3. Añade la carpeta de imágenes.
4. (Opcional) Añade música en:

```
/musica/musica-fondo.mp3
```

5. Abre el archivo en el navegador.

## ⚠️ Notas

- Si es fin de semana, se mostrará un mensaje automático.
- Si la hoja está vacía o no existe, se mostrará un error.
- La API de Google Sheets debe estar habilitada en tu proyecto de Google Cloud.
- El volumen de la música está reducido por defecto.

## 📌 Personalización

Puedes modificar fácilmente:

- Títulos (ej: "Bienvenidos al CPR")
- Ciudad y temperatura
- Colores y estilos en CSS
- Intervalo de actualización (meta refresh)

---
