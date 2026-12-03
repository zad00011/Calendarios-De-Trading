# Calendarios de Trading

Calendario para llevar el registro diario de un bot de trading (configurado para **HEXAAA** en el oro **XAUUSD.sc**, cuenta cent de Vantage, noches de domingo a viernes de 22:00 a 03:00).

## Cómo usarlo

**Opción 1: abrirlo en el PC (sin internet)**
1. Descarga el repositorio: botón verde **Code → Download ZIP** y descomprímelo.
2. Abre el archivo **`index.html`** con doble clic (se abre en el navegador).

**Opción 2: como página web (GitHub Pages)**
1. En GitHub: **Settings → Pages**.
2. En *Build and deployment*: Source **Deploy from a branch**, Branch **main**, carpeta **/ (root)** → **Save**.
3. En 1–2 minutos aparece el enlace (algo como `https://zad00011.github.io/Calendarios-De-Trading/`).
   (En una cuenta gratuita, GitHub Pages solo funciona si el repositorio es **público**.)

## Qué hace
- Calendario mensual de **domingo a viernes** (sábado cerrado). Cada noche se guarda en la fecha en que empieza (22:00).
- Anotas: resultado de la noche en **centavos (USC)**, lote base, lote máximo alcanzado, **horas de trading** y una nota. Muestra el total de horas, las horas por semana y la ganancia media por hora.
- Colorea cada noche (verde ganancia, rojo pérdida), suma cada **semana** y muestra: balance estimado, total, noches +/−, mejor y peor noche, lote máximo visto.
- Cambia entre **centavos y dólares**.
- **Guardar en bloc de notas (.txt)**: descarga todo el registro como texto, con la fecha y hora en el nombre (`2026-12-03_2215_registro_hexaaa.txt`), así al ordenar la carpeta por nombre quedan por fecha.
- **Copia de seguridad (.json)** y **Restaurar copia**: para pasar el registro a otro navegador o PC.

## Dónde se guardan los datos
En el **navegador** donde lo uses (almacenamiento local). No se suben a internet.
Si borras los datos del navegador o cambias de PC, se pierden: **descarga la copia de seguridad de vez en cuando**.
