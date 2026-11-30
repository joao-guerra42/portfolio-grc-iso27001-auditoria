# 📋 Módulo 03 — ISO/IEC 27001:2022 (Mini Gap Assessment)

Este diretório contém o diagnóstico de aderência (*As-Is* vs. *To-Be*) do **Instituto Educacional Horizonte** frente a um recorte estratégico de **10 controles do Anexo A da ABNT NBR ISO/IEC 27001:2022**, avaliados logo após a aprovação da [`PSI-IEH-001 v2.0`](../02-politicas-e-governanca/PSI-IEH-001_v2_revisada.md).

---

## 📊 Gráfico Comparativo de Maturidade (*As-Is* vs. *To-Be*)

![Gráfico de Maturidade ISO 27001](../assets/iso27001-aderencia-chart.png)

> *Nota: O painel dinâmico completo por domínio e o cronograma interativo estão disponíveis em [`ISO27001_Mini_Gap_Assessment.xlsx`](./ISO27001_Mini_Gap_Assessment.xlsx).*

---

## 📈 Indicadores Consolidados por Domínio do Anexo A

A avaliação utilizou uma escala de maturidade de **`0` (Inexistente)** a **`3` (Gerenciado e Eficaz)**, estabelecendo o nível `3,0` como estado alvo institucional:

| Domínio (ISO/IEC 27001:2022) | Controles Avaliados | Conformes | Parcialmente Conformes | Não Conformes | Maturidade Atual (*As-Is*) | Maturidade Alvo (*To-Be*) | Gap Médio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A.5 — Controles Organizacionais** | 4 (`A.5.1`, `A.5.18`, `A.5.24`, `A.5.34`) | 0 | 1 | 3 | **1,25** | 3,00 | **1,75** |
| **A.6 — Controles de Pessoas** | 1 (`A.6.3`) | 0 | 0 | 1 | **1,00** | 3,00 | **2,00** |
| **A.7 — Controles Físicos** | 2 (`A.7.2`, `A.7.7`) | 0 | 1 | 1 | **1,50** | 3,00 | **1,50** |
| **A.8 — Controles Tecnológicos** | 3 (`A.8.5`, `A.8.8`, `A.8.22`) | 0 | 0 | 3 | **1,00** | 3,00 | **2,00** |
| **Total / Média Geral** | **10** | **0 (0%)** | **2 (20%)** | **8 (80%)** | **1,20** | **3,00** | **1,80** |

---

## 🗓️ Roadmap de Remediação (180 Dias)

* **Fase 1 — Contenção Imediata e *Quick Wins* (`0 a 30 dias`):** Ativação de MFA obrigatório e remoção de contas compartilhadas (`A.8.5`), publicação da PSI v2.0 com coleta de termos de ciência (`A.5.1`) e implantação de gaveteiros trancados para Mesa Limpa (`A.7.7`).
* **Fase 2 — Estruturação Técnica e Processual (`31 a 90 dias`):** Segmentação lógica em 4 VLANs (`A.8.22`), matriz RBAC no ERP (`A.5.18`), Plano de Resposta a Incidentes (`A.5.24`), programa de conscientização e simulação de *phishing* (`A.6.3`), adequação LGPD com nomeação de DPO e ROPA (`A.5.34`) e saneamento de sistemas *End-of-Life* (`A.8.8`).
* **Fase 3 — Infraestrutura Física e Consolidação (`91 a 180 dias`):** Instalação de catracas eletrônicas na recepção e fechaduras biométricas/RFID na secretaria e sala de servidores (`A.7.2`), seguida pela auditoria interna de verificação ([Módulo 04](../04-auditoria-interna/README.md)).

---

## 📂 Arquivos deste Módulo

* [`iso27001_gap_assessment.md`](./iso27001_gap_assessment.md) — Diagnóstico detalhado dos 10 controles, lacunas (*gaps*), plano de remediação, responsáveis e prazos.
* [`ISO27001_Mini_Gap_Assessment.xlsx`](./ISO27001_Mini_Gap_Assessment.xlsx) — Planilha executiva com KPIs dinâmicos, consolidação por domínio e gráfico comparativo.

---

⬅️ [Módulo Anterior: 02 — Políticas e Governança](../02-politicas-e-governanca/README.md) | ➡️ [Próximo Módulo: 04 — Auditoria Interna](../04-auditoria-interna/README.md)
