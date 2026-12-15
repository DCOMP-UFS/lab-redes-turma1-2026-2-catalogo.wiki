# Wiki Oficial — Serviço InfraMidia (InfraNet - Soluções em Rede)

Bem-vindo à página inicial da documentação comercial e técnica do **InfraMidia**, a solução de mídia colaborativa, trilhas sonoras e acervo audiovisual desenvolvida pela **InfraNet - Soluções em Rede** para o **GAME — Grupo de Estudos de Arqueologia e Mídias Eletrônicas (UFS)**.

---

> **Link da solução em rede: ** *(`http://ec2-44-217-54-184.compute-1.amazonaws.com/`)*  

## 📚 Índice de Documentação

| Documento | Público-Alvo | Descrição |
| :--- | :--- | :--- |
| 🌐 **[Portal Web / Wiki Interativa (`index.html`)](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/index.html)** | Todos os públicos (responsivo mobile/desktop) | Landing page institucional da **Infranet** e portal de treinamento interativo do **Inframídia** (`css/style.css` + `js/main.js`). |
| 📘 **[Manual Executivo Comercial](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/manual-executivo-inframidia.md)** | Diretoria, Coordenação do GAME e Setor de Compras | Apresentação comercial sem jargões técnicos, benefícios, lista de compras de hardware e roteiro de Test Drive na nuvem AWS (3 minutos). |
| 🧑‍💻 **[Manual de Utilização](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/manual-utilizacao.md)** | Pesquisadores e Estudantes do GAME | Tutorial passo a passo verificado na versão implantada: acesso, cadastro, login, interface, playlists, fila (*waitlist*) e chat. |
| 🛠️ **[Manual de Implantação Técnica (Ubuntu Server LTS)](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/manual-implantacao-ubuntu.md)** | Equipe de TI e Engenharia de Redes | Guia passo a passo de provisionamento no Ubuntu Server LTS, arquitetura de portas (`80/443` Nginx -> `127.0.0.1:6041` -> MongoDB `:27017` e Redis `:6379`) e validação. |
| 🎬 **[Roteiro do Vídeo de Apresentação](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/roteiro-video-apresentacao.md)** | Apresentadores e Avaliadores | Roteiro estruturado de 5 a 7 minutos cobrindo contexto GAME, subida via `/iac` no Ubuntu e demonstração ao vivo na AWS. |
| ⚙️ **[Infraestrutura como Código (`/iac`)](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/iac/README.md)** | Equipe de Operações e DevOps | Scripts automatizados (`setup-ubuntu.sh`, `deploy-aws.sh`, `backup-inframidia.sh`, `test-inframidia.sh`), `docker-compose.yml` e [documentação da AWS](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/iac/docs/infraestrutura-aws.md). |
| 📐 **[Documentação Completa de Engenharia (`/docs`)](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/docs/README.md)** | Engenharia de Redes e Avaliadores | Plantas baixas, projeto físico, heatmaps Omada, projeto lógico, Packet Tracer (`.pkt`), BOM PNCP e matriz de testes. |

---

## 🎥 Vídeo de Apresentação (Slide 10)

> **Status:** Gravado  
> **Link do Vídeo Gravado:** *(`https://drive.google.com/file/d/1yuZD5zlgMCJQk_5aJX3n6EH2DiJyLxwW/view?usp=sharing`)*  
> **Roteiro Utilizado:** [roteiro-video-apresentacao.md](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-LucasFe3152/blob/main/landing-page/roteiro-video-apresentacao.md)

---

## 🏢 Informações do Projeto

* **Empresa Fornecedora:** InfraNet - Soluções em Rede
* **Consultor Técnico:** Lucas Feitosa (Lucas Feitosa Lima Sátiro)
* **Cliente:** GAME — Grupo de Estudos de Arqueologia e Mídias Eletrônicas (Universidade Federal de Sergipe — UFS)
* **Serviço Implantado:** InfraMidia (instalação local dedicada na Sala Técnica Central + ambiente Test Drive na AWS)