# QA Assistant - Gerador de Casos de Uso e Casos de Teste

Assistente de QA baseado em n8n capaz de gerar Casos de Uso e Casos de Teste automaticamente a partir de documentos de produto (PRDs) e especificações técnicas (RFCs).

## 📋 Funcionalidades

- **Geração de Casos de Teste**: Criação automática de casos de teste utilizando sintaxe Gherkin
- **Geração de Casos de Uso**: Criação de casos de uso seguindo padrões de user stories
- **Análise Inteligente**: Identifica automaticamente o tipo de solicitação e executa o agente apropriado
- **Suporte a Documentos**: Integração com Google Docs para leitura de PRDs e RFCs
- **Interface Chat**: Interação via chat ou webhook
- **Proteção de PII**: Substitui informações pessoais por placeholders automaticamente
- **Rastreabilidade**: Gera trace_id e cita documentos fonte
- **Multilíngue**: Responde no idioma da pergunta

## 🚀 Início Rápido

### Pré-requisitos

- Docker instalado
- Porta 5678 disponível

### Instalação

1. Clone este repositório:
```bash
git clone <url-do-repositorio>
cd qa-product
```

2. Crie o volume do Docker:
```bash
docker volume create n8n_data
```

3. Inicie o container n8n:
```bash
docker run -it --rm \
 --name n8n \
 -p 5678:5678 \
 -e GENERIC_TIMEZONE="America/Sao_Paulo" \
 -e TZ="America/Sao_Paulo" \
 -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
 -e N8N_RUNNERS_ENABLED=true \
 -v n8n_data:/home/node/.n8n \
 docker.n8n.io/n8nio/n8n
```

4. Acesse o n8n em: `http://localhost:5678`

5. Importe o workflow `qa-assistant.json` no n8n

### Configuração

Antes de usar o workflow, configure as seguintes credenciais no n8n:

1. **Google Docs OAuth2**: Para acesso aos documentos do Google Docs
2. **OpenAI API**: Para os modelos de linguagem (GPT-4.1-mini)
3. **Header Auth**: Para autenticação do webhook

## 🎯 Como Usar

### Via Chat

1. Ative o workflow no n8n
2. Acesse a interface de chat
3. Envie sua solicitação, por exemplo:
   - "Crie casos de teste para o(s) documento(s) [link(s)]"
   - "Gere casos de uso baseados no PRD [link]"
   - "Crie casos de teste e casos de uso para [link(s)]"

### Via Webhook

Faça uma requisição POST para o endpoint do webhook:

```bash
curl -X POST http://localhost:5678/webhook/fe200c68-311a-45aa-b657-cf8a46e0ceb6 \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "session-123",
    "chatInput": "Crie casos de teste para o documento..."
  }'
```

## 🏗️ Estrutura do Workflow

O workflow é composto por:

- **Analyzer**: Identifica o tipo de solicitação (testCase, useCase, ou both)
- **Test Case Agent**: Gera casos de teste em formato Gherkin
- **Use Case Agent**: Gera casos de uso em formato de user stories
- **QA Agent**: Gera ambos quando solicitado
- **Switch**: Roteia para o agente apropriado
- **Memory**: Mantém contexto da conversa

## 📝 Formato de Saída

A resposta segue o schema:

```json
{
  "traceId": "string",
  "source": [
    {
      "link": "string",
      "description": "string"
    }
  ],
  "data": "string"
}
```

### Exemplos de Casos de Uso

```
I, as a first-time buyer, want to checkout as a guest, so I can complete my purchase quickly without creating a password.
```

### Exemplos de Casos de Teste (Gherkin)

```gherkin
Feature: Accounting Fields
  Scenario: Create a new accounting field
    Given I am logged in as a buyer admin
    When I create a new accounting field
    Then the field should be saved successfully
```

## 🔒 Segurança

- Informações pessoais (PII) são automaticamente substituídas por placeholders
- Autenticação via header para webhook
- Dados armazenados no volume Docker

## 🛠️ Tecnologias

- **n8n**: Plataforma de automação de workflow
- **OpenAI GPT-4.1-mini**: Modelo de linguagem
- **Google Docs API**: Integração com documentos
- **Docker**: Containerização

## 📂 Arquivos do Projeto

- `qa-assistant.json`: Workflow completo do n8n
- `commands.sh`: Scripts para inicialização do Docker
- `README.md`: Este arquivo
