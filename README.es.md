# WJR WebP Auto Converter

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

Plugin para WordPress que convierte las imágenes JPG y PNG subidas a WebP y aplica el tamaño, el peso y la calidad adecuados al uso de cada una. Cuando una imagen no cumple el estándar de la tienda, la subida se rechaza con un mensaje claro sobre lo que hay que corregir.

Fue creado para tiendas WooCommerce en las que las fotos de producto las suben personas sin formación en diseño, y en las que importan la velocidad y un catálogo uniforme.

## Funciones

- **Conversión automática** de imágenes JPG y PNG a WebP
- **Reglas según el contexto** para productos, logotipos e imágenes generales
- **Límite de peso por subida**, de 1 MB de forma predeterminada
- **Fotos de producto cuadradas**: se rechazan otras proporciones, con una tolerancia del 2 %
- **Protección contra bombas de descompresión**: las imágenes de más de 25 megapíxeles se rechazan leyendo solo la cabecera del archivo, antes de cargar la imagen en memoria
- **Corrección de la orientación EXIF** de fotos que aparecerían giradas
- **Gestión del archivo original**: borrarlo o moverlo a una carpeta de respaldo protegida
- **Aviso en el escritorio** cuando el servidor no puede generar WebP
- **Actualización desde el escritorio de WordPress**, mediante GitHub Releases

El plugin no recorta imágenes, no elimina fondos ni cambia colores.

## Reglas según el contexto

| Contexto | Cuándo se aplica | Tamaño máximo | Peso objetivo | Calidad |
|---|---|---|---|---|
| Producto | Subida hecha desde la pantalla de edición de un producto | 2 MP (unos 1400×1400 px), cuadrada | 350 KB | 90 a 80 |
| Logotipo | El nombre del archivo contiene `logo`, `marca`, `brand`, `icon`, `avatar`, `favicon` o `identidade` | 800 px en el lado mayor | 120 KB | 90 a 82 |
| Predeterminado | Todas las demás imágenes | 1200 px en el lado mayor | 200 KB | 90 a 60 |

## Cómo funciona

1. **Comprobar:** antes de aceptar la subida, el plugin comprueba el peso, la resolución y, en productos, la proporción.
2. **Redimensionar:** la imagen se gira si hace falta y se reduce al tamaño máximo de su contexto.
3. **Comprimir:** la calidad baja poco a poco hasta alcanzar el peso objetivo o la calidad mínima. Si el archivo sigue siendo pesado, las dimensiones se reducen gradualmente, hasta un ancho mínimo.
4. **Reemplazar:** el archivo WebP ocupa el lugar del original en la biblioteca de medios.

Si la conversión falla, se conserva el archivo original.

## Requisitos

- WordPress 5.8 o superior
- PHP 7.4 o superior, con la extensión GD y compatibilidad con WebP
- WooCommerce es opcional y solo hace falta para las reglas de producto

Los mensajes que ven los usuarios están en portugués de Brasil.

## Instalación

1. Descargue el ZIP del código fuente de la [última versión](https://github.com/acacioojunior-maker/wjr-webp-auto-converter/releases/latest).
2. En WordPress, vaya a **Plugins → Añadir nuevo → Subir plugin**, instálelo y actívelo.

No hace falta configurar nada. Las nuevas subidas se procesan a partir de ese momento; las imágenes existentes no cambian.

> De forma predeterminada, el archivo original se **borra** después de la conversión. Para conservar una copia, defina `WJR_WEBP_DELETE_ORIGINAL` como `false`.

## Configuración

Para cambiar los valores predeterminados, defina cualquiera de estas constantes en `wp-config.php`, antes de la línea que carga `wp-settings.php`:

| Constante | Valor | Descripción |
|---|---|---|
| `WJR_WEBP_MAX_UPLOAD_MB` | `1` | Peso máximo de la subida, en MB |
| `WJR_WEBP_MAX_MEGAPIXELS_BOMB` | `25` | Resolución máxima aceptada, en megapíxeles |
| `WJR_WEBP_SQUARE_TOLERANCE` | `0.02` | Tolerancia para fotos cuadradas (2 %) |
| `WJR_WEBP_START_QUALITY` | `90` | Calidad inicial |
| `WJR_WEBP_PRODUCT_MAX_MP` | `2.0` | Resolución máxima de producto, en megapíxeles |
| `WJR_WEBP_PRODUCT_MAX_KB` | `350` | Peso objetivo de producto, en KB |
| `WJR_WEBP_PRODUCT_MIN_QUALITY` | `80` | Calidad mínima de producto |
| `WJR_WEBP_DEFAULT_MAX_KB` | `200` | Peso objetivo de las imágenes generales, en KB |
| `WJR_WEBP_DEFAULT_MIN_QUALITY` | `60` | Calidad mínima de las imágenes generales |
| `WJR_WEBP_DELETE_ORIGINAL` | `true` | `false` mueve el original a `wp-content/wjr-originais-backup/` |

```php
define( 'WJR_WEBP_MAX_UPLOAD_MB', 2 );
define( 'WJR_WEBP_DELETE_ORIGINAL', false );
```

Hasta la versión 1.5.1, estas constantes usaban el prefijo `WRJ_WEBP_`. Los nombres antiguos siguen funcionando, y una carpeta `wrj-originais-backup` ya existente se sigue usando.

## Limitaciones

- Las importaciones masivas (CSV o API) pueden no indicar a WordPress a qué producto pertenece la imagen. En ese caso se aplican las reglas predeterminadas.
- La carpeta de respaldo está protegida por un archivo `.htaccess`, que solo funciona en servidores compatibles con Apache. En Nginx, bloquee el acceso en la configuración del servidor.

## Historial de versiones

Consulte [readme.txt](readme.txt) (en portugués).

## Licencia

[GPL-2.0-or-later](LICENSE). Las actualizaciones usan [Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker).
