# PDFCore Beta 0.3.5

PDFCore es una aplicación de escritorio para comprimir archivos PDF de forma rápida y sencilla utilizando Ghostscript.

## Requisitos

* Windows 10 o Windows 11 (64 bits).

No es necesario instalar Python ni ninguna dependencia adicional.

## Cómo ejecutar

1. Extrae el contenido del archivo ZIP en una carpeta.
2. Abre la carpeta **PDFCore**.
3. Ejecuta **PDFCore.exe**.

> **Importante:** No muevas ni elimines las carpetas `_internal`, `assets` o `ghostscript`, ya que contienen los archivos necesarios para el funcionamiento de la aplicación.

## Cómo usar

1. Haz clic en **Seleccionar PDF**.
2. Elige el archivo que deseas comprimir.
3. Selecciona la calidad de compresión:

   * **Screen**: Máxima compresión.
   * **Ebook**: Equilibrio entre tamaño y calidad.
   * **Printer**: Calidad para impresión.
   * **Prepress**: Conserva la mayor calidad posible.
4. Haz clic en **Comprimir PDF**.
5. El archivo comprimido se guardará en la misma carpeta que el original con el sufijo `_compressed.pdf`.

## Solución de problemas

### La aplicación no abre

* Asegúrate de haber extraído completamente el archivo ZIP antes de ejecutarla.
* Verifica que `PDFCore.exe` permanezca junto con las carpetas que lo acompañan.

### Windows muestra una advertencia de seguridad

Si Windows SmartScreen muestra una advertencia:

1. Haz clic en **Más información**.
2. Selecciona **Ejecutar de todas formas**.

Esto puede ocurrir porque la aplicación no está firmada digitalmente.

## Información

**Aplicación:** PDFCore

**Versión:** Beta 0.3.5

**Desarrollador:** Jony65s
