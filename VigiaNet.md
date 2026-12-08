# 📘 Manual Executivo: VigiaNet – Monitoramento Inteligente de Redes

> **Empresa Fornecedora:** Breno Thiago Argemiro Santos (Breno Santos Redes)  
> **Categoria do Serviço:** Monitoramento e Gerenciamento de Redes  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **VigiaNet** é uma solução instalada diretamente na rede da sua instituição para que o gestor saiba, a qualquer
momento, **quais equipamentos estão ligados, onde estão e desde quando**, e seja **avisado no celular** quando
aparece algo desconhecido ou quando um equipamento importante para de responder. Tudo com privacidade e controle
local.

Foi pensado para laboratórios de pesquisa, onde computadores rodam cálculos longos, equipamentos de bancada ficam
ligados dia e noite e bolsistas chegam e saem com seus notebooks.

**Principais benefícios para a instituição:**

* **Saber quem está na rede, sem planilha:** o sistema encontra sozinho cada computador, notebook, celular e
  equipamento conectado, com fabricante, sala, bancada e horário. A lista se atualiza a cada poucos minutos.
* **Aviso imediato de intruso:** se um equipamento que ninguém conhece for ligado numa bancada (por exemplo, de
  madrugada), a equipe recebe um alerta no celular com o local exato da tomada.
* **Prevenção de perda de trabalho:** quando um computador que roda uma simulação ou um equipamento da rede deixa
  de responder, o responsável fica sabendo na hora, e não só quando o resultado não sai.
* **Histórico para decisões:** registro de quando cada equipamento esteve ligado, que mostra o uso real das salas e
  apoia o planejamento de compras e de horários.
* **Autonomia e privacidade:** todos os dados ficam guardados dentro da própria instituição, sem mensalidade e sem
  depender de serviço externo para funcionar.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **VigiaNet** é implantado **dentro da sua
instituição**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** a instituição providencia o servidor local e os itens listados na tabela
   abaixo (todos com preço de referência em atas públicas vigentes).
2. **Instalação Chave na Mão:** a equipe da **Breno Santos Redes** faz toda a instalação do sistema, a
   configuração de segurança, a ligação com os switches e pontos de acesso sem fio e o cadastro dos equipamentos
   conhecidos.
3. **Acesso Interno Simplificado:** depois da instalação, o gestor acessa o painel pelo navegador de qualquer
   computador da rede da UFS, e a equipe recebe os avisos pelo aplicativo de notificações no celular.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, a instituição precisará disponibilizar a
seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor local** | Servidor de rack 2U, 2 processadores, 64 GB de memória, discos espelhados, fonte redundante, 2 portas de rede (referência: Arquimedes Corporativo S). Para redes pequenas, basta um mini PC de 4 núcleos, 8 GB e 256 GB de SSD | Sim | **Equipamento principal**, onde o sistema é instalado e os dados ficam guardados. |
| **Firewall de borda** | Firewall corporativo com três zonas e inspeção de tráfego (referência: Check Point 1535 Appliance) | Sim | Protege o servidor e os laboratórios e separa a rede interna da rede do campus. |
| **Switch principal** | Switch gerenciável de 48 portas com 6 portas de 10 Gb/s e roteamento (referência: TP-Link SG6654X) | Sim | Centro da rede: liga os laboratórios, o servidor e o firewall. |
| **Switches das salas** | Switch gerenciável de 48 portas com 4 portas de 10 Gb/s (referência: TP-Link SG3452X), um por sala | Sim | Liga as bancadas e informa ao sistema em que tomada cada equipamento está. |
| **Pontos de acesso sem fio** | Wi-Fi 6 de teto (referência: TP-Link EAP670), 1 a 2 por sala | Recomendado | Rede sem fio dos pesquisadores, também acompanhada pelo sistema. |
| **Nobreak** | Nobreak senoidal de 3 kVA, um por rack (referência: SMS New Easy Pro 3200VA) | Recomendado | Protege servidor e rede contra quedas de energia e evita perda de dados. |

> **Resumo para o Setor de Compras:** para os laboratórios CT-09 e CT-12 o projeto completo (servidor, firewall,
> switches, Wi-Fi, nobreaks, racks e cabeamento) soma **R$ 80.006,27**, com preços de atas públicas vigentes; a
> lista detalhada está na planilha do projeto. Se a instituição já tiver rede e firewall funcionando, o único
> investimento obrigatório é o servidor local e um nobreak.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do
sistema no nosso ambiente de demonstração na nuvem:

* **Link de Acesso (Nuvem):** `https://vigianet.3-94-157-72.sslip.io`
* **Usuário:** não há; o acesso é só por senha
* **Senha:** entregue à avaliadora junto com o projeto (o ambiente está aberto na Internet)

### Roteiro de Avaliação Rápida (3 minutos):

1. **Painel Principal:** ao entrar, observe os quadros coloridos no topo: quantos equipamentos existem, quantos
   estão ligados agora, quais são os favoritos (a rede em si) e **1 dispositivo novo**, um equipamento desconhecido
   que apareceu de madrugada numa bancada do CT-12. Abaixo, a lista completa com nome, endereço e situação.
2. **Simulação Prática:** clique no menu **Rede** para ver o mapa da instalação montado pelo próprio sistema:
   entrada da Internet → firewall → switch principal → switches das salas e Wi-Fi → cada computador, com o número
   da tomada. Procure o "(desconhecido)" ligado na porta 46 do CT-12.
3. **Relatórios Gerenciais:** em **Acompanhamento → Eventos** veja o registro de entradas e saídas de cada
   equipamento na semana, e em **Acompanhamento → Presence** o calendário de uso das máquinas.

*(Nota: este ambiente na nuvem usa dados fictícios dos laboratórios apenas para demonstração e é recarregado
automaticamente todos os dias às 4h.)*

### Vídeo de demonstração

▶️ **[Assistir ao vídeo de treinamento (3 min 41 s)](https://youtu.be/0sOf6K8aqus)**: entrar no painel, encontrar um computador, investigar um equipamento desconhecido e ver o mapa da rede.

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Breno Thiago Argemiro Santos (Breno Santos Redes)
* **Consultor Técnico:** Breno Thiago Argemiro Santos
* **Prazo de Instalação Local:** 2 dias úteis após a entrega dos equipamentos e a montagem dos racks
