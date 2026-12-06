# Seguimiento del cierre de AtmosLink del 29 de noviembre

## ERA5-Land

La marca del Controlador permanecía el 10 de octubre a las 04:00 UTC por decisión de operación. El archivo científico se actualiza en Legion. Antes de la intervención, su CSV reconciliado ya llegaba al 22 de noviembre a las 23:00 UTC. El catálogo consultado el 5 de diciembre ofrecía noviembre hasta el día 30.

Se descargó de Copernicus el intervalo del 23 al 30 de noviembre, ambos inclusive, con la misma selección de variables y área. El NetCDF contiene 192 horas UTC consecutivas y seis componentes válidos en cada uno de los tres puntos de extracción. SHA-256 del NetCDF: 52b8246f4a052225af29cc9ab03f385d2f5717846e2281b59fa4f5beebc093bf.

La extensión horaria tiene 576 filas únicas por sitio y hora. La desacumulación de lluvia utiliza la última muestra del 22 como predecesora. Se conservaron 575 valores horarios de precipitación válidos y un incremento negativo, marcado sin valor derivado en CU01 el 23 a las 13:00 UTC. La extensión termina el 30/11 a las 23:00 UTC. SHA-256 del CSV: 7e4772bb99e6451be0582d9267e57aba43329ae470297546737fd7e155a3ba97. Los datos permanecen en el directorio era5/extension_20261130_utc del expediente longitudinal de Legion. La campaña principal siguió adquiriendo.

## Operación y respaldo

Se confirmó acceso SSH a SJ01 desde Controlador y el servicio meteorológico activo. El sincronizador registró una expiración de 55 s en la fase posterior a la copia y después finalizó con éxito. El servicio de acceso remoto al AP conserva un fallo por sintaxis antigua de Tailscale Serve. El último fallo del servicio independiente de respaldo registró cuota HTTP 403 de Drive. La recuperación programada sí confirmó ambos destinos para el ZIP del 5/12 a las 18:54.

Para el ZIP del 29/11 a las 23:50 se verificó independientemente la copia principal por nombre, tamaño (333925761 bytes) y MD5 (22670632ec46a9a0118d2c2e33c3f22e). La comprobación inicial del directorio UNC reveló que faltaba el archivo.

El ZIP del servicio independiente que falló el 5/12 a las 02:47 también se recuperó en ambos destinos, según su registro 2/2. La copia adicional del ZIP histórico del 29/11 al disco de Legion quedó pendiente de la comprobación interactiva de Tailscale SSH. La corrección meteorológica sí quedó en Legion, con manifiesto verificable. La tarea diaria recibió la indicación de comprobar ese expediente y de registrar por separado las marcas de Controlador, Legion y CDS.

El 6/12 se recuperó íntegramente la copia faltante en Drive UNC mediante carga reanudable. La API confirmó 333925761 bytes y MD5 22670632ec46a9a0118d2c2e33c3f22e en UNC. Ambos valores coinciden con la copia principal y con el MD5 local registrado en noviembre. Se cierra la incidencia de redundancia del ZIP del 29/11 a las 23:50.
