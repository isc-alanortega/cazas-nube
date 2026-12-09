# Caza automática — ES · C operadores · señales ES — 2026-12-09

Mié mañana. Tabla «Operadores a seguir» y agenda de re-caza vacías → se re-miden por `page_id` las señales ES vencidas (default del método, como el 12-05). `countries` = MX, CO, AR, PE, CL, BO, EC, GT, ES, `ACTIVE`, `limit 50`. Hoy = 2026-12-09 12:45 UTC; corte de cohorte = creados antes de 12-02 12:45 UTC (7 d).

## Shortlist
**C-Ingeniería PE (837918803252851) — pasa la vara: cohorte 15 / 48 activos** (exacto, 48 < 50 tope).
- Creados con 7+ d: 15 (6 fechas de creación distintas: 11-24, 11-28, 11-29, 11-30, 12-02… ver ids abajo), más viejo ~12,3 d (creación) / ~11,7 d (entrega), más nuevo ~1,5 d → operador vivo, no zombi (≥3 fechas, ≥1 ad <30 d).
- Ids de la cohorte: 1436170106249643, 1170970162177540, 1468792308755348, 2210930013640980 (12-02); 29163292576631769, 2241239390123944, 1194735219562538, 1161713009664417 (11-30); 1707392154740214, 1504495518200031, 4760723520826766, 1169103162485620 (11-29); 1147652918160498 (11-28); 4097539183882366 (11-26); 1161492059705827 (11-25).
- Oferta legible en los títulos: «Todo el RNE Ilustrado (66 Manuales · 4,298 págs) · S/ 49», «Colección Completa CNE Ilustrado 3D · S/ 49», «Pack 2/3 …· S/ 29» (puesta a tierra, subestaciones, SUNARP, pavimentos AASHTO-93, zapatas), «Diseño Geométrico Vial DG-2018 en 3D · Solo S/ 15», «16 Manuales 3D + 6 Excel (157 fórm.) · S/ 49», «Evaluación del Concreto Endurecido · S/ 60». Todo PDF/Excel, ticket S/ 15-60 (≈ USD 4-16). 2 ads «Curso en vivo + Manual Ilustrado» = lado excluido, ignorado.
- Ola nueva de 12-07/08: ~37 ads <2 d (Ley 32069, SEACE, ITSE, E.030-2026) → catálogo creciendo rápido.
- Marca personal: no (página «C-Ingeniería», sin persona). Landing: la API no trae URL ni cuerpo → no verificada.
- Antecedente: 12-04 3/31; 12-01 0/32 (los ads se regeneran por lotes; ahora la cohorte se sostuvo en 15 por ads de 11-25 a 12-02).

## Señales (sin tarjeta)
- **Ingles en Mapas AR (1470574242805325):** con `countries: AR` solo → ≥11 / 60 activos (visibles 50; 11 con 7+ d: 6 del 12-01, 3 del 11-21, 2 del 11-18). Con los 9 países → 8 / 63 visibles (el tope de 50 corta los viejos). Todos los títulos son «Inglés en Mapas»: oferta, precio y formato no legibles por API → no pasa el gate; ~14 ads del 12-02 cruzan 7 d hoy/mañana → re-medir ~12-11 con `search_terms` y ver si hay precio.
- **Tarjetas de Enfermería (1548448715008032):** 3 / 48 (creados 12-01); suben 1 el 12-10, 3 el 12-11, 10 el 12-12 → re-medir ~12-12.
- **Comex desde Cero (1460911623762580):** 3 / 40 (11-30); 5 cruzan el 12-10, 5 el 12-11, ~13 el 12-12 → re-medir ~12-12. «Manual de Comercio Exterior + 4 bonus», voseo AR + Lima, moneda USD.
- **Valentina Ríos (1245937505280284):** 5 / 47 («+3000 ya lo descargaron», un solo título; ads reactivados 12-04); ~12 cruzan 12-10/11 → re-medir ~12-11.
- **Mapas de la Carrera (1472738682589061):** 3 / 37 (estadística, Ley 675, PIAR, psicología +700 mapas; moneda BRL); 2 cruzan hoy → re-medir ~12-12.
- **Lucella (1478635865333164):** 10 / 13 por creación, pero 2 fechas de creación solamente (12-01/12-02) y un solo título «Guía Visual de Electricidad en Casa» → falla el filtro de zombis por API (≥3 fechas); señal.
- **Manual Pro (1395547270312509):** 0 / 15 («Enviar Mensaje», embudo WhatsApp, ads de 1,5-5,6 d) → re-medir ~12-12.

## Veredicto provisorio
C-Ingeniería: ENTRAR → destino sugerido IT/PT/FR/DE (manual ilustrado 3D de la normativa local de edificación + Excel). Nunca DESCARTAR.

## Cobertura
| Page_id | País | ACTIVE | Qué trajo |
|---|---|---|---|
| 1478635865333164, 1395547270312509, 1548448715008032, 1460911623762580, 1472738682589061, 1470574242805325 (+AR solo), 837918803252851, 1245937505280284 | 9 países ES | sí | ver arriba |
No se corrieron keywords nuevas (modo C = seguimiento). Martín Ferreyra/Clara Salud y Aula Virtual 360 no se re-midieron hoy (sin tiempo útil; quedan para la tarde/viernes).

## Trampas nuevas
- Con >50 ads el tope corta los más viejos: medir también con `countries` de un solo país (AR dio 60 est. y +3 viejos que los 9 países no mostraban).
- Moneda ARS/BRL en Ads Library no dice el país del operador.

## Lo que no se pudo verificar
Landing y precio de C-Ingeniería y de Ingles en Mapas (la API no trae URL ni cuerpo del copy); snapshots 403 desde la nube.
