# Como funciona o DOXA TECH

## 1. Visão geral

O DOXA TECH funciona por meio de uma infraestrutura integrada de redes, serviços e aplicações, tendo o Bitpoll como sistema principal disponibilizado aos usuários.

A arquitetura combina infraestrutura de rede segmentada, serviços de gerenciamento, hospedagem em nuvem e mecanismos de segurança para garantir conectividade, disponibilidade e organização dos recursos.

## 2. Infraestrutura de rede

A rede é organizada por meio de uma arquitetura segmentada em VLANs, separando os dispositivos e serviços de acordo com suas respectivas funções.

As VLANs previstas são:

- VLAN 10 — Administração.
- VLAN 20 — Usuários.
- VLAN 30 — Servidores.
- VLAN 40 — Wi-Fi.
- VLAN 99 — Gerenciamento.

Essa separação permite organizar o tráfego, estabelecer políticas de comunicação e limitar o acesso entre diferentes segmentos.

O gerenciamento da infraestrutura física e dos pontos de acesso sem fio é realizado por meio do ecossistema TP-Link Omada.

A simulação lógica da conectividade e da segmentação é representada no Cisco Packet Tracer.

## 3. Funcionamento dos serviços

A infraestrutura contempla serviços responsáveis pela comunicação, resolução de nomes, distribuição de endereços IP, hospedagem da aplicação e gerenciamento dos componentes.

Os serviços são organizados logicamente para separar suas responsabilidades e facilitar a administração.

## 4. Funcionamento do Bitpoll

O Bitpoll é a aplicação principal do projeto. Ele permite a criação e o gerenciamento de enquetes e votações.

Sua implantação utiliza uma instância AWS EC2 com Ubuntu Server, onde a aplicação é executada em um contêiner Docker.

O acesso externo funciona da seguinte maneira:

1. O usuário acessa o domínio do sistema.
2. O DNS direciona o domínio para o endereço público da instância.
3. A conexão HTTPS é estabelecida por meio do certificado TLS.
4. O Nginx recebe a requisição e atua como proxy reverso.
5. A requisição é encaminhada à aplicação Bitpoll.
6. A aplicação processa a solicitação e consulta ou atualiza os dados armazenados.
7. A resposta retorna ao usuário pelo mesmo caminho.

## 5. Persistência e armazenamento

Os dados persistentes da aplicação são armazenados em diretórios externos ao contêiner Docker, por meio de volumes.

O banco de dados utilizado na implantação atual é SQLite.

Essa organização permite que os dados e as configurações permaneçam disponíveis mesmo quando o contêiner é recriado.

## 6. Comunicação por e-mail

O envio de mensagens é realizado por meio da integração SMTP com a plataforma Brevo.

Essa integração permite que o Bitpoll envie mensagens relacionadas ao funcionamento da aplicação, incluindo e-mails de cadastro.

## 7. Segurança e disponibilidade

A infraestrutura utiliza diferentes mecanismos de proteção:

- HTTPS com certificado TLS.
- Nginx como proxy reverso.
- Docker para isolamento da aplicação.
- Segmentação lógica por VLANs na arquitetura de rede.
- Separação entre dados persistentes e o contêiner.
- Configuração de reinicialização automática do contêiner.

## 8. Integração dos componentes

O funcionamento do DOXA TECH depende da integração entre a infraestrutura de rede, os serviços de suporte e a aplicação Bitpoll.

A rede fornece a conectividade necessária; os serviços organizam a comunicação e o gerenciamento; a infraestrutura em nuvem disponibiliza a aplicação; e o Bitpoll oferece a funcionalidade utilizada pelos usuários.

Dessa forma, o projeto reúne infraestrutura física, arquitetura lógica, serviços de rede e implantação de aplicações em uma solução tecnológica integrada.

## Link de acesso
https://doxatech.kozow.com/