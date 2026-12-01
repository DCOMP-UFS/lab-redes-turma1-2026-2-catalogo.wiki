# 📘 Manual Executivo: NeuroView

> **Empresa Fornecedora:** Beatriz Baroni Sousa — responsável técnica pelo projeto acadêmico
>
> **Categoria do Serviço:** Mídias e Visualização
>
> **Modelo de Implantação:** Proposta de instalação local na infraestrutura do GPBIOMA, com demonstração implantada na AWS EC2

---

## 1. O que é e para que serve?

O **NeuroView** é um serviço de visualização de modelos de redes neurais destinado ao **GPBIOMA — Grupo de Pesquisa em Biotecnologia e Meio Ambiente da Universidade Federal de Sergipe**. Pelo navegador, pesquisadores e estudantes podem explorar a estrutura dos modelos e compreender como suas operações se conectam.

O serviço integra o projeto da disciplina de **Laboratório de Redes — UFS (2026.2)**, que propõe uma infraestrutura cabeada e sem fio para aproximadamente 30 pesquisadores. A visualização apoia o estudo dos modelos e a discussão técnica entre os integrantes do grupo.

**Principais benefícios para o GPBIOMA:**

* **Compreensão dos modelos:** apresentação visual da estrutura e das conexões entre as operações de uma rede neural.
* **Acesso pelo navegador:** utilização da interface nos computadores dos pesquisadores, com acesso ao endereço do serviço.
* **Apoio ao trabalho em equipe:** uma referência visual para explicar e discutir as arquiteturas utilizadas nas atividades de pesquisa.

---

## 2. Como funciona a contratação e implantação local

O **NeuroView** é oferecido como uma proposta de instalação na infraestrutura local do GPBIOMA, sob responsabilidade técnica de Beatriz Baroni Sousa.

1. **Aquisição dos Equipamentos:** o GPBIOMA providencia ou disponibiliza a infraestrutura prevista no projeto, incluindo o servidor físico, os equipamentos de rede e os materiais descritos no orçamento.
2. **Instalação Chave na Mão:** na proposta local, a equipe fornecedora realiza a instalação e a configuração do NeuroView, integrando o serviço à infraestrutura do laboratório.
3. **Acesso Interno Simplificado:** após a instalação proposta, os pesquisadores e estudantes poderão acessar o NeuroView pelo navegador nos computadores conectados à rede interna.

A instalação na infraestrutura do GPBIOMA integra a **proposta acadêmica**. A demonstração na **AWS** é um ambiente separado, já implantado, que permite conhecer o serviço antes da instalação local proposta.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

A tabela apresenta os equipamentos e as especificações adotados no projeto, como referência para cotação da infraestrutura local. Esses dados descrevem a solução planejada para o GPBIOMA.

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor físico Dell** | Intel Xeon E-2414, 16 GB de RAM ECC, 2 × 2 TB SATA, RAID 1 e trilhos para rack; R260 como referência documental | Sim, na proposta local | Hospedar os serviços previstos para a infraestrutura local, incluindo a proposta de execução do NeuroView. |
| **Switches de acesso** | SG3428: 24 portas Gigabit e quatro SFP; SG3428MP: 24 portas Gigabit PoE+ | Sim, no projeto de rede | Conectar os computadores e o ponto de acesso sem fio à rede do laboratório. |
| **Switch de distribuição** | SG3428XF: 20 SFP, quatro combo SFP/RJ45 e quatro SFP+; uplinks previstos em CAT.6 a 1 Gb/s | Sim, no projeto de rede | Interligar os switches de acesso e concentrar a distribuição da rede. |
| **Ponto de acesso Wi-Fi** | EAP650, Wi-Fi 6 AX3000, com instalação prevista no teto | Sim, no projeto de rede | Oferecer conectividade sem fio aos pesquisadores. |
| **Rack** | CWB RPA 1916UP570, 19 polegadas, 16U e profundidade externa mínima de 570 mm | Sim, no projeto físico | Organizar switches, patch panels, servidor e demais componentes do conjunto. |
| **Cabeamento e terminações** | UTP CAT.6 para 35 enlaces; dois patch panels de 24 portas, tomadas de superfície e patch cords | Sim, no projeto de rede | Distribuir as conexões cabeadas dos 30 computadores, quatro reservas e um ponto de acesso. |
| **Nobreak e PDU** | Nobreak para rack de 3.000 VA / 2.700 W, com previsão de até 3U; PDU de 32 A | Sim, no projeto físico | Proteger os ativos de rede e organizar a distribuição elétrica dos equipamentos. |

> **Resumo para o Setor de Compras:** o orçamento acadêmico reúne **19 itens, totalizando R$ 69.549,07**, incluindo um rack de **16U** e o servidor Dell de **R$ 13.773,80**. O orçamento contempla os equipamentos e materiais da infraestrutura proposta para o laboratório.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

A demonstração do NeuroView está hospedada na **AWS** e permite conhecer a interface antes da implantação proposta no laboratório.

* **Link de Acesso (Nuvem):** https://neuroview.tail7db04a.ts.net/
* **Usuário:** não exigido no acesso atual à demonstração.
* **Senha:** não exigida no acesso atual à demonstração.

### Modelos para teste

Para testar o NeuroView, você pode utilizar um modelo próprio ou baixar um dos modelos de exemplo disponibilizados no repositório oficial do Netron.

- **Repositório oficial do Netron:** [https://github.com/lutzroeder/netron](https://github.com/lutzroeder/netron)
- **Modelo utilizado no vídeo:** [Exermote — Core ML (.mlmodel)](https://github.com/Lausbert/Exermote/raw/master/ExermoteInference/ExermoteCoreML/ExermoteCoreML/Model/Exermote.mlmodel)

No repositório oficial, procure a seção **Models**, selecione um modelo compatível e baixe o arquivo para o computador. Depois, abra o NeuroView e utilize a opção **Open Model** para carregar o arquivo.

### Roteiro de Avaliação Rápida (3 minutos):

1. **Abrir um modelo:** acesse o endereço da demonstração e utilize a opção de abrir um arquivo. Selecione um modelo compatível disponível no seu computador para visualizar sua estrutura.
2. **Navegar pelo grafo:** explore o diagrama apresentado, acompanhe as conexões entre as operações e use a navegação e o zoom para observar diferentes partes do modelo.
3. **Consultar propriedades:** selecione uma operação no grafo e consulte as propriedades apresentadas na interface. Relacione essas informações à posição da operação e às suas conexões no modelo.
4. **Exportar a arquitetura:** utilize a opção de exportação para salvar a representação gráfica do modelo em formato PNG.

**Vídeo tutorial:** [NeuroView | Tutorial de Utilização e Demonstração Prática](https://youtu.be/9iNhLR7ywsc)

*(Nota: o acesso depende de o ambiente de demonstração estar em funcionamento.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Beatriz Baroni Sousa — responsável pelo projeto acadêmico NeuroView/GPBIOMA.
* **Consultor Técnico:** Beatriz Baroni Sousa.
* **Prazo de Instalação Local:** a implantação no GPBIOMA é oferecida como proposta acadêmica, sem prazo de instalação estabelecido no projeto.