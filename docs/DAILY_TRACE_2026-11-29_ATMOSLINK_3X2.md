# AtmosLink · trazabilidad del 29 de noviembre de 2026

Auditoría retrospectiva del día civil de Lima, efectuada el 30 de noviembre. Consultas de lectura a SQLite del Controlador, systemd en ambos equipos y registros de los dos ejecutores. La campaña factorial terminó el 28 de octubre. Los pares TCP del 29 corresponden a la prospectiva.

## Integración y observaciones de campo

El último rf_timestamp_local de scientific_campaign_6g_integrated alcanzó el 29/11 a las 23:59:07 (referencia del 15/09 a las 23:36:42). De 331 filas, 119 fueron COLLECTION_ERROR, 27 registraron enlace dual a 6475/20 y 185 a 6655/20. La correspondencia meteorológica dual fue de 118/119, 24/27 y 180/185 respectivamente. El emparejamiento climático por sí solo no valida una observación RF.

Para 6655 MHz y 20 MHz, el acumulado por fecha RF hasta el 23/11 inclusive contiene 2486 filas, 2430 duales y 56 sin correspondencia CU01. Hasta el 29/11 inclusive son 2671, 2610 y 61. Las cinco excepciones posteriores tienen fecha 29/11 e IDs 27142, 27219, 27220, 27259 y 27290. Las 61 tienen correspondencia SJ01. El CSV adjunto permite reproducir el inventario actual. Se descargó de Drive el ZIP de las 23:01 del 23/11 y se compararon los pares (id, rf_timestamp_local) de sus 56 excepciones con los del mismo corte en la base actual. El cotejo ordenado por ID devolvió cero diferencias. Se preservan los registros.

En station_observations y master_observations_multistation constan 1352 filas CU01 y 924 SJ01. Temperatura media 19,45 y 10,15 °C respectivamente. En las observaciones físicas, las tres banderas BME, lluvia y viento valen 1 en todas las filas recibidas. Últimas muestras a las 23:59:50 y 23:58:09. Los indicadores describen las filas recibidas. En SJ01 se confirmó por SSH el servicio weather-logger-sj01 activo y último arranque el 29 a las 09:50.

## Prospectiva y estado de servicios

P06_S05 quedó certificada INELIGIBLE_NO_EXPOSURE, con cero filas y exclusión reconciliada a las 12:08. P06_S06 registró 45 oportunidades y 45 mediciones completas, con 45 identificadores, cada uno con DL y UL OK. Medias de 34,57 y 18,62 Mb/s. Las 90 filas tienen lectura AP y SM 6655/20, unidas por campaña, test_id y dirección. Primer inicio 12:45:07, último 23:45:25. El diario registró 719 errores por HALT y 10 de extremo inaccesible, un MISSED_WINDOW_HALT y una reconciliación. Son repeticiones del ejecutor, no 729 incidentes independientes.

El ejecutor factorial conserva FINAL_BASELINE de octubre y un executor_failure reconciliado de septiembre. En los directorios de estado inspeccionados no se encontró marcador activo SAFE_ABORT o executor_failure. Se verificaron timers de prospectiva, sincronización, watchdog meteorológico, validación y respaldos. Validación científica finalizó con código cero a las 00:14 del 30. Al inspeccionar systemd estaban fallidos atmoslink-remote-backup, atmoslink-backup-recovery y tailscale-serve-ap.

## Datos de proveedores

Las máximas locales UTC para CU01, SJ01 y MID_LINK son idénticas por fuente. POWER alcanzó el 27/11 a las 23:00 (+6 días frente al control del 23). ERA5-Land continúa en el 10/10 a las 04:00. La API horaria POWER consultada para los tres puntos en UTC devolvió como última hora válida el 27/11 a las 23:00 para T2M, T2MDEW, RH2M, PS, WS10M y PRECTOTCORR. El catálogo CDS declara extensión temporal hasta el 24/11 a las 00:00 UTC. Este último valor es metadato del producto y no certifica la hora exacta de cada variable y punto. Las restricciones de selección del CDS admiten hasta el 24/11 a las 23:00 UTC para temperatura, punto de rocío, presión superficial, precipitación y ambas componentes del viento. La diferencia respecto al máximo local es de 45 días y 19 horas. El scheduler local registró cero horas candidatas.

Fuentes oficiales consultadas: https://cds.climate.copernicus.eu/api/catalogue/v1/collections/reanalysis-era5-land y https://power.larc.nasa.gov/api/temporal/hourly/point .

## Respaldo

El log de recuperación acredita 2/2 para el ZIP de las 17:47 (332891725 bytes). El ZIP local de las 23:50 tiene 333925761 bytes. El primer intento y el reintento de las 00:29 fallaron en el destino primario. El log del servicio independiente también documenta HTTP 403 por cuota en una ejecución anterior.

La base extraída del ZIP de las 23:50 reproduce los seis máximos de las series locales. En el journal de las unidades factoriales andean-campaign y andean-throughput no hubo coincidencias para SAFE_ABORT o executor_failure en el día civil auditado.

En la recuperación manual del 30/11 a las 00:42, ambos destinos devolvieron HTTP 403 RATE_LIMIT_EXCEEDED. Queda abierta la confirmación de las dos copias del último ZIP. MD5 local para el cotejo: 22670632ec46a9a0118d2c2e33c3f22e. El ZIP histórico del 23/11 descargado de Drive confirma también las seis marcas temporales usadas como referencia.
