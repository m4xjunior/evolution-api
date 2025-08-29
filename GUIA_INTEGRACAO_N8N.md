# 🔗 Guia de Integração: Evolution API + N8N

## ✅ Configuração da Evolution API (Já Concluída)

✅ N8N habilitado na Evolution API
✅ API funcionando em: `http://localhost:8080`
✅ API Key: `1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d`

---

## 🚀 Como Conectar no N8N

### 1️⃣ **Configurar Credenciais no N8N**

No N8N, você precisa configurar as credenciais da Evolution API:

1. **Acesse seu N8N** (ex: http://localhost:5678)
2. **Vá em Settings > Credentials**
3. **Crie uma nova credencial** do tipo "HTTP Header Auth" ou "Evolution API"
4. **Configure:**
   ```
   Name: Evolution API Local
   Auth Type: Header Auth
   Header Name: apikey
   Header Value: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
   ```

### 2️⃣ **Configurar o Nó Evolution no N8N**

Quando usar o nó Evolution API no N8N:

1. **Adicione o nó "Evolution API"** ao seu workflow
2. **Configure a conexão:**
   ```
   Base URL: http://localhost:8080
   Credentials: Evolution API Local (criada acima)
   ```
3. **Se usando HTTP Request**, configure:
   ```
   Method: POST/GET (dependendo da operação)
   URL: http://localhost:8080/[endpoint]
   Headers:
   - apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
   - Content-Type: application/json
   ```

### 3️⃣ **Endpoints Principais da Evolution API**

#### **Gerenciar Instâncias:**
```
GET  /instance/fetchInstances - Listar instâncias
POST /instance/create        - Criar instância
DEL  /instance/delete        - Deletar instância
```

#### **Enviar Mensagens:**
```
POST /message/sendText       - Enviar texto
POST /message/sendMedia      - Enviar mídia
POST /message/sendLocation   - Enviar localização
```

#### **Gerenciar Contatos:**
```
GET  /chat/findContacts      - Buscar contatos
GET  /chat/findChats         - Buscar chats
```

---

## 🎯 Exemplos Práticos

### **Exemplo 1: Criar Instância**

**Configuração no N8N:**
```json
{
  "method": "POST",
  "url": "http://localhost:8080/instance/create",
  "headers": {
    "apikey": "1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d",
    "Content-Type": "application/json"
  },
  "body": {
    "instanceName": "minha_instancia_n8n",
    "token": "token_n8n_123",
    "qrcode": true,
    "integration": "WHATSAPP-BAILEYS"
  }
}
```

### **Exemplo 2: Enviar Mensagem de Texto**

**Configuração no N8N:**
```json
{
  "method": "POST", 
  "url": "http://localhost:8080/message/sendText/minha_instancia_n8n",
  "headers": {
    "apikey": "1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d",
    "Content-Type": "application/json"
  },
  "body": {
    "number": "5511999999999",
    "text": "Olá! Mensagem enviada via N8N + Evolution API 🚀",
    "delay": 1000
  }
}
```

### **Exemplo 3: Listar Instâncias**

**Configuração no N8N:**
```json
{
  "method": "GET",
  "url": "http://localhost:8080/instance/fetchInstances",
  "headers": {
    "apikey": "1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d",
    "Content-Type": "application/json"
  }
}
```

---

## 🔧 Configuração Avançada com Webhooks

### **1. Configurar Webhook na Evolution (Opcional)**

Se quiser receber eventos da Evolution no N8N:

```bash
# Adicionar no .env da Evolution:
WEBHOOK_GLOBAL_ENABLED=true
WEBHOOK_GLOBAL_URL=http://seu-n8n:5678/webhook/evolution
WEBHOOK_GLOBAL_WEBHOOK_BY_EVENTS=true

# Eventos específicos:
WEBHOOK_EVENTS_MESSAGES_UPSERT=true
WEBHOOK_EVENTS_CONNECTION_UPDATE=true
WEBHOOK_EVENTS_QRCODE_UPDATED=true
```

### **2. Criar Webhook no N8N**

1. **Adicione um nó "Webhook"** ao início do workflow
2. **Configure:**
   ```
   HTTP Method: POST
   Path: evolution
   Authentication: None (ou configure se necessário)
   ```
3. **A URL será:** `http://seu-n8n:5678/webhook/evolution`

---

## 🧪 Como Testar a Conexão

### **Teste 1: Verificar Credenciais**
```bash
curl -X POST "http://localhost:8080/verify-creds" \
  -H "Content-Type: application/json" \
  -H "apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d"
```
**Resposta esperada:** `{"status":200,"message":"Credentials are valid"}`

### **Teste 2: Listar Instâncias**
```bash
curl -X GET "http://localhost:8080/instance/fetchInstances" \
  -H "Content-Type: application/json" \
  -H "apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d"
```

---

## 🚨 Resolução de Problemas

### **❌ Erro: "Connection refused"**
**Solução:**
- Verifique se a Evolution API está rodando: `docker-compose ps`
- Verifique se a porta 8080 está acessível
- Se N8N está em Docker, use `http://host.docker.internal:8080`

### **❌ Erro: "Unauthorized"**
**Solução:**
- Verifique se a API Key está correta
- Verifique se o header `apikey` está sendo enviado
- Teste com: `curl -X POST http://localhost:8080/verify-creds -H "apikey: SUA_API_KEY"`

### **❌ Erro: "Instance not found"**
**Solução:**
- Verifique se a instância existe: `GET /instance/fetchInstances`
- Crie uma nova instância se necessário
- Verifique se o nome da instância está correto na URL

---

## 📱 Workflow N8N de Exemplo

### **Workflow: Auto-resposta WhatsApp**

1. **Webhook Trigger** (recebe mensagem da Evolution)
2. **IF Node** (verifica se não é mensagem própria)
3. **HTTP Request** (envia resposta automática)

**Configuração do HTTP Request:**
```
Method: POST
URL: http://localhost:8080/message/sendText/{{$node["Webhook"].json["instance"]}}
Headers:
- apikey: 1ca3bb4ae4aef92544a1fdb5fadab9d7e479e48fe643ae6d521fbab11b331d7d
- Content-Type: application/json
Body:
{
  "number": "{{$node["Webhook"].json["data"]["key"]["remoteJid"]}}",
  "text": "Obrigado pela mensagem! Resposta automática via N8N 🤖"
}
```

---

## 🔍 Links Úteis

- **Documentação Evolution API:** https://doc.evolution-api.com
- **N8N Community Nodes:** https://n8n.io/integrations/
- **Evolution API Manager:** http://localhost:8080/manager
- **Postman Collection Evolution:** https://evolution-api.com/postman

---

## ✅ Checklist de Configuração

- [ ] Evolution API rodando localmente
- [ ] N8N rodando e acessível
- [ ] Credenciais configuradas no N8N
- [ ] Primeira requisição de teste realizada
- [ ] Instância de WhatsApp criada e conectada
- [ ] Primeiro envio de mensagem testado
- [ ] Webhook configurado (se necessário)

**🎉 Sua integração Evolution API + N8N está pronta para uso!**
