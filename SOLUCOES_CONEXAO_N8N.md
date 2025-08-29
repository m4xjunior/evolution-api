# 🔧 Soluções para Conexão N8N + Evolution API

## 🚨 **Erro: "The service refused the connection - perhaps it is offline"**

### 📊 **Informações do Sistema:**
- Evolution API: ✅ Funcionando em `http://localhost:8080`
- IP Local: `192.168.0.69`
- Porta 8080: ✅ Exposta pelo Docker

---

## 🎯 **SOLUÇÕES por Cenário:**

### **1️⃣ N8N Rodando em Docker (Mais Comum)**

Se seu N8N está em Docker, use uma destas URLs:

#### **Opção A: host.docker.internal (Recomendado)**
```
Base URL: http://host.docker.internal:8080
```

#### **Opção B: IP da rede local**
```
Base URL: http://192.168.0.69:8080
```

### **2️⃣ N8N Rodando Localmente (npm/yarn)**

Se N8N está instalado diretamente no sistema:

```
Base URL: http://localhost:8080
```
ou
```
Base URL: http://127.0.0.1:8080
```

### **3️⃣ N8N em Docker Compose (mesma rede)**

Se N8N e Evolution estão na mesma rede Docker:

```
Base URL: http://evolution_api:8080
```

---

## 🔧 **Como Configurar no N8N:**

### **Passo 1: Configurar Credencial HTTP**

1. **Vá em:** Settings > Credentials
2. **Clique em:** "Add Credential"
3. **Selecione:** "HTTP Header Auth"
4. **Configure:**
   ```
   Name: Evolution API
   Header Name: apikey
   Header Value: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
   ```

### **Passo 2: Testar Conexão**

1. **Crie um HTTP Request Node**
2. **Configure:**
   ```
   Method: GET
   URL: [UMA DAS URLs ACIMA]/instance/fetchInstances
   Authentication: Evolution API
   ```
3. **Execute o teste**

---

## 🧪 **TESTE CADA SOLUÇÃO:**

### **Teste 1: host.docker.internal**
```bash
# Se você tem acesso ao container N8N:
docker exec -it [n8n-container] curl http://host.docker.internal:8080
```

### **Teste 2: IP Local**
```bash
curl http://192.168.0.69:8080
```
**Resultado esperado:** `{"status":200,"message":"Welcome to the Evolution API..."}`

### **Teste 3: Localhost**
```bash
curl http://localhost:8080
```

---

## 🐳 **Para N8N em Docker - Configuração Detalhada:**

### **Se usando docker run:**
```bash
# Certifique-se que o N8N pode acessar a rede do host
docker run -it --rm --name n8n \
  --add-host host.docker.internal:host-gateway \
  -p 5678:5678 \
  n8nio/n8n
```

### **Se usando docker-compose:**
```yaml
version: '3.7'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

---

## 🌐 **URLs Completas para Testar:**

### **Verificar Status da API:**
```
GET http://host.docker.internal:8080/
```

### **Verificar Credenciais:**
```
POST http://host.docker.internal:8080/verify-creds
Headers: apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
```

### **Listar Instâncias:**
```
GET http://host.docker.internal:8080/instance/fetchInstances
Headers: apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
```

---

## 🚨 **Se AINDA não funcionar:**

### **1. Verifique Firewall/Antivírus**
```bash
# macOS - verificar se a porta está bloqueada
sudo pfctl -sr | grep 8080

# Ou temporariamente desabilitar firewall para teste
sudo pfctl -d
```

### **2. Testar com ngrok (Alternativa Temporária)**
```bash
# Instalar ngrok
brew install ngrok

# Expor a porta 8080
ngrok http 8080

# Usar a URL do ngrok no N8N (ex: https://abc123.ngrok.io)
```

### **3. Verificar Configurações de Rede do Docker**
```bash
# Verificar redes do Docker
docker network ls

# Verificar detalhes da rede evolution
docker network inspect evolution-net
```

---

## ✅ **Configuração Recomendada no N8N:**

```
Credential Type: HTTP Header Auth
Name: Evolution API Local
Header Name: apikey
Header Value: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d

HTTP Request Node:
Method: GET
URL: http://host.docker.internal:8080/instance/fetchInstances
Authentication: Evolution API Local
Content-Type: application/json
```

---

## 🔍 **Logs para Diagnóstico:**

Se ainda não funcionar, verifique:

```bash
# Logs da Evolution API
docker-compose logs api -f

# Verificar se a API está processando a requisição
# Se não aparecer nenhum log, o problema é de conectividade
```

**Teste primeiro com `host.docker.internal:8080` - resolve 90% dos casos!**
