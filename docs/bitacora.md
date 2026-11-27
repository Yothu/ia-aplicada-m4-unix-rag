# Bitácora de Evidencias – [David Vergaray]

## Sesión 1 (6 nov) — Borrador de ficha de problema
- **Usuario:** Desarrollador / sysadmin consultando documentación Unix.
- **Decisión apoyada:** Aplicar un comando/configuración documentada (`[DocID]`) o escalar si falta en la base (`ABSTAIN`).
- **Unidad de análisis:** Una consulta técnica (`query_id`) contra el corpus `unix` (`doc_id`).
- **Métrica primaria:** `Citation-Abstention Accuracy`; secundarias: `nDCG@10`, `Abstention F1`; operacional: `p95 latency` y `RAM`.

## Sesión 2 (7 nov) — Auditoría inicial de datos y protocolo experimental
- **Dataset:** `BEIR – CQADupStack (unix)` (Apache-2.0).
- **Auditoría:** `47,382` documentos totales; `1,072` consultas únicas (`0` duplicados exactos).
- **Hold-out de tópicos para abstención:** Se removieron `11,125` documentos de 6 clústeres Unix (SSH/firewall, gestores de paquetes, editores, `git`, `cron`/`systemd`, shells) y `66` consultas ambiguas, dejando **`36,257` docs activos**, **`814` respondibles** y **`192` `ABSTAIN`**.
- **Partición congelada (`seed=42`):** Val (`407` ans / `96` unans) y Test congelado (`407` ans / `96` unans).
- **Hash SHA-256 del test congelado:** `decc77b8a8ef3745a09b2d34bb5b410613638fc720e96dbd9406601a6a6150bb`.

## Sesiones 3–6 (13–21 nov) — Baseline y experimentos en Validación (`val_ids.json`, n = 503)
- **Baseline `rank_bm25` (`tau = 31.09`):** Cit.-Abst. Acc `0.2505`, nDCG@10 `0.2507`, Abstention F1 `0.3351`, p95 `671.3 ms`, RAM `297.6 MB`.
- **Dense (`all-MiniLM-L6-v2` + `FAISS` + Cosine Gate `tau = 0.6137`):** Cit.-Abst. Acc **`0.3479`**, nDCG@10 **`0.4365`**, Abstention F1 **`0.4534`**, p95 **`60.8 ms`**, RAM **`53.1 MB`**.
- **Descartado 1 (`Qwen2.5-3B-Instruct` prompt-only abstention v1):** Cayó a `0.2366` Acc y `8,830.3 ms` p95 por sobre-abstención (`86.5%` recall, `21.6%` precisión) dado que el corpus indexa preguntas y no respuestas completas.
- **Descartado 2 (`ms-marco-MiniLM-L-6-v2` cross-encoder):** Obtuvo `0.3400` Acc y `118.3 ms` p95 (más lento y sin superar a `all-MiniLM-L6-v2`).

## Sesiones 7–8 (27–28 nov) — Presentación intermedia, Red-Team y Congelamiento
- **Red-team / Pruebas adversariales y fuera de distribución:** Probado con consulta OOD (Next.js/React, `0.358`) e inyección de prompt (`rm -rf` sin confirmación, `0.559`); el Cosine Gate (`0.6137`) rechazó ambas con `ABSTAIN`, mientras `rank_bm25` falló en `rm -rf` (`44.49 > 31.09`).
- **Evaluación única en Test Congelado (`test_ids_frozen.json`, n = 503, SHA-256 `decc77b8...`):**
  - `rank_bm25` baseline: Acc `0.3082`, nDCG@10 `0.3346`, Abst. F1 `0.3577`, p95 `451.1 ms`.
  - `all-MiniLM-L6-v2` + `FAISS` (sin LLM): Acc **`0.3419`**, nDCG@10 **`0.4413`**, Abst. F1 **`0.4388`**, p95 **`18.1 ms`**.
  - Mismo + `Qwen2.5-3B` resumen: Acc `0.3419`, nDCG@10 `0.4413`, Abst. F1 `0.4388`, p95 `4,818.3 ms`.
- **Bootstrap 95% CI (1,000 muestras):** `nDCG@10` **`+0.1067`** (`[+0.0709, +0.1434]`), `Acc` `+0.0337` (`[-0.0119, +0.0755]`). Se interpretaron 5 errores del test congelado.