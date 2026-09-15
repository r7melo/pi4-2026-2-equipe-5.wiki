# Backlog de Demandas - Funcionalidades (RF)

### [RF-01] Autenticação e Perfis de Acesso
* **Descrição:** Implementar sistema de login e definição de papéis de usuário (Administrador, Engenharia/Obras, Financeiro, Visualizador/Leitor)[cite: 1].
* **Tarefas:**
  * **Backend (Lucas, Cainã, Kaike):** Criar tabelas/coleções de usuários e perfis, e implementar geração e validação de token (ex: JWT).
  * **Frontend (Railton, Humberto):** Desenvolver tela de login e armazenar a sessão do usuário de forma segura.
  * **QA (Luis):** Validar login com credenciais válidas/inválidas e expiração do token.

### [RF-02] Controle de Permissões (RBAC)
* **Descrição:** Restringir ações de criar, mover, editar e excluir baseado no perfil do usuário logado[cite: 1].
* **Tarefas:**
  * **Backend:** Implementar middlewares/interceptors nas rotas para validar permissões antes de executar a ação.
  * **Frontend:** Ocultar botões e bloquear rotas na interface para usuários sem permissão.
  * **QA:** Tentar forçar ações não permitidas (via interface e via API) para cada perfil.

### [RF-03] Gestão de Clientes e Obras (Contratos)
* **Descrição:** Criar o CRUD para cadastro de obras, incluindo cidade, datas, prazos e quantidade de equipamentos[cite: 1].
* **Tarefas:**
  * **Backend:** Desenvolver endpoints (GET, POST, PUT, DELETE) para gestão de obras e modelar no banco de dados.
  * **Frontend:** Criar formulário de cadastro e listagem de obras com validação de campos.
  * **QA:** Testar os limites dos campos, validações de data e persistência correta dos dados.

### [RF-04] Funil de Obras (Kanban)
* **Descrição:** Implementar a visualização das obras em formato de colunas (Material Comprado, No Depósito, Separado, Em Andamento, Concluído)[cite: 1].
* **Tarefas:**
  * **Backend:** Criar endpoint para retornar as obras agrupadas por status e rota para atualização de status (drag-and-drop).
  * **Frontend:** Desenvolver interface Kanban iterativa permitindo arrastar os cards entre as colunas.
  * **QA:** Validar a movimentação dos cards e garantir que o status seja salvo no banco de dados.

### [RF-05] Raia de Assistência/Manutenção
* **Descrição:** Criar uma esteira separada no Kanban exclusivamente para os chamados de pós-instalação[cite: 1].
* **Tarefas:**
  * **Backend:** Adicionar flag/tipo para diferenciar Obras Novas de Chamados de Manutenção.
  * **Frontend:** Implementar uma "swimlane" (raia horizontal) ou aba separada no Kanban para esses chamados.
  * **QA:** Garantir que obras normais e manutenções não se misturem indevidamente nas visualizações.

### [RF-06] Rastreio de Materiais
* **Descrição:** Adicionar indicadores visuais (cores) nos cards/obras sinalizando a situação do material (comprado, em trânsito, no depósito)[cite: 1].
* **Tarefas:**
  * **Backend:** Adicionar atributo de status do material à entidade da obra.
  * **Frontend:** Renderizar tags coloridas nos cards do Kanban baseadas nesse status.
  * **QA:** Testar a alteração do status do material e verificar a atualização visual imediata.

### [RF-07] Diagrama de Gantt (Alocação de Equipes)
* **Descrição:** Desenvolver o gráfico de Gantt nativo para planejar dias de trabalho e alocar equipes por cliente[cite: 1].
* **Tarefas:**
  * **Backend:** Criar estrutura de dados para agendamentos (data início, data fim, equipe responsável, obra).
  * **Frontend:** Integrar ou desenvolver componente de Gantt interativo.
  * **QA:** Testar sobreposição de agendamentos e visualização em diferentes resoluções.

### [RF-08] Cálculo Automático de Duração
* **Descrição:** Criar lógica para estimar o tempo da instalação com base na quantidade de painéis inserida no contrato[cite: 1].
* **Tarefas:**
  * **Backend:** Implementar função de cálculo no momento da criação da obra (ex: ~9 painéis = 1 dia). Parametrizar esse valor no sistema.
  * **Frontend:** Exibir a duração estimada sugerida ao planejar a obra no Gantt.
  * **QA:** Testar o cálculo com diferentes quantidades (números inteiros, quebrados e limites extremos).

### [RF-09] Reordenação no Gantt e Propagação de Atrasos
* **Descrição:** Permitir arrastar os blocos no Gantt e recalcular automaticamente as obras seguintes, pulando finais de semana[cite: 1].
* **Tarefas:**
  * **Backend:** Criar algoritmo de recálculo em cascata para agendamentos dependentes, ignorando sábados/domingos.
  * **Frontend:** Atualizar dinamicamente a view do Gantt após o drag-and-drop.
  * **QA:** Arrastar uma obra e validar se as datas das próximas obras foram recalculadas corretamente sem cair no final de semana.

### [RF-10] Sincronização Gantt e Kanban
* **Descrição:** Acionar gatilhos que atualizam o status no funil quando a data de início da obra chega ou é iniciada no Gantt[cite: 1].
* **Tarefas:**
  * **Backend:** Criar rotina (cron job ou trigger em nível de aplicação) que mova o card automaticamente com base na data do dia.
  * **Frontend:** Garantir que a interface do Kanban reflita a mudança ao ser recarregada ou via WebSocket.
  * **QA:** Simular a alteração de datas no Gantt e verificar o impacto imediato no Kanban.

### [RF-11] Histórico da Obra (Timeline)
* **Descrição:** Criar um log visível nos cards contendo comentários e alterações de status cronologicamente[cite: 1].
* **Tarefas:**
  * **Backend:** Criar tabela/entidade de "Eventos/Logs" vinculada à Obra. Criar endpoint para adição de comentários.
  * **Frontend:** Desenvolver componente de linha do tempo no modal de detalhes da obra.
  * **QA:** Registrar ações e verificar se a ordem cronológica, usuário e horário estão corretos.

### [RF-12] Bloqueio de Edição do Histórico
* **Descrição:** Impedir que usuários não administradores editem ou apaguem comentários e eventos da timeline[cite: 1].
* **Tarefas:**
  * **Backend:** Restringir rotas de PUT/DELETE de comentários exclusivamente ao perfil Administrador.
  * **Frontend:** Ocultar ícones de lixeira/edição no componente de timeline para perfis sem privilégio.
  * **QA:** Logar como Engenharia/Visualizador e tentar forçar a deleção de um comentário.

### [RF-13] Notificação de Obra Concluída
* **Descrição:** Disparar um e-mail informando os envolvidos quando o status for movido para "Concluído"[cite: 1].
* **Tarefas:**
  * **Backend:** Integrar serviço de SMTP/Email (ex: SendGrid, AWS SES) e disparar no evento de conclusão.
  * **Frontend:** Exibir feedback (toast/notificação) de que o e-mail foi enviado com sucesso.
  * **QA:** Validar o recebimento do e-mail (usando Mailtrap ou similar) com os dados corretos da obra.

### [RF-14] Cálculo de Custo da Obra
* **Descrição:** Processar o custo total ao fim do projeto somando materiais e mão de obra[cite: 1].
* **Tarefas:**
  * **Backend:** Desenvolver lógica de totalização financeira unindo dados de estoque e horas trabalhadas.
  * **Frontend:** Exibir os totalizadores financeiros de forma clara na aba da obra finalizada.
  * **QA:** Inserir custos fracionados e verificar se o cálculo matemático bate centavo por centavo.

### [RF-15] Exportação de Relatórios (PDF/Excel)
* **Descrição:** Gerar arquivos para download contendo o resumo das obras, filtrados por data[cite: 1].
* **Tarefas:**
  * **Backend:** Implementar bibliotecas de geração de relatórios (.xlsx e .pdf) baseadas na query com filtro de datas.
  * **Frontend:** Criar modal de filtros (data inicial e final) e botões de download.
  * **QA:** Gerar relatórios vazios, pesados e checar a integridade do arquivo gerado.

### [RF-16] Link de Compartilhamento do Cronograma (Leitura)
* **Descrição:** Gerar um link público/seguro com visualização do Gantt focado no cliente ou parceiros externos[cite: 1].
* **Tarefas:**
  * **Backend:** Criar rota pública com token/hash de segurança que retorne os dados do cronograma em formato "somente leitura".
  * **Frontend:** Criar página dedicada (sem sidebar/header administrativo) para exibir esse cronograma.
  * **QA:** Acessar o link em guia anônima e garantir que nenhuma ação de edição seja possível.

### [RF-17] Acompanhamento de Homologação
* **Descrição:** Gerenciar o fluxo burocrático (parecer de acesso, prazos, ART) junto à concessionária de energia[cite: 1].
* **Tarefas:**
  * **Backend:** Criar entidade/tabela específica para as etapas de homologação associada à obra.
  * **Frontend:** Adicionar checklist com datas e upload de documentos (PDFs de ART, etc.) no detalhe da obra.
  * **QA:** Testar os uploads de arquivos e a mudança de status burocráticos.

### [RF-18] Modo Display (Monitor Externo)
* **Descrição:** Criar uma visão simplificada e em tela cheia do Gantt para deixar rodando em TVs/monitores na empresa sem login[cite: 1].
* **Tarefas:**
  * **Backend:** Criar endpoint simplificado para alimentar esse monitor com atualização otimizada.
  * **Frontend:** Criar rota de "TV Mode" que esconde menus e aplica auto-refresh (ex: a cada 5 min).
  * **QA:** Validar estabilidade da tela aberta por horas e testar o recarregamento automático.

### [RF-19] Link Mobile para Instaladores
* **Descrição:** Fornecer uma interface mobile rápida para a equipe de campo ver os kits e acessar a rota/mapa[cite: 1].
* **Tarefas:**
  * **Backend:** Gerar token/link exclusivo por equipe/dia.
  * **Frontend:** Criar layout PWA/Mobile First com botão que aciona a API do Google Maps/Waze no celular.
  * **QA:** Testar o link em dispositivos Android/iOS reais ou emuladores.

### [RF-20] Relatório Financeiro (DRE da Obra)
* **Descrição:** Gerar um balanço profundo por obra, detalhando disjuntores, cabos e margem de lucro[cite: 1].
* **Tarefas:**
  * **Backend:** Mapear todos os custos associados, cruzar com o valor do contrato e calcular a margem (DRE).
  * **Frontend:** Desenvolver tela de dashboard financeiro por obra com gráficos e tabelas detalhadas.
  * **QA:** Validar regras contábeis básicas, soma de custos e lidar com possíveis valores negativos.