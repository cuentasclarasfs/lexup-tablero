# Tablero de LexUp · instrucciones para Claude

Esta carpeta es el tablero que Joaco (LexUp) mira con Cuentas Claras: https://lexup.cuentasclarasfs.com
Lo armó Cuentas Claras. Joaco y su Claude lo pueden cambiar a gusto.

## Cómo está hecho
- Todo es **un solo archivo: `index.html`** (HTML + CSS + JavaScript, sin frameworks ni librerías). Los gráficos se dibujan a mano en SVG (función `barras`) y los embudos con `embudo`.
- Se publica solo con **GitHub Pages**: cada `git push` a `main` queda en la web en 1 o 2 minutos.
- **Los datos no están acá.** La página los pide a `https://cuentasclarasfs.com/wp-json/cc/v1/lexup` con la cabecera `X-Clave` (la clave que se escribe al entrar; queda guardada en el navegador). Ese servicio lee las planillas de Google de LexUp cada 10 minutos y lo mantiene Cuentas Claras.

## Qué devuelve el servicio de datos
Un JSON con cada pestaña como lista de filas (cada fila, una lista de celdas en texto, tal cual la planilla):
- `eco`: «EERR Economico» (planilla LexUp - Admin). Fila 2 = meses (`enero26`…). Arriba los clientes, después Renovados, Primer programa, Total Ventas, gastos, resultado e indicadores.
- `fin`: «EERR Financiero 26».
- `ingresos`: «Ingresos», solo fecha, origen, cliente, cuenta, monto y moneda.
- `metrics`: «Metrics 26 ARG» (planilla Equipo Ventas). Una fila por semana.
- `reuniones`: «Resumen Reuniones», sin teléfonos, Instagram, Looms ni transcripciones.
- `actualizado`: cuándo se leyeron. `aviso`: si alguna planilla no se pudo leer y se muestra la copia anterior.

**¿Necesitás otra pestaña?** Pedila con `?extra=admin:<gid>` o `?extra=ventas:<gid>` (hasta 8, separadas por coma). El `gid` es el número que aparece en la dirección de la planilla al abrir esa pestaña (`...#gid=123456`). Llega en `datos.extra["admin:123456"]`. `admin` = planilla «LexUp - Admin», `ventas` = «Equipo Ventas - LexUp».
Para traer los datos recién leídos (sin la copia de 10 minutos): `?fresco=1`.

Los montos llegan como texto con formato argentino (`$1.234,56`, `12%`): usar `num()` / `n0()`. Fechas `dd/mm/aaaa` (a veces sin año): `fechaDMY()`.

## Cómo probar un cambio antes de publicarlo
1. Desde esta carpeta: `python3 -m http.server 8000` y abrir http://localhost:8000
2. Entrar con la clave de siempre. Revisar la pestaña cambiada, la consola sin errores y cómo se ve en el celular.
3. Recién ahí: `git add -A && git commit -m "…" && git push`.

## Reglas
- **El repositorio es público**: nunca subir la clave, los links o identificadores de las planillas, teléfonos ni datos de clientes. Los datos solo viajan desde el servicio con la clave.
- No borrar el archivo `CNAME`: es lo que hace que la web ande en lexup.cuentasclarasfs.com.
- Si un número del tablero no coincide con la planilla, manda la planilla: revisar cómo se lee esa fila (las filas se buscan por su nombre en la columna B, por ejemplo «Total Ventas»; si se renombran en la planilla, hay que cambiarlas acá también).
- Si hay que cambiar qué datos devuelve el servicio (no solo sumar pestañas), escribirle a Cuentas Claras.
- Diseño: colores y fuentes de Cuentas Claras (variables al principio del CSS). Todo gráfico muestra el monto exacto al pasar el mouse (atributo `data-tip`).
