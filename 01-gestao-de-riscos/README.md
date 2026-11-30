# 🎯 Módulo 01 — Gestão de Riscos Cibernéticos e Físicos

Este diretório apresenta a identificação, análise qualitativa/quantitativa e o plano de tratamento dos principais riscos cibernéticos e físicos do **Instituto Educacional Horizonte**, considerando sua operação **100% presencial**, o fluxo contínuo de alunos nos laboratórios e o processamento local de mensalidades via cartão de crédito (POS) e boleto bancário.

---

## 📊 Visão Visual da Matriz de Risco 5x5

![Matriz de Risco 5x5](../assets/matriz-risco-5x5.png)

> *Nota: Para visualizar as fórmulas dinâmicas de cálculo de score e criticidade, consulte a planilha [`Registro_de_Risco_Matriz_5x5.xlsx`](./Registro_de_Risco_Matriz_5x5.xlsx).*

---

## 📐 Metodologia e Critério de Priorização

Os riscos foram avaliados pela fórmula **Risco Inerente = Probabilidade (1 a 5) × Impacto (1 a 5)**:

* **Crítica (`20 a 25`):** Ação imediata obrigatória pela Alta Direção e TI.
* **Alta (`12 a 16`):** Remediação prioritária no curto prazo (30 a 60 dias).
* **Média (`6 a 9`):** Plano de mitigação no médio prazo (90 a 180 dias).
* **Baixa (`1 a 5`):** Monitoramento contínuo ou aceitação formal.

### Justificativa Técnica da Ordenação
A priorização considerou primeiramente os vetores com maior **raio de explosão (*blast radius*)** e potencial de paralisação simultânea da operação ou comprometimento em massa de dados pessoais (LGPD) e financeiros (PCI-DSS) — como softwares sem suporte (`RSK-001`), ausência de MFA (`RSK-002`) e rede plana (`RSK-003`). Na sequência, foram posicionadas as falhas de segregação de funções internas (`RSK-004`) e os controles de acesso físico localizado (`RSK-005`).

---

## 📋 Resumo dos Riscos Mapeados

| ID | Risco Identificado | Prob. | Imp. | Score | Prioridade | Estratégia | Proprietário |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RSK-001** | Uso de software legado sem suporte e sem atualizações de segurança | 5 | 5 | **25** | **Crítica** | Mitigar | Coordenador de TI |
| **RSK-002** | Ausência de Autenticação Multifator (MFA) em contas administrativas | 4 | 5 | **20** | **Crítica** | Mitigar | Coordenador de TI |
| **RSK-003** | Ausência de segmentação/segregação de rede no ambiente interno | 4 | 4 | **16** | **Alta** | Mitigar | Coordenador de TI |
| **RSK-004** | Concessão de privilégios excessivos (ausência de menor privilégio) | 4 | 4 | **16** | **Alta** | Mitigar | Gerente Administrativo |
| **RSK-005** | Controle de acesso físico insuficiente às áreas restritas | 3 | 4 | **12** | **Alta** | Mitigar | Gerente Administrativo |

* **Score Médio Inerente:** `17,8 / 25,0`
* **Distribuição:** `2 Críticos (40%)` | `3 Altos (60%)`

---

## 📂 Arquivos deste Módulo

* [`registro_de_risco.md`](./registro_de_risco.md) — Análise detalhada dos 7 atributos de cada risco (definição, impacto, probabilidade, controle existente, tratamento, proprietário e prioridade).
* [`Registro_de_Risco_Matriz_5x5.xlsx`](./Registro_de_Risco_Matriz_5x5.xlsx) — Planilha executiva contendo o inventário completo e o mapa de calor (*heatmap*) 5x5.

---

⬅️ [Voltar ao Início](../README.md) | ➡️ [Próximo Módulo: 02 — Políticas e Governança](../02-politicas-e-governanca/README.md)
