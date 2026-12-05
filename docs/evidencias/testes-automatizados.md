# Evidência — testes automatizados e integração contínua

Gerado em **05/12/2026 10:03**.

## 1. Testes do back-end (`python manage.py test -v 2`)

Código idêntico ao da `main` do repositório Backend (commit `6bd855e`).

```text
Found 63 test(s).
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying ativos.0001_initial... OK
  Applying ativos.0002_alter_ativo_status_alter_historicomovimentacao_ativo_and_more... OK
  Applying ativos.0003_historico_reativacao_retorno... OK
  Applying ativos.0004_historico_mudanca_sala... OK
  Applying ativos.0005_patrimonio_vazio_para_nulo... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying contas.0001_initial... OK
  Applying contas.0002_alter_perfil_papel... OK
  Applying contas.0003_logconta... OK
  Applying contas.0004_tentativalogin... OK
  Applying contas.0005_alter_logconta_tipo_evento... OK
  Applying contas.0006_alter_logconta_tipo_evento... OK
  Applying contas.0007_alter_logconta_tipo_evento... OK
  Applying contas.0008_logconta_eventos_backup... OK
  Applying contas.0009_logconta_backup_baixado... OK
  Applying contas.0010_logconta_eventos_administracao... OK
  Applying ordens_manutencao.0001_initial... OK
  Applying ordens_manutencao.0002_logoredemmanutencao... OK
  Applying ordens_manutencao.0003_logordemmanutencao_delete_logoredemmanutencao... OK
  Applying sessions.0001_initial... OK
  Applying token_blacklist.0001_initial... OK
  Applying token_blacklist.0002_outstandingtoken_jti_hex... OK
  Applying token_blacklist.0003_auto_20171017_2007... OK
  Applying token_blacklist.0004_auto_20171017_2013... OK
  Applying token_blacklist.0005_remove_outstandingtoken_jti... OK
  Applying token_blacklist.0006_auto_20171017_2113... OK
  Applying token_blacklist.0007_auto_20171017_2214... OK
  Applying token_blacklist.0008_migrate_to_bigautofield... OK
  Applying token_blacklist.0010_fix_migrate_to_bigautofield... OK
  Applying token_blacklist.0011_linearizes_history... OK
  Applying token_blacklist.0012_alter_outstandingtoken_user... OK
  Applying token_blacklist.0013_alter_blacklistedtoken_options_and_more...test_listar_ativos_exige_autenticacao (ativos.tests.AtivoAPITestCase.test_listar_ativos_exige_autenticacao) ... /home/guest/Documentos/gerenciamento_ativos/ProjetoIntegrador_Frontend/ProjetoIntegrador_Backend/venv/lib/python3.11/site-packages/django/core/handlers/base.py:61: UserWarning: No directory at: /home/guest/Documentos/gerenciamento_ativos/ProjetoIntegrador_Frontend/ProjetoIntegrador_Backend/staticfiles/
test_professor_cadastra_ativo (ativos.tests.AtivoAPITestCase.test_professor_cadastra_ativo) ... ok
test_coordenadas_fora_do_intervalo (ativos.tests.AtivoRevisaoBackTestCase.test_coordenadas_fora_do_intervalo) ... ok
test_mudanca_de_sala_gera_evento (ativos.tests.AtivoRevisaoBackTestCase.test_mudanca_de_sala_gera_evento) ... ok
test_patrimonio_repetido_recusado_com_400 (ativos.tests.AtivoRevisaoBackTestCase.test_patrimonio_repetido_recusado_com_400) ... ok
test_varios_ativos_sem_patrimonio (ativos.tests.AtivoRevisaoBackTestCase.test_varios_ativos_sem_patrimonio) ... ok
test_eventos_por_transicao (ativos.tests.HistoricoMudancaStatusTestCase.test_eventos_por_transicao) ... ok
test_reativacao_informa_o_novo_status (ativos.tests.HistoricoMudancaStatusTestCase.test_reativacao_informa_o_novo_status) ... ok
test_sem_mudanca_de_status_nao_gera_evento (ativos.tests.HistoricoMudancaStatusTestCase.test_sem_mudanca_de_status_nao_gera_evento) ... ok
test_aluno_consulta_mas_nao_altera (ativos.tests.PermissoesAtivosTestCase.test_aluno_consulta_mas_nao_altera) ... ok
test_ativo_nao_pode_ser_excluido (ativos.tests.PermissoesAtivosTestCase.test_ativo_nao_pode_ser_excluido) ... ok
test_busca_pelo_codigo_qr (ativos.tests.PermissoesAtivosTestCase.test_busca_pelo_codigo_qr) ... ok
test_historico_nao_pode_ser_criado_editado_ou_apagado (ativos.tests.PermissoesAtivosTestCase.test_historico_nao_pode_ser_criado_editado_ou_apagado) ... ok
test_evento_sem_usuario_aparece_como_nao_identificado (contas.tests.AdministracaoContasTestCase.test_evento_sem_usuario_aparece_como_nao_identificado) ... ok
test_exclusao_gera_log (contas.tests.AdministracaoContasTestCase.test_exclusao_gera_log) ... ok
test_mudanca_de_papel_e_desativacao_geram_log (contas.tests.AdministracaoContasTestCase.test_mudanca_de_papel_e_desativacao_geram_log) ... ok
test_professor_nao_administra_superusuario (contas.tests.AdministracaoContasTestCase.test_professor_nao_administra_superusuario) ... ok
test_professor_nao_rebaixa_a_si_mesmo (contas.tests.AdministracaoContasTestCase.test_professor_nao_rebaixa_a_si_mesmo) ... ok
test_professor_redefine_senha_de_aluno (contas.tests.AdministracaoContasTestCase.test_professor_redefine_senha_de_aluno) ... ok
test_propria_senha_exige_senha_atual (contas.tests.AdministracaoContasTestCase.test_propria_senha_exige_senha_atual) ... ok
test_troca_de_senha_encerra_sessoes (contas.tests.AdministracaoContasTestCase.test_troca_de_senha_encerra_sessoes) ... ok
test_cadastro_publico_cria_aluno (contas.tests.CadastroTestCase.test_cadastro_publico_cria_aluno) ... ok
test_cadastro_publico_nao_escolhe_papel (contas.tests.CadastroTestCase.test_cadastro_publico_nao_escolhe_papel) ... ok
test_senha_fraca_recusada (contas.tests.CadastroTestCase.test_senha_fraca_recusada) ... ok
test_tentativas_antigas_sao_removidas_na_proxima_falha (contas.tests.LimpezaTentativasTestCase.test_tentativas_antigas_sao_removidas_na_proxima_falha) ... ok
test_usuario_criado_aparece_na_lista (contas.tests.ListaUsuariosAtualizadaTestCase.test_usuario_criado_aparece_na_lista) ... ok
test_bloqueio_na_quinta_tentativa (contas.tests.LoginTestCase.test_bloqueio_na_quinta_tentativa) ... ok
test_log_nao_grava_a_senha (contas.tests.LoginTestCase.test_log_nao_grava_a_senha) ... ok
test_login_correto_retorna_tokens_e_grava_log (contas.tests.LoginTestCase.test_login_correto_retorna_tokens_e_grava_log) ... ok
test_rotas_protegidas_exigem_token (contas.tests.LoginTestCase.test_rotas_protegidas_exigem_token) ... ok
test_senha_errada_retorna_401_e_grava_falha (contas.tests.LoginTestCase.test_senha_errada_retorna_401_e_grava_falha) ... ok
test_logout_invalida_o_refresh_token (contas.tests.LogoutTestCase.test_logout_invalida_o_refresh_token) ... ok
test_aluno_e_suporte_veem_so_a_propria_conta (contas.tests.PermissoesContasTestCase.test_aluno_e_suporte_veem_so_a_propria_conta) ... ok
test_aluno_nao_se_promove_a_professor (contas.tests.PermissoesContasTestCase.test_aluno_nao_se_promove_a_professor) ... ok
test_auditoria_somente_professor (contas.tests.PermissoesContasTestCase.test_auditoria_somente_professor) ... ok
test_logs_nao_podem_ser_alterados (contas.tests.PermissoesContasTestCase.test_logs_nao_podem_ser_alterados) ... ok
test_nao_troca_senha_de_outro_usuario (contas.tests.PermissoesContasTestCase.test_nao_troca_senha_de_outro_usuario) ... ok
test_troca_a_propria_senha (contas.tests.PermissoesContasTestCase.test_troca_a_propria_senha) ... ok
test_aluno_consulta_ordens (ordens_manutencao.tests.OrdemManutencaoTestCase.test_aluno_consulta_ordens) ... ok
test_aluno_nao_abre_ordem (ordens_manutencao.tests.OrdemManutencaoTestCase.test_aluno_nao_abre_ordem) ... ok
test_cancelar_ordem_mantem_o_registro (ordens_manutencao.tests.OrdemManutencaoTestCase.test_cancelar_ordem_mantem_o_registro) ... ok
test_logs_da_ordem_sao_somente_leitura (ordens_manutencao.tests.OrdemManutencaoTestCase.test_logs_da_ordem_sao_somente_leitura) ... ok
test_mudanca_de_status_gera_log_e_data_de_conclusao (ordens_manutencao.tests.OrdemManutencaoTestCase.test_mudanca_de_status_gera_log_e_data_de_conclusao) ... ok
test_ninguem_exclui_ordem (ordens_manutencao.tests.OrdemManutencaoTestCase.test_ninguem_exclui_ordem) ... ok
test_status_invalido_recusado (ordens_manutencao.tests.OrdemManutencaoTestCase.test_status_invalido_recusado) ... ok
test_suporte_e_professor_abrem_ordem_com_log (ordens_manutencao.tests.OrdemManutencaoTestCase.test_suporte_e_professor_abrem_ordem_com_log) ... ok
test_ativo_da_ordem_nao_muda (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_ativo_da_ordem_nao_muda) ... ok
test_ativo_inativo_recusado (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_ativo_inativo_recusado) ... ok
test_custo_negativo_recusado (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_custo_negativo_recusado) ... ok
test_logs_de_ordem_inexistente_retorna_404 (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_logs_de_ordem_inexistente_retorna_404) ... ok
test_ordem_cancelada_nao_reabre (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_ordem_cancelada_nao_reabre) ... ok
test_ordem_criada_concluida_tem_data_de_conclusao (ordens_manutencao.tests.OrdemRevisaoBackTestCase.test_ordem_criada_concluida_tem_data_de_conclusao) ... ok
test_aluno_e_suporte_nao_baixam (backups.tests.BackupAPITestCase.test_aluno_e_suporte_nao_baixam) ... ok
test_aluno_e_suporte_recebem_403 (backups.tests.BackupAPITestCase.test_aluno_e_suporte_recebem_403) ... ok
test_download_so_de_arquivos_do_sistema (backups.tests.BackupAPITestCase.test_download_so_de_arquivos_do_sistema) ... ok
test_mantem_apenas_os_mais_recentes (backups.tests.BackupAPITestCase.test_mantem_apenas_os_mais_recentes) ... ok
test_nome_invalido_ou_inexistente (backups.tests.BackupAPITestCase.test_nome_invalido_ou_inexistente) ... ok
test_professor_baixa_backup_com_log (backups.tests.BackupAPITestCase.test_professor_baixa_backup_com_log) ... ok
test_professor_gera_e_lista_backup (backups.tests.BackupAPITestCase.test_professor_gera_e_lista_backup) ... ok
test_restauracao_pode_ser_desfeita (backups.tests.BackupAPITestCase.test_restauracao_pode_ser_desfeita) ... ok
test_restaurar_exige_confirmacao (backups.tests.BackupAPITestCase.test_restaurar_exige_confirmacao) ... ok
test_restaurar_volta_ao_estado_do_backup (backups.tests.BackupAPITestCase.test_restaurar_volta_ao_estado_do_backup) ... ok
test_sem_login_recebe_401 (backups.tests.BackupAPITestCase.test_sem_login_recebe_401) ... ok
Ran 63 tests in 35.475s
OK
```

## 2. Integração contínua no GitHub Actions

**ProjetoIntegrador_Backend** — últimas execuções:

| Data | Workflow | Branch | Evento | Resultado |
|---|---|---|---|---|
| 2026-11-20 | Testes do back-end | `main` | push | ✅ sucesso |
| 2026-11-20 | Testes do back-end | `docs/seguranca-publicacao` | pull_request | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `main` | push | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `fix/lista-usuarios-cache` | pull_request | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `main` | push | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `docs/deploy-caminho-python` | pull_request | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `main` | push | ✅ sucesso |
| 2026-11-08 | Testes do back-end | `chore/deploy-pythonanywhere` | pull_request | ✅ sucesso |

**ProjetoIntegrador_Frontend** — últimas execuções:

| Data | Workflow | Branch | Evento | Resultado |
|---|---|---|---|---|
| 2026-12-05 | Build do painel web | `main` | push | ✅ sucesso |
| 2026-12-05 | Build do painel web | `docs/relatorio-manual` | pull_request | ✅ sucesso |
| 2026-11-20 | Build do painel web | `main` | push | ✅ sucesso |
| 2026-11-20 | Build do painel web | `docs/readme-atualizado` | pull_request | ✅ sucesso |
| 2026-11-08 | Build do painel web | `main` | push | ✅ sucesso |
| 2026-11-08 | Build do painel web | `chore/deploy-vercel` | pull_request | ✅ sucesso |
| 2026-11-08 | Build do painel web | `main` | push | ✅ sucesso |
| 2026-11-08 | Build do painel web | `main` | push | ✅ sucesso |

