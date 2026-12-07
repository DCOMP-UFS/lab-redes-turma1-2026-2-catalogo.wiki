# 📘 Manual Executivo: Infraestrutura e Hospedagem de Aplicação Web para Pesquisa Pública

> **Categoria do Serviço:** Plataforma de criação, publicação e gerenciamento de formulários de pesquisa pública  
> **Modelo de Implantação:** Instalação local na infraestrutura do Laboratório da Cidade, realizada pela equipe técnica responsável

---

## 1. O que é e para que serve?

A solução permite criar, organizar e disponibilizar formulários digitais para as pesquisas desenvolvidas pelo Laboratório da Cidade, grupo de pesquisa do Departamento de Arquitetura da Universidade Federal de Sergipe (UFS), campus de Laranjeiras.

A plataforma possibilita coletar opiniões e contribuições da população sobre as regiões e os espaços urbanos estudados. Assim, as pesquisas podem incorporar a participação direta das pessoas, complementando as informações obtidas por equipamentos de monitoramento.

**Principais benefícios para o Laboratório da Cidade:**

- **Participação pública:** permite que a população contribua com as pesquisas por meio de formulários digitais.
- **Centralização das informações:** reúne os formulários e as respostas em uma plataforma.
- **Autonomia da equipe de pesquisa:** permite criar, organizar e administrar consultas conforme as necessidades dos estudos.
- **Hospedagem local:** a aplicação e o banco de dados ficam instalados na infraestrutura do Laboratório da Cidade.

---

## 2. Como funciona a contratação e implantação local

A solução é instalada na infraestrutura física do Laboratório da Cidade. A equipe técnica responsável realiza o planejamento, a instalação dos equipamentos, a configuração da rede e a preparação dos servidores para hospedar a plataforma.

1. **Aquisição dos Equipamentos:** são adquiridos os equipamentos de rede, servidores e materiais necessários à implantação da infraestrutura.
2. **Instalação da Infraestrutura:** a equipe técnica realiza a montagem dos equipamentos, a instalação do cabeamento estruturado e a organização das conexões.
3. **Configuração da Rede e Segurança:** são configurados os roteadores, firewalls, switches e as regras de comunicação entre as redes.
4. **Instalação da Plataforma:** a equipe técnica prepara os servidores e instala e configura a aplicação, o serviço web e o banco de dados.
5. **Disponibilização do Serviço:** após os testes, a plataforma fica disponível para a equipe de pesquisa e, por meio da publicação externa configurada, para os participantes das consultas.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que a equipe técnica implemente a solução e a plataforma opere na infraestrutura do Laboratório da Cidade, são necessários os seguintes equipamentos e materiais:

| Equipamento | Especificação para aquisição | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Roteadores Cisco 2911** | 2 unidades | Sim | Realizam o roteamento da conexão de entrada e da zona DMZ. |
| **Roteador Cisco ISR 4331** | 1 unidade | Sim | Realiza o roteamento da rede do Laboratório e conecta os segmentos de acesso. |
| **Firewalls Cisco ASA 5506-X** | 2 unidades | Sim | Protegem a borda institucional e a rede interna do Laboratório, controlando a comunicação entre as zonas. |
| **Switches Cisco 2960-24TT** | 3 unidades | Sim | Conectam os equipamentos da DMZ e distribuem as conexões cabeadas do Laboratório. |
| **Módulo NIM-ES2-4** | 1 unidade | Sim | Expande as interfaces do roteador do Laboratório para conexão dos switches de acesso e do ponto de acesso sem fio. |
| **Servidores Dell PowerEdge R260** | 4 unidades | Sim | Hospedam os serviços DNS, web, aplicação e banco de dados. |
| **Ponto de acesso CAP3501** | 1 unidade | Sim | Disponibiliza conectividade sem fio na área do Laboratório. |
| **Rack de equipamentos** | 1 unidade, com capacidade compatível com os equipamentos da solução | Sim | Acomoda e organiza os equipamentos centrais da infraestrutura. |
| **Nobreak** | 1500 VA | Sim | Fornece alimentação de contingência aos equipamentos conectados, respeitando sua capacidade nominal. |
| **Patch panel Cat6 de 24 portas** | 3 unidades | Sim | Organiza e termina as conexões do cabeamento estruturado. |
| **Cabo UTP Cat6** | 2 caixas de 305 m | Sim | Realiza as conexões cabeadas da infraestrutura. |
| **Keystone Cat6** | 48 unidades | Sim | Realiza a terminação dos pontos de rede. |
| **Caixa de superfície dupla** | 24 unidades | Sim | Acomoda as terminações dos pontos de rede. |
| **Eletrocalha** | 11 unidades de 3 m | Sim | Conduz e protege os cabos nos percursos previstos. |
| **Conectores RJ45 Cat6** | 2 pacotes | Sim | Permitem a conectorização dos cabos de rede. |

> **Resumo para o Setor de Compras:** A implantação requer roteadores, firewalls, switches, módulo de expansão, quatro servidores, ponto de acesso sem fio, rack, nobreak e os materiais de cabeamento estruturado relacionados na tabela.

---

## 4. Suporte e Implantação

A implantação compreende o planejamento da infraestrutura, a instalação física dos equipamentos, a configuração da rede e dos mecanismos de segurança, a preparação dos servidores, a instalação da plataforma e a realização dos testes de funcionamento.

A equipe técnica também realiza a documentação da infraestrutura implantada e fornece orientação inicial à equipe do Laboratório da Cidade para utilização da plataforma.


* **Link de Acesso:** https://ec2-184-196-130-243.compute-1.amazonaws.com

---