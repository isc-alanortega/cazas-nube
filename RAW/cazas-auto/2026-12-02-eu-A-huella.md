# Caza automática — EU · A huella — 2026-12-02 (mañana)

Evidencia: API (`ads_library_search`, ACTIVE, limit 50); snapshot y embudo no verificados desde la nube (la API no trae copy ni URL de landing). Cohorte = ads con `ad_creation_time` ≤ 2026-11-25 12:36 UTC (7+ d) sobre el top-50 devuelto (piso cuando devuelve 50). Hoy = epoch 1796214960; corte 7 d = 1795610160.

## Huellas corridas (nativas, ACTIVE)
| Huella | País | Resultado |
|---|---|---|
| `Arbeitsmappe PDF` | DE | 0 resultados |
| `modèles imprimables` | FR | 7 (One Click Templates: motifs Sashiko, ads <3 d) |
| `modelli stampabili` | IT | 103; **Laboratori Pronti** asoma (20+ ads de 7-35 d) |
| `modelos editáveis` | PT | 60; **Kit de Documentos do Consultório** asoma |
| `Vorlagen Paket` | DE | 70: Baustellen-Paket (17 ads, todos <7 d), coaches/médicos con cara (no) |
| `kit complet fiches` | FR | 221: red conocida (Amélie Boissieu, Priscila Vermont, Bianca), Claire Vasseur «110 outils cliniques» |
| `kit già pronto` | IT | 629: churn de hoy; asoma **Kit di Documenti Psicologici** |

## Shortlist (2 tarjetas)
| Página · país | page_id | Cohorte/activos | Lectura |
|---|---|---|---|
| Laboratori Pronti IT | 1382771494909214 | **32/50 piso** (est 158) | kit de dinámicas de grupo para facilitadores/docentes/equipos («150+ dinamiche», 4 temas); 4 fechas de inicio de lote desde 10-28 hasta hoy; ads de hasta ~35 d (primer lote 10-28); DE/FR/PT = 0 |
| Kit de Documentos do Consultório PT | 1331767043363980 | **25/32** (est 32) | 294 modelos editáveis para psicólogos (cédula, consentimento, faltas); lotes del 11-08, 11-12, 11-24 y 7 ads del 12-01 |

Moldes hermanos (señal, no tarjeta): Kit di Documenti Psicologici IT (1316795101520270) 2/14 («Oltre 270 documenti per psicologi», lote nuevo 11-26); Elmbridge Editions PT (109366474804212) «+120 documentos para psicólogos» (1 ad <1 d). Mismo molde en EN (notas-clinicas-plantillas-en).

## Descartados / no medidos
- Baustellen-Paket DE 1528931866959482: 0/17 (más viejo 11-26 ≈6 d; «Baustellen-Paket 2027», USD): re-medir ~12-04.
- Punto Digital IT 222625143077846: 7 ads, 2/7 cohorte (manualidades navidad/mesa): no.
- Kit Psicologia delle Dipendenze IT 1503381852857845 (1 ad hoy), Claire Vasseur FR (1 ad), Edu Global IT («+700 risorse di fisica», 1 ad), Evolui mais FR (coach), Pasta do Consultor PT (3 ads 11-24 ≈8 d, sin medir).
- Excluidos del radar por nicho: iglesias/religión (designerdamissao), recetas (Formula DG, Klovana).

## Cobertura
7 huellas nativas × DE/FR/IT/PT + 6 conteos por page_id × país. La API no falló. Landing/precio no verificados: verificar en la PC.
