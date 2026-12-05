# Evidências da API — segurança e backup

Gerado em **05/12/2026 10:23** com chamadas reais à API do Easy Asset, rodando localmente (`127.0.0.1:8765`) sobre **um banco novo, populado com o `seed_ativos`**, com dados fictícios. Tokens e senhas foram omitidos.


## 1. Acesso sem autenticação (R2)


**Resultado:** 21 de 21 verificações com o resultado esperado.


**Listar ativos sem token** — usuário: `—`

```http
GET /api/ativos/
```
Resposta: **401** (esperado 401) ✅

```json
{
  "detail": "As credenciais de autenticação não foram fornecidas."
}
```

## 2. Bloqueio após 5 senhas erradas (R1)


**Tentativa 1 com senha errada** — usuário: `bloqueio_teste`

```http
POST /api/token/
{"username": "bloqueio_teste", "password": "<senha omitida>"}
```
Resposta: **401** (esperado 401) ✅

```json
{
  "detail": "Usuário e/ou senha incorreto(s)"
}
```

**Tentativa 4 com senha errada** — usuário: `bloqueio_teste`

```http
POST /api/token/
{"username": "bloqueio_teste", "password": "<senha omitida>"}
```
Resposta: **401** (esperado 401) ✅

```json
{
  "detail": "Usuário e/ou senha incorreto(s)"
}
```

**Tentativa 5 com senha errada** — usuário: `bloqueio_teste`

```http
POST /api/token/
{"username": "bloqueio_teste", "password": "<senha omitida>"}
```
Resposta: **429** (esperado 429) ✅

```json
{
  "detail": "Limite de tentativas atingido. Seu acesso foi bloqueado por 3 minutos. Espera-se que esteja diponível em 180 segundos."
}
```

**Senha CORRETA durante o bloqueio** — usuário: `bloqueio_teste`

```http
POST /api/token/
{"username": "bloqueio_teste", "password": "<senha omitida>"}
```
Resposta: **429** (esperado 429) ✅

```json
{
  "detail": "Muitas tentativas de login. Aguarde o término do bloqueio de 3 minutos. Espera-se que esteja diponível em 180 segundos."
}
```

## 3. Login com senha correta


**Login do professor** — usuário: `professor_teste`

```http
POST /api/token/
{"username": "professor_teste", "password": "<senha omitida>"}
```
Resposta: **200** (esperado 200) ✅

```json
{
  "refresh": "<token omitido>",
  "access": "<token omitido>"
}
```

## 4. Bloqueio de funções não autorizadas (R3, R4, R5)


**Aluno consulta ativos (permitido)** — usuário: `aluno_teste`

```http
GET /api/ativos/
```
Resposta: **200** (esperado 200) ✅

```json
{
  "quantidade": 17
}
```

**Aluno tenta cadastrar ativo** — usuário: `aluno_teste`

```http
POST /api/ativos/
{"tipo": "MONITOR", "descricao": "Monitor de teste", "sala": "B-111"}
```
Resposta: **403** (esperado 403) ✅

```json
{
  "detail": "Você não tem permissão para executar essa ação."
}
```

**Aluno tenta mudar a sala de um ativo** — usuário: `aluno_teste`

```http
PATCH /api/ativos/2/
{"sala": "X-999"}
```
Resposta: **403** (esperado 403) ✅

```json
{
  "detail": "Você não tem permissão para executar essa ação."
}
```

**Cadastro público tentando escolher o papel PROFESSOR** — usuário: `—`

```http
POST /api/contas/usuarios/
{"username": "invasor_teste", "password": "<senha omitida>", "papel": "PROFESSOR"}
```
Resposta: **400** (esperado 400) ✅

```json
{
  "papel": [
    "Você não tem permissão para cadastrar usuários com esse perfil."
  ]
}
```

**Professor tenta EXCLUIR um ativo (rastreabilidade)** — usuário: `professor_teste`

```http
DELETE /api/ativos/2/
```
Resposta: **403** (esperado 403) ✅

```json
{
  "detail": "A exclusão física de ativos não é permitida. Utilize a operação de inativação."
}
```

**Suporte tenta listar backups** — usuário: `suporte_teste`

```http
GET /api/backups/
```
Resposta: **403** (esperado 403) ✅

```json
{
  "detail": "Somente professores podem gerenciar backups."
}
```

## 5. Validação dos dados de entrada (R12)


**Ordem com custo negativo** — usuário: `suporte_teste`

```http
POST /api/ordens_manutencao/
{"ativo": 2, "descricao": "Teste de validação", "responsavel": "Suporte", "status": "Pendente", "custo_estimado": "-50.00"}
```
Resposta: **400** (esperado 400) ✅

```json
{
  "custo_estimado": [
    "Certifque-se de que este valor seja maior ou igual a 0."
  ]
}
```

**Status de ativo inexistente** — usuário: `suporte_teste`

```http
PATCH /api/ativos/2/
{"status": "QUEBRADO"}
```
Resposta: **400** (esperado 400) ✅

```json
{
  "status": [
    "\"QUEBRADO\" não é uma escolha válida."
  ]
}
```

## 6. Backup e restauração (R8)


**Professor gera um backup** — usuário: `professor_teste`

```http
POST /api/backups/
{}
```
Resposta: **201** (esperado 201) ✅

```json
{
  "nome": "db_20261205_102333.sqlite3",
  "tipo": "db",
  "criado_em": "2026-12-05T10:23:33-03:00",
  "tamanho_bytes": 241664,
  "contagens": {
    "ativos": 17,
    "usuarios": 5,
    "ordens": 5
  }
}
```

**Depois do backup, a sala do ativo 2 muda de B-111 para EVIDENCIA-1** — usuário: `suporte_teste`

```http
PATCH /api/ativos/2/
{"sala": "EVIDENCIA-1"}
```
Resposta: **200** (esperado 200) ✅

```json
{
  "sala": "EVIDENCIA-1"
}
```

**Restaurar SEM a confirmação** — usuário: `professor_teste`

```http
POST /api/backups/db_20261205_102333.sqlite3/restaurar/
{}
```
Resposta: **400** (esperado 400) ✅

```json
{
  "detail": "Confirme a restauração enviando \"confirmacao\": \"RESTAURAR\"."
}
```

**Restaurar com a confirmação** — usuário: `professor_teste`

```http
POST /api/backups/db_20261205_102333.sqlite3/restaurar/
{"confirmacao": "RESTAURAR"}
```
Resposta: **200** (esperado 200) ✅

```json
{
  "restaurado": {
    "nome": "db_20261205_102333.sqlite3",
    "tipo": "db",
    "criado_em": "2026-12-05T10:23:33-03:00",
    "tamanho_bytes": 241664,
    "contagens": {
      "ativos": 17,
      "usuarios": 5,
      "ordens": 5
    }
  },
  "backup_seguranca": {
    "nome": "pre_restauracao_20261205_102333.sqlite3",
    "tipo": "pre_restauracao",
    "criado_em": "2026-12-05T10:23:33-03:00",
    "tamanho_bytes": 241664,
    "contagens": {
      "ativos": 17,
      "usuarios": 5,
      "ordens": 5
    }
  }
}
```

**Sala do ativo 2 depois da restauração (deve voltar a B-111)** — usuário: `professor_teste`

```http
GET /api/ativos/2/
```
Resposta: **200** (esperado 200) ✅

```json
{
  "sala": "B-111"
}
```

A sala voltou ao valor do backup: **sim ✅**


## 7. Registro das ações (auditoria, R14)

Consulta `GET /api/contas/auditoria/` feita pelo `professor_teste`, do mais recente para o mais antigo (até 25 eventos):

| Data e hora | Evento | Usuário | Descrição |
|---|---|---|---|
| 2026-12-05 10:23:34 | `LOGIN` | professor_teste | Login realizado com sucesso. |
| 2026-12-05 10:23:33 | `LOGIN` | professor_teste | Login realizado com sucesso. |
| 2026-12-05 10:23:33 | `BACKUP_RESTAURADO` | professor_teste | Banco restaurado a partir de db_20261205_102333.sqlite3 por professor_teste. Estado anterior salvo em pre_rest |
| 2026-12-05 10:23:33 | `CADASTRO_FALHA` | Não identificado | Cadastro recusado durante a validação. Campos com erro: papel. |
| 2026-12-05 10:23:33 | `LOGIN` | aluno_teste | Login realizado com sucesso. |
| 2026-12-05 10:23:33 | `LOGIN` | suporte_teste | Login realizado com sucesso. |
| 2026-12-05 10:23:33 | `LOGIN` | professor_teste | Login realizado com sucesso. |
| 2026-12-05 10:23:32 | `LOGIN_BLOQUEADO` | bloqueio_teste | Tentativa de login durante bloqueio ativo. Tempo restante: 180 segundos. |
| 2026-12-05 10:23:32 | `LOGIN_BLOQUEADO` | bloqueio_teste | Limite de cinco tentativas atingido. Acesso bloqueado por 3 minutos. |
| 2026-12-05 10:23:32 | `LOGIN_FALHA` | bloqueio_teste | Falha na autenticação. Tentativa 5 de 5. |
| 2026-12-05 10:23:32 | `LOGIN_FALHA` | bloqueio_teste | Falha na autenticação. Tentativa 4 de 5. |
| 2026-12-05 10:23:32 | `LOGIN_FALHA` | bloqueio_teste | Falha na autenticação. Tentativa 3 de 5. |
| 2026-12-05 10:23:32 | `LOGIN_FALHA` | bloqueio_teste | Falha na autenticação. Tentativa 2 de 5. |
| 2026-12-05 10:23:31 | `LOGIN_FALHA` | bloqueio_teste | Falha na autenticação. Tentativa 1 de 5. |
| 2026-12-05 10:22:53 | `LOGIN` | aluno_teste | Login realizado com sucesso. |
| 2026-12-05 10:21:14 | `LOGIN` | professor_teste | Login realizado com sucesso. |
| 2026-12-05 10:21:05 | `LOGIN_BLOQUEADO` | Não identificado | Limite de cinco tentativas atingido. Acesso bloqueado por 3 minutos. |
| 2026-12-05 10:21:05 | `LOGIN_FALHA` | Não identificado | Falha na autenticação. Tentativa 5 de 5. |
| 2026-12-05 10:21:03 | `LOGIN_FALHA` | Não identificado | Falha na autenticação. Tentativa 4 de 5. |
| 2026-12-05 10:21:02 | `LOGIN_FALHA` | Não identificado | Falha na autenticação. Tentativa 3 de 5. |
| 2026-12-05 10:21:00 | `LOGIN_FALHA` | Não identificado | Falha na autenticação. Tentativa 2 de 5. |
| 2026-12-05 10:20:59 | `LOGIN_FALHA` | Não identificado | Falha na autenticação. Tentativa 1 de 5. |
| 2026-12-05 10:20:25 | `LOGIN` | professor_teste | Login realizado com sucesso. |
| 2026-12-05 10:20:25 | `LOGIN` | suporte_teste | Login realizado com sucesso. |

Observação: a restauração devolve o banco inteiro ao estado do backup, inclusive a auditoria. Por isso o evento de geração do backup não aparece (foi gravado depois da cópia), enquanto a restauração aparece (foi gravada depois de restaurar).

## 8. Comunicação só por HTTPS no sistema publicado (R9)

Requisições somente de leitura ao servidor publicado, em 05/12/2026 10:04:

```text
http://miguel1910.pythonanywhere.com/api/health/             -> 301 https://miguel1910.pythonanywhere.com/api/health/
https://miguel1910.pythonanywhere.com/api/health/            -> 200 
http://projeto-integrador-frontend-beryl.vercel.app/login    -> 308 https://projeto-integrador-frontend-beryl.vercel.app/login
https://projeto-integrador-frontend-beryl.vercel.app/login   -> 200 

https://miguel1910.pythonanywhere.com/api/ativos/ (sem token) -> 401
```

HTTP é redirecionado para HTTPS (301 na API, 308 no painel), e a API publicada recusa acesso sem token (401).
