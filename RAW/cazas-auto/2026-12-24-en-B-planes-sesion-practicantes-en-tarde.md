# EN · B perforar (tarde) · planes-sesion-practicantes-en · 2026-12-24 (America/Mexico_City)

Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (los anuncios no traen URL de landing). Longevidad por API.
Corte de cohorte: creados hace 7+ días = `ad_creation_time` ≤ 2026-12-18 00:36 UTC.

## Resultado: 0 tarjetas (nadie nuevo pasa la vara)

| Página | page_id | Medido | Cohorte 7+ / activos | Nota |
|---|---|---|---|---|
| The Ascent Club (ya tiene tarjeta 12-17 tarde) | 102421131594782 | US ACTIVE limit 50 | **50 / 50 piso** (est. 319 activos; creados 12-11 → 12-17, ≥5 fechas) | re-medición: pasó de ≥12 a 50/50 piso. Packs «N sesiones/prácticas/visitas listas» por oficio (hockey, saltos, sprints, lucha femenil, hipnosis, NLP, hundekurse DE, doulas, lactancia, dental). Incluye coaching de divorcio/citas (relaciones: ignorar) y doulas fin de vida |
| MegaPack Ready (NUEVA) | 1284608181405576 | US 25 activos · GB 25 activos · combinado 37 | **combinado ≥12 / 37**; US 9 / 25, GB 6 / 25 | «Your next class/session is planned»: planes de clase/sesión por oficio (netball, esports, ESL, tech, control circuits, teens). Más viejo 12-04 (~20 d), más nuevo 12-24 → operador vivo, ≥8 fechas. Ningún país llega solo a 10 → señal a 1 de la vara, no tarjeta. Sin persona. Título «Is your teen anxious?» (salud mental adolescentes): ignorar ese SKU |
| Laura Brophy PhD | 1505571852634034 | US ACTIVE 50 | 0 / 50 | lotes 12-20, 12-21, 12-23 (<5 d): Archery 48, Tackle Football 30, Needlepoint 6, Culinary 60, Kinship caregiver (curriculum «Lesson Plans \| Full Year \| N Lessons») |
| Charles Whitmore | 1367971366405651 | US ACTIVE 50 | 0 / 50 | lotes 12-21 → 12-24; ya con tarjetas previas; incluye ad en chino/español del mismo SKU Archery |
| Rebecca Collins | 1448827048309048 | US ACTIVE 50 | 0 / 50 | lotes 12-20/12-21/12-22 (Band, Watercolor, Miniature Painting, Quilt); mezcla órgano de iglesia (religión: ignorar) |
| Elizabeth Bilbao / Matthew Robinson | 1481260275075784 / 744302662107312 | US+GB ACTIVE | 0 / 50 cada una | lotes 12-21 → 12-23 (Electrical Trades 80 lessons, Vet team training, Transit safety meetings, ARFF drills, Puppy class); también grupos de apoyo (DV, duelo: ignorar) |
| Francis Rutherford | 107980470978131 | search `lesson plans coaches` | 0 / 5 | Kids Ninja Class Lesson Plans, lote 12-22 |
| Ready Systems / Kit Online / Massage Atlas / SkillForge | 1057171747473190 / 694829257056991 / 1466040673251709 / 1246152188577813 | US ACTIVE | 0 | red «ATLAS™», lotes 12-21 → 12-23 (<5 d) |
| ReadyKit Guides | 1525541210636588 | search | 1 ad | «48 ready-made kickboxing classes» (1 ad, 12-17) |

## Cobertura
Perfil del nodo: 3 búsquedas keyword US+GB ACTIVE (`session plans pdf`, `practice plans bundle`, `lesson plans coaches`), 1 con ALL (`session plans therapists`), 12 consultas por page_id (US y GB por separado en MegaPack). Subnichos del eje mirados: sesiones de coaching/hipnosis/NLP, prácticas deportivas (hockey, saltos, sprints, netball, lucha, arquería, football), planes de clase por oficio (eléctrico, culinario, ESL, perros), reuniones de seguridad. Nodo queda `superficial`: faltan keywords nativas DE/FR/IT/PT para destino y la verificación de landing/precio en la PC.

## Hallazgo estructural
Una **red de fábricas «curriculum/plan de lecciones por nicho para instructores»** (≥9 páginas con nombre de persona genérico o marca neutra, títulos `X Lesson Plans | Full Year | N Lessons`, mismos lotes de ~10 ads por SKU) crece con lotes nuevos cada 1-2 días; casi todo <7 d. Re-medir ~12-29 → 01-02 por page_id: Laura Brophy, Charles Whitmore, Rebecca Collins, Elizabeth Bilbao, Matthew Robinson, MegaPack Ready (US y GB por separado), Francis Rutherford.
Ignorados por nicho excluido: OCIA (religión), grupos de apoyo/duelo/violencia doméstica, coaching de divorcio/citas (relaciones), órgano de iglesia.
