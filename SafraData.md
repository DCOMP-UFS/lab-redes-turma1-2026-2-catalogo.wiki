# 📘 Manual Executivo: SafraData Insights

> **Empresa Fornecedora:** Lucas Dantas Vasconcelos (SafraData)  
> **Categoria do Serviço:** Inteligência de Dados, Indicadores e Painéis Gerenciais para Pesquisa Científica  
> **Público-Alvo:** Grupo de Pesquisa em Processamento de Frutas e Hortaliças  
> **Modelo de Implantação:** Instalação Local (na infraestrutura dos laboratórios) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **SafraData Insights** é uma plataforma de análise de dados e painéis visuais instalada diretamente na rede dos laboratórios para apoiar o grupo de pesquisa **Processamento de Frutas e Hortaliças** na organização, cruzamento e visualização de resultados experimentais, com total privacidade local e sem a necessidade de conhecimentos de programação.

**Áreas de pesquisa atendidas pela solução:**
- Análises bioquímicas de frutos e hortaliças;
- Armazenamento e secagem de frutas e hortaliças;
- Ciência e tecnologia de alimentos;
- Controle de qualidade e segurança alimentar de produtos à base de frutas e hortaliças;
- Corantes naturais: fontes, copigmentação, estabilidade, usos e aplicações;
- Desenvolvimento de novos produtos alimentícios;
- Embalagens de produtos alimentares;
- Fisiologia pós-colheita e processamento de produtos de origem vegetal;
- Fisiologia vegetal;
- Microencapsulação de alimentos.

**Principais benefícios para o grupo de pesquisa:**
- **Autonomia e Sigilo Científico:** Todos os dados de ensaios, formulações e pesquisas inéditas ficam armazenados fisicamente nos laboratórios da instituição, sem envio de informações sensíveis para servidores externos e sem mensalidades em nuvem por pesquisador.
- **Agilidade na Análise de Experimentos:** Permite que pesquisadores, docentes e bolsistas transformem tabelas de medições (como estabilidade de corantes, curvas de secagem, testes de embalagens e parâmetros bioquímicos) em gráficos e relatórios visuais em poucos minutos.
- **Acompanhamento e Controle de Acesso:** Monitora indicadores de qualidade e metas dos projetos com envio automático de alertas por e-mail, controlando quais conjuntos de dados cada integrante ou linha de pesquisa pode visualizar.

---

## 2. Como funciona a contratação e implantação local

Diferente de ferramentas que cobram assinaturas mensais em nuvem e expõem dados de pesquisa fora da instituição, o **SafraData Insights** é implantado **dentro da infraestrutura local dos laboratórios**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** A instituição/grupo providencia o servidor local e os equipamentos de rede compatíveis listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **SafraData** realiza toda a preparação do servidor, instalação da plataforma, configuração de segurança e organização do acesso interno nas salas.
3. **Acesso Interno Simplificado:** Após a entrega, coordenadores e pesquisadores acessam os painéis diretamente pelo navegador de qualquer computador ou notebook conectado à rede dos laboratórios (cabeada ou Wi-Fi), sem precisar instalar programas nas estações de trabalho.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão atendendo simultaneamente dezenas de estações de trabalho nos laboratórios (ambiente dimensionado para até 94 usuários), a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Dedicado de Rack (2U)** | 2× Processadores Intel Xeon, 64 GB de memória RAM e armazenamento em SSD de alta velocidade com redundância | Sim | **Equipamento principal** onde a plataforma ficará instalada e onde todas as bases de dados e painéis de pesquisa ficarão armazenados com segurança. |
| **Roteador / Firewall Corporativo** | Equipamento de proteção de borda corporativo (ex.: linha Check Point Quantum Spark ou equivalente) | Sim | Protege a rede dos laboratórios contra invasões externas e controla o acesso dos usuários aos dados internos. |
| **Switch Central + Switches de Acesso** | 1 Switch central de 24 portas de alta velocidade + 2 Switches gerenciáveis de 48 portas Gigabit (com interligação por fibra óptica entre salas) | Sim | Interliga os computadores das bancadas ao servidor com alta velocidade e separa o tráfego das estações de pesquisa do ambiente administrativo. |
| **Antenas Wi-Fi Corporativas (Teto)** | 3 Pontos de acesso sem fio corporativos de alta densidade (Wi-Fi 6), instalados no teto | Recomendado | Garante sinal Wi-Fi estável e sem pontos cegos para notebooks e dispositivos móveis utilizados pelos pesquisadores nos laboratórios. |
| **Nobreak Corporativo** | Nobreak Senoidal Online de dupla conversão, 3 kVA (padrão rack 2U), autonomia mínima de 30 minutos | Recomendado | Protege o servidor e os equipamentos centrais contra quedas de energia, evitando interrupções em análises e perda de dados científicos. |

> **Resumo para o Setor de Compras:** Para implantação completa nos dois laboratórios do grupo (até 94 estações), o investimento engloba 1 servidor dedicado, 1 firewall corporativo, switches gerenciáveis com cabeamento estruturado, 3 antenas Wi-Fi e 1 nobreak de 3 kVA. Caso os laboratórios já possuam rede cabeada, Wi-Fi e proteção de borda operando adequadamente, o investimento essencial resume-se à aquisição do servidor dedicado e do nobreak.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local nos laboratórios, a coordenação do grupo pode testar todas as funcionalidades da plataforma através do nosso ambiente de demonstração hospedado na nuvem:

- **Link de Acesso (Nuvem):** `https://54.164.197.120.sslip.io/`
- **Usuário:** `safradata@email.com`
- **Senha:** `safradata123`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, observe a tela inicial organizada com os modelos de dados e relatórios disponíveis, pronta para exploração visual sem necessidade de programação.
2. **Simulação Prática:** Acesse o menu de **Modelos de Dados** para navegar pelas variáveis em formato de árvore e visualizar como resultados de ensaios (como análises bioquímicas, secagem, estabilidade de corantes e controle de qualidade) podem ser estruturados.
3. **Relatórios e Painéis:** Acesse a área de **Dashboards / Relatórios** para montar gráficos comparativos, acompanhar indicadores dos experimentos e gerar links de compartilhamento para apresentações científicas e reuniões do grupo.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e é reiniciado automaticamente a cada 24 horas).*

---

## 5. Suporte e Implantação

- **Empresa Responsável:** SafraData (Lucas Dantas Vasconcelos)
- **Consultor Técnico:** Lucas Dantas Vasconcelos
- **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos nos laboratórios