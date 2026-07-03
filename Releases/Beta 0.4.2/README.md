# PDFCore Beta 0.4.2

PDFCore es una aplicación de escritorio para comprimir archivos PDF de forma rápida y sencilla utilizando Ghostscript, mediante una interfaz moderna, intuitiva y optimizada para Windows.

## Requisitos

* Windows 10 o Windows 11 (64 bits).

No es necesario instalar Python, Ghostscript ni ninguna dependencia adicional.

## Cómo ejecutar

1. Extrae el contenido del archivo ZIP en una carpeta.
2. Abre la carpeta **PDFCore**.
3. Ejecuta **PDFCore.exe**.

> **Importante:** No muevas ni elimines la carpeta **_internal**, ya que contiene todos los archivos necesarios para el funcionamiento de la aplicación.

## Cómo usar

1. Haz clic en **Seleccionar PDF**.
2. Elige el archivo que deseas comprimir.
3. Selecciona el perfil de compresión:

* 🚀 **Ultra**: Máxima reducción del tamaño del archivo. Ideal para compartir por correo o mensajería. La calidad de las imágenes disminuirá considerablemente.
* 🔥 **Extreme**: Alta compresión manteniendo una calidad aceptable para la mayoría de documentos.
* ⚡ **Screen**: Optimizado para visualizar en pantallas y dispositivos móviles.
* ⭐ **Ebook** *(Recomendado)*: Excelente equilibrio entre calidad y tamaño del archivo.
* 🖨 **Printer**: Pensado para impresión doméstica y de oficina.
* 💎 **Prepress**: Conserva prácticamente toda la calidad del PDF para impresión profesional.

4. Haz clic en **Comprimir PDF**.
5. El archivo comprimido se guardará automáticamente en la misma carpeta del PDF original con el nombre:

```text
nombre_del_archivo_compressed.pdf
```

## Solución de problemas

### La aplicación no abre

* Asegúrate de haber extraído completamente el contenido del archivo ZIP antes de ejecutar la aplicación.
* Verifica que **PDFCore.exe** permanezca junto con la carpeta **_internal**.

### Windows muestra una advertencia de seguridad

Si Windows SmartScreen muestra una advertencia:

1. Haz clic en **Más información**.
2. Selecciona **Ejecutar de todas formas**.

Esto ocurre porque la aplicación aún no cuenta con una firma digital.

## Información

**Aplicación:** PDFCore

**Versión:** Beta 0.4.2

**Desarrollador:** Jonathan Baltazar (Jony65s)

Gracias por utilizar **PDFCore**.
