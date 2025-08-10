# Webhooks API

## Visão geral
Esta documentação descreve os endpoints da API para gerenciamento de webhooks na aplicação. Webhooks permitem que os clientes recebam notificações em tempo real sobre eventos específicos.

## URL Base
Todos os endpoints são relativos a https://genitravel.com/api.

## Autenticaão
Todos os endpoints requerem autenticação. Clientes devem incluir no cabeçalho o token de acesso:

Authorization: Bearer {{ your_access_token }}

## Endpoints

### 1. Listar webhooks

**Endpoint**: `GET /webhooks/list`

**Descrição**:  
Retorna a lista de webhooks cadastrados

**Exemplo de resposta:**
```json
[
  {
    "event": "customer.created",
    "endpoint": "https://example.com/webhooks/customer"
  },
  {
    "event": "order.updated",
    "endpoint": "https://example.com/webhooks/order"
  }

]
```

### 2. Cadastrar url para recebimento de webhook 

**Endpoint**: `POST /webhooks/register/<event>`

**Descrição**:  
Cadastra uma url para recebimento de webhooks relacionado a um evento

**Exemplo de corpo da requisição (JSON):**
/webhooks/register/customer.created

```json
{
  "endpoint": "https://example.com/webhooks/customer"
}
```

### 3. Deletar cadastro de url para webhook 

**Endpoint**: `DELETE /webhooks/delete/<event>`

**Descrição**:  
Delete cadastro de url para recebimento de webhooks relacionado a um evento

**Exemplo:**

```
/webhooks/delete/customer.created
```