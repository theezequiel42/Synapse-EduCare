**SYNAPSE EDUCARE  ·  **Documento de Requisitos do Produto (PRD)  ·  v2.1  ·  CMAE Fraiburgo/SC

**SYNAPSE EDUCARE**

Documento de Requisitos do Produto

**PRD — Versão 2.1**

*CMAE — Centro Municipal de Atendimento Especializado Bruno Caldart Caetano da Silva · Fraiburgo/SC*

| **Campo** | **Valor** |
| --- | --- |
| Versão | 2.1 — Conformidade LGPD/ECA Digital ampliada + Mapeamento de Processos (Coordenação e Secretaria) |
| Data | Maio de 2026 |
| Autor | Ezequiel Antunes de Lima |
| Status | Em elaboração — aguardando respostas de profissionais clínicos do questionário de campo |
| Escopo | Requisitos de produto, independente de tecnologia ou infraestrutura |
| Município | Fraiburgo — SC |
| Vinculação | Secretaria Municipal de Educação, Cultura e Esportes |
| Base Legal Principal | Lei Municipal nº 2654/2024 · Instrução CME 001/2024 · LGPD (Lei 13.709/2018) · ECA Digital (Lei 15.211/2025) |
| Documento correlato | Especificação Técnica (documento separado — a ser elaborado) · Relatório de Impacto à Proteção de Dados (RIPD) — a ser elaborado |

**Este documento descreve O QUÊ o sistema deve fazer.**

*Decisões sobre COMO implementar estão registradas na Especificação Técnica.*

## **Histórico de Versões**

| **Versão** | **Data** | **Alterações principais** |
| --- | --- | --- |
| v2.0 | 2026 | Baseline technology-agnostic |
| v2.1 | Maio/2026 | Inclusão de requisitos derivados da LGPD (Encarregado de Dados, Painel de Direitos do Titular, RIPD, prazos de retenção, base legal por categoria de dado) e do ECA Digital (privacy by default, proibição de perfilamento de menores, revisão periódica das funcionalidades de IA). Inclusão de requisitos funcionais derivados do questionário de campo respondido pela Coordenadora de Educação Especial e Inclusiva e pela Secretária/Recepcionista: fluxo de confirmação de presença com a escola, upload de documentos na recepção, comprovante de agendamento em PDF, métricas obrigatórias do painel gerencial, correção automática da Escala Portage integrada ao sistema. Novas regras de negócio: RN19 a RN26. |

# **1. Visão e Contexto do Produto**

## **1.1 Declaração de Propósito**

O Synapse EduCare é um sistema de gestão multidisciplinar desenvolvido para o CMAE de Fraiburgo/SC. Seu propósito é integrar, em um único ambiente digital, todas as informações relevantes ao acompanhamento de crianças e adolescentes atendidos pelo Centro: dados cadastrais, histórico escolar, prontuário clínico multiprofissional, agenda de atendimentos, planos educacionais individualizados e indicadores gerenciais.

O sistema existe para eliminar a fragmentação de informações hoje espalhadas em papéis, planilhas e sistemas desconectados, oferecendo aos profissionais do CMAE e das escolas uma visão integral e longitudinal de cada aluno — desde o encaminhamento inicial até o encerramento do atendimento.

## **1.2 Problema Central**

| **Problema Atual** | **Impacto** | **Solução Esperada** |
| --- | --- | --- |
| Encaminhamentos feitos em papel ou por e-mail, sem rastreamento | Perda de solicitações, fila não gerenciável, ausência de protocolo | Formulário digital estruturado com protocolo automático e fila rastreável |
| Prontuários físicos dispersos, sem histórico integrado | Profissional atende sem contexto do histórico do aluno | Prontuário eletrônico unificado com linha do tempo multiprofissional |
| Ausência de controle formal de fila de espera | Fila gerida manualmente, sem critérios claros de prioridade | Módulo de regulação com ordem cronológica e critério de urgência justificada |
| Sem alertas automáticos de reavaliação, frequência ou vencimento de planos | Alunos perdem atendimento por omissão administrativa | Alertas automáticos por evento: faltas, semestres, vencimento de período |
| Dados epidemiológicos indisponíveis para a gestão | Impossibilidade de planejar a rede com base em evidências | Painel de indicadores em tempo real com filtros por escola, período e especialidade |
| PEI e planos de AEE elaborados manualmente, sem versionamento | Revisões perdidas, responsabilidade difusa, sem aprovação registrada | Templates digitais integrados ao prontuário com aprovação eletrônica do responsável |
| Produção clínica não mensurada formalmente | Impossibilidade de prestar contas à Secretaria ou ao INEP | Relatórios exportáveis de produção, fila, diagnósticos e encaminhamentos |
| Integração inexistente com o sistema educacional municipal | Dados do aluno precisam ser digitados manualmente em dois sistemas | Importação/sincronização com o Educar Web (Abase Sistemas — CT25PMF99) |
| Comunicação manual de agendamento entre Secretaria e escolas via telefone e WhatsApp, com escolas que não respondem | Coordenação e Secretaria gastam horas insistindo para que escolas confirmem presença das famílias | Fluxo digital de confirmação de presença pela Escola, com notificação automática e alerta para a Secretaria em caso de não confirmação |
| Documentos do aluno (RG, certidão, laudos) fotografados na recepção e armazenados em pastas no Google Drive | Risco de extravio, sem controle de acesso, sem registro de quem subiu o documento | Upload estruturado de documentos na recepção, com tipagem do documento, registro do operador e controle de acesso por perfil |
| Coordenação faz contagem manual de alunos agendados, atendidos e faltosos para extrair indicadores | Tempo gasto contando dados antes de poder analisá-los; risco de erro na contagem | Painel gerencial com métricas pré-calculadas em tempo real, com filtros por período, especialidade e escola |
| Correção da Escala Portage feita em ferramenta auxiliar isolada do prontuário | Resultado da correção não fica vinculado ao histórico do aluno; necessidade de manter duas ferramentas | Correção da Portage integrada ao módulo de fila, com resultado vinculado automaticamente ao prontuário |

## **1.3 Contexto Institucional**

### **CMAE — Centro Municipal de Atendimento Especializado**

- Nome oficial: CMAE Bruno Caldart Caetano da Silva

- Endereço: Av. Adalberto Schimidt Burda nº 100, bairro São José, Fraiburgo/SC

- Vinculação: Secretaria Municipal de Educação, Cultura e Esportes

- Criado pela Lei Municipal nº 2654/2024 e regulamentado pela Instrução CME 001/2024

- Atende alunos da Educação Infantil e Ensino Fundamental das redes públicas municipais

- Foco: Educação Especial e Inclusiva

### **Ecossistema Educacional Municipal**

- O município possui contrato ativo com a Abase Sistemas e Soluções Ltda (CT25PMF99, Pregão Eletrônico 0025/2025) para o Sistema de Gestão Educacional Educar Web

- Vigência do contrato Abase: 60 meses a partir de setembro de 2025 (até 2030)

- O contrato Abase prevê explicitamente (Cláusula 7.1-i) a obrigação de disponibilizar APIs/Web Services e documentação técnica para integração com sistemas indicados pela Prefeitura — sem custo adicional

- A rede municipal conta com aproximadamente 30 estabelecimentos de ensino

- O sistema Educar Web cobre: matrículas, enturmação, frequência, notas, transporte, alimentação escolar e fila de vagas da Educação Infantil

## **1.4 Escopo do Sistema**

### **Dentro do escopo — v1.0**

- Gestão de todos os atendimentos realizados no CMAE

- Gestão de atendimentos realizados nas escolas por profissionais vinculados ao CMAE (psicopedagogas, professoras de AEE Fundamental, reforço escolar)

- Fluxo completo: encaminhamento → fila → triagem → avaliação → atendimento → encerramento

- Prontuário eletrônico multiprofissional com controle de acesso por perfil

- PEI, Plano AEE e Plano de Estimulação Precoce

- Agenda centralizada de todos os profissionais

- Fluxo de confirmação de presença pela Escola encaminhante

- Upload estruturado de documentos do aluno na recepção (RG, certidão, laudos, carteira de saúde)

- Painel gerencial e relatórios exportáveis

- Importação de dados do Educar Web (via CSV — Nível 1 de integração)

- Portal do Responsável com Painel de Direitos do Titular (LGPD)

- Canal público do Encarregado de Dados (DPO) do Município

- Conformidade com LGPD, ECA Digital e legislação educacional municipal

### **Fora do escopo — v1.0**

- Integração via API em tempo real com o Educar Web (prevista para Fase 2, após solicitação formal à Abase)

- Aplicativo móvel nativo (iOS/Android)

- Gestão financeira, folha de pagamento ou controle de estoque

- Atendimentos externos à rede pública municipal de Fraiburgo

- Módulo de inteligência artificial assistiva (previsto para Fase 2)

- Mensageria interna entre profissionais (a ser avaliada após questionário de campo com profissionais clínicos)

# **2. Usuários do Sistema**

## **2.1 Perfis de Acesso**

| **Perfil** | **Descrição** | **Exemplos de Usuários** | **Origem da Credencial** |
| --- | --- | --- | --- |
| Administrador | Acesso total ao sistema: configurações, gestão de usuários, auditoria, importação de dados em lote e relatórios completos | Coordenadora de Educação Especial, Diretora do CMAE | Provisionado manualmente pelo próprio sistema |
| Profissional Clínico | Acesso ao prontuário completo do aluno, registro de evoluções, avaliações, planos e documentos clínicos. Visibilidade restrita aos alunos sob seus cuidados ou da própria especialidade | Psicóloga, Fonoaudióloga, Psicopedagoga, Psiquiatra, Terapeuta Ocupacional, Educador Físico/Psicomotricista, Assistente Social, Professor AEE, Professora Estimulação Precoce | E-mail institucional da rede municipal |
| Secretário(a) / Recepção | Gestão da agenda, cadastro básico do aluno, fila de espera, emissão de protocolos, upload de documentos na recepção e comunicação com famílias. Dados clínicos são bloqueados ou apresentados de forma redigida | Agente Administrativo Escolar do CMAE | E-mail institucional da rede municipal |
| Escola Parceira | Visualização limitada ao progresso pedagógico compartilhado do aluno vinculado à sua unidade. Sem acesso a dados clínicos. Preenchimento de formulários de encaminhamento e confirmação de presença em agendamentos | Diretores, Coordenadores Pedagógicos, Professores das escolas municipais | E-mail institucional da rede municipal |
| Responsável / Família | Acesso restrito aos dados do próprio dependente: documentos compartilhados, agenda de atendimentos, relatórios liberados pelo profissional e Painel de Direitos do Titular (LGPD) | Pais, mães, tutores legais dos alunos atendidos | Cadastro via CPF com validação pelo CMAE |

## **2.2 Matriz de Permissões**

| **Recurso / Funcionalidade** | **Admin** | **Profissional** | **Secretário(a)** | **Escola** | **Família** |
| --- | --- | --- | --- | --- | --- |
| Cadastro geral do aluno | CRUD | Leitura + Escrita | Leitura + Escrita limitada | Leitura básica | Leitura (filho) |
| Ficha de saúde e CID | CRUD | CRUD | 🔒 Bloqueado | 🔒 Bloqueado | Leitura (filho) |
| Evoluções de sessão | CRUD | CRUD | 🔒 Bloqueado | 🔒 Bloqueado | Leitura (filho) |
| Avaliações formais | CRUD | CRUD | 🔒 Bloqueado | 🔒 Bloqueado | Leitura (filho) |
| Documentos e laudos | CRUD | CRUD | Criação (recepção) ² | Condicional ¹ | Condicional ¹ |
| PEI / Planos AEE / Estimulação Precoce | CRUD | CRUD | 🔒 Bloqueado | Leitura | Leitura (filho) |
| Agenda de atendimentos | CRUD | CRUD | CRUD | Leitura + Confirmação de presença | Leitura (filho) |
| Fila de espera | CRUD | Leitura | CRUD | 🔒 Bloqueado | 🔒 Bloqueado |
| Formulário de encaminhamento | CRUD | Leitura | Leitura | Criação | 🔒 Bloqueado |
| Relatórios gerenciais | Acesso total | Própria especialidade | Limitado | 🔒 Bloqueado | 🔒 Bloqueado |
| Painel de indicadores | Acesso total | Própria especialidade | Visão administrativa ³ | 🔒 Bloqueado | 🔒 Bloqueado |
| Gestão de usuários e perfis | CRUD | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado |
| Importação de dados (Educar Web) | CRUD | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado |
| Logs de auditoria | Leitura | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado | 🔒 Bloqueado |
| Solicitação de Auxiliar Educacional | CRUD | Criação + Leitura | Leitura | Criação | 🔒 Bloqueado |
| Painel de Direitos do Titular (LGPD) | Leitura (operacional) | 🔒 Bloqueado | Leitura (operacional) | 🔒 Bloqueado | Acesso pleno (próprio/dependente) |
| Termo de Consentimento (LGPD) | Leitura | Leitura | Leitura | 🔒 Bloqueado | Aceite e revogação |

¹ Condicional: apenas documentos explicitamente marcados como visíveis ao destinatário pelo profissional responsável.
² Secretaria pode fazer upload de documentos administrativos e civis (RG, certidão, comprovantes) na recepção, mas não tem acesso a laudos clínicos depois de marcados como dado clínico pelo profissional.
³ Visão administrativa: indicadores de fila, agendamentos, comparecimento, sem acesso a indicadores clínicos por aluno.

## **2.3 Princípios de Controle de Acesso**

- **Autenticação obrigatória: **nenhuma página ou dado é acessível sem login válido

- **Princípio do mínimo privilégio: **cada perfil acessa apenas o necessário para sua função

- **Privacy by default (ECA Digital, Art. 7º): **o sistema opera, em todas as configurações padrão, com o nível máximo de proteção de dados disponível. Qualquer redução de proteção (compartilhamento adicional, ampliação de visibilidade, novas finalidades de uso) deve ser ação explícita do Administrador, registrada em log de auditoria, e jamais o estado padrão do sistema

- **Isolamento clínico: **dados de saúde são segregados dos dados administrativos, com controle de acesso independente

- **Redação automática: **campos clínicos sensíveis são ocultados ou apresentados com aviso visual para perfis não autorizados — sem necessidade de ação do profissional

- **Rastreabilidade: **todo acesso a dados clínicos é registrado em log de auditoria imutável com identificação do usuário, data, hora e dado acessado

- **Consentimento registrado: **responsáveis legais têm aceite eletrônico registrado tanto para o tratamento de dados (LGPD Art. 14) quanto para cada plano que exige aprovação (PEI, Termo de Compromisso AEE)

# **3. Fluxos Principais do Sistema**

## **3.1 Fluxo Macro de Atendimento**

O fluxo abaixo descreve a jornada completa de um aluno no CMAE, desde a identificação da necessidade na escola até o encerramento do atendimento. Todos os módulos do sistema devem suportar e registrar cada etapa deste fluxo.

| **Etapa** | **Responsável** | **O Sistema Deve** | **Resultado Esperado** |
| --- | --- | --- | --- |
| 1. Identificação da necessidade | Professor + Coordenador Pedagógico da escola | Disponibilizar formulário digital de encaminhamento acessível pela Escola Parceira | Solicitação de encaminhamento registrada com dados do aluno e da escola |
| 2. Preenchimento do formulário | Diretor ou Coordenador Pedagógico (com o professor) | Apresentar formulário estruturado adequado à faixa etária do aluno (Escala Portage para 0-5 anos; formulário de dificuldades de aprendizagem para EF). Exigir anexo de autorização dos pais | Formulário completo enviado com dados clínicos iniciais e autorização dos responsáveis |
| 3. Protocolo automático | Sistema | Gerar e enviar protocolo com número, data e status da solicitação para a escola | Escola recebe confirmação de recebimento com número de protocolo rastreável |
| 4. Entrada na fila de espera | Secretaria do CMAE | Incluir o aluno na fila cronológica com possibilidade de marcação de urgência justificada. Para alunos 0-5 anos, calcular automaticamente o resultado da Escala Portage e anexar ao registro da fila | Aluno posicionado na fila com data de entrada registrada e (se aplicável) resultado da Portage calculado |
| 5. Triagem multidisciplinar | Equipe do CMAE | Registrar o resultado da triagem, indicar especialidades necessárias e agendar avaliação | Aluno direcionado para as especialidades adequadas com agenda criada |
| 6. Recepção do aluno e digitalização de documentos | Secretaria do CMAE | Permitir, no primeiro comparecimento, a captura ou upload de documentos do aluno: RG, certidão de nascimento, carteira de saúde/vacinação, laudos preexistentes. Vincular ao prontuário com tipo, data e usuário | Documentos digitalizados e vinculados ao prontuário do aluno, acessíveis aos profissionais clínicos a partir da avaliação |
| 7. Avaliação formal | Profissional clínico | Registrar avaliação completa no prontuário com formulário específico da especialidade. Gerar relatório de devolutiva | Avaliação salva no prontuário; relatório disponível para escola e família |
| 8. Devolutiva | Profissional clínico + Coordenação | Registrar a devolutiva realizada com pais e escola encaminhante | Devolutiva documentada com data, participantes e encaminhamentos definidos |
| 9. Matrícula no atendimento | Secretaria + Profissional | Registrar matrícula no CMAE, definir especialidade(s), frequência e profissional responsável. Gerar Termo de Compromisso para assinatura dos pais | Aluno matriculado no atendimento com termo assinado registrado |
| 10. Atendimento contínuo | Profissional clínico | Registrar evolução de cada sessão. Alertar sobre faltas, vencimento de períodos e prazo de reavaliação semestral | Prontuário atualizado a cada sessão com indicador de progresso |
| 11. PEI / Plano AEE | Profissional + Professor AEE | Disponibilizar template de PEI/Plano AEE com metas por área. Exigir aprovação eletrônica do responsável antes de finalizar | Plano aprovado, vigente e vinculado ao prontuário do aluno |
| 12. Reavaliação semestral | Profissional responsável | Alertar automaticamente 30 dias antes do vencimento. Disponibilizar template de Parecer Descritivo | Parecer semestral registrado com indicação de permanência ou avanço |
| 13. Encerramento | Profissional + Coordenação | Registrar motivo do encerramento (alta, desligamento por frequência, transferência, conclusão). Emitir histórico do aluno se necessário | Atendimento encerrado com registro formal e histórico disponível para arquivo |

## **3.2 Fluxo de Encaminhamento — Regras**

- Todo encaminhamento deve ser feito exclusivamente através do formulário digital — não é aceito encaminhamento verbal, por e-mail ou papel

- O formulário deve ser preenchido obrigatoriamente pelo Diretor ou Coordenador Pedagógico em conjunto com o professor

- A autorização escrita dos pais/responsáveis é pré-requisito para submissão do formulário — o sistema deve bloquear o envio sem esse anexo

- O sistema deve selecionar automaticamente o formulário correto com base na data de nascimento do aluno (Portage 0 a 5; formulário EF para 6 anos ou mais)

- Laudos prévios de outros profissionais devem ser anexáveis (PDF) ao formulário de encaminhamento

- O protocolo gerado automaticamente deve conter: número único, data, horário e nome do aluno — e ser enviado à escola encaminhante

## **3.3 Fluxo de Fila de Espera — Regras**

- A fila é única e global, mas filtrável por: escola de origem, faixa etária, etapa (Educação Infantil / Ensino Fundamental) e especialidade demandada

- A ordem padrão é cronológica (data do encaminhamento)

- Um aluno pode ter sua posição alterada por critério de urgência, que deve ser justificado por escrito e registrado no sistema

- O sistema deve exibir em tempo real: total de alunos na fila, tempo médio de espera por especialidade e demanda reprimida por escola

- Alunos na fila devem poder ser consultados por famílias via número de protocolo, sem necessidade de login

- Para alunos de 0-5 anos, o sistema deve calcular automaticamente o resultado da Escala Portage no momento da submissão do encaminhamento, dispensando a correção manual em ferramenta auxiliar

## **3.4 Fluxo de Confirmação de Presença pela Escola** *(novo na v2.1)*

Este fluxo elimina o ciclo manual de ligações, e-mails e mensagens de WhatsApp que hoje a Secretaria utiliza para confirmar com cada escola o comparecimento do aluno ao atendimento.

| **Etapa** | **Responsável** | **O Sistema Deve** | **Resultado Esperado** |
| --- | --- | --- | --- |
| 1. Agendamento criado | Secretaria do CMAE | Disparar notificação automática à escola encaminhante contendo: data, horário, profissional, especialidade, link de confirmação | Escola recebe notificação no sistema (perfil Escola Parceira) e por e-mail institucional |
| 2. Comunicação interna na escola | Escola encaminhante | Permitir que a escola registre a comunicação realizada com a família (data, meio, status: aguardando resposta / confirmada / recusada) | Status da comunicação visível à Secretaria do CMAE em tempo real |
| 3. Confirmação de presença | Escola encaminhante | Permitir que a escola confirme presença do aluno até o prazo de **48 horas** antes do horário do atendimento (prazo configurável pelo Administrador) | Agendamento muda para status Confirmado |
| 4. Alerta de não confirmação | Sistema | Caso a escola não tenha confirmado até o prazo configurado, gerar alerta automático na agenda da Secretaria, com identificação da escola omissa | Secretaria recebe lista priorizada de agendamentos sem confirmação para ação manual |
| 5. Registro de comparecimento | Secretaria/Profissional | No momento do atendimento, registrar status final: Compareceu / Falta justificada / Falta não justificada | Status atualizado no agendamento, alimentando RN05 (3 faltas → desligamento) |

### Regras do Fluxo de Confirmação

- A escola encaminhante recebe notificação de cada novo agendamento de aluno vinculado à sua unidade

- O prazo de confirmação deve ser configurável globalmente pelo Administrador (default: 48 horas antes do atendimento)

- A não confirmação pela escola **não cancela o agendamento** — apenas alerta a Secretaria para ação manual

- Toda comunicação entre Secretaria e Escola sobre confirmação de presença deve ficar registrada no sistema (substituindo o uso de WhatsApp para esse fim)

- O sistema não substitui o WhatsApp institucional para outros fins (registros informais de conversa com famílias permanecem fora do escopo da v1.0), mas a confirmação formal de presença deve ocorrer obrigatoriamente no sistema

# **4. Módulos Funcionais**

Cada módulo é descrito em termos de O QUÊ o sistema deve fazer. Detalhes de implementação são registrados na Especificação Técnica.

## **M1 — Cadastro Unificado de Pessoas**

Registro central de todas as pessoas físicas do sistema. Uma mesma pessoa (identificada pelo CPF) pode acumular múltiplos papéis simultaneamente: aluno, profissional e/ou responsável. O sistema nunca deve criar dois registros para o mesmo CPF.

### **M1.1 — Dados do Aluno**

| **Grupo de Dados** | **Campos Obrigatórios** | **Campos Opcionais** |
| --- | --- | --- |
| Identificação | Nome completo, CPF, Data de nascimento, Gênero | Nome social, Foto |
| Contato e Endereço | Telefone principal, Endereço completo | E-mails, telefones adicionais, preferência de contato |
| Documentação Civil | — | RG, Certidão de nascimento, Título eleitoral |
| Dados Educacionais | Escola de origem, Turma, Turno, Data de entrada no CMAE, Origem do encaminhamento | Código INEP, NIS, Código do CadÚnico Municipal, Matrícula Educar Web |
| Contexto Social | — | Etnia (INEP), Recebe auxílio (tipo), Flag de deficiência, Auxiliar educacional (status e histórico) |
| Vínculo Escolar Histórico | — | Lista de escolas frequentadas, turmas, anos letivos, informações de repetência, reforço escolar |

### **M1.2 — Dados Clínicos (acesso restrito — LGPD)**

| **Grupo de Dados** | **Campos** |
| --- | --- |
| Saúde Geral | Tipo sanguíneo, Peso, Altura, Alergias (com gravidade), Medicamentos em uso contínuo |
| Diagnósticos | CID-10/11, descrição, profissional que confirmou, data, se é diagnóstico primário ou secundário |
| Deficiências | Tipo (conforme categorias do Censo Escolar INEP/MEC), descrição complementar |
| Histórico Clínico | Anamnese em texto livre, histórico gestacional, marcos do desenvolvimento |
| Documentos clínicos | Repositório de laudos e receitas em PDF vinculados ao prontuário |

### **M1.3 — Responsáveis e Vínculos Familiares**

- Cada aluno deve ter pelo menos um responsável cadastrado e vinculado

- Um responsável pode ser vinculado a múltiplos alunos (irmãos) com um único cadastro

- O vínculo deve registrar: grau de parentesco, se é responsável legal, se está autorizado a buscar o aluno, se é contato de emergência

- O cadastro do responsável deve incluir: composição familiar, faixa de renda e escolaridade (para uso do Serviço Social)

- Somente profissionais podem criar e editar vínculos de responsabilidade

### **M1.4 — Dados dos Profissionais**

- Especialidade (ver lista completa na Seção 5)

- Número de registro profissional (CRP, CRFa, CRESS, COFFITO, CREF, etc.) e conselho

- E-mail institucional (imutável após criação)

- Perfil de acesso no sistema

- Data de vínculo com o CMAE

### **M1.5 — Importação de Dados do Educar Web**

- O sistema deve aceitar importação via arquivo CSV exportado do Educar Web

- A importação deve mapear automaticamente os campos do Educar Web para o cadastro do Synapse

- O sistema deve validar integridade antes de persistir: CPF duplicado, escola inexistente, campos obrigatórios ausentes

- Após a importação, deve ser gerado um relatório de sucessos, erros e registros ignorados

- A importação nunca deve sobrescrever dados clínicos já existentes no prontuário

- Suporte a lotes de pelo menos 10.000 registros por importação

- Nível 2 de integração (leitura direta via banco de dados) e Nível 3 (API REST da Abase) são previstos para Fase 2, após documentação técnica solicitada formalmente conforme Cláusula 7.1-i do CT25PMF99

### **M1.6 — Upload de Documentos na Recepção** *(novo na v2.1)*

Funcionalidade dedicada à Secretaria/Recepção para capturar, classificar e vincular ao aluno os documentos apresentados no momento da chegada ao CMAE.

- A Secretaria/Recepção deve poder fazer upload de documentos diretamente vinculados ao aluno, com tipagem obrigatória do documento

- Tipos de documento suportados na recepção:

  - RG / Registro de Nascimento

  - Certidão de Nascimento

  - Carteira de Vacinação

  - Carteira de Saúde / Cartão SUS

  - Laudo Externo (médico, neurológico, psicológico)

  - Comprovante de Residência

  - Autorização dos Responsáveis

  - Outro (texto livre obrigatório descrevendo o tipo)

- Cada upload deve registrar: tipo, data, usuário que realizou o upload, observação opcional

- O sistema deve suportar upload por arquivo (PDF, JPG, PNG) e captura direta via câmera do dispositivo (tablet ou celular)

- Documentos administrativos e civis (RG, certidão, comprovante de residência) ficam visíveis ao perfil Secretaria

- Documentos clínicos (laudos médicos, carteira de saúde com informações sensíveis) devem ser marcados pelo profissional clínico em revisão posterior, momento em que migram para o repositório de documentos clínicos restritos

- O upload na recepção **não substitui** a anamnese clínica nem a avaliação profissional — é apenas digitalização e organização documental

- A capacidade de fazer upload na recepção **não dá à Secretaria acesso ao conteúdo clínico** dos documentos: imagens de laudos podem ser anexadas, mas o conteúdo só é interpretado/usado pelo profissional clínico

## **M2 — Fila de Espera e Regulação**

Módulo que controla a entrada, posição, priorização e saída dos alunos da fila de espera, desde o recebimento do encaminhamento até o início do atendimento.

### **Funcionalidades**

- Visualização da fila em tempo real, filtrada por escola, etapa, faixa etária e especialidade

- Indicador de demanda reprimida por especialidade e por escola de origem

- Cálculo e exibição da média de tempo de espera por especialidade

- Alteração de posição por urgência com campo de justificativa obrigatório e registro do usuário que autorizou

- Consulta pública por número de protocolo (sem necessidade de login da família)

- Exportação da fila em relatório (PDF ou planilha)

- Rastreamento de encaminhamentos externos (para serviços fora do CMAE): registro, prazo esperado de retorno e alerta automático se não houver retorno no prazo configurado

- **Correção automática da Escala Portage:** o sistema deve calcular automaticamente o resultado da Portage no momento do encaminhamento, exibindo: áreas avaliadas, marcos alcançados, marcos pendentes, idade do desenvolvimento estimada por área e comparação com idade cronológica. Esta funcionalidade substitui a ferramenta de correção atualmente em uso pela Coordenação

### **Formulários de Encaminhamento — Escala Portage (Educação Infantil 0–5 anos)**

Para alunos de 0 a 5 anos, o formulário de encaminhamento inclui o preenchimento digital da Escala Portage, instrumento baseado no Inventário Operacionalizado Portage para avaliação do desenvolvimento infantil. O sistema deve apresentar automaticamente o formulário correto com base na data de nascimento do aluno.

| **Formulário** | **Faixa Etária** | **Áreas Avaliadas (5 áreas em todos)** |
| --- | --- | --- |
| Portage 0 | 0 a 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |
| Portage 1 | 1 ano a 1 ano 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |
| Portage 2 | 2 anos a 2 anos 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |
| Portage 3 | 3 anos a 3 anos 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |
| Portage 4 | 4 anos a 4 anos 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |
| Portage 5 | 5 anos a 5 anos 11 meses e 29 dias | Socialização · Linguagem · Autocuidados · Cognição · Desenvolvimento Motor |

Cada item da Escala Portage deve ter três opções de resposta: Sim (alcançou) | Às vezes | Não (ainda não alcançou). As respostas devem ser armazenadas de forma estruturada para compor o histórico de desenvolvimento e permitir comparação em reavaliações futuras. O sistema deve calcular automaticamente o resultado da avaliação (substituindo a ferramenta auxiliar usada hoje pela Coordenação) e gerar visualização gráfica do perfil de desenvolvimento por área.

Para alunos do Ensino Fundamental (6 anos ou mais), o formulário de encaminhamento deve capturar: descrição da queixa, área(s) de dificuldade, histórico de atendimentos anteriores, comportamento em sala e desempenho acadêmico geral. O detalhamento deste formulário será finalizado após as respostas do questionário de campo com os profissionais do CMAE.

## **M3 — Agenda de Atendimentos**

Calendário centralizado de todos os profissionais do CMAE e das escolas vinculadas, com suporte a agendamento individual e recorrente.

### **Tipos de Atendimento**

| **Tipo** | **Descrição** |
| --- | --- |
| Triagem | Avaliação inicial para determinar as necessidades do aluno e as especialidades indicadas |
| Avaliação Formal | Avaliação completa por especialidade, com registro no prontuário e geração de relatório |
| Atendimento Contínuo | Sessões regulares de intervenção após avaliação e matrícula no CMAE |
| AEE — Infantil | Atendimento Educacional Especializado para crianças de 4 a 6 anos na sala de recursos |
| AEE — Fundamental | Atendimento Educacional Especializado para alunos do Ensino Fundamental |
| Estimulação Precoce | Atendimento de 0 a 3 anos para crianças com risco neurológico ou atraso no desenvolvimento |
| Devolutiva | Reunião com a família e/ou escola para apresentação dos resultados da avaliação |
| Reunião com Família | Orientação parental e acompanhamento do responsável fora da sessão com o aluno |

### **Funcionalidades da Agenda**

- Visualização por profissional, especialidade, escola de origem do aluno ou data

- Status do agendamento: Agendado → Notificado à Escola → Confirmado → Concluído / Cancelado / Falta

- Suporte a recorrência semanal e quinzenal

- Emissão automática de protocolo de agendamento com data, horário, local e profissional responsável

- Controle de disponibilidade por profissional e local de atendimento

- Geração de cronograma por profissional e por unidade escolar

- Ao concluir um atendimento, o sistema deve criar automaticamente o vínculo com a sessão registrada no prontuário

- Alerta automático após 2 faltas consecutivas; desligamento sugerido após 3 faltas (RN05)

- Controle de limite de alunos por turma AEE: máximo 3 alunos (deficiência visual/auditiva/intelectual/altas habilidades) ou 1 aluno (deficiência múltipla/TGD) (RN08)

### **M3.1 — Comprovante de Agendamento em PDF** *(novo na v2.1)*

- O sistema deve gerar automaticamente um comprovante de agendamento em PDF a cada novo agendamento criado

- O comprovante deve conter: nome do aluno, data e horário do atendimento, profissional responsável, especialidade, local (CMAE ou escola), instruções de preparação (se houver), prazo e canal de confirmação pela escola, número de protocolo

- O comprovante deve poder ser baixado diretamente pela Secretaria, ou enviado por e-mail institucional para a escola encaminhante diretamente do sistema

- Cabeçalho oficial: identificação da Secretaria Municipal de Educação, Cultura e Esportes e do CMAE

### **M3.2 — Fluxo de Confirmação de Presença pela Escola** *(novo na v2.1)*

Funcionalidade que implementa o Fluxo 3.4. Comportamento detalhado:

- Ao criar ou alterar um agendamento, o sistema dispara notificação automática à escola encaminhante (perfil Escola Parceira) e e-mail institucional

- A escola pode confirmar a presença diretamente no sistema com um clique, dentro do prazo configurado (default: 48 horas antes do atendimento)

- A escola pode também marcar o status como "Família comunicada — aguardando retorno" ou "Família não localizada", para que a Secretaria tenha visibilidade do esforço de comunicação

- Se a escola não confirmar no prazo, o sistema alerta a Secretaria na agenda do dia seguinte, com lista priorizada de agendamentos pendentes

- O histórico de cada confirmação (data, horário, usuário, status) fica registrado no agendamento

- Ao final do dia do atendimento, o sistema solicita ao profissional ou à Secretaria que registre o status final (Compareceu / Falta justificada / Falta não justificada), alimentando o contador de RN05

## **M4 — Prontuário Eletrônico Multiprofissional**

Núcleo do sistema. Centraliza toda a informação clínica, pedagógica e social do aluno ao longo de sua trajetória no CMAE. O prontuário é organizado em abas para facilitar a navegação de cada perfil profissional.

### **Estrutura do Prontuário — Abas**

| **Aba** | **Conteúdo** | **Quem Acessa** |
| --- | --- | --- |
| Perfil | Dados gerais, responsáveis, escola de origem, histórico de encaminhamentos, alertas ativos de diagnóstico. Dados clínicos são redigidos automaticamente para perfis não autorizados | Todos (com restrições por perfil) |
| Linha do Tempo | Feed cronológico unificado de sessões, avaliações e documentos de todos os profissionais que atenderam o aluno | Profissional Clínico e Admin |
| Avaliações | Registro completo de todas as avaliações formais realizadas por especialidade, com formulários estruturados e documentos gerados | Profissional Clínico e Admin |
| Sessões | Histórico de todas as evoluções de sessão registradas, com indicador de progresso e objetivos | Profissional Clínico e Admin |
| Documentos | Repositório de arquivos (laudos, receitas, relatórios, avaliações externas) com controle de visibilidade por destinatário. Inclui documentos digitalizados na recepção (M1.6) classificados como administrativos ou clínicos | Profissional Clínico e Admin (todos os documentos); Secretaria (apenas administrativos); Família e Escola condicionalmente |
| PEI / Planos | Planos educacionais vigentes e históricos, metas por área e registro de aprovação do responsável | Profissional Clínico, Admin; Escola e Família (leitura) |
| Agenda | Próximos atendimentos e histórico de sessões do aluno específico | Profissional, Secretário(a), Admin |
| Histórico Escolar | Escolas frequentadas, turmas, turnos, repetências, auxiliar educacional e outros atendimentos na rede | Todos os perfis (sem dados clínicos) |

### **Registro de Evolução de Sessão — Campos Comuns a Todas as Especialidades**

| **Campo** | **Tipo** | **Obrigatório?** |
| --- | --- | --- |
| Data e horário da sessão | Data/Hora | Sim |
| Profissional responsável | Referência ao cadastro | Sim |
| Tipo de atendimento | Seleção (lista) | Sim |
| Duração em minutos | Número | Sim |
| Objetivos da sessão | Texto livre | Sim |
| Atividades realizadas | Texto livre | Sim |
| Observações clínicas / pedagógicas | Texto livre | Sim |
| Resposta e comportamento do aluno | Texto livre | Sim |
| Indicador de progresso | Seleção: Evolução Positiva / Estável / Regressão / Não Avaliado | Sim |
| Objetivos para a próxima sessão | Texto livre | Não |
| Vínculo com o agendamento correspondente | Referência automática | Automático |

### **Avaliações Formais por Especialidade**

Cada especialidade possui campos estruturados específicos. A lista completa de campos por especialidade será definida após as respostas do questionário de campo com os profissionais do CMAE. Abaixo, o levantamento parcial baseado na legislação e nos documentos disponíveis:

| **Especialidade** | **Instrumentos Identificados** | **Campos/Áreas Específicas Mapeadas** |
| --- | --- | --- |
| Avaliação Motora | Escala de Desenvolvimento Motor (EDM) — Kit E.D.M. (2 a 11 anos) | 7 áreas: motricidade fina, motricidade global, equilíbrio, esquema corporal, organização espacial, organização temporal, lateralidade. Variáveis: idades motoras, quocientes motores, perfil motor |
| Fonoaudiologia | ABFW, TFI (a confirmar) | 8 subsistemas obrigatórios: linguagem compreensiva, linguagem expressiva, fonética, fonologia, morfossintaxe, semântica/vocabulário, pragmática, consciência fonológica. Leitura e escrita (a partir de 6 anos) |
| Estimulação Precoce | Escala Portage, Denver II (a confirmar) | 7 protocolos: estimulação auditiva, visual, função motora, função manual, habilidades cognitivas e sociais, linguagem, motricidade orofacial. Fatores estruturais e instrumentais do desenvolvimento |
| Psicopedagogia | A definir (questionário) | Perfil de aprendizagem, hipótese diagnóstica, instrumentos psicopedagógicos usados, plano de intervenção |
| Psicologia | A definir (questionário) | Perfil psicológico, estado emocional, fatores de risco, instrumentos psicométricos utilizados |
| Psiquiatria | A definir (questionário) | Exame do estado mental, plano de tratamento, medicações recomendadas |
| Terapia Ocupacional | A definir (questionário) | Diagnóstico terapêutico-ocupacional, estimulação cognitiva e sensorial por subsistema |
| Serviço Social | A definir (questionário) | Composição familiar, vulnerabilidade social, benefícios identificados, encaminhamentos realizados, acompanhamento domiciliar |

### **Alertas Automáticos no Prontuário**

- Diagnóstico ativo: exibir banner de alerta visível ao abrir o prontuário de aluno com diagnóstico formal registrado

- Reavaliação pendente: alerta quando o prazo de 1 ano de atendimento estiver se aproximando

- Parecer semestral vencendo: alerta 30 dias antes do prazo semestral do AEE

- Transição de Estimulação Precoce: alerta quando aluno completar 4 anos, sinalizando necessidade de reavaliação para AEE

- Faltas acumuladas: alerta a cada falta registrada, com aviso de risco de desligamento

## **M5 — PEI, Plano AEE e Plano de Estimulação Precoce**

Módulo para elaboração, aprovação, gestão e acompanhamento de planos educacionais e terapêuticos individualizados.

| **Tipo de Plano** | **Público** | **Quem Elabora** | **Aprovação Necessária** | **Base Legal** |
| --- | --- | --- | --- | --- |
| PEI — Plano Educacional Individualizado | Todos os alunos da Educação Especial da rede municipal | Professor regente (colaborativo: Prof. AEE, Psicopedagoga, Coordenador Pedagógico, outros) | Responsável legal — eletrônica, obrigatória antes de finalizar | Res. CME 001/2023 |
| Plano AEE — Educação Infantil | Alunos de 4 a 6 anos com deficiência, TGD ou altas habilidades | Professor de AEE | Responsável legal — eletrônica | Res. CME 002/2024 |
| Plano AEE — Ensino Fundamental | Alunos com deficiência, TGD ou altas habilidades no EF | Professor de AEE | Responsável legal — eletrônica | Res. CME 002/2011 |
| Plano de Estimulação Precoce | Crianças de 0 a 3 anos 11 meses e 29 dias com risco neurológico ou TEA | Profissional de Estimulação Precoce | Responsável legal — eletrônica | Res. CME 003/2024 |

### **Campos de Todos os Planos**

- Período de vigência (início e fim)

- Profissional(is) responsável(is)

- Professor de referência na escola de origem

- Objetivos gerais

- Metas específicas por área de desenvolvimento, cada uma com: descrição, área (Comunicação, Cognição, Motor, Social/Emocional, Autonomia, Linguagem, Acadêmica), prazo, status (Pendente / Em Progresso / Alcançada / Reformulada) e nota de progresso

- Recursos necessários e estratégias de intervenção

- Adaptações curriculares recomendadas

- Registro de aprovação eletrônica do responsável legal (data, identificação)

- Registro de revisões periódicas (data, responsável, resumo das alterações)

### **Campos Adicionais — Plano de Estimulação Precoce**

- Idade da criança em meses na data do plano

- Resultados por protocolo (7 áreas de estimulação)

- Marcos do desenvolvimento monitorados

- Orientações específicas para a família (guia de estimulação em casa)

- Exclusividade: registro de que o aluno não frequenta outro programa de Estimulação Precoce simultaneamente

## **M6 — Auxiliar Educacional**

Módulo que gerencia o fluxo de solicitação, análise e concessão de Auxiliar Educacional para alunos elegíveis, conforme Resolução CME 003/2022.

### **Critérios de Elegibilidade**

| **Condição** | **Critério** |
| --- | --- |
| Deficiência Auditiva | Perda auditiva total ou bilateral ≥ 40 dB |
| Deficiência Visual | Acuidade < 0,3 (20/60) no melhor olho |
| Deficiência Física | Dependência em locomoção, alimentação e cuidados pessoais |
| Deficiência Intelectual Moderada | Laudo confirmado |
| Deficiência Intelectual Leve / Limítrofe | Quando há 3 ou mais casos na mesma sala de aula |
| TEA | Déficit persistente de comunicação/interação + necessidade de apoio substancial |
| Esquizofrenia / Transtornos de Conduta Grave | Risco à própria vida ou à vida de outrem |

### **Fluxo de Solicitação**

- Escola preenche Requerimento de Solicitação no sistema, com descrição da necessidade e laudo anexado

- Requerimento encaminhado digitalmente à Comissão de Educação Especial e Inclusiva

- Comissão analisa e registra Deferimento ou Indeferimento com justificativa

- Sistema notifica a escola com o resultado e, se deferido, orienta sobre a implementação

## **M7 — Painel de Indicadores e Relatórios**

Módulo gerencial que oferece visão estratégica da rede de atendimento em tempo real, com exportação de relatórios para prestação de contas e planejamento. Substitui completamente o processo atual de contagem manual de dados realizado pela Coordenação.

### **Indicadores do Painel — Visão Coordenação/Administração**

| **Indicador** | **Filtros Disponíveis** |
| --- | --- |
| Total de alunos ativos por especialidade | Escola, etapa, período |
| Atendimentos realizados no período | Profissional, especialidade, escola, dia/semana/mês/ano |
| Média de tempo de espera por especialidade | Período, escola de origem |
| Taxa de frequência e absenteísmo | Profissional, especialidade, período |
| Diagnósticos mais prevalentes na rede (epidemiológico) | CID, escola, faixa etária, período |
| Demanda reprimida por especialidade | Escola, etapa, período |
| Alunos próximos de completar 1 ano de atendimento | Especialidade, profissional |
| Planos AEE / PEI vencendo no semestre | Escola, especialidade |
| Distribuição geográfica — mapa interativo | Escola, especialidade, diagnóstico |

### **Métricas Obrigatórias — Painel de Visão Administrativa** *(novo na v2.1)*

Este conjunto de métricas substitui a contagem manual hoje realizada pela Coordenação e pela Secretaria. Todas devem estar disponíveis em tempo real, com filtros por período (mês, trimestre, ano letivo) e drill-down por especialidade, escola e profissional.

| **Métrica** | **Acessível para** | **Filtros** |
| --- | --- | --- |
| Total de alunos na fila de espera | Admin, Profissional, Secretaria | Especialidade, escola, faixa etária, etapa, tempo de espera |
| Alunos agendados no período | Admin, Profissional, Secretaria | Mês/ano, especialidade, profissional, escola |
| Taxa de comparecimento | Admin, Profissional, Secretaria | Profissional, especialidade, escola, período. Mostra: compareceram / faltaram justificadas / faltaram injustificadas |
| Avaliações concluídas no período | Admin, Profissional | Tipo, especialidade, mês/ano |
| Distribuição de alunos por status | Admin, Profissional | Em fila / em avaliação / em atendimento contínuo / encerrados |
| Encaminhamentos recebidos vs. chamados vs. pendentes | Admin, Secretaria | Mês/ano, escola, especialidade |
| Tempo médio de espera (saída da fila) | Admin, Secretaria | Especialidade, escola, mês/ano |
| Agendamentos sem confirmação pela escola | Admin, Secretaria | Escola, profissional, dia/semana (operacional) |
| Progresso da fila ao longo do tempo | Admin, Secretaria | Mês/ano — gráfico de evolução |

### **Relatórios Obrigatórios por Lei**

| **Relatório** | **Destinatário** | **Periodicidade** | **Base Legal** |
| --- | --- | --- | --- |
| Parecer Descritivo AEE | Escola de origem e família | Semestral | Res. CME 002/2011, Art. 19 |
| Relatório pós-avaliação multidisciplinar | Pais e escola encaminhante | A cada avaliação concluída | Instrução CME 001/2024, Art. 58 |
| Histórico do aluno com portfólio | Escola receptora (na transferência) | Na transferência | Res. CME 002/2011, Art. 16 |
| Dados para Censo Escolar / INEP | Secretaria de Educação | Anual | Legislação federal |
| Produção ambulatorial | Gestão / Secretaria de Educação | Mensal e sob demanda | Gestão interna |
| Fila de espera consolidada | Gestão / Secretaria de Educação | Sob demanda | Gestão interna |
| Panorama de diagnósticos da rede | Gestão / Secretaria de Educação | Anual e sob demanda | Lei Federal 14.254/2021 |
| Encaminhamentos externos — acompanhamento | Coordenação do CMAE | Sob demanda com alertas automáticos | Instrução CME 001/2024 |

### **Formatos de Exportação**

- Relatórios clínicos e pareceres: PDF (com cabeçalho da Secretaria de Educação)

- Dados gerenciais e epidemiológicos: planilha (CSV ou equivalente) e PDF

- Dados para o Censo Escolar: formato compatível com os sistemas INEP/MEC vigentes

- Comprovante de agendamento: PDF padronizado para envio à escola encaminhante

## **M8 — Assistente de Inteligência Artificial (Fase 2)**

Este módulo está fora do escopo da versão 1.0 do sistema. Será especificado em documento próprio após a definição de infraestrutura, modelos e hardware. Os requisitos abaixo descrevem as funcionalidades esperadas para quando o módulo for implementado.

### **Funcionalidades Previstas**

- Transcrição automática de sessões clínicas a partir de áudio capturado durante o atendimento

- Geração de resumo clínico estruturado a partir da transcrição, revisável e editável pelo profissional antes de salvar

- Análise auxiliar do estado emocional observado na sessão, com revisão obrigatória do profissional clínico

- Sugestões de caminhos terapêuticos baseadas no histórico longitudinal do **próprio aluno** (RAG sobre prontuário individual), nunca em comparação com perfis de outros alunos

- Chat contextual: o profissional pode fazer perguntas sobre o histórico do aluno e receber respostas fundamentadas nos registros do prontuário

### **Requisitos de Privacidade para o Módulo de IA** *(ampliados na v2.1)*

- Nenhum dado clínico deve ser enviado a serviços de terceiros sem consentimento explícito e registrado

- O processamento de IA deve preferencialmente ocorrer em ambiente controlado pelo próprio município

- Transcrições de áudio de sessões clínicas devem ter controle de acesso equivalente aos demais dados clínicos do prontuário

- Todo conteúdo gerado pela IA deve ser revisável e editável pelo profissional antes de ser salvo no prontuário — nunca salvo automaticamente

- **Proibição de perfilamento (ECA Digital, Art. 26):** o assistente de IA NÃO pode construir, armazenar ou utilizar perfis comportamentais autônomos dos alunos. Análises geradas pela IA são auxiliares clínicas, revisáveis pelo profissional, e não constituem dado persistente até que o profissional as valide e registre manualmente no prontuário. Em nenhuma hipótese o sistema deve realizar inferências comparativas entre o aluno e outros alunos para fins de classificação ou predição

- **Ativação granular (ECA Digital, Art. 17, §4º, VIII):** cada funcionalidade do módulo de IA (transcrição, resumo clínico, sugestões terapêuticas, chat contextual, análise emocional) deve ser independentemente ativável/desativável pelo Administrador, sem afetar o funcionamento do restante do sistema

- **Revisão periódica anual:** o CMAE deve revisar formalmente as funcionalidades de IA ao menos anualmente, com participação de profissionais clínicos, registro em ata e atualização das configurações ativas conforme decisão da revisão

- **Origem dos dados de contexto:** o RAG do assistente deve usar exclusivamente dados do próprio aluno consultado, vedado o uso de bases externas, dados de outros alunos ou dados anonimizados de grupo para gerar respostas individualizadas

- **Indicação visual:** todo conteúdo gerado pela IA deve estar visualmente identificado como "Conteúdo gerado por IA — requer revisão profissional" até que seja revisado e salvo pelo profissional responsável

# **5. Especialidades e Profissionais do CMAE**

Lista completa de especialidades atendidas no CMAE de Fraiburgo, conforme Instrução CME 001/2024 e requisitos_v1.md.

| **Especialidade** | **Conselho Profissional** | **Atua no CMAE** | **Atua nas Escolas** | **Serviços no Sistema** |
| --- | --- | --- | --- | --- |
| Psicologia | CRP | Sim | Sim | Avaliação psicológica, atendimento contínuo, orientação a pais e professores |
| Psicopedagogia | ABPp / Formação em Pedagogia+Especialização | Sim | Sim | Avaliação psicopedagógica, intervenção em dificuldades de aprendizagem, orientação pedagógica |
| Fonoaudiologia | CRFa | Sim | Não | Avaliação fonoaudiológica (linguagem, fala, voz, audição), intervenção |
| Psiquiatria | CRM + RQE | Sim | Não | Avaliação psiquiátrica, plano de tratamento, prescrição medicamentosa |
| Terapia Ocupacional | COFFITO | Sim | Não | Avaliação terapêutico-ocupacional, estimulação cognitiva e sensorial |
| Educação Física / Psicomotricidade | CREF | Sim | Sim | Avaliação motora (EDM), estimulação psicomotora, programa de intervenção motora |
| AEE — Educação Infantil | Pedagogia + Especialização AEE | Sim | Não | Plano AEE Infantil, sala de recursos multifuncionais (4 a 6 anos) |
| AEE — Ensino Fundamental | Pedagogia + Especialização AEE | Não | Sim | Plano AEE Fundamental, sala de recursos multifuncionais |
| Estimulação Precoce | Formação multidisciplinar | Sim | Não | Atendimento de 0 a 3 anos, sete protocolos de estimulação, orientação familiar |
| Serviço Social | CRESS | Sim | Não | Avaliação social, encaminhamentos, projetos sociais, acompanhamento familiar |
| Reforço Escolar / Apoio Pedagógico | Magistério | Não | Sim | Atendimento pedagógico de apoio nas escolas |
| Coordenação Pedagógica | Pedagogia | Não | Sim | Avaliações padronizadas, coordenação do processo de encaminhamento |

# **6. Requisitos de Conformidade, Segurança e Privacidade**

Esta seção descreve os requisitos que o sistema deve atender independentemente da tecnologia escolhida. A implementação técnica de cada item está definida na Especificação Técnica. Adicionalmente, o Município de Fraiburgo, como controlador dos dados, deve elaborar e manter atualizado o **Relatório de Impacto à Proteção de Dados (RIPD)** como artefato obrigatório do projeto, conforme LGPD Art. 38 e ECA Digital Art. 16.

## **6.1 Conformidade com a LGPD**

### **6.1.1 Princípios e Requisitos Gerais**

| **Requisito** | **Descrição** | **Aplicação no Sistema** |
| --- | --- | --- |
| Minimização de dados (Art. 6º, III) | Coletar apenas dados necessários para a finalidade do tratamento | Campos marcados como obrigatórios devem ter justificativa de necessidade documentada |
| Finalidade específica (Art. 6º, I) | Dados coletados apenas para as finalidades declaradas | Dados clínicos usados exclusivamente para assistência ao aluno — vedado uso para qualquer outra finalidade |
| Consentimento registrado (Art. 14, §1º) | Responsáveis legais devem consentir, de forma específica e em destaque, com o tratamento de dados do dependente | Termo de Consentimento eletrônico apresentado no primeiro acesso ao Portal do Responsável, com aceite registrado (data, IP, identificação) e versão do termo |
| Acesso restrito (Art. 6º, VII) | Dados pessoais acessíveis apenas por quem necessita para sua função | Controle de acesso por perfil (Seção 2). Dados clínicos segregados dos administrativos. RLS no banco de dados (ADR-006) |
| Direitos do titular (Art. 18) | Titular tem direitos amplos sobre seus dados | Painel de Direitos do Titular implementado no Portal do Responsável (ver 6.1.3) |
| Log de auditoria (Art. 37) | Registro de todo acesso a dados sensíveis | Log imutável com usuário, data, hora e dado acessado — obrigatório para dados clínicos |
| Notificação de incidente (Art. 48) | Comunicar violações à ANPD em prazo razoável | Procedimento documentado na Especificação de Segurança (documento separado), com prazo interno alvo de 72 horas |
| Retenção de dados (Art. 15, 16) | Dados mantidos apenas pelo tempo necessário | Política de retenção definida na Seção 6.1.5 |
| Encarregado de Dados/DPO (Art. 41) | Indicação obrigatória de encarregado, com canal público de contato | Identidade e contato do Encarregado de Dados do Município divulgados publicamente no rodapé do sistema e em página dedicada (ver 6.1.2) |
| RIPD (Art. 38) | Relatório de Impacto à Proteção de Dados Pessoais | Elaborado como artefato do projeto, contendo inventário de dados, finalidades, fluxos de compartilhamento e análise de risco (ver 6.1.6) |

### **6.1.2 Canal do Encarregado de Dados (DPO)** *(novo na v2.1)*

- O sistema deve exibir, em rodapé persistente e em página dedicada "Proteção de Dados", o nome e contato (e-mail e telefone) do Encarregado de Dados do Município de Fraiburgo

- A página "Proteção de Dados" deve conter, em linguagem clara e acessível:

  - Quem é o controlador dos dados (Município de Fraiburgo / Secretaria Municipal de Educação)

  - Quem é o Encarregado de Dados (nome e contato)

  - Que dados são coletados, para quais finalidades e com qual base legal

  - Quais são os direitos do titular e como exercê-los

  - Política de retenção e descarte

  - Procedimento em caso de incidente de segurança

- O Portal do Responsável (perfil Família) deve ter botão visível "Falar com o Encarregado de Dados" que abre um canal formal de comunicação, com registro de cada solicitação e resposta

- Todas as solicitações dirigidas ao Encarregado devem ser registradas em log auditável, com prazo máximo de resposta de 15 dias (LGPD Art. 19, II)

### **6.1.3 Painel de Direitos do Titular no Portal do Responsável** *(novo na v2.1)*

O perfil Família deve ter, dentro do Portal do Responsável, uma área dedicada chamada "Meus Direitos LGPD" com fluxo de solicitação para cada um dos direitos garantidos pelo Art. 18 da LGPD. Os direitos são exercidos pelo responsável legal em nome do menor.

| **Direito (LGPD)** | **Funcionalidade no Sistema** |
| --- | --- |
| Confirmação da existência de tratamento (Art. 18, I) | Visualização imediata, na home do Portal, da confirmação de que o aluno está cadastrado no Synapse EduCare, com data de início do tratamento e finalidades declaradas |
| Acesso aos dados (Art. 18, II) | Visualização dos dados cadastrais, escolares, agendamentos e relatórios liberados pelo profissional. Cópia em formato estruturado disponível para download |
| Correção de dados (Art. 18, III) | Formulário de solicitação de correção com campo de descrição do dado incorreto e do dado correto. Solicitações são roteadas para o Administrador, com prazo máximo de resposta de 15 dias |
| Anonimização, bloqueio ou eliminação (Art. 18, IV) | Solicitação formal através de formulário próprio, com justificativa. A solicitação é avaliada pela Coordenação do CMAE em conjunto com o Encarregado, dentro do prazo legal. Eliminação não se aplica a dados cuja retenção seja exigida por lei (retenção legal) |
| Portabilidade (Art. 18, V) | Geração e download de pacote com todos os dados do aluno em formato aberto (JSON + PDF), permitindo entrega a outro fornecedor de serviço educacional |
| Eliminação dos dados tratados com consentimento (Art. 18, VI) | Solicitação formal através de formulário; aplicável apenas a dados cuja base legal seja exclusivamente o consentimento. Para dados tratados sob base legal de política pública, o sistema informa o motivo da impossibilidade de eliminação |
| Informação sobre compartilhamentos (Art. 18, VII) | Lista de todos os compartilhamentos realizados com dados do aluno: escolas, Secretaria de Educação, INEP/MEC (Censo Escolar), Educar Web (Abase), com data, finalidade e base legal de cada compartilhamento |
| Informação sobre não consentir (Art. 18, VIII) | Texto explicativo, no Termo de Consentimento, sobre o que ocorre caso o responsável não consinta com determinada finalidade (sem prejuízo para o atendimento principal, baseado em política pública) |
| Revogação de consentimento (Art. 18, IX) | Botão de revogação disponível no Portal, com aviso claro sobre o efeito (não interrompe o atendimento principal — apenas finalidades baseadas em consentimento são interrompidas). Revogação registrada com data e dispara fluxo de revisão pela Coordenação |

- Todas as solicitações geram protocolo único e registro em log

- Todas as solicitações têm prazo máximo de 15 dias para resposta (LGPD Art. 19, II), com possibilidade de prorrogação justificada conforme regulamento da ANPD

- O Portal deve permitir ao responsável acompanhar o status de cada solicitação (Aberta / Em análise / Respondida / Concluída)

### **6.1.4 Base Legal por Categoria de Dado** *(novo na v2.1)*

Cada categoria de dado tratado pelo sistema deve ter base legal explícita, documentada e exibida ao titular no Termo de Consentimento e no Painel de Direitos.

| **Categoria de Dado** | **Base Legal Primária** | **Base Legal Secundária** | **Justificativa** |
| --- | --- | --- | --- |
| Dados cadastrais do aluno (nome, CPF, endereço, escola, turma) | Art. 7º, III — execução de política pública | — | Política pública municipal de Educação Especial (Lei 2654/2024) |
| Dados de saúde / clínicos (CID, diagnósticos, sessões, avaliações) | Art. 11, II, "b" — política pública para dados sensíveis | Art. 11, II, "f" — tutela da saúde por profissionais | Atendimento clínico-educacional no CMAE, realizado por profissionais habilitados |
| Dados do responsável legal (nome, CPF, contato, composição familiar) | Art. 7º, III — política pública | Art. 14, §1º — consentimento do responsável para dados que excedem o mínimo necessário | Vinculação responsável-aluno é necessária para a operação; dados socioeconômicos detalhados requerem consentimento |
| Documentos digitalizados (RG, certidão, laudos) | Art. 7º, III — política pública | — | Necessário para verificação de identidade e elegibilidade ao atendimento |
| Audiogramas/áudios de sessão (M8 — Fase 2) | Art. 14, §1º — consentimento específico do responsável | — | Captação de áudio é tratamento que excede o mínimo necessário e exige consentimento específico em destaque |
| Dados compartilhados com Educar Web | Art. 7º, III — política pública | — | Política pública municipal de gestão educacional |
| Dados compartilhados com INEP/MEC (Censo Escolar) | Art. 7º, II — cumprimento de obrigação legal | — | Lei Federal sobre Censo Escolar |
| Logs de acesso e auditoria | Art. 7º, IX — interesse legítimo do controlador | — | Segurança, prevenção de fraude e auditoria |

### **6.1.5 Política de Retenção de Dados** *(novo na v2.1)*

| **Categoria de Dado** | **Prazo de Retenção** | **Fundamento** |
| --- | --- | --- |
| Prontuário clínico (sessões, avaliações, planos) | Mínimo de 20 anos após o último atendimento (mantido até o titular completar 25 anos, se ocorrer depois) | Regulamentações dos conselhos profissionais (CFP, CFFa, CFM, CRESS) para prontuários de menores |
| Dados cadastrais do aluno | Enquanto vigente o atendimento + 5 anos após encerramento | Política pública municipal e prescrição administrativa |
| Documentos digitalizados (RG, certidão, laudos) | Mesmo prazo do prontuário clínico (vinculados a ele) | Integridade documental do prontuário |
| Dados do responsável legal | Enquanto houver aluno ativo vinculado + 5 anos após encerramento do último vínculo | Política pública municipal |
| PEI e Planos AEE | Mínimo de 5 anos após o encerramento do plano | Res. CME 001/2023 |
| Logs de auditoria | 5 anos | Práticas de segurança e prescrição administrativa |
| Dados do Censo Escolar (exportados) | Conforme exigência do INEP/MEC | Legislação federal |
| Audiogramas/áudios de sessão (M8) | A definir na implementação do M8 | Específico do consentimento do responsável |

- Após o prazo, o sistema deve permitir anonimização (manutenção dos dados para fins estatísticos sem identificação pessoal) ou eliminação, conforme política definida pela Coordenação do CMAE

- Anonimização de dados clínicos é a opção preferencial sobre eliminação, para preservar valor epidemiológico de longo prazo da rede

- Toda eliminação ou anonimização deve ser registrada em log de auditoria com a base legal correspondente

### **6.1.6 Relatório de Impacto à Proteção de Dados (RIPD)** *(novo na v2.1)*

- O Município de Fraiburgo (controlador) deve elaborar e manter atualizado o RIPD para o Synapse EduCare, em conformidade com o Art. 38 da LGPD e o Art. 16 do ECA Digital

- O RIPD é artefato obrigatório do projeto, complementar ao PRD e à Especificação Técnica, com os seguintes conteúdos mínimos:

  - Identificação dos agentes de tratamento (controlador, operador, encarregado)

  - Inventário dos dados pessoais e sensíveis tratados, por categoria

  - Finalidades de cada tratamento, com base legal correspondente

  - Fluxos de compartilhamento (Educar Web, INEP, escolas, famílias)

  - Análise de riscos: probabilidade e impacto para os titulares

  - Medidas técnicas e organizacionais de mitigação

  - Procedimento de resposta a incidentes

- O sistema deve gerar subsídios automáticos para o RIPD: inventário de campos tratados, mapeamento de fluxos de exportação, lista de integrações externas

- O RIPD deve ser revisado anualmente ou em caso de alteração substancial nas finalidades ou nos fluxos de tratamento

## **6.2 Conformidade com o ECA Digital (Lei 15.211/2025)** *(ampliada na v2.1)*

O Synapse EduCare se enquadra como produto de tecnologia da informação direcionado a crianças e adolescentes, nos termos do Art. 1º do ECA Digital, e portanto está sujeito ao regime de proteção integral previsto na lei.

### **6.2.1 Princípios Aplicáveis**

- **Proteção prioritária e melhor interesse** (Art. 3º e 4º): todas as decisões de design, configuração e operação do sistema devem considerar o melhor interesse da criança e do adolescente como critério primordial

- **Privacy by default** (Art. 7º): o sistema opera, em todas as configurações padrão, com o nível máximo de proteção de dados disponível. Qualquer redução de proteção exige ação explícita do Administrador, registrada em log

- **Consentimento do responsável legal** (Art. 7º, §2º; LGPD Art. 14, §1º): o consentimento para tratamento de dados de menores é sempre dos responsáveis legais, nunca do próprio aluno

- **Vedação ao perfilamento** (Art. 26): é vedada a criação de perfis comportamentais de alunos para qualquer finalidade que vá além da operação estrita do serviço educacional-clínico individual. Esta vedação se aplica especialmente ao módulo de IA (ver M8 e RN21)

- **Proteção integral em todas as funcionalidades**: o sistema não pode disponibilizar funcionalidades que facilitem exploração, abuso, isolamento de adulto, exposição a conteúdo impróprio ou qualquer outra forma de violação dos direitos previstos na lei

### **6.2.2 Requisitos Operacionais**

- Dados de crianças e adolescentes (menores de 18 anos) têm nível de proteção reforçado em todas as camadas do sistema

- Dados sensíveis de menores (saúde, diagnóstico, situação familiar) não devem trafegar para serviços externos sem autorização expressa e documentada da gestão municipal, com base legal explícita

- O sistema deve ser capaz de demonstrar, a qualquer momento, onde cada dado está armazenado, quem acessou e quando (rastreabilidade completa)

- O consentimento do responsável é coletado de forma específica e destacada, em momento próprio, vedadas autorizações genéricas

- Funcionalidades de IA têm regime especial de revisão e ativação granular (ver M8)

- O Portal do Responsável deve apresentar informações sobre o tratamento de dados em linguagem acessível, considerando que o destinatário primário (o responsável legal) pode não ter formação técnica

## **6.3 Soberania e Localização dos Dados**

- Todos os dados pessoais e clínicos devem estar armazenados em território brasileiro ou em infraestrutura sob controle direto do Município de Fraiburgo

- Nenhum dado de aluno deve ser processado por serviços externos localizados fora do Brasil sem decisão formal e documentada da gestão municipal

- Em caso de rescisão do sistema, todos os dados devem ser exportáveis em formato aberto e entregues ao Município — equivalente ao que o CT25PMF99 exige da Abase (Cláusula 7.1-o)

## **6.4 Controle de Acesso e Autenticação**

- Autenticação obrigatória para qualquer dado — nenhuma tela acessível sem login

- Senhas devem seguir política de complexidade mínima definida na Especificação Técnica

- Sessões devem expirar após período de inatividade configurável

- Tentativas de login malsucedidas devem gerar bloqueio temporário

- Profissionais com acesso a dados clínicos devem ter autenticação de dois fatores (2FA)

- Credenciais de profissionais são provisionadas pela administração do sistema — vedado auto-cadastro

## **6.5 Auditoria e Rastreabilidade**

- Todo acesso a dados clínicos gera registro imutável de log com: quem acessou, quando, qual dado, qual ação

- Logs de auditoria não podem ser editados nem excluídos — apenas o Administrador pode ler

- Alterações em dados críticos (diagnóstico, CID, medicações, PEI) devem manter histórico de versões

- O sistema deve ser capaz de responder: 'quem viu o prontuário de X entre as datas Y e Z?'

- Toda solicitação relativa a direitos do titular (Painel LGPD) gera registro auditável com protocolo único

## **6.6 Conformidade Legal Educacional**

| **Legislação** | **Requisito para o Sistema** |
| --- | --- |
| Lei Municipal 2654/2024 | Suportar todos os objetivos do CMAE: avaliação, atendimento, envolvimento familiar, assessoria às escolas |
| Instrução CME 001/2024 | Cobrir todos os serviços das 8 especialidades e seus respectivos formulários |
| Res. CME 001/2023 — PEI | PEI obrigatório para todos os alunos da Ed. Especial, com aprovação do responsável |
| Res. CME 002/2024 — AEE Infantil | Suportar o fluxo de AEE para 4-6 anos com Termo de Compromisso, controle de frequência e parecer semestral |
| Res. CME 003/2024 — Estimulação Precoce | Suportar os 7 protocolos de estimulação e a transição para AEE ao completar 4 anos |
| Res. CME 003/2022 — Auxiliar Educacional | Suportar o fluxo de solicitação, análise e concessão de Auxiliar Educacional |
| Lei Federal 14.254/2021 — TDAH/Dislexia | Permitir identificação, registro e acompanhamento de alunos com TDAH e dislexia |
| Censo Escolar / INEP | Exportar dados de alunos com deficiência em formato compatível com o Educacenso |
| LGPD — Lei 13.709/2018 | Ver Seção 6.1 |
| ECA Digital — Lei 15.211/2025 | Ver Seção 6.2 |

# **7. Regras de Negócio**

Regras que o sistema deve aplicar independentemente da tecnologia escolhida. São invioláveis e devem ser testadas antes de qualquer entrega.

| **Código** | **Descrição da Regra** | **Origem Legal / Justificativa** |
| --- | --- | --- |
| RN01 | O CPF é o identificador único de uma pessoa física. O sistema deve rejeitar o cadastro de um segundo registro com o mesmo CPF, independentemente do papel (aluno, profissional ou responsável). | Integridade de dados |
| RN02 | A importação de dados do Educar Web não sobrescreve dados clínicos existentes no prontuário. Campos clínicos só são modificados por profissionais autorizados. | LGPD · Integridade do prontuário |
| RN03 | Somente profissionais autorizados pelo Administrador podem criar e editar vínculos de responsabilidade familiar. Responsáveis não podem se auto-vincular. | Segurança · Proteção de menores |
| RN04 | O formulário de encaminhamento só pode ser submetido com a autorização escrita dos pais/responsáveis anexada. O sistema deve bloquear submissão sem o anexo. | Instrução CME 001/2024, Art. 57 |
| RN05 | Após 3 faltas injustificadas em qualquer tipo de atendimento, o sistema deve alertar e sugerir o desligamento do aluno. O desligamento efetivo deve ser confirmado por um profissional. | Instrução CME 001/2024, Art. 65 · Res. CME 002/2024, Art. 8º |
| RN06 | O período máximo de atendimento contínuo é de 1 (um) ano. O sistema deve emitir alerta 30 dias antes do vencimento para que a renovação seja avaliada. | Instrução CME 001/2024, Art. 61 |
| RN07 | O PEI deve ter aprovação eletrônica do responsável legal antes de ser finalizado. O sistema deve bloquear a finalização sem o registro de aprovação. | Res. CME 001/2023, Art. 5º |
| RN08 | A avaliação semestral no AEE é obrigatória. O sistema deve emitir alerta 30 dias antes do vencimento do prazo semestral, por aluno. | Res. CME 002/2011, Art. 19 |
| RN09 | Turmas de AEE têm limite de alunos por sessão: máximo 3 alunos para deficiência visual, auditiva, intelectual ou altas habilidades; máximo 1 aluno para deficiência múltipla ou TGD. O sistema deve impedir o agendamento que ultrapasse esses limites. | Res. CME 002/2011, Art. 8º |
| RN10 | Ao completar 4 anos de idade, aluno em atendimento de Estimulação Precoce deve receber alerta automático de reavaliação para verificar elegibilidade para o AEE. | Res. CME 003/2024, Art. 6º |
| RN11 | Um aluno em Estimulação Precoce no CMAE não pode constar simultaneamente em outro programa de Estimulação Precoce. O sistema deve registrar e exibir essa exclusividade no prontuário. | Res. CME 003/2024, Art. 7º |
| RN12 | O formulário de diagnóstico apresentado no encaminhamento deve ser selecionado automaticamente com base na data de nascimento do aluno, seguindo as faixas etárias da Escala Portage (0–5 anos) ou o formulário do Ensino Fundamental (6+ anos). | Instrução CME 001/2024 |
| RN13 | Logs de auditoria são imutáveis. Nenhum usuário — incluindo o Administrador — pode editar ou excluir registros de log. | LGPD · Integridade de auditoria |
| RN14 | Dados clínicos (saúde, diagnóstico, evolução de sessão, avaliações formais) são invisíveis para os perfis Secretário(a) e Escola Parceira. O sistema deve aplicar essa restrição em todos os pontos de acesso — interface, APIs e exportações. | LGPD · Proteção de dados de saúde |
| RN15 | Todo conteúdo gerado pelo módulo de IA deve ser revisado e aprovado pelo profissional antes de ser salvo no prontuário. O sistema nunca deve salvar automaticamente sugestões da IA. | Ética clínica · LGPD · ECA Digital, Art. 17, §4º, VIII |
| RN16 | Encaminhamentos externos (para serviços fora do CMAE) devem ter prazo de retorno definido. O sistema deve emitir alerta se não houver registro de retorno no prazo configurado. | Instrução CME 001/2024 |
| RN17 | A solicitação de Auxiliar Educacional deve ser analisada pela Comissão de Educação Especial e Inclusiva, que deve registrar Deferimento ou Indeferimento com justificativa no sistema. | Res. CME 003/2022 |
| RN18 | O protocolo de agendamento deve ser emitido automaticamente no momento da confirmação do agendamento, sem ação adicional do usuário. | Requisito do CMAE (requisitos_v1.md) |
| RN19 | No primeiro acesso de um responsável ao Portal da Família, o sistema deve apresentar o Termo de Consentimento Específico para tratamento de dados do menor, com aceite eletrônico registrado (data, hora, IP, versão do termo). O acesso às funcionalidades depende do aceite. Termos de Compromisso de planos (PEI, AEE) são adicionais e específicos. | LGPD Art. 14, §1º · ECA Digital Art. 7º |
| RN20 | A revogação do consentimento pelo responsável legal é direito permanente e gratuito, disponível no Painel de Direitos do Titular. A revogação não interrompe automaticamente o atendimento principal (baseado em política pública — LGPD Art. 7º, III), mas dispara fluxo de revisão pela Coordenação do CMAE em até 5 dias úteis. | LGPD Art. 8º, §5º; Art. 18, IX |
| RN21 | O módulo de IA (M8) não pode construir, armazenar nem utilizar perfis comportamentais autônomos dos alunos. Sugestões e análises geradas pela IA são auxiliares clínicas, baseadas exclusivamente no prontuário do **próprio aluno** consultado, e não constituem dado persistente até validação manual do profissional. É vedada a inferência comparativa entre alunos para fins de classificação ou predição. | ECA Digital Art. 26 · LGPD princípios gerais |
| RN22 | Cada funcionalidade do módulo de IA (transcrição, resumo clínico, análise emocional, sugestões terapêuticas, chat contextual) deve ser independentemente ativável/desativável pelo Administrador, sem impacto nas demais funcionalidades do sistema. A revisão das funcionalidades ativas é obrigatória anualmente, com registro formal. | ECA Digital Art. 17, §4º, VIII |
| RN23 | A escola encaminhante deve confirmar a presença do aluno em cada agendamento até o prazo configurado (default: 48 horas antes do atendimento). A não confirmação não cancela o agendamento, mas gera alerta automático na agenda da Secretaria. Toda confirmação ou tentativa de confirmação é registrada no sistema, substituindo o uso de WhatsApp para esse fim. | Necessidade operacional identificada no Questionário de Campo (Secretaria + Coordenação) |
| RN24 | A correção da Escala Portage é função integrada ao sistema, executada automaticamente no momento da submissão do formulário de encaminhamento. O resultado é vinculado ao registro da fila e ao prontuário do aluno, dispensando o uso da ferramenta auxiliar atualmente utilizada pela Coordenação. | Necessidade operacional identificada no Questionário de Campo (Coordenação) |
| RN25 | O sistema é a fonte de verdade dos registros do CMAE. Dados que hoje estão dispersos em Google Drive, WhatsApp ou planilhas pessoais devem ser progressivamente migrados ou substituídos pelo registro no sistema. Backup automático diário, com retenção mínima de 30 dias, é obrigatório. | Necessidade operacional · LGPD Art. 46 · Risco identificado no Questionário de Campo |
| RN26 | Toda solicitação dirigida ao Encarregado de Dados (DPO) ou exercício de direito do titular (LGPD Art. 18) gera protocolo único, registro auditável e tem prazo máximo de resposta de 15 dias, conforme LGPD Art. 19, II. Prorrogações exigem justificativa formal registrada. | LGPD Art. 18, 19, 41 |

# **8. Requisitos Não-Funcionais**

Requisitos de qualidade que o sistema deve atender. Não especificam implementação — são critérios de aceitação verificáveis independentemente da tecnologia.

## **8.1 Desempenho**

| **Funcionalidade** | **Critério de Desempenho** |
| --- | --- |
| Carregamento do painel principal (dashboard) | Abaixo de 3 segundos em condição normal de uso |
| Abertura do prontuário de um aluno | Abaixo de 2 segundos |
| Busca de aluno por nome ou CPF | Resultado em menos de 1 segundo |
| Exportação de relatório PDF (até 500 registros) | Concluída em menos de 10 segundos |
| Importação CSV do Educar Web (10.000 registros) | Concluída em menos de 5 minutos, com feedback de progresso |
| Upload de documento PDF ao prontuário | Concluído em menos de 5 segundos para arquivos até 10MB |
| Geração do comprovante de agendamento em PDF | Concluída em menos de 3 segundos |
| Cálculo automático do resultado da Escala Portage | Concluído em menos de 2 segundos após submissão do formulário |
| Carregamento das métricas do painel administrativo | Abaixo de 3 segundos para o período padrão (mês corrente) |

## **8.2 Disponibilidade e Continuidade**

- Disponibilidade mínima: 99% no horário de funcionamento do CMAE (segunda a sexta, 7h às 18h)

- O sistema deve ter rotina de backup automático diário dos dados, com retenção mínima de 30 dias

- Backups devem ser testados para restauração ao menos trimestralmente

- O sistema deve ser a fonte de verdade dos registros, não dependendo de serviços externos (Google Drive, WhatsApp) para armazenamento de dados operacionais

- Em caso de falha, o tempo máximo de recuperação (RTO) deve ser de 4 horas

- Perda máxima de dados aceitável (RPO): 24 horas (dados do dia anterior sempre recuperáveis)

- Janelas de manutenção devem ser planejadas fora do horário de funcionamento

## **8.3 Usabilidade**

- Interface inteiramente em português brasileiro

- Fluxos críticos (registrar evolução de sessão, agendar atendimento, confirmar presença) devem ser concluíveis em no máximo 3 cliques a partir do ponto de entrada

- O sistema deve funcionar em navegadores modernos: Chrome, Firefox, Edge e Safari (versões dos últimos 2 anos)

- O sistema deve ser responsivo e utilizável em tablets e celulares — profissionais de campo e Secretaria devem conseguir registrar sessões e digitalizar documentos em dispositivo móvel

- Upload de documentos deve suportar arrastar e soltar, bem como captura direta via câmera do dispositivo

- Mensagens de erro devem ser claras, em linguagem não técnica, orientando o usuário sobre o que fazer

- Linguagem do Portal do Responsável deve ser especialmente acessível, considerando que o público inclui responsáveis com diferentes níveis de letramento digital

## **8.4 Manutenibilidade**

- O código-fonte deve ser documentado com comentários explicativos das regras de negócio

- Regras de negócio devem ser testadas com testes automatizados antes de cada entrega

- O sistema deve ter ambiente de testes separado do ambiente de produção

- Alterações que impactem fluxos críticos (prontuário, fila, agenda, direitos do titular) devem ser testadas com usuários do CMAE antes de entrar em produção

## **8.5 Escalabilidade**

- O sistema deve suportar no mínimo 100 usuários simultâneos sem degradação de desempenho

- O banco de dados deve comportar pelo menos 10 anos de histórico de atendimentos sem necessidade de arquivamento (considerando o prazo de retenção do prontuário clínico definido na Seção 6.1.5)

- O armazenamento de documentos deve comportar pelo menos 100GB de laudos e PDFs

## **8.6 Portabilidade e Interoperabilidade**

- Todos os dados do sistema devem ser exportáveis em formatos abertos (CSV, JSON, PDF) mediante solicitação da gestão

- O sistema deve expor uma API que permita integração com o Educar Web da Abase Sistemas (conforme Cláusula 7.1-i do CT25PMF99)

- Relatórios para o Censo Escolar devem ser exportados em formato compatível com os sistemas INEP/MEC vigentes

- O Portal do Responsável deve oferecer função de portabilidade dos dados (LGPD Art. 18, V) em formato estruturado (JSON + PDF)

# **9. Integração com o Educar Web**

O Município de Fraiburgo possui contrato com a Abase Sistemas e Soluções Ltda (CT25PMF99) para o Sistema de Gestão Educacional Educar Web. A integração entre o Synapse EduCare e o Educar Web é estratégica para eliminar a duplicação de cadastros e garantir a consistência dos dados do aluno nos dois sistemas.

## **9.1 Fundamento Legal da Integração**

A Cláusula 7.1-i do CT25PMF99 estabelece obrigação contratual da Abase de disponibilizar APIs/Web Services e documentação técnica para integração com sistemas indicados pela Prefeitura, sem custo adicional. Este direito deve ser exercido formalmente pela Secretaria de Educação com solicitação escrita à Abase.

## **9.2 Dados do Educar Web de Interesse para o CMAE**

| **Campo Educar Web** | **Campo no Synapse EduCare** | **Observação** |
| --- | --- | --- |
| co_pessoa_fisica | Identificador único do aluno | Usar como referência para sincronização |
| nm_pessoa | Nome completo |  |
| nu_cpf | CPF | Chave de unicidade — RN01 |
| dt_nascimento | Data de nascimento | Define qual formulário Portage é apresentado |
| co_entidade | Identificador da escola de origem |  |
| nm_entidade | Nome da escola de origem | Armazenado localmente para exibição rápida |
| ds_serie / ds_turma | Turma |  |
| ds_turno | Turno (Matutino / Vespertino / Integral) |  |
| co_matricula | Número de matrícula |  |
| tp_etnia | Etnia (categorias INEP) | Importante para o Censo Escolar |
| co_inep | Código INEP do aluno |  |
| nu_nis | NIS | Útil para o Serviço Social |
| CadÚnico Municipal | Código do CadÚnico | Carregado na implantação do Educar Web conforme CT25PMF99, Cláusula 2.4.1-b |

## **9.3 Níveis de Integração**

| **Nível** | **Descrição** | **Status** | **Dependência** |
| --- | --- | --- | --- |
| Nível 1 — Importação CSV | Importação manual de arquivo CSV exportado do Educar Web para o Synapse. Operação periódica, sob demanda da administração | Disponível na versão 1.0 | Nenhuma — independe da Abase |
| Nível 2 — Leitura direta via banco | Acesso de leitura ao banco PostgreSQL do Educar Web para sincronização automatizada | Fase 2 — após autorização da Secretaria de Educação | Autorização formal da Secretaria + configuração de acesso pela Abase |
| Nível 3 — API REST da Abase | Integração bidirecional via API REST documentada pela Abase, com sincronização em tempo real ou programada | Fase 2 — após solicitação formal (Cláusula 7.1-i do CT25PMF99) | Solicitação formal da Secretaria à Abase + documentação técnica da API |

## **9.4 Regras de Integração**

- A importação/sincronização nunca sobrescreve dados clínicos existentes no Synapse — apenas dados cadastrais e escolares são atualizados (RN02)

- Em caso de conflito entre dados do Educar Web e dados do Synapse no campo CPF, o sistema deve alertar o administrador para resolução manual

- A frequência de sincronização (quando automática) deve ser configurável pela administração

- Após cada importação/sincronização, um relatório de divergências deve ser gerado e disponibilizado ao administrador

- Compartilhamentos com o Educar Web são registrados no histórico de compartilhamentos visível ao titular (LGPD Art. 18, VII)

# **10. Roadmap de Produto e Itens Pendentes**

## **10.1 Versões Planejadas**

| **Versão** | **Foco** | **Módulos Incluídos** | **Pré-requisito** |
| --- | --- | --- | --- |
| v1.0 — MVP | Fluxo core do CMAE operacional + conformidade LGPD/ECA Digital | M1 Cadastro (incluindo M1.6 upload na recepção) · M2 Fila de Espera (com correção automática Portage) · M3 Agenda (com confirmação de presença pela escola e comprovante PDF) · M4 Prontuário · M5 PEI/Planos · M6 Auxiliar Educacional · M7 Painel e Relatórios (com métricas administrativas) · Painel de Direitos do Titular e canal do DPO | Respostas do questionário de campo com profissionais clínicos · RIPD elaborado |
| v1.1 — Complemento de Campo | Formulários específicos por especialidade completos | Extensão do M4 (formulários de avaliação de todas as especialidades com campos finalizados) | Análise das respostas do questionário de campo |
| v2.0 — Inteligência e Integração | IA assistiva e integração automatizada com Educar Web | M8 Assistente de IA (com ativação granular e revisão anual) · Nível 2 ou 3 de integração com Educar Web | Definição de infraestrutura e modelos · Solicitação formal à Abase · Atualização do RIPD para incluir tratamentos de IA |

## **10.2 Itens Pendentes — Aguardando Questionário de Campo**

Os itens abaixo não podem ser especificados completamente até o recebimento das respostas dos profissionais clínicos do CMAE ao questionário de mapeamento de processos. As respostas da Coordenadora e da Secretária já foram incorporadas a esta v2.1.

| **Item Pendente** | **Impacto no Sistema** | **Módulo Afetado** |
| --- | --- | --- |
| Campos específicos de cada formulário de avaliação por especialidade | Define os campos estruturados de cada aba de avaliação no prontuário | M4 — Prontuário (Avaliações) |
| Instrumentos e protocolos utilizados por cada especialidade | Define quais instrumentos aparecem como opção no formulário de avaliação | M4 — Prontuário (Avaliações) |
| Critério de 'progresso' por especialidade | Define as opções do indicador de progresso específico por área | M4 — Sessões |
| Estrutura dos relatórios por destinatário (escola, família, Secretaria) | Define os templates de relatório em PDF de cada tipo | M7 — Relatórios |
| Fluxo exato de triagem multidisciplinar | Define as etapas e campos do registro de triagem | M2 — Fila / M3 — Agenda |
| Necessidade de mensageria ou notificação interna entre profissionais | Pode gerar novo módulo ou extensão do prontuário | M4 — Prontuário |
| Campos específicos do Serviço Social além da estrutura familiar | Completa o formulário de avaliação social | M4 — Avaliações (Serviço Social) |
| Escalas adicionais usadas na Estimulação Precoce (além de Portage e Denver II) | Adiciona instrumentos ao formulário de avaliação | M4 — Avaliações (Estimulação Precoce) |
| Frequência de atendimento por especialidade | Define lógica de recorrência padrão na agenda | M3 — Agenda |
| Formulário de encaminhamento para o Ensino Fundamental | Estrutura o formulário para alunos de 6 anos ou mais | M2 — Fila de Espera |
| Como profissionais clínicos capturam evoluções hoje (Word? Papel? Drive?) | Define o ponto de partida do prontuário eletrônico | M4 — Prontuário |
| Como o PEI é construído colaborativamente na prática | Define fluxo de coautoria do plano | M5 — Planos |

## **10.3 Decisões em Aberto — Especificação Técnica Separada**

Os itens abaixo são decisões de implementação que serão registradas em documento separado (Especificação Técnica), após avaliação de hardware, hospedagem, custo e privacidade:

- Linguagem de programação e framework de desenvolvimento (decidido em ADR-001: Django + PostgreSQL)

- Banco de dados (sistema gerenciador e configuração) (decidido em ADR-001)

- Infraestrutura de hospedagem: servidor local da Prefeitura vs. VPS nacional vs. nuvem

- Modelo e plataforma de IA (local, nacional ou externo) e requisitos mínimos de hardware

- Estratégia de backup, monitoramento e recuperação de desastres

- Certificado SSL, domínio e acesso externo (VPN ou acesso aberto com autenticação forte)

- Procedimentos operacionais detalhados de resposta a incidentes (ESPECIFICACAO_DE_SEGURANCA.md)

## **10.4 Documentos Correlatos a Elaborar**

| **Documento** | **Status** | **Prioridade** |
| --- | --- | --- |
| SPEC_COMPORTAMENTAL.md (Given/When/Then por funcionalidade) | A elaborar | Alta |
| MODELO_FISICO_POSTGRESQL.md | A elaborar | Alta |
| ESPECIFICACAO_DE_SEGURANCA.md (resposta a incidentes, política de senhas, 2FA) | A elaborar | Alta |
| DESIGN_SYSTEM.md | A elaborar | Média |
| CLAUDE.md (contexto persistente para Claude Code) | A elaborar | Alta |
| Relatório de Impacto à Proteção de Dados (RIPD) | A elaborar | Alta (entregável obrigatório) |
| Termo de Consentimento Específico para Tratamento de Dados (versão 1.0) | A elaborar | Alta (entregável obrigatório) |
| Política de Privacidade pública do Synapse EduCare | A elaborar | Alta (entregável obrigatório) |

# **11. Glossário**

| **Termo** | **Definição** |
| --- | --- |
| AEE | Atendimento Educacional Especializado — serviço complementar/suplementar ao ensino regular para alunos com deficiência, TGD ou altas habilidades, realizado preferencialmente no turno inverso |
| ANPD | Autoridade Nacional de Proteção de Dados — autarquia federal responsável por fiscalizar o cumprimento da LGPD |
| CadÚnico | Cadastro Único para Programas Sociais do Governo Federal — base de dados de famílias em situação de vulnerabilidade |
| CID | Classificação Internacional de Doenças (versão 10 ou 11) — sistema de codificação de diagnósticos médicos |
| CMAE | Centro Municipal de Atendimento Especializado Bruno Caldart Caetano da Silva — unidade multidisciplinar da Secretaria Municipal de Educação de Fraiburgo/SC, criado pela Lei 2654/2024 |
| CT25PMF99 | Contrato entre o Município de Fraiburgo e a Abase Sistemas e Soluções Ltda para o Sistema de Gestão Educacional Educar Web, assinado em 23/09/2025 |
| DPO / Encarregado de Dados | Pessoa indicada pelo controlador para atuar como canal de comunicação entre controlador, titulares e ANPD (LGPD Art. 41) |
| ECA Digital | Lei nº 15.211/2025 — Estatuto Digital da Criança e do Adolescente; amplia a proteção integral de menores no ambiente digital |
| EDM | Escala de Desenvolvimento Motor — instrumento de avaliação psicomotora para crianças de 2 a 11 anos, adotado pelo município pela Res. CME 003/2011 |
| Escala Portage | Inventário Operacionalizado Portage — instrumento de avaliação do desenvolvimento infantil de 0 a 6 anos, com itens nas áreas de Socialização, Linguagem, Autocuidados, Cognição e Desenvolvimento Motor. Adotado no município como formulário de encaminhamento para a Educação Infantil |
| Estimulação Precoce | Programa de acompanhamento e intervenção multidisciplinar para crianças de 0 a 3 anos 11 meses e 29 dias com risco neurológico ou atraso no desenvolvimento |
| INEP | Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira — responsável pelo Censo Escolar anual |
| LGPD | Lei Geral de Proteção de Dados Pessoais — Lei Federal nº 13.709/2018 |
| PEI | Plano Educacional Individualizado — documento obrigatório para alunos da Educação Especial (Res. CME 001/2023), que organiza metas e estratégias de inclusão e aprendizagem |
| Perfilamento | Tratamento de dados pessoais (automatizado ou não) para avaliar aspectos de uma pessoa e classificá-la em grupo ou perfil. Vedado para crianças e adolescentes pelo ECA Digital, Art. 26 |
| Privacy by default | Princípio segundo o qual o sistema deve operar, por padrão, no nível máximo de proteção de dados disponível (ECA Digital Art. 7º) |
| PRD | Product Requirements Document — Documento de Requisitos do Produto. Descreve o QUÊ o sistema deve fazer, independente do COMO implementar |
| RBAC | Role-Based Access Control — controle de acesso baseado em papéis/perfis de usuário |
| RIPD | Relatório de Impacto à Proteção de Dados Pessoais — artefato exigido pela LGPD Art. 38 e pelo ECA Digital Art. 16 para tratamentos que envolvem dados sensíveis de menores |
| RLS | Row-Level Security — segurança em nível de linha no banco de dados, garantindo isolamento de dados entre perfis |
| RPO | Recovery Point Objective — perda máxima de dados aceitável em caso de falha (tempo desde o último backup válido) |
| RTO | Recovery Time Objective — tempo máximo aceitável para restauração do sistema após uma falha |
| Titular dos dados | Pessoa natural a quem se referem os dados pessoais (LGPD Art. 5º, V). No contexto do Synapse EduCare, é o aluno; o exercício dos direitos é realizado pelo responsável legal enquanto o titular for menor de idade |
| TGD | Transtornos Globais do Desenvolvimento — inclui TEA (Transtorno do Espectro Autista), Síndrome de Asperger, Síndrome de Rett, TID (psicoses) e TID sem outra especificação |
| TEA | Transtorno do Espectro Autista |
| TDAH | Transtorno do Déficit de Atenção com Hiperatividade |

# **12. Referências Documentais**

| **Documento** | **Tipo** | **Data / Versão** | **Relevância** |
| --- | --- | --- | --- |
| Lei Municipal nº 2654/2024 | Lei Ordinária Municipal | 07/05/2024 | Cria o CMAE; define seus objetivos e vinculação institucional |
| Instrução CME 001/2024 | Instrução Normativa | 03/05/2024 | Regulamenta o CMAE: equipe, atribuições por especialidade, fluxo de atendimento |
| Resolução CME 002/2024 | Resolução do CME | 03/05/2024 | AEE para Educação Infantil (4–6 anos) |
| Resolução CME 003/2024 | Resolução do CME | 03/05/2024 | Estimulação Precoce (0–3 anos) |
| Resolução CME 001/2023 | Resolução do CME | 29/08/2023 | Obrigatoriedade do PEI para alunos da Educação Especial |
| Resolução CME 003/2022 | Resolução do CME | 22/03/2022 | Auxiliar Educacional: critérios e fluxo de concessão |
| Resolução CME 007/2021 | Resolução do CME | 19/03/2021 | Diretrizes Curriculares da Educação Inclusiva — define público-alvo ampliado |
| Resolução CME 002/2011 | Resolução do CME | 12/04/2011 | Regulamenta o AEE nas escolas municipais; define avaliação semestral |
| Resolução CME 003/2011 | Resolução do CME | 18/08/2011 | Projeto de Avaliação Motora (EDM) |
| Contrato CT25PMF99 | Contrato Municipal | 23/09/2025 | Contrato Educar Web (Abase): prevê API para integração (Cláusula 7.1-i) e infraestrutura técnica |
| Lei Federal nº 14.254/2021 | Lei Federal | 30/11/2021 | Acompanhamento integral de alunos com TDAH, Dislexia e transtornos de aprendizagem |
| LGPD — Lei nº 13.709/2018 | Lei Federal | 14/08/2018 | Lei Geral de Proteção de Dados Pessoais — referência integral aplicada nas Seções 6.1 e 7 (RN19, RN20, RN26) |
| ECA Digital — Lei nº 15.211/2025 | Lei Federal | 17/09/2025 | Estatuto Digital da Criança e do Adolescente — referência integral aplicada nas Seções 6.2 e 7 (RN21, RN22) |
| Formulários Diagnóstico Portage (0–5 anos) | Formulários municipais | Vigente | Instrumento de encaminhamento para Educação Infantil; base do M2 |
| Questionário de Mapeamento de Processos — Respostas Coordenação e Secretaria | Pesquisa de campo | 27/04/2026 | Base dos requisitos novos incorporados na v2.1 (RN23, RN24, RN25, M1.6, M3.1, M3.2, métricas obrigatórias M7) |
| requisitos_v1.md | Documento interno | 2026 | Levantamento inicial de requisitos com a coordenação do CMAE |
| ADR.md | Documento interno | 2026 | Decisões arquiteturais ADR-001 a ADR-008 |
| MODELO_CONCEITUAL_DE_DADOS.md | Documento interno | 2026 | Entidades, atributos e relacionamentos |

*Synapse EduCare — PRD v2.1*

*CMAE Fraiburgo/SC · Secretaria Municipal de Educação, Cultura e Esportes*

Secretaria Municipal de Educação, Cultura e Esportes  ·  Fraiburgo  ·  Santa Catarina
