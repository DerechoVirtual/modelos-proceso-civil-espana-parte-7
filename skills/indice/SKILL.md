---
name: indice
description: "Índice de los 50 formularios (parte 7 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 7 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana-parte-7:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 7 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana` (Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)); `modelos-proceso-civil-espana-parte-2` (Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)); `modelos-proceso-civil-espana-parte-3` (Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-4` (Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-6` (Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Escritos de trámite (25)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 1119 | Encabezamiento del primer escrito del actor, con procurador de persona física | 2013 | `encabezamiento-primer-escrito-actor-procurador-persona-1119` |
| 1120 | Encabezamiento del procurador de persona física que representa a una persona con discapacidad | 2013 | `encabezamiento-procurador-persona-fisica-representa-1120` |
| 1121 | Subsanación de deficiencias en la solicitud de justicia gratuita | 2013 | `subsanacion-deficiencias-solicitud-justicia-gratuita-1121` |
| 1122 | Encabezamiento de contestación con representación apud acta | 2013 | `encabezamiento-contestacion-representacion-apud-acta-1122` |
| 1125 | Recusar al LAJ: modelo general | 2013 | `recusar-laj-modelo-general-1125` |
| 1129 | Falta de jurisdicción: declinatoria | 2013 | `falta-jurisdiccion-declinatoria-1129` |
| 1131 | Otrosí: designación de despacho de letrado para notificaciones | 2013 | `otrosi-designacion-despacho-letrado-notificaciones-1131` |
| 1134 | Comparecer el demandado declarado rebelde | 2013 | `comparecer-demandado-declarado-rebelde-1134` |
| 1135 | Encabezamiento del procurador de una entidad sin personalidad jurídica | 2013 | `encabezamiento-procurador-entidad-sin-personalidad-1135` |
| 1137 | Encabezamiento del procurador de una persona jurídica | 2013 | `encabezamiento-procurador-persona-juridica-1137` |
| 1138 | Encabezamiento del procurador de quienes representan al concebido y no nacido | 2013 | `encabezamiento-procurador-quienes-representan-concebido-1138` |
| 1139 | Encabezamiento del procurador de entidad sin personalidad por falta de requisitos constitutivos | 2013 | `encabezamiento-procurador-entidad-sin-personalidad-falta-1139` |
| 1140 | Encabezamiento de demanda apud acta con varios tribunales de instancia en la localidad | 2013 | `encabezamiento-demanda-apud-acta-varios-tribunales-1140` |
| 1141 | Encabezamiento de demanda con varios domicilios del demandado | 2013 | `encabezamiento-demanda-varios-domicilios-demandado-1141` |
| 1196 | Falta de competencia territorial del Tribunal: planteamiento | 2014 | `falta-competencia-territorial-tribunal-planteamiento-1196` |
| 1241 | Presentar el acto de comunicación ya diligenciado | 2013 | `presentar-acto-comunicacion-ya-diligenciado-1241` |
| 1331 | Personación del demandado sin postulación preceptiva | 2013 | `personacion-demandado-sin-postulacion-preceptiva-1331` |
| 1353 | Comparecer ante la Audiencia Provincial | 2013 | `comparecer-ante-audiencia-provincial-1353` |
| 1356 | El demandado se persona (escrito básico) | 2013 | `demandado-persona-escrito-basico-1356` |
| 1362 | Requerimiento a la Administración para incluir el edificio en un plan de rehabilitación | 2013 | `requerimiento-administracion-incluir-edificio-plan-1362` |
| 1386 | Comunero pide incluir en el orden del día obras de accesibilidad | 2013 | `comunero-pide-incluir-orden-dia-obras-accesibilidad-1386` |
| 1389 | Comunero pide incluir un punto en el orden del día | 2013 | `comunero-pide-incluir-punto-orden-dia-1389` |
| 1425 | Comunicación de la comunidad a la Administración | 2013 | `comunicacion-comunidad-administracion-1425` |
| 1477 | Impugnación de la inadmisión de una prueba en el arbitraje | 2014 | `impugnacion-inadmision-prueba-arbitraje-1477` |
| 1492 | Conclusiones de una parte en el procedimiento arbitral | 2014 | `conclusiones-parte-procedimiento-arbitral-1492` |

## Actos y resoluciones de la Administración o del órgano judicial (18)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 68 | Autorización al inquilino para hacer obras en la vivienda alquilada | 2023 | `autorizacion-inquilino-hacer-obras-vivienda-alquilada-68` |
| 211 | Acta de inventario | 2020 | `acta-inventario-211` |
| 311 | Diligencia de ordenación que suspende un señalamiento civil por el estado de alarma COVID-19 | 2020 | `diligencia-ordenacion-suspende-senalamiento-civil-estado-311` |
| 822 | Certificación de obras y aportaciones individuales en obras comunes | 2015 | `certificacion-obras-aportaciones-individuales-obras-822` |
| 987 | Acuerdo alcanzado en la audiencia previa | 2013 | `acuerdo-alcanzado-audiencia-previa-987` |
| 1004 | Anuncio de dictamen pericial posterior a la demanda o contestación | 2013 | `anuncio-dictamen-pericial-posterior-demanda-contestacion-1004` |
| 1197 | Notificación al Tribunal del cambio de domicilio de la empresa demandada | 2014 | `notificacion-tribunal-cambio-domicilio-empresa-demandada-1197` |
| 1230 | Certificado de que el vicepresidente actúa por la comunidad en acciones judiciales | 2013 | `certificado-vicepresidente-actua-comunidad-acciones-1230` |
| 1301 | Aviso de cambio de cerradura | 2013 | `aviso-cambio-cerradura-1301` |
| 1372 | Certificado de que el presidente obliga a la comunidad | 2013 | `certificado-presidente-obliga-comunidad-1372` |
| 1374 | Certificado de que el presidente actúa por la comunidad en acciones judiciales | 2013 | `certificado-presidente-actua-comunidad-acciones-1374` |
| 1381 | Notificación al comunero por tablón de anuncios | 2013 | `notificacion-comunero-tablon-anuncios-1381` |
| 1383 | Notificar la corrección de errores del acta | 2013 | `notificar-correccion-errores-acta-1383` |
| 1385 | Acta de alteración de la estructura del edificio | 2013 | `acta-alteracion-estructura-edificio-1385` |
| 1395 | Requerimiento del presidente para derribar construcción en zona común | 2013 | `requerimiento-presidente-derribar-construccion-zona-1395` |
| 1427 | Traslado de sanción administrativa al propietario | 2013 | `traslado-sancion-administrativa-propietario-1427` |
| 1428 | Autorización para usar instalación común de aprovechamiento privativo | 2013 | `autorizacion-usar-instalacion-comun-aprovechamiento-1428` |
| 1435 | Aviso de la comunidad: fin del plazo contractual y no prórroga | 2013 | `aviso-comunidad-fin-plazo-contractual-no-prorroga-1435` |

## Contratos, escrituras y documentos (7)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 102 | Estatutos de sociedad limitada unipersonal de administración de fincas | 2022 | `estatutos-sociedad-limitada-unipersonal-administracion-102` |
| 177 | Estatutos de la comunidad de plazas de garaje | 2021 | `estatutos-comunidad-plazas-garaje-177` |
| 209 | Certificado de destrucción de documentación | 2020 | `certificado-destruccion-documentacion-209` |
| 216 | Comunicación a los trabajadores de la instalación del control horario | 2020 | `comunicacion-trabajadores-instalacion-control-horario-216` |
| 547 | Escritura de constitución de compañía familiar gallega | 2016 | `escritura-constitucion-compania-familiar-gallega-547` |
| 615 | Modelo normalizado de contestación a la demanda verbal | 2016 | `modelo-normalizado-contestacion-demanda-verbal-615` |
| 717 | Minuta de proposición de prueba en la audiencia previa del juicio ordinario | 2015 | `minuta-proposicion-prueba-audiencia-previa-juicio-717` |
