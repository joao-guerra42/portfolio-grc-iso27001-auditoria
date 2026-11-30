# 📋 Parecer Técnico de Revisão da Política de Segurança da Informação

**Documento Avaliado:** Política de Segurança da Informação (`PSI-IEH-001` — Versão 1.0, de 15/03/2021)  
**Instituição:** Instituto Educacional Horizonte  
**Área Avaliadora:** Governança, Riscos e Conformidade (GRC)  
**Referências Normativas:** ABNT NBR ISO/IEC 27001:2022, LGPD (Lei nº 13.709/2018), PCI-DSS v4.0 e NIST SP 800-63B  

---

## 1. Resumo Executivo

A revisão crítica da Política de Segurança da Informação ([`PSI-IEH-001 v1.0`](./PSI-IEH-001_v1_original.md)) avaliou **19 elementos estruturais** (cabeçalho de governança documental e 18 subcláusulas operacionais). O diagnóstico identificou **15 itens Não Conformes (78,9%)**, **4 itens Conformes com Ressalvas (21,1%)** e **nenhum item plenamente conforme (0,0%)** aos requisitos atuais de segurança da informação e privacidade.

O documento vigente foi publicado há mais de cinco anos sem ciclos periódicos de revisão, carece de aprovação da Alta Direção e valida práticas de alto risco operacional — como o uso de contas compartilhadas no balcão da secretaria, ausência de Autenticação Multifator (MFA), permissões de administrador local nos laboratórios, rede Wi-Fi plana e anotação física de dados de cartão de crédito. Essas lacunas sustentam diretamente os cinco riscos críticos e altos mapeados no [Registro de Risco](../01-gestao-de-riscos/registro_de_risco.md) (`RSK-001` a `RSK-005`), expondo a instituição à paralisação operacional, fraudes financeiras e sanções regulatórias.

**Recomendação:** Revogação imediata da versão 1.0 e publicação da [`PSI-IEH-001 v2.0`](./PSI-IEH-001_v2_revisada.md), acompanhada de plano de adequação técnica e coleta obrigatória de termos de ciência.

---

## 2. Matriz Consolidada de Avaliação

| Item / Cláusula | Tema Avaliado | Status de Conformidade | Vínculo (Risco / Norma) | Diagnóstico e Recomendação de Remediação |
| :--- | :--- | :---: | :--- | :--- |
| **Cabeçalho** | Governança e Ciclo de Revisão | **Não Conforme** | ISO 27001 (A.5.1) | Documento desatualizado (2021), assinado apenas pelo suporte técnico e sem periodicidade definida. Exigir aprovação da Diretoria (*Risk Owner*) e ciclo de revisão **anual** ou extraordinário. |
| **1. Objetivo** | Direcionamento Estratégico | **Não Conforme** | ISO 27001 (Cl. 5.2) | Redação genérica focada apenas no uso de computadores. Expandir para proteger a Confidencialidade, Integridade e Disponibilidade (CID) dos ativos, dados de alunos e operações financeiras. |
| **2. Escopo e Aplicação** | Abrangência de Públicos | **Não Conforme** | ISO 27001 (A.5.1, A.6.2) | Exclui formalmente docentes, estagiários e alunos, restringindo-os a avisos verbais. Estender a obrigatoriedade a todos os públicos mediante Termo de Ciência / Uso Aceitável. |
| **3.1** | Criação de Contas | **Não Conforme** | `RSK-004` \| ISO 27001 (A.5.16, A.5.18) | Solicitações verbais impedem trilha de auditoria. Exigir abertura de chamado formal em sistema ITSM com aprovação registrada do gestor da área. |
| **3.2** | Contas Compartilhadas | **Não Conforme** | `RSK-004` \| ISO 27001 (A.5.15, A.8.15) | Contas genéricas no balcão eliminam o não repúdio em operações financeiras. Proibir contas compartilhadas e instituir credenciais nominais e intransferíveis. |
| **3.3** | Política de Senhas e MFA | **Não Conforme** | `RSK-002` \| NIST SP 800-63B | Senha de 6 caracteres sem MFA expõe sistemas críticos a *phishing*, e a troca semestral forçada induz padrões fracos. Exigir mínimo de 12 caracteres, **MFA obrigatório** e troca apenas sob suspeita de comprometimento. |
| **3.4** | Privilégios nos Laboratórios | **Não Conforme** | `RSK-004` \| ISO 27001 (A.8.2) | Perfil de administrador local permite instalação de softwares não homologados ou maliciosos. Aplicar menor privilégio com contas restritas e instalação apenas via chamado aprovado pela TI. |
| **3.5** | Desligamentos | **Conforme com Ressalvas** | `RSK-004` \| ISO 27001 (A.6.5) | Prevê revogação, mas o termo *"assim que possível"* gera janela de exposição. Definir **SLA formal** (imediato em demissões involuntárias e até o fim do último expediente nos demais casos), priorizando o bloqueio antes da exclusão. |
| **4.1** | Softwares Legados | **Não Conforme** | `RSK-001` \| ISO 27001 (A.8.8) | Autoriza o uso irrestrito de sistemas descontinuados apenas com antivírus. Exigir inventário e plano de substituição; caso indispensável em laboratório, aplicar controles compensatórios (isolamento em VLAN, EDR e NGFW). |
| **4.2** | Gestão de Atualizações | **Não Conforme** | `RSK-001` \| ISO 27001 (A.8.8) | Delegar *patches* aos usuários ou apenas às férias escolares mantém falhas críticas abertas. Centralizar a gestão de *patches* na TI com janelas mensais e correção emergencial em até 72h para falhas críticas. |
| **5.1** | Rede Wi-Fi e Segmentação | **Não Conforme** | `RSK-003` \| ISO 27001 (A.8.22) \| PCI-DSS | Rede única mistura dispositivos pessoais de alunos aos terminais da secretaria e divulga senha em mural. Segmentar em VLANs isoladas (Administrativo/Financeiro, Servidores, Laboratórios e Wi-Fi Alunos/Visitantes). |
| **5.2** | Dispositivos Pessoais (BYOD) | **Conforme com Ressalvas** | `RSK-003` \| ISO 27001 (A.8.1) | Uso de dispositivos próprios é aceitável para aulas, mas não pode ocorrer na rede corporativa. Restringir dispositivos BYOD exclusivamente à VLAN segregada de alunos/visitantes. |
| **6.1** | Controle de Entrada Física | **Não Conforme** | `RSK-005` \| ISO 27001 (A.7.1, A.7.2) | Controle apenas visual e livre circulação de visitantes nos corredores. Implantar catracas eletrônicas na recepção, identificação formal de visitantes e revisão periódica de permissões físicas. |
| **6.2** | Chaves e Áreas Restritas | **Não Conforme** | `RSK-005` \| ISO 27001 (A.7.2, A.7.3) | Chaves da secretaria e sala de servidores penduradas na recepção anulam a proteção física. Substituir por fechaduras biométricas/RFID com registro de acesso e guarda controlada de chaves reservas. |
| **6.3** | Estações de Trabalho | **Não Conforme** | ISO 27001 (A.7.7) | Apenas minimizar a janela financeira expõe dados pessoais e financeiros a terceiros no balcão. Instituir Política de Mesa Limpa e Tela Limpa com bloqueio obrigatório (`Win + L`) e bloqueio automático por inatividade (3 min). |
| **7.1** | Pagamentos (Cartão e Boleto) | **Não Conforme** | PCI-DSS v4.0 \| `RSK-002` | Anotar número, validade e CVV do cartão em papel e descartar em lixo comum viola o PCI-DSS. Proibir terminantemente o registro manual de dados de cartão e adotar canais digitais alternativos homologados em caso de contingência. |
| **7.2** | Proteção e Retenção de Dados | **Não Conforme** | LGPD (Arts. 15 e 16) \| ISO 27001 (A.5.34) | Ausência de prazo de descarte viola o princípio da necessidade da LGPD. Criar Tabela de Temporalidade Documental conforme exigências do MEC/fiscais e utilizar fragmentadora de papel para descarte seguro. |
| **8.1** | Reporte de Incidentes | **Conforme com Ressalvas** | ISO 27001 (A.5.24, A.6.8) | O aviso verbal agiliza o atendimento inicial, mas falta registro formal para rastreabilidade e lições aprendidas. Tornar obrigatório o registro posterior em chamado ITSM com classificação de severidade. |
| **8.2** | Cumprimento e Sanções | **Conforme com Ressalvas** | ISO 27001 (A.6.4) | Redação passiva sem força normativa. Estabelecer caráter mandatório e previsão expressa de medidas disciplinares proporcionais em caso de descumprimento. |

---

⬅️ [Voltar para Políticas e Governança](./README.md) | ➡️ [Ver Política Revisada (v2.0)](./PSI-IEH-001_v2_revisada.md)