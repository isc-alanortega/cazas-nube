# Caza automática — EU · B perforar · concursos-docentes-mapas-it — 2026-12-16 (tarde)

Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (la API no devuelve URL de landing). «Ahora» = epoch ≈1797468000; corte cohorte 7 d = 1796863200.

## Shortlist
**Tarjeta 1 — Martina Rossi IT** page_id 782531528270117
- 66 activos IT (estimado API; 50 devueltos, todos con 7+ d → cohorte ≥50/66 como piso).
- Lotes por fecha de creación: 4 ads «200 Mappe Concettuali di Infermieristica» (creados 1794626 ≈ 41 d), 16 «SCARICA ORA» (≈19 d, oferta no legible), 34 «🚨 Ultima occasione 🚨» (≈15 d, un solo minuto de creación; start 12-01→12-10). 3 fechas distintas y ≥1 ad creado en los últimos 30 d → pasa el filtro zombi por API.
- Oferta legible: `search_terms: mappe` con page_id devuelve 38 ads (34 «Ultima occasione» + 4 infermieristica) → 38/38 ≥7 d con la palabra «mappe»; `infermieri` devuelve solo 1 ad. Precio no visible (moneda USD). Formato PDF no confirmado.
- Marca personal: nombre de página de persona, sin cara visible en los títulos (no se pudo ver el creativo). Reseñas 4,9 vistas el 11-30 (RAW 2026-11-30-eu-B-fichas-dibujadas-it-tarde). Nunca antes tarjeta (citada como «sin medir por el tope» el 11-28).

## Veredicto provisorio
Observar / SUBNICHO: mapas conceptuales de enfermería IT → llevar a DE (Pflege Lernkarten), FR (IFSI), PT (enfermagem). Nunca DESCARTAR.

## Señales (sin tarjeta)
- Mappe per Concorsi IT 729140170291003 (ya con tarjeta 12-14): 47 activos; 10 de 7+ d (Quiz ASMEL 4, Magistrato tributario 3, Corso-concorso SNA 3) y ola de ≈37 ads <3 d (docenti 153 mappe, dirigenti scolastici 149, vice ispettori 142, infermieri 156); BRL.
- Concorsi in Mappe IT 1474750579036389 (ya tarjeta 12-09): `page_ids`+ACTIVE devuelve 0 (trampa conocida); con ALL los 50 más nuevos son todos <7 d (creados 12-10→12-14, ángulos «Piaget o Vygotskij?», «Sai la teoria, ma al quiz ti blocchi?»); estimado ALL 812. Re-medir con search_terms de título viejo.
- Red «La Mappa <concorso> 2027» (USD, mismo molde): La Mappa del Concorso Docenti 2027 1548756011645704 0/16 (<3 d), La Mappa Assistente ASL 2027 1492168480635775 0 (<4 d), La Mappa Vice Ispettori Polizia 2027 1447355285126783 ≈2 de 7+ d de 11, La Mappa ASMEL 2026 1 ad (11 d), La Mappa dell'Allegato A, El Mapa de Infermeria ICS 2027 (nombre ES, ads «Dirigente Scolastico» 8-11 d, 3 ads).
- Natasha Miller 1392103720663555: 6/7 con 7+ d («Ripassa il concorso docenti in +120 mappe +app», fechas 11-22→12-14; ¿app?), 4 de ellos de 12 a 41 d. No llega a 10.
- Bibi Academy 504655406074085: 14 ads «Studia per il ruolo» ≈4 d → <7 d. Accademia Docenti 1 ad (34 mappe concettuali). Orizzonte Scuola = medio de noticias (no va). Studio Facile IT 1232011766670582: «Il concorso infermieri in 45 mappe» 1 ad (≈9 d).
- FR: Luna di Cromo 1357515270788934 (CRPE, 17 €, «pas d'abonnement», cartes) 6 ads de un solo lote ≈15 d (cohorte 6 < 10). Objectif CRPE, Brille au concours = acompañamiento/curso (no va).
- DE y PT: cero (ALL incluido).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| concorso docenti mappe | IT | 54 | — | Mappe per Concorsi, La Mappa Docenti 2027, Bibi Academy, Natasha Miller, Martina Rossi (infermieristica) |
| mappe concettuali concorso | IT | 25 | — | La Mappa Assistente ASL 2027, Tilde Insegna, Martina Rossi, TeachCorner |
| concorso infermieri mappe | IT | 7 | — | Mappe per Concorsi, Studio Facile, Martina Rossi |
| mappe scuola infanzia primaria | IT | 5 | — | Orizzonte Scuola, Rosacademy, Edudoro (PLN) |
| concorso polizia mappe | IT | 13 | — | Mappe per Concorsi, La Mappa Vice Ispettori |
| concours professeur fiches | FR | 5 | — | institucional/cursos |
| CRPE cartes mentales | FR | — | 16 | Luna di Cromo, Objectif CRPE |
| Referendariat Lernkarten / Lehramt Prüfung Zusammenfassung PDF | DE | 0 | 0 | cero |
| concurso professores mapas / concurso professores PDF | PT | 0 | 3 | QG Concursos (BRL), ruido |
| page_ids ×7 (Concorsi in Mappe, Mappe per Concorsi, La Mappa Docenti, Natasha Miller, Martina Rossi ×3 cortes) | IT | — | — | ver arriba |

Trampas nuevas: `concorso` + `mappe` en IT trae una red de clones «La Mappa X 2027» (USD) y Mappe per Concorsi (BRL) de <4 d; sirve para leer nombres, medir con page_ids. `page_ids`+ACTIVE devuelve 0 en Concorsi in Mappe (repite la trampa de Leah Marlowe).
Nodos nuevos propuestos: `mappe-infermieristica-it` (hijo, virgen).

## Lo que no se pudo verificar
Landing, precio, formato (PDF vs app) y cara de Martina Rossi; oferta de los 16 ads «SCARICA ORA» y de los 34 «Ultima occasione» más allá de la palabra «mappe»; cohorte vieja real de Concorsi in Mappe (tope de 50).
