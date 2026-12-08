# 📘 Manual Executivo: 2FA Labs

> **Empresa Fornecedora:** Vinícius Furtado
> **Categoria do Serviço:** Monitoramento e Segurança
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **2FA Labs** é uma solução instalada diretamente na rede da sua empresa que **guarda e gera os códigos de verificação em duas etapas** da equipe, aqueles números de 6 dígitos que mudam a cada 30 segundos e são pedidos depois da senha em e-mails, bancos, portais do governo e sistemas internos. Tudo funciona com total privacidade e controle local.

Hoje esses códigos ficam presos a um único celular. Quando o aparelho é perdido, trocado ou fica sem bateria, a pessoa perde o acesso às contas e a recuperação costuma levar dias. Em computadores compartilhados, o usuário ainda precisa alternar o tempo todo entre o computador e o celular. Com o 2FA Labs, os códigos ficam disponíveis **pelo navegador, em qualquer computador ou celular**, protegidos por login e guardados num servidor da própria empresa.

**Principais benefícios para a empresa:**
* **Fim do "perdi o celular, perdi o acesso":** os códigos ficam guardados no servidor da empresa, com cópia de segurança diária. A troca ou perda de um aparelho não bloqueia ninguém.
* **Códigos em qualquer tela:** o usuário consulta o código no próprio computador em que está trabalhando, sem precisar pegar o celular a cada login.
* **Dados dentro de casa:** as informações ficam guardadas de forma embaralhada no servidor da empresa. Mesmo que alguém copie o banco de dados, não consegue lê-las.
* **Pensado para computadores compartilhados:** a sessão se encerra sozinha após alguns minutos sem uso, e nada fica gravado nas máquinas dos laboratórios ou salas.
* **Organização:** as contas podem ser separadas em grupos (pessoais, de setor, de projeto) e encontradas com uma busca rápida.
* **Sem licença e sem mensalidade:** o investimento é só no equipamento e na implantação.

**O que o 2FA Labs não faz:** não substitui as senhas, não bloqueia invasores e não funciona com serviços que mandam o código por SMS ou e-mail. Ele atende os serviços que oferecem a opção "aplicativo autenticador".

**Aplicação proposta:** laboratórios de informática de uso compartilhado, onde alunos e professores precisam acessar contas protegidas a partir de computadores que não são seus.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **2FA Labs** é implantado **dentro da sua empresa**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** sua empresa providencia o servidor local e os itens básicos listados na tabela abaixo. Se já houver um servidor com espaço livre, ele pode ser reaproveitado.
2. **Instalação Chave na Mão:** a equipe técnica de **Vinícius Furtado** instala o sistema, configura o endereço seguro (cadeado no navegador), isola o servidor numa área protegida da rede, ativa a cópia de segurança diária e cria a conta do administrador. A instalação é automatizada e pode ser refeita de forma idêntica em poucos minutos.
3. **Acesso Interno Simplificado:** depois da instalação, cada pessoa autorizada acessa o 2FA Labs pelo navegador de qualquer computador ou celular conectado à rede da empresa, com o próprio usuário e senha.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local** | Mínimo para o serviço: processador de 2 núcleos, 4 GB de memória, 64 GB de SSD, 1 porta de rede Gigabit. No projeto apresentado foi usado um servidor de rack 1U (32 GB de memória, 2 discos espelhados, garantia no local de 3 anos): R$ 33.880,00 estimados | Sim | **Equipamento principal**, onde o sistema é instalado e onde os códigos ficam guardados, de forma embaralhada. |
| **Endereço com cadeado de segurança** | Um nome de acesso como `2falabs.suaempresa.com.br` e o certificado de segurança correspondente | Sim | Gera o cadeado no navegador. Sem ele, a leitura dos códigos pela câmera e o login com chave física não funcionam. |
| **Nobreak** | Senoidal, 1 kVA a 1,5 kVA, de rack ou torre | Recomendado | Mantém o servidor ligado em quedas de energia e evita desligamentos bruscos. |
| **Firewall / Roteador** | Corporativo, com regras de acesso por serviço | Recomendado | Permite que só o acesso ao 2FA Labs chegue ao servidor, e que só a equipe de TI consiga administrá-lo. |
| **Switch de Rede Gerenciável** | Gigabit, 24 ou 48 portas, com separação de redes | Opcional | Coloca o servidor numa área isolada, separada dos computadores dos usuários. |
| **Chave de segurança física** | Chave USB/NFC compatível com o padrão FIDO2 | Opcional | Permite que administradores e professores entrem no 2FA Labs sem digitar senha, com mais proteção. |

**Orçamento do projeto apresentado (um laboratório): R$ 233.360,00.** O total inclui três servidores de rack (serviço, monitoramento e nomes de rede), a rede completa em três camadas com switches de alta densidade, o Wi-Fi e as licenças dos equipamentos de rede. A compra das estações de trabalho, a energia e o cabeamento ficam fora desse valor. A tabela acima descreve os requisitos mínimos para implantar o serviço. Reaproveitar equipamentos existentes é um cenário alternativo ao projeto completo orçado.

> **Resumo para o Setor de Compras:** se a empresa já tem rede cabeada, firewall e um servidor com espaço livre, o investimento em hardware é **zero**: basta o endereço com cadeado de segurança. Caso contrário, compre **1 servidor de pequeno porte e 1 nobreak**. Não há licença nem mensalidade de software.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema no nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** `https://2fa.100-27-98-228.sslip.io/` (verificar disponibilidade antes da avaliação)

> Use somente dados inventados. A conta de demonstração é compartilhada, e o que você cadastrar fica visível para outras pessoas que usarem o ambiente.

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** ao entrar, você vê a lista de contas protegidas, como cartões com o nome do serviço. Clique em um cartão: o código de 6 dígitos aparece com uma barra mostrando o tempo até a troca. Clique no código para copiá-lo.
2. **Simulação Prática:** escolha **Formulário avançado**. Preencha *Service* com `Teste`, *Account* com `gestor@teste` e escolha o método TOTP e preencha  *Chave* com `JBSWY3DPEHPK3PXP`, e salve. A nova conta aparece na lista gerando códigos. No celular, teste também a opção de **ler um QR code pela câmera**, que é como as contas reais são cadastradas.
3. **Segurança e Organização:** em **Settings**, veja o **bloqueio automático** (a sessão se encerra após minutos sem uso) e a organização das contas em **Groups**. Depois, exclua a conta `Teste`.

*(Nota: este ambiente na nuvem existe só para demonstração. Não cadastre contas reais. A interface da demonstração pode aparecer em inglês. Na instalação local, ela é configurada em português quando disponível.)*

### Vídeo de treinamento rápido
[▶ Assistir ao vídeo de demonstração do 2FA Labs](<https://drive.google.com/file/d/1SNO0XrhphsoHJoQykH6UbAeitYWlH53M/view?usp=sharing>)

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Vinícius Furtado
* **Consultor Técnico:** Vinícius Viana Amaral Furtado
* **Prazo de Instalação Local:** 1 dia útil após a entrega do servidor, incluindo testes e orientação à equipe de TI
* **Manutenção:** cópia de segurança diária automática, atualização programada da versão e acompanhamento por painel com alertas de indisponibilidade

---

## 6. Primeiros Passos para os Usuários

**Para cadastrar uma conta no 2FA Labs:**
1. Acesse o endereço do 2FA Labs informado pela TI e entre com seu usuário e senha.
2. No serviço que você quer proteger (e-mail, banco, portal), ative a verificação em duas etapas e escolha a opção **"aplicativo autenticador"**. O serviço vai mostrar um QR code.
3. No 2FA Labs, clique em **New** e aponte a câmera para o QR code, ou envie uma imagem dele.
4. Digite no serviço o código de 6 dígitos mostrado pelo 2FA Labs para concluir a ativação.

**Para usar no dia a dia:**
1. Quando o serviço pedir o código, abra o 2FA Labs e clique na conta.
2. Copie o código e cole no serviço antes que ele troque.
3. Ao terminar, saia do 2FA Labs, principalmente em computadores compartilhados.

**Limite da solução:** se o servidor estiver fora do ar, os códigos ficam indisponíveis até ele voltar. Por isso, guarde em local seguro os **códigos de recuperação** que cada serviço oferece ao ativar a verificação em duas etapas.

**Boas práticas:** use uma senha forte e exclusiva para o 2FA Labs, não compartilhe seu usuário, e nunca envie um código a quem pedir por telefone ou mensagem.

---

[⬅ Voltar para o Catálogo Principal](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-catalogo/wiki)
