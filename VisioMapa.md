# 📘 Manual Executivo: Visiomapa

> **Responsável Técnico:** João Pedro Mello  
> **Categoria do Serviço:** Portal de Mapas Interativos e Publicação de Dados Geográficos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **Visiomapa** é uma solução instalada diretamente na rede da sua organização para ajudar gestores e equipes a **reunir, organizar e publicar mapas interativos** dos seus dados, com total privacidade e controle local.

Ele foi pensado para centros de pesquisa como o **GP-SUL**, o Grupo de Pesquisa sobre Política Internacional e Sul-Americana. O GP-SUL guardava mapas e planilhas espalhados em computadores pessoais e pendrives. Com o Visiomapa, esse material vira um portal único: os pesquisadores publicam as informações, e qualquer pessoa as explora pelo navegador, clicando nos pontos do mapa.

**Principais benefícios para a empresa:**
* **Uma versão oficial dos dados:** Todos os mapas e tabelas ficam em um só lugar, organizados por tema. Quando um membro da equipe sai, o trabalho dele continua disponível.
* **Resultados visíveis para o público:** Com um clique, um mapa interno vira uma página pública que estudantes, jornalistas e gestores podem abrir de qualquer lugar, sem cadastro.
* **Controle de quem vê e quem edita:** O gestor define o que é rascunho interno, quem pode alterar cada mapa e o que fica aberto ao público.
* **Autonomia e privacidade:** Os dados ficam armazenados dentro da própria organização, sem mensalidade e sem depender de serviços de terceiros.
* **Integração com as ferramentas da equipe:** Os mapas publicados podem ser abertos nos programas de mapas que os pesquisadores já usam no dia a dia.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **Visiomapa** é implantado **dentro da sua organização**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** Sua organização providencia o servidor local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica de **João Pedro Mello** realiza toda a instalação do sistema, a configuração de segurança e a integração com os equipamentos da sua rede. O servidor fica em uma área protegida, separada dos computadores da equipe e da rede de visitantes.
3. **Acesso Interno Simplificado:** Após a instalação, a equipe acessa o portal pelo navegador de qualquer computador da sala. O público acessa os mapas publicados pela internet, sem enxergar mais nada da rede interna.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua organização precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local de Rack** | Processador de 8 núcleos, 32 GB de memória, 2 discos SSD de 1,92 TB espelhados, 2 portas de rede de 10 Gigabit, profundidade de até 45 cm | Sim | **Equipamento principal** onde o Visiomapa é instalado e onde os mapas ficam armazenados. Para uma avaliação ou uso leve, basta um computador com 4 núcleos, 8 GB de memória e 120 GB de SSD. |
| **Firewall / Roteador de Borda** | Equipamento de rack com 6 ou mais portas de rede Gigabit e 2 portas de fibra | Sim | Ponto de entrada da internet. Deixa o público chegar apenas ao portal de mapas e protege o restante da rede. |
| **Switch de Rede Gerenciável** | Switch de 48 portas Gigabit + switch de distribuição com portas de 10 Gigabit | Sim | Liga os computadores da sala e o servidor, separando equipe, visitantes e servidor em redes isoladas. |
| **Ponto de Acesso Wi-Fi** | Wi-Fi 6 de teto, com suporte a rede separada para visitantes | Recomendado | Permite que visitantes vejam os mapas pelo celular sem acesso aos computadores da equipe. |
| **Nobreak** | Nobreak senoidal de rack de 2 kVA, com placa de rede | Recomendado | Protege o servidor contra quedas de energia e evita perda de dados ou desligamentos bruscos. |
| **HD Externo de Backup** | HD externo USB 3.0 de 4 TB | Recomendado | Guarda a cópia de segurança diária de todos os mapas. |

> **Resumo para o Setor de Compras:** No caso do GP-SUL, a rede da sala será refeita na reforma, então a compra inclui o servidor, o firewall, os dois switches, o ponto de acesso Wi-Fi, o nobreak e o HD de backup: cerca de **R$ 59 mil em equipamentos**, mais o cabeamento previsto no Termo de Referência. **Não há custo de licença de software.** Uma organização que já tenha rede, roteador e switches funcionando precisa comprar apenas o servidor, o nobreak e o HD de backup.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** `http://visiomapa.98.82.51.161.nip.io` ou `http://98.82.51.161`
* **Usuário:** `demo`

> O navegador vai avisar que o certificado não é reconhecido (ambiente de demonstração). Clique em **Avançado → Continuar**.
* **Senha:** `Visiomapa2026`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, observe as pastas organizadas por tema de pesquisa: *Instituições Internacionais*, *Paradiplomacia* e *Integração Regional*.
2. **Simulação Prática:** Abra a pasta **Integração Regional**, escolha o mapa **"MERCOSUL e CAN"** e clique em **Visualizador**. Ligue e desligue as camadas na lista à esquerda e clique em uma capital para ver se o país é membro do MERCOSUL, da Comunidade Andina ou dos dois.
3. **Publicação para o público:** Copie o endereço do mapa e abra-o em uma janela anônima do navegador. O mapa aparece sem pedir senha, exatamente como o público o verá.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e pode ser reiniciado pela nossa equipe a qualquer momento, sem aviso.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** João Pedro Mello
* **Consultor Técnico:** João Pedro Mello
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos, mais 1 dia para a certificação dos pontos de rede
* **Treinamento:** vídeos curtos e guia de primeiros passos na página do Visiomapa (`/landing-page`)
