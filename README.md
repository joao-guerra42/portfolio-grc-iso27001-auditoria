# 🛡️ Portfólio de GRC — Instituto Educacional Horizonte

Projeto prático de **Governança, Riscos e Conformidade (GRC)** simulando o ciclo completo de estruturação de segurança da informação, privacidade e auditoria interna em uma instituição de ensino presencial.

![Framework](https://img.shields.io/badge/Framework-ISO%2FIEC%2027001%3A2022-1B365D)
![Regulação](https://img.shields.io/badge/Privacidade-LGPD-2E7D32)
![Pagamentos](https://img.shields.io/badge/Pagamentos-PCI--DSS-B71C1C)
![Auditoria](https://img.shields.io/badge/Auditoria-ISO%2019011-0277BD)
![Nível](https://img.shields.io/badge/Nível-GRC%20Júnior-455A64)

---

## 🏢 Contexto de Negócio e Escopo

O **Instituto Educacional Horizonte** é uma instituição de ensino de médio porte com operação **100% presencial**, oferecendo cursos técnicos (Design, Informática e Edição de Vídeo) e idiomas (Inglês, Espanhol, Italiano e Francês).

* **Superfície Operacional:** Secretaria administrativa, laboratórios de informática/edição de alto desempenho, sala de servidores/rede local e rede Wi-Fi para alunos e docentes.
* **Processos Críticos:** Gestão acadêmica e financeira via ERP, cobrança de mensalidades via **cartão de crédito (POS)** e **boleto bancário**, além do tratamento contínuo de dados pessoais de alunos (incluindo menores de idade) e responsáveis financeiros.

---

## 📂 Estrutura e Entregáveis do Projeto

| Módulo | Entregável Principal | Descrição Técnica | Status |
| :--- | :--- | :--- | :---: |
| **01. Gestão de Riscos** | [Registro de Risco e Matriz 5x5](./01-gestao-de-riscos/README.md) | Identificação de 5 riscos cibernéticos e físicos (`RSK-001` a `RSK-005`), avaliação inerente, controles existentes e plano de mitigação. | ✅ Concluído |
| **02. Políticas e Governança** | [Revisão da PSI (v1.0 → v2.0)](./02-politicas-e-governanca/README.md) | Parecer técnico de conformidade sobre a política legada (19 itens avaliados) e redação da nova Política de Segurança da Informação. | ✅ Concluído |
| **03. Conformidade Normativa** | [ISO/IEC 27001:2022 Mini Gap Assessment](./03-iso27001-gap-assessment/README.md) | Diagnóstico *As-Is* vs. *To-Be* frente a 10 controles do Anexo A aplicáveis ao cenário educacional e financeiro, com roadmap de 180 dias. | ✅ Concluído |
| **04. Auditoria Interna** | [Relatório de Auditoria Interna](./04-auditoria-interna/README.md) | Auditoria de verificação de 90 dias (`AUD-IEH-2026-01`), evidências coletadas em campo, classificação ISO 19011 e plano CAPA. | ✅ Concluído |

---

## 📊 Principais Resultados e Indicadores

* **Análise de Riscos (`Módulo 01`):** Mapeados **5 riscos prioritários** (Score médio inerente de **17,8 / 25**), sendo **2 Críticos** (software legado e ausência de MFA) e **3 Altos** (rede plana, privilégios excessivos e controle de acesso físico).
* **Revisão de Política (`Módulo 02`):** Dos **19 requisitos** avaliados na `PSI-IEH-001 v1.0`, **78,9% (15 itens)** estavam *Não Conformes* e **21,1% (4 itens)** *Conformes com Ressalvas*, motivando a publicação da versão 2.0 alinhada à ISO 27001, LGPD e PCI-DSS.
* **Gap Assessment ISO 27001 (`Módulo 03`):** Avaliados **10 controles do Anexo A**, registrando **80% Não Conformes** e **20% Parcialmente Conformes**, com **maturidade média inicial de 1,2 / 3,0** e plano de remediação estruturado em 3 fases.
* **Auditoria Interna (`Módulo 04`):** Verificação após 90 dias sobre **9 evidências de campo**, identificando **3 Não Conformidades Maiores (33,3%)**, **3 Não Conformidades Menores (33,3%)**, **1 Oportunidade de Melhoria (11,1%)** e **2 Conformidades (22,2%)**, originando o Plano CAPA com reteste em 30 dias.

---

## 🧠 Frameworks e Referências Aplicadas

* **ABNT NBR ISO/IEC 27001:2022** — Sistema de Gestão de Segurança da Informação (SGSI) e Controles do Anexo A.
* **ABNT NBR ISO 19011** — Diretrizes para auditoria de sistemas de gestão e classificação de achados.
* **LGPD (Lei nº 13.709/2018)** — Ciclo de vida, retenção, descarte seguro e proteção de dados pessoais.
* **PCI-DSS v4.0** — Proteção de dados de portadores de cartão e segregação de ambiente de pagamento.
* **NIST SP 800-63B** — Diretrizes modernas de autenticação digital e gestão de credenciais.
