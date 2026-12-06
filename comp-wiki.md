# Manual executivo: Dcomp notes

> **Fornecedor e responsável:** João Pedro Andrade Sá Gonzaga  
> **Categoria:** Produtividade e Gestão Web  
> **Implantação proposta:** instalação local assistida; demonstração acadêmica separada na AWS.

## 1. O que é e para que serve?

O Dcomp notes reúne orientações, tutoriais e informações de uma equipe em páginas que podem ser consultadas pelo navegador. Em vez de procurar instruções em vários arquivos, as pessoas podem pesquisar, acompanhar revisões e atualizar o conteúdo conforme suas permissões.

- **Organização:** agrupa conteúdos por assunto para facilitar a consulta.
- **Colaboração:** pessoas autorizadas podem criar e atualizar páginas.
- **Histórico:** versões anteriores ajudam a identificar alterações e recuperar informações.

As páginas atuais sobre computação são demonstrativas. Procedimentos do FarmaToxLab só devem ser publicados após revisão dos responsáveis.

## 2. Como funciona a implantação local

1. Levantar usuários, rede existente, conteúdo, necessidades de acesso e manutenção.
2. Preparar um computador ou servidor adequado, armazenamento persistente e conexão à rede interna.
3. Instalar a solução, configurar contas, permissões e cópias de segurança e orientar a equipe.
4. Testar acesso, edição, histórico e restauração antes de disponibilizar o serviço.

A instalação local no FarmaToxLab ainda é uma proposta; a demonstração existente está na nuvem e depende da sessão acadêmica ativa. Implantação, prazos e suporte dependem de acordo com a instituição.

## 3. Estrutura necessária

| Item | Especificação inicial para planejamento | Necessidade |
| --- | --- | --- |
| Computador ou servidor | CPU de 64 bits, 2 núcleos, 4 GB de RAM, SSD de 120 GB e porta Gigabit; referência inicial, sujeita ao volume de dados e uso simultâneo | Necessário para instalação local; pode ser equipamento existente adequado |
| Rede local | Conectividade Ethernet, roteador e switch com portas disponíveis e regras aprovadas | Necessária |
| Computadores dos usuários | Navegador atualizado e acesso autorizado à rede | Necessários |
| Nobreak | Capacidade e autonomia definidas pela potência medida dos equipamentos | Recomendado |
| Backup independente | Armazenamento separado para cópias periódicas e teste de restauração | Recomendado |

Essas especificações são ponto de partida para levantamento, não uma garantia de desempenho nem uma cotação.

**Estimativa de infraestrutura da sala:** o levantamento parcial de 03/12/2026 soma **R$ 11.569,52**, incluindo dois switches, dois APs, painéis e parte dos conectores e cordões. Não é o preço do software nem o custo total da implantação: faltam computadores, gateway, rack, energia, cabeamento medido, instalação e outros itens. Os valores misturam referência de ata e varejo; a vigência da ata e a disponibilidade precisam ser confirmadas. O projeto da sala prevê infraestrutura adicional para as estações; consulte o [projeto físico](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/docs/projeto-fisico.md) e a [lista de materiais](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/docs/lista-materiais.csv).

## 4. Experimente a demonstração

**Endereço:** https://52.3.114.126.sslip.io/

O endereço usa HTTPS na porta padrão **443** e depende do IP elástico reservado. A wiki só responde enquanto o Learner Lab e a instância estiverem ativos. Em 06/12/2026 a página respondeu externamente com HTTPS válido e o instalador retornou 403. Esse teste não foi realizado na rede da UFS.

**Atenção ao cadastro:** o formulário está disponível, mas solicita envio de senha por e-mail e não foi identificado um programa de envio de e-mail no contêiner. O recebimento da senha e a criação de contas pelos colegas ainda não foram comprovados; não depender desse fluxo na apresentação sem testá-lo. Use dados fictícios.

1. Abra a página inicial e navegue pelos exemplos de redes e computação.
2. Com uma conta previamente funcional, entre e acrescente uma frase fictícia em uma página permitida.
3. Salve e abra o histórico para comparar versões. Uma segunda pessoa pode editar a mesma página e repetir a consulta.

A edição colaborativa na EC2 e o acesso a partir de um computador do DCOMP precisam ser confirmados antes da apresentação. O [roteiro operacional](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/iac/operacao-demonstracao-aws.md) explica como iniciar a demonstração.

### Se a página não abrir no DCOMP

1. Confira se o Learner Lab está ativo, a instância está executando e o mesmo endereço abre por HTTPS em um celular usando dados móveis.
2. Se abrir no celular mas não em um computador da UFS, anote o horário e a mensagem, e peça à equipe de rede para verificar DNS e acesso HTTPS de saída ao endereço e à porta 443. A configuração da AWS não pode garantir a liberação na rede da universidade.
3. Se não abrir em nenhuma rede, consulte o roteiro operacional para verificar instância, Apache, contêiner, endereço e certificado. Não ignore avisos de certificado.

## 5. Suporte e documentação

**Responsável:** João Pedro Andrade Sá Gonzaga. Prazo e condições de implantação e suporte: a definir. O [manual técnico](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/iac/README.md) descreve a instalação proposta; o [roteiro de vídeo](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/catalogo/roteiro-video.md) organiza a apresentação.

O serviço usa o software livre [DokuWiki](https://www.dokuwiki.org/dokuwiki), sob GPL v2; os avisos e a licença devem ser preservados. Não foi feita implantação definitiva na rede institucional.

Os links para o repositório individual podem exigir acesso à organização.

## 6. Demonstração em vídeo

O vídeo de apresentação ainda precisa ser gravado e publicado. O [roteiro de vídeo](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/catalogo/roteiro-video.md) organiza a demonstração do acesso, conteúdo e histórico.
