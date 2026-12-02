# 2026-12-02 BR · B perforar · apostilas-concurso-municipal-br (mañana)

Evidencia: API (`ads_library_search`), sin navegador. Hoy = epoch 1796215299; cohorte = `ad_creation_time` <= 1795610499 (2026-11-25), activos, `countries: ["BR"]`.

## Keywords (ACTIVE, BR, limit 50)
- `apostila concurso prefeitura` (432 res.): Aprovex, Apostilas Digitais, Bailey Franklin (lead «Converse conosco»), EduRecorta, Silvio Bononi (profesor con nombre), Concursos Meu Preparatório.
- `apostila guarda municipal pdf` (54 res.): Canjicayt (GCM Campinas «100 vagas», noticia/lead), Seu Polícia, Bizu, Tuply, Aprovaconcursobb, apostilagmm.pmm.
- `apostila agente administrativo` (232 res.): 8020dosconcursos, QC Aprova, Aprova Concursos (PRF), Edital Master, Antibanca.
- 3 consultas anchas + conteo por `page_ids`: 5 en el hilo principal y 15 por subagente de solo lectura.

## Conteos por page_id (cohorte / activos devueltos)
| Página | page_id | Cohorte | Activos | Notas |
|---|---|---|---|---|
| Aprovaconcursobb | 1067637653109051 | **35** | 50 (piso, est. 233) | ~15 fechas de creación 11-15→12-02; precios en el título R$ 29,90–37,90 (SEDUC MA/AM, SEE-SP, TJ-SP, GCM Angra, DETRAN-MA, Jandira); ad más viejo 11-15 |
| Apostilas Digitais | 104515792564994 | **10** | 30 | los 10 de cohorte = lote del 11-23 («Fale conosco», sin oferta en el título); resto 12-01/02 con título «Apostila Concurso Aparecida de Goiânia-GO 2026», «Boa Viagem-CE 2026 \| CETREDE + 3 Bônus» |
| Método Supera.con | 213644898494314 | 13 | 20 | 5 fechas (11-04→11-25); títulos vacíos/«Fale conosco»; un título «Curso online + Apostila» → mezcla con curso, no se promueve |
| Aprova Concursos | 944287872093252 | 5 | 36 | «Apostila PRF Administrativo Atualizada» |
| Aprovex Concursos | 231136366760782 | 9 | 38 | USD; «Apostila Completa + Aplicativo de Questões» (app) |
| Edital Master | 125481670646964 | 0 | 50 piso | ola <3 d; Apostila R$ 57–67 |
| QC Aprova Concursos Públicos | 453878257805705 | 0 | 50 piso | «65% OFF», <2 d |
| 8020dosconcursos | 1193450090528776 | 0 | 8 | R$ 19,90 «material digital», <3 d |
| Concursos Brasil | 1394988700375031 | 0 | 6 | GCM Angra R$ 40,72 Pix |
| Bizu, Seu Polícia (x2), Mapa da Aprovação, MJB Editora, Acervo Inteligente, Na Mira GCM | — | 0 | 1–10 | <3 d |
| Canjicayt | 101088229457376 | 1 | 20 | lead/noticia GCM Campinas |
| Tuply 3/3, Passe Já 3/3, apostilagmm.pmm 2/2 | — | <10 | — | — |

Embudo: la API no trae URL de landing ni copy → «embudo no verificado desde la nube». Aprovaconcursobb pone el precio en el título (checkout directo probable); Apostilas Digitais usa «Fale conosco» (WhatsApp/Messenger probable).

## Veredictos (el cero no descarta; nada se descarta)
- Aprovaconcursobb → tarjeta. Apostilas Digitais → tarjeta con reserva (lote único de cohorte).
- Método Supera.con → señal (mezcla curso+apostila).
- Cementerio/sin cohorte: Edital Master, QC Aprova, 8020, Concursos Brasil (olas <3 d).

## Cobertura
3 keywords nativas + 20 page_ids; nivel mirado: concursos municipales/estaduales por apostila. NO medido: IT/PT destino, subnichos por cargo (professor, GCM, saúde, tribunais).
