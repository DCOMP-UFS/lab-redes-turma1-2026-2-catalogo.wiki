<h1><span>📘 Manual Executivo: FlowLab — Orquestração e Automação de Fluxos de Dados</span></h1><blockquote><p><strong><span>Empresa Fornecedora:</span></strong><span> Equipe responsável pelo projeto acadêmico — UFS</span><br><strong><span>Categoria do Serviço:</span></strong><span> Automação de Processos, Orquestração de Fluxos de Dados e Monitoramento de Execuções</span><br><strong><span>Modelo de Implantação:</span></strong><span> Instalação local na infraestrutura do cliente, realizada pela equipe técnica</span><br><strong><span>Tecnologia Principal:</span></strong><span> Apache Airflow</span><br><strong><span>Versão de Demonstração:</span></strong><span> Hospedada temporariamente na AWS Academy</span></p></blockquote><div><hr></div><h2><span>1. O que é e para que serve?</span></h2><p><span>O </span><strong><span>FlowLab</span></strong><span> é uma solução baseada no Apache Airflow, instalada diretamente na infraestrutura da organização para </span><strong><span>automatizar, organizar e monitorar processos de tratamento de dados</span></strong><span>, reduzindo a necessidade de executar tarefas repetitivas manualmente.</span></p><p><span>O sistema permite criar fluxos de trabalho automatizados, denominados </span><em><span>DAGs</span></em><span> (Directed Acyclic Graphs), que representam sequências de atividades com dependências definidas.</span></p><p><span>Esses fluxos podem realizar operações como leitura de arquivos, validação de informações, transformação de dados e armazenamento de resultados em bancos de dados.</span></p><p><span>A solução é indicada para laboratórios acadêmicos, departamentos de tecnologia e organizações que precisam executar e acompanhar rotinas de processamento de dados de maneira centralizada.</span></p><p><strong><span>Principais benefícios para a organização:</span></strong></p><ul><li><p><strong><span>Automação de tarefas repetitivas:</span></strong><span> permite configurar processos para serem executados manualmente ou de acordo com agendamentos, reduzindo a necessidade de intervenção humana.</span></p></li><li><p><strong><span>Monitoramento centralizado:</span></strong><span> disponibiliza uma interface web na qual os usuários podem acompanhar o estado das execuções, identificar tarefas concluídas e verificar possíveis falhas.</span></p></li><li><p><strong><span>Rastreabilidade das operações:</span></strong><span> registra informações sobre o histórico de execuções, horários, duração e logs das tarefas, facilitando auditorias técnicas e identificação de problemas.</span></p></li><li><p><strong><span>Integração com bancos de dados:</span></strong><span> permite construir fluxos de extração, transformação e carregamento de dados (ETL), incluindo a persistência de resultados no PostgreSQL.</span></p></li><li><p><strong><span>Autonomia tecnológica:</span></strong><span> utiliza ferramentas de código aberto, sem cobrança de licença de uso do Apache Airflow, permitindo manter a aplicação e seus dados na infraestrutura da própria organização.</span></p></li></ul><div><hr></div><h2><span>2. Como funciona a contratação e implantação local</span></h2><p><span>Diferentemente da versão de demonstração hospedada na AWS Academy, a implantação definitiva proposta para o </span><strong><span>FlowLab</span></strong><span> ocorre em um servidor local, conectado à rede da organização.</span></p><p><span>Dessa maneira, os usuários autorizados podem acessar a aplicação pelo navegador, utilizando a infraestrutura de rede existente.</span></p><p><span>O processo de implantação está organizado nas seguintes etapas:</span></p><ol start="1"><li><p><strong><span>Aquisição ou disponibilização dos equipamentos:</span></strong><span> a organização disponibiliza um computador ou servidor dedicado, com os requisitos mínimos apresentados na Seção 3.</span></p></li><li><p><strong><span>Preparação do ambiente:</span></strong><span> a equipe técnica instala o sistema operacional Linux, Docker Engine e Docker Compose, preparando a infraestrutura necessária para executar a aplicação.</span></p></li><li><p><strong><span>Instalação da solução:</span></strong><span> são configurados o Apache Airflow, o banco de dados PostgreSQL e o Nginx, responsável pelo acesso web.</span></p></li><li><p><strong><span>Configuração de segurança:</span></strong><span> a equipe estabelece os usuários autorizados, as credenciais de acesso, as políticas de rede e a proteção das conexões por HTTPS.</span></p></li><li><p><strong><span>Integração com a rede local:</span></strong><span> o servidor recebe um endereço IP interno e é disponibilizado aos computadores autorizados, respeitando a segmentação da rede e as políticas de segurança.</span></p></li><li><p><strong><span>Validação e treinamento:</span></strong><span> são executados fluxos de trabalho demonstrativos para verificar o funcionamento da aplicação, acompanhados de treinamento para os responsáveis.</span></p></li></ol><p><strong><span>Acesso interno simplificado:</span></strong><span> após a instalação, o usuário poderá acessar o FlowLab diretamente pelo navegador, utilizando um endereço interno configurado pela equipe, como </span><code><span>https://airflow.interno.exemplo</span></code><span>.</span></p><p><span>O nome utilizado é apenas ilustrativo. O endereço real será definido durante a implantação.</span></p><p><span>O funcionamento interno não depende de hospedagem em nuvem, embora integrações externas, downloads e serviços de terceiros possam exigir conectividade com a internet.</span></p><div><hr></div><h2><span>3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)</span></h2><p><span>Para que a equipe técnica instale o sistema com recursos adequados para utilização educacional e pequenas cargas de processamento, recomendamos a seguinte infraestrutura:</span></p>
Equipamento | Especificação recomendada para cotação | Obrigatório? | Para que serve na solução?
-- | -- | -- | --
Servidor local ou Mini PC dedicado | Processador de 4 núcleos, 8 GB de RAM, SSD de 240 GB ou superior e interface de rede Gigabit | Sim | Hospeda os contêineres do Apache Airflow, PostgreSQL e Nginx, além dos arquivos e registros do sistema.
Roteador/Gateway da rede | Equipamento existente na organização, compatível com o endereçamento e as políticas de rede utilizadas | Infraestrutura necessária, sem exigência de nova compra | Permite a comunicação entre as redes autorizadas e o servidor, quando necessário.
Switch Gigabit gerenciável | Equipamento com portas Ethernet 10/100/1000 Mbps e suporte a VLANs | Conforme a infraestrutura existente | Conecta o servidor e os computadores da organização, permitindo aplicar a segmentação lógica planejada.
Nobreak | Equipamento dimensionado para a potência e autonomia exigidas pelo servidor | Recomendado | Reduz o risco de desligamentos abruptos e interrupções durante a execução dos processos.
Cabeamento de rede | Cabos Ethernet categoria 6, conforme a estrutura física existente | Conforme necessidade | Estabelece a conexão física do servidor com a rede local.

<p><span>Os resultados são persistidos na tabela </span><code><span>vendas_processadas</span></code><span>, do banco </span><code><span>laboratorio</span></code><span>. Sua verificação diretamente no PostgreSQL é realizada pela equipe técnica durante a demonstração.</span></p><p><strong><span>Página de treinamento:</span></strong><span> </span><a href="https://54.196.170.136.sslip.io/treinamento/"><span>https://54.196.170.136.sslip.io/treinamento/</span></a></p><p><span>Essa página apresenta orientações resumidas sobre o objetivo da aplicação e os procedimentos básicos de utilização.</span></p><h3><span>Observações sobre a demonstração</span></h3><p><span>O ambiente utiliza dados fictícios, sem informações reais de empresas, alunos ou instituições.</span></p><p><span>A instância da AWS Academy foi criada exclusivamente para a demonstração acadêmica. Portanto, </span><strong><span>não há garantia de funcionamento contínuo</span></strong><span>. A aplicação poderá ficar indisponível quando o laboratório AWS Academy estiver desligado, e o endereço poderá mudar após a reinicialização da instância.</span></p><p><span>As execuções da DAG são acionadas manualmente durante a demonstração. Não foi configurado um mecanismo de reinicialização automática dos dados em intervalos periódicos.</span></p><div><hr></div><h2><span>5. Suporte e Implantação</span></h2><ul><li><p><strong><span>Equipe Responsável:</span></strong><span> Equipe do projeto acadêmico — Universidade Federal de Sergipe.</span></p></li><li><p><strong><span>Consultor Técnico:</span></strong><span> [Nome do responsável técnico]</span></p></li><li><p><strong><span>Tecnologia Implantada:</span></strong><span> Apache Airflow, PostgreSQL, Nginx e Docker Compose.</span></p></li><li><p><strong><span>Modalidade de Implantação:</span></strong><span> Instalação local em servidor disponibilizado pela organização.</span></p></li><li><p><strong><span>Prazo de Instalação Local:</span></strong><span> A definir após avaliação da infraestrutura, disponibilidade dos equipamentos e requisitos de segurança.</span></p></li><li><p><strong><span>Canal de Suporte:</span></strong><span> Repositório GitHub do projeto ou contato institucional informado pela equipe.</span></p></li><li><p><strong><span>Documentação Técnica:</span></strong><span> Disponibilizada no repositório e na Wiki do projeto.</span></p></li></ul><h3><span>Serviços previstos durante a implantação</span></h3><p><span>A equipe técnica será responsável pelas seguintes atividades:</span></p><ol start="1"><li><p><span>Verificação dos requisitos de hardware e software do servidor.</span></p></li><li><p><span>Instalação do sistema operacional e preparação do ambiente Docker.</span></p></li><li><p><span>Configuração dos serviços Apache Airflow, PostgreSQL e Nginx.</span></p></li><li><p><span>Definição de autenticação, conectividade e medidas de segurança.</span></p></li><li><p><span>Criação e validação de um fluxo inicial de processamento.</span></p></li><li><p><span>Realização dos testes de acesso, execução e armazenamento dos dados.</span></p></li><li><p><span>Entrega da documentação de utilização e treinamento introdutório.</span></p></li></ol><h3><span>Considerações finais</span></h3><p><span>O </span><strong><span>FlowLab</span></strong><span> apresenta uma alternativa de código aberto para automatizar rotinas de processamento de dados, permitindo que organizações acompanhem suas operações por meio de uma interface centralizada.</span></p><p><span>A demonstração na AWS Academy comprova a viabilidade de executar a aplicação em um servidor Linux com Docker Compose, enquanto a implantação local constitui o modelo proposto para utilização na infraestrutura da organização.</span></p><p><span>A adoção definitiva deverá considerar o volume de processamento, a quantidade de usuários, as políticas de segurança e a capacidade dos equipamentos disponíveis.</span></p># 📘 Manual Executivo: FlowLab — Orquestração e Automação de Fluxos de Dados

> **Empresa Fornecedora:** Equipe responsável pelo projeto acadêmico — UFS  
> **Categoria do Serviço:** Automação de Processos, Orquestração de Fluxos de Dados e Monitoramento de Execuções  
> **Modelo de Implantação:** Instalação local na infraestrutura do cliente, realizada pela equipe técnica  
> **Tecnologia Principal:** Apache Airflow  
> **Versão de Demonstração:** Hospedada temporariamente na AWS Academy

---

## 1. O que é e para que serve?

O **FlowLab** é uma solução baseada no Apache Airflow, instalada diretamente na infraestrutura da organização para **automatizar, organizar e monitorar processos de tratamento de dados**, reduzindo a necessidade de executar tarefas repetitivas manualmente.

O sistema permite criar fluxos de trabalho automatizados, denominados *DAGs* (Directed Acyclic Graphs), que representam sequências de atividades com dependências definidas.

Esses fluxos podem realizar operações como leitura de arquivos, validação de informações, transformação de dados e armazenamento de resultados em bancos de dados.

A solução é indicada para laboratórios acadêmicos, departamentos de tecnologia e organizações que precisam executar e acompanhar rotinas de processamento de dados de maneira centralizada.

**Principais benefícios para a organização:**

- **Automação de tarefas repetitivas:** permite configurar processos para serem executados manualmente ou de acordo com agendamentos, reduzindo a necessidade de intervenção humana.
- **Monitoramento centralizado:** disponibiliza uma interface web na qual os usuários podem acompanhar o estado das execuções, identificar tarefas concluídas e verificar possíveis falhas.
- **Rastreabilidade das operações:** registra informações sobre o histórico de execuções, horários, duração e logs das tarefas, facilitando auditorias técnicas e identificação de problemas.
- **Integração com bancos de dados:** permite construir fluxos de extração, transformação e carregamento de dados (ETL), incluindo a persistência de resultados no PostgreSQL.
- **Autonomia tecnológica:** utiliza ferramentas de código aberto, sem cobrança de licença de uso do Apache Airflow, permitindo manter a aplicação e seus dados na infraestrutura da própria organização.

---

## 2. Como funciona a contratação e implantação local

Diferentemente da versão de demonstração hospedada na AWS Academy, a implantação definitiva proposta para o **FlowLab** ocorre em um servidor local, conectado à rede da organização.

Dessa maneira, os usuários autorizados podem acessar a aplicação pelo navegador, utilizando a infraestrutura de rede existente.

O processo de implantação está organizado nas seguintes etapas:

1. **Aquisição ou disponibilização dos equipamentos:** a organização disponibiliza um computador ou servidor dedicado, com os requisitos mínimos apresentados na Seção 3.
2. **Preparação do ambiente:** a equipe técnica instala o sistema operacional Linux, Docker Engine e Docker Compose, preparando a infraestrutura necessária para executar a aplicação.
3. **Instalação da solução:** são configurados o Apache Airflow, o banco de dados PostgreSQL e o Nginx, responsável pelo acesso web.
4. **Configuração de segurança:** a equipe estabelece os usuários autorizados, as credenciais de acesso, as políticas de rede e a proteção das conexões por HTTPS.
5. **Integração com a rede local:** o servidor recebe um endereço IP interno e é disponibilizado aos computadores autorizados, respeitando a segmentação da rede e as políticas de segurança.
6. **Validação e treinamento:** são executados fluxos de trabalho demonstrativos para verificar o funcionamento da aplicação, acompanhados de treinamento para os responsáveis.

**Acesso interno simplificado:** após a instalação, o usuário poderá acessar o FlowLab diretamente pelo navegador, utilizando um endereço interno configurado pela equipe, como `https://airflow.interno.exemplo`.

O nome utilizado é apenas ilustrativo. O endereço real será definido durante a implantação.

O funcionamento interno não depende de hospedagem em nuvem, embora integrações externas, downloads e serviços de terceiros possam exigir conectividade com a internet.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que a equipe técnica instale o sistema com recursos adequados para utilização educacional e pequenas cargas de processamento, recomendamos a seguinte infraestrutura:

| Equipamento | Especificação recomendada para cotação | Obrigatório? | Para que serve na solução? |
|---|---|---|---|
| **Servidor local ou Mini PC dedicado** | Processador de 4 núcleos, 8 GB de RAM, SSD de 240 GB ou superior e interface de rede Gigabit | Sim | Hospeda os contêineres do Apache Airflow, PostgreSQL e Nginx, além dos arquivos e registros do sistema. |
| **Roteador/Gateway da rede** | Equipamento existente na organização, compatível com o endereçamento e as políticas de rede utilizadas | Infraestrutura necessária, sem exigência de nova compra | Permite a comunicação entre as redes autorizadas e o servidor, quando necessário. |
| **Switch Gigabit gerenciável** | Equipamento com portas Ethernet 10/100/1000 Mbps e suporte a VLANs | Conforme a infraestrutura existente | Conecta o servidor e os computadores da organização, permitindo aplicar a segmentação lógica planejada. |
| **Nobreak** | Equipamento dimensionado para a potência e autonomia exigidas pelo servidor | Recomendado | Reduz o risco de desligamentos abruptos e interrupções durante a execução dos processos. |
| **Cabeamento de rede** | Cabos Ethernet categoria 6, conforme a estrutura física existente | Conforme necessidade | Estabelece a conexão física do servidor com a rede local. |

**Requisitos de software:** Ubuntu Server ou distribuição Linux compatível, Docker Engine, Docker Compose, Apache Airflow, PostgreSQL e Nginx.

A configuração com 8 GB de RAM é uma recomendação de dimensionamento inicial, não uma garantia de desempenho para qualquer quantidade de usuários ou tarefas. O dimensionamento definitivo dependerá da carga de trabalho.

### Resumo para o Setor de Compras

Caso a organização já disponha de uma rede Gigabit funcional, com roteador, switches e cabeamento adequados, **o principal investimento adicional será a disponibilização de um servidor dedicado**, preferencialmente acompanhado de um nobreak.

A utilização de Apache Airflow, PostgreSQL e demais ferramentas de código aberto evita despesas com licenças dessas aplicações. Entretanto, a aquisição de equipamentos, a implantação, a manutenção e o suporte técnico poderão gerar custos.

Para os laboratórios CT9 e CT12, a infraestrutura física e o orçamento da rede estão descritos separadamente nos entregáveis de Projeto Físico e Orçamento.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de realizar uma instalação local, é possível conhecer o funcionamento do FlowLab por meio de um ambiente demonstrativo implantado em uma máquina virtual da AWS Academy.

Essa versão reproduz as funcionalidades principais da aplicação, incluindo autenticação, visualização de fluxos, acompanhamento de execuções e processamento de dados.

**Informações de acesso:**

- **Link de Acesso (Nuvem):** https://54.196.170.136.sslip.io/
- **Ambiente:** AWS Academy — Instância EC2 t2.medium
- **Sistema Operacional:** Ubuntu Server
- **Interface:** Apache Airflow 3.4.0
- **Primeiro acesso (Nginx):** usuário `turma`
- **Segundo acesso (Airflow):** usuário `aluno` para visualização ou `admin` para execução e administração
- **Senhas:** fornecidas diretamente pela equipe responsável, sem publicação neste manual.

O acesso ocorre por meio de HTTPS e passa por duas camadas de autenticação.

### Roteiro de Avaliação Rápida (3 minutos)

**1. Painel principal — Conhecendo a aplicação**

Após realizar a autenticação, o usuário será direcionado para a interface web do Apache Airflow.

No menu **Dags**, será possível visualizar os fluxos disponíveis, verificar seus estados e acessar informações sobre execuções anteriores.

Para esta demonstração, localize a DAG denominada:

`pipeline_csv_postgresql`

**2. Simulação prática — Execução do processamento**

A DAG demonstrativa foi desenvolvida para executar um pequeno processo ETL, envolvendo leitura, validação, transformação e armazenamento de dados.

O fluxo contém quatro tarefas:

| Tarefa | Operação realizada |
|---|---|
| `ler_csv` | Lê os registros de pedidos de um arquivo CSV. |
| `validar` | Verifica a consistência dos dados, incluindo quantidades, preços e identificação dos pedidos. |
| `transformar` | Calcula o valor total de cada pedido a partir da quantidade e do preço unitário. |
| `gravar_postgresql` | Armazena os resultados processados em uma tabela do PostgreSQL. |

Para realizar uma nova execução, um usuário com permissão administrativa deverá acessar a DAG e selecionar **Acionar** (*Trigger DAG*).

O sistema exibirá o andamento das tarefas, permitindo verificar quais etapas estão pendentes, em execução, concluídas ou com falha.

**3. Monitoramento e resultados — Verificação do processamento**

Após a conclusão, acesse a aba **Execuções** ou a visualização das tarefas.

Uma execução bem-sucedida será identificada pelo estado **Sucesso**, com as tarefas concluídas representadas em verde.

Também é possível abrir os logs de cada tarefa para visualizar as mensagens produzidas durante o processamento.

Na demonstração preparada, o arquivo CSV contém quatro pedidos fictícios, cujos valores totais esperados são:

| Produto | Quantidade | Valor total |
|---|---:|---:|
| Caderno | 3 | R$ 37,50 |
| Caneta | 10 | R$ 23,00 |
| Mouse | 2 | R$ 97,80 |
| Teclado | 1 | R$ 89,00 |
| **Total** | | **R$ 247,30** |

Os resultados são persistidos na tabela `vendas_processadas`, do banco `laboratorio`. Sua verificação diretamente no PostgreSQL é realizada pela equipe técnica durante a demonstração.

**Página de treinamento:** https://54.196.170.136.sslip.io/treinamento/

Essa página apresenta orientações resumidas sobre o objetivo da aplicação e os procedimentos básicos de utilização.

### Observações sobre a demonstração

O ambiente utiliza dados fictícios, sem informações reais de empresas, alunos ou instituições.

A instância da AWS Academy foi criada exclusivamente para a demonstração acadêmica. Portanto, **não há garantia de funcionamento contínuo**. A aplicação poderá ficar indisponível quando o laboratório AWS Academy estiver desligado, e o endereço poderá mudar após a reinicialização da instância.

As execuções da DAG são acionadas manualmente durante a demonstração. Não foi configurado um mecanismo de reinicialização automática dos dados em intervalos periódicos.

---

## 5. Suporte e Implantação

- **Equipe Responsável:** Equipe do projeto acadêmico — Universidade Federal de Sergipe.
- **Consultor Técnico:** [Nome do responsável técnico]
- **Tecnologia Implantada:** Apache Airflow, PostgreSQL, Nginx e Docker Compose.
- **Modalidade de Implantação:** Instalação local em servidor disponibilizado pela organização.
- **Prazo de Instalação Local:** A definir após avaliação da infraestrutura, disponibilidade dos equipamentos e requisitos de segurança.
- **Canal de Suporte:** Repositório GitHub do projeto ou contato institucional informado pela equipe.
- **Documentação Técnica:** Disponibilizada no repositório e na Wiki do projeto.

### Serviços previstos durante a implantação

A equipe técnica será responsável pelas seguintes atividades:

1. Verificação dos requisitos de hardware e software do servidor.
2. Instalação do sistema operacional e preparação do ambiente Docker.
3. Configuração dos serviços Apache Airflow, PostgreSQL e Nginx.
4. Definição de autenticação, conectividade e medidas de segurança.
5. Criação e validação de um fluxo inicial de processamento.
6. Realização dos testes de acesso, execução e armazenamento dos dados.
7. Entrega da documentação de utilização e treinamento introdutório.

### Considerações finais

O **FlowLab** apresenta uma alternativa de código aberto para automatizar rotinas de processamento de dados, permitindo que organizações acompanhem suas operações por meio de uma interface centralizada.

A demonstração na AWS Academy comprova a viabilidade de executar a aplicação em um servidor Linux com Docker Compose, enquanto a implantação local constitui o modelo proposto para utilização na infraestrutura da organização.

A adoção definitiva deverá considerar o volume de processamento, a quantidade de usuários, as políticas de segurança e a capacidade dos equipamentos disponíveis.