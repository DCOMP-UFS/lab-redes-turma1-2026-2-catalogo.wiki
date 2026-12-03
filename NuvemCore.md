# 📘 Manual Executivo: NuvemCore

> **Empresa Fornecedora:** Arthur Vieira  
> **Categoria do Serviço:** Compartilhamento de Arquivos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **NuvemCore** é uma solução instalada diretamente na rede da sua empresa para centralizar arquivos, permitir edição colaborativa de documentos em tempo real e organizar agendas de equipe com total privacidade e sem mensalidades por usuário.

**Principais benefícios para a empresa:**
* **Autonomia, Privacidade e Custo Zero de Assinatura:** Todos os documentos, planilhas e agendas ficam armazenados dentro da própria estrutura física da empresa, eliminando assinaturas mensais recorrentes em nuvens comerciais e garantindo controle total sobre informações confidenciais.
* **Continuidade e Fim da Perda de Arquivos:** As pastas pertencem aos setores e projetos da empresa — e não a contas pessoais de funcionários. Mesmo que um colaborador saia da equipe, todo o histórico de arquivos e versões anteriores permanece preservado e recuperável com um clique.
* **Produtividade em Tempo Real na Rede Interna:** Diversos colaboradores podem abrir e editar simultaneamente planilhas, textos e apresentações direto pelo navegador da empresa, com máxima velocidade local e sem precisar instalar pacotes de escritório pagos em cada computador.
* **Compartilhamento Seguro com Clientes e Parceiros:** Permite enviar materiais para pessoas de fora da empresa por links com senha e data de validade, além de criar pastas exclusivas de recebimento de entregas onde cada parceiro envia seus arquivos sem conseguir visualizar os documentos dos demais.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **NuvemCore** é implantado **dentro da sua empresa**, garantindo velocidade máxima na rede interna e total soberania sobre os dados:

1. **Aquisição dos Equipamentos:** Sua empresa providencia o servidor local e os itens de rede listados na tabela abaixo (ou aproveita a infraestrutura corporativa já existente).
2. **Instalação Chave na Mão:** A equipe técnica de **Arthur Vieira** realiza toda a instalação do sistema, blindagem de acesso, criação dos espaços por departamento, configuração de limites de armazenamento e treinamento dos usuários.
3. **Acesso Interno Simplificado:** Após a entrega, gestores e colaboradores acessam todos os arquivos, o editor de documentos e a agenda diretamente pelo navegador de qualquer computador ou celular autorizado na rede da empresa.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere com alta velocidade mesmo com dezenas de colaboradores editando documentos ao mesmo tempo, sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado** | Servidor compacto de rack (ou torre corporativa), processador multi-core (Intel Xeon ou equivalente), 16 GB a 64 GB de memória RAM, 2 discos SSD de 2 TB configurados com espelhamento automático | Sim | **Equipamento principal** onde o NuvemCore será instalado e onde os arquivos e versões ficarão salvos com proteção contra falha de disco. |
| **Roteador e Firewall Corporativo** | Roteador corporativo de borda acompanhado de equipamento de proteção de rede (firewall físico dedicado) | Sim | Controla o acesso à internet e protege o servidor interno contra acessos indevidos entre setores. |
| **Switch de Rede Corporativo** | Switch gerenciável Gigabit (24 ou 48 portas, conforme o número de computadores da empresa) com portas de alta velocidade para o servidor | Recomendado | Conecta as estações de trabalho ao servidor local na velocidade máxima da rede interna, evitando lentidão no envio de arquivos grandes. |
| **Ponto de Acesso Wi-Fi Corporativo** | Ponto de acesso Wi-Fi 6 de teto para ambientes com múltiplos usuários simultâneos | Opcional | Permite que notebooks e celulares corporativos acessem o NuvemCore e a agenda compartilhada sem fio com estabilidade. |
| **Nobreak Corporativo** | Nobreak senoidal online (1.500 VA a 3.000 VA, conforme o porte do rack) | Recomendado | Mantém o servidor e a rede ligados durante quedas de energia, evitando corrupção de arquivos e garantindo desligamento seguro. |

> **Resumo para o Setor de Compras:** Caso a empresa já possua rede cabeada e roteador corporativo em operação, o principal investimento em hardware será a compra de 1 servidor local dedicado com discos espelhados e 1 nobreak; para uma reforma completa de rede corporativa com até 48 estações, o investimento total em infraestrutura de rede e servidor fica abaixo de **R$ 50.000,00**, com **custo zero de licenciamento de software**.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, assista à demonstração rápida ou teste todas as funcionalidades do **NuvemCore** no nosso ambiente na nuvem:

> 🎥 **Vídeo de Demonstração (1 minuto):** [Assistir à apresentação do NuvemCore no Google Drive](https://youtu.be/OXT3JnzC7-c)

* **Link de Acesso (Nuvem):** [https://nuvemcore.3.208.142.236.nip.io](https://nuvemcore.3.208.142.236.nip.io)
* **Link da Agenda Integrada:** [Acessar Agenda Integrada do NuvemCore](https://nuvemcore.3.208.142.236.nip.io/caldav/.web/)
* **Usuário:** `demouser`
* **Senha:** `demonstracao`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal e Espaços da Equipe:** Ao entrar, observe no menu esquerdo a diferença entre a pasta **Personal** (rascunhos individuais) e a aba **Spaces** (pastas compartilhadas por setor/projeto com controle de permissões e cota de armazenamento).
2. **Edição Colaborativa e Histórico de Versões:** Abra o espaço **SpaceDemo**, clique em uma planilha ou documento para editar diretamente no navegador sem instalar nenhum programa, salve a alteração e acesse o menu **Detalhes → Versões** para ver como o sistema permite restaurar estados anteriores a qualquer momento.
3. **Agenda Integrada e Compartilhamento:** Acesse o link da **Agenda Integrada** com o mesmo login para consultar e criar calendários de equipe e reserva de salas, ou clique em **Compartilhar → Links Públicos** dentro de qualquer pasta/arquivo para testar o envio seguro protegido por senha e data de validade.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e é restaurado periodicamente após os testes).*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Arthur Vieira
* **Consultor Técnico:** Arthur Vieira
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos na empresa