# 2026-12-07 EN tarde · B perforar · guias-precios-oficios-en

Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (sin URL de landing en la respuesta). «Hoy» = 2026-12-07 18:45 CST (≈ epoch 1796690700); cohorte = creados hace 7+ d y aún activos.

## Resultados por page_id (ACTIVE, limit 50)
| Página | page_id | País | cohorte / activos | Nota |
|---|---|---|---|---|
| By Made Simple | 1335135919689466 | US | 20/41 (exacto, <50) | guías «The Money Side of X. Explained With Drawings.» por oficio (drywall, carpentry, plumbing, painting, flooring, roofing, masonry, pool, detailing, dump truck, hot shot, interior design); ≥10 fechas de creación, ads nuevos de ~3 d; **ya tiene tarjeta 12-01** (entonces 11/41) |
| By Made Simple | idem | GB | 6/9 | copy en £ («One Quote Is £82 Short») |
| Construction Made Simple | 1471876469333115 | US | 8/8 | hermana del molde; ads de ~3 a ~21 d |
| Construction Made Simple | idem | GB | 6/6 | 14 sumados US+GB, pero ninguna país llega a 10 → no pasa la vara |
| Magistium | 201532649717913 | US+GB | 0/50 piso (356 activos, <3 d) | fábrica multi-SKU de guías (handyman pricing, markup vs margin, «contractor kit», «3 guides for new contractors», electricidad, soldadura, plomería, enfermería…); moneda MXN; sin cohorte |
| SmallBiz Toolkit | 1420050641189823 | US+GB | 0 activos | «Job Profit & Pricing Calculator» (último ad ~11-?) inactivo |
| Practical Pace | 1410120858831700 | US+GB | 0 activos | «Electrician's Quoting Toolkit» (EUR) inactivo |

## Consultas (US+GB salvo nota)
money side of explained with drawings (ruido de novelas) · pricing guide contractors pdf estimate [13, solo Magistium] · how to price your jobs markup margin bid guide [662; Trimble, VelocityBids, Good Loux = SaaS/servicios; Magistium] · estimating guide landscaping cleaning business pricing pdf [0] · estimate template contractors spreadsheet bundle ALL [0] · quoting guide for tradesmen GB ALL [377: Elec-Mate (app), Practical Pace, SmallBiz Toolkit inactivos] · same job one bid short pricing guide [84 ruido; Construction Made Simple] · flat rate pricing guide pdf $27 handyman plumber electrician [0] · "Explained With Drawings" Business Side (ruido).

## Veredicto del nodo
0 tarjetas: lo que pasa (By Made Simple US 20/41) ya tiene tarjeta; Construction Made Simple 8 US / 6 GB queda bajo la vara por país; Magistium <3 d. Nodo → superficial.

## Cobertura
9 consultas + 7 page_ids por país. Sin landing. Trampa: `search_terms` con frases entre comillas o genéricas devuelve novelas románticas (short-dramas).
