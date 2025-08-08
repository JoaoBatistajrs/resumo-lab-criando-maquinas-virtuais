# Guia: Criando Máquinas Virtuais no Azure

Este documento apresenta um passo a passo para criar uma **Máquina Virtual (VM)** no [Portal Azure](https://portal.azure.com), além de detalhar as principais configurações disponíveis durante o processo.

---

## Pré-requisitos

- Conta Microsoft com acesso ao portal Azure.
- Uma assinatura ativa no Azure.
- Um grupo de recursos existente (ou criar um novo durante a criação da VM).

---

## Passo a Passo para Criar uma Máquina Virtual

### 1. Acesse o Portal Azure

Abra o navegador e acesse: [https://portal.azure.com](https://portal.azure.com)

---

### 2. Navegue até "Máquinas Virtuais"

- No menu lateral, clique em **"Virtual machines"**
- Ou use a barra de pesquisa superior digitando: `Virtual machines`
- Clique em **+ Create > Azure virtual machine**

---

### 3. Guia "Basics" (Informações Básicas)

| Campo                    | Descrição |
|--------------------------|-----------|
| **Subscription**         | Selecione sua assinatura do Azure. |
| **Resource Group**       | Selecione ou crie um grupo de recursos. |
| **Virtual Machine Name** | Nome da VM. |
| **Region**               | Região onde a VM será hospedada (ex: Brazil South). |
| **Availability Options** | Alta disponibilidade (ex: zona de disponibilidade). |
| **Image**                | Escolha a imagem do SO (ex: Windows Server 2022, Ubuntu 20.04). |
| **Size**                 | Tipo de VM (ex: Standard B1s, D2s v3). |
| **Authentication Type** | Senha ou chave SSH. |
| **Username**            | Nome do usuário administrador. |
| **Password / SSH key**  | Senha ou chave pública para acesso remoto. |
| **Inbound Ports**       | Abertura de portas como RDP (3389) ou SSH (22). |

---

### 4. Guia "Disks"

| Campo                   | Descrição |
|-------------------------|-----------|
| **OS Disk Type**        | Tipo de disco do sistema operacional (Standard HDD, Standard SSD, Premium SSD). |
| **Encryption**          | Tipo de criptografia aplicada ao disco. |
| **Enable Ultra Disk**   | Recurso de disco ultra (opcional e depende da região e tipo da VM). |

---

### 5. Guia "Networking"

| Campo                        | Descrição |
|------------------------------|-----------|
| **Virtual Network**          | Rede virtual em que a VM será incluída. |
| **Subnet**                   | Sub-rede para isolar tráfego. |
| **Public IP**                | Endereço IP público para acesso externo. |
| **NIC Network Security Group** | Controle de tráfego (firewall). |
| **Accelerated Networking**   | Otimização de rede (disponível em VMs específicas). |

---

### 6. Guia "Management" (Gerenciamento)

| Campo                        | Descrição |
|------------------------------|-----------|
| **Monitoring**               | Habilita o monitoramento com Azure Monitor e Log Analytics. |
| **Auto-shutdown**            | Desligamento automático em horário definido. |
| **Backup**                   | Habilita backup automático da VM. |

---

### 7. Guia "Advanced" (Avançado)

- Scripts personalizados (extensões)
- Cloud-init para Linux
- Gerenciamento de identidade com Azure AD

---

### 8. Guia "Tags"

- Permite adicionar **tags** de chave/valor para organizar e rastrear recursos (ex: `Environment: Development`).

---

### 9. Guia "Review + Create"

- Revise todas as configurações.
- Clique em **"Create"** para iniciar a criação da VM.

> A criação pode levar de 1 a 3 minutos dependendo da configuração.

---

## Após a Criação

- Acesse a VM pelo **IP público**:
  - **Windows:** via RDP
  - **Linux:** via SSH
- Utilize a opção **"Connect"** no painel da VM para obter detalhes de acesso.

---

## Dicas Importantes

- Use **grupos de segurança de rede (NSG)** para limitar o acesso às VMs.
- Sempre defina **regras de backup** e **monitoramento**.
- Utilize **tags** para controle de custos e governança.

---

## Recursos Úteis

- [Documentação oficial - Azure Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/)
- [Preços das VMs Azure](https://azure.microsoft.com/pricing/details/virtual-machines/)
