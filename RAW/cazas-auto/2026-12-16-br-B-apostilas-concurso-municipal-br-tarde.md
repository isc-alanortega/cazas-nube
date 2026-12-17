# 2026-12-16 BR · B perforar · apostilas-concurso-municipal-br (tarde)

Evidencia: API (`ads_library_search`), sin navegador. Hoy = epoch 1797468073; cohorte = `ad_creation_time` <= 1796863273 (2026-12-09), activos, `countries: ["BR"]`.

## Keywords (ACTIVE, BR, limit 50)
- `apostila professor concurso` (299 res.): Apostilas Digitais, Aprova Prof (R$ 47, <7 d), CRS MK Digital, Giselly Dias (<7 d), O Concurseiro Aprova (USD, lote 12-12), Curso Prepare, Tutoria EAD (WA, ~3 d), Carreira IF.
- `apostila saúde concurso` (166): Felipe Resumão (ola SES-DF de hoy), Edital Master (ya señal, ola <3 d), Nathalia NR/Rib (cara, 4,9 estrellas), Direito com Pupilo, Caneta na Mão.
- `apostila tribunal técnico judiciário` (69): A Concurseira (USD, ~35 ads de 12-12, cohorte 0), Felipe Resumão (TJ-SP), Aprovaconcursobb (ya tarjeta), Lacuna Concursos (ads "Baixe agora").
- `apostila polícia militar soldado` (110): Felipe Resumão, Concurseiro Policial, Marcelomapas (ya tarjeta), TA Curso Preparatório, Direito com Pupilo, Manual do Mike (curso+mentoria, no va).

## Conteos por page_id (cohorte / activos)
| Página | page_id | Cohorte | Notas |
|---|---|---|---|
| Felipe Resumão | 759042973953984 | **≥30 solo en corte «PMESP»** (35 ads; fechas 11-03→12-09); corte «TJ-SP» ≥12 (112 res.); activos est. 1.397 | Apostila R$ 19,90 por concurso (PM-SP 284 págs/20 caps, TJ-SP Escrevente/Oficial, TRT-4, IBGE, Banestes, PRF, SES-DF); ≥12 fechas distintas; ads nuevos hoy (ola SES-DF) → operador vivo; mezcla «Curso Reta Final TJ-SP / 63 aulas»; nombre = apodo persona, cara no verificable |
| TA Curso Preparatório | 1836204766698817 | 10 / 11 | PM-SP, «Apostila completa» + «Método completo» + «Converse conosco» (WA); nombre de página = curso → señal |
| Concurseiro Policial | 1390211894173713 | 0 / 14 | «Material Completo PMESP/PMBA/PMERJ R$ 7,90»; todos <7 d |
| Direito com Pupilo | 156713400853442 | 4 / 54 | PMERJ kit R$ 49,99 + curso R$ 199; mezcla curso |
| Carreira IF | 1186655267874272 | 0 / 7 | 8 apostilas TAE R$ 19,70-29,70 + app; <10 d |
| Edital 360 | 1514174878448316 | 0 / 3 | PM-SP R$ 26,99; <4 d |
| Caderno do Bem 0/3, Astra Concursos 0/2 | — | 0 | <4 d |

Embudo: la API no trae URL de landing → no verificado desde la nube.

## Veredictos
- Felipe Resumão → tarjeta (reserva: posible marca personal; mezcla con curso).
- TA Curso Preparatório → señal (10/11, nombre curso).
- Resto: olas <7 d o cohorte <10.

## Cobertura
4 keywords nativas (professor, saúde, tribunal, PM soldado) + 10 page_ids/cortes. Nivel mirado: por cargo (professor, saúde, tribunais, PM). NO medido: PT/IT destino; PRF/INSS/bancários por cargo; Felipe Resumão por otros concursos (IBGE/Banestes/SES-DF) con page_ids + search_terms.
