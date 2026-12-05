# Evidências

Prints e registros que comprovam os critérios do plano de ensino.

## Como foram geradas

- **Painel web e API:** em 05/12/2026, com o back-end e o painel rodando localmente sobre **um banco novo**, populado com o comando `seed_ativos` (16 ativos fictícios), e contas de teste com e-mails fictícios (`@exemplo.com`): `professor_teste`, `suporte_teste` e `aluno_teste`. Para os gráficos e o histórico terem conteúdo, foram registradas pela própria API cinco ordens de manutenção (pendente, em andamento, concluídas e cancelada), mudanças de status e de sala. O ativo "MONITOR DE VÍDEO 24" (EVIDÊNCIA)" foi criado só para mostrar o cadastro e a inativação.
- Os prints foram tirados com o Chrome, entrando pela própria tela de login, com a página inteira visível, para os gráficos serem desenhados por completo.
- **Sistema publicado:** só requisições de leitura (tela de login e redirecionamento para HTTPS).
- Nenhum print ou registro mostra senha, token ou conteúdo de backup.

| Registro | Conteúdo |
|---|---|
| [api-seguranca-e-backup.md](api-seguranca-e-backup.md) | 21 chamadas reais à API: sem token, bloqueio de login, permissões por papel, validação, backup e restauração, auditoria e HTTPS |
| [testes-automatizados.md](testes-automatizados.md) | Saída dos 63 testes do back-end e histórico do GitHub Actions |

## 1. Fluxo principal no painel web (Web e Projeto Integrador)

| | Print | O que mostra |
|:-:|---|---|
| ✅ | [01-producao-login-https](prints/01-producao-login-https.png) | Tela de login do painel **publicado**, em HTTPS |
| ✅ | [02-web-dashboard](prints/02-web-dashboard.png) | Dashboard do professor: indicadores, gráfico por categoria e histórico |
| ✅ | [03-web-lista-ativos](prints/03-web-lista-ativos.png) | Lista de ativos com busca, filtros e **+ Novo Ativo** |
| ✅ | [04-web-cadastro-ativo](prints/04-web-cadastro-ativo.png) | Formulário de cadastro de ativo |
| ✅ | [05-web-detalhe-qr-historico](prints/05-web-detalhe-qr-historico.png) | Ativo cadastrado com o **QR Code** gerado e o evento "Cadastro do ativo" no histórico |
| ✅ | [06-web-confirmar-inativacao](prints/06-web-confirmar-inativacao.png) | Confirmação de inativação |
| ✅ | [07-web-ativo-inativado-historico](prints/07-web-ativo-inativado-historico.png) | Ativo inativado (não excluído), com "Inativação do ativo" no histórico |
| ✅ | [08-web-manutencao](prints/08-web-manutencao.png) | Cadastro de ordem de manutenção |
| ✅ | [09-web-detalhe-ordem](prints/09-web-detalhe-ordem.png) | Ordem de manutenção registrada, em andamento |
| ✅ | [10-web-relatorios](prints/10-web-relatorios.png) | Relatórios com indicadores e filtros de exportação |
| ✅ | [11-web-perfis](prints/11-web-perfis.png) | Gerenciamento de perfis (professor) |

## 2. Segurança (Cibersegurança)

| | Evidência | O que mostra |
|:-:|---|---|
| ✅ | [testes-automatizados.md](testes-automatizados.md) | 63 testes passando e CI verde no GitHub Actions |
| ✅ | [21-login-bloqueado](prints/21-login-bloqueado.png) | Bloqueio após 5 senhas erradas, com contagem regressiva |
| ✅ | [22-aluno-lista-sem-cadastro](prints/22-aluno-lista-sem-cadastro.png) | Aluno: menu só com consulta e lista sem **+ Novo Ativo** |
| ✅ | [22b-aluno-detalhe-somente-leitura](prints/22b-aluno-detalhe-somente-leitura.png) | Aluno: detalhe do ativo sem **Inativar** nem **Atualizar** |
| ✅ | [22c](prints/22c-aluno-rota-backup-redirecionada.png) e [22d](prints/22d-aluno-rota-manutencao-redirecionada.png) | Aluno abrindo `/backups` e `/manutencao` é levado ao Dashboard |
| ✅ | [api-seguranca-e-backup.md §1, §4](api-seguranca-e-backup.md) | API responde `401` sem token e `403` fora do papel, mesmo sem passar pelo painel |
| ✅ | [api-seguranca-e-backup.md §5](api-seguranca-e-backup.md) | Validação: custo negativo e status inexistente recusados com `400` |
| ✅ | [api-seguranca-e-backup.md §8](api-seguranca-e-backup.md) | HTTP redirecionado para HTTPS na API e no painel publicados |
| ✅ | [26-web-auditoria](prints/26-web-auditoria.png) | Auditoria com logins, restauração e falha de cadastro registrados |

## 3. Backup e restauração

| | Evidência | O que mostra |
|:-:|---|---|
| ✅ | [30-web-backup](prints/30-web-backup.png) | Tela de backup (professor) |
| ✅ | [api-seguranca-e-backup.md §6](api-seguranca-e-backup.md) | Backup gerado → dado alterado → restauração recusada sem confirmação → restaurada com confirmação → **dado de volta ao valor do backup** |
| ✅ | [api-seguranca-e-backup.md §7](api-seguranca-e-backup.md) | Restauração registrada na auditoria |

## 4. App Android e Realidade Aumentada — *a equipe precisa fazer*

Estes prints dependem do celular. Salve em `prints/` com o nome indicado.

| | Print | O que mostrar |
|:-:|---|---|
| ☐ | `40-app-login.png` | Tela de login do app |
| ☐ | `41-app-leitura-qr.png` | App lendo o QR e mostrando o ativo correto |
| ☐ | `42-ra-modelo-3d.png` | Modelo 3D com as etiquetas tipo, status, patrimônio e sala sobre a câmera |
| ☐ | `43-ra-sem-modelo.png` | Ativo de um tipo sem modelo: dados no painel sobre a câmera |
| ☐ | `44-app-digitar-codigo.png` | Consulta convencional pelo **Digitar código** |
| ☐ | `45-app-abrir-chamado.png` | Chamado aberto pelo app |
| ☐ | `46-web-historico-do-app.png` | No painel, a ação feita pelo app aparecendo no histórico |

**Registro do teste no dispositivo** (preencher):

| Item | Resultado |
|---|---|
| Aparelho e versão do Android | |
| Versão do app (APK) | |
| Data do teste | |
| Leitura do QR | ☐ funcionou ☐ falhou |
| Modelo 3D e etiquetas | ☐ funcionou ☐ falhou |
| Digitar código | ☐ funcionou ☐ falhou |
| Observações | |

## 5. Gestão do projeto — *a equipe precisa fazer*

| | Arquivo ou link | O que mostrar |
|:-:|---|---|
| ☐ | `50-kanban.png` + link do quadro | Quadro Kanban com tarefas, responsáveis e prazos |
| ☐ | `51-cronograma.png` | Cronograma das etapas E1 a E5 |
| ☐ | `52-riscos.png` | Registro dos riscos do projeto e das decisões tomadas |
| ☐ | link | Vídeo do pitch (3 min 36 s) |
| ☐ | link | Vídeo curto de contingência com a demonstração do fluxo |
