# 🔍 Módulo 04 — Relatório de Auditoria Interna

Este diretório apresenta o relatório final da **Auditoria Interna de Segurança da Informação (`AUD-IEH-2026-01`)**, executada **90 dias** após a publicação da [`PSI-IEH-001 v2.0`](../02-politicas-e-governanca/PSI-IEH-001_v2_revisada.md) e o início do plano de adequação da [ISO/IEC 27001:2022](../03-iso27001-gap-assessment/iso27001_gap_assessment.md).

---

## 🎯 Escopo e Metodologia (ABNT NBR ISO 19011)

A auditoria verificou a eficácia operacional das entregas previstas para as **Fases 1 e 2 do Roadmap (0 a 90 dias)** e dos controles interinos da Fase 3, combinando inspeção técnica de sistemas, testes práticos de rede, amostragem documental (RH/ITSM), entrevistas e inspeção física presencial.

---

## 📊 Resultados da Auditoria (`9 Itens Verificados`)

| Classificação do Achado | Quantidade | Percentual | IDs Registrados | Resumo dos Pontos Observados |
| :--- | :---: | :---: | :---: | :--- |
| **Não Conformidade Maior (NC Maior)** | **3** | **33,3%** | `AUD-01`, `AUD-05`, `AUD-07` | Falta de MFA nos perfis financeiros, 3 estações *EoL* no lab. de vídeo sem exceção/EDR e ausência de DPO/ROPA com 12 caixas de ex-alunos expostas. |
| **Não Conformidade Menor (NC Menor)** | **3** | **33,3%** | `AUD-03`, `AUD-04`, `AUD-08` | Atraso de 4 dias em 1 desligamento, 3 docentes horistas sem termo/treinamento e ausência de registro de saída/devolução de crachá de visitantes. |
| **Oportunidade de Melhoria (OM)** | **1** | **11,1%** | `AUD-09` | Plano de Resposta a Incidentes aprovado no prazo, restando executar o primeiro exercício simulado (*tabletop*). |
| **Conforme** | **2** | **22,2%** | `AUD-02`, `AUD-06` | Segmentação em 4 VLANs validada em teste prático e rotina de Mesa Limpa / checklist de terminais POS operando integralmente. |
| **Total Avaliado** | **9** | **100%** | — | **Parecer Geral:** SGSI *Parcialmente Eficaz* (reteste em 30 dias). |

---

## 📂 Arquivos deste Módulo

* [`relatorio_auditoria_interna.md`](./relatorio_auditoria_interna.md) — Relatório executivo completo com parecer de auditoria, matriz detalhada dos achados (`AUD-01` a `AUD-09`) e Plano de Ação Corretiva e Preventiva (**CAPA**).

---

⬅️ [Módulo Anterior: 03 — ISO 27001 Mini Gap Assessment](../03-iso27001-gap-assessment/README.md) | 🏠 [Voltar ao Início do Portfólio](../README.md)
