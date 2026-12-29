# Registro Mestre dos Agentes --- FormNex

**Arquivo-alvo:** `docs/REGISTRO_MESTRE_AGENTES.md`\
**Projeto:** FormNex BR\
**Versão:** 0.1 --- linha de base inicial\
**Data:** 29/12/2026

> Referência central de continuidade do desenvolvimento. Consultar antes
> de iniciar tarefas dos agentes/NCA; atualizar ao concluir cada tarefa.
> Não repetir diagnósticos já concluídos sem mudança ou motivo técnico
> documentado.

## 1. Regras de continuidade

1.  Distinguir **implementado**, **testado**, **validado**, **pendente**
    e **a confirmar**.
2.  Código escrito não significa tarefa validada: registrar testes e
    resultados.
3.  Não alterar banco, permissões ou funções antes de mapear
    dependências, impactos e reversão.
4.  Ao encerrar cada sessão, registrar o que mudou, o que foi testado, o
    resultado e a próxima tarefa executável.
5.  Na retomada, consultar este documento e continuar da próxima tarefa
    aberta. Não reabrir etapas concluídas sem evidência de mudança ou
    falha.

## 2. Princípios e decisões institucionais

-   Metodologia: **Capacidade → Evidência → Conhecimento → Decisão**.
-   Inteligência FormNex apoia decisões; não substitui a autoridade
    humana.
-   Privacidade desde a Concepção (Privacy by Design) e observância da
    LGPD.
-   **Agente de Trabalho:** coleta, monitora e organiza informações.
-   **Inteligência FormNex:** analisa, cruza evidências e produz
    conhecimento.
-   Capacidade técnica de tratar dados não constitui autorização para
    fazê-lo.

### Família de agentes

-   **AGAF-001:** Agente Administrador da Inteligência FormNex.
-   **AGOF-002:** Agente de Oportunidades; não realiza diretamente
    pesquisas de vagas ou concursos.
    -   **AGOF-002-A:** pesquisa e acompanha concursos públicos e PSS
        municipais, estaduais e federais.
    -   **AGOF-002-B:** pesquisa e acompanha vagas de emprego e demais
        oportunidades, especialmente no setor privado.
-   **AGQF-003:** Agente de Qualificação.
-   A arquitetura institucional registra 12 agentes, incluindo
    especialistas linguísticos. Conferir a arquitetura vigente antes de
    alterar o inventário dos especialistas.

### Identidade, autenticação e autoridade

-   Cada agente possui identidade técnica própria e permanente:
    `agentes.id` (UUID).
-   A infraestrutura de execução pode ser centralizada; identidade,
    permissões e auditoria permanecem individualizadas.
-   Não criar conta Supabase Auth individual para cada agente como
    requisito de identidade técnica.
-   `agentes.auth_user_id` é vínculo opcional com usuário humano, não a
    identidade primária do agente.
-   Agentes não acessam tabelas diretamente. Operam por funções
    controladas no backend.
-   Validar identidade, organização, competência, autoridade,
    finalidade, escopo e aprovação humana quando exigida.
-   `service_role` permanece exclusivamente no backend confiável; nunca
    no navegador, frontend ou código público.
-   Autenticação não equivale a autorização.
-   O proprietário controla a concessão de acessos; administração humana
    e permissões operacionais dos agentes são separadas.

### Outras decisões preservadas

-   **Viabilidade Prévia de Atendimento:** antes de aceitar apresentação
    de candidatos em até 24 horas, verificar disponibilidade,
    quantidade, qualidade, atualização e compatibilidade dos perfis e
    evidências.
-   Hierarquia dos agentes e controle operacional são etapas próprias,
    sem antecipar decisões na etapa de identidade técnica.

## 3. Inventário técnico recuperado

As informações abaixo foram recuperadas de conversas e resultados
anteriores. Onde não há evidência atual suficiente, o estado está
marcado como **a confirmar**.

### Backend / NCA

  -----------------------------------------------------------------------------------------
  Item                        Estado                  Observação
  --------------------------- ----------------------- -------------------------------------
  Serviço `nca-service`       A confirmar             Histórico registra desenvolvimento e
                                                      testes; conferir código e comandos
                                                      atuais.

  Autenticação Supabase       A confirmar             Histórico registra
                                                      `supabaseAuth.auth.getUser(token)`.

  Rota `/health`              A confirmar             Histórico registra endpoint de saúde.

  Rota `/v1/identidade`       A confirmar             Histórico registra retorno
                                                      autenticado com autoridade
                                                      `NAO_AVALIADA`.

  Rota                        A confirmar             Histórico registra validação de
  `/v1/agente/identidade`                             agente e consulta de vínculos ativos.

  `nca_avaliar_solicitacao`   A confirmar             Função registrada no histórico;
                                                      conferir definição instalada.

  `nca_validar_execucao`      A confirmar             Função registrada no histórico;
                                                      conferir definição instalada.

  `nca_decidir_solicitacao`   A confirmar             Função registrada no histórico;
                                                      conferir definição instalada.
  -----------------------------------------------------------------------------------------

**Cuidado:** há trechos históricos de funções SQL em versões diferentes.
Não substituir definições atuais por cópias antigas sem comparar código,
permissões e testes.

### Tabelas analisadas no Supabase

Foram examinadas em 29/12/2026:

-   `agentes`
-   `agentes_organizacoes`
-   `agof_execucoes`
-   `competencias_agentes`
-   `concessoes_autoridade`
-   `registros_auditoria_nca`
-   `solicitacoes_autorizacao`

#### Estruturas e constraints confirmadas

**`agentes`** - `id` UUID, PK, default `gen_random_uuid()`. - `codigo`
texto obrigatório e UNIQUE; `nome` obrigatório; `descricao` opcional. -
`status` default `inativo`; CHECK: `ativo`, `suspenso`, `inativo`. -
`criado_em`, `atualizado_em`. - `auth_user_id` UUID opcional; FK para
`auth.users(id)` com `ON DELETE RESTRICT`; UNIQUE.

**`agentes_organizacoes`** - `id` UUID PK. - `agente_id` FK para
`agentes(id)`; `organizacao_id` FK para `organizacoes(id)`; ambas
`ON DELETE RESTRICT`. - `status` CHECK: `ativo`, `suspenso`, `inativo`;
`criado_em`; `papel`. - UNIQUE (`agente_id`, `organizacao_id`).

**`competencias_agentes`** - `id` UUID PK. - `agente_organizacao_id` FK
para `agentes_organizacoes(id)`, `ON DELETE RESTRICT`. - `competencia`
obrigatória; `descricao` opcional. - `status` CHECK: `ativa`,
`suspensa`, `revogada`. - `concedida_por` UUID opcional, sem FK
identificada no inventário de constraints. - `concedida_em`,
`validade_ate`. - UNIQUE (`agente_organizacao_id`, `competencia`).

**`concessoes_autoridade`** - `id` UUID PK. - `agente_organizacao_id` FK
para `agentes_organizacoes(id)`. - `competencia_id` FK para
`competencias_agentes(id)`, opcional. - `recurso`, `operacao`, `escopo`,
`finalidade`. - `concedida_por` UUID obrigatório, sem FK identificada no
inventário. - Datas de concessão/validade; CHECK: `fim_validade` NULL ou
posterior a `inicio_validade`. - `status` CHECK: `ativa`, `suspensa`,
`revogada`. - `aprovacao_humana_obrigatoria` default true. - FKs com
`ON DELETE RESTRICT`.

**`agof_execucoes`** - `id` UUID PK. - `agente_organizacao_id` FK para
`agentes_organizacoes(id)`. - `coleta_id` FK para `coletas_dados(id)`,
opcional. - `tipo_operacao` CHECK: `pesquisa`, `monitoramento`,
`verificacao`, `revisao_final`, `integridade`. - `status` CHECK:
`iniciada`, `em_execucao`, `concluida`, `parcial`, `falhou`,
`cancelada`. - `iniciada_em`, `finalizada_em`; CHECK impede finalização
anterior ao início. - `registros_analisados` e
`oportunidades_encontradas` com CHECK para valores não negativos. -
`justificativa`, `detalhes` JSONB, `correlation_id`, `criado_em`.

**`registros_auditoria_nca`** - `id` UUID PK. - Campos: `evento`,
`ator_tipo`, `ator_id`, `agente_id`, `organizacao_id`, `solicitacao_id`,
`operacao`, `resultado`, `justificativa`, `correlation_id`, `detalhes`,
`registrado_em`. - `ator_tipo` CHECK: `agente`, `administrador`,
`sistema`. - FKs para `agentes`, `organizacoes` e
`solicitacoes_autorizacao`, com `ON DELETE RESTRICT`.

**`solicitacoes_autorizacao`** - `id` UUID PK. - FKs:
`agente_organizacao_id` para `agentes_organizacoes`; `organizacao_id`
para `organizacoes`; `solicitada_por_agente_id` para `agentes`;
`solicitada_por_usuario_id` para `auth.users`; `solicitacao_anterior_id`
autorreferente. - Campos de operação, recurso, finalidade, escopo,
autoridade solicitada, justificativa, status, datas e
`correlation_id`. - CHECK de status: `recebida`, `incompleta`,
`aguardando_aprovacao`, `aprovada`, `recusada`, `expirada`, `executada`,
`bloqueada`. - CHECK de `origem_tipo`: `agente`, `administrador`. -
CHECK de consistência: origem `agente` exige usuário NULL e agente
preenchido; origem `administrador` exige usuário e agente preenchidos.

### Segurança: resultados já obtidos em 29/12/2026

-   RLS habilitado nas sete tabelas (`relrowsecurity = true`).
-   `FORCE ROW LEVEL SECURITY` desabilitado nas sete.
-   Nenhuma política RLS encontrada nas sete tabelas consultadas.
-   `anon` e `authenticated` sem SELECT/INSERT/UPDATE/DELETE nas sete
    tabelas.
-   `service_role` com SELECT explícito somente em `agentes`; demais
    permissões consultadas estavam false.
-   Proprietário das sete tabelas: `postgres`.
-   `relacl` NULL em `agof_execucoes` significa ausência de ACL
    explícita registrada, não ausência de tabela ou proprietário.
-   Três agentes cadastrados; todos sem `auth_user_id`; nenhuma
    duplicação identificada.
-   UNIQUE em `auth_user_id` permite múltiplos NULL no PostgreSQL.

**Conclusão provisória:** o estado observado é compatível com acesso
restrito. Não conceder privilégios amplos nem criar políticas RLS por
conveniência. Preservar o acesso por funções controladas no backend.

## 4. Pontos de atenção ainda não decididos

1.  `competencias_agentes.concedida_por` e
    `concessoes_autoridade.concedida_por` são UUIDs sem FK identificada.
    Verificar como as funções validam a autoria e qual entidade deve ser
    referenciada.
2.  O CHECK de origem em `solicitacoes_autorizacao` exige
    `solicitada_por_agente_id` também para origem `administrador`.
    Confirmar se isso é intencional.
3.  A consulta de triggers foi proposta, mas seu resultado ainda não
    está registrado.
4.  Inventariar funções/RPC, `SECURITY DEFINER`, `search_path`,
    proprietário, EXECUTE grants e exposição pela API.
5.  Conferir default privileges e privilégios de schema.
6.  Verificar proteção contra alteração/exclusão indevida da auditoria.
7.  Validar atomicidade, consumo único de aprovação e vínculo entre
    solicitação aprovada e operação executada.

## 5. Backlog de desenvolvimento

### A --- Fechar diagnóstico de segurança sem repetir consultas concluídas

-   [ ] Registrar o resultado da consulta de triggers nas sete tabelas.
-   [ ] Inventariar funções/RPC do NCA e dos agentes.
-   [ ] Conferir `SECURITY DEFINER`/`INVOKER`, `search_path`,
    proprietário e EXECUTE grants.
-   [ ] Conferir default privileges e privilégios de schema.
-   [ ] Verificar validação da identidade do chamador nas funções.
-   [ ] Registrar evidências e fechar o diagnóstico.

### B --- Validar autorização e execução

-   [ ] Comparar definições instaladas de `nca_avaliar_solicitacao`,
    `nca_validar_execucao` e `nca_decidir_solicitacao` com o backend.
-   [ ] Confirmar que o backend não confia em `agente_id` arbitrário
    enviado pelo cliente.
-   [ ] Verificar competência, concessão, recurso, operação, escopo,
    finalidade e validade.
-   [ ] Verificar aprovação humana e prevenção de autoaprovação.
-   [ ] Verificar consumo único da aprovação e vínculo com a execução.
-   [ ] Testar concorrência, repetição de chamadas, falhas e auditoria.
-   [ ] Registrar testes positivos e negativos.

### C --- Identidade técnica

-   [x] Confirmar `agentes.id` UUID como PK.
-   [x] Confirmar `auth_user_id` opcional e UNIQUE.
-   [x] Confirmar três agentes sem vínculo Auth e sem duplicações na
    consulta de 29/12/2026.
-   [ ] Definir e validar mecanismo definitivo de autenticação técnica
    do agente no backend.
-   [ ] Validar ciclo de vida: criação, ativação, suspensão, revogação e
    rotação de credenciais.

### D --- Hierarquia dos agentes (pendente deliberadamente)

-   [ ] Formalizar relação hierárquica entre AGAF-001, agentes
    principais e especialistas.
-   [ ] Definir coordenação, delegação, supervisão e execução.
-   [ ] Garantir que hierarquia não conceda automaticamente competência
    ou autoridade.
-   [ ] Preservar autonomia da decisão humana.

### E --- Controle operacional (pendente deliberadamente)

-   [ ] Modelar relações entre execuções, falhas, revisões e
    autorizações.
-   [ ] Definir estados e transições permitidas.
-   [ ] Definir correlação e rastreabilidade ponta a ponta.
-   [ ] Definir retentativas, cancelamento, revisão e recuperação.
-   [ ] Garantir auditoria de cada transição relevante.

## 6. Próxima tarefa

**Próxima tarefa recomendada:** inventariar as funções/RPC atuais do NCA
e suas permissões de execução, aproveitando os resultados já obtidos de
RLS e grants.

A consulta de triggers já foi fornecida, mas o resultado ainda não foi
recebido. Não repetir sem antes verificar se foi executada.

O inventário deve registrar, para cada função relevante: nome e
assinatura, retorno, linguagem, proprietário,
`SECURITY DEFINER`/`INVOKER`, `search_path`, permissões EXECUTE,
exposição/caminho de chamada pelo backend, finalidade, validações e
testes.

**Critério de conclusão:** cada função relevante deve ter chamadores
autorizados, validações, permissões e testes identificados. Só então
decidir se há alteração necessária.

## 7. Histórico de sessões

  -----------------------------------------------------------------------------------------------------
  Data         Tarefa            Alterações/arquivos   Evidências          Estado         Próximo passo
  ------------ ----------------- --------------------- ------------------- -------------- -------------
  29/12/2026   Consolidação      Este documento, v0.1  Consultas de        Diagnóstico    Inventariar
               inicial e revisão                       colunas, FKs, RLS,  parcial        funções/RPC e
               de                                      policies, grants,   consolidado;   permissões
               constraints/RLS                         proprietários/ACL e triggers e     
                                                       constraints         funções        
                                                       compartilhadas pelo pendentes      
                                                       usuário                            

  -----------------------------------------------------------------------------------------------------

## 8. Regra para toda retomada

A pergunta inicial será: **"Qual é a próxima tarefa aberta neste
registro e houve alguma alteração desde a última validação?"**

Avançar a partir das evidências registradas. Não reabrir etapas
concluídas sem motivo técnico documentado.

------------------------------------------------------------------------

**Nota de integridade:** esta é a linha de base consolidada com
informações recuperadas até 29/12/2026. Itens históricos sem evidência
atual foram marcados como "a confirmar". Antes de alterações críticas,
conferir o código e o ambiente atuais.
