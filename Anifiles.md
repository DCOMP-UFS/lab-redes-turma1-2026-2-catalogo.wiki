# 📁 Anifiles — Compartilhamento Temporário de Arquivos

**Serviço:** Anifiles  
**Cliente do projeto:** Observatório de Tecnologia, Inovação e Organizações (OTIO/UFS)  
**Software utilizado:** [015 — projeto de código aberto](https://github.com/keven1024/015)  
**Ambiente de demonstração:** servidor Ubuntu LTS na AWS EC2, com Docker Compose  
**Investimento estimado em equipamentos e materiais:** **R$ 57.768,04 — Médio** (faixa de R$ 50.000 a R$ 200.000 do catálogo)

> **O que é o Anifiles?** Uma solução para enviar arquivos ou textos e compartilhar o conteúdo por links temporários, sem exigir que o destinatário instale um programa.

[Apresentação](#-1-apresentação-da-solução) • [Requisitos](#-2-requisitos-mínimos) • [Primeiros passos](#-3-manual-de-primeiros-passos) • [Testes](#-4-como-testar-o-serviço) • [Implantação](#-5-implantação-em-ubuntu) • [Vídeo](#-6-vídeo-de-demonstração)

---

## 🧭 1. Apresentação da solução

### Necessidade atendida

Em atividades acadêmicas e organizacionais, muitas vezes é necessário compartilhar arquivos com outras pessoas por um período limitado. O **Anifiles** oferece um ponto central para essa troca, sob controle da infraestrutura escolhida pela instituição.

### O que a solução oferece

- Envio de arquivos pelo navegador.
- Geração de links para compartilhar e baixar arquivos.
- Compartilhamento de textos.
- Recursos de expiração, senha e limitação de downloads, quando configurados.
- Processamento de tarefas em segundo plano.
- Execução em infraestrutura própria, sem depender de uma plataforma externa para hospedar cada arquivo.

O Anifiles utiliza o software livre **015**; **Anifiles é o nome adotado para o serviço do OTIO**. As imagens Docker e o repositório de origem continuam identificados como `015`.

### Visão geral da arquitetura

```text
Computador do usuário
       │
       │ Navegador / HTTP
       ▼
Servidor Ubuntu (AWS EC2)
       │
       │ Porta 8080
       ▼
Aplicação web (app)
       ├── worker: processamento de tarefas
       ├── Redis: informações e filas
       └── uploads/: arquivos enviados
```

| Componente | Finalidade |
| :--- | :--- |
| Servidor Ubuntu | Hospeda o serviço. |
| Docker Compose | Inicia e gerencia os três contêineres. |
| `app` | Exibe o site e recebe as solicitações. |
| `worker` | Processa tarefas em segundo plano. |
| `redis` | Armazena metadados e dados de apoio ao funcionamento. |
| `uploads/` | Guarda os arquivos enviados ao servidor. |

### Investimento estimado

De acordo com a BOM acadêmica do projeto, o custo estimado é:

| Composição | Valor |
| :--- | ---: |
| Equipamentos e materiais | **R$ 57.768,04** |
| Instalação, certificação e configuração | R$ 11.500,00 |
| **Estimativa total do projeto de rede** | **R$ 69.268,04** |

A classificação **Médio** considera apenas equipamentos e materiais, de acordo com a legenda da Wiki do catálogo. O valor contempla o projeto de infraestrutura de rede do OTIO, **não somente o custo isolado do software Anifiles**. Os valores são estimativos; alguns preços usam itens equivalentes e referências que ainda exigem conferência de atas/PNCP.

---

## 🖥️ 2. Requisitos mínimos

### Para os usuários

É suficiente ter:

- computador ou outro dispositivo com navegador atualizado;
- conexão de rede com acesso ao endereço do serviço;
- espaço disponível para salvar os arquivos baixados.

Não é necessário instalar um programa específico para utilizar o site.

### Para o servidor

| Recurso | Ambiente validado no projeto |
| :--- | :--- |
| Infraestrutura | AWS EC2 `t3.micro` |
| Sistema operacional | Ubuntu 26.04.1 LTS |
| Arquitetura | `x86_64` |
| Memória RAM | 1 GiB na instância de teste |
| Processamento | 2 vCPUs compartilhadas na instância de teste |
| Software | Docker Engine e Docker Compose |
| Porta de acesso | TCP 8080 |
| Armazenamento | Disco com espaço para imagens Docker e arquivos enviados |

**Atenção:** essa é a configuração **validada para demonstração**, não um dimensionamento mínimo oficial para uso em produção. O tamanho adequado do servidor depende de usuários simultâneos, arquivos, capacidade de armazenamento e disponibilidade desejada. Na EC2 de teste, havia 3,3 GB livres após baixar as imagens; por isso foram utilizados arquivos pequenos.

---

## 📘 3. Manual de primeiros passos

### 3.1. Entrar no Anifiles

1. Abra seu navegador.
2. Digite o endereço fornecido pelo responsável pelo servidor.
3. Aguarde a página inicial do Anifiles carregar.

Na demonstração da AWS, o endereço segue este formato:

```text
http://IP_PUBLICO_DA_EC2:8080
```

**Exemplo ilustrativo:** `http://203.0.113.10:8080` — não é o endereço real do serviço. Use o IP informado pelo responsável técnico.

### 3.2. Enviar um arquivo

1. Na página inicial, escolha a opção de envio de arquivos.
2. Selecione um arquivo no computador.
3. Configure, se desejar e se a interface disponibilizar, a expiração, a senha ou o limite de downloads.
4. Inicie o envio e aguarde a confirmação.
5. Copie o link de compartilhamento gerado.

### 3.3. Compartilhar e baixar

1. Envie o link à pessoa que receberá o arquivo.
2. O destinatário abre o link no navegador.
3. Se houver senha, ele a informa.
4. Ele utiliza a opção de download para salvar o arquivo.
5. Confirma que o arquivo recebido é o esperado.

### 3.4. Compartilhar um texto

1. Acesse a opção de compartilhamento de texto.
2. Digite ou cole o conteúdo.
3. Configure as opções disponíveis.
4. Gere o link e compartilhe com o destinatário.

**Cuidados:** o serviço é voltado a transferências **temporárias**, e não substitui uma solução de backup permanente. A demonstração utilizou **HTTP sem criptografia**, portanto não envie arquivos confidenciais ou dados sensíveis nesse ambiente de teste.

---

## ✅ 4. Como testar o serviço

Os testes abaixo servem para avaliar a aplicação **já implantada** na infraestrutura. Eles foram executados com sucesso na validação acadêmica de 02/12/2026.

### Teste 1 — Acesso pelo navegador

1. Abra `http://IP_PUBLICO_DA_EC2:8080`.
2. Verifique se a página inicial aparece.

**Esperado:** o site carrega sem erro.

### Teste 2 — Upload

1. Crie ou escolha um arquivo `.txt` pequeno, sem informações pessoais.
2. Envie o arquivo pelo Anifiles.
3. Copie o link gerado.

**Esperado:** upload concluído e link disponível.

### Teste 3 — Download

1. Abra o link em uma nova aba.
2. Faça o download.
3. Compare o arquivo baixado com o original.

**Esperado:** conteúdo preservado.

### Teste 4 — Testes pelo terminal do servidor (administrador)

Acesse o terminal Ubuntu e execute:

```bash
cd ~/015-iac
sudo docker compose ps
curl -I http://localhost:8080
```

**Esperado:** os serviços `app`, `worker` e `redis` estão em execução, e a requisição HTTP retorna `200 OK`.

Para investigar falhas:

```bash
sudo docker compose logs --tail=100
```

### Teste 5 — Persistência após reiniciar o Ubuntu (administrador)

1. Faça upload de um arquivo e guarde o link.
2. No servidor, execute `sudo reboot`.
3. Após a reinicialização, conecte-se novamente e rode:

```bash
cd ~/015-iac
sudo docker compose ps
curl -I http://localhost:8080
sudo docker compose exec -T redis redis-cli DBSIZE
```

4. Abra novamente o link de download, desde que não tenha expirado.

**Esperado:** contêineres reiniciados automaticamente, site funcionando e arquivo anterior disponível. No teste realizado, o Redis continuou funcionando; a contagem de chaves passou de aproximadamente 17 para 19, o que por si só não representa erro.

---

## ⚙️ 5. Implantação em Ubuntu

Este procedimento permite que uma equipe técnica instale o serviço em um novo Ubuntu. Os usuários comuns **não precisam executar estes comandos**.

### 5.1. Preparar o servidor

Crie ou utilize uma máquina Ubuntu LTS com acesso à internet. No caso da AWS, utilizamos uma EC2 `t3.micro`.

Conecte-se ao Ubuntu e confira:

```bash
whoami
cat /etc/os-release | grep PRETTY_NAME
uname -m
df -h /
```

### 5.2. Instalar Docker e Docker Compose

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker --version
sudo docker compose version
```

### 5.3. Preparar os arquivos

Crie o diretório:

```bash
mkdir -p ~/015-iac
cd ~/015-iac
```

Coloque nele o `docker-compose.yml` do repositório individual do projeto. O arquivo de implantação utilizado nos testes foi:

```yaml
services:
  app:
    image: fudaoyuanicu/015-app:latest
    container_name: 015-app
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./uploads:/uploads
      - ./config.yaml:/app/config.yaml
    depends_on:
      - redis

  worker:
    image: fudaoyuanicu/015-worker:latest
    container_name: worker
    restart: unless-stopped
    volumes:
      - ./uploads:/uploads
      - ./config.yaml:/config.yaml
    depends_on:
      - app
      - redis

  redis:
    image: redis:7
    container_name: redis
    restart: unless-stopped
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

**O que significam as portas?** Em `8080:80`, `8080` é a porta utilizada na máquina Ubuntu e `80` é a porta da aplicação dentro do contêiner. O Redis usa a porta interna `6379`, mas **não deve ser exposto à internet**.

### 5.4. Criar o arquivo de configuração

```bash
curl -fsSL \
  https://raw.githubusercontent.com/keven1024/015/main/config.example.yaml \
  -o config.example.yaml

cp config.example.yaml config.yaml
mkdir -p uploads
```

O arquivo de exemplo possui três valores que **precisam ser substituídos** por segredos próprios:

| Chave | Para que serve |
| :--- | :--- |
| `download_secret` (`your-secret-token`) | Assinatura dos tokens utilizados no processo de download. |
| `password_salt` (`your-passwall-salt`) | Valor adicional de segurança utilizado no tratamento de senhas. |
| `session_salt` (`your-session-salt`) | Assinatura dos cookies de sessão. |

Na validação realizada, usamos **Python**, não `openssl`, para gerar três segredos independentes:

```bash
python3 - <<'PY'
from pathlib import Path
import secrets

arquivo = Path("config.yaml")
conteudo = arquivo.read_text()
for antigo in (
    "your-secret-token",
    "your-passwall-salt",
    "your-session-salt",
):
    conteudo = conteudo.replace(antigo, secrets.token_urlsafe(48))

conteudo = conteudo.replace("http://localhost:5000", "http://localhost:8080")
arquivo.write_text(conteudo)
PY

chmod 600 config.yaml
```

Cada valor precisa ser **aleatório e diferente**. Não publique `config.yaml` no GitHub.

### 5.5. Entender `localhost` e IP público

- `localhost` ou `127.0.0.1`: é **a máquina onde o comando está sendo executado**.
- IP privado da EC2, por exemplo `172.31.x.x`: funciona dentro da rede privada da AWS.
- IP público da EC2: permite acessar o servidor pela internet, conforme as regras de segurança.

No terminal da EC2, `curl http://localhost:8080` testa o serviço na própria EC2. No navegador do seu computador, `localhost` significaria **seu computador**, não a EC2. Por isso, o usuário acessa `http://IP_PUBLICO:8080`.

O campo `site.url` em `config.yaml` deve refletir o endereço pelo qual os usuários realmente acessam o serviço quando for necessário gerar links públicos. No primeiro teste, utilizamos `http://localhost:8080`; em uma implantação pública, atualize esse valor para o IP público ou domínio correto e recrie os serviços. Um IP atribuído automaticamente à EC2 normalmente **muda quando ela é parada e iniciada novamente (`Stop/Start`)**, mas costuma permanecer após `Reboot`.

### 5.6. Subir os contêineres

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
curl -I http://localhost:8080
```

A resposta HTTP esperada no teste local é `200 OK`.

### 5.7. Liberar o acesso externo na AWS

No console da EC2, abra o **Security Group → Regras de entrada** e permita TCP `8080` para **Meu IP** durante a demonstração. Não é necessário liberar a porta `6379` do Redis.

No navegador, acesse:

```text
http://IP_PUBLICO_DA_EC2:8080
```

Em seguida, realize os testes de upload e download descritos na seção anterior.

### 5.8. Reiniciar, parar e diagnosticar

| Ação | Comando |
| :--- | :--- |
| Ver os serviços | `sudo docker compose ps` |
| Reiniciar serviços | `sudo docker compose restart` |
| Parar e remover contêineres | `sudo docker compose down` |
| Iniciar novamente | `sudo docker compose up -d` |
| Ver logs | `sudo docker compose logs --tail=100` |
| Conferir o disco | `df -h /` |
| Conferir o Redis | `sudo docker compose exec -T redis redis-cli DBSIZE` |

Os uploads permanecem em `./uploads` e os dados do Redis ficam no volume nomeado `redis_data`. **Não utilize `docker compose down -v` sem conhecer as consequências**, pois essa opção apaga os volumes do Compose.

Para uma instalação permanente, considere HTTPS, backups externos, monitoramento e maior capacidade de armazenamento. Esta implantação acadêmica foi validada em HTTP para testes controlados.

**Documentação adicional:** o projeto individual contém o manual detalhado `iac/COMO-SUBIR-O-SOFTWARE.md`, com explicações mais extensas sobre Docker, IP, segredos, volumes e persistência. Esse arquivo deve ser publicado junto ao projeto para que possa ser consultado.

---

## 🎬 6. Vídeo de demonstração
  
**Link:** [https://youtu.be/tp2Y3asRxY8](https://youtu.be/tp2Y3asRxY8)

---

## 📎 Referências

- [Projeto open source 015](https://github.com/keven1024/015) — software utilizado pelo Anifiles.
- Projeto acadêmico de Redes de Computadores 2026.2 — OTIO/UFS.
- BOM do projeto, preparada com base na exportação do Omada Design Hub e nas referências de compras públicas pesquisadas.

⬆ [Voltar ao Catálogo Principal](./Home)