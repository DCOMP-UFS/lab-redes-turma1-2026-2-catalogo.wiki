# 🌿 PlantAdmin — Gestão Botânica Colaborativa e Infraestrutura Híbrida de Rede

> **Categoria:** 📋 Produtividade e Gestão Web  
> **Investimento em Hardware:** 🟢 Baixo *(até R$ 50.000 para implantação base em laboratório)*  
> **Licença do Software:** MIT (100% *open-source*, sem custos de licenciamento)

---

## 1. Visão Geral da Solução

O **PlantAdmin** é uma plataforma web colaborativa voltada ao gerenciamento de coleções botânicas, bancos de germoplasma, produção de mudas, registros de irrigação/adubação, tarefas operacionais e galerias fotográficas com geração automática de etiquetas **QR Code**.

A arquitetura combina:
- **Infraestrutura Local Estruturada (Campus / Laboratórios `LAB-A` e `LAB-B`):** rede Gigabit Ethernet Cat6 para **97 estações de trabalho** + **4 Access Points Wi-Fi 6**, segmentada em **VLANs (`802.1Q`)**, interligada por fibra óptica **10 Gbps** e protegida por firewall de borda e nobreaks senoidais em racks de 24U.
- **Aplicação em Nuvem (AWS EC2 — Ubuntu Server 24.04 LTS):** implantação automatizada via **Infraestrutura como Código (Docker Compose)** com proxy reverso **Nginx `1.27`**, aplicação **PHP `8.3`** e banco de dados **MariaDB `11.4`** isolado em rede interna (`internal: true`, sem exposição da porta `3306`).

---

## 2. Ambiente de Demonstração na Nuvem

O sistema está implantado e operacional em instância AWS EC2 para avaliação imediata:

- **Endereço de Acesso:** `http://107.21.4.224` (ou `https://107.21.4.224`)
- **Healthcheck:** `http://107.21.4.224/healthz`
- **Credenciais de Demonstração (Administrador):**
  - **E-mail:** `teste@academico.ufs.br` *(ou usuário configurado na instância)*
  - **Senha:** `teste123`

> 💡 **Dica de teste:** após o login, é possível cadastrar novos **Locais de Cultivo**, adicionar espécimes botânicos, enviar fotografias, registrar regas/adubações e gerar etiquetas QR Code diretamente pela interface web.

---

## 3. Arquitetura de Rede e Segurança

### 3.1. Topologia Lógica em Três Camadas
- **Camada de Acesso:** switches Gigabit/PoE+ atendendo 48 pontos no **LAB-A (Sala 101)** e 49 pontos no **LAB-B (Sala 201)**, além de 4 APs Wi-Fi 6, com ~47% de margem em portas livres para expansão.
- **Camada de Distribuição:** concentração via uplinks ópticos **10GBASE-SR** e isolamento lógico entre perfis de tráfego.
- **Camada Core e Borda:** roteamento inter-VLAN, firewall de borda com ACLs restritivas e saída segura para a nuvem AWS.

### 3.2. Segmentação em VLANs (`802.1Q`)
| VLAN | Nome | Finalidade |
| :---: | :--- | :--- |
| `10` | `LAB-A` | Estações cabeadas do Laboratório A (48 pontos) |
| `20` | `LAB-B` | Estações cabeadas do Laboratório B (49 pontos) |
| `30` | `WLAN-PESQUISA` | Rede sem fio Wi-Fi 6 para pesquisadores e dispositivos móveis |
| `40` | `SERVICOS-LOCAIS` | Controladora SDN e serviços internos (DNS/NTP) |
| `99` | `GERENCIA-TI` | Acesso administrativo SSHv2 aos switches, roteador e APs |

### 3.3. Pilha de Contêineres na Nuvem (AWS)
| Serviço | Contêiner | Rede | Função |
| :--- | :--- | :--- | :--- |
| **Proxy Reverso** | `plantadmin_proxy` | `plantadmin_frontend_net` | Nginx `1.27` Alpine (HTTP `:80` / HTTPS `:443`, headers de segurança, bloqueio de arquivos ocultos) |
| **Aplicação Web** | `plantadmin_app` | `plantadmin_frontend_net` + `plantadmin_backend_net` | PHP `8.3` + Apache, geração de miniaturas GD e QR Codes (sem portas expostas no host) |
| **Banco de Dados** | `plantadmin_db` | `plantadmin_backend_net` (`internal: true`) | MariaDB `11.4` LTS isolado da Internet (porta `3306` acessível apenas por `plantadmin_app`) |

---

## 4. Lista de Compras e Equipamentos (BOM — Referência PNCP)

A lista completa de materiais com quantitativos, fórmulas e atas vigentes no **PNCP** encontra-se na planilha `docs/bom/bom.xlsx` do repositório. Os principais componentes incluem:

| Categoria | Itens Principais |
| :--- | :--- |
| **Ativos de Rede** | Roteador de borda MikroTik (SFP+/SFP28), Switch Core L3 48p + 6 SFP+ (TP-Link), Switches de Distribuição L3, Switches de Acesso 48p PoE+ e L2+ (TP-Link / Grandstream), 4 Access Points Wi-Fi 6 AX1800 e Controladora SDN |
| **Fibra Óptica** | Transceivers SFP+ 10GBASE-SR, DIO 1U 24FO LC, cordões ópticos OM4 LC/LC e cabo óptico tight buffer OM4 6FO |
| **Cabeamento Estruturado** | Cabo U/UTP Cat6, patch panels 24p Cat6, keystones RJ45 Cat6, espelhos 4x2 e patch cords Cat6 1,5 m |
| **Racks e Energia** | Racks piso fechado 24U 19", réguas PDU 1U, guias de cabos, bandejas ventiladas e nobreaks senoidais 3 kVA |
| **Infraestrutura Seca** | Eletrocalhas perfuradas 100x50, canaletas PVC 50x20, eletrodutos 3/4" e conduletes |

---

## 5. Implantação Rápida (Docker / Podman)

```bash
# 1. Subir toda a pilha localmente ou em instância Ubuntu/AWS
./iac/scripts/deploy.sh

# 2. Executar suíte automatizada de testes (Contêineres, MariaDB, App E2E, Rede e Segurança)
./scripts/testes/run-all-tests.sh

# 3. Diagnóstico e Backup verificado com SHA-256
./iac/scripts/diagnose.sh
./iac/scripts/backup.sh
```

---

## 6. Validação Técnica

- **33/33 verificações automatizadas aprovadas:** saúde dos contêineres, isolamento `internal: true` do banco de dados, 27 tabelas migradas no MariaDB, fluxo E2E completo (login CSRF, criação de locais, cadastro de planta, upload PNG, manejo e tarefas), bloqueio `proxy -> db:3306` e headers de segurança HTTP.

---

[⬅ Voltar para o Catálogo](./Home)
