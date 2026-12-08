# Anifiles — Compartilhamento temporário de arquivos

**Cliente do projeto:** Observatório de Tecnologia, Inovação e Organizações (OTIO/UFS)  
**Responsável técnico:** Vinícius de Jesus Carmo  
**Software utilizado:** [015 — projeto de código aberto](https://github.com/keven1024/015)  
**Ambiente de demonstração:** Ubuntu LTS na AWS EC2 com Docker Compose  
**Investimento estimado em equipamentos e materiais:** R$ 57.768,04 — Médio

[Apresentação](#apresentação-da-solução) · [Requisitos](#requisitos) · [Primeiros passos](#manual-do-usuário) · [Testes](#testes-e-validação) · [Manual de implantação](#manual-de-implantação-em-ubuntu) · [Vídeo](#vídeo-de-demonstração)

## Apresentação da solução

O Anifiles é uma solução de compartilhamento temporário de arquivos e textos por meio de links acessíveis pelo navegador. Foi adotado no projeto acadêmico de Redes de Computadores 2026.2 para o cenário atribuído ao OTIO. Anifiles é o nome do serviço proposto; o software original, as imagens Docker e os identificadores técnicos continuam utilizando o nome `015`.

### Funcionalidades

- Envio e download de arquivos pelo navegador.
- Compartilhamento de textos por links.
- Configuração de expiração, senha e limite de downloads, conforme as opções do software.
- Hospedagem em infraestrutura administrada pela organização.

### Arquitetura do serviço

```text
Navegador do usuário
        │ HTTP / TCP 8080
        ▼
Servidor Ubuntu (AWS EC2 na demonstração)
        │ Docker Compose
        ├── app: interface web (porta interna 80)
        ├── worker: processamento de tarefas
        ├── redis: metadados e dados de apoio
        └── uploads/: arquivos enviados
```

A implantação definitiva prevista no projeto utiliza um servidor local. A demonstração em AWS foi realizada separadamente da simulação da rede no Cisco Packet Tracer.

### Investimento estimado

| Composição | Valor |
|---|---:|
| Equipamentos e materiais | R$ 57.768,04 |
| Instalação, certificação e configuração | R$ 11.500,00 |
| Total estimado do projeto de rede | R$ 69.268,04 |

A classificação Médio refere-se à faixa de investimento em equipamentos e materiais do catálogo. Os valores são estimativos e dizem respeito à infraestrutura de rede, não ao custo isolado do Anifiles. Algumas referências de preços e atas/PNCP ainda exigem conferência.

## Requisitos

**Usuário:** navegador, conexão com a rede que disponibiliza o serviço e espaço para armazenar os downloads. Não é necessário instalar software adicional para acessar a aplicação.

**Servidor:** a tabela apresenta o ambiente validado para a demonstração, não requisitos mínimos oficiais para produção.

| Recurso | Ambiente de teste |
|---|---|
| Instância | AWS EC2 `t3.micro` |
| Sistema | Ubuntu 26.04.1 LTS |
| Arquitetura | x86_64 |
| CPU e memória | 2 vCPUs e 1 GiB RAM |
| Docker | Engine 29.1.3 e Compose 2.40.3 |
| Porta de acesso | TCP 8080 |
| Armazenamento | Espaço para imagens Docker, uploads e dados do Redis |

A capacidade adequada para produção depende do tamanho dos arquivos, quantidade de usuários simultâneos e disponibilidade requerida.

## Manual do usuário

### Acessar e enviar arquivos

1. Abra o endereço informado pelo administrador (`http://IP_PUBLICO_DA_EC2:8080` na demonstração).
2. Selecione a opção de envio de arquivos e escolha o arquivo desejado.
3. Configure as opções de expiração, senha ou limite de downloads, quando disponíveis.
4. Envie o arquivo e copie o link gerado.

### Compartilhar e baixar arquivos

1. Envie o link ao destinatário.
2. O destinatário abre o link pelo navegador e informa a senha, se exigida.
3. Faça o download antes que o link expire ou atinja o limite de downloads.

### Compartilhar textos

Selecione a opção de compartilhamento de texto, digite ou cole o conteúdo, configure as opções disponíveis e compartilhe o link gerado.

**Atenção:** o serviço não substitui um backup permanente. O ambiente demonstrativo usa HTTP sem criptografia; não envie dados confidenciais.

## Testes e validação

Com o serviço já implantado:

1. Acesse a página inicial pelo navegador.
2. Crie um arquivo `teste-otio.txt` contendo `Teste de compartilhamento OTIO`.
3. Envie o arquivo, copie o link, abra-o em uma janela privativa e baixe o arquivo.
4. Confira se o conteúdo baixado corresponde ao original.

No terminal do servidor, a partir da pasta de implantação:

```bash
sudo docker compose ps
curl -I http://localhost:8080
sudo docker compose logs --tail=100
```

Espera-se que `app`, `worker` e `redis` estejam em execução e que o HTTP retorne `200 OK`.

### Resultados registrados em 02/12/2026

| Teste | Resultado observado |
|---|---|
| Três contêineres em execução | Aprovado |
| Acesso HTTP local | 200 OK |
| Acesso externo pelo navegador | Aprovado |
| Upload e download por link | Aprovado |
| Reinicialização e retorno do serviço | Aprovado |
| Persistência dos arquivos e links válidos | Aprovado |

A validação demonstra o funcionamento básico do serviço, sem comprovar sua capacidade de produção. O procedimento de persistência encontra-se no tópico 27 do manual abaixo.

## Manual de implantação em Ubuntu

O manual completo está incorporado nesta página, permitindo consultar todas as etapas sem sair da Wiki. Os comandos devem ser executados por um administrador no servidor Ubuntu.

<details>
<summary>Índice dos 37 tópicos do manual de implantação</summary>

- [1. O que será instalado?](#1-o-que-será-instalado)
- [2. Entendendo os endereços de rede antes de começar](#2-entendendo-os-endereços-de-rede-antes-de-começar)
- [3. Criando e acessando a EC2](#3-criando-e-acessando-a-ec2)
- [4. Instalando Docker e Docker Compose](#4-instalando-docker-e-docker-compose)
- [5. Criando a pasta do projeto](#5-criando-a-pasta-do-projeto)
- [6. Criando o `docker-compose.yml`](#6-criando-o-docker-composeyml)
- [7. O que significa `8080:80`?](#7-o-que-significa-808080)
- [8. Por que Redis não possui uma porta publicada?](#8-por-que-redis-não-possui-uma-porta-publicada)
- [9. Validando o Docker Compose](#9-validando-o-docker-compose)
- [10. Obtendo o arquivo de configuração do 015](#10-obtendo-o-arquivo-de-configuração-do-015)
- [11. Entendendo os três segredos do `config.yaml`](#11-entendendo-os-três-segredos-do-configyaml)
- [12. Como nós geramos os segredos](#12-como-nós-geramos-os-segredos)
- [13. Protegendo o `config.yaml`](#13-protegendo-o-configyaml)
- [14. Nunca envie `config.yaml` para o GitHub](#14-nunca-envie-configyaml-para-o-github)
- [15. Entendendo `site.url`](#15-entendendo-siteurl)
- [16. Criando a pasta de uploads](#16-criando-a-pasta-de-uploads)
- [17. Persistência do Redis](#17-persistência-do-redis)
- [18. Baixando as imagens Docker](#18-baixando-as-imagens-docker)
- [19. Iniciando o 015](#19-iniciando-o-015)
- [20. O que significa `restart: unless-stopped`?](#20-o-que-significa-restart-unless-stopped)
- [21. Testando localmente na própria EC2](#21-testando-localmente-na-própria-ec2)
- [22. Liberando a porta 8080 na AWS](#22-liberando-a-porta-8080-na-aws)
- [23. Por que o Security Group é necessário?](#23-por-que-o-security-group-é-necessário)
- [24. Acessando pelo navegador](#24-acessando-pelo-navegador)
- [25. Teste funcional](#25-teste-funcional)
- [26. Testando o Redis](#26-testando-o-redis)
- [27. Testando persistência após reinicialização](#27-testando-persistência-após-reinicialização)
- [28. Reiniciar não é o mesmo que parar a EC2](#28-reiniciar-não-é-o-mesmo-que-parar-a-ec2)
- [29. Parando apenas o software](#29-parando-apenas-o-software)
- [30. Iniciando novamente o software](#30-iniciando-novamente-o-software)
- [31. Visualizando logs](#31-visualizando-logs)
- [32. Comandos úteis de diagnóstico](#32-comandos-úteis-de-diagnóstico)
- [33. Backup dos uploads](#33-backup-dos-uploads)
- [34. Backup do Redis](#34-backup-do-redis)
- [35. Cuidados importantes](#35-cuidados-importantes)
- [36. Fluxo completo resumido](#36-fluxo-completo-resumido)
- [37. Sequência prática de comandos](#37-sequência-prática-de-comandos)

</details>

Este manual explica, passo a passo, como disponibilizar o **Anifiles (software 015)** em uma máquina Ubuntu usando **Docker Compose**.

Por se tratar de uma explicação minuciosa, para quem estiver interessado em apenas o passo a passo, pule para o tópico [37. Sequência prática de comandos](#37-sequência-prática-de-comandos) e vá voltando nos tópicos caso tenha dúvidas.

O objetivo é que uma pessoa com pouca experiência em Linux, Docker ou AWS consiga entender não apenas **quais comandos executar**, mas também **o que cada etapa significa** e **por que ela é necessária**.

> **Contexto deste projeto:** o procedimento abaixo foi validado em uma instância **AWS EC2 t3.micro**, utilizando **Ubuntu LTS**, Docker e Docker Compose. O mesmo processo pode ser adaptado para outro servidor Ubuntu que tenha acesso à internet.

---

### 1. O que será instalado?

O 015 é executado com três contêineres Docker:

| Serviço | Função |
|---|---|
| `app` | Aplicação web que o usuário acessa pelo navegador |
| `worker` | Executa tarefas em segundo plano |
| `redis` | Armazena informações temporárias utilizadas pela aplicação |

Os três serviços são iniciados juntos por meio do arquivo `docker-compose.yml`.

A estrutura utilizada no projeto é:

```text
015-iac/
├── docker-compose.yml
├── config.example.yaml
├── config.yaml
└── uploads/
```

O arquivo `config.yaml` contém configurações privadas da instalação e **não deve ser enviado para um repositório público**.

---

### 2. Entendendo os endereços de rede antes de começar


#### 2.1 IP privado da EC2

Uma EC2 normalmente recebe um endereço semelhante a:

```text
172.31.29.225
```

Esse é um **IP privado**.

Ele é usado para comunicação dentro da rede privada da AWS, chamada VPC.

Computadores comuns na internet não conseguem acessar diretamente esse endereço.

Por isso, este endereço:

```text
http://172.31.29.225:8080
```

normalmente só funcionará para dispositivos que estejam dentro da mesma rede privada da AWS.

---

#### 2.2 IP público da EC2

Para acessar o servidor pelo navegador a partir da sua casa, universidade ou outro local na internet, utilizamos o **IPv4 público** da EC2.

Exemplo:

```text
54.123.45.67
```

Então o acesso ao 015 seria:

```text
http://54.123.45.67:8080
```

O número acima é apenas um exemplo.

O endereço correto deve ser obtido no console da AWS em:

```text
EC2 → Instâncias → sua instância → IPv4 público
```

---

#### 2.3 O IP público muda?

Depende da ação executada na EC2. Considere isso quando for subir pois o config.yaml usa o IP da instância para gerar link de download.

##### Reiniciar a máquina

Se executar:

```bash
sudo reboot
```

ou utilizar a opção **Reboot** da AWS, normalmente o IP público permanece o mesmo.

##### Parar e iniciar a instância

Se utilizar:

```text
Stop → Start
```

o endereço IPv4 público automático normalmente é substituído por outro.

Consequentemente, o DNS público automático da EC2 também pode mudar, pois ele está relacionado ao endereço público atribuído à instância.


---

### 3. Criando e acessando a EC2

No projeto foi utilizada uma instância:

```text
Tipo: t3.micro
Sistema: Ubuntu LTS
Arquitetura: x86_64
```

Depois de criar a instância, conecte-se utilizando **EC2 Instance Connect** ou SSH.

No nosso teste, utilizamos o terminal disponibilizado pela própria AWS.

Para verificar o ambiente, execute:

```bash
whoami
cat /etc/os-release | grep PRETTY_NAME
uname -m
df -h /
```

Esses comandos mostram:

- usuário atual;
- versão do Ubuntu;
- arquitetura do processador;
- espaço disponível em disco.

Exemplo:

```text
ubuntu
PRETTY_NAME="Ubuntu 26.04.1 LTS"
x86_64
```

---

### 4. Instalando Docker e Docker Compose

Primeiro atualize a lista de pacotes:

```bash
sudo apt update
```

Depois instale Docker e Docker Compose:

```bash
sudo apt install -y docker.io docker-compose-v2 curl python3
```

Ative o serviço Docker:

```bash
sudo systemctl enable --now docker
```

Verifique:

```bash
sudo docker --version
sudo docker compose version
sudo systemctl is-active docker
```

Se o último comando mostrar:

```text
active
```

o Docker está funcionando.

---

### 5. Criando a pasta do projeto

Crie uma pasta para a instalação:

```bash
mkdir -p ~/015-iac
cd ~/015-iac
```

Para conferir:

```bash
pwd
```

O resultado deve ser semelhante a:

```text
/home/ubuntu/015-iac
```

---

### 6. Criando o `docker-compose.yml`

Você pode baixar os arquivos de outra maneira que você queira. Aqui vou ensinar da maneira menos complicada.

Crie o arquivo:

```bash
nano docker-compose.yml
```

Ou utilize outro editor de texto.

Cole o conteúdo do arquivo `iac/docker-compose.yml` do repositório individual do projeto. A configuração registrada na Wiki do projeto é reproduzida abaixo para facilitar a implantação:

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

Salve o arquivo. No `nano`, utilize `Ctrl+O`, `Enter` e `Ctrl+X`.


---

### 7. O que significa `8080:80`?

Esta linha é importante:

```yaml
ports:
  - "8080:80"
```

O formato é:

```text
PORTA_DO_SERVIDOR:PORTA_DO_CONTAINER
```

Nesse projeto:

```text
8080:80
```

significa:

- a aplicação escuta na porta **80 dentro do contêiner**;
- a EC2 disponibiliza essa aplicação pela porta **8080**.

Assim:

```text
http://IP_PUBLICO:8080
```

chega na porta 8080 da EC2.

O Docker encaminha essa conexão para a porta 80 do contêiner `015-app`.

Esse mecanismo é chamado de **mapeamento de portas**.

---

### 8. Por que Redis não possui uma porta publicada?

O serviço Redis utiliza internamente a porta:

```text
6379
```

Porém, no `docker-compose.yml` não existe:

```yaml
ports:
  - "6379:6379"
```

Isso é proposital.

O Redis precisa conversar com `app` e `worker`, mas **não precisa ser acessado diretamente pela internet**.

Os contêineres que fazem parte do mesmo Docker Compose conseguem se comunicar utilizando o nome do serviço.

Por isso a aplicação utiliza:

```text
redis://redis:6379/0
```

O primeiro `redis` é o nome do serviço definido no Compose.

Manter a porta 6379 sem exposição pública reduz a superfície de ataque da instalação.

---

### 9. Validando o Docker Compose

Antes de iniciar qualquer contêiner, valide o arquivo. Caso a validação dependa da presença dos arquivos montados, conclua os tópicos 10 a 17 e repita o comando:

```bash
sudo docker compose config --quiet
```

Depois:

```bash
echo "Resultado: $?"
```

Se aparecer:

```text
Resultado: 0
```

a estrutura do Compose foi interpretada corretamente.

Isso não garante que a aplicação funcionará, mas evita diversos erros de sintaxe.

---

### 10. Obtendo o arquivo de configuração do 015

O projeto oficial fornece um exemplo de configuração chamado:

```text
config.example.yaml
```

Ele pode ser obtido com:

```bash
curl -fsSL \
  https://raw.githubusercontent.com/keven1024/015/main/config.example.yaml \
  -o config.example.yaml
```
Ou obtendo através desse mesmo repositório em que você está.

Crie a configuração real a partir dele:

```bash
cp config.example.yaml config.yaml
```

A diferença é importante:

```text
config.example.yaml → modelo que pode ficar no GitHub
config.yaml         → configuração real desta instalação
```

---

### 11. Entendendo os três segredos do `config.yaml`

No arquivo original existem valores de exemplo:

```yaml
download_secret: your-secret-token
password_salt: your-passwall-salt
session_salt: your-session-salt
```

Esses textos **não são senhas prontas**.

Eles são apenas marcadores indicando que cada instalação deve criar seus próprios valores aleatórios.

Nunca deixe os valores:

```text
your-secret-token
your-passwall-salt
your-session-salt
```

em uma instalação real.

---

#### 11.1 `download_secret`

No arquivo:

```yaml
download_secret: ...
```

Esse segredo é utilizado pelo 015 na geração dos tokens relacionados aos downloads.

De acordo com o arquivo de configuração do próprio projeto, quando o sistema trabalha com a quantidade permitida de downloads ele gera um token JWT de download utilizando esse segredo.

Em termos simples:

> o `download_secret` ajuda o sistema a criar tokens que ele próprio consegue reconhecer como válidos.

Se alguém souber esse segredo, a segurança desses tokens pode ser comprometida.

---

#### 11.2 `password_salt`

No arquivo:

```yaml
password_salt: ...
```

Esse valor é utilizado como **salt** no tratamento de senhas.

Um salt é um valor adicional utilizado junto à senha antes do processamento criptográfico.

Em termos simples, ele dificulta que duas senhas iguais gerem exatamente a mesma representação interna e dificulta determinados ataques baseados em tabelas de hashes previamente calculadas.

No arquivo de exemplo, o marcador é:

```text
your-passwall-salt
```

Apesar do nome `passwall` presente no placeholder original, a propriedade realmente utilizada é:

```yaml
password_salt
```

---

#### 11.3 `session_salt`

No arquivo:

```yaml
session_salt: ...
```

Esse segredo é utilizado na assinatura do cookie de sessão.

Cookies de sessão permitem que o servidor reconheça uma sessão de usuário entre diferentes requisições.

O segredo ajuda a impedir que alguém modifique o conteúdo da sessão e faça o sistema aceitar essa alteração como legítima.

---

### 12. Como nós geramos os segredos

Na implantação deste projeto utilizamos Python e o módulo `secrets`, que é apropriado para geração de valores aleatórios utilizados em segurança.

Executamos um script equivalente a:

```bash
python3 - <<'PY'
from pathlib import Path
import secrets

arquivo = Path("config.yaml")
conteudo = arquivo.read_text()

substituicoes = {
    "your-secret-token": secrets.token_urlsafe(48),
    "your-passwall-salt": secrets.token_urlsafe(48),
    "your-session-salt": secrets.token_urlsafe(48),
}

for antigo, novo in substituicoes.items():
    conteudo = conteudo.replace(antigo, novo)

conteudo = conteudo.replace(
    "http://localhost:5000",
    "http://localhost:8080"
)

arquivo.write_text(conteudo)
PY
```

O comando:

```python
secrets.token_urlsafe(48)
```

gera um valor aleatório criptograficamente seguro.

São gerados **três valores diferentes**, um para cada segredo.

Não utilize o mesmo segredo nos três campos.

---

### 13. Protegendo o `config.yaml`

Depois de criar os segredos:

```bash
chmod 600 config.yaml
```

A permissão `600` significa, de forma simplificada:

- proprietário pode ler;
- proprietário pode escrever;
- outros usuários não recebem essas permissões.

Confira:

```bash
ls -l config.yaml
```

Deve aparecer algo semelhante a:

```text
-rw------- 1 ubuntu ubuntu ... config.yaml
```

---

### 14. Nunca envie `config.yaml` para o GitHub

O arquivo contém os segredos reais da instalação.

Por isso, o `.gitignore` deve conter:

```gitignore
config.yaml
uploads/
```

Assim, o Git não adicionará acidentalmente o arquivo privado nem os uploads dos usuários.

O repositório deve conter:

```text
config.example.yaml
```

e não:

```text
config.yaml
```

Cada servidor cria seu próprio `config.yaml`.

---

### 15. Entendendo `site.url`

No arquivo existe:

```yaml
site:
    url: ...
```

O arquivo original apresenta:

```text
http://localhost:5000
```

Na nossa instalação a aplicação foi disponibilizada pela porta 8080.

Durante a preparação inicial utilizamos:

```text
http://localhost:8080
```

Porém é importante entender o contexto.

`localhost` significa a própria EC2.

Como a aplicação depende desse campo para construir URLs públicas (que são os links de download), o ideal é utilizar o endereço pelo qual os usuários realmente acessam o serviço.

Por exemplo:

```yaml
site:
    url: http://54.123.45.67:8080
```

ou, caso exista um domínio:

```yaml
site:
    url: https://arquivos.exemplo.com
```

O valor deve representar o endereço externo real da instalação.

Se o IP público da EC2 mudar após um `Stop` e `Start`, esse endereço também precisa ser atualizado. Após editar a configuração de uma instalação em execução, reinicie os serviços com `sudo docker compose restart app worker` e valide os links novamente.

---

### 16. Criando a pasta de uploads

Execute:

```bash
mkdir -p uploads
```

O Compose contém:

```yaml
- ./uploads:/uploads
```

Isso significa:

```text
pasta ./uploads da EC2
          ↓
pasta /uploads dentro do contêiner
```

Portanto, quando a aplicação salva um arquivo em `/uploads`, ele fica armazenado na pasta:

```text
~/015-iac/uploads
```

da própria EC2.

Isso é importante porque o arquivo não desaparece simplesmente quando o contêiner é recriado.

---

### 17. Persistência do Redis

O Compose também possui:

```yaml
volumes:
  - redis_data:/data
```

e:

```yaml
volumes:
  redis_data:
```

Esse é um **volume nomeado do Docker**.

Ele mantém os dados do Redis fora da camada descartável do contêiner.

Assim, recriar o contêiner Redis não significa necessariamente apagar os dados armazenados no volume.

Para listar os volumes:

```bash
sudo docker volume ls
```

O nome real costuma incluir o nome do projeto Compose, por exemplo:

```text
015-iac_redis_data
```

---

### 18. Baixando as imagens Docker

Execute:

```bash
sudo docker compose pull
```

O Docker baixará:

```text
fudaoyuanicu/015-app:latest
fudaoyuanicu/015-worker:latest
redis:7
```

Para verificar:

```bash
sudo docker images
```

Também é importante acompanhar o disco:

```bash
df -h /
```

Na nossa `t3.micro`, o disco era relativamente pequeno. Depois das imagens Docker ainda havia espaço suficiente para o teste, mas uma instalação com muitos uploads deve ter armazenamento dimensionado adequadamente.

---

### 19. Iniciando o 015

Execute:

```bash
sudo docker compose up -d
```

O parâmetro:

```text
-d
```

significa **detached mode**.

Os contêineres continuam executando em segundo plano e o terminal fica disponível.

Confira:

```bash
sudo docker compose ps
```

O resultado deve mostrar:

```text
015-app
worker
redis
```

com status de execução.

---

### 20. O que significa `restart: unless-stopped`?

Nos três serviços utilizamos:

```yaml
restart: unless-stopped
```

Isso instrui o Docker a reiniciar os contêineres automaticamente quando necessário, inclusive depois de uma reinicialização da máquina, desde que eles não tenham sido explicitamente parados pelo administrador.

Foi por isso que, após executarmos:

```bash
sudo reboot
```

os contêineres voltaram a funcionar automaticamente.

---

### 21. Testando localmente na própria EC2

Primeiro teste a aplicação sem envolver firewall ou internet:

```bash
curl -I http://localhost:8080
```

No nosso teste obtivemos:

```text
HTTP/1.1 200 OK
```

Isso comprova que:

1. o contêiner está executando;
2. a porta 8080 está funcionando na EC2;
3. a aplicação está respondendo.

Se o teste local funcionar e o navegador externo não funcionar, o problema provavelmente está fora da aplicação, por exemplo:

- regra do Security Group;
- firewall;
- IP incorreto;
- porta incorreta.

---

### 22. Liberando a porta 8080 na AWS

Por padrão, criar um serviço na EC2 não significa que a internet poderá acessá-lo.

É necessário permitir a porta no **Security Group**.

No console:

```text
EC2
→ Instâncias
→ selecionar a instância
→ Segurança
→ Grupo de segurança
→ Regras de entrada
```

Adicione uma regra semelhante a:

```text
Tipo: TCP personalizado
Porta: 8080
Origem: Meu IP
```

Para testes, usar **Meu IP** é mais seguro que liberar para qualquer endereço.

Liberar para toda a internet seria algo como:

```text
0.0.0.0/0
```

Isso deve ser feito apenas quando houver necessidade e entendimento do impacto.

---

### 23. Por que o Security Group é necessário?

O Docker pode estar funcionando perfeitamente e ainda assim o navegador não conseguir acessar o site.

Existem duas etapas diferentes:

```text
Internet
   ↓
Security Group da AWS
   ↓
porta 8080 da EC2
   ↓
Docker
   ↓
porta 80 do contêiner
   ↓
015
```

Se o Security Group bloquear a porta 8080, a requisição nunca chega ao Docker.

---

### 24. Acessando pelo navegador

Depois de liberar a porta, copie o IPv4 público da EC2.

Acesse:

```text
http://IP_PUBLICO:8080
```

Exemplo fictício:

```text
http://54.123.45.67:8080
```

Se a página do 015 abrir, o acesso externo está funcionando.

---

### 25. Teste funcional

Para confirmar que a instalação não está apenas mostrando a página inicial:

1. abra o 015;
2. envie um arquivo pequeno;
3. gere o link de compartilhamento;
4. abra o link;
5. baixe o arquivo;
6. confirme que o conteúdo baixado está correto.

Foi esse teste que utilizamos na validação da implantação.

---

### 26. Testando o Redis

Para verificar quantas chaves existem:

```bash
sudo docker compose exec -T redis redis-cli DBSIZE
```

Para solicitar que o Redis grave os dados:

```bash
sudo docker compose exec -T redis redis-cli SAVE
```

Resultado esperado:

```text
OK
```

A quantidade de chaves pode aumentar durante o uso.

Por exemplo, em nosso teste a quantidade passou aproximadamente de 17 para 19.

Isso, sozinho, não representa erro.

Novas sessões ou operações do sistema podem criar novas chaves.

O ponto mais importante no teste de persistência é confirmar se os recursos anteriores continuam funcionando.

---

### 27. Testando persistência após reinicialização

Depois de fazer um upload e guardar o link, execute:

```bash
sudo reboot
```

A sessão do terminal será encerrada.

Aguarde a EC2 voltar e conecte-se novamente. Execute este teste somente em uma instância de testes ou com autorização para interromper o serviço.

Depois:

```bash
cd ~/015-iac
sudo docker compose ps
curl -I http://localhost:8080
sudo docker compose exec -T redis redis-cli DBSIZE
```

Também teste novamente no navegador:

```text
http://IP_PUBLICO:8080
```

e tente abrir o link do arquivo enviado antes da reinicialização.

No teste realizado neste projeto:

- os três contêineres voltaram;
- o site voltou a responder;
- o upload continuou disponível;
- o link de download continuou funcionando;
- os dados do Redis permaneceram disponíveis.

---

### 28. Reiniciar não é o mesmo que parar a EC2

É importante diferenciar:

#### Reiniciar

```bash
sudo reboot
```

O sistema operacional reinicia.

A instância continua sendo a mesma e normalmente mantém o IP público.

#### Stop / Start

Ao utilizar:

```text
Stop
```

e posteriormente:

```text
Start
```

a AWS pode atribuir um novo IPv4 público.

Nesse caso, o endereço:

```text
http://IP_ANTIGO:8080
```

deixará de funcionar.

Será necessário verificar o novo IPv4 público.

Se `site.url` estiver configurado com o IP antigo, ele também deverá ser alterado.

---

### 29. Parando apenas o software

Se quiser parar o 015 sem desligar a EC2:

```bash
cd ~/015-iac
sudo docker compose down
```

Isso remove os contêineres e a rede do Compose.

Os dados persistentes não são apagados porque:

- uploads permanecem em `./uploads`;
- Redis permanece no volume `redis_data`.

**Não utilize:**

```bash
sudo docker compose down -v
```

sem saber o que está fazendo.

A opção `-v` remove também os volumes do Compose e pode apagar os dados persistentes do Redis.

---

### 30. Iniciando novamente o software

Depois de `docker compose down`:

```bash
cd ~/015-iac
sudo docker compose up -d
```

Confira:

```bash
sudo docker compose ps
```

---

### 31. Visualizando logs

Se alguma coisa não funcionar:

```bash
sudo docker compose logs
```

Para acompanhar em tempo real:

```bash
sudo docker compose logs -f
```

Para apenas a aplicação:

```bash
sudo docker compose logs app
```

Para o worker:

```bash
sudo docker compose logs worker
```

Para o Redis:

```bash
sudo docker compose logs redis
```

Para sair do modo `-f`, pressione:

```text
Ctrl + C
```

Isso encerra apenas a visualização dos logs, não os contêineres.

---

### 32. Comandos úteis de diagnóstico

#### Ver os contêineres

```bash
sudo docker compose ps
```

#### Ver todas as imagens

```bash
sudo docker images
```

#### Ver espaço em disco

```bash
df -h /
```

#### Ver uso de espaço pelo Docker

```bash
sudo docker system df
```

#### Testar a aplicação localmente

```bash
curl -I http://localhost:8080
```

#### Ver volumes

```bash
sudo docker volume ls
```

#### Ver logs recentes

```bash
sudo docker compose logs --tail=100
```

---

### 33. Backup dos uploads

Como os arquivos estão em:

```text
~/015-iac/uploads
```

uma cópia simples pode ser criada com:

```bash
tar -czf uploads-backup.tar.gz uploads/
```

Isso gera:

```text
uploads-backup.tar.gz
```

Não é recomendável guardar o único backup no mesmo disco da EC2 em uma implantação real.

---

### 34. Backup do Redis

Primeiro force a gravação:

```bash
sudo docker compose exec -T redis redis-cli SAVE
```

Descubra o volume:

```bash
sudo docker volume ls
```

O comando SAVE grava um snapshot, mas não cria uma cópia externa por si só. O Redis grava seu arquivo de persistência dentro do volume montado em:

```text
/data
```

Em uma implantação real, o backup deve incluir tanto:

- arquivos de `uploads`;
- dados persistentes do Redis.

Manter apenas um dos dois pode resultar em inconsistência entre metadados e arquivos.

---

### 35. Cuidados importantes

#### Não publique segredos

Nunca coloque no GitHub:

```text
config.yaml
```

com os valores reais de:

```text
download_secret
password_salt
session_salt
```

---

#### Não exponha Redis

Não adicione a porta `6379` ao Security Group apenas para facilitar testes.

A aplicação já consegue acessar o Redis pela rede interna do Docker.

---

#### Não faça uploads grandes no servidor de teste

Em nosso ambiente de teste a EC2 tinha poucos gigabytes disponíveis.

Confira regularmente:

```bash
df -h /
```

---

#### HTTP não é HTTPS

O acesso utilizado no projeto foi:

```text
http://IP_PUBLICO:8080
```

Isso é adequado para demonstração acadêmica e testes controlados, mas não oferece criptografia HTTPS.

Para uma implantação real exposta à internet, seria recomendável configurar:

- domínio;
- HTTPS;
- certificado TLS;
- proxy reverso;
- políticas adicionais de segurança.

Esses itens não foram necessários para validar este projeto acadêmico.

---

### 36. Fluxo completo resumido

Para uma nova máquina Ubuntu, o fluxo é:

```text
1. Criar/acessar servidor Ubuntu
        ↓
2. Instalar Docker e Docker Compose
        ↓
3. Criar a pasta 015-iac
        ↓
4. Criar docker-compose.yml
        ↓
5. Baixar config.example.yaml
        ↓
6. Criar config.yaml
        ↓
7. Gerar três segredos independentes
        ↓
8. Criar pasta uploads
        ↓
9. Validar Docker Compose
        ↓
10. docker compose pull
        ↓
11. docker compose up -d
        ↓
12. Testar localhost:8080
        ↓
13. Liberar porta 8080 no Security Group
        ↓
14. Testar IP_PUBLICO:8080
        ↓
15. Fazer upload e download
        ↓
16. Reiniciar servidor
        ↓
17. Confirmar persistência
```

---

### 37. Sequência prática de comandos

Abaixo está uma referência rápida.

```bash
# Atualizar pacotes
sudo apt update

# Instalar Docker
sudo apt install -y docker.io docker-compose-v2 curl python3

# Ativar Docker
sudo systemctl enable --now docker

# Criar diretório
mkdir -p ~/015-iac
cd ~/015-iac

# Criar docker-compose.yml
nano docker-compose.yml #cole o conteúdo

# Baixar exemplo de configuração
curl -fsSL \
  https://raw.githubusercontent.com/keven1024/015/main/config.example.yaml \
  -o config.example.yaml

# Criar configuração real
cp config.example.yaml config.yaml

# Criar segredos próprios (consulte o tópico 12)
python3 - <<'PYCODE'
from pathlib import Path
import secrets
arquivo = Path("config.yaml")
conteudo = arquivo.read_text()
for marcador in ("your-secret-token", "your-passwall-salt", "your-session-salt"):
    conteudo = conteudo.replace(marcador, secrets.token_urlsafe(48))
arquivo.write_text(conteudo)
PYCODE
chmod 600 config.yaml

# Definir site.url com o endereço real de acesso (consulte o tópico 15)
nano config.yaml

# Criar uploads
mkdir -p uploads

# Validar Compose
sudo docker compose config --quiet

# Baixar imagens
sudo docker compose pull

# Iniciar
sudo docker compose up -d

# Conferir
sudo docker compose ps

# Teste local
curl -I http://localhost:8080
```

Após o teste local, libere a porta TCP 8080 para os IPs autorizados (tópico 22), teste o navegador e valide upload, download e persistência (tópicos 24 a 27).

Lembre-se: antes de `docker compose pull` e `docker compose up`, o `config.yaml` precisa estar configurado com seus próprios segredos vide tópicos [11. Entendendo os três segredos do `config.yaml`](#11-entendendo-os-três-segredos-do-configyaml) e [12. Como nós geramos os segredos](#12-como-nós-geramos-os-segredos).

---

### Resultado obtido no projeto OTIO

A implantação foi reproduzida em uma nova instância AWS EC2 `t3.micro` com Ubuntu LTS.

Foram validados:

- instalação do Docker;
- Docker Compose;
- download das imagens;
- inicialização dos três contêineres;
- resposta HTTP `200 OK`;
- acesso externo pela porta 8080;
- upload;
- compartilhamento;
- download;
- persistência após reinicialização da EC2.

Isso confirmou que a configuração da pasta `/iac` é capaz de reproduzir o serviço 015 em uma nova máquina Ubuntu.

---

## Vídeo de demonstração

[Assistir ao vídeo de demonstração do Anifiles no YouTube](https://youtu.be/tp2Y3asRxY8)

## Referências

- [015 — projeto original](https://github.com/keven1024/015).
- [Repositório individual do projeto de Redes](https://github.com/vinidej/projeto-lab-redes).
- Documentação de implantação, testes e BOM do projeto OTIO/UFS — 2026.2.

[Voltar ao Catálogo Principal](./Home)
