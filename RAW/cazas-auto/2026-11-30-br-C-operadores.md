# Caza automática — BR · C operadores · re-medición de señales BR por page_id — 2026-11-30

Tabla «Operadores a seguir» y agenda de re-caza vacías → se re-miden por `page_ids` + `countries: ["BR"]` (ACTIVE, limit 50) las páginas BR de las tarjetas/señales previas. Cohorte = creación ≤ 7 d (epoch 1795437600; ahora 1796042400). Evidencia: API; snapshot y embudo no verificados desde la nube.

## Shortlist
Ninguna tarjeta nueva: todo lo que pasa la vara ya está como tarjeta pendiente en la bandeja (11-25 a 11-28); va como señal de re-medición.

| Página (page_id) | Total | Cohorte/activos | Fechas | Más viejo / nuevo | Lectura |
|---|---|---|---|---|---|
| Joaquim Marceneiro 1366831526505232 | 29 | 19/29 | 9 | 41,4 / 3,9 d | sostiene (tarjeta 11-27 era 19/29) |
| Descomplicando a Reforma 1328467207006586 | 23 | 23/23 | 4 | 46,4 / 10,3 d | sostiene; sin ads nuevos en 10 d (¿se apaga?) |
| Mapa Concursos 113788658419021 | 70 | 20/50 piso | 12 | 47,5 / 0,9 d | sostiene (≥11 → 20) |
| Explora Ciencias 637648923296874 | 37 | 21/37 | 4 | 23,0 / 4,6 d | sostiene (22/38 → 21/37); único producto visible «Asas das Memórias – Kit Aula da Saudade em PDF» |
| Mapas da Guarda 1281225235079752 | 0 | 0/0 | — | — | **apagada**: 33/40 el 11-28 → 0 activos el 11-30 (ver ALL) |
| VGL Treinamento Digital 101918672390936 | 159 | 0/50 piso | 3 | 6,6 / 1,6 d | cohorte cayó (≥25/132 → 0/50): ola renovada, creativos <7 d |
| Concurso Da Cidade 1421241471077490 | 102 | 0/50 piso | 1 | 2,1 / 1,7 d | cohorte cayó (20/50+ → 0/50): renovaron todos los ads el 11-28 |
| Mapas Visuais & ilustrados 1316538911539485 | 184 | 0/50 piso | — | <3 d | cohorte cayó (≥29/133 → 0/50): ads renovados el 11-27/29 |
| Apostilas de Inglês e Alemão 1372562622615787 | 9 | 9/9 | — | ~12,7 d | sigue a 1 de la vara |
| Ingles na Ponta do Lápis 1263318080207552 | 160 | 0/50 piso | — | ~6,5 d (batch del 11-23) | los ~40 ads cruzan 7 d el 11-30 ~23:40 UTC → **medir en la corrida de la tarde** |
| Certiva Concursos 1312360308622118 | 233 | 0/50 piso | — | 0,9-4,2 d | ola diaria de ads nuevos (apostilas por ciudad R$27,90) |

## Veredicto provisorio
Observar. Las caídas de cohorte a 0 (VGL, Concurso Da Cidade, Mapas Visuais) parecen renovación de creativos, no apagado (los totales siguen altos); Mapas da Guarda sí se apagó. Re-medir Ingles na Ponta do Lápis esta tarde.

## Cobertura
| Consulta | País | Qué trajo |
|---|---|---|
| page_ids ×10 + «certiva concursos» + «Explora Ciencias» (subagente) | BR ACTIVE | tabla de arriba |

Trampas nuevas: renovar creativos en masa pone la cohorte en 0 aunque el operador siga vivo (VGL, Concurso Da Cidade, Mapas Visuais): no leer 0 como muerte.
Nodos nuevos: ninguno.

## Lo que no se pudo verificar
Snapshots, landings, formato PDF y precio. Mapas da Guarda ALL no medido.
