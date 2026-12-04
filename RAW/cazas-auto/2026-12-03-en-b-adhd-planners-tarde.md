# Caza automática — EN · B perforar · adhd-planners — 2026-12-03 (tarde)

Nodo: `adhd-planners` (superficial, último toque 2026-11-25). Todos los `virgen` EN estaban tocados <7 d. Sin navegador: evidencia por API (`ads_library_search`), US+GB. «Hoy» = epoch 1796345113; corte de 7 d = 1795740313.

## Shortlist

### Budget by Steph — page_id 186045074586148 — US (GB 1 ad viejo)
- Oferta: planner/tracker de presupuesto digital «sin fórmulas» con variante ADHD («ADHD Budget Planner», «Budget Planner For ADHD Minds», «5 Budget Trackers», «Budget, No Formulas», «Nine Bucks», Black Friday 80 %, «Christmas Budget», «Your 2027 Budget»). Formato exacto (Google Sheets/Excel/PDF) y precio no visibles por API (el título «One Water. One Snack. Nine Bucks.» sugiere ≈$9).
- Cohorte 7+ por API (consulta `budget planner`, page_ids, US+GB, ACTIVE): **≥18 / 79 activos** (79 coinciden con la keyword; la página tiene ~96 activos en total). Piso: la API devolvió 50 ordenados por fecha de creación desc., y 18 de esos 50 ya tienen ≥7 d (17 creados ~2026-11-24, ≈9,1 d; 1 creado ~2026-11-17, ≈16 d); los ~29 restantes son más viejos o no entran en el tope.
- Fechas de creación distintas: ≥5 tandas (11-17, 11-24, 11-27, 12-01 ×2) → pasa el filtro de zombis (≥3 fechas, ≥1 ad en los últimos 30 d). Ads nuevos hace ~1,6 d → operador vivo.
- GB: 1 ad de ~163 d (`One place for budgeting`, 1782667812): sin presencia real en GB; solo US.
- 11-25: la bandeja la registraba con 1-2 ads <2 d (señal). Hoy 79 en la keyword → escaló de 1-2 a ≥18 con 7+ d en 8 días.
- Persona: nombre de página «Budget by <nombre de pila>», copy de varios ads en primera persona («I Quit 9 Budgets Before This», «She Asked For The Link», «The Outlet That Cost Me $340») → **posible marca personal / UGC de fundadora; no se ve cara en los títulos**: verificar en la PC.
- Embudo: la API no trae URL → no verificado (no hay landing que abrir con WebFetch).
- Ads más duplicados / de referencia: 1750887489718698 (ADHD Digital Budget Planner), 2407007320139568 (Budget Planner For ADHD Minds), 1731888245171193 (Black Friday 80 %).
- Score 2/4 (cohorte ✔, longevidad ~16 d máx. ✔; embudo y persona sin verificar).

## Veredicto provisorio
ENTRAR → US (ya es US), llevar el molde «budget planner sin fórmulas + variante ADHD» a GB (mercado vacío) y a DE/FR/IT/PT (Haushaltsbuch Vorlage, tableur budget, budget Excel, bilancio famigliare) como destino; condicionado a verificar en la PC que no es marca personal.

## Señales
- The EaseUp Planners 1194131877121706 US: 36 activos con 7+ d pero **todos creados en un solo lote** (≈23 d, 1 fecha) → no pasa el filtro de zombis (≥3 fechas); «Never Going Back To Paper», «70 % Off», planner digital. No tarjeta.
- Definitein 2B 1101927103005915 US: 618 activos / 3.682 inactivos (fábrica de churn, títulos vacíos), top-50 todo <3 d; solo 6 ads ADHD de 40-65 d; oferta ilegible → no tarjeta.
- Atril Estudio 1282575998279080 US: 435 activos, todos <2 d («4.9/5 Stars/Estrellas», ola; ya visto en 11-27 EU) → cohorte 0.
- Hustle Ledger 1323924464148358: 9 ads, «ADHD Planner Kit $9.45», creados ~11-24/11-27 (2-9 d); cohorte ≈ 4-5. Chica.
- Lighter Mind 1473003365895887 («skip 9 days», planner con skip): 0 activos en US+GB (la keyword los trajo con ALL).
- Efficient Coach (certificaciones de coach, servicio) y Upbility Publications (niños, roza neurokids): ignorados.
- vireondigital.shop 1316218084918190: 1-2 ads, cohorte 0. Ingrid Walter 1142180405643312 «Budget planner for ADHD people»: 1 ad <1 d.

## Cobertura
| Keyword / consulta | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| ADHD workbook pdf | US+GB | 12 | – | Upbility (niños), Harkla, ruido |
| ADHD digital planner | US+GB | 47 | – | Definitein 2B, Budget by Steph, EaseUp, Eventually Shop, Less Listing More Living |
| executive function worksheets | US+GB | 47 | – | Efficient Coach (certificación), Upbility, ruido |
| ADHD adults printable | US+GB | 9 | – | Workaround, Healing Pathways (bundle, <6 d) |
| ADHD budget | US+GB | 41 | – | Budget by Steph, Ingrid Walter, Rule Money |
| ADHD planner pdf | US+GB | – | 288 | Lighter Mind, PlanLess Prints, Hustle Ledger, AMVEX-DIGITALe, vireondigital, Atril Estudio |
| page_ids ×1-5 | US+GB | Definitein 2B, EaseUp, Budget by Steph (×3 consultas), Hustle Ledger+vireon, Lighter Mind, Atril Estudio | INACTIVE Definitein | conteos de arriba |

Trampas nuevas: `ADHD workbook pdf` EN devuelve solo 12 resultados (niños/neurokids); `executive function worksheets` → certificaciones de coach; `ADHD planner pdf` con `ALL` trae 288 con ruido de planners en INR/TRY/EUR — leer la moneda; `ADHD budget` es la que encuentra Budget by Steph.
Nodos nuevos propuestos: `budget-planner-adhd-en` (hijo de adhd-planners) con Budget by Steph.

## Lo que no se pudo verificar
Landing, precio, formato (Sheets/Excel/PDF) y si «Steph» es marca personal con cara; snapshots 403 desde la nube.
