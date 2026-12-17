# Caza automática — ES · A huella · — — 2026-12-17 (jueves, mañana)

Países: MX, CO, AR, PE, CL, BO, EC, GT, ES (ACTIVE). Corte de cohorte: ad creado ≤ 2026-12-10 12:45 UTC (epoch 1796906700). Longevidad y zombis por API (NUBE.md §4); la API solo trae título del link, fechas, moneda y snapshot (sin cuerpo, precio, formato ni país). Método: 18 huellas por subagentes de lectura + segunda llamada por page_id a ~24 anunciantes.

## Shortlist

### 1. Apex Latino — guías/manuales PDF «a S/8» (PE) — nodo nuevo `guias-pdf-s8-habilidades-pe`
- page_id 764341140091396 · Ads Library: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=PE&view_all_page_id=764341140091396
- Cohorte 7+: **≥15 / ≥65 activos (piso; est. 110)**. La llamada por page_id devolvió 50 (los más nuevos, 0 en cohorte); los 15 ads viejos salen de las búsquedas por keyword (21,9 d a ~8 d). 12 fechas de creación (11-25 a 12-17), más nuevo ~0 d → operador vivo.
- Hooks (un título por producto): «Habla más lento. Impacta más. (Guía digital a S/8)», «Manual PDF: Gestión del Tiempo (Hoy S/8)», «Domina tus finanzas paso a paso — Solo S/8», «Manual Definitivo: Pensar como Abogado S/8», «Devora libros sin esfuerzo • Guía PDF a S/8». Moneda PEN. Página de marca sin persona.

### 2. TodoAprende - Guías y Manuales prácticos (MX) — nodo nuevo `guias-manuales-tecnicos-multi-es`
- page_id 1393907173802691 · Ads Library: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1393907173802691
- Cohorte 7+: **≥51 / ≥57 activos (piso; est. 209)**: 44 de los 50 devueltos + 7 viejos de keywords. 5 fechas de creación (11-21, 11-25, 12-03, 12-09, 12-16), más viejo 26 d, más nuevo 0,8 d. MXN.
- Hooks: «Tableros eléctricos desde cero: guía práctica», «Motores eléctricos y variadores de frecuencia», «Subestaciones eléctricas: manual visual», «Ecografía ginecológica y Doppler: guía práctica», «Geología de mina: manual práctico», «Mantenimiento de transformadores: manual práctico». Muchos ads con título vacío. Precio y formato no legibles.

## Medidos sin tarjeta / señales
- PlantillasPremium 706886615847222: 23/44 (9 fechas, 32 d; «+750 moldes navideños + 8 bonos», «+500.000 diseños para imprimir», «Planos + moldes + videos»); pasa la vara pero el mecanismo es fabricar objeto físico (moldes/corte) y el tope de 2 tarjetas ya está cubierto → señal. Hermana Plantillas Premium 1434763969725651 10/39 (+700.000 archivos corte láser/STL).
- Kit Dinámicas Grupales Pro 1506112812574907: 10/10 exacto, 3 fechas, «Kit del Líder Juvenil +200 dinámicas», «primero recibes y luego pagas»; roza religión (líder juvenil) y es pago contra entrega → fuera.
- Prácticas Creativas 924502717405986: 22/48 «Fanzine Starter Kit» (ARS), kit probablemente físico → fuera. art3d 803871389466322 27/27 títulos vacíos, 1 sola fecha (lote único), oferta ilegible → fuera. Todo Notes 112236113884583 12/12 una sola fecha (lote 8-nov) y oferta mixta → no pasa zombi. Art & Colors 1031958186676508 11/11 «RECÍBELO GRATIS HOY» oferta ilegible, 5 fechas; sin oferta legible no pasa el gate.
- ISA 354089922027154 7/7 (plantillas editables de empaques), Que hay para Imprimir 1421337314387119 4/10, Editorial Bialu 1423035284232503 2/30 (S/ 10), Acceso Digital 356573414212473 6/22, Emalia Mail 7/9 (software): bajo la vara.
- Olas <7 d (re-medir ~12-24): Ratio Studio 1227357643798350 (est. 731, guías de derecho), Aprende Fácil 1242519118946920 (est. 80, multi-nicho con bandera de país), Aula Lista 1282714008262202, ElevatePro Digital 1331919563342297, Lucía Recursos 1383969768135305, Carpeta de BPM Lista 1545943995259323 (9 ads, 5-7 d), Creativa Store 1139007105961692.

## Veredicto provisorio
- Apex Latino → ENTRAR/observar; fuente ES (PE) → destino US/GB (soft-skills & productivity PDF guides at a low price), DE/FR/IT/PT en lengua local.
- TodoAprende → ENTRAR/observar; fuente ES (MX) → destino DE/IT/FR/PT (guías prácticas de electricidad industrial, mantenimiento) y US/GB (practical field guides).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| acceso inmediato PDF / te lo envío por WhatsApp / pack de plantillas / ebook paso a paso / kit imprimible / guía completa PDF | 9 ES | muestras de 50, casi todo <48 h | — | ruido ecommerce/clínicas; PlantillasPremium, ElevatePro, Smart Files |
| hotmart / método paso a paso / mini curso grabado / plantilla Canva editable / resumen PDF examen / formatos editables Word | 9 ES | ídem | — | Art & Colors, Todo Notes, ISA, Que hay para Imprimir, art3d, Prácticas Creativas; hotmart y método paso a paso: 0 cohorte |
| cuaderno de ejercicios PDF (478) / fichas de trabajo imprimibles (26) / calculadora Excel lista (99) / guía de bolsillo PDF (304) / manual práctico descargable (63) / agenda digital PDF (326) | 9 ES | ídem | — | Apex Latino, TodoAprende, Kit Dinámicas, Bialu, Ratio Studio, Aprende Fácil |
+ ~24 consultas por page_id × 9 países. No se corrió ALL (ningún cero que descartar).
Trampas nuevas: las keywords genéricas devuelven los 50 más nuevos (<48 h) y ocultan la cohorte vieja: medir siempre con page_ids y cortar con search_terms de títulos viejos; la API no trae cuerpo ni precio.

## Lo que no se pudo verificar
Landing, formato (PDF vs app), precio real y entrega de ambas ofertas; país de entrega (solo moneda); snapshots 403 desde la nube.
