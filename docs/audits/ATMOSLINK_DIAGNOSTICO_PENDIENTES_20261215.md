# AtmosLink — Informe de diagnóstico y dictamen científico
Fecha: 15 de diciembre de 2026. Zona horaria: America/Lima.
Ventana cerrada: [12/12/2026 04:00, 15/12/2026 04:00), 72 horas.

## Dictamen
**Certificación integral no concedida.** La campaña puede seguir adquiriendo datos, conservando los registros y aplicando exclusiones por variable; esta auditoría no demuestra aptitud integral de todas las variables. CU01 no alcanza el 95 % y temperatura/humedad SJ01 tampoco. La precipitación SJ01 ordinaria más FF64 supera la comprobación de continuidad digital. La RF disponible tiene cobertura superior al 95 %, con variables estructuralmente ausentes que impiden certificar todo el conjunto solicitado. La redundancia reciente del Controlador en Legion y Drive presenta incidencias.

Se ejecutaron consultas SQLite de solo lectura y diagnósticos mediante Legion. Se conservaron salidas en el espacio de la campaña longitudinal, subcarpeta audit_20261215_access. No se modificaron servicios, temporizadores, firmware, bases de producción ni configuración RF; no se relanzaron descargas ni respaldos. No se escribió en Research. Las campañas excluidas quedaron fuera de la intervención. V21 y la validación criptográfica FF64 se aceptan como antecedentes proporcionados, sin repetirlos ni crear V22.

## A. CU01: localización de la pérdida
Los 47 intervalos tienen un patrón común: la siguiente observación presenta t_s=61, inferior al valor anterior. El journal del watchdog registra 47 recuperaciones por ausencia de mediciones durante aproximadamente 308–419 segundos; el código confirma umbral de 300 s y comprobación cada 2 min. El logger vuelve a abrir el puerto serial y la estación reinicia su contador. La muestra del 12/12 10:08–10:15 documenta la secuencia completa.

Al correlacionar el interior de los huecos con el journal del logger, excluyendo 10 s de borde y los 65 s de recuperación final, no aparecen RX_VALIDO ni GUARDADO. La primera consulta sin excluir el borde contabilizaba mensajes retrasados del último registro: no deben interpretarse como nuevas observaciones durante el hueco.

**Conclusión verificable:** los 277 minutos faltan ya en la adquisición/registro local de CU01; no se explican por una transferencia tardía hacia la base central. El watchdog restablece la adquisición mediante reinicios, pero no recupera los minutos previos y rompe la continuidad del contador de arranque. No hay evidencia suficiente para distinguir bloqueo del emisor, atasco serial u otra causa interna del silencio inicial. Los logs no acreditan causalidad exclusiva de I2C, BME280, alimentación o firmware.

Se detectó un error aislado "database is locked" en el watchdog el 13/12 00:53:20, anterior a uno de los huecos; no demuestra que SQLite explique los 47. El volumen tiene 19 % ocupado y 362 GB libres. La búsqueda acotada del journal del kernel no devolvió coincidencias de desconexión USB, error I/O, OOM o ext4 en la ventana; esto no excluye averías no registradas.

Temperatura, humedad y precipitación están presentes y dentro de los límites básicos consultados en las 4 043 filas existentes; bme_ok y rain_ok valen 1. Esos indicadores no sustituyen calibración ni prueban exactitud física. Cobertura temporal: 93,59 %. No imputar los 277 minutos ni calcular lluvia por diferencias a través de reinicios sin evidencia adicional.

**Solución justificada:** ensayar en banco el candidato QC-01D y la referencia, con instrumentación de etapas, causa de reset y pulsos conocidos; reproducir por separado fallo de lectura y bloqueo de salida serial. El README del candidato advierte que no corrige una causa raíz demostrada y que el despliegue está prohibido sin pruebas. No basta reducir el umbral del watchdog: podría aumentar reinicios y pérdida de contadores. La intervención de campo deberá tener autorización expresa, binario de referencia, reversión y protección comprobada de pulsos.

## B. SJ01: continuidad ordinaria y FF64
La secuencia combinada de 4 320 observaciones muestra:
- Cero minutos duplicados y cero huecos entre registros consecutivos bajo el control de cadencia aplicado.
- Cero descensos del contador acumulado.
- Cero diferencias entre incremento del contador y pulses_delta del registro siguiente.
- 157 pulsos en total: 102 ordinarios y 55 FF64.
- Suma de precipitación reportada por minuto: 43,96 mm; FF64 aporta 15,40 mm. Son sumas de valores ya redondeados, no una nueva calibración. Las parejas observadas son 1 pulso/0,28 mm, 2/0,56 y 3/0,84.

No se detectaron reinicios ni saltos de contador incompatibles en esta ventana. Las diferencias de 2 o 3 pulsos coinciden con pulses_delta y corresponden a eventos registrados, no a errores de continuidad. La integridad digital y hashes previos se conservan como antecedente, sin recálculo.

**Admisión propuesta:** una capa derivada de precipitación, fuera de los originales, con clave única (estación, minuto UTC, variable), timestamp original, fuente ordinaria/FF64, identificador de origen o raw_sha256 ya verificado, versión del decodificador, unidades, periodo de calibración y bandera QC. Usar ordinario válido; aceptar FF64 cuando el minuto ordinario está ausente; si hay coincidencia, contrastar y retener una sola observación; si discrepan, declarar conflicto y excluir de la serie admitida. Conservar ambos candidatos y la decisión en trazabilidad. No reemplazar un ordinario inválido automáticamente sin regla documentada. La continuidad de contadores debe verificarse por segmentos delimitados por reinicios.

Existe un generador previo rain_layer_candidate.py y una copia FF64 sincronizada en el Controlador; se revisó el código, sin ejecutarlo. Su salida candidata está fechada el 11/12 y no acredita integración actual. No se insertó precipitación en producción.

Temperatura y humedad SJ01: 2 849/4 320 = 65,95 %. Las tramas FF64 admitidas aquí recuperan lluvia, no esas variables. Mantener sus valores ausentes; la continuidad de lluvia no permite certificar la meteorología completa.

## C. RF
| Serie/variable | Resultado en 72 horas | Evaluación |
|---|---:|---|
| RF local, representación CU01 y SJ01 | 4 231 minutos únicos por representación; 97,94 % | Supera 95 % para RSSI DL/UL, SNR DL/UL y MCS DL/UL |
| Configuración 6 GHz | 859 registros únicos; 858 operacionales y 1 error | Cadencia configurada 300 s; 864 oportunidades nominales; 99,31 % con valores |
| Frecuencia/ancho 6 GHz | 858 valores: 7 000 MHz / 20 MHz | Configuración observada estable |
| Capacidad TX 6 GHz | 858 valores, 10–40 % | No equivale a throughput ni acredita capacidad separada DL/UL |
| Tasa reportada DL 6 GHz | 858 valores, 34–137 Mbps | Tasa del enlace; no medición activa de rendimiento |
| Tasa reportada UL | 0 valores, tanto en serie local como en configuración | Variable no certificable |
| RSSI por cadena c0p/c1p en serie local | 0 valores | Ausencia estructural; no confundir con RSSI DL/UL disponible |

Las representaciones CU01/SJ01 de RF local describen el enlace; no sumarlas como 8 462 observaciones independientes. No hay duplicados temporales exactos ni por minuto dentro de cada representación; configuración 6 GHz tampoco presenta duplicados exactos.

En configuración: RSSI DL −83 a −72 dBm, UL −85 a −79; SNR DL 14–25 dB y UL 14–20; MCS DL 103–205 y UL 101–203. MCS debe conservar su codificación del fabricante, no tratarse como índice escalar ordinario. No se detectaron valores fuera de los límites básicos de RSSI/SNR. El máximo MCS DL de la serie local es 206.

La cadencia modal de configuración es 301 s (664 intervalos); el código espera 300 s DESPUÉS de cada colección, por lo que su duración añade deriva. El porcentaje usa 864 oportunidades nominales y debe distinguirse de completitud entre filas almacenadas (858/859). Última observación de la ventana: 03:57:41 para configuración y 03:59:09 para RF local. El colector seguía registrando configuración a las 04:27:47. No se acredita aquí telemetría independiente de 5,8 GHz; los resultados identifican LINK_6G_4600C y su serie asociada.

**Solución propuesta:** conservar nulos y publicar un diccionario de disponibilidad; revisar mapeo de tasa UL y capacidad direccional contra evidencia real del equipo antes de modificar el colector. Para una rejilla de cinco minutos estable, proponer planificación por reloj monotónico en una revisión separada, sin ejecutar cambios durante esta auditoría.

## D. Meteorología externa y custodia
Puntos: AP_CUNACALES=CU01; SM_SAN_JOSE=SJ01; MID_LINK=punto intermedio.

| Fuente | Continuidad desde 01/09 hasta último dato | Último dato UTC | Nulos de precipitación |
|---|---|---|---|
| NASA POWER, cada punto | 2 472/2 472 horas; sin huecos | 12/12 23:00 | 0 |
| ERA5-Land base, cada punto | 2 400/2 400 horas; sin huecos | 09/12 23:00 | CU01 4; SJ01 3; MID_LINK 2 |
| ERA5-Land QC, cada punto | 2 400/2 400 horas; sin huecos | 09/12 23:00 | CU01 7; SJ01 6; MID_LINK 4 |

Temperatura externa no presenta nulos en esas series. Se comprobaron continuidad de timestamps y disponibilidad de temperatura/precipitación; la revisión completa de cada variable externa y banderas de precipitación queda pendiente. La existencia de fila horaria no implica precipitación válida.

NASA se descargó por última vez el 14/12 a las 21:59 UTC. Su retraso observado concuerda con la latencia meteorológica oficial de 2–3 días. ERA5 llega aproximadamente a 5,4 días antes de la inspección, compatible con el orden de latencia de cinco días de ERA5-Land-T y actualizaciones sin hora fija; no se probó si ya estaba publicado el día 10. No se relanzó descarga. Distinguir estas latencias de pérdida de adquisición local.

Custodia:
- El Controlador conserva ZIP locales recientes, incluido backup_CU01_20261215_030322.zip, 381 311 768 bytes. La presencia y tamaño se comprobaron; no se repitió su validación criptográfica ni se restauró.
- En el destino directo examinado de Legion, último ZIP completo: backup_CU01_20261211_082015.zip. Contiene weather_local.db fechado el 11/12; no prueba custodia de las incorporaciones externas del 12–15. El log registra timeouts SSH los días 12 y 14. Tras la autenticación, el proceso previamente programado volvió a registrar una comprobación y se observó un archivo parcial posterior; no se inició respaldo manual.
- Drive: el conector permitió localizar la estructura, pero no acreditar los ZIP recientes. La comprobación adicional de solo lectura con rclone devolvió 403 RATE_LIMIT_EXCEEDED. Los logs de respaldo de 14 y 15/12 documentan uploaded=False/verified=False en los destinos principal y UNC. Última confirmación principal observada en el extracto: ZIP del 11/12 02:30. No se afirma que sea el último archivo existente globalmente.
- El V21 exitoso del 14/12 sigue aceptado como antecedente, pero no demuestra que la copia de campo de Legion estuviese actualizada. No confundir respaldo del repositorio con recepción reciente de observaciones.

**Solución propuesta:** cerrar primero el atasco de recepción SSH y comprobar finalización del parcial sin duplicar transferencias; reparar el acceso/cuota del cliente Drive mediante un cambio autorizado y comprobar un ZIP cerrado ya existente. No redescargar NASA/ERA5 para reparar un problema de respaldo.

La comprobación adicional de integridad de la base central mediante PRAGMA quick_check se interrumpió al alcanzar el presupuesto de 18 s. No emitió resultado «ok» y no permite afirmar ni corrupción ni integridad completa de esa base. La integridad FF64 previa permanece aceptada. Una comprobación integral central sobre una copia consistente cerrada es un pendiente real; no se prolongó el examen sobre la base activa.

## Cierre y pendientes reales
1. CU01: causa operacional localizada; causa física/interna del silencio sin resolver. Requiere ensayo de banco y posterior intervención autorizada.
2. SJ01: lluvia digitalmente admisible en capa derivada; implementación de integración pendiente de autorización si modifica producción. Temperatura/humedad insuficientes.
3. RF: cobertura de variables disponibles aceptable; tasa UL, cadenas RSSI, capacidad direccional y evidencia independiente 5,8 GHz no acreditadas.
4. Fuentes externas: continuidad horaria confirmada desde septiembre hasta el límite observado; nulos de lluvia ERA5 deben conservarse y explicarse.
5. Custodia reciente: recepción Legion y Drive incompletamente acreditada. Corregir transporte/cuota, sin V22.
6. La nueva certificación exige una ventana efectiva posterior de 72 h con al menos 95 % por variable y estación, cero duplicados injustificados, procedencia FF64 y custodia verificable. Esta ventana histórica no puede convertirse en aprobada mediante imputación.

## Evidencias locales de esta ejecución
Archivos en audit_20261215_access; los CSV con observaciones permanecen solo en Legion, fuera de GitHub. Este informe contiene únicamente agregados y documentación segura.

| Evidencia | SHA-256 |
|---|---|
| cu01_cause.txt | 855F665A08392D32562B6E552A0CAF67C9AA92578F619DDD2B3F4CCB4877E084 |
| cu01_gap_rx_interior.txt | 7FE0442C8839DD38F26F4C2D6DFA0E310B5B01E6C0F253D48A2A28C6E6B49F48 |
| sj01_counter_result.json | 591DC97EF197BB6A120E64E273C82EA43C5A18F1685E04633E7AC7579E973EBF |
| rf_external_detail.txt | 79AA042032FBF079FCF9D7B883E372A68E81DF093BB9D2FEF9BF3584F8C0B924 |
| quality_final_checks.txt | 227B4945CE7845C5E2FBC287EC82B4920D353DA57B77C461CFD76DBBD6019FAB |
| drive_backup_status.txt | B1FC05EB1426286FDC68A8210F31CAF3B570AA83C5840E60DD823323627EB509 |

Estos hashes identifican salidas diagnósticas nuevas; no constituyen una repetición de la validación FF64 o V21.

Referencias de latencia:
- NASA POWER: https://power.larc.nasa.gov/docs/faqs/data/
- ECMWF ERA5-Land: https://www.ecmwf.int/en/era5-land
