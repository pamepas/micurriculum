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

### 26 de noviembre de 2026 — Push a GitHub (pendiente)

- **Qué pedimos:** subir todos los cambios al repositorio.
- **Qué hicimos:** se configuró la identidad de Git (`Pamela Pasetto <pame.pas.31@gmail.com>`) y se creó el commit `38e4ea0` con este README. El archivo vacío `MiCurriculum.txt.txt` se dejó fuera por decisión de la alumna. El `git push origin main` no terminó: Git Credential Manager abrió Edge y el intento con código de dispositivo fue cancelado. No se guardaron credenciales.
- **Qué falta:** se retoma en la próxima sesión. La alumna eligió poner **Chrome como navegador predeterminado**; después hay que volver al flujo OAuth en navegador, hacer el push y verificar que `38e4ea0` esté en `origin/main`.

### 1 de diciembre de 2026 — Clon del repositorio carta-de-presentacion

- **Qué pedimos:** clonar `https://github.com/pamepas/carta-de-presentacion.git` en la carpeta de trabajo.
- **Qué hicimos:** se clonó con `git.exe` en `C:\IAGenerativa\carta-de-presentacion`. Se verificó remote `origin`, commit `3c668b9 Initial commit` y árbol de trabajo limpio. Contenido inicial: `README.md` y `.git`.
- **Qué falta:** nada. Si se va a trabajar en ese repositorio, falta configurar identidad/autenticación de Git antes de hacer `push`.

### 1 de diciembre de 2026 — Configuración de identidad Git

- **Qué pedimos:** configurar Git con `pame.pas.31@gmail.com` y `pamepas31`.
- **Qué hicimos:** se configuró globalmente `user.name = pamepas31` y `user.email = pame.pas.31@gmail.com` (verificado con `git config --global`).
- **Qué falta:** sigue pendiente la autenticación con GitHub para poder hacer `push`.

### 1 de diciembre de 2026 — Clon del repositorio Mi-primera-web

- **Qué pedimos:** clonar `https://github.com/pamepas/Mi-primera-web.git` en la carpeta de trabajo.
- **Qué hicimos:** se clonó en `C:\IAGenerativa\Mi-primera-web`. Se verificó remote `origin`, commit `5fc3236 Initial commit` y árbol de trabajo limpio. Contenido inicial: `README.md` y `.git`.
- **Qué falta:** nada. Antes de hacer `push` falta la autenticación de Git con GitHub (identidad global ya configurada).

### 1 de diciembre de 2026 — Preparación de autenticación GitHub por navegador

- **Qué pedimos:** configurar la autenticación de Git para usar la sesión de GitHub abierta en el navegador.
- **Qué hicimos:** se pasó `credential.gitHubAuthModes` a `browser` y se quitó `credential.guiPrompt`. Chrome está instalado, pero Windows no permitió cambiar el navegador predeterminado en silencio (sigue Edge); se abrió Configuración de apps predeterminadas.
- **Qué falta:** poner Chrome como predeterminado, autorizar GitHub en Chrome y completar/verificar el `push` pendiente.

### 1 de diciembre de 2026 — Página web carta de presentación (estudio jurídico)

- **Qué pedimos:** crear una página web relacionada con GitHub para `carta-de-presentacion`, adaptada a un estudio jurídico en azul y dorado.
- **Qué hicimos:** se creó `C:\IAGenerativa\carta-de-presentacion\index.html` con diseño azul/dorado, secciones típicas de estudio jurídico y placeholders para completar datos reales. Se abrió en el navegador; el archivo está sin seguimiento en git.
- **Qué falta:** completar datos reales, luego `git add`/`commit` y `push` (autenticación GitHub pendiente).

### 1 de diciembre de 2026 — Commit local de la página web del estudio jurídico

- **Qué pedimos:** guardar en git la página web creada en `carta-de-presentacion`.
- **Qué hicimos:** se hizo `git add index.html` y commit `e1df542` ("Agregar página web del estudio jurídico") en `C:\IAGenerativa\carta-de-presentacion`.
- **Qué falta:** `git push origin main` (autenticación GitHub pendiente).

### 1 de diciembre de 2026 — Push de carta-de-presentacion a GitHub

- **Qué pedimos:** retomar la autenticación y subir `carta-de-presentacion` a GitHub.
- **Qué hicimos:** se ejecutó `git push origin main` en `C:\IAGenerativa\carta-de-presentacion`; se subió `3c668b9..e1df542 main -> main` correctamente.
- **Qué falta:** sigue pendiente el push del commit `38e4ea0` en `micurriculum`, si se desea.

### 1 de diciembre de 2026 — Push de micurriculum a GitHub

- **Qué pedimos:** subir el repositorio `micurriculum` a GitHub.
- **Qué hicimos:** se commiteó el `README.md` actualizado (`adec063`) y se hizo `git push origin main`; se subió `7a5b079..adec063 main -> main`. `MiCurriculum.txt.txt` quedó fuera por decisión previa.
- **Qué falta:** nada para ese push. Esta entrada queda como cambio local posterior al push.

### 1 de diciembre de 2026 — Página web publicada en Mi-primera-web

- **Qué pedimos:** publicar la página web del estudio jurídico también en `https://github.com/pamepas/Mi-primera-web.git`.
- **Qué hicimos:** se copió `index.html` a `C:\IAGenerativa\Mi-primera-web`, se creó el commit `927a7c4` y se hizo push `5fc3236..927a7c4 main -> main`.
- **Qué falta:** nada.

### 1 de diciembre de 2026 — Cambio de nombre a Estudio Jurídico JAAQ

- **Qué pedimos:** cambiar el nombre del proyecto de página web a "Estudio Jurídico JAAQ".
- **Qué hicimos:** se actualizó el nombre en `index.html` de `carta-de-presentacion` y `Mi-primera-web` (4 reemplazos cada uno) y se hizo push en ambos repos (`9313110` y `86fe934` respectivamente; en Mi-primera-web se hizo rebase sobre `4393c93`).
- **Qué falta:** nada.
