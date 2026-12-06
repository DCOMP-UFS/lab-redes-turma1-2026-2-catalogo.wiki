# 📘 Manual Executivo: Dcomp notes

> **Responsável:** João Pedro Andrade Sá Gonzaga · **Categoria:** Produtividade e Gestão Web

> ▶️ **[Assistir à apresentação do Dcomp notes](https://drive.google.com/file/d/1oszlfExjU1w70EzGhAcoLDBZOwidt8rv/view?usp=sharing)**
>
> 🌐 **[Abrir a demonstração](https://52.3.114.126.sslip.io/)**

## Sobre o serviço

O Dcomp notes é uma wiki para reunir informações, tutoriais e procedimentos em um só lugar. As páginas podem ser consultadas no navegador e organizadas por assuntos. Pessoas autorizadas também podem editar o conteúdo e acompanhar as alterações pelo histórico.

A demonstração traz páginas sobre computação, redes e Alan Turing. Para uso no FarmaToxLab, o conteúdo e as permissões devem ser definidos e revisados pela equipe responsável.

### Funcionalidades

- Criação e edição de páginas de forma colaborativa.
- Pesquisa de informações por palavras-chave.
- Histórico de versões e acompanhamento das alterações.
- Controle de acesso por usuário e permissões.

## Experimente a demonstração

Acesse **[Dcomp notes](https://52.3.114.126.sslip.io/)** no navegador. O endereço usa HTTPS, na porta padrão **443**.

1. Clique em **Cadastre-se** e informe seu nome, e-mail, nome de usuário e uma senha criada por você.
2. Entre com o usuário e a senha escolhidos. Não é necessário esperar senha por e-mail.
3. Abra uma das páginas, como o [roteiro de demonstração](https://52.3.114.126.sslip.io/demonstracao:roteiro). Faça uma edição de teste, salve e confira as **Revisões anteriores**.

O cadastro está aberto para a demonstração e não exige confirmação do e-mail. Use uma senha exclusiva e informações fictícias nos testes. A recuperação de senha por e-mail ainda não está configurada.

Eu sou responsável por iniciar a demonstração na AWS e verificar sua disponibilidade. Se a página não abrir, avise-me para que eu confira o serviço. O acesso também depende da rede usada pelo visitante; o teste dentro da rede da UFS ainda precisa ser realizado.

## Como funciona

```mermaid
flowchart LR
  A["Usuário no navegador"] -->|HTTPS| B["Dcomp notes"]
  B --> C["Páginas, pesquisa e histórico"]
```

Na demonstração, a aplicação está hospedada na AWS. A equipe pode acessar as páginas pelo navegador enquanto o ambiente estiver ativo.

## Implantação proposta

A solução pode ser instalada em um computador ou servidor conectado à rede da instituição. Antes da implantação, é necessário levantar a quantidade de usuários, a rede disponível, as permissões, a rotina de cópias de segurança e as necessidades de manutenção. Depois da configuração, serão feitos testes de acesso, edição e recuperação das informações.

A instalação no FarmaToxLab é uma proposta; a demonstração atual está hospedada em ambiente acadêmico na AWS. Condições de implantação, prazo e suporte dependem de definição com a instituição.

## Investimento estimado

Para um cenário inicial de laboratório com **48 computadores já disponíveis**, a pesquisa de materiais soma **R$ 25.048,12** em itens com preço, incluindo equipamentos de rede, cabeamento estimado, rack, energia e um computador para o serviço. O DokuWiki é software livre e essa soma se refere à infraestrutura proposta.

**Faixa preliminar: 🟢 baixo, até R$ 50.000.** A soma não inclui instalação, acessórios, frete e outros custos ainda não dimensionados; por isso, o valor final e até a faixa podem mudar após a medição da sala e novas cotações. Preços, estoque e condições devem ser confirmados antes de qualquer compra.

O detalhamento do projeto e das fontes está no [repositório individual da disciplina](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-jpedro-gonzaga/blob/main/docs/orcamento-estimativo-2026-12-06.md), cujo acesso é restrito.

## Suporte e apresentação

**Responsável:** João Pedro Andrade Sá Gonzaga. O prazo e as condições de suporte serão definidos conforme a implantação.

A solução utiliza [DokuWiki](https://www.dokuwiki.org/dokuwiki), software livre distribuído sob GPL v2. A [apresentação em vídeo](https://drive.google.com/file/d/1oszlfExjU1w70EzGhAcoLDBZOwidt8rv/view?usp=sharing) mostra a proposta e as funcionalidades do serviço.
