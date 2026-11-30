# 📜 Módulo 02 — Revisão de Política de Segurança da Informação

Este diretório documenta o ciclo de revisão crítica da **Política de Segurança da Informação (`PSI-IEH-001`)** do Instituto Educacional Horizonte, partindo da análise de conformidade da versão legada (`v1.0`, publicada em 2021) até a redação da nova versão (`v2.0`), estruturada para mitigar os riscos mapeados no [Módulo 01](../01-gestao-de-riscos/registro_de_risco.md).

---

## 📊 Indicadores da Revisão (`PSI-IEH-001 v1.0`)

Foram avaliados **19 elementos estruturais** (cabeçalho de governança documental e 18 subcláusulas operacionais) frente aos requisitos da **ABNT NBR ISO/IEC 27001:2022**, **LGPD**, **PCI-DSS v4.0** e **NIST SP 800-63B**:

| Status de Conformidade | Quantidade | Percentual | Impacto no Diagnóstico |
| :--- | :---: | :---: | :--- |
| **Não Conforme** | **15** | **78,9%** | Exposição direta a fraudes financeiras, vazamento de PII e falhas graves de controle de acesso. |
| **Conforme com Ressalvas** | **4** | **21,1%** | Controles parcialmente descritos, mas sem SLAs definidos, rastreabilidade ou força disciplinar. |
| **Conforme** | **0** | **0,0%** | Nenhuma cláusula atendia integralmente às boas práticas atuais. |
| **Total Avaliado** | **19** | **100%** | Revogação integral da `v1.0` e publicação da `v2.0`. |

---

## 🛠️ Principais Evoluções Introduzidas na `PSI-IEH-001 v2.0`

* **Governança e Escopo (`Cabeçalho`, `Seções 1 e 2`):** Aprovação formal pela Diretoria Executiva (*Risk Owner*), ciclo obrigatório de revisão anual e extensão da política a docentes horistas, estagiários e alunos mediante assinatura de Termos de Ciência e Uso Aceitável.
* **Identidades, MFA e Menor Privilégio (`Seção 3`):** Provisionamento e desligamento rastreáveis via ITSM com SLA rígido, proibição de contas compartilhadas no balcão da secretaria, senhas mínimas de 12 caracteres, **MFA obrigatório** (`RSK-002`) e matriz RBAC sem privilégios de administrador local nos laboratórios (`RSK-004`).
* **Ciclo de Vida de Software e Redes (`Seções 4 e 5`):** Janelas mensais de *patches* (72h para vulnerabilidades críticas), controles compensatórios obrigatórios (exceção formal, EDR e NGFW) para softwares *End-of-Life* (`RSK-001`) e segmentação lógica em 4 VLANs isoladas (`RSK-003`).
* **Segurança Física, LGPD e PCI-DSS (`Seções 6, 7 e 8`):** Catracas eletrônicas, fechaduras biométricas/RFID, Política de Mesa Limpa e Tela Limpa, proibição expressa de anotar dados de cartão em papel, Tabela de Temporalidade Documental com descarte em fragmentadora de corte cruzado e cláusula disciplinar.

---

## 📂 Arquivos deste Módulo

* [`PSI-IEH-001_v1_original.md`](./PSI-IEH-001_v1_original.md) — Documento original utilizado como linha de base da avaliação.
* [`parecer_revisao_psi.md`](./parecer_revisao_psi.md) — Matriz completa com a classificação individual dos 19 itens, referências normativas e recomendações técnicas.
* [`PSI-IEH-001_v2_revisada.md`](./PSI-IEH-001_v2_revisada.md) — Nova Política de Segurança da Informação pronta para aprovação executiva.

---

⬅️ [Módulo Anterior: 01 — Gestão de Riscos](../01-gestao-de-riscos/README.md) | ➡️ [Próximo Módulo: 03 — ISO 27001 Mini Gap Assessment](../03-iso27001-gap-assessment/README.md)
