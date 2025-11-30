# Automanager

Sistema de gerenciamento para lojas de manutenção veicular desenvolvido como parte da Atividade III - Microserviço Spring Boot.

## Tecnologias

- Java 17
- Spring Boot 2.6.7
- Spring Data JPA
- Spring HATEOAS
- H2 Database
- Lombok
- Maven

## Requisitos

- Java 17
- Maven 3.6+
- Porta 8080 disponível

## Estrutura

```
src/main/java/com/autobots/automanager/
├── controles/      - Controllers REST
├── entidades/      - Entidades JPA
├── enumeracoes/    - Enums
├── modelos/        - DTOs e HATEOAS
└── repositorios/   - Repositórios JPA
```

## Funcionalidades Implementadas

Conforme especificação da atividade:

- ✓ Cadastro de empresa (unidade comercial)
- ✓ Associação de usuários a empresas
- ✓ Tipos de usuário: CLIENTE, VENDEDOR, GERENTE
- ✓ Cadastro de veículos, mercadorias e serviços
- ✓ Gerenciamento de vendas
- ✓ Credenciais de acesso
- ✓ CRUD completo para todas entidades
- ✓ HATEOAS implementado

## Endpoints

Todas as entidades possuem CRUD completo:

- **Empresa:** `/empresa/*`
- **Usuário:** `/usuario/*`
- **Veículo:** `/veiculo/*`
- **Mercadoria:** `/mercadoria/*`
- **Serviço:** `/servico/*`
- **Venda:** `/venda/*`

Operações disponíveis: POST (cadastro), GET (listagem e por ID), PUT (atualizar), DELETE (excluir)

## Como Executar

**Windows:**
```
mvnw.cmd spring-boot:run
```

**Linux/Mac:**
```
./mvnw spring-boot:run
```

Aplicação disponível em: `http://localhost:8080`

## Compilar

```
mvnw.cmd clean compile
```

## Executar Testes

```
mvnw.cmd test
```

## Testando a API

### Usando Insomnia ou Postman

Todas as entidades seguem o mesmo padrão. Exemplos completos:

#### EMPRESA

**Criar (POST)**
- URL: `http://localhost:8080/empresa/cadastro`
- Método: POST
- Body:
```json
{
  "razaoSocial": "AutoPeças LTDA",
  "nomeFantasia": "AutoPeças",
  "cadastro": "2025-11-29T10:00:00"
}
```

**Listar (GET):** `http://localhost:8080/empresa/empresas`  
**Buscar por ID (GET):** `http://localhost:8080/empresa/1`  
**Atualizar (PUT):** `http://localhost:8080/empresa/atualizar` - Body com `id` + dados  
**Deletar (DELETE):** `http://localhost:8080/empresa/excluir/1`

#### USUÁRIO

**Criar (POST)**
- URL: `http://localhost:8080/usuario/cadastro`
- Body:
```json
{
  "nome": "João Silva",
  "nomeSocial": "João",
  "perfis": ["CLIENTE"]
}
```

**Listar (GET):** `http://localhost:8080/usuario/usuarios`  
**Buscar por ID (GET):** `http://localhost:8080/usuario/1`  
**Atualizar (PUT):** `http://localhost:8080/usuario/atualizar`  
**Deletar (DELETE):** `http://localhost:8080/usuario/excluir/1`

#### VEÍCULO

**Criar (POST)**
- URL: `http://localhost:8080/veiculo/cadastro`
- Body:
```json
{
  "tipo": "SEDA",
  "modelo": "Honda Civic",
  "placa": "ABC1234"
}
```

**Tipos válidos:** HATCH, SEDA, SUV, PICKUP, SW

**Listar (GET):** `http://localhost:8080/veiculo/veiculos`  
**Buscar por ID (GET):** `http://localhost:8080/veiculo/1`  
**Atualizar (PUT):** `http://localhost:8080/veiculo/atualizar`  
**Deletar (DELETE):** `http://localhost:8080/veiculo/excluir/1`

#### MERCADORIA

**Criar (POST)**
- URL: `http://localhost:8080/mercadoria/cadastro`
- Body:
```json
{
  "nome": "Óleo de Motor",
  "descricao": "Óleo sintético",
  "valor": 45.90,
  "quantidade": 100,
  "validade": "2026-12-31T00:00:00",
  "fabricao": "2025-01-01T00:00:00",
  "cadastro": "2025-11-29T10:00:00"
}
```

**Listar (GET):** `http://localhost:8080/mercadoria/mercadorias`  
**Buscar por ID (GET):** `http://localhost:8080/mercadoria/1`  
**Atualizar (PUT):** `http://localhost:8080/mercadoria/atualizar`  
**Deletar (DELETE):** `http://localhost:8080/mercadoria/excluir/1`

#### SERVIÇO

**Criar (POST)**
- URL: `http://localhost:8080/servico/cadastro`
- Body:
```json
{
  "nome": "Troca de Óleo",
  "descricao": "Troca de óleo completa",
  "valor": 120.00
}
```

**Listar (GET):** `http://localhost:8080/servico/servicos`  
**Buscar por ID (GET):** `http://localhost:8080/servico/1`  
**Atualizar (PUT):** `http://localhost:8080/servico/atualizar`  
**Deletar (DELETE):** `http://localhost:8080/servico/excluir/1`

#### VENDA

**Criar (POST)**
- URL: `http://localhost:8080/venda/cadastro`
- Body:
```json
{
  "identificacao": "VENDA-001",
  "cadastro": "2025-11-29T10:00:00"
}
```

**Listar (GET):** `http://localhost:8080/venda/vendas`  
**Buscar por ID (GET):** `http://localhost:8080/venda/1`  
**Atualizar (PUT):** `http://localhost:8080/venda/atualizar`  
**Deletar (DELETE):** `http://localhost:8080/venda/excluir/1`

### Usando cURL (Linha de Comando)

#### EMPRESA
```bash
# POST - Criar
curl -X POST http://localhost:8080/empresa/cadastro -H "Content-Type: application/json" -d "{\"razaoSocial\":\"AutoPeças LTDA\",\"nomeFantasia\":\"AutoPeças\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# GET - Listar
curl http://localhost:8080/empresa/empresas

# GET - Por ID
curl http://localhost:8080/empresa/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/empresa/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"razaoSocial\":\"AutoPeças Atualizada\",\"nomeFantasia\":\"AutoPeças Premium\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# DELETE
curl -X DELETE http://localhost:8080/empresa/excluir/1
```

#### USUÁRIO
```bash
# POST - Criar
curl -X POST http://localhost:8080/usuario/cadastro -H "Content-Type: application/json" -d "{\"nome\":\"João Silva\",\"nomeSocial\":\"João\",\"perfis\":[\"CLIENTE\"]}"

# GET - Listar
curl http://localhost:8080/usuario/usuarios

# GET - Por ID
curl http://localhost:8080/usuario/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/usuario/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"nome\":\"João Silva Santos\",\"nomeSocial\":\"João Santos\",\"perfis\":[\"CLIENTE\"]}"

# DELETE
curl -X DELETE http://localhost:8080/usuario/excluir/1
```

#### VEÍCULO
```bash
# POST - Criar
curl -X POST http://localhost:8080/veiculo/cadastro -H "Content-Type: application/json" -d "{\"tipo\":\"SEDA\",\"modelo\":\"Honda Civic\",\"placa\":\"ABC1234\"}"

# GET - Listar
curl http://localhost:8080/veiculo/veiculos

# GET - Por ID
curl http://localhost:8080/veiculo/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/veiculo/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"tipo\":\"SEDA\",\"modelo\":\"Honda Civic EX\",\"placa\":\"ABC1234\"}"

# DELETE
curl -X DELETE http://localhost:8080/veiculo/excluir/1
```

#### MERCADORIA
```bash
# POST - Criar
curl -X POST http://localhost:8080/mercadoria/cadastro -H "Content-Type: application/json" -d "{\"nome\":\"Óleo de Motor\",\"descricao\":\"Óleo sintético\",\"valor\":45.90,\"quantidade\":100,\"validade\":\"2026-12-31T00:00:00\",\"fabricao\":\"2025-01-01T00:00:00\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# GET - Listar
curl http://localhost:8080/mercadoria/mercadorias

# GET - Por ID
curl http://localhost:8080/mercadoria/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/mercadoria/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"nome\":\"Óleo Premium\",\"descricao\":\"Óleo sintético premium\",\"valor\":55.90,\"quantidade\":150,\"validade\":\"2026-12-31T00:00:00\",\"fabricao\":\"2025-01-01T00:00:00\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# DELETE
curl -X DELETE http://localhost:8080/mercadoria/excluir/1
```

#### SERVIÇO
```bash
# POST - Criar
curl -X POST http://localhost:8080/servico/cadastro -H "Content-Type: application/json" -d "{\"nome\":\"Troca de Óleo\",\"descricao\":\"Troca de óleo completa\",\"valor\":120.00}"

# GET - Listar
curl http://localhost:8080/servico/servicos

# GET - Por ID
curl http://localhost:8080/servico/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/servico/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"nome\":\"Troca de Óleo Premium\",\"descricao\":\"Troca de óleo completa com filtros\",\"valor\":180.00}"

# DELETE
curl -X DELETE http://localhost:8080/servico/excluir/1
```

#### VENDA
```bash
# POST - Criar
curl -X POST http://localhost:8080/venda/cadastro -H "Content-Type: application/json" -d "{\"identificacao\":\"VENDA-001\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# GET - Listar
curl http://localhost:8080/venda/vendas

# GET - Por ID
curl http://localhost:8080/venda/1

# PUT - Atualizar
curl -X PUT http://localhost:8080/venda/atualizar -H "Content-Type: application/json" -d "{\"id\":1,\"identificacao\":\"VENDA-001-UPDATED\",\"cadastro\":\"2025-11-29T10:00:00\"}"

# DELETE
curl -X DELETE http://localhost:8080/venda/excluir/1
```

## Banco de Dados

H2 Console: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- User: `sa`
- Password: *(vazio)*
