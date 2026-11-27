# micurriculum
este repositorio contiene una pagina web donde muestro mis antecedentes, experiencia laboral, etc

---

## Registro de trabajo

Reglas: cada tarea se anota acá y también en `C:\IAGenerativa\HISTORIAL.md`, con qué se pidió, qué se hizo y qué falta. Se conserva el texto original de este README.

### 26 de noviembre de 2026 — OCR local en español

- **Qué pedimos:** instalar un programa de OCR que leyera imágenes en español, sin enviarlas a internet, probarlo y avisar qué se instaló.
- **Qué hicimos:** se instaló **Tesseract OCR 5.5.3** (`C:\Users\Usuario\AppData\Local\Tesseract-OCR`) con modelos `spa`, `eng` y `osd`, y **gImageReader 3.4.5** como interfaz gráfica (`C:\Users\Usuario\AppData\Local\gImageReader`). Todo funciona en la PC, sin subir imágenes a ningún servidor. Quedaron scripts y pruebas en `C:\IAGenerativa\OCR_Local\`.
- **Qué falta:** nada.

### 26 de noviembre de 2026 — Ejercicio 27: imágenes y muestra

- **Qué pedimos:** crear la carpeta `27` en `C:\IAGenerativa` y traer las imágenes recién descargadas; después dejar solo 5 al azar en una subcarpeta.
- **Qué hicimos:** se copió `Ejercicio27_Imagenes.zip` y se extrajeron **200 `.jpg`** en `27\Imagenes\`. Se creó `27\Muestra_5_Aleatorias\` con 5 imágenes elegidas al azar (copias; las 200 originales siguen intactas).
- **Qué falta:** nada.

### 26 de noviembre de 2026 — OCR de las facturas a Excel

- **Qué pedimos:** leer con OCR las 5 imágenes, guardar una fila por factura con empresa, número, vencimiento e importe, y marcar las lecturas dudosas.
- **Qué hicimos:** se generó `27\Facturas_OCR.xlsx` (5 filas + hoja `Texto_OCR`) con empresa emisora, N° de factura, vencimiento de pago, vencimiento CAE de referencia e importe total. Los importes se controlaron por suma. Ninguna imagen trae vencimiento de pago: se marcó «No figura en la imagen» y el estado «Parcial»; no se inventó esa fecha.
- **Qué falta:** confirmar si con «vencimiento» se quería el vencimiento CAE.

### 26 de noviembre de 2026 — Programa OCR a Excel dentro de la carpeta

- **Qué pedimos:** crear en la carpeta de imágenes un programa Python que hiciera OCR y guardara el resultado en un Excel.
- **Qué hicimos:** se creó `27\Muestra_5_Aleatorias\ocr_a_excel.py`. Sin argumentos procesa las imágenes de su propia carpeta y escribe `Resultado_OCR.xlsx` ahí; también acepta otra carpeta y ruta de salida. Usa Tesseract con `-l spa`, genera hoja `Resultado` y hoja `Texto_OCR`. Se verificaron 5 filas y los acentos; se corrigió la fecha de emisión de `08359` (el CAE aparecía primero).
- **Qué falta:** nada.

### 26 de noviembre de 2026 — Git y clon de este repositorio

- **Qué pedimos:** instalar Git para trabajar con GitHub y clonar `https://github.com/pamepas/micurriculum.git` en la carpeta de trabajo, y abrir la carpeta.
- **Qué hicimos:** se instaló **Git for Windows 2.56.1** en `C:\Users\Usuario\AppData\Local\Programs\Git` (instalador oficial con SHA256 verificado) y se configuró el PATH. Prueba local de `init`/`add`/`commit`/`log` correcta. Se clonó el repositorio en `C:\IAGenerativa\micurriculum` (rama `main`, commit `7a5b079 Initial commit`) y se abrió en el Explorador.
- **Qué falta:** configurar `user.name` y `user.email` y la autenticación con GitHub antes de hacer `push`.

### 26 de noviembre de 2026 — Registro también en el README

- **Qué pedimos:** que todo lo que hagamos se guarde en un historial y también se registre en el README.
- **Qué hicimos:** `HISTORIAL.md` ya se venía actualizando al cierre de cada tarea. Se agregó la regla en `AGENTS.md` (sección 1, árbol de carpetas y punto 1 de «Cómo trabajamos») y se creó esta sección «Registro de trabajo» en el README del repositorio, conservando el texto original.
- **Qué falta:** nada. Este README quedó modificado en el clon (sin commit), a la espera de lo que decida la alumna.
