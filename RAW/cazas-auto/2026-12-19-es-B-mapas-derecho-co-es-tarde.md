# ES · B perforar (tarde) · mapas-derecho-co-es · 2026-12-19

Sesión ES, corrida de la tarde (sáb 12-19, 18:46 CST). Nodo: `mapas-derecho-co-es` (virgen ES libre ≥7 d más viejo útil; `fichas-paso-a-paso-aprendia-es` quedó afuera por ser hijo de la red Aprendia tocada el 12-17).
Evidencia: API (`ads_library_search`), países MX CO AR PE CL BO EC GT ES, ACTIVE. Snapshot y embudo no verificados desde la nube. Cutoff de cohorte: ad_delivery_start_time ≤ 2026-12-13 00:46 UTC.

## Re-medición de la oferta del nodo (ya tiene tarjeta del 12-08)
- Mapas del Derecho 1404914672699239: cohorte **19 / 42** activos (≥8 fechas; más viejo ~30 d, 2026-11-20); ads «QUIERO LOS MAPAS DEL CGP / DISCIPLINARIO / LABORAL», BRL.
- Derecho en Mapas 1356269490904663: cohorte **23 / 41** activos (más viejo ~30 d); además CPACA, ADMINISTRATIVO, PENAL.
- Pasan la vara cada una por separado, pero es la misma oferta de la tarjeta del 12-08 (bandeja línea ~1642): va como señal, no como tarjeta nueva. Subió de 16/50 a 23/41 en Derecho en Mapas; se mantiene ≥ 30 d.
- Ramas nuevas vistas dentro de la oferta: CPACA, Administrativo, Disciplinario, Penal, Laboral, CGP (derecho colombiano).

## Consultas (9 países, ACTIVE)
1. page_ids Mapas del Derecho + Derecho en Mapas (83 activos entre las dos).
2. `mapas mentales derecho civil` → 22: Conocimiento para todos (COP), EduPlay (PEN), Paga y Recibe en Casa (MXN, «96 Mapas Mentales de Derecho Civil»), Detalles Digitales Mariel, Maestro del Temario, Academia Jurídica.
3. `mapas derecho penal pdf` → 41: Academia Contable «Derecho Penal: un tema, una página» (8 ads, todos <7 d), Educa Centro PEN, Mapa a Mapa (oposiciones España) , Conexión familiar.
4. `mapas mentales derecho constitucional` → 8 (solo las páginas del nodo + EduPlay).
5. `resúmenes derecho tributario pdf` → 3 (Mapa a Mapa Agentes de Hacienda).
6. `mapas derecho laboral pdf` → 28; `cuadros sinópticos derecho` → 7 (Editorial Estudio AR, Planeta Jurídico AR, Librería jurídica Salomé PE: librería/libros físicos, no pasan).
7. page_ids Mapa a Mapa 363042203561604, Maestro del Temario 1434001323126723, Educa Centro 364472476740464 (95 activos).
8. page_id Conocimiento para todos 1355659674303835 (33 activos).

## Hallazgos
- **Conocimiento para todos 1355659674303835** (COP): cohorte **12 / 33** (≥10 fechas, más viejo ~17 d, 2026-12-03; reposición hasta 12-19), todos con título «¡Oferta por tiempo limitado!». Aparece en `mapas mentales derecho civil` y `mapas derecho penal pdf` (el copy menciona derecho), pero la API no trae texto ni URL: **oferta no legible → no pasa el gate, sin tarjeta.** Re-medir ~12-26 con search_terms; verificar en la PC.
- **Mapa a Mapa 363042203561604** (oposiciones España, «el programa en 300/350 mapas»: Auxiliar del Estado, Tramitación Procesal, Agentes de Hacienda, Guardia Civil 2027, Auxiliar de Madrid), BRL: ≥50 ads todos creados 12-18, cohorte 0/50. **Maestro del Temario 1434001323126723** («Concurso Docente en mapas», Guardia Civil): 3 ads de 12-18. **Educa Centro 364472476740464** (PEN, «Mapas Visuales»): ola 12-18, 0 en cohorte salvo 1-2 ads de ~12 d. Misma ola de oposiciones ES: re-medir ~12-26.
- Academia Contable 1118542624667712: «Derecho Penal: un tema, una página» 8 ads de 12-18, 0 cohorte (ya conocido por mapas-fiscales-mx).
- Paga y Recibe en Casa 210199845513738 (MXN): 1 ad «96 Mapas Mentales de Derecho Civil» (~12 d), sin volumen.
- Trampa: `mapas mentales derecho civil` trae EduPlay / Detalles Digitales Mariel / Conexión familiar (ads sin título, ruido); `cuadros sinópticos derecho` trae librerías físicas.

## Cobertura
7 consultas por keyword + 5 por page_id, 9 países, solo ACTIVE (el nodo no es un cero: no hizo falta ALL). Subnichos mirados: civil, penal, constitucional, laboral, tributario, administrativo, oposiciones. No se miró: ALL, moldes EN/DE/FR/IT (no hay mercado destino medido aquí), Cuaderno de Derecho.

## Resultado
0 tarjetas. Nada nuevo pasa la vara con oferta legible.
