# 📘 Manual Executivo: HealthCode Lab

<!-- INSTRUÇÃO: O Nome Comercial do Serviço é um nome fictício baseado no tipo de serviço e aplicação. Utilize nomes que funcionem como marketing, que lembre a funcionalidade ou área de aplicação (interesse de seus clientes) -->

> **Empresa Fornecedora:** Irlan Felipe Alves dos Santos  
> **Categoria do Serviço:** Ambiente de programação, prototipagem e visualização interativa  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

<!-- INSTRUÇÃO: Explique em linguagem simples, sem siglas técnicas (evite SNMP, VLAN, SSH, ICMP) e SEM citar o nome do software open-source original. Foque no problema de negócio que o serviço resolve. -->

O **HealthCode Lab** permite que alunos e professores criem páginas, gráficos e materiais interativos pelo navegador. Quem prepara uma atividade pode escrever um exemplo e ver o resultado ao lado, na mesma tela. Durante uma aula, a turma pode alterar os valores de um gráfico ou o comportamento de um botão e observar o efeito da mudança.

**Principais benefícios para a empresa:**

* **Preparação das aulas:** O professor pode testar a atividade no navegador e usar o mesmo editor nas estações do laboratório. A instalação do serviço fica concentrada no servidor da instituição.
* **Flexibilidade nas atividades:** A turma pode escrever textos em Markdown, experimentar estilos para uma página ou programar em linguagens como JavaScript, Python e R.
* **Comparação de resultados:** Alunos e professores podem experimentar duas formas de apresentar os mesmos dados. Por exemplo, ao trocar contagens por percentuais, é possível perceber como o tamanho de cada grupo afeta a leitura de um gráfico.

---

## 2. Como funciona a contratação e implantação local

<!-- INSTRUÇÃO: Deixe claro que o sistema roda na infraestrutura física do cliente, mas quem faz todo o trabalho técnico de instalação é a empresa do aluno. -->

O **HealthCode Lab** é implantado **dentro da sua empresa**, em um servidor conectado à rede do laboratório. A instituição fornece a infraestrutura e a **Irlan Santos Tecnologia** realiza a implantação.

1. **Aquisição dos Equipamentos:** A instituição disponibiliza o servidor e a conexão de rede indicados na tabela abaixo. A equipe avalia os equipamentos existentes para identificar o que pode ser reaproveitado.
2. **Instalação Chave na Mão:** A Irlan Santos Tecnologia instala o ambiente, configura o endereço de acesso na rede institucional e verifica se as estações autorizadas conseguem abrir o editor.
3. **Acesso Interno Simplificado:** Alunos e professores abrem o endereço do serviço pelo navegador. Na entrega, um representante da instituição altera um exemplo em uma estação do laboratório e confere o resultado na prévia.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

<!-- INSTRUÇÃO: Como o software será instalado LOCALMENTE, especifique aqui o servidor/máquina onde o sistema vai rodar e os equipamentos de rede compatíveis que o cliente precisa ter ou comprar. Use linguagem comercial para o setor de compras. -->

O editor precisa de um servidor e de uma conexão à rede. As quantidades e os valores abaixo são referências do orçamento do CT12 de 17/11/2026, dimensionado para 48 estações cabeadas e um ponto de acesso sem fio.

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local / Mini PC** | Referência do CT12: 4 núcleos, 8 GB de memória e 256 GB de armazenamento. Uma unidade por R$ 4.196,80. | Sim. Pode ser reaproveitado. | Hospeda o editor e o disponibiliza às estações do laboratório. |
| **Switch de Acesso** | Uma porta Gigabit livre e um cabo compatível para conectar o servidor à rede. Para as 48 estações, o CT12 prevê um switch Gigabit de 48 portas com alimentação pela rede (PoE+), por R$ 4.248,78. | Sim para a conexão. O switch existente pode atender. | Conecta as bancadas à rede pela qual os alunos acessam o editor. |
| **Nobreak** | Modelo de rack, on-line, de 3 kVA. Uma unidade por R$ 5.299,00. | Recomendado | Mantém o rack em funcionamento durante quedas breves de energia e permite desligar o servidor de forma controlada. |
| **Switches de Núcleo e de Distribuição** | Dois switches de 24 portas Gigabit com enlaces de 10 Gb/s, a R$ 2.224,40 cada. **Total: R$ 4.448,80.** | Conforme a topologia da rede | No CT12, um concentra o tráfego das bancadas e o outro o encaminha entre a rede dos alunos e a dos servidores. |
| **Rack Fechado de 24U** | Padrão de 19 polegadas, com bandeja, régua de tomadas e instalação. **Total do kit: R$ 3.842,30.** | Se faltar espaço adequado no rack existente | Acomoda o servidor e os switches e reúne as conexões do laboratório em um local de manutenção. |
| **Cabo de Rede Cat.6** | Três caixas de 305 m, a R$ 1.070,00 cada, para cobrir os 689 m de percurso previstos. **Total: R$ 3.210,00.** | Para instalar os pontos previstos | Forma os trechos fixos entre o rack, as tomadas das bancadas e o ponto de acesso sem fio. |
| **Cabos de Conexão Cat.6 (patch cords)** | 97 cabos prontos de 2,5 m, a R$ 20,06 cada. **Total: R$ 1.945,82.** | Para equipar os pontos previstos | Cada estação usa dois cabos, um na bancada e outro no rack. O 97º faz a conexão do ponto de acesso sem fio no rack. |

> **Resumo para o Setor de Compras:** Em um laboratório com a rede pronta, confira primeiro se há servidor compatível, porta de rede livre e proteção elétrica. Para montar ou ampliar as bancadas, cote apenas as quantidades que faltam. [Consultar a planilha de materiais e preços do CT12](https://github.com/IrlanS0/lab-redes/blob/main/LaboratorioCT12/F%C3%ADsico/BOM-Laboratorio-CT12.xlsx).

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

<!-- INSTRUÇÃO: Disponibilize uma instância rodando na nuvem AWS (turma de lab) para o gestor testar antes de comprar os equipamentos locais. Lembre-se de ocultar qualquer nome ou logotipo do software original. -->

Antes de adquirir os equipamentos ou agendar a instalação local, você pode experimentar o HealthCode Lab no ambiente de demonstração hospedado na nuvem.

* **Link de Acesso (Nuvem):** [Abrir a demonstração do HealthCode Lab](https://livecodes.98-85-110-14.sslip.io/)
* **Usuário:** Acesso livre.
* **Senha:** Dispensada.

### Roteiro de Avaliação Rápida (3 minutos):

1. **Painel Principal:** Abra a demonstração e localize o editor de HTML e a área de resultado. É nessa área que você verá o gráfico enquanto o edita.
2. **Simulação Prática:** Substitua o conteúdo do editor de HTML pelas duas linhas abaixo. Elas mostram 12 ocorrências no grupo A e 18 no grupo B. Com as duas barras na mesma escala, a do grupo B é mais longa.

   ```html
   <p><label>Grupo A — 12 ocorrências <meter value="12" max="40"></meter></label></p>
   <p><label>Grupo B — 18 ocorrências <meter value="18" max="40"></meter></label></p>
   ```

3. **Relatórios Gerenciais:** Para apresentar a proporção de ocorrências, ajuste o máximo de cada barra ao tamanho do grupo. O grupo A tem 20 participantes e o B tem 40. Na primeira linha, troque `max="40"` por `max="20"`. Agora a barra A é a mais longa: 12 de 20 correspondem a **60%**, enquanto 18 de 40 correspondem a **45%**. O [vídeo de apresentação](https://youtu.be/5EAI4sU-ihY) mostra como alternar as duas leituras com um botão.

*(Nota: O exemplo de demonstração utiliza dados fictícios.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Irlan Santos Tecnologia (Irlan Felipe Alves dos Santos)
* **Consultor Técnico:** Irlan Santos
* **Prazo de Instalação Local:** 4 dias úteis.

---

<div align="center">

**🎓 Universidade Federal de Sergipe (UFS)**  
Departamento de Computação (DCOMP) • Laboratório de Redes de Computadores (2026.2 – Turma 1)

*Catálogo acadêmico de soluções de infraestrutura de rede com implantação local assistida e ambientes de demonstração em nuvem.*  
[⬆ Voltar ao Catálogo Principal](./Home)

</div>
