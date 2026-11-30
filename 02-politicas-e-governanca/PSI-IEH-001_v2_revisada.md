# POLÍTICA DE SEGURANÇA DA INFORMAÇÃO (PSI)

**Instituição:** Instituto Educacional Horizonte  
**Código:** PSI-IEH-001 | **Versão:** 2.0 | **Data de Vigência:** 26/11/2026  
**Proprietário (*Risk Owner*):** Diretoria Executiva e Comitê de Segurança da Informação  
**Elaboração:** Área de Governança, Riscos e Conformidade (GRC) e Coordenação de TI  
**Periodicidade de Revisão:** Anual (ou extraordinária mediante alterações relevantes de negócio/tecnologia)  
**Classificação:** Uso Interno  

> **Nota de Rastreabilidade (Portfólio GRC):** Esta versão substitui integralmente a [`PSI-IEH-001 v1.0`](./PSI-IEH-001_v1_original.md) após o diagnóstico documentado em [`parecer_revisao_psi.md`](./parecer_revisao_psi.md), estabelecendo controles alinhados à **ABNT NBR ISO/IEC 27001:2022**, **LGPD**, **PCI-DSS v4.0** e **NIST SP 800-63B** para mitigar os riscos [`RSK-001` a `RSK-005`](../01-gestao-de-riscos/registro_de_risco.md).

---

## 1. Objetivo

Estabelecer as diretrizes obrigatórias de governança, proteção de dados e segurança física e lógica do Instituto Educacional Horizonte, assegurando a **Confidencialidade, Integridade e Disponibilidade (CID)** das informações institucionais, dos dados pessoais de alunos, responsáveis e colaboradores, bem como a continuidade das aulas presenciais e das operações financeiras.

## 2. Escopo e Aplicação

Esta política aplica-se integralmente a todos os colaboradores administrativos, corpo docente (efetivos e horistas), estagiários, prestadores de serviço terceirizados, alunos e visitantes que acessem as dependências físicas ou os recursos tecnológicos da instituição.

* **2.1. Termo de Ciência:** Todos os colaboradores, docentes e estagiários devem assinar formalmente o Termo de Ciência e Responsabilidade no ato da admissão e nas revisões anuais desta política. Alunos devem aderir ao Termo de Uso Aceitável dos Laboratórios no ato da matrícula.

## 3. Controle de Acesso Lógico e Gestão de Identidades

* **3.1. Provisionamento Formal:** Todo pedido de criação, alteração ou revogação de acesso aos sistemas corporativos (ERP acadêmico/financeiro, e-mail e servidores) deve ser registrado formalmente via sistema de chamados (ITSM) e aprovado pelo gestor imediato da área.
* **3.2. Contas Individuais e Não Repúdio:** O acesso aos sistemas é pessoal, nominal e intransferível. É estritamente proibido o uso de contas compartilhadas ou o empréstimo de senhas no balcão da secretaria ou em qualquer outro setor ([`RSK-004`](../01-gestao-de-riscos/registro_de_risco.md)).
* **3.3. Requisitos de Autenticação e MFA:**
  * As senhas corporativas devem possuir no mínimo **12 caracteres**, combinando letras maiúsculas, minúsculas, números e símbolos especiais, sem reutilização das últimas 5 senhas.
  * Não será exigida troca periódica arbitrária, sendo obrigatória a redefinição imediata diante de qualquer indício de comprometimento ou incidente.
  * É **obrigatória a Autenticação Multifator (MFA)** via aplicativo autenticador ou token para todas as contas administrativas, financeiras, de coordenação e de suporte de TI ([`RSK-002`](../01-gestao-de-riscos/registro_de_risco.md)).
* **3.4. Princípio do Menor Privilégio:** Os perfis de acesso no ERP devem seguir matriz de segregação de funções (RBAC), restringindo permissões financeiras críticas (cancelamento de boletos, descontos e exportação em massa) apenas aos perfis autorizados. Nos laboratórios de informática, design e edição de vídeo, alunos e instrutores operam exclusivamente com contas padrão sem privilégios de administrador local; novas instalações de software devem ser solicitadas via ITSM com antecedência mínima de 72 horas para homologação da TI ([`RSK-004`](../01-gestao-de-riscos/registro_de_risco.md)).
* **3.5. Revogação por Desligamento:** O setor de Recursos Humanos deve notificar a TI formalmente via ITSM antes do encerramento do vínculo. Em desligamentos involuntários, o bloqueio das credenciais deve ocorrer **imediatamente** antes da comunicação ao colaborador; em desligamentos programados, o bloqueio deve ser concluído até o encerramento do último dia útil, preservando a conta desativada por 90 dias para fins de auditoria antes da exclusão.

## 4. Gestão de Ativos, Softwares e Atualizações

* **4.1. Ciclo de Vida de Software:** É proibido o uso de sistemas operacionais ou aplicativos sem suporte do fabricante (*End-of-Life*) nos ambientes administrativos e financeiros. Caso algum software legado seja estritamente indispensável para atividades pedagógicas nos laboratórios, sua operação dependerá de aprovação formal de exceção de risco pela Diretoria e aplicação obrigatória de controles compensatórios (isolamento em VLAN dedicada sem acesso à rede administrativa, solução EDR ativa e filtragem em firewall de próxima geração — NGFW) ([`RSK-001`](../01-gestao-de-riscos/registro_de_risco.md)).
* **4.2. Gestão de Vulnerabilidades e Atualizações:** A aplicação de correções (*patches*) de segurança nos sistemas operacionais e aplicativos é responsabilidade centralizada da equipe de TI, executada em janelas mensais de manutenção documentadas via ITSM. Vulnerabilidades classificadas como críticas devem ser remediadas em até **72 horas** após a disponibilização da correção pelo fabricante.

## 5. Segurança de Redes e Conectividade

* **5.1. Segmentação de Rede:** A infraestrutura lógica da instituição deve operar segmentada em redes virtuais (VLANs) isoladas por listas de controle de acesso (ACLs): `VLAN_Administrativo_Financeiro`, `VLAN_Servidores_Gestao`, `VLAN_Laboratorios` e `VLAN_WiFi_Alunos_Visitantes`. É bloqueada qualquer comunicação direta entre a rede de alunos/visitantes e os ativos internos da secretaria ou servidores ([`RSK-003`](../01-gestao-de-riscos/registro_de_risco.md)).
* **5.2. Dispositivos Pessoais (BYOD):** Notebooks, tablets e smartphones particulares de alunos, docentes e visitantes devem conectar-se exclusivamente à rede `VLAN_WiFi_Alunos_Visitantes` mediante autenticação individual (portal cativo ou credencial vinculada à matrícula/CPF), sendo vedada sua conexão às portas físicas de rede das salas administrativas e laboratórios.

## 6. Segurança Física e Ambiental

* **6.1. Controle de Acesso Perimetral:** O acesso às dependências internas da escola é controlado por catracas eletrônicas na recepção principal vinculadas ao cadastro ativo de alunos e colaboradores. Visitantes e responsáveis financeiros devem ser identificados com documento oficial, registrados no sistema da recepção (com horário de entrada e saída) e utilizar crachá de identificação visível durante toda a permanência ([`RSK-005`](../01-gestao-de-riscos/registro_de_risco.md)).
* **6.2. Áreas Restritas e Controle de Chaves:** O acesso à secretaria, à sala de equipamentos de rede/servidores e aos laboratórios (fora do horário de aula) é restrito a pessoal autorizado por meio de fechaduras eletrônicas (biometria ou crachá RFID) com registro de logs. Chaves físicas de contingência devem permanecer lacradas em cofre sob responsabilidade da Gerência Administrativa, sendo proibida sua exposição em quadros abertos.
* **6.3. Política de Mesa Limpa e Tela Limpa:** Colaboradores devem bloquear imediatamente suas estações de trabalho (`Win + L` ou `Ctrl + Cmd + Q`) sempre que se ausentarem do posto, além de configurar bloqueio automático de tela após **3 minutos** de inatividade. Documentos físicos contendo dados pessoais ou financeiros não devem permanecer expostos sobre os balcões de atendimento.

## 7. Operações Financeiras e Privacidade de Dados (PCI-DSS e LGPD)

* **7.1. Segurança em Pagamentos:** As transações por cartão de crédito devem ocorrer exclusivamente por meio de terminais POS homologados e criptografados, inspecionados diariamente pela equipe da secretaria contra adulterações físicas. **É terminantemente proibido anotar, fotografar ou armazenar números de cartão, datas de validade ou códigos de segurança (CVV) em papel, planilhas ou mensagens.** Em caso de indisponibilidade temporária do terminal físico, deve-se utilizar link de pagamento oficial do gateway homologado ou emissão de boleto bancário registrado.
* **7.2. Ciclo de Vida e Descarte de Dados Pessoais:** O tratamento de dados pessoais de alunos (incluindo menores de idade, mediante consentimento específico do responsável legal), docentes e colaboradores observa a Lei Geral de Proteção de Dados (LGPD). Os registros físicos e digitais devem seguir a **Tabela de Temporalidade Documental** da instituição (respeitando os prazos regulatórios do MEC e obrigações fiscais). Encerrado o prazo legal de retenção, registros digitais devem ser anonimizados ou eliminados de forma segura, e documentos em papel devem ser destruídos obrigatoriamente por meio de **fragmentadora de corte cruzado**.

## 8. Gestão de Incidentes e Disposições Finais

* **8.1. Notificação de Incidentes:** Qualquer suspeita de incidente de segurança (infecção por malware, phishing, perda de dispositivo, falha de controle físico ou vazamento de dados) deve ser comunicada imediatamente à equipe de TI/Segurança e registrada formalmente no sistema ITSM para triagem, contenção, investigação e eventual notificação à ANPD e aos titulares afetados, conforme a LGPD.
* **8.2. Cumprimento e Medidas Disciplinares:** O cumprimento desta política é obrigatório. Violações comprovadas sujeitam o infrator a medidas disciplinares proporcionais à gravidade do ocorrido — incluindo advertência formal, suspensão ou rescisão contratual por justa causa, além de desligamento acadêmico ou responsabilização civil e criminal nos termos da legislação vigente.

## 9. Controle de Versões

| Versão | Data | Autor / Área | Descrição das Alterações | Aprovação |
| :---: | :---: | :--- | :--- | :--- |
| **1.0** | 15/03/2021 | Suporte de TI | Emissão inicial do documento. | Coordenação de TI |
| **2.0** | 26/11/2026 | GRC & Segurança da Informação | Revisão integral: inclusão de ciclo anual, extensão de escopo, MFA, menor privilégio, segmentação de rede, controles físicos, conformidade LGPD/PCI-DSS e cláusula disciplinar. | Diretoria Executiva |

---

⬅️ [Voltar para Políticas e Governança](./README.md) | ⬅️ [Ver Parecer Técnico de Revisão](./parecer_revisao_psi.md)