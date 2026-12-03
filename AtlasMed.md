# 📘 Manual Executivo: AtlasMed 

> **Responsável Técnico:** Gustavo Gomes  
> **Categoria do Serviço:** Armazenamento em Nuvem Privada
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe  

---

## 1. Descrição Executiva do Projeto

O **AtlasMed** é uma solução instalada diretamente na rede da sua empresa para centralizar o armazenamento seguro de prontuários e arquivos clínicos integrado a um visualizador web de exames médicos (padrão DICOM), eliminando a dependência de servidores externos lentos ou assinaturas recorrentes por volume de dados.

**Principais benefícios para a empresa:**
* **Soberania e Conformidade com a LGPD**: Todos os prontuários, laudos e imagens diagnósticas ficam armazenados
exclusivamente dentro da própria clínica ou hospital, sem depender de servidores de terceiros para funcionar.

* **Visualização Imediata de Exames Médicos**: Permite que médicos e especialistas abram tomografias, ressonâncias,
ultrassons e raios-X diretamente pelo navegador de qualquer consultório, com ferramentas de zoom, brilho, contraste e
medição, sem precisar instalar programas pesados em cada computador.

* **Agilidade no Atendimento e Compartilhamento Seguro**: Elimina a perda de mídias físicas (CDs/DVDs) e permite
compartilhar laudos e exames entre setores ou com pacientes por meio de links protegidos por senha e prazo de validade.

## 2. Como funciona a contratação e implantação local



Diferente de sistemas que dependem de mensalidades em nuvem, o **AtlasMed** é implantado **dentro da sua empresa**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** Sua empresa providencia o computador/servidor local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **Gomes** realiza toda a instalação do sistema, configuração de segurança e integração com os equipamentos da sua rede.
3. **Acesso Interno Simplificado:** Após a instalação, o gestor acessa os painéis pelo navegador de qualquer computador conectado à rede da empresa (ou via acesso remoto seguro).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor corporativo** | 1 porta LAN SFP+, baias 3.5" SATA/SAS para HDs Hot-swappable, 2 CPUs, fontes Hot-Swappable | Sim | Equipamento principal onde o software será instalado e os dados serão armazenados|  
| **Roteador / Gateway Empresarial** | 1 porta WAN RJ45, 1 porta WAN SFP+, 8 portas LAN RJ45, suporte a VLAN (`802.1Q`), NAT, QoS, VPN e firewall de camada 7. | Sim | **Gateway principal** que conecta o laboratório à internet, realiza o roteamento entre sub-redes e aplica regras de firewall. |
| **Switch Gerenciável L2+ (24 Portas)** | 24 portas RJ45 Gigabit (`10/100/1000 Mbps`), 4 slots SFP+ 10G, porta de console e capacidade de comutação de 128 Gbps. | Sim |Distribui a rede Gigabit para as estações e servidores, permitindo o isolamento lógico via VLANs e uplinks de 10 Gbps. |
| **Ponto de Acesso Wi-Fi 6** | Access Point *indoor* padrão Wi-Fi 6 (`802.11ax`), alimentação PoE / 12V e suporte a múltiplos SSIDs com VLAN. | Recomendado | Fornece conectividade sem fio de alta velocidade para dispositivos móveis e auxiliares no laboratório. |
| **Distribuidor Interno Óptico (DIO)** | Módulo padrão rack 19" com capacidade para 12 fibras ópticas (12FO) e acopladores SC. | Sim | Acomoda e protege as emendas e terminações de fibra óptica dentro do rack. |
| **Transceiver Óptico SFP+ 10G** | Módulo óptico SFP+ multimodo para taxa de 10 Gbps com conector Duplex LC. | Sim | Realiza a interface óptica de 10 Gbps entre o roteador e os switches no rack. |
| **Cordão Óptico Duplex LC-LC** | Cordão óptico multimodo duplex com conectores LC-LC UPC e comprimento de 2,5 m a 3 m. | Sim | Interliga fisicamente os módulos SFP+ dos ativos de rede em alta velocidade. |
| **Cabeamento Horizontal UTP** | Cabo U/UTP rígido 4 pares 24 AWG Cat6 e Cat6A homologado ANATEL. | Sim | Conduz o tráfego de dados estruturado do rack até as bancadas, o servidor e o ponto de acesso. |
| **Conectores RJ45 (Macho e Fêmea)** | Conectores fêmea (*Keystone Jack*) e plugs macho RJ45 compatíveis com Cat6 e Cat6A. | Sim | Realizam a terminação dos cabos UTP nas tomadas das bancadas, no *patch panel* e nos cabos de manobra. |
| **Rack de Piso 24U ou maior** | Gabinete fechado padrão 19" de 24U ou maior com pelo menos 800mm de profundidade  com régua de tomadas e organizadores de cabos. | Sim | Acomoda, organiza e protege fisicamente todos os ativos de rede, o servidor e o nobreak. |
| **Nobreak Senoidal 5 kVA** | Nobreak de 5 kVA formato rack 3U. | Recomendado | Mantém os ativos de rede e o servidor operando durante quedas de energia, evitando interrupções e perda de dados. |



> **Resumo para o Setor de Compras:** Caso a empresa possua infraestrutura de rede já instalada, o único investimento em hardware será no servidor, e cabos para conexão.



---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

<!-- INSTRUÇÃO: Disponibilize uma instância rodando na nuvem AWS (turma de lab) para o gestor testar antes de comprar os equipamentos locais. Lembre-se de ocultar qualquer nome ou logotipo do software original. -->

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** https://atlasmedlabredes.tail5ef6f4.ts.net/login
* **Usuário:** `joaodasilva`
* **Senha:** `atlasmed123`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal (Arquivos):** Ao entrar, observe a estrutura organizada de diretórios por exames/dia dos exames/pacientes e o acesso imediato aos exames clínicos armazenados.
2. **Simulação Prática (Visualizador DICOM):** Clique em um arquivo de exame (`.dcm`) no menu **Arquivos** para visualizar a renderização nativa no navegador, testando ferramentas diagnósticas como ajuste de contraste (*Window/Level*), zoom e navegação entre fatias.


### Manual de acesso (vídeo):

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/Lntd0AFqsZg/0.jpg)](https://www.youtube.com/watch?v=Lntd0AFqsZg)


---


## 5. Suporte e Implantação

* **Empresa Responsável:** Gustavo Gomes Soluções de Informática
* **Consultor Técnico:** Gustavo Gomes
* **Prazo de Instalação Local:** 2 dias úteis após a entrega dos equipamentos na empresa