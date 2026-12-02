**Responsável Técnico:** Ian Daniel Alves Nascimento
**Categoria do Serviço:** Conversão de arquivos auto-hospedada (documentos, planilhas, imagens, vídeos e e-books)
**Software livre utilizado:** [ConvertX](https://github.com/C4illin/ConvertX) v0.20.0 (licença AGPL-3.0)
**Modelo de Implantação:** Instalação local, no servidor da própria instituição, com Docker Compose

---

## 1. Descrição Executiva do Projeto

O **Lightning Files** é um serviço de conversão de arquivos instalado dentro da rede da instituição. Pelo navegador, o usuário envia um ou vários arquivos e os converte entre **mais de mil formatos** (DOCX → PDF, PNG → JPG, MOV → MP4, Markdown → PDF, EPUB → PDF e muitos outros), usando ferramentas livres consagradas: **LibreOffice, FFmpeg, Pandoc, Calibre, Inkscape e XeLaTeX**.

**Principais benefícios:**

- **Os arquivos não saem da rede:** a conversão acontece no servidor local. O contêiner do conversor não tem acesso à Internet, e os arquivos são **apagados automaticamente após 24 horas**. Nada é enviado a sites de conversão de terceiros.
- **Nada para instalar nas estações:** o serviço é uma página web com HTTPS, acessível de qualquer computador da rede.
- **Acesso controlado:** login obrigatório e cadastro fechado. Só o administrador libera contas novas. Cada conversão fica registrada no histórico.
- **Custo zero de licenças:** toda a pilha é software livre: Ubuntu Server, Docker, Nginx, ConvertX, Prometheus e Grafana.

## 2. Como funciona a implantação local

1. **Servidor:** Ubuntu Server 24.04 LTS. Mínimo de 2 vCPU, 4 GB de RAM e 20 GB de disco; recomendado 4 vCPU, 8 GB e 30 GB (para conversão de vídeo).
2. **Implantação com três comandos**, usando os arquivos de Infraestrutura como Código do repositório:
   - `./scripts/01-preparar-ubuntu.sh`: instala Docker e Compose e libera no firewall só as portas 22, 80 e 443;
   - `./scripts/03-implantar.sh`: gera os segredos e o certificado e sobe o conversor atrás do Nginx com HTTPS;
   - `./scripts/testar.sh`: **26 verificações automáticas** (contêineres, HTTPS e TLS, configuração de segurança, motores de conversão e monitoramento).
3. **Uso:** o usuário abre `https://<endereço-do-servidor>` no navegador. O administrador acompanha o serviço em painéis do **Grafana**, e os dados têm **backup diário** no NAS (restic).

## 3. Lista de Compras: Equipamentos Necessários (Projeto do Laboratório CT12)

Equipamentos do projeto de rede do Laboratório CT12 (Sala 201, CT-12), com preços de **atas de registro de preço vigentes no PNCP** sempre que havia ata compatível.

| Equipamento | Especificação Mínima (Para Cotação) | Qtd | Obrigatório? | Para que serve na solução? |
|---|---|:-:|:-:|---|
| Servidor | Rack 1U short-depth (≤ 520 mm), 8 núcleos, 32 GB ECC, 2× SSD 960 GB em RAID 1, 2× 10G, IPMI | 2 | Sim | Um roda o Lightning Files; o outro, o monitoramento (Prometheus e Grafana) |
| Firewall | Appliance x86 1U para OPNsense: ≥ 6× 2.5GbE, 2× SFP+, 16 GB RAM, SSD 256 GB | 1 | Sim | Borda com a Internet, NAT, VPN e regras de firewall |
| Switch Core L3 | Switch L3 gerenciável, ≥ 24 portas GbE, 4× SFP+ 10G, ACL, DHCP, SNMP | 1 | Sim | Roteamento entre as VLANs e aplicação das ACLs |
| Switch de Distribuição | Switch de agregação ≥ 16 portas SFP+ 10G, LACP, VLAN 802.1Q | 2 | Sim | Interligação a 10 Gbit/s, com caminho reserva |
| Switch de Acesso PoE+ | Switch gerenciável 24× GbE PoE+ e 4× SFP+ 10G | 3 | Sim | Atende os 48 pontos das bancadas e o access point |
| Access Point Wi-Fi 6 | AP Wi-Fi 6 (AX3000) de teto, PoE, VLAN por SSID | 1 | Recomendado | Wi-Fi para notebooks e celulares, separado da rede das bancadas |
| Storage NAS + discos | NAS 4 baias, quad-core, ≥ 8 GB RAM, rede ≥ 2.5G; 4× HD 4 TB SATA | 1 + 4 | Recomendado | Backup diário dos arquivos e das configurações |
| Nobreak + baterias | Nobreak 3 kVA torre e módulo de bateria externo | 1 + 1 | Recomendado | Mantém rack e servidores ligados em quedas de energia (~30 min) |
| Cabos DAC 10G | Cabo DAC SFP+ 10G passivo, 1 m | 17 | Sim | Enlaces de 10 Gbit/s entre os equipamentos do rack |
| Link óptico de entrada | Transceptor SFP+ 10G monomodo LC, DIO 19" 1U e cordões duplex LC-LC | 1 conj. | Se o link for em fibra | Terminação do link de Internet vindo do backbone do prédio |

**Resumo para o Setor de Compras:** se a instituição já tem rede, firewall e switches, o único investimento necessário é **um servidor Ubuntu**. O projeto completo do Laboratório CT12 (parte ativa da rede, servidores, nobreak e serviço de implantação) soma **R$ 163.874,29**. **61%** desse valor vem de preços homologados em atas vigentes no PNCP. A infraestrutura passiva (cabos, tomadas, rack e patch panels) já está contratada na reforma do laboratório (Edital FEST nº 011/2025).

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Ambiente de demonstração hospedado na AWS Academy:

- **Link de Acesso:** https://184.196.32.56
- **Usuário:** `turma@ct12.local`
- **Senha:** `123456`

> O certificado de demonstração é autoassinado: no aviso do navegador, clique em **Avançado → Continuar**.

## 5. Documentação e Suporte

- **Responsável Técnico:** Ian Daniel Alves Nascimento
- **Manual completo** (instalação no Ubuntu, uso, como testar e solução de problemas): [repositório do projeto](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-Ian-Daniel-Alves-Nascimento/tree/main/landing-page)
- **Projeto de rede do Laboratório CT12** (plantas, VLANs, ACLs, rack e orçamento): [README do projeto](https://github.com/DCOMP-UFS/lab-redes-turma1-2026-2-repo-Ian-Daniel-Alves-Nascimento)
- **Software original:** [github.com/C4illin/ConvertX](https://github.com/C4illin/ConvertX)

---

🎓 **Universidade Federal de Sergipe (UFS)**
Departamento de Computação (DCOMP) • Laboratório de Redes de Computadores (2026.2 – Turma 1)

[⬆ Voltar ao Catálogo Principal](Home)
