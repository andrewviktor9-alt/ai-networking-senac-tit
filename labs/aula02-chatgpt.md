# Importar a Máquina Virtual Ubuntu Server 22.04.4 LTS no Oracle VirtualBox 7.2

## Objetivo
Importar a imagem virtual `UbuntuServer-OnPremises.ova` no Oracle VirtualBox 7.2, configurar a rede em **Modo Bridge (Ponte)** utilizando a rede cabeada do laboratório e iniciar a máquina virtual para acesso remoto via **SSH (Secure Shell)**.

---

# 🖥️ Pré-requisitos

Antes de iniciar, confirme:

- ✅ Sistema Operacional: Microsoft Windows 11
- ✅ Oracle VirtualBox 7.2 instalado
- ✅ Arquivo `UbuntuServer-OnPremises.ova` disponível na pasta **Downloads**
- ✅ Cabo de rede conectado no computador do laboratório

---

# 📥 Etapa 1 — Abrir o Oracle VirtualBox

1. Clique no menu **Iniciar** do Windows.
2. Procure por:

```text
Oracle VirtualBox
```

3. Abra o programa.

---

# 📦 Etapa 2 — Importar a Máquina Virtual (.OVA)

1. No menu superior do VirtualBox clique em:

```text
Arquivo → Importar Appliance
```

2. Clique no ícone da pasta 📂.

3. Navegue até:

```text
Downloads
```

4. Selecione o arquivo:

```text
UbuntuServer-OnPremises.ova
```

5. Clique em:

```text
Abrir
```

6. Clique em:

```text
Próximo
```

---

# ⚙️ Etapa 3 — Revisar as Configurações da Importação

Será exibida a configuração da máquina virtual.

Verifique:

- ✅ Nome da VM
- ✅ Quantidade de memória RAM
- ✅ Disco virtual
- ✅ Processadores

> Não altere as configurações, salvo orientação do professor.

Clique em:

```text
Finalizar
```

⏳ Aguarde o processo de importação terminar.

---

# 🌐 Etapa 4 — Configurar Rede em Modo Bridge (Ponte)

Após a importação:

1. Selecione a VM:

```text
UbuntuServer-OnPremises
```

2. Clique em:

```text
Configurações
```

3. No menu lateral clique em:

```text
Rede
```

4. Em **Adaptador 1**:

- ✅ Marque:

```text
Habilitar Placa de Rede
```

- ✅ Em:

```text
Conectado a:
```

Selecione:

```text
Placa em modo Bridge
```

---

# 🔌 Etapa 5 — Selecionar a Rede Cabeada do Laboratório

Na opção:

```text
Nome:
```

Escolha a placa de rede cabeada do computador.

Exemplos comuns:

- Intel(R) Ethernet Connection
- Realtek PCIe GbE Family Controller
- Ethernet

⚠️ **Importante:**  
Não selecione Wi‑Fi ou Adaptadores Virtuais.

---

# ✅ Etapa 6 — Salvar as Configurações

1. Clique em:

```text
OK
```

A configuração de rede está concluída.

---

# ▶️ Etapa 7 — Iniciar a Máquina Virtual

1. Selecione a VM.
2. Clique em:

```text
Iniciar
```

⏳ Aguarde o Ubuntu Server carregar.

---

# 🔑 Etapa 8 — Fazer Login no Ubuntu Server

Na tela do terminal informe:

```text
Usuário:
```

e

```text
Senha:
```

Utilize as credenciais fornecidas pelo Professor Robson Vaamonde.

---

# 🌍 Etapa 9 — Verificar o Endereço IP da Máquina Virtual

Após o login, execute o comando:

```bash
ip addr
```

ou

```bash
hostname -I
```

Exemplo de saída:

```text
192.168.0.120
```

Esse será o IP utilizado para acesso remoto via SSH.

---

# 🔐 Etapa 10 — Testar o Serviço SSH

Verifique se o SSH está ativo:

```bash
sudo systemctl status ssh
```

Se estiver funcionando aparecerá:

```text
active (running)
```

---

# 💻 Etapa 11 — Acesso Remoto via SSH

No Windows 11:

1. Abra o:

```text
PowerShell
```

ou

```text
Prompt de Comando
```

2. Execute:

```bash
ssh usuario@IP_DO_SERVIDOR
```

Exemplo:

```bash
ssh aluno@192.168.0.120
```

3. Digite:

```text
yes
```

na primeira conexão.

4. Informe a senha do usuário.

---

# ✅ Resultado Esperado

Ao finalizar:

- ✅ Máquina virtual importada com sucesso
- ✅ Rede configurada em modo Bridge
- ✅ VM conectada à rede local do laboratório
- ✅ SSH funcionando corretamente
- ✅ Acesso remoto disponível

---

# 📚 Observações Importantes

- Utilize sempre a rede cabeada do laboratório.
- Não altere configurações da VM sem orientação.
- O IP da máquina virtual pode mudar dependendo da rede DHCP.
- Caso não consiga acessar via SSH:
  - Verifique o IP
  - Verifique a rede Bridge
  - Verifique se o SSH está ativo

---

# 🏁 Fim do Procedimento
