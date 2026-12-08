# 📘 Manual Executivo: SurveyFlow

> **Empresa Fornecedora:** Thiago Santana Souza  
> **Categoria do Serviço:** Plataforma de criação, publicação e gerenciamento de formulários de pesquisa pública  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente), realizada pela equipe técnica responsável

---

## 1. O que é e para que serve?

O **SurveyFlow** é uma solução de pesquisas públicas instalada na infraestrutura do Laboratório da Cidade, grupo de pesquisa do Departamento de Arquitetura da Universidade Federal de Sergipe (UFS), campus de Laranjeiras.

A plataforma permite criar, organizar e disponibilizar formulários digitais para coletar opiniões e contribuições da população sobre as regiões e os espaços urbanos estudados. Dessa forma, as pesquisas podem incorporar a participação direta das pessoas, complementando as informações obtidas por equipamentos de monitoramento e outras fontes de dados.

**Principais benefícios para o Laboratório da Cidade:**

- **Participação pública:** permite que a população contribua diretamente com as pesquisas por meio de formulários digitais, ampliando a coleta de informações sobre os espaços urbanos.
- **Autonomia da equipe de pesquisa:** possibilita criar, publicar, organizar e administrar pesquisas conforme as necessidades de cada estudo.
- **Centralização das informações:** reúne os formulários e as respostas em uma única plataforma, facilitando o gerenciamento e a consulta dos dados coletados.
- **Hospedagem local:** a aplicação e o banco de dados são instalados na infraestrutura do Laboratório da Cidade, proporcionando maior controle sobre o armazenamento e o gerenciamento das informações.

---

## 2. Como funciona a contratação e implantação local

Diferentemente de plataformas que dependem exclusivamente de serviços externos de hospedagem, o **SurveyFlow** é implantado na infraestrutura física do Laboratório da Cidade. A equipe técnica responsável realiza o planejamento, a instalação e a configuração dos equipamentos e serviços necessários para disponibilizar a plataforma.

O processo de implantação compreende:

1. **Aquisição dos Equipamentos:** são adquiridos os equipamentos de rede, servidores e materiais de cabeamento estruturado necessários à implantação da solução, conforme a lista de compras apresentada abaixo.
2. **Instalação da Infraestrutura:** a equipe técnica realiza a montagem e organização dos equipamentos, a instalação do cabeamento estruturado e a preparação das conexões de rede.
3. **Configuração da Rede e Segurança:** são configurados os roteadores, firewalls, switches e mecanismos de controle de comunicação entre os diferentes segmentos da infraestrutura.
4. **Instalação da Plataforma:** a equipe técnica prepara os servidores, configura os serviços necessários e instala a aplicação e seu banco de dados.
5. **Disponibilização do Serviço:** após a implantação e os testes de funcionamento, a plataforma fica disponível para a equipe de pesquisa e para os participantes das consultas por meio do endereço público configurado.

A solução é disponibilizada para acesso pela internet, enquanto sua aplicação e seu banco de dados permanecem hospedados na infraestrutura local do Laboratório da Cidade.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que a equipe técnica implemente o SurveyFlow e a plataforma opere adequadamente, é necessária a aquisição dos equipamentos e materiais que compõem a infraestrutura de rede, processamento, armazenamento e conectividade do Laboratório da Cidade.

| Equipamento | Especificação para aquisição | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Roteadores Cisco 2911** | 2 unidades | Sim | Realizam o roteamento da conexão institucional e da zona DMZ, conforme a topologia projetada. |
| **Roteador Cisco ISR 4331** | 1 unidade | Sim | Realiza o roteamento da rede do Laboratório da Cidade e conecta os segmentos de acesso. |
| **Firewalls Cisco ASA 5506-X** | 2 unidades | Sim | Protegem a borda institucional e a rede interna do Laboratório, controlando a comunicação entre as zonas. |
| **Switches Cisco 2960-24TT** | 3 unidades | Sim | Conectam os equipamentos da DMZ e distribuem as conexões cabeadas do Laboratório. |
| **Módulo NIM-ES2-4** | 1 unidade | Sim | Expande as interfaces do roteador do Laboratório para conexão dos switches de acesso e do ponto de acesso sem fio. |
| **Servidores Dell PowerEdge R260** | 4 unidades | Sim | Compõem a infraestrutura de processamento e hospedagem dos serviços DNS, web, aplicação e banco de dados. |
| **Ponto de acesso CAP3501** | 1 unidade | Sim | Disponibiliza conectividade sem fio na área do Laboratório. |
| **Rack de equipamentos** | 1 unidade, tipo piso, com capacidade compatível com todos os equipamentos da solução | Sim | Acomoda e organiza os equipamentos centrais da infraestrutura. |
| **Nobreak** | 1500 VA | Sim | Fornece alimentação elétrica de contingência aos equipamentos conectados, respeitando sua capacidade nominal. |
| **Patch panel Cat6 de 24 portas** | 3 unidades | Sim | Organiza e termina as conexões do cabeamento estruturado. |
| **Cabo UTP Cat6** | 2 caixas de 305 m | Sim | Realiza as conexões cabeadas da infraestrutura. |
| **Keystone Cat6** | 48 unidades | Sim | Realiza a terminação dos pontos de rede. |
| **Caixa de superfície dupla** | 24 unidades | Sim | Acomoda as terminações dos pontos de rede. |
| **Eletrocalha** | 11 unidades de 3 m | Sim | Conduz e protege os cabos nos percursos previstos. |
| **Conectores RJ45 Cat6** | 2 pacotes | Sim | Permitem a conectorização dos cabos de rede. |

> **Resumo para o Setor de Compras:** A implantação do SurveyFlow requer a aquisição de roteadores, firewalls, switches, módulo de expansão, quatro servidores, ponto de acesso sem fio, rack de piso, nobreak e materiais de cabeamento estruturado, conforme os quantitativos apresentados na tabela.

*Observação: os quantitativos de cabeamento e acessórios correspondem às previsões do projeto e devem ser conferidos durante o levantamento físico e a execução da instalação. O dimensionamento definitivo do rack e do nobreak deve considerar as características reais dos equipamentos e os requisitos de alimentação elétrica.*

---

## 4. Acesso à Versão de Demonstração (Test Drive)

Antes da implantação ou durante a avaliação da solução, é possível acessar o ambiente de demonstração do SurveyFlow por meio do endereço público disponibilizado.

**Link de Acesso:**

https://ec2-184-196-130-243.compute-1.amazonaws.com/admin

usuario-demo: surveyflow 

senha: surveyflow.T1

A plataforma permite explorar as funcionalidades de criação, publicação e gerenciamento de formulários digitais, possibilitando compreender como a solução pode ser utilizada nas pesquisas desenvolvidas pelo Laboratório da Cidade.

### Roteiro de Avaliação:

1. **Acesso à Plataforma:** abra o endereço informado e verifique o carregamento da interface do sistema.
2. **Gerenciamento de Pesquisas:** explore a interface administrativa para conhecer os recursos de organização e gerenciamento dos formulários.
3. **Criação de Formulários:** verifique os recursos disponíveis para elaboração de pesquisas digitais.
4. **Participação Pública:** observe como os formulários podem ser disponibilizados aos participantes para coleta de respostas.
5. **Gerenciamento das Respostas:** explore os recursos de consulta e acompanhamento das informações coletadas.

---

## 5. Suporte e Implantação

A implantação do SurveyFlow compreende o planejamento da infraestrutura, a instalação física dos equipamentos, a configuração da rede e dos mecanismos de segurança, a preparação dos servidores, a instalação da plataforma e a realização dos testes de funcionamento.

A equipe técnica também é responsável pela documentação da infraestrutura implantada e pela orientação inicial dos integrantes do Laboratório da Cidade para utilização da plataforma.

**Responsáveis pelo serviço:**

- **Empresa Fornecedora:** Thiago Santana Souza
- **Responsável Técnico:** Thiago Santana Souza
- **Escopo de Implantação:** planejamento, aquisição e dimensionamento dos equipamentos, projeto de rede, instalação, configuração, disponibilização da plataforma e capacitação inicial dos usuários.

A disponibilização da infraestrutura e da plataforma ocorre após a conclusão da instalação e a validação dos serviços.