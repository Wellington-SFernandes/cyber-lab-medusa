# 🔐 Análise de Segurança - Laboratório com Medusa

## 📌 Objetivo
Simular ataques de força bruta utilizando a ferramenta Medusa em diferentes serviços (FTP, DVWA e SMB), com o objetivo de identificar vulnerabilidades e propor medidas de mitigação.

---

## 🖥️ Ambiente
- Kali Linux (atacante)
- Metasploitable 2 (alvo)
- DVWA (aplicação web vulnerável)
- Rede: Host-only (VirtualBox)

---

## ⚔️ Teste 1: FTP

### 🔍 Enumeração
- Identificação do IP
- Varredura de portas com Nmap

### 🚀 Ataque
- Ferramenta: Medusa
- Tipo: Força bruta

### ✅ Resultado
- Acesso obtido com credenciais fracas

### ⚠️ Vulnerabilidade
- Uso de senhas simples

### 🛡️ Mitigação
- Implementar senhas fortes
- Bloqueio após tentativas
- Desativar login anônimo

---

## 🌐 Teste 2: DVWA

### 🔍 Análise
- Página de login vulnerável

### 🚀 Ataque
- Automação de login com Medusa

### ✅ Resultado
- Acesso obtido com sucesso

### ⚠️ Vulnerabilidade
- Falta de proteção contra brute force

### 🛡️ Mitigação
- CAPTCHA
- Rate limiting
- MFA

---

## 🗂️ Teste 3: SMB

### 🔍 Enumeração
- enum4linux

### 🚀 Ataque
- Password Spraying com Medusa

### ✅ Resultado
- Acesso a compartilhamentos

### ⚠️ Vulnerabilidade
- Credenciais fracas e reutilizadas

### 🛡️ Mitigação
- Políticas de senha
- Monitoramento de login
- Bloqueio por tentativas

---

## 📊 Conclusão

O ambiente apresentou múltiplas vulnerabilidades relacionadas a autenticação fraca. Os testes demonstraram como ataques automatizados podem comprometer serviços críticos.

---

## 🚨 Recomendações Gerais

- Uso de senhas fortes
- Implementação de MFA
- Monitoramento de logs
- Hardening dos serviços