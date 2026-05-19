# Laboratório – Gerenciamento de Máquinas Virtuais no Microsoft Azure

Repositório criado como entrega do desafio de projeto da DIO sobre **Gerenciamento de Máquinas Virtuais no Azure**.  
Aqui eu concentro **resumos, anotações e dicas práticas** sobre criação, configuração e gerenciamento de VMs, servindo como material de apoio para estudos e futuras implementações.

---

## Objetivos do projeto

- Aplicar, na prática, os conceitos aprendidos sobre **Azure Virtual Machines**;
- Documentar processos técnicos de forma **clara e estruturada**;
- Utilizar o **GitHub** como ferramenta de compartilhamento de documentação técnica.

---

## Conceitos principais abordados

### 1. Fundamentos de Máquinas Virtuais no Azure

- Diferença entre **IaaS x PaaS x SaaS** e onde as VMs se encaixam;
- Cenários típicos de uso de VMs:
  - Ambientes de **teste/homologação**;
  - **Produção** com alta disponibilidade;
  - Migração de aplicações legadas para a nuvem;
- Diferença entre:
  - **VM de Teste** → normalmente sem alta disponibilidade, backup básico, foco em custo;
  - **VM de Produção** → exige **alta disponibilidade, backup, monitoramento e segurança**.

### 2. Criação de Máquinas Virtuais

Principais pontos na criação de uma VM:

- **Grupo de recursos**: agrupamento lógico dos recursos relacionados;
- **Região**: influencia latência, preço e disponibilidade de recursos;
- **Tamanho da VM**: quantidade de CPU, memória e tipo (geral, compute-optimized, memory-optimized);
- **Sistema Operacional**: Windows ou Linux (imagens marketplace ou customizadas);
- **Modelo de preço**:
  - **Pay-as-you-go** (padrão);
  - **Reserved Instances** (economia para longo prazo);
  - **Spot** (não recomendado para produção, pois pode ser desalocada).

Exemplo de comando (opcional, se você usou CLI):

```bash
az vm create \
  --resource-group rg-lab-azure-vm \
  --name vm-lab-01 \
  --image UbuntuLTS \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys
```

---

## Rede e Acesso às VMs

### 3. Rede Virtual (VNet) e Sub-rede

- Toda VM precisa estar em uma **VNet** e **sub-rede**;
- É boa prática:
  - Separar sub-redes para aplicação, banco de dados, etc;
  - Não expor diretamente serviços sensíveis à internet.

### 4. Segurança: NSG, IP Público e Azure Bastion

- **NSG (Network Security Group)**:
  - Controla o tráfego de entrada/saída na sub-rede ou na NIC da VM;
  - Regras típicas:
    - Permitir RDP (3389) ou SSH (22) somente de IPs específicos;
    - Permitir portas da aplicação (ex: 80/443).

- **IP Público**:
  - Permite acesso direto à VM pela internet;
  - **Para produção, é uma boa prática evitar acesso direto** e usar alternativas mais seguras.

- **Azure Bastion**:
  - Permite acesso RDP/SSH via portal do Azure (HTTPS);
  - **Não precisa** expor as portas 3389/22 na internet;
  - Aumenta a segurança de acesso administrativo.


---

## Alta Disponibilidade e Escalabilidade

### 5. Conjuntos de Disponibilidade (Availability Sets)

- Agrupamento lógico de VMs dentro de um **mesmo datacenter/região**;
- Distribui as VMs em:
  - **Domínios de falha (Fault Domains)** → racks diferentes, switches diferentes;
  - **Domínios de atualização (Update Domains)** → grupos para manutenção planejada;
- Objetivo: garantir que uma falha de rack ou atualização não derrube todas as VMs ao mesmo tempo.

Resumo:
- **Availability Set** = alta disponibilidade **dentro da mesma região**;
- Recomendado sempre que você tiver **2 ou mais VMs** para a mesma aplicação.

### 6. Zonas de Disponibilidade

- Zonas são **datacenters físicos distintos** dentro da mesma região;
- Ao distribuir VMs em zonas diferentes, você aumenta a resiliência contra falhas maiores;
- Não substitui boas práticas de backup, mas reduz risco de indisponibilidade.

### 7. Conjuntos de Dimensionamento (Virtual Machine Scale Sets – VMSS)

- Permitem criar e gerenciar um conjunto de VMs **idênticas**;
- Ideal para aplicações:
  - Stateless;
  - Web/API com variação de carga.
- Vantagem principal: **escala automática**.

#### Auto-scaling (Escala Automática)

- Baseado em **métricas** (ex.: uso de CPU, memória, fila de mensagens);
- Exemplos de regras:
  - Se CPU > 85% por X minutos → **adicionar** instância;
  - Se CPU < 15% por X minutos → **remover** instância;
- Reduz custo e mantém boa performance automaticamente.

---

## Backup, Recuperação e Monitoramento

### 8. Backup de VMs

- No modelo IaaS, o **backup é responsabilidade do usuário**;
- A Microsoft garante a infraestrutura, mas você configura:
  - **Azure Backup** e política de retenção;
  - Agendamento de backup;
  - Testes de restauração.

Boas práticas:
- Configurar backup em VMs de produção;
- Definir política com retenção adequada;
- Testar restauração periodicamente.

### 9. Monitoramento e Alertas

- Utilizar:
  - **Azure Monitor**;
  - **Log Analytics**;
  - Alertas baseados em métricas (CPU, RAM, disco, disponibilidade).
- Exemplo de uso:
  - Alerta quando CPU > 80%;
  - Alerta quando VM está indisponível.

---

## Estrutura deste Repositório

```text
.
├─ README.md                  # Documento principal do desafio
├─ anotacoes/
  ├─ 01-introducao-azure-vm.md
  ├─ 02-rede-e-seguranca.md
  ├─ 03-disponibilidade-e-escala.md
  └─ 04-backup-e-monitoramento.md

```

- A pasta `anotacoes/` contém resumos mais detalhados de cada tema.


---

## Tecnologias e Ferramentas Utilizadas

- **Microsoft Azure**:
  - Azure Virtual Machines
  - Virtual Network (VNet) e Subnets
  - Network Security Group (NSG)
  - Azure Bastion
  - Availability Sets / Availability Zones
  - Virtual Machine Scale Sets (VMSS)
  - Azure Backup
  - Azure Monitor / Log Analytics

- **Git & GitHub**:
  - Controle de versão do conteúdo
  - Publicação da documentação técnica

---

## Como reproduzir o laboratório (visão geral)

1. Criar um **Resource Group** no Azure;
2. Criar uma **Virtual Network** e sub-rede;
3. Criar uma **VM de teste** (tamanho pequeno);
4. Ajustar **NSG** (regras de acesso);
5. (Opcional) Configurar **Azure Bastion** para acesso seguro;
6. Criar um **Availability Set** e adicionar 2 VMs;
7. Criar um **VM Scale Set** com regras de autoscale baseadas em CPU;
8. Configurar **Azure Backup** para uma VM de produção (ou simulação);
9. Criar alertas básicos com **Azure Monitor**.

---

## Referências

- Documentação oficial Microsoft Learn – Gerenciar máquinas virtuais do Azure  
- Documentação GitHub – Markdown, repositórios e colaboração

---

## Autor

Projeto desenvolvido por **Thais Chericoni** como parte do desafio da DIO sobre gerenciamento de máquinas virtuais no Azure.