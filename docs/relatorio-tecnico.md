# Relatório técnico — Easy Asset

**Projeto Integrador IV** · Tecnologia em Análise e Desenvolvimento de Sistemas · SENAI "Roberto Mange" · 2026
**Equipe:** Miguel Santos, Lucilando Souza e Guilherme Bibiano
**Demanda:** SAGA SENAI de Inovação — Projeto 2026/01 6.02 19: Gestão de Laboratórios e Ativos (W K Soluções Industriais Ltda.)

## 1. Problema e solução

O controle de equipamentos era feito com anotações físicas e planilhas. Isso causava perda de informação, divergência entre o registro e o que existia no laboratório, demora para localizar um equipamento e falta de histórico de uso e manutenção.

O **Easy Asset** centraliza os ativos numa API única. Cada ativo recebe um **QR Code** gerado pelo sistema, que não muda. O painel web é usado para administrar o sistema, e o aplicativo Android para trabalhar no laboratório:

1. **Cadastrar** o ativo no painel web, que gera o QR.
2. **Etiquetar** o equipamento com o QR impresso.
3. **Escanear** com o app, que mostra os dados e o modelo 3D sobre a câmera (RA).
4. **Agir**: abrir um chamado de manutenção ou mudar o ativo de sala.
5. **Consultar o histórico**: cada ação fica registrada automaticamente, com autor e data.

## 2. Escopo do MVP

**Dentro do MVP**
- Laboratório B-111, com quatro tipos de ativo: gabinete, monitor, teclado e mesa. Os dados de demonstração são fictícios (16 ativos, 4 de cada tipo).
- Três papéis: professor (administra), suporte (mantém e movimenta) e aluno (consulta).
- Cadastro, edição, consulta e inativação de ativos, sem exclusão.
- Ordens de manutenção com status e logs.
- Histórico automático de movimentações.
- Leitura do QR no app, com RA e consulta convencional como alternativa.
- Relatórios em PDF, auditoria de contas e backup do banco.

**Fora do MVP** (próxima fase)
- Cadastro próprio de laboratórios e setores (hoje o local é o campo `sala`).
- Responsável vinculado a cada ativo.
- Paginação das listagens e versionamento da API (`/v1`).
- Notificações no app.

## 3. Arquitetura

```text
   Painel web (Vue 3)              App Android (Flutter)
   Vercel · HTTPS                  APK · QR Code + RA
            │                              │
            └──────────────┬───────────────┘
                           │  HTTPS + JWT (Authorization: Bearer)
                           ▼
          ┌────────────────────────────────────┐
          │  API REST — Django + DRF           │
          │  PythonAnywhere · HTTPS            │
          │                                    │
          │  contas             login, papéis, auditoria
          │  ativos             ativos e histórico
          │  ordens_manutencao  ordens e logs
          │  backups            backup e restauração
          └─────────────────┬──────────────────┘
                            ▼
                    SQLite (db.sqlite3)
```

- **Monólito modular:** cada app do Django é um módulo com modelos, serializers, views, permissões e testes. Para o tamanho do MVP, isso é mais simples de manter e publicar do que microsserviços.
- **A API decide tudo:** autenticação, permissões e regras de negócio ficam no back-end. O painel e o app só escondem o que o papel não pode usar.
- **SQLite** foi usado no ambiente local e em produção, por decisão do professor.

| Parte | Tecnologias |
|---|---|
| API | Python 3.11, Django 5.2, Django REST Framework, SimpleJWT (com blacklist), django-filter, django-cors-headers, Gunicorn, WhiteNoise |
| Painel web | Vue 3, Vite, Vue Router, Pinia, Axios, Tailwind CSS, Chart.js, jsPDF, qrcode.vue |
| App Android | Flutter 3.47 / Dart 3.12, provider, http, mobile_scanner (Google ML Kit), model_viewer_plus |
| Integração contínua | GitHub Actions (testes do back-end e build do painel) |

## 4. Modelo de dados

| Entidade | Campos principais | Regras |
|---|---|---|
| `Ativo` | tipo (`GABINETE`, `MONITOR`, `TECLADO`, `MESA`), descrição, número de patrimônio, **código QR** (UUID), sala, status, latitude e longitude (reservadas para evolução), datas | O QR é gerado pelo sistema e não muda. O patrimônio é opcional e único. O ativo não é excluído, só inativado |
| `HistoricoMovimentacao` | ativo, tipo de evento, descrição, usuário, data | Gravado automaticamente e somente leitura |
| `OrdemManutencao` | ativo, descrição, responsável, status, custo estimado, abertura, conclusão | Custo não negativo. Não abre ordem para ativo inativo. A ordem é cancelada, não excluída |
| `LogOrdemManutencao` | ordem, ação, status anterior e novo, usuário, data | Somente leitura |
| `Perfil` | usuário, papel (`PROFESSOR`, `SUPORTE`, `ALUNO`) | Criado automaticamente. O cadastro público sempre cria `ALUNO` |
| `LogConta` | evento, usuário, IP, data | Auditoria de acesso e de ações administrativas |
| `TentativaLogin` | usuário, IP, falhas, bloqueio | Bloqueia após 5 senhas erradas, por 3 minutos |

**Status do ativo:** `ATIVO`, `EM_MANUTENCAO`, `DEVOLVIDO` e `INATIVO`.

**Eventos do histórico:**

| Evento | Quando é gravado |
|---|---|
| `CADASTRO` | O ativo é cadastrado |
| `MANUTENCAO` | O status muda para "Em manutenção" |
| `DEVOLUCAO` | O status muda para "Devolvido" |
| `INATIVO` | O ativo é inativado |
| `REATIVACAO` | O ativo sai de "Inativo" |
| `RETORNO` | O ativo volta a "Ativo" depois de manutenção ou devolução |
| `MUDANCA_SALA` | A sala do ativo muda |

## 5. API

| Recurso | Endpoints |
|---|---|
| Autenticação | `POST /api/token/`, `POST /api/token/refresh/`, `POST /api/contas/logout/`, `GET /api/contas/me/` |
| Usuários e auditoria | `/api/contas/usuarios/`, `/api/contas/usuarios/<id>/senha/`, `GET /api/contas/auditoria/` |
| Ativos e histórico | `/api/ativos/` (com busca por `?codigo_qr=`), `/api/ativos/<id>/`, `GET /api/historico/` |
| Ordens | `/api/ordens_manutencao/`, `/api/ordens_manutencao/<id>/`, `GET /api/ordens_manutencao/<id>/logs/` |
| Backup | `/api/backups/`, `/api/backups/<nome>/restaurar/`, `/api/backups/<nome>/download/` |
| Saúde | `GET /api/health/` |

A documentação completa, com regras e permissões de cada endpoint, está no [README do back-end](https://github.com/MiguelSantos1910/ProjetoIntegrador_Backend#endpoints-da-api).

## 6. Segurança

O detalhamento está em [`docs/seguranca.md`](https://github.com/MiguelSantos1910/ProjetoIntegrador_Backend/blob/main/docs/seguranca.md) do back-end. Ele inclui inventário de ativos de informação, 15 riscos com probabilidade, impacto e medida, casos de mau uso, modelo de ameaça STRIDE com diagrama de fluxo de dados, LGPD e política de segurança.

| Controle | Como foi implementado |
|---|---|
| Autenticação | JWT obrigatório em todas as rotas, exceto login, renovação, cadastro e health |
| Senhas | Validadores do Django e hash PBKDF2. A senha nunca vai para o log. Trocar a própria senha exige a senha atual |
| Força bruta | Bloqueio de 3 minutos após 5 tentativas erradas, por usuário e IP |
| Autorização (RBAC) | Permissões por papel verificadas no back-end (`403` para operação não permitida) |
| Validação de entrada | Serializers do DRF (choices, obrigatórios, custo não negativo, coordenadas). Erros `400` sem detalhes internos |
| Sessão | Refresh rotacionado com blacklist. Logout, troca de senha e desativação encerram as sessões |
| Rastreabilidade | Nada é excluído pela API. Histórico e logs são somente leitura |
| Auditoria | Cadastro, login, falha, bloqueio, logout, mudança de papel, troca de senha, desativação, exclusão de usuário e backup |
| Transporte | API e painel só em HTTPS, com redirecionamento de HTTP para HTTPS |
| Configuração | Segredos no `.env` do servidor (fora do Git). Com `DEBUG=False`, a API não sobe com a chave padrão |
| Backup | Backup diário agendado, retenção de 10 cópias, cópia automática antes de restaurar. RPO de 24 h e RTO de cerca de 10 min |

**Papéis:**

| Operação | Aluno | Suporte | Professor |
|---|:-:|:-:|:-:|
| Consultar ativos, histórico e ordens | ✅ | ✅ | ✅ |
| Cadastrar, editar e inativar ativos | ❌ | ✅ | ✅ |
| Abrir, atualizar e cancelar ordens | ❌ | ✅ | ✅ |
| Mover ativo de sala | ❌ | ✅ | ✅ |
| Gerenciar usuários, papéis e auditoria | ❌ | ❌ | ✅ |
| Gerar, baixar e restaurar backups | ❌ | ❌ | ✅ |
| Excluir ativos, ordens ou histórico | ❌ | ❌ | ❌ |

## 7. Testes

O back-end tem **63 testes automatizados**, todos passando (`python manage.py test`). Eles rodam no GitHub Actions em todo push e pull request, junto com a verificação de migrações pendentes.

| Módulo | Testes | O que cobrem |
|---|:-:|---|
| `contas` | 25 | Login certo e errado, bloqueio na 5ª tentativa, logout que invalida o token, cadastro sempre como aluno, senha fraca, senha fora do log, escalada de privilégio, troca de senha, proteção do superusuário, logs de papel e desativação |
| `ordens_manutencao` | 14 | Permissões por papel, logs de criação e de status, data de conclusão, cancelamento, status inválido, custo negativo, ativo inativo, ordem cancelada não reabre, ordem sem exclusão |
| `ativos` | 13 | Cadastro com histórico, evento de cada mudança de status, aluno sem escrita, ativo sem exclusão, histórico imutável, busca pelo código QR, mudança de sala, coordenadas inválidas |
| `backups` | 11 | Acesso por papel, geração, download com log, limite de arquivos, confirmação obrigatória, nome inválido, restauração e desfazer a restauração |

O painel web tem build automático no GitHub Actions a cada push e pull request. Os testes manuais (fluxo completo, RA no celular, backup e restauração) estão registrados em [evidencias/](evidencias/README.md).

## 8. Publicação

| Parte | Onde |
|---|---|
| API | <https://miguel1910.pythonanywhere.com/api/> (HTTPS) |
| Painel web | <https://projeto-integrador-frontend-beryl.vercel.app/> (HTTPS) |
| App Android | APK nas releases do [repositório Mobile](https://github.com/MiguelSantos1910/ProjetoIntegrador_Mobile/releases) |

A instalação local de cada parte está no README do respectivo repositório. O passo a passo da publicação está em [`docs/deploy.md`](https://github.com/MiguelSantos1910/ProjetoIntegrador_Backend/blob/main/docs/deploy.md) do back-end.

## 9. Limitações e próximos passos

**Limitações conhecidas**
- Laboratório e setor são o campo de texto `sala`, sem cadastro próprio. As categorias são os quatro tipos fixos.
- O ativo não tem responsável vinculado. A API não tem esse campo.
- As listagens não têm paginação, e a URL da API não tem versão.
- O painel guarda o token no `localStorage` (sensível a XSS), e o token de acesso dura 8 h.
- O `/admin/` do Django continua exposto, protegido por senha, mas sem o bloqueio por tentativas do login da API.
- O modelo 3D é por tipo de ativo e existe só para gabinete e teclado. Ele fica sobreposto à câmera, sem ancoragem na posição do QR.
- O APK é de demonstração: é assinado com a chave de depuração e não está publicado em loja.

**Próximos passos**
1. **Mais estrutura:** cadastro de laboratórios, setores e categorias, e responsável vinculado a cada ativo.
2. **Mais escala:** PostgreSQL, API versionada com paginação e notificações de manutenção no app.
3. **Validação:** piloto com a W K Soluções e outros laboratórios, para ajustar preço e funcionalidades.
