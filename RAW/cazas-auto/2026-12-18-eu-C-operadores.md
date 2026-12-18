# EU 2026-12-18 · C operadores (vie, mañana)

Tabla «Operadores a seguir» y agenda de re-caza vacías → re-medición por `page_ids` + `countries` de las señales EU con fecha vencida (ACTIVE; ALL ante ceros). Fecha de corte de cohorte: ads con `ad_delivery_start_time` ≤ 2026-12-11 12:30 UTC. Longevidad por API; snapshot y embudo no verificados desde la nube.

| Página | País | Resultado hoy | Veredicto |
|---|---|---|---|
| Psy.creativetherapy 1419550437915304 | FR | 13 activos, cohorte **10/13** (9 del lote 11-26, 1 de 12-11) | **tarjeta** (vara por el mínimo) |
| Psi Terapia Creativa It 1435074049690324 | IT | 12 activos, cohorte 4/12 | señal |
| Klarbedacht 1441807579016268 | DE | 25 activos, cohorte 9/25 (16 ads nuevos del 12-16) | a 1 de la vara; re-medir 12-23 |
| Grafetta 1519501427902439 | PT / FR | PT 9/33; FR 5/10 | re-medir 12-22 (lotes 12-14/15 entran) |
| Digital Guides 1364466800085331 | PT | ≥22/50 piso (est. 86) | ya tarjeta 12-09 |
| Guide Digitali 1426641303864879 | IT | 5/23 | re-medir 12-20/21 |
| MedicinaPractica 1379914801873289 | FR/DE/IT/PT | ACTIVE 0 (ALL 59, 19 con 7+ d) | apagada |
| Dean Huxley 1455217380999871 | PT | ACTIVE 0 | cementerio |
| Lucas Ferreyra 1483490744846599 | FR/DE | 10 ads, todos <3 d | re-medir 12-23 |
| La Cartella di Famiglia 1457693240759237 | IT | 7 ads <1 d | re-medir 12-24 |
| Sophia Patterns 107597895153082 | DE | 5 ads de 11-27 | cohorte <10 |
| Furgo Libre 1405313469331346 | IT/FR | 2 activos | fuera |

## Cobertura
12 consultas por page_id/país + 2 por nombre. No se corrieron keywords nuevas (modo C). Nota técnica: `ACTIVE` por page_id devolvió 0 para MedicinaPractica y Dean Huxley aunque con ALL hay ads; es apagado real, no fallo del conector. Pendientes de re-medir por no tener page_id registrado: Pflege Ausbildung DE, Edulabs PT, Elevify IT/FR.
