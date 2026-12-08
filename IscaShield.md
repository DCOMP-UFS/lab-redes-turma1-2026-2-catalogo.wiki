# 📘 Manual Executivo: IscaShield

> **Empresa Fornecedora:** IscaShield
> **Categoria do Serviço:** Segurança de rede: detecção de invasores
> **Modelo de Implantação:** Instalação local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **IscaShield** é uma solução instalada dentro da rede da sua empresa que ajuda os gestores a
perceber quando alguém está bisbilhotando onde não deveria. Ele cria computadores e sistemas de
mentira, as "iscas". Nenhum funcionário precisa usá-los; por isso, qualquer acesso a eles merece atenção.

**Principais benefícios para a empresa:**

- **Sinal de alerta mais cedo:** tentativas de acesso às iscas aparecem no painel em poucos segundos.
- **Autonomia e privacidade:** na instalação local, os registros ficam armazenados dentro da própria empresa.
- **Sem risco para os dados reais:** as iscas não guardam nenhuma informação verdadeira.
- **Relatórios para decisão:** mostram o que foi mais procurado, de onde vieram os acessos e quais nomes de usuário foram tentados.

**O que o IscaShield não faz:** não substitui o firewall nem o antivírus, não bloqueia o invasor e,
nesta versão, não envia avisos por e-mail ou celular. O painel precisa ser consultado.

---

## 2. Como funciona a contratação e implantação local

O IscaShield é implantado **dentro da sua empresa**:

1. **Aquisição dos equipamentos:** sua empresa providencia o computador local e os itens da tabela abaixo.
2. **Instalação chave na mão:** nossa equipe instala o sistema, configura a segurança e posiciona as iscas em uma área separada da rede.
3. **Acesso interno simplificado:** o gestor acompanha o painel pelo navegador de um computador autorizado.

---

## 3. Lista de compras: equipamentos necessários

| Equipamento | Especificação mínima (para cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Mini computador dedicado** | Processador de 4 núcleos, 8 GB de memória, SSD de 240 GB, 1 porta de rede Gigabit | Sim | Equipamento principal, onde o sistema roda e os registros ficam guardados |
| **Roteador ou firewall corporativo** | Com separação de redes e regras de acesso | Sim | Mantém as iscas isoladas dos computadores e dados da empresa |
| **Switch de rede gerenciável** | 16 ou 24 portas Gigabit, com redes virtuais separadas | Recomendado | Cria a área reservada para as iscas |
| **Nobreak** | 600 VA a 1200 VA | Recomendado | Protege o equipamento contra quedas de energia |

> **Resumo para o setor de compras:** se a empresa já tem rede cabeada e um roteador que separa
> redes, o investimento em equipamento é de 1 mini computador e 1 nobreak.

A especificação é uma recomendação com folga; ainda não foi validada em um equipamento físico.

---

## 4. Test drive: demonstração na nuvem

- **Link de acesso:** `http://IP_DA_DEMONSTRACAO:3000`
- **Usuário:** `demo@iscashield.example`
- **Senha:** `Demo-IscaShield-2026`

> Use somente dados inventados. O que você digitar nas iscas fica visível para outras pessoas que
> usam a demonstração.

### Roteiro de avaliação rápida (3 minutos)

1. Na página inicial, em **Teste você mesmo**, abra o login falso e tente entrar com um usuário inventado.
2. Abra **Painel de segurança** e entre com o usuário e a senha acima.
3. **Painel Principal:** veja o total de registros e os últimos 5 acessos. O seu deve estar entre eles.
4. **Acessos Suspeitos:** veja o horário, a origem, o usuário tentado e o que foi feito.
5. **Relatórios:** veja as iscas mais procuradas e salve o resumo em PDF para a diretoria.

*(Nota: este ambiente é apenas para demonstração e os registros são apagados a cada 24 horas. Os
endereços de origem aparecem incompletos e as senhas, escondidas.)*

---

## 5. Suporte e implantação

- **Empresa responsável:** IscaShield
- **Consultor técnico:** João Vitor Soares
- **Prazo de instalação local:** estimativa de 1 a 2 dias úteis após a entrega dos equipamentos
