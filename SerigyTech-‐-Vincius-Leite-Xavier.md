# 📘 Manual Executivo: AcervoFlux Media Engine

> **Empresa Fornecedora:** SerigyTech Infraestrutura & Soluções Digitais (Vinícius Leite Xavier)  
> **Categoria do Serviço:** Otimização Inteligente de Acervos Digitais, Desempenho de Rede e Observabilidade  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **AcervoFlux Media Engine** é uma solução instalada diretamente na rede da sua instituição para ajudar gestores e coordenadores de laboratório a **entregar imagens, pranchas técnicas e acervos de alta resolução com velocidade instantânea, sem travar os computadores nem sobrecarregar a internet**, mantendo total privacidade e controle local.

**Principais benefícios para a instituição:**
* **Economia Extrema de Banda e Velocidade:** O sistema ajusta automaticamente o tamanho e o formato de cada imagem para a tela de quem está acessando, reduzindo em até 90% o peso dos arquivos na rede interna e evitando lentidão mesmo com 48 usuários simultâneos.
* **Autonomia, Privacidade e Segurança:** Todo o processamento e o armazenamento dos acervos permanecem dentro dos servidores físicos da própria instituição, protegidos contra acessos indevidos e arquivos maliciosos, sem depender de mensalidades de terceiros para operar.
* **Painéis de Acompanhamento para Decisão:** Oferece indicadores visuais claros sobre a saúde dos servidores, o tempo de resposta das estações e o volume de dados economizados, facilitando a gestão e o planejamento de novos investimentos.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas externas que cobram por volume de tráfego ou armazenamento em nuvem, o **AcervoFlux Media Engine** é implantado **dentro da sua infraestrutura física**, garantindo resposta em milissegundos na rede do laboratório:

1. **Aquisição dos Equipamentos:** A instituição providencia os servidores locais, os ativos de rede e a proteção elétrica listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **SerigyTech Infraestrutura & Soluções Digitais** realiza toda a montagem do rack, organização do cabeamento estruturado, instalação dos sistemas, isolamento de segurança e testes de certificação.
3. **Acesso Interno Simplificado:** Após a entrega, professores, alunos e gestores acessam os acervos e os painéis gerenciais diretamente pelo navegador de qualquer estação do laboratório ou via acesso remoto autorizado.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere com alta disponibilidade para até 48 postos de trabalho simultâneos, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidores Locais de Rack (2 unidades)** | Servidor padrão Rack 19" (2U), 2 processadores Intel Xeon, 64 GB de memória RAM com correção de erros (ECC), armazenamento SSD NVMe em espelhamento (RAID) | Sim | **Equipamentos principais** onde o motor de processamento de imagens, o banco de dados interno e os painéis de acompanhamento ficam instalados com redundância. |
| **Roteador / Firewall Corporativo de Borda** | Roteador empresarial com suporte a conexão em fibra óptica, proteção contra invasões e túnel seguro para integração externa | Sim | Ponto central de entrada da internet e escudo de proteção que separa a rede dos alunos dos servidores internos. |
| **Switch de Rede de Alta Densidade** | Switch gerenciável de 48 portas Gigabit Ethernet | Sim | Interliga todos os 48 pontos de rede das bancadas do laboratório aos servidores locais com velocidade máxima. |
| **Nobreak Senoidal Online (Rack 2U — 3000VA)** | Nobreak de dupla conversão com banco de baterias para autonomia mínima de 30 minutos | Recomendado | Protege os servidores e os equipamentos de rede contra quedas ou oscilações de energia, evitando perda de dados e desligamentos bruscos. |
| **Rack Fechado 19" (24U) e Cabeamento Cat.6** | Gabinete de rack com ventilação, réguas de tomadas 20A, organizadores, painéis de conexão e cabos de rede Cat.6 certificados | Sim | Acomoda de forma segura, ventilada e organizada todos os servidores e distribuidores de rede da sala. |

> **Resumo para o Setor de Compras:** "Para implantar o laboratório completo do zero com capacidade para 48 estações, o setor de compras deve cotar 2 servidores de rack de alto desempenho, 1 switch de 48 portas, 1 roteador/firewall corporativo, 1 nobreak de 3000VA e os materiais de rack e cabeamento estruturado."

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação física no laboratório, a coordenação pode testar todas as funcionalidades de entrega otimizada de imagens através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** `http://100.59.105.87:8080/insecure/rs:fill:700:500/g:sm/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp`

# Sequência de Comandos para Testar a Aplicação (imgproxy)

Abaixo estão os endpoints e comandos prontos para validar o funcionamento e os filtros de processamento de imagem da sua instância do **imgproxy**.

---

## 1. Verificar Saúde do Serviço (Healthcheck)
Valida se o servidor está ativo e respondendo às requisições HTTP.

* **URL Direta:** [http://100.59.105.87:8080/health](http://100.59.105.87:8080/health)
* **Comando Terminal:**
  ```bash
  curl -i "http://100.59.105.87:8080/health"
  ```

---

## 2. Efeito de Desfoque (Blur)
Redimensiona a imagem para `700x500` (preenchimento) e aplica desfoque gaussiano (`bl:10`).

* **URL Direta:** [Visualizar imagem com Blur](http://100.59.105.87:8080/insecure/rs:fill:700:500/bl:10/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp)
* **Comando Terminal (baixar arquivo):**
  ```bash
  curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/bl:10/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_blur.webp
  ```

---

## 3. Efeito de Nitidez (Sharpen)
Redimensiona a imagem para `700x500` e realça os contornos e detalhes (`sh:1.5`).

* **URL Direta:** [Visualizar imagem com Sharpen](http://100.59.105.87:8080/insecure/rs:fill:700:500/sh:1.5/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp)
* **Comando Terminal (baixar arquivo):**
  ```bash
  curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/sh:1.5/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_sharpen.webp
  ```

---

## 4. Rotação de Imagem (Rotate)
Redimensiona a imagem para `700x500` e rotaciona em 90 graus (`rot:90`).

* **URL Direta:** [Visualizar imagem Rotacionada](http://100.59.105.87:8080/insecure/rs:fill:700:500/rot:90/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp)
* **Comando Terminal (baixar arquivo):**
  ```bash
  curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/rot:90/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_rotacao.webp
  ```

---

## ⚡ Executar Todos os Testes de Uma Vez
Copie e cole o bloco abaixo no seu terminal para testar o healthcheck e baixar todas as imagens de teste simultaneamente:

```bash
curl -i "http://100.59.105.87:8080/health" && \
curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/bl:10/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_blur.webp && \
curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/sh:1.5/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_sharpen.webp && \
curl -s "http://100.59.105.87:8080/insecure/rs:fill:700:500/rot:90/plain/https://images.unsplash.com/photo-1506744038136-46273834b3fb@webp" -o teste_rotacao.webp && \
ls -lh teste_*.webp
````

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao acessar o endereço de demonstração, observe o comparativo em tempo real entre o tamanho original de uma prancha arquitetônica pesada (em megabytes) e a versão otimizada entregue instantaneamente ao navegador.
2. **Simulação Prática:** Acesse o menu **Otimizador sob Demanda** para testar diferentes dimensões de tela (miniatura, visualização em bancada ou tela cheia) e note o carregamento imediato sem perda de nitidez.
3. **Relatórios Gerenciais:** Clique em **Indicadores de Desempenho** para visualizar os gráficos prontos de economia de banda, tempo médio de resposta e disponibilidade do serviço para apresentação à diretoria.

*(Nota: Este ambiente na nuvem utiliza um acervo de demonstração apenas para avaliação técnica e é reiniciado automaticamente a cada 24 horas).*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** SerigyTech Infraestrutura & Soluções Digitais
* **Consultor Técnico:** Vinícius Leite Xavier
* **Prazo de Instalação Local:** 3 a 5 dias úteis após a entrega dos equipamentos e conclusão da infraestrutura civil no laboratório