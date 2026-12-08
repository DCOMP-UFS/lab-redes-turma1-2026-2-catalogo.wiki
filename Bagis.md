# 📘 Manual Executivo: Bagis

> **Empresa Fornecedora:** Matheus Evangelista Oliveira da Silva  
> **Responsável Técnico:** Matheus Evangelista Oliveira da Silva  
> **Categoria do Serviço:** E-Commerce  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. Contexto e Problema de Negócio

Muitas empresas vendem apenas em grandes plataformas de venda pela internet. Nesse modelo, a empresa paga uma comissão a cada venda, não é dona dos dados dos seus clientes e fica sujeita às regras da plataforma. Além disso, a rede interna costuma ser desorganizada, com computadores dos funcionários, sistemas e administração misturados.

Quanto mais a empresa vende, mais isso custa e mais risco ela corre. Por isso, é necessário **agora** ter uma loja própria, instalada na empresa, com uma rede segura e preparada para crescer.

---

## 2. Objetivos do Projeto

- Colocar no ar uma **loja virtual própria**, sem comissão por venda e com os dados guardados dentro da empresa.
- Organizar a rede em **três camadas** (núcleo, distribuição e acesso), separando funcionários, servidor e administração.
- Usar **somente software livre**.
- Entregar lista de compras com preços de referência e um rack organizado, com espaço para crescimento.

---

## 3. Escopo Resumido

| Está incluso | Não está incluso |
| :--- | :--- |
| Instalação e configuração da loja no servidor | Internet com endereço fixo e roteador de borda (já existentes) |
| Rede em três camadas, com regras de acesso | Compra dos equipamentos (feita pela empresa) |
| Projeto físico: planta, pontos de rede e rack | Cadastro dos produtos na loja, domínio e certificado |
| Lista de equipamentos e orçamento | Manutenção após a instalação e obras civis |
| Demonstração na nuvem | Bandeja, organizadores, cabos de manobra e mão de obra (fora dos valores do orçamento) |

---

## 4. Solução Proposta (Visão Geral)

### Resumo da Arquitetura

A rede tem três camadas. O **núcleo** liga a empresa à internet. A **distribuição** separa a rede em três grupos (funcionários, servidor e administração) e aplica as regras de quem pode acessar o quê. O **acesso** conecta os computadores. Um **único servidor** guarda a loja, o banco de dados e o serviço de nomes, tudo com programas livres.

Os clientes chegam à loja pela internet, os funcionários usam a loja e a internet pela rede interna, e só o administrador acessa os equipamentos.

### Benefícios Diretos

- **Segurança:** clientes só enxergam a loja, funcionários ficam separados do servidor e a administração é restrita a um computador.
- **Escalabilidade:** o rack tem 5U livres e a rede dos funcionários comporta mais de 100 computadores.
- **Facilidade de gerenciamento:** um servidor só e um painel de administração simples.
- **Velocidade:** a loja roda dentro da rede da empresa, com conexões Gigabit.
## 5. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

- **Link de Acesso (Loja):** [http://52.202.135.132](http://52.202.135.132)
- **Link de Acesso (Painel):** [http://52.202.135.132/admin](http://52.202.135.132/admin)
- **Usuário:** `matheus08@academico.ufs.br`
- **Senha:** `Senha123!`
- **Vídeo demonstrativo:** [https://youtu.be/vmFQnDgEl6A](https://youtu.be/vmFQnDgEl6A)