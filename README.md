# Agenda de Consultas API

API REST para agendar consultas em uma clínica: cadastra profissionais e pacientes, marca horários e impede que duas consultas ocupem o mesmo horário.

**Status:** escopo definido, desenvolvimento ainda não iniciado. O andamento está nas [issues](../../issues).

## O que a primeira versão faz

- Cadastra, lista, edita e inativa profissionais e pacientes
- Agenda consultas e verifica conflito de horário
- Confirma, remarca, cancela e conclui consultas
- Lista a agenda de um profissional em um dia

## Fora do escopo da primeira versão

Login, telas, prontuário, pagamentos, envio de mensagens e várias clínicas.

## Regras de negócio

1. Um profissional não pode ter duas consultas ativas que se sobreponham.
2. Um paciente também não pode ter duas consultas ativas que se sobreponham.
3. Duas consultas se sobrepõem quando `inicio1 < fim2` e `inicio2 < fim1`. Uma consulta pode começar no instante em que outra termina.
4. Só é possível agendar no futuro, de segunda a sexta, das 8h às 18h. A consulta deve terminar até as 18h.
5. A duração vai de 15 a 120 minutos.
6. Profissionais e pacientes inativos não podem receber novas consultas.
7. Consultas canceladas liberam o horário.
8. Remarcar aplica de novo todas as regras, ignorando a própria consulta na busca por conflitos. A consulta volta para `AGENDADA`.
9. Nada é apagado: cadastros são inativados e consultas são canceladas.

### Status da consulta

| De | Para |
|---|---|
| `AGENDADA` | `CONFIRMADA`, `CANCELADA` |
| `CONFIRMADA` | `REALIZADA`, `FALTOU`, `CANCELADA` |
| `REALIZADA`, `FALTOU`, `CANCELADA` | status finais |

Só consultas `AGENDADA` ou `CONFIRMADA` são ativas e podem ser remarcadas. `REALIZADA` e `FALTOU` só podem ser registradas depois do início da consulta.

## Modelo de dados

```mermaid
erDiagram
    PROFISSIONAL ||--o{ CONSULTA : atende
    PACIENTE ||--o{ CONSULTA : agenda
    PROFISSIONAL {
        bigint id PK
        varchar nome
        varchar especialidade
        varchar email UK
        boolean ativo
    }
    PACIENTE {
        bigint id PK
        varchar nome
        varchar telefone
        varchar email UK
        boolean ativo
    }
    CONSULTA {
        bigint id PK
        bigint profissional_id FK
        bigint paciente_id FK
        timestamp inicio
        timestamp fim
        varchar status
        varchar motivo_cancelamento
    }
```

Os horários seguem o fuso `America/Sao_Paulo`.

## Endpoints

| Método | Rota | O que faz |
|---|---|---|
| POST | `/profissionais` | Cadastra |
| GET | `/profissionais` | Lista com paginação |
| GET | `/profissionais/{id}` | Detalha |
| PUT | `/profissionais/{id}` | Edita |
| PATCH | `/profissionais/{id}/inativar` | Inativa |
| GET | `/profissionais/{id}/agenda?data=2027-01-15` | Mostra a agenda do dia |
| POST | `/consultas` | Agenda |
| GET | `/consultas/{id}` | Detalha |
| PATCH | `/consultas/{id}/remarcar` | Troca o horário |
| PATCH | `/consultas/{id}/status` | Muda o status |

`/pacientes` tem as mesmas rotas de cadastro, listagem, detalhe, edição e inativação.

Exemplo de agendamento:

```json
{
  "profissionalId": 1,
  "pacienteId": 3,
  "inicio": "2027-01-15T14:00:00",
  "duracaoMinutos": 50
}
```

### Erros

| Código | Quando |
|---|---|
| 400 | Dados inválidos ou ausentes |
| 404 | Registro não encontrado |
| 409 | Conflito de horário ou e-mail já cadastrado |
| 422 | Outra regra de negócio violada |

## Stack planejada

Java 21, Spring Boot, Spring Data JPA, Bean Validation, PostgreSQL, Flyway, JUnit 5, Mockito e Docker Compose para o banco.

## Organização do código

- **Controller:** recebe a requisição e devolve DTOs
- **Service:** aplica as regras de negócio
- **Repository:** acessa o banco

## Dados

O projeto usa apenas dados fictícios.
