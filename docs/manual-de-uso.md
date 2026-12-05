# Manual de uso — Easy Asset

Guia rápido para quem usa o sistema no dia a dia. Para instalar e configurar, veja o README de cada repositório.

- **Painel web:** <https://projeto-integrador-frontend-beryl.vercel.app/>
- **App Android:** APK nas releases do [repositório Mobile](https://github.com/MiguelSantos1910/ProjetoIntegrador_Mobile/releases)

A mesma conta vale no painel e no app.

## O que cada papel pode fazer

| Papel | Quem é | O que pode fazer |
|---|---|---|
| **Professor** | Gestor do laboratório | Tudo: ativos, manutenção, relatórios, usuários, auditoria e backup |
| **Suporte** | Quem conserta e movimenta | Cadastrar, editar e inativar ativos, abrir e atender chamados, mudar ativo de sala, relatórios |
| **Aluno** | Quem usa o laboratório | Só consultar: ativos, histórico, chamados e salas |

Os botões que o seu papel não permite usar não aparecem.

---

## Painel web

### Entrar e criar conta
1. Abra o painel e entre com **usuário** e **senha**.
2. Para criar uma conta, clique em **Cadastre-se**. Toda conta nova é **aluno**; o professor muda o papel em **Perfis**.
3. Depois de **5 senhas erradas**, o login fica bloqueado por **3 minutos**. A tela mostra o tempo restante.

### Dashboard
Mostra o total de ativos, quantos estão disponíveis, em manutenção, inativos e devolvidos, o gráfico por categoria e o histórico de movimentações. O botão **Exportar PDF** gera o histórico em PDF.

### Cadastrar um ativo *(professor e suporte)*
1. Abra **Ativos** e clique em **+ Novo Ativo**.
2. Preencha tipo, descrição, número de patrimônio (opcional) e sala.
3. Clique em **Cadastrar**. O sistema gera o **QR Code** do ativo, que não muda depois.

### Etiquetar o equipamento
1. Em **Ativos**, abra o ativo.
2. O **QR Code do Ativo** aparece na tela de detalhe.
3. Imprima a página (Ctrl+P) ou salve a imagem do QR e cole a etiqueta no equipamento.

### Consultar, editar e inativar
- **Buscar:** em **Ativos**, pesquise por nome, patrimônio, tipo, sala ou código do QR e use os filtros de tipo, sala e status. Os inativos ficam ocultos até você filtrar por status.
- **Ver o histórico:** abra o ativo. A tela mostra cada movimentação com quem fez e quando.
- **Editar** *(professor e suporte)*: na tela do ativo, altere os dados e clique em **Atualizar**.
- **Inativar** *(professor e suporte)*: clique em **Inativar Ativo** e confirme. O ativo **não é apagado**: o histórico continua, e ele pode ser reativado mudando o status na edição.
- **Exportar:** na lista de ativos, **Exportar PDF** gera a lista em PDF.

### Manutenção *(professor e suporte)*
1. Abra **Manutenção**, preencha o formulário (ativo, tipo de manutenção, prioridade, responsável técnico, descrição do problema e custo estimado) e clique em **Cadastrar**.
2. Na lista, abra a ordem para ver dados, datas e o **histórico da ordem**.
3. Para desistir de uma ordem, clique em **Cancelar Ordem**. Ela continua no histórico com o status **Cancelada**.

Iniciar e concluir o atendimento é feito pelo **app**, no local do equipamento (veja abaixo).

### Relatórios *(professor e suporte)*
Indicadores e gráficos de ativos, ordens e usuários, com filtros. Use **Filtros de Exportação** para gerar o PDF só com o que interessa.

### Perfis e auditoria *(professor)*
- **Perfis:** lista de usuários. Aqui o professor muda o papel, edita nome e e-mail, desativa contas e redefine senhas.
- **Auditoria:** registros de cadastro, login, falha, bloqueio, logout, mudança de papel e backup, com filtros por usuário e evento.

### Backup *(professor)*
1. Abra **Backup** e clique em **Gerar backup agora**.
2. Para guardar uma cópia fora do servidor, clique em **Baixar**. O arquivo contém os hashes de senha de todos os usuários: guarde-o em local privado.
3. Para voltar o sistema a uma data anterior, clique em **Restaurar** no backup desejado e confirme. Antes de restaurar, o sistema salva o estado atual automaticamente. No fim, a sessão é encerrada e é preciso entrar de novo.

### Configurações
Trocar a própria senha (todos os papéis, informando a senha atual) e preferências da interface. Para sair, use **Sair**, no menu lateral.

---

## App Android

### Instalar
1. Baixe o **`app-arm64-v8a-release.apk`** na release do repositório Mobile. Para celulares Android antigos, de 32 bits, use o `app-armeabi-v7a-release.apk`.
2. Abra o arquivo no celular e permita a instalação de fonte desconhecida **só para ele**.
3. Na primeira leitura de QR, permita o uso da **câmera**.

### Entrar
Use o mesmo usuário e senha do painel. Se a sessão expirar, o app volta para a tela de login. A sessão não fica salva: ao fechar o app, é preciso entrar de novo.

### Início
Resumo dos ativos por status, gráficos, últimas movimentações e os chamados em aberto. Toque em **atualizar** no topo, ou puxe a tela para baixo, para recarregar.

### Escanear o QR do ativo
1. Toque em **Escanear QR** e aponte a câmera para a etiqueta. A leitura é automática.
2. O app mostra o ativo:
   - **Gabinete e teclado:** aparece o **modelo 3D** sobre a câmera, com as etiquetas **tipo**, **status**, **patrimônio** e **sala** presas a ele. Arraste para girar, use a pinça para dar zoom e toque em ⤢ para ver em tela cheia.
   - **Demais tipos:** os dados aparecem no painel inferior, sobre a câmera.
3. Ações no resultado:
   - **Abrir chamado** *(professor e suporte)*: abre um chamado de manutenção já com o ativo escolhido.
   - **Ler outro:** volta à leitura.
4. **Se a câmera não funcionar** ou o QR estiver danificado, toque em **Digitar código** e informe o código do ativo, que aparece no detalhe do ativo no painel web.

Usar lanterna e trocar de câmera ficam no topo da tela.

### Ativos
Lista com busca por nome, patrimônio, tipo, sala ou código do QR, e filtro por status. Toque no ativo para ver os detalhes.

### Chamados *(abrir: professor e suporte)*
- **Abrir chamado:** escolha o ativo, descreva o problema e informe responsável e custo estimado. Marque **"Em manutenção"** para mudar também o status do ativo.
- **Acompanhar chamado:** lista com filtros (abertos, por status ou todos) e busca.
- **Detalhe do chamado:** dados, datas e histórico. Professor e suporte podem **iniciar o atendimento**, **concluir** (com a opção de devolver o ativo ao uso) ou **cancelar**.

### Localizar ativo
Busque um ativo para ver **em que sala ele está**, ou toque numa sala para ver os ativos dela. Professor e suporte podem **mover o ativo de sala**; a mudança vai para o histórico.

### Configurações
Ver o perfil, trocar a própria senha, conferir o servidor em uso (**Testar conexão**) e **Sair da conta**.

---

## Problemas comuns

| Problema | O que fazer |
|---|---|
| "Usuário e/ou senha incorreto(s)" | Confira usuário e senha. O usuário é sempre em minúsculas no app |
| Login bloqueado | Espere os 3 minutos mostrados na tela |
| "QR Code não reconhecido" | O QR não é de um ativo do Easy Asset. Use **Digitar código** |
| "Ativo não encontrado" | O código não está cadastrado. Confira no painel web |
| O app não conecta | Em **Configurações**, toque em **Testar conexão**. Confira a internet do celular |
| Um botão não aparece | O seu papel não tem permissão para essa ação |
