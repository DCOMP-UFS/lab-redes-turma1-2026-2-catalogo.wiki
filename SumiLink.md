# 📘 Manual Executivo: SumiLink

> **Empresa Fornecedora:** João Simões
> **Categoria do Serviço:** Segurança e Controle de Acesso (compartilhamento seguro de informações)
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **SumiLink** é uma solução instalada diretamente na rede da sua empresa para que a equipe **envie senhas, dados
sigilosos e arquivos por um link que só abre uma vez** e depois desaparece sozinho, com total privacidade e controle
local.

Hoje, quando alguém manda uma senha, uma planilha confidencial ou a localização de uma área sensível por e-mail ou
aplicativo de mensagens, essa informação fica guardada para sempre: na caixa de entrada, no celular, no backup. Com o
SumiLink, a informação existe para **uma única leitura**.

**Principais benefícios para a empresa:**
* **Nada fica guardado:** depois que o destinatário abre o link, a informação é apagada. Se ninguém abrir, ela some
  sozinha no prazo escolhido (de 1 hora a 30 dias).
* **Nem o servidor consegue ler:** a informação é embaralhada no próprio computador de quem envia, antes de sair da
  máquina. O servidor da empresa guarda só um conteúdo ilegível, e nem o administrador de TI consegue abri-lo.
* **Sem cadastro e sem treinamento:** funciona no navegador, em qualquer computador ou celular, sem criar contas.
  Parceiros de fora da empresa também conseguem usar.
* **Dados dentro de casa:** o serviço roda num servidor da própria empresa, sem depender de site de terceiros e sem
  mensalidade.
* **Aviso de leitura anterior:** se alguém interceptar o link e abrir antes, o destinatário verdadeiro recebe o aviso de que a
  mensagem já foi lida e sabe que precisa trocar a senha.

**Aplicação proposta para o PIBi-Lab/UFS:** compartilhar coordenadas de sítios com fósseis e credenciais com parceiros
de outras universidades, reduzindo a exposição dessas informações em históricos de e-mail e mensagens.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **SumiLink** é implantado **dentro da sua empresa**,
garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** sua empresa providencia o servidor local e os itens básicos listados na tabela
   abaixo. Se já houver um servidor com espaço livre, ele pode ser reaproveitado.
2. **Instalação Chave na Mão:** a equipe técnica da **João Simões** instala o sistema, configura o endereço seguro
   (cadeado no navegador), isola o servidor numa área protegida da rede e liga o painel de acompanhamento com alertas.
   A instalação é automatizada e pode ser refeita de forma idêntica em minutos.
3. **Acesso Interno Simplificado:** depois da instalação, qualquer pessoa autorizada acessa o SumiLink pelo navegador,
   em qualquer computador da rede da empresa. Parceiros externos só abrem os links recebidos.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua empresa precisará disponibilizar a seguinte
estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local** | Mínimo para o serviço: processador de 2 núcleos, 4 GB de RAM, 40 GB de SSD, 1 porta de rede Gigabit. No projeto da UFS foi usado um servidor de rack 2U (32 GB, 2 discos espelhados, rede de 10 Gbit/s), que também atende outros serviços: R$ 23.300,00 em ata vigente | Sim | **Equipamento principal**, onde o sistema é instalado e onde ficam as mensagens embaralhadas até a leitura. |
| **Nobreak** | Senoidal, 1,5 kVA a 3 kVA, de rack ou torre | Recomendado | Mantém o servidor ligado em quedas de energia e evita desligamentos bruscos. |
| **Firewall / Roteador de Borda** | Firewall corporativo com regras por porta (o servidor só precisa receber acesso web seguro) | Recomendado | Protege o servidor e libera para a Internet só o necessário para parceiros externos abrirem os links. |
| **Switch de Rede** | Switch Gigabit gerenciável, com separação de redes | Opcional | Coloca o servidor numa área isolada da rede, separada dos computadores dos usuários. |
| **Nome na Internet** | Um endereço como `sumilink.suaempresa.com.br` | Recomendado | Gera o cadeado de segurança no navegador e facilita o acesso de parceiros externos. |

**Orçamento do projeto apresentado (CT-09 e CT-12): R$ 73.956,02.** O total inclui os ativos de rede, servidor, nobreaks, racks, cabeamento e infraestrutura óptica; a compra das estações de trabalho fica fora desse valor. Esse é o orçamento considerado na faixa **🟡 Médio — R$ 50.000 a R$ 200.000** do catálogo. A tabela acima descreve os requisitos para implantar o serviço; reaproveitar equipamentos existentes é um cenário alternativo ao projeto completo orçado.

> **Resumo para o Setor de Compras:** se a empresa já tem rede cabeada, firewall e um servidor com espaço livre, o
> investimento em hardware é **zero**. Caso contrário, basta **1 servidor de pequeno porte e 1 nobreak**. Não há licença
> nem mensalidade de software.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema
através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [https://54-172-14-35.sslip.io](https://54-172-14-35.sslip.io) (ambiente de demonstração; verificar disponibilidade antes da avaliação)
* **Usuário:** não precisa. O SumiLink não exige cadastro.
* **Senha:** não precisa.

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** ao entrar, você vê uma caixa de texto. Escreva uma informação de teste (por exemplo,
   `Senha do Wi-Fi da diretoria: Teste123`), escolha em quanto tempo o link expira e clique em **Criar link**.
2. **Simulação Prática:** copie o link gerado e abra numa **janela anônima** ou em outro aparelho, como se fosse o
   destinatário. Clique em **Revelar** e a mensagem aparece.
3. **Prova de Segurança:** abra **o mesmo link de novo**. O SumiLink informa que a mensagem já foi lida e não existe
   mais. Teste também o envio de um arquivo (até 250 MB).

*(Nota: este ambiente na nuvem existe só para demonstração. Não envie informações reais. As mensagens não lidas são
apagadas automaticamente no prazo escolhido.)*

### Vídeo de treinamento rápido
[▶ Assistir ao vídeo de demonstração do SumiLink](<https://www.youtube.com/watch?v=7UvSR59Q1eQ>)

---

## 5. Suporte e Implantação

* **Empresa Responsável:** João Simões
* **Consultor Técnico:** João Victor Carvalho Simões
* **Prazo de Instalação Local:** 1 dia útil após a entrega do servidor, incluindo testes e orientação à equipe de TI
* **Manutenção:** atualização programada da versão e acompanhamento por painel com alertas de indisponibilidade

---

## 6. Primeiros Passos para os Usuários

**Para enviar uma informação sigilosa:**
1. No computador da empresa, abra o navegador e acesse o endereço do SumiLink informado pela TI.
2. Cole o texto ou anexe o arquivo, escolha a validade do link e clique em **Criar link**.
3. Envie o link ao destinatário pelo canal de costume (e-mail, mensagem). O link sozinho não revela nada a quem não o
   abrir primeiro.

**Para receber:**
1. Clique no link recebido e depois em **Revelar**.
2. Copie a informação para onde precisar. Ela não poderá ser aberta de novo.
3. Se aparecer o aviso de que a mensagem já foi lida e você não a abriu, avise quem enviou: alguém pode ter visto
   o link antes.

**Limite da solução:** quem recebe pode copiar o conteúdo depois de revelá-lo. O link de uso único reduz a exposição, mas não impede essa cópia.

**Boas práticas:** use validade curta (1 hora a 1 dia) para senhas e mande a senha e o usuário em links separados.

---

[⬅ Voltar para o Catálogo Principal](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-catalogo/wiki)
