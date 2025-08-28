# 🚀 Tech Challenge - Ambiente de Desenvolvimento

## 📋 Pré-requisitos
- Docker Desktop instalado
- Portas 1433, 5672 e 15672 disponíveis

## 🚀 Como Executar

### 1. Iniciar todos os serviços
```bash
docker-compose up -d
```

### 2. Verificar se estão rodando
```bash
docker-compose ps
```

### 3. Parar todos os serviços
```bash
docker-compose down
```

## 🔗 Acessos

| Serviço | Porta | Acesso |
|---------|-------|---------|
| **SQL Server** | 1433 | `localhost,1433` |
| **RabbitMQ** | 5672 | `amqp://localhost:5672` |
| **RabbitMQ UI** | 15672 | `http://localhost:15672` |

## 🔑 Credenciais

### SQL Server
- **Usuário**: `sa`
- **Senha**: `Your_strong_Pass123`

### RabbitMQ
- **Usuário**: `guest`
- **Senha**: `guest`

## 📊 Comandos Úteis

```bash
# Ver logs em tempo real
docker-compose logs -f

# Ver logs de um serviço específico
docker-compose logs sqlserver
docker-compose logs rabbitmq

# Reiniciar um serviço
docker-compose restart sqlserver
docker-compose restart rabbitmq

# Ver uso de recursos
docker stats
```

## ⚠️ Importante
- **Altere a senha do SQL Server** antes de usar em produção
- Os dados são persistidos em volumes Docker
- Use `docker-compose down -v` para remover volumes (⚠️ perde dados)

## 🆘 Problemas Comuns

**SQL Server não inicia?**
- Verifique se a porta 1433 está livre
- Confirme se há pelo menos 2GB RAM disponível

**RabbitMQ não acessa?**
- Verifique se as portas 5672 e 15672 estão livres
- Acesse a UI em `http://localhost:15672`

**Serviços não conectam entre si?**
- Use `docker-compose ps` para verificar status
- Reinicie com `docker-compose restart`
