# Caza BR 2026-12-08 — modo A huella (mañana)

Medición hecha por un subagente de solo lectura con `ads_library_search` (BR, ACTIVE, limit 50); el hilo principal no re-midió. Corte de cohorte: ads con `ad_delivery_start_time` ≤ 2026-12-01. Fechas = días distintos de `ad_creation_time`. La API no devolvió precio, copy ni URL de landing, por eso el embudo queda sin verificar.

## Cobertura
- Huellas: 12 de 14 (no se corrieron «método» y «segredo»: salidas demasiado pesadas). e-book passo a passo, hotmart, kiwify, R$ 27, R$ 37, R$ 47, desafio, guia prático pdf, planilha editável, checklist completo, modelos prontos, pack de.
- 24 páginas contadas con `page_ids` + `countries: ["BR"]`. Sin medir: Mapa da Família, Kit Ano Novo Financeiro, Cutilagem, Poder da Verdade, Vitaminas de A a Z, Tudo de Escola, Dr Junior.
- Huellas que rindieron: `planilha editável` (284, la más limpia), `guia prático pdf` (1.314), `checklist completo` (2.886), `modelos prontos` (12.542), `kiwify` (17.175). Mezcla: `hotmart`, `desafio` (fitness). Basura: `e-book passo a passo` (50 ads de una sola página «Êxito Formação Profissional»), `R$ 27`, `R$ 37`, `pack de` (novelas románticas).
- Observación: las búsquedas por keyword devuelven ads de 2-8 dic primero; la cohorte real solo aparece por `page_id`.

## Pasan la vara
1. **Guia Digital Prático** 1096549736884898: 35 ads (no piso), cohorte 27/35, ≥12 fechas (20-jul → 8-dic), 9 ads <30 d, USD+BRL. Biblioteca de códigos/prompts para ChatGPT-Gemini («127 Códigos Prontos», «Crie seu eBook visual com o ChatGPT»). Tarjeta.
2. **Coordenação em Dia** 1400073156518188: 21 ads, cohorte 13/21, 8 fechas, 21 de 21 <30 d (starts 20-28 nov), USD. «110 documentos prontos para a coordenação». Tarjeta (otro page_id que Na Sala da Prô; mismo nodo kits-coordinacion-escolar-br).

## No pasan / señales
- Raquel Tsuru 445759755283809: 13/18, 6 fechas («Estruture Seu Estudo Social»); posible persona, copy casi único. Señal.
- João Couto Designer 105952125363187: 50 piso, cohorte 29, 4 fechas, 17 <30 d; plantillas de diseño para redes con nombre propio (posible marca personal). Señal.
- Pedro Medina 697137700342548: 26/50 piso; mezcla guía visual + «igrejas pequenas» (religión, VSL). Se ignora como tarjeta.
- InternaPocus 688090837728531: 5/24 (guía POCUS PDF; ads desde ago).
- Caroline Machado 512478251941670: 6/32 (R$10 «365 DDS» seguridad laboral + recetas, que está excluido).
- Especialistavilhena 1256106467591044 (551 activos, cohorte 0, fábrica de mapas/recetas); Bambolê Moldes Artes 1413321461871088 (148, cohorte 0, USD, una fecha 12-07); Central Mecânica (curso).
- Cohorte 0 y chicas: Aprender Brincando 22 (R$19,90 «300 Atividades», desde 12-04), Matemática em Equipe 10 (R$10 «200 jogos»), Pablo Silva 3, Faça melhor artes 6, Obranaplanilha 3 (R$27), MB Shop 1 (Kit MEI R$97), Eng. Jonathan Alves 2.

## Pendiente en la PC
Abrir snapshots y landings de Guia Digital Prático y Coordenação em Dia (entrega, precio, checkout, persona).
