# Evidências

Prints e registros que comprovam os critérios do plano de ensino. Salve cada imagem nesta pasta com o nome indicado e marque o item como feito.

Use os dados fictícios de demonstração e **não mostre senhas, tokens nem o conteúdo de arquivos de backup** nos prints.

## 1. Fluxo principal (Projeto Integrador, Web e Mobile)

| Feito | Arquivo | O que mostrar |
|:-:|---|---|
| ☐ | `01-web-cadastro-ativo.png` | Formulário de cadastro de ativo preenchido no painel |
| ☐ | `02-web-detalhe-qr.png` | Detalhe do ativo com o QR Code gerado |
| ☐ | `03-web-inativar.png` | Confirmação de inativação e o ativo com status "Inativo" |
| ☐ | `04-app-login.png` | Tela de login do app |
| ☐ | `05-app-leitura-qr.png` | App lendo o QR e mostrando o ativo correto |
| ☐ | `06-app-abrir-chamado.png` | Chamado aberto pelo app |
| ☐ | `07-web-historico.png` | Histórico do ativo no painel com a movimentação ou ordem registrada |

## 2. Realidade Aumentada (teste em dispositivo)

| Feito | Arquivo | O que mostrar |
|:-:|---|---|
| ☐ | `10-ra-modelo-3d.png` | Modelo 3D com as etiquetas tipo, status, patrimônio e sala sobre a câmera |
| ☐ | `11-ra-tela-cheia.png` | Modelo em tela cheia |
| ☐ | `12-ra-sem-modelo.png` | Ativo de um tipo sem modelo: dados no painel sobre a câmera |
| ☐ | `13-ra-digitar-codigo.png` | Consulta convencional pelo **Digitar código** (alternativa quando a RA falha) |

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

## 3. Segurança (Cibersegurança)

| Feito | Arquivo | O que mostrar |
|:-:|---|---|
| ☐ | `20-testes-automatizados.png` | Saída de `python manage.py test` com os 63 testes passando, ou a execução verde no GitHub Actions |
| ☐ | `21-login-bloqueado.png` | Tela de bloqueio após 5 senhas erradas |
| ☐ | `22-aluno-sem-permissao.png` | Aluno sem os botões de cadastro e edição, ou resposta `403` da API |
| ☐ | `23-sem-token-401.png` | Chamada à API sem token recebendo `401` |
| ☐ | `24-validacao-entrada.png` | Dado inválido recusado (ex.: custo negativo), com a mensagem de erro |
| ☐ | `25-https.png` | Endereço `http://` redirecionando para `https://` |
| ☐ | `26-auditoria.png` | Tela de auditoria com login, falha, bloqueio e logout registrados |

## 4. Backup e restauração

O roteiro completo está em [`docs/backup.md`](https://github.com/MiguelSantos1910/ProjetoIntegrador_Backend/blob/main/docs/backup.md) do back-end.

| Feito | Arquivo | O que mostrar |
|:-:|---|---|
| ☐ | `30-backup-gerado.png` | Backup gerado na tela **Backup** |
| ☐ | `31-alteracao-antes-restaurar.png` | Um dado alterado depois do backup |
| ☐ | `32-restauracao.png` | Confirmação da restauração |
| ☐ | `33-dado-restaurado.png` | O dado de volta ao estado do backup |
| ☐ | `34-auditoria-backup.png` | Geração, download e restauração registrados na auditoria |

## 5. Gestão do projeto

| Feito | Arquivo ou link | O que mostrar |
|:-:|---|---|
| ☐ | `40-kanban.png` + link do quadro | Quadro Kanban com tarefas, responsáveis e prazos |
| ☐ | `41-cronograma.png` | Cronograma das etapas E1 a E5 |
| ☐ | `42-riscos.png` | Registro dos riscos do projeto e das decisões tomadas |
| ☐ | link | Vídeo do pitch (3 min 36 s) |
| ☐ | link | Vídeo curto de contingência com a demonstração do fluxo |
