# 🔍 Relatório de Auditoria Interna de Segurança da Informação

**Instituição:** Instituto Educacional Horizonte  
**Código do Relatório:** AUD-IEH-2026-01  
**Data da Auditoria:** 28/11/2026 (Ciclo de Verificação de 90 Dias)  
**Equipe Auditora:** Área de Governança, Riscos e Conformidade (GRC)  
**Critérios de Auditoria:** Política de Segurança da Informação ([`PSI-IEH-001 v2.0`](../02-politicas-e-governanca/PSI-IEH-001_v2_revisada.md)), ABNT NBR ISO/IEC 27001:2022, LGPD (Lei nº 13.709/2018) e PCI-DSS v4.0  

---

## 1. Objetivo, Escopo e Metodologia

Esta auditoria interna teve como objetivo avaliar a eficácia operacional dos controles implementados após **90 dias** da publicação da `PSI-IEH-001 v2.0` e da aprovação do *Roadmap* de Adequação à ISO/IEC 27001:2022 (contemplando integralmente as entregas previstas para a **Fase 1 [0–30 dias]** e **Fase 2 [31–90 dias]**, além dos controles interinos da **Fase 3 [91–180 dias]**).

* **Unidades e Processos Auditados:** Secretaria Administrativa e Financeira, Recepção, Coordenação de TI, Infraestrutura de Rede Local e Laboratórios de Ensino (Informática, Design e Edição de Vídeo).
* **Técnicas de Coleta de Evidências (ABNT NBR ISO 19011):** Inspeção técnica de configurações (ERP, switches, firewall e estações), testes práticos de conectividade, amostragem documental (RH e ITSM), entrevistas com colaboradores e inspeção física presencial.

---

## 2. Resumo Executivo e Indicadores de Conformidade

Foram avaliados **9 itens de verificação (`AUD-01` a `AUD-09`)** distribuídos entre controles organizacionais, de pessoas, físicos e tecnológicos:

| Classificação (ISO 19011) | Quantidade | Percentual | Achados Identificados |
| :--- | :---: | :---: | :--- |
| **Não Conformidade Maior (NC Maior)** | **3** | **33,3%** | `AUD-01`, `AUD-05`, `AUD-07` |
| **Não Conformidade Menor (NC Menor)** | **3** | **33,3%** | `AUD-03`, `AUD-04`, `AUD-08` |
| **Oportunidade de Melhoria (OM)** | **1** | **11,1%** | `AUD-09` |
| **Conforme** | **2** | **22,2%** | `AUD-02`, `AUD-06` |
| **Total Avaliado** | **9** | **100,0%** | — |

### Parecer Geral da Auditoria
A instituição apresentou evolução relevante na infraestrutura de rede (segmentação por VLANs validada em teste prático) e na rotina de mesa limpa e segurança de terminais de pagamento (POS). Contudo, **o ambiente ainda apresenta 3 Não Conformidades Maiores** em controles críticos já vencidos no cronograma: ausência de MFA nos perfis financeiros da secretaria, operação de estações *End-of-Life* sem exceção de risco aprovada ou EDR, e ausência de DPO/ROPA acompanhada de exposição física de dados pessoais antigos de ex-alunos.

**Conclusão:** O Sistema de Gestão de Segurança da Informação (SGSI) encontra-se **Parcialmente Eficaz**, demandando execução imediata do Plano de Ação Corretiva e Preventiva (CAPA) e auditoria de acompanhamento (*follow-up*) em 30 dias.

---

## 3. Detalhamento dos Achados de Auditoria (*Findings*)

| ID Achado | Evidência / Área | Critério / Controle / Risco | Classificação | Descrição Objetiva do Achado |
| :--- | :--- | :--- | :---: | :--- |
| **AUD-01** | `EVD-01` Secretaria & TI | `PSI 3.3` \| `A.8.5` \| [`RSK-002`](../01-gestao-de-riscos/registro_de_risco.md) | **NC Maior** | Contas compartilhadas foram removidas e senhas de 12 caracteres ativadas, porém o **MFA foi configurado apenas para o Coordenador de TI**. Os 6 perfis financeiros da secretaria e os usuários do portal de emissão de boletos operam sem segundo fator de autenticação, mantendo crítico o risco de fraude financeira e comprometimento de credenciais. |
| **AUD-02** | `EVD-02` Infraestrutura de Rede | `PSI 5.1, 5.2` \| `A.8.22` \| [`RSK-003`](../01-gestao-de-riscos/registro_de_risco.md) | **Conforme** | Infraestrutura segmentada em 4 VLANs (`Adm_Fin`, `Servidores`, `Laboratorios` e `WiFi_Alunos_Visitantes`). Testes de conectividade a partir do Wi-Fi de alunos (com portal cativo por matrícula) confirmaram bloqueio total de tráfego em direção à rede administrativa e servidores. |
| **AUD-03** | `EVD-03` RH & Gestão de Acessos | `PSI 3.5` \| `A.5.18` \| [`RSK-004`](../01-gestao-de-riscos/registro_de_risco.md) | **NC Menor** | Matriz RBAC implementada no ERP e 4 de 5 desligamentos revogados no mesmo dia via ITSM. Contudo, o bloqueio de 1 ex-recepcionista ocorreu **4 dias após o desligamento** por atraso na abertura do chamado pelo RH (sem registros de acesso indevido nos logs). |
| **AUD-04** | `EVD-04` RH & Corpo Docente | `PSI 2.1` \| `A.5.1, A.6.3` | **NC Menor** | 100% da equipe administrativa (14 colaboradores) assinou o Termo de Ciência e concluiu o treinamento de segurança. Porém, na amostra de 8 professores horistas recém-contratados, **3 iniciaram aulas presenciais sem assinatura do Termo de Ciência e sem capacitação inicial**. |
| **AUD-05** | `EVD-05` Lab. Edição de Vídeo | `PSI 4.1` \| `A.8.8` \| [`RSK-001`](../01-gestao-de-riscos/registro_de_risco.md) | **NC Maior** | Estações administrativas e de informática encontram-se atualizadas. Entretanto, **3 estações no Laboratório de Edição de Vídeo operam com SO descontinuado (*End-of-Life*)** sem formulário de exceção de risco aprovado pela Diretoria e sem agente EDR instalado, violando os controles compensatórios exigidos na política. |
| **AUD-06** | `EVD-06` Secretaria & Pagamentos | `PSI 6.3, 7.1` \| `A.7.7` \| PCI-DSS | **Conforme** | Bloqueio automático de tela (3 min) ativo, gaveteiros trancados em uso sem documentos expostos nos balcões, checklist diário de integridade física dos terminais POS assinado e domínio da equipe sobre contingência via link oficial de pagamento. |
| **AUD-07** | `EVD-07` Arquivo Morto & LGPD | `PSI 7.2` \| `A.5.34` \| LGPD | **NC Maior** | Embora adquirida fragmentadora de corte cruzado, **não houve nomeação de DPO nem elaboração do ROPA**, e **12 caixas com fichas de ex-alunos (2016–2019, contendo RG, CPF e dados de menores)** permanecem em armário destrancado no corredor administrativo sem tabela de retenção. |
| **AUD-08** | `EVD-08A` Recepção & Acesso Físico | `PSI 6.1, 6.2` \| `A.7.2` \| [`RSK-005`](../01-gestao-de-riscos/registro_de_risco.md) | **NC Menor** | Catracas e biometria seguem dentro do cronograma da Fase 3 (contratadas) e chaves críticas foram recolhidas a cofre na Gerência. Todavia, o controle interino da recepção **registra apenas a entrada de visitantes, omitindo horário de saída e conferência de devolução de crachá**. |
| **AUD-09** | `EVD-08B` Resposta a Incidentes | `PSI 8.1` \| `A.5.24` | **Oportunidade de Melhoria** | Plano de Resposta a Incidentes (PRI) formalmente aprovado no dia 85 com papéis e fluxo ANPD definidos. Recomenda-se agendar e executar o primeiro exercício simulado (*tabletop*) para validar a prontidão prática das equipes. |

---

## 4. Plano de Ação Corretiva e Preventiva (CAPA)

| ID Achado | Ação Corretiva / Preventiva Requerida | Evidência Esperada para Reteste | Responsável | Prazo Máximo |
| :--- | :--- | :--- | :--- | :---: |
| **AUD-01** (`NC Maior`) | Ativar **MFA obrigatório** para 100% dos usuários da secretaria no ERP e no portal bancário/boletos, bloqueando logins sem segundo fator. | Print das configurações de política MFA no ERP/gateway e relatório de usuários ativos com 2FA habilitado. | Coord. de TI | **15 dias** |
| **AUD-05** (`NC Maior`) | Submeter Termo de Exceção de Risco das 3 máquinas *EoL* à Diretoria, instalar agente **EDR** e restringir tráfego no NGFW (ou substituir o *plugin* legado). | Termo de exceção assinado pela Diretoria e console do EDR exibindo os 3 hosts monitorados. | Coord. de TI & Diretoria | **15 dias** |
| **AUD-07** (`NC Maior`) | Transferir imediatamente as 12 caixas para sala trancada, publicar ato de nomeação do **DPO**, iniciar o ROPA e aplicar a Tabela de Temporalidade para descarte em fragmentadora. | Ato de designação do DPO, planilha ROPA v1.0, foto do arquivo trancado e termo de destruição fragmentada dos registros vencidos. | GRC, Jurídico & Ger. Adm. | **30 dias** |
| **AUD-03** (`NC Menor`) | Integrar checklist obrigatório de desligamento no RH com abertura automática de chamado ITSM antes da comunicação rescisória. | Fluxo atualizado de *offboarding* e amostra de 100% dos desligamentos dos próximos 60 dias revogados dentro do SLA. | RH & Coord. de TI | **30 dias** |
| **AUD-04** (`NC Menor`) | Bloquear liberação de acesso ao portal docente e grade de aulas até a conclusão do *onboarding* (assinatura digital do Termo de Ciência e módulo EAD de segurança). | Relatório de 100% de adesão dos professores horistas ativos e novos contratados. | RH & Coord. Pedagógica | **30 dias** |
| **AUD-08** (`NC Menor`) | Atualizar formulário/planilha de controle da recepção incluindo campos obrigatórios de **horário de saída** e **assinatura/baixa de devolução de crachá**, com conferência diária ao fechar o turno. | Amostra de 15 dias do livro/sistema de visitantes preenchido integralmente com horários de entrada e saída. | Gerente Administrativo | **15 dias** |
| **AUD-09** (`OM`) | Realizar exercício simulado (*tabletop*) de resposta a incidente (cenário de fraude em boleto/vazamento LGPD) registrando lições aprendidas. | Ata do exercício simulado e plano de melhorias do PRI. | GRC & Coord. de TI | **45 dias** |

---

⬅️ [Voltar para Auditoria Interna](./README.md) | 🏠 [Voltar ao Início do Portfólio](../README.md)