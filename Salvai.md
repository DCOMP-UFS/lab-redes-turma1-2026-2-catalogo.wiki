# 📘 Manual Executivo — Salvaí

> **Responsável pelo serviço:** Arthur Melo (projeto acadêmico)  
> **Categoria:** Organização da informação e gestão de links  
> **Modelo proposto:** Instalação local na infraestrutura da organização, com implantação realizada pela equipe técnica  
> **Demonstração realizada:** Ambiente de testes na AWS EC2 — https://salvai.tail429159.ts.net/

---

## 1. O que é e para que serve?

O **Salvaí** é uma central de links para empresas e equipes que precisam guardar e encontrar rapidamente sites, documentos on-line, artigos e outras referências importantes. Em vez de deixar essas informações espalhadas entre favoritos de navegadores, mensagens e anotações, cada usuário pode reuni-las em um lugar só.

**Principais benefícios para a organização:**

- **Tudo mais organizado:** os links podem ser salvos com títulos e etiquetas (*tags*), facilitando a organização por assunto ou projeto.
- **Menos tempo procurando:** a pesquisa ajuda a localizar referências já cadastradas, sem precisar procurar em conversas antigas.
- **Controle sobre as informações:** com a instalação local proposta, os dados do serviço ficam armazenados no equipamento da própria organização, e o acesso pode ser limitado aos usuários autorizados.

O Salvaí pode ser útil para equipes administrativas, de tecnologia, pesquisa e ensino. Cada usuário acessa sua área pelo navegador, com autenticação.

---

## 2. Como funciona a contratação e a implantação local

A proposta é instalar o Salvaí **em um computador ou servidor dentro da organização**, aproveitando a rede que ela já possui. Assim, o acesso interno ao sistema não depende de hospedar a aplicação em um serviço externo. Para abrir os sites salvos que estão na internet, a conexão externa continua necessária.

1. **Preparação da estrutura:** a organização disponibiliza um computador ou servidor e uma conexão com a rede local. Se esses equipamentos já existirem, não é preciso comprá-los novamente.
2. **Instalação pela equipe técnica:** a equipe configura o servidor, instala o serviço, prepara o armazenamento dos dados, cria os acessos necessários e verifica o funcionamento.
3. **Acesso pelos usuários:** depois da implantação, o Salvaí pode ser acessado pelo navegador dos computadores autorizados na rede interna.
4. **Orientação inicial:** a equipe apresenta como salvar links, utilizar etiquetas, pesquisar e manter os favoritos organizados.

**Situação do projeto acadêmico:** essa implantação local foi **planejada para o laboratório CT9**, mas não foi executada fisicamente. O funcionamento foi demonstrado em uma instância AWS EC2.

---

## 3. Lista de compras: equipamentos para instalação local

A estrutura abaixo é uma **referência de dimensionamento para uma equipe pequena**. As especificações devem ser confirmadas de acordo com o número de usuários e com os equipamentos que a organização já possui.

| Equipamento | Referência para cotação | Obrigatório? | Para que serve? |
| :--- | :--- | :---: | :--- |
| **Computador ou servidor local** | Processador de 2 ou mais núcleos, 4 GB de RAM, SSD de 120 GB e conexão de rede | **Sim** | Executar o Salvaí e armazenar os dados localmente. |
| **Roteador ou gateway** | Equipamento já utilizado para conectar e administrar a rede da organização | **Sim, na rede** | Permitir a comunicação entre os dispositivos; não precisa ser adquirido novamente se já existir. |
| **Switch de rede** | Switch Gigabit com portas suficientes para os equipamentos utilizados | **Conforme a rede** | Conectar o servidor e os computadores à rede cabeada. |
| **Nobreak** | Modelo dimensionado para a potência do servidor | **Recomendado** | Reduzir o risco de desligamentos bruscos por falta de energia. |
| **Computadores dos usuários** | Equipamentos existentes com navegador atualizado | **Sim, para acesso** | Permitir que a equipe use o Salvaí sem instalar um aplicativo em cada máquina. |

> **Resumo para o setor de compras:** se a organização já possui uma rede funcionando e um computador adequado para atuar como servidor, a implantação pode aproveitar essa estrutura. As compras adicionais dependem de uma avaliação dos recursos disponíveis.

**Observação:** o orçamento completo do laboratório CT9 considera a infraestrutura da sala e **não representa o custo isolado do Salvaí**.

---

## 4. Acesso à versão de demonstração na nuvem (*test drive*)

Antes de uma instalação local, é possível conhecer o funcionamento do **Salvaí** em um ambiente de demonstração hospedado na **AWS EC2**. O serviço pode ser acessado pelo navegador, e os favoritos cadastrados permanecem armazenados mesmo após o reinício do contêiner.

OBS: USUÁRIO- ADM // SENHA- ADM

- **Link da demonstração:** [Acessar o Salvaí](https://salvai.tail429159.ts.net/)
- **Endereço:** `https://salvai.tail429159.ts.net/`
- **Vídeo de demonstração:** [Assistir à apresentação e aos testes](https://www.youtube.com/watch?v=TIYCaBPzO6A)
- **Acesso à conta:** realizado mediante credenciais autorizadas; senhas administrativas não são divulgadas neste manual.

### Roteiro de avaliação rápida (3 minutos)

1. **Conhecer a lista de favoritos:** após fazer login, observar os links cadastrados na página inicial.
2. **Salvar e organizar:** adicionar um endereço de exemplo e associar uma etiqueta, como `pesquisa` ou `documentacao`.
3. **Encontrar o conteúdo:** pesquisar por um título ou etiqueta para localizar o favorito salvo.

**Ambiente de demonstração:** o Salvaí pode ser acessado pelo endereço HTTPS informado acima. A instalação local no CT9 continua sendo uma proposta, enquanto a demonstração foi realizada na AWS EC2.

---

## 5. Suporte e implantação

- **Responsável pelo projeto acadêmico:** Arthur Melo.
- **Serviço apresentado:** Salvaí — organização de links e referências digitais.
- **Implantação proposta:** instalação e configuração no servidor local disponibilizado pela organização.
- **Treinamento inicial:** apresentação do acesso, cadastro de favoritos, uso de etiquetas e pesquisa.
- **Prazo de instalação e suporte:** a definir conforme o ambiente e as condições de atendimento; não há contrato comercial ou prazo de suporte estabelecido neste projeto acadêmico.

**Documentação técnica:** [Repositório do projeto CT9 / SEMA](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-Arthur-D-Melo) e [Wiki de implantação](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-Arthur-D-Melo/wiki).

O Salvaí é a apresentação comercial de uma solução baseada em software livre. As informações de origem e implantação estão registradas na documentação técnica do projeto.
