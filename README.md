# Git e GitHub: Primeiros Passos

Tutorial introdutório sobre Git, GitHub e controle de versão.

## Índice

- [1. Configurando o Git](#1-configurando-o-git)
  - [1.1. Verificar a versão do Git instalada](#11-verificar-a-versão-do-git-instalada)
  - [1.2. Configurar seu perfil no Git](#12-configure-seu-perfil-do-git)
  - [1.3. Configurar as cores de saída do Git](#13-configure-a-cor-de-saída-da-interface-do-usuário)
  - [1.4. Configurar o editor de texto](#14-configure-o-code-editor)
  - [1.5. Consultar as opções de configuração](#15-reveja-todas-as-opções-de-configuração)
- [2. Trabalhando com um Repositório Local](#2-trabalhando-com-um-repositório-local)
  - [2.1. Inicializando um Repositório Git Local](#21-inicializando-um-repositório-git-local)
- [3. Criar um novo repositório na linha de comando](#3-criar-um-novo-repositório-na-linha-de-comando)
  - [3.1. Listar os remotes criados e validar sua URL](#31-listar-os-remotes-criados-e-validar-sua-url)
- [4. Comandos básicos do Git](#4-comandos-básicos-do-git)
  - [4.1. start .](#41-start-)
  - [4.2. git status](#42-git-status)
  - [4.3. git log](#43-git-log)
  - [4.4. git show](#44-git-show)
  - [4.5. git add](#45-git-add)
  - [4.6. git commit](#46-git-commit)
  - [4.7. git diff](#47-git-diff)
  - [4.8. git help](#48-git-help)
  - [4.9. git clone](#49-git-clone)
- [5. Estado dos arquivos](#5-estado-dos-arquivos)
- [6. Ignorar arquivos (.gitignore)](#6-ignorar-arquivos-gitignore)
- [7. Tags](#7-tags)
  - [7.1. Criando uma Tag Anotada](#71-criando-uma-tag-anotada)
  - [7.2. Criando uma Tag em um Commit Anterior](#72-criando-uma-tag-em-um-commit-anterior)
  - [7.3. Listando as Tags](#73-listando-as-tags)
  - [7.4. Exibindo as Informações de uma Tag](#74-exibindo-as-informações-de-uma-tag)
  - [7.5. Enviando Tags para o Repositório Remoto](#75-enviando-tags-para-o-repositório-remoto)
  - [7.6. Excluindo uma Tag](#76-excluindo-uma-tag)
- [8. Branches](#8-branches)
  - [8.1. Listando os Branches](#81-listando-os-branches)
  - [8.2. Criando um Novo Branch](#82-criando-um-novo-branch)
  - [8.3. Alternando entre Branches](#83-alternando-entre-branches)
  - [8.4. Excluindo um Branch](#84-excluindo-um-branch)
  - [8.5. Visualizando a Organização dos Branches](#85-visualizando-a-organização-dos-branches)
- [9. Merge](#9-merge)
- [X. Observações](#x-observações)
- [Referências](#referências)

## 1. Configurando o Git

### 1.1. Verificar a versão do Git instalada

```bash
git --version
```

![Saída de `git --version` no terminal](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/4d425bfe-d882-4ce0-bbdc-25502103c251)

**Atualização do Git:** no Windows, usando o Git Bash, execute:

```bash
git update-git-for-windows
```

No Linux, use o comando correspondente à sua distribuição. No Ubuntu ou Debian, por exemplo, execute:

```bash
sudo apt update
sudo apt install git
```

### 1.2. Configurar seu perfil no Git

```bash
# Configura o Git com seu nome
git config --global user.name "<Your-Full-Name>"
```

```bash
# Exemplo
git config --global user.name "Robert Oppenheimer"
```

```bash
# Configura o Git com seu e-mail
git config --global user.email "<your-email-address>"
```

```bash
# Exemplo
git config --global user.email "robert@oppenheimer.com"
```

### 1.3. Configurar as cores de saída do Git

```bash
# Garante que a saída do Git esteja colorida
git config --global color.ui auto
```

### 1.4. Configurar o editor de texto

```bash
# Associar o VSCode com o Git
git config --global core.editor "code --wait"
```

### 1.5. Consultar as opções de configuração

```bash
# Lista todas as propriedades de configuração
git config --list
```

![Exemplo da saída de `git config --list`](https://github.com/user-attachments/assets/98e03911-3fd8-44cc-9e8c-f4b9fdd110e0)

## 2. Trabalhando com um Repositório Local

O Git é um sistema distribuído de controle de versão. Ele registra o histórico de alterações de um projeto e permite trabalhar com branches. Muitas operações locais, como consultar o histórico e criar commits, funcionam sem internet. A internet é necessária para trocar dados com um repositório remoto, como um repositório hospedado no GitHub.

### 2.1. Inicializando um Repositório Git Local

1. Em sua máquina local, crie uma nova pasta vazia.
2. Clique com o botão direito dentro da pasta e selecione **Git Bash Here** nas opções.

![Menu de contexto do Windows com a opção Git Bash Here](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/a3a8fb58-8a6c-4df0-8a44-b1dc96a20909)

## 3. Criar um novo repositório na linha de comando

```bash
# Criar o arquivo README.md com cabeçalho "# Teste"
echo "# Teste" >> README.md

# Inicializa um novo repositório Git no diretório atual
git init

# Adiciona o arquivo README.md a "Staging Area" para ser preparado para o commit
git add README.md

# Realiza o commit com uma mensagem de commit "first commit"
git commit -m "first commit"

# Renomeia a branch padrão de "master" para "main"
git branch -M main

# Adiciona um repositório remoto chamado "origin" com o URL fornecido
git remote add origin https://github.com/elias-kento/teste.git

# Envia as mudanças do repositório local para o repositório remoto "origin" na branch "main"
git push -u origin main
```

> :warning: **Observação:** Caso o comando `git init` seja executado em um diretório que já é um repositório Git, o repositório será **reinicializado**. Os arquivos, commits e o histórico existente são preservados. Na prática, raramente é necessário reinicializar manualmente um repositório. Isso pode ocorrer, por exemplo, em scripts automatizados ou para recriar alguns arquivos internos do Git.

### 3.1. Listar os remotes criados e validar sua URL

```bash
git remote
git remote get-url origin
```

![Saída dos comandos `git remote` e `git remote get-url origin`](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/80ad1795-b51d-4d05-aff3-83c9b901af06)

## 4. Comandos básicos do Git
![Resumo visual dos comandos básicos apresentados nesta seção](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/1c5ff94b-0623-4047-aecd-9792eab3240b)

### 4.1. `start .`

No Git Bash para Windows, `start .` abre a pasta atual no Explorador de Arquivos.

![Pasta atual aberta no Explorador de Arquivos pelo comando `start .`](https://github.com/user-attachments/assets/aa4dc128-0abb-49f8-85c3-fc0b388fa4c0)

### 4.2. git status

Este comando mostra o **estado atual** do seu repositório Git, incluindo arquivos modificados, arquivos prontos para serem commitados e outras informações relevantes.

```bash
git status
```

![Exemplo da saída de `git status`](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/90bab51a-8b7a-497c-91b5-8b1527633c90)

### 4.3. git log

O comando `git log` é utilizado para **exibir o histórico de commits** de um repositório. Ele fornece uma lista dos commits anteriores, mostrando informações como o hash do commit, autor, data, e a mensagem do commit.

```bash
# Mostra o histórico de commits de forma padrão
git log

# Exibe o histórico de commits em uma linha por commit, mostrando um resumo compacto
git log --oneline

# Mostra o patch, isto é, as alterações introduzidas por cada commit (mesmo que --patch)
git log -p

# Filtra os commits pelo nome ou e-mail do autor
git log --author="<nome-ou-email>"

# Mostra um resumo das alterações de cada commit, incluindo os arquivos modificados
# e a quantidade de linhas adicionadas e removidas
git log --stat
```

![Exemplo da saída do comando `git log`](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/a1fd2783-3a9b-4b2d-b40d-aff2f8f4b6b3)

> :warning: `git log`: Ideal para revisar o histórico de commits, entender a sequência de mudanças ao longo do tempo e buscar commits específicos com base em critérios como autor, data, ou mensagens de commit. É uma ferramenta de navegação no histórico do repositório.

- Comparação entre `git log` e `git log --oneline`:

![Comparação entre as saídas de `git log` e `git log --oneline`](https://github.com/user-attachments/assets/6d1d5edf-8a09-410a-a21b-df4829c7bf68)

- Exemplo de uso do comando `git log --stat`:

![Exemplo da saída de `git log --stat`](https://github.com/user-attachments/assets/a450d83e-7989-4574-a8a3-29c0fc61f2dd)

- Exemplo de uso do comando `git log -p`:

![Exemplo de patch exibido por `git log -p`](https://github.com/user-attachments/assets/40a933aa-6044-476f-a774-2cae71cbd162)

#### Entendendo a saída do comando `git log -p`

O comando `git log -p` mostra o histórico de commits do repositório e o **patch** associado a cada um deles. Um patch apresenta as diferenças entre a versão anterior e a nova versão dos arquivos modificados pelo commit.

Na figura, a área destacada pelo retângulo roxo corresponde ao patch do commit cuja mensagem é: `Center content on page`

Esse commit modificou o arquivo `css/app.css`.

#### A) Identificação do arquivo comparado

```text
diff --git a/css/app.css b/css/app.css
```

Essa linha indica que o Git está comparando duas versões do arquivo `css/app.css`.

Por convenção:

- `a/css/app.css` representa a versão anterior do arquivo;
- `b/css/app.css` representa a nova versão do arquivo.

As letras `a` e `b` não fazem parte do nome original do arquivo. Elas são prefixos utilizados pelo Git para diferenciar as duas versões.

#### B) Identificadores das versões do arquivo

```text
index 07c36fa..3cbd0b8 100644
```

Os valores `07c36fa` e `3cbd0b8` são identificadores abreviados (hash) das versões do conteúdo do arquivo:

- `07c36fa`: é o hash do **conteúdo do arquivo** `css/app.css` **antes** do commit (como ele estava no commit anterior).
- `3cbd0b8`: é o hash do **conteúdo do arquivo** `css/app.css` **depois** do commit.
- `100644`: é o modo/permissão do arquivo (arquivo normal, não executável).

#### C) Arquivo anterior e arquivo posterior

```text
--- a/css/app.css
+++ b/css/app.css
```

Essas linhas identificam as duas versões utilizadas na comparação:

- `---` identifica a versão anterior;
- `+++` identifica a nova versão.

É importante não confundir esses três sinais com os sinais usados nas linhas individuais do patch. No conteúdo do patch, um único `+` indica uma linha adicionada e um único `-` indica uma linha removida.

#### D) Cabeçalho do trecho alterado

```text
@@ -38,6 +38,11 @@
```

Essa linha é chamada de **cabeçalho do trecho** ou **cabeçalho do bloco de alterações**. Ela informa a localização e a quantidade de linhas apresentadas em cada versão.

- `-38,6`: na versão anterior, o trecho começa na linha 38 e contém 6 linhas;
- `+38,11`: na nova versão, o trecho começa na linha 38 e contém 11 linhas.

O sinal `-` está relacionado à versão anterior, enquanto o sinal `+` está relacionado à nova versão.

#### Numeração das linhas

Na figura, os marcadores coloridos representam a contagem das linhas informada no cabeçalho do trecho:

- os marcadores **amarelos** numeram as 6 linhas da versão anterior;
- os marcadores **verdes** numeram as 11 linhas da nova versão.

As linhas que começam com `+` foram adicionadas pelo commit:

```diff
+.container {
+    margin: auto;
+    max-width: 1300px;
+}
+
```

Essas cinco linhas pertencem apenas à nova versão. Por isso, elas recebem somente a numeração verde.

As linhas que não começam com `+` nem com `-` são chamadas de **linhas de contexto**. Elas não foram modificadas e aparecem apenas para facilitar a compreensão da região em que a alteração ocorreu.

Como as linhas de contexto existem nas duas versões, elas recebem simultaneamente:

- uma numeração amarela, referente à versão anterior;
- uma numeração verde, referente à nova versão.

Neste exemplo, nenhuma linha foi removida. Foram apenas adicionadas cinco linhas. Por isso, o trecho passou de 6 linhas na versão anterior para 11 linhas na nova versão (`11 = 6 + 5`).

#### Resumo dos sinais do patch

| Símbolo | Significado |
|:---:|---|
| `+` | Linha adicionada na nova versão |
| `-` | Linha removida da versão anterior |
| espaço | Linha de contexto, sem alteração |
| `---` | Identificação do arquivo anterior |
| `+++` | Identificação do novo arquivo |
| `@@` | Delimitação do cabeçalho do trecho alterado |

#### Teclas de atalho

O Git utiliza um programa chamado `less` como **paginador** (*pager*) para exibir saídas longas. Enquanto ele estiver aberto, use as teclas abaixo para navegar. Pressione `q` para fechar o paginador e voltar ao prompt.

Principais teclas de navegação do `less`:

- `↑` ou `k` → subir uma linha
- `↓` ou `j` → descer uma linha
- `Page Up` → subir uma página
- `Page Down` → descer uma página
- `Space` → próxima página
- `b` → página anterior
- `g` → ir para o início
- `G` → ir para o final
- `/texto` → pesquisar um texto
- `n` → próxima ocorrência da busca
- `q` → sair do `git log`

### 4.4. git show

O comando `git show` é utilizado para exibir informações detalhadas sobre um objeto do Git, geralmente um commit. Quando executado sem argumentos, ele mostra o **commit mais recente**:

```bash
git show
```

Por padrão, a saída inclui:

- o identificador (hash) do commit;
- o autor;
- a data;
- a mensagem do commit;
- o patch com as alterações realizadas.

![Saída do comando `git show`](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/bc44db11-c09e-47c0-8aa3-ecf4954e9359)

Para inspecionar um commit específico, basta informar seu hash:

```bash
git show <hash-do-commit>
```

Por exemplo:

```bash
git show fdf5493
```

O `git log -p <hash>` e o `git show <hash>` exibem basicamente as mesmas informações. A principal diferença é que o `git log -p <hash>` começa no commit indicado e continua exibindo os commits anteriores, enquanto o `git show <hash>` apresenta somente o commit especificado.

O comando também pode ser combinado com diferentes opções:

```bash
# Mostra um resumo dos arquivos e das linhas alteradas
git show --stat <hash-do-commit>

# Mostra as estatísticas e o patch
git show --stat -p <hash-do-commit>

# Ignora alterações relacionadas apenas a espaços em branco
git show -w <hash-do-commit>
```

>  :warning: `git show` é útil para analisar um único commit. Ele apresenta tanto as informações básicas do commit quanto o conteúdo das alterações realizadas, permitindo uma inspeção detalhada das mudanças.

#### Resumo dos comandos

Os comandos `git status`, `git log` e `git show` permitem observar diferentes aspectos de um repositório Git. Enquanto `git status` apresenta a **situação atual dos arquivos**, `git log` permite **navegar pelo histórico de commits** e `git show` é utilizado principalmente para **inspecionar detalhadamente um commit específico**.

> **Em resumo:**  

> `git status` → presente | `git log` → histórico | `git show` → um commit em detalhe

![Comandos Git](https://github.com/user-attachments/assets/e476d0c2-1763-46bc-b63a-4c0a881fee56)

### 4.5. git add

O comando `git add` é utilizado para adicionar à **Staging Area** as alterações realizadas no **Working Directory**, preparando-as para serem incluídas no próximo commit.

Antes de realizar um commit, é necessário indicar ao Git quais alterações deverão fazer parte dele. Esse processo de adicionar alterações à Staging Area é chamado de **staging**. Uma alteração presente na Staging Area é chamada de **staged**.

Para adicionar um arquivo específico:

```bash
git add new-text-file.txt
```

Também é possível adicionar vários arquivos de uma só vez:

```bash
git add arquivo1.txt arquivo2.txt
```

O ponto (`.`) representa o diretório atual. Dessa forma, o comando abaixo **adiciona à Staging Area todas as alterações do diretório atual e de seus subdiretórios**:

```bash
git add .
```

Já a opção `-A` adiciona todas as alterações existentes no repositório:

```bash
git add -A
```

> **Atenção:** ao utilizar `git add .` ou `git add -A`, podem ser adicionadas à Staging Area alterações que você não pretendia incluir no próximo commit. Por isso, é recomendado utilizar `git status` para verificar quais alterações estão na Staging Area.

#### 4.5.1. Unstage

Caso uma alteração seja adicionada à **Staging Area** por engano, é possível removê-la antes de realizar o commit. Esse processo é chamado de **unstage**.

Se o repositório **já possui pelo menos um commit**, para retirar as alterações de um arquivo da Staging Area, utilize:

```bash
git restore --staged <arquivo>
```

Por exemplo:

```bash
git restore --staged new-text-file.txt
```

Esse comando desfaz o efeito do `git add` sobre a Staging Area, sem apagar as alterações realizadas no arquivo. As alterações permanecem no diretório de trabalho (*working tree*).

No entanto, se o repositório **ainda não possui nenhum commit**, o Git pode sugerir o comando:

```bash
git rm --cached <arquivo>
```

Por exemplo:

```bash
git rm --cached new-text-file.txt
```

Nesse caso, o arquivo é removido da Staging Area, mas **permanece no Working Directory**. Isso ocorre porque ainda não existe um commit anterior (`HEAD`) que possa ser utilizado pelo `git restore --staged` como referência.

> **Dica:** utilize `git status` para verificar o estado dos arquivos. Além de mostrar quais alterações estão na Staging Area, o Git geralmente indica o comando apropriado para realizar o *unstage*.

![unstage](https://github.com/user-attachments/assets/f8dc7416-9ecd-40c6-8053-e104df187213)

### 4.6. git commit

O comando `git commit` registra no histórico as alterações preparadas na *staging area*. Alterações que ainda não foram adicionadas com `git add` não entram nesse commit.

Sem uma opção de mensagem, o Git abre o editor configurado para que você escreva a mensagem do commit:

```bash
git commit
```

![unstage](https://github.com/user-attachments/assets/830ffba6-5ca0-41fe-bb7d-98575e543d96)

Se nenhum editor tiver sido configurado, em muitas instalações o Git abrirá o Vim. Se você voltar ao terminal enquanto o editor estiver aberto, ele parecerá estar travado. Na verdade, o comando `git commit` está aguardando o editor ser encerrado. Depois de escrever a mensagem e sair do editor, o terminal volta a aceitar comandos.

#### Comandos básicos do Vim

No Vim, pressione `i` para começar a editar o texto. Para executar os demais comandos desta lista, pressione `Esc` primeiro, retornando ao modo normal.

- `i` — entra no modo de inserção para escrever ou editar texto.
- `Esc` — sai do modo de inserção e retorna ao modo normal.
- `:w` — salva o arquivo.
- `:q` — fecha o Vim, se não houver alterações não salvas.
- `:wq` — salva o arquivo e fecha o Vim.
- `:q!` — fecha o Vim sem salvar as alterações.
- `x` — apaga o caractere sob o cursor.
- `dd` — apaga a linha atual.
- `u` — desfaz a última alteração.
- `Ctrl+r` — refaz uma alteração desfeita.
- `/palavra` — procura `palavra` no texto; pressione `Enter` para iniciar a busca e `n` para avançar para o próximo resultado.

Para escrever uma mensagem de commit no Vim, pressione `i`, digite a mensagem, pressione `Esc`, digite `:wq` e pressione `Enter`. O editor será encerrado, e o terminal retomará a execução do `git commit`.

Para informar uma mensagem diretamente no terminal, use `-m`:

```bash
git commit -m "mensagem do commit"
```

#### Assunto e corpo da mensagem de commit

Uma mensagem de commit pode ter um assunto breve na primeira linha e, depois de uma linha em branco, um corpo com mais detalhes. Use o corpo para explicar o motivo da mudança, registrar contexto ou incluir uma referência útil, como o endereço de uma issue.

Por exemplo, no editor:

```text
Add header to blog

Alteração feita em 14/12/2026
Tutorial do https://learn.udacity.com/
```

![messages](https://github.com/user-attachments/assets/5bec3b2b-dc3c-4d6b-8a67-c76e88eda333)

Também é possível criar uma mensagem com assunto e corpo usando `-m` mais de uma vez. Cada opção acrescenta um parágrafo à mensagem:

```bash
git commit -m "Add header to blog" \
           -m "Alteração feita em 14/12/2026" \
           -m "Tutorial do https://learn.udacity.com/"
```

O comando `git log` exibe a mensagem completa, incluindo o corpo. Já `git log --oneline` resume cada commit em uma linha e mostra apenas o assunto, junto ao hash abreviado:

![messages02](https://github.com/user-attachments/assets/2b38e8c4-54ba-43b9-9a47-f075c1a87e78)

#### 4.6.1. git commit --amend --no-edit

Este comando é usado para modificar o commit atual sem alterar sua mensagem. Isso é útil quando você deseja adicionar mais mudanças ao commit mais recente ou corrigir algo que você esqueceu de incluir.

```bash
# Passo 1: Crie e commite o arquivo inicialmente
echo "Conteúdo inicial" > arquivo1.txt
git add arquivo1.txt
git commit -m "Adicionar arquivo1.txt com conteúdo inicial"
    
# Passo 2: Perceba que esqueceu de adicionar mais conteúdo
    
# Passo 3: Faça a alteração esquecida em arquivo1.txt
echo "Conteúdo adicional" >> arquivo1.txt
    
# Passo 4: Adicione a alteração ao índice
git add arquivo1.txt
    
# Passo 5: Emende o commit anterior
git commit --amend --no-edit
```

:warning: É uma péssima ideia alterar os commits que foram compartilhados com outro desenvolvedor ou que foram publicados (pushed) em um repositório compartilhado, como o GitHub.

:link: [How to Write a Git Commit Message](https://chris.beams.io/git-commit)

:link: [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/)

#### 4.6.2. `git commit --amend`

O comando `git commit --amend` permite editar a mensagem do último commit. Ao executá-lo, o Git abre o editor configurado com a mensagem original, permitindo que você a modifique.

```bash
git commit --amend
```

Após editar a mensagem, salve o arquivo e feche o editor. Se estiver usando o Vim, pressione `Esc`, digite `:wq` e pressione `Enter`.

Também é possível alterar a mensagem diretamente pelo terminal usando `-m`.

```bash
git commit --amend -m "Nova mensagem do commit"
```

> ⚠️ O comando `git commit --amend` também inclui as alterações que estiverem preparadas na *staging area*. Antes de executá-lo, use `git status` para verificar o estado dos arquivos.

**Diferença entre os comandos**

| Comando | Comportamento |
|---|---|
| `git commit --amend` | Abre o editor para modificar a mensagem. |
| `git commit --amend --no-edit` | Mantém a mensagem original sem abrir o editor. |
| `git commit --amend -m "Nova mensagem"` | Define uma nova mensagem diretamente no terminal. |

> ⚠️ Alterar a mensagem de um commit gera um novo identificador (hash). Evite modificar commits que já foram publicados ou compartilhados com outros desenvolvedores.

Para editar a mensagem de um commit mais antigo, utilize a rebase interativa (`git rebase -i`) com a opção `reword`.

#### 4.6.3. `git rebase -i`

O comando `git rebase -i` (*interactive rebase*) permite reescrever o histórico de commits de um branch de forma interativa. É útil para editar mensagens de commits antigos e organizar o histórico antes de compartilhá-lo.

Com a rebase interativa, é possível

- Editar mensagens de commits antigos.
- Alterar o conteúdo de commits.
- Unir vários commits em um único commit.
- Reordenar commits.
- Remover commits do histórico.

##### Exemplo 1 — Editar a mensagem de um commit antigo

Considere o seguinte histórico, obtido com `git log --oneline`.

```text
c333333 Adiciona página de contato
b222222 Corrige erro
a111111 Adiciona página inicial
9777777 Initial commit
```

Desejamos alterar a mensagem do commit `b222222`.

**Passo 1 — Iniciar a rebase interativa**

```bash
git rebase -i b222222^
```

O caractere `^` indica o primeiro commit pai do commit informado. Em um histórico linear, a rebase incluirá o commit que desejamos editar e os commits posteriores.

Também podemos selecionar os três commits mais recentes desse histórico com o comando abaixo.

```bash
git rebase -i HEAD~3
```

**Passo 2 — Selecionar a operação**

O Git abrirá o editor com uma lista semelhante à seguinte.

```text
pick a111111 Adiciona página inicial
pick b222222 Corrige erro
pick c333333 Adiciona página de contato
```

Observe que os commits aparecem do mais antigo para o mais recente.

Substitua `pick` por `reword` na linha do commit cuja mensagem deseja editar.

```text
pick a111111 Adiciona página inicial
reword b222222 Corrige erro
pick c333333 Adiciona página de contato
```

Salve o arquivo e feche o editor. No Vim, pressione `Esc`, digite `:wq` e pressione `Enter`.

**Passo 3 — Editar a mensagem**

O Git abrirá o editor novamente, agora com a mensagem do commit selecionado.

Altere a mensagem para uma descrição mais clara.

```text
Corrige validação do formulário de contato
```

Salve o arquivo e feche o editor. O Git continuará a rebase automaticamente se não houver conflitos.

**Passo 4 — Verificar o histórico**

```bash
git log --oneline
```

O resultado poderá ser semelhante ao seguinte.

```text
d444444 Adiciona página de contato
e555555 Corrige validação do formulário de contato
a111111 Adiciona página inicial
9777777 Initial commit
```

Os identificadores do commit editado e dos commits posteriores mudam, pois cada commit registra o identificador de seu pai.

##### Principais opções da rebase interativa

| Opção | Abreviação | Descrição |
|---|---|---|
| `pick` | `p` | Mantém o commit na sequência. |
| `reword` | `r` | Abre o editor para alterar a mensagem do commit. |
| `edit` | `e` | Interrompe a rebase para permitir alterações no commit. |
| `squash` | `s` | Une o commit ao anterior e permite editar a mensagem resultante. |
| `fixup` | `f` | Une o commit ao anterior e, por padrão, descarta a mensagem do commit unido. |
| `drop` | `d` | Remove o commit da sequência. |

##### Exemplo 2 — Unir commits com `squash`

Considere a seguinte lista de operações.

```text
pick a111111 Adiciona formulário
squash b222222 Corrige ortografia
squash c333333 Ajusta espaçamento
```

O Git combinará as alterações dos três commits em um único commit e abrirá o editor para que você defina a mensagem resultante.

##### Comandos auxiliares

| Comando | Descrição |
|---|---|
| `git rebase --continue` | Continua a rebase após uma interrupção que exige ação manual. |
| `git rebase --abort` | Cancela a rebase em andamento e restaura o estado anterior ao seu início. |
| `git rebase --edit-todo` | Abre a lista de operações pendentes para edição durante a rebase. |
| `git rebase -i --root` | Inicia uma rebase interativa incluindo o primeiro commit do histórico. |

##### Cuidados ao utilizar a rebase interativa

> ⚠️ A rebase interativa reescreve o histórico. Evite editar commits que já foram publicados ou compartilhados com outros desenvolvedores, pois eles podem ter baixado o histórico anterior.

Antes de iniciar a rebase, confira o estado do repositório.

```bash
git status
```

Se houver alterações locais pendentes, faça um commit ou guarde-as temporariamente com `git stash`.

Em históricos com commits de merge, a rebase padrão pode alterar a estrutura das ramificações. A opção `--rebase-merges` permite recriar os merges.

##### Diferença entre `git commit --amend` e `git rebase -i`

| Objetivo | Comando |
|---|---|
| Editar a mensagem do último commit | `git commit --amend` |
| Adicionar alterações ao último commit mantendo a mensagem | `git commit --amend --no-edit` |
| Editar a mensagem de um commit antigo | `git rebase -i` com `reword` |
| Alterar o conteúdo de um commit antigo | `git rebase -i` com `edit` |
| Unir commits | `git rebase -i` com `squash` ou `fixup` |

🔗 [Documentação oficial do git rebase](https://git-scm.com/docs/git-rebase)

🔗 [Pro Git — Reescrevendo o histórico](https://git-scm.com/book/pt-br/v2/Ferramentas-do-Git-Reescrevendo-o-Hist%C3%B3rico)

### 4.7. git diff

O comando `git diff` é utilizado para comparar alterações entre commits, branches, arquivos ou o estado atual do repositório com versões anteriores. Esse comando é essencial para revisar mudanças no código, identificar diferenças e colaborar de maneira eficiente com outros desenvolvedores.

```bash
# Mostra as alterações no Working Directory que ainda não foram
# adicionadas à Staging Area
git diff
    
# Mostra as alterações que já foram adicionadas à Staging Area
git diff --staged
    
# Compara o último commit com o estado atual dos arquivos,
# incluindo as alterações preparadas e não preparadas
git diff HEAD
    
# Mostra as alterações introduzidas pelo último commit
git diff HEAD^ HEAD
    
# Compara dois commits
git diff <commit-1> <commit-2>
    
# Compara os commits apontados por dois branches
git diff <branch-1> <branch-2>
```

No comando abaixo, a ordem dos commits determina o sentido da comparação:

```bash
git diff <commit-1> <commit-2>
```

O `<commit-1>` é utilizado como versão inicial, enquanto o `<commit-2>` é utilizado como versão final. Portanto, a saída mostra as alterações necessárias para transformar o conteúdo do primeiro commit (`<commit-1>`) no conteúdo do segundo (`<commit-2>`):

```text
commit-1 → commit-2
```

Na saída do comando:

- as linhas existentes somente no `<commit-1>` são apresentadas com o sinal `-`;
- as linhas existentes somente no `<commit-2>` são apresentadas com o sinal `+`;
- as linhas sem `+` ou `-` são linhas de contexto e não foram alteradas.

Por exemplo:

```bash
git diff 272004a 0c425a4
```

Esse comando mostra as alterações necessárias para transformar o conteúdo do commit `272004a` no conteúdo do commit `0c425a4`.

Ao inverter a ordem:

```bash
git diff 0c425a4 272004a
```

o sentido da comparação também é invertido. Assim, as linhas anteriormente apresentadas como adições passam a ser apresentadas como remoções, e vice-versa.

O caractere `^` em `HEAD^` indica o commit-pai de `HEAD`. Portanto:

```bash
git diff HEAD^ HEAD
```

compara o penúltimo commit com o último commit, mostrando as alterações introduzidas pelo último commit.

Também é possível visualizar essas alterações utilizando:

```bash
git show HEAD
```

A diferença é que `git show HEAD` também apresenta informações como o autor, a data e a mensagem do commit.

#### Resumo dos comandos

| Comando | Comparação |
|---|---|
| `git diff` | Staging Area → Working Directory |
| `git diff --staged` | Último commit → Staging Area |
| `git diff HEAD` | Último commit → Working Directory |
| `git diff HEAD^ HEAD` | Penúltimo commit → último commit |
| `git diff <commit-1> <commit-2>` | Primeiro commit → segundo commit |
| `git diff <branch-1> <branch-2>` | Primeiro branch → segundo branch |
| `git show HEAD` | Informações e alterações do último commit |

### 4.8. git help

O comando `git help` permite acessar a documentação dos comandos do Git.

```bash
git help
```

![help](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/151b65d6-f140-4c8c-85a6-37c54f720f7d)

Para consultar a ajuda de um comando específico, informe seu nome.

```bash
git help commit
git help merge
git help diff
```

Também é possível usar:
```bash
git commit --help
git merge --help
```

### 4.9. git clone

O comando `git clone` é utilizado para criar uma cópia local de um repositório remoto. Ao executar esse comando, o Git baixa todos os arquivos, branches e o histórico de commits do repositório para o seu computador.

```bash
git clone <url-do-repositorio>
```

Exemplo:

```bash
git clone https://github.com/udacity/course-git-blog-project
```

Após executar o comando, uma nova pasta com o nome do repositório será criada automaticamente no diretório atual.

:warning: Antes de utilizar o `git clone`, verifique se o diretório atual do terminal não está dentro de outro repositório Git, evitando criar repositórios aninhados.

O comando `pwd` mostra o caminho do diretório atual, mas não indica sozinho se esse diretório está dentro de outro repositório. Para localizar a raiz do repositório Git que contém o diretório atual, use:

```bash
git rev-parse --show-toplevel
```

Se o comando informar uma raiz inesperada, escolha outro diretório antes de clonar. O `git clone` cria uma nova pasta para o repositório clonado.

#### 4.9.1. Evitando repositórios Git aninhados

Antes de utilizar o comando `git clone`, é importante verificar em qual diretório o terminal está localizado. O comando `git clone` cria automaticamente uma nova pasta contendo um repositório Git.

Um erro comum é executar o `git clone` dentro de outro repositório Git já existente, criando um repositório Git dentro de outro.

#### Cenário correto

Você já está em uma pasta comum:

```text
meu-repo/
```

E executa:

```bash
git clone https://github.com/user/app.git
```

Resultado:

```text
meu-repo/
└── app/
    └── .git/
```

Tudo certo.

#### Cenário errado

Você já está dentro de um repositório Git:

```text
meu-repo/
└── .git/
```

E executa:

```bash
git clone https://github.com/user/app.git
```

Resultado:
```text
meu-repo/
└── .git/
└── app/
    └── .git/
```

Agora existe um Git dentro de outro Git.

#### 4.9.2. Clonando para um diretório com outro nome

Por padrão, o Git cria uma pasta com o mesmo nome do repositório remoto. Porém, é possível definir manualmente o nome da pasta local adicionando um argumento extra ao comando `git clone`.

Você já está em uma pasta comum:

```text
meu-repo/
```

E executa:

```bash
git clone https://github.com/user/app.git
```

Nesse exemplo, o repositório será clonado para um diretório chamado `app`.

Resultado:

```text
meu-repo/
└── app/
    └── .git/
```

Mas, se executar:

```bash
git clone https://github.com/user/app.git meu_app
```

O repositório será clonado para um diretório chamado `meu_app`.

Resultado:

```text
meu-repo/
└── meu_app/
    └── .git/
```

## 5. Estado dos arquivos

No Git, os arquivos em um repositório podem estar em vários estados possíveis. Esses estados refletem a situação dos arquivos em relação ao repositório, à área de preparo (staging area) e ao diretório de trabalho (working directory). Aqui estão os principais estados possíveis dos arquivos no Git:

- **Untracked (Não Rastreado):** Arquivos que existem no diretório de trabalho, mas não estão sendo rastreados pelo Git.
- **Unmodified (Não Modificado):** Arquivos que estão sendo rastreados pelo Git e não sofreram alterações desde o último commit. Esses arquivos estão sincronizados com o repositório.
- **Modified (Modificado):** Arquivos rastreados que foram alterados no diretório de trabalho, mas ainda não foram adicionados à área de preparação. Eles estão em um estado de diferença em relação ao último commit.
- **Staged (Preparado ou Indexado):** Arquivos que foram modificados e, em seguida, adicionados à área de preparação usando git add. Esses arquivos estão prontos para serem incluídos no próximo commit.

![arquivos](https://github.com/elias-kento/intro-git-github-version-control/assets/77618691/5f8a59bd-cfa2-458a-afbc-49ce00da7a07)

## 6. Ignorar arquivos (.gitignore)

Nem todos os arquivos de um projeto precisam ser armazenados no repositório. O arquivo `.gitignore`, geralmente localizado na raiz do repositório (mesma pasta que contém o diretório oculto `.git`), permite indicar os arquivos e diretórios que não devem ser rastreados pelo Git.

Cada linha do `.gitignore` representa um nome ou padrão a ser ignorado. Por exemplo:

```gitignore
# Ignora todos os arquivos com extensão .log
*.log

# Ignora arquivos JPG diretamente dentro da pasta imagens
imagens/*.jpg

# Ignora a pasta build e todo o seu conteúdo
build/

# Ignora arquivos chamados configuracao.json em qualquer diretório
**/configuracao.json
```

> :warning: **Atenção:** o `.gitignore` não deixa de rastrear arquivos que já estão no índice. Para parar de rastrear um arquivo sem apagar sua cópia local, remova-o do índice com `git rm --cached <arquivo>`.

Modelos de arquivos `.gitignore` para diferentes linguagens e ferramentas estão disponíveis no repositório [github/gitignore](https://github.com/github/gitignore).

## 7. Tags

Uma **tag** é um rótulo utilizado para identificar um commit específico no histórico do repositório. Ela permite identificar pontos importantes do projeto com nomes fáceis de reconhecer, como versões lançadas (`v1.0`, `v1.1` e `v2.0`).

Diferentemente de um branch, uma tag normalmente permanece apontando para o mesmo commit. Por esse motivo, é adequada para marcar versões estáveis, entregas ou outros marcos do projeto.

### 7.1. Criando uma Tag Anotada

As **tags anotadas** armazenam informações adicionais, como o nome e o e-mail de quem criou a tag, a data e uma mensagem. Para criar uma tag anotada no commit atual, utilize a opção `-a`:

```bash
git tag -a v1.0
```

Esse comando cria uma tag chamada `v1.0` e abre o editor de texto configurado no Git para que seja inserida uma mensagem.

![tag](https://github.com/user-attachments/assets/2cb9ef3a-3f2c-436a-92de-eb39547e22a2)

No editor, escreva a mensagem da tag em uma linha que não comece com #, por exemplo:

![tag02](https://github.com/user-attachments/assets/3c7158e1-01eb-42bd-b68c-78934cbe8dd6)

Depois:

1. Salve o arquivo com `Ctrl + S`;
2. Feche a aba ou a janela aberta pelo Git.

Após o fechamento do editor, a tag será criada.

![tag03](https://github.com/user-attachments/assets/f34c4e22-afe6-4b3e-a341-4dd967bbdc6f)

Também é possível informar a mensagem diretamente no comando com a opção `-m`:

```bash
git tag -a v1.0 -m "Primeira versão estável"
```

:warning: Além das tags anotadas, o Git permite criar uma **tag leve** (*lightweight tag*), que funciona apenas como um marcador apontando para determinado commit. Ela é criada sem a opção `-a`:

```bash
git tag v1.0
```

Uma **tag leve** não permite armazenar uma mensagem própria. Ao utilizar a opção `-m`, o Git cria uma tag anotada automaticamente.

### 7.2. Criando uma Tag em um Commit Anterior

Por padrão, a tag é associada ao commit atual (`HEAD`). Para marcar um commit anterior, informe o hash do commit:

```bash
git tag -a v0.9 <hash-do-commit> -m "Versão de testes"
```

Por exemplo:

```bash
git tag -a v0.9 fdf5493 -m "Versão de testes"
```

O hash pode ser localizado utilizando:

```bash
git log --oneline
```

### 7.3. Listando as Tags

Para listar todas as tags existentes no repositório:

```bash
git tag
```

Também é possível filtrar as tags por um padrão. O comando abaixo lista apenas as tags que começam com `v1.`:

```bash
git tag -l "v1.*"
```

### 7.4. Exibindo as Informações de uma Tag

O comando `git show` permite visualizar as informações armazenadas na tag e o commit para o qual ela aponta:

```bash
git show v1.0
```

### 7.5. Enviando Tags para o Repositório Remoto

As tags criadas localmente não são enviadas automaticamente por um `git push` comum. Para enviar uma tag específica ao repositório remoto:

```bash
git push origin v1.0
```

Para enviar todas as tags locais que ainda não existem no repositório remoto:

```bash
git push origin --tags
```

> :warning: Antes de publicar uma tag, verifique se ela aponta para o commit correto. Tags publicadas costumam representar versões permanentes do projeto.

### 7.6. Excluindo uma Tag

Para excluir uma tag apenas do repositório local:

```bash
git tag -d v1.0
```

Se a tag já tiver sido enviada ao repositório remoto, ela também deverá ser excluída remotamente:

```bash
git push origin --delete v1.0
```

> **Em resumo:**

- `git tag -a` cria uma tag anotada;
- `git tag` lista as tags;
- `git show <tag>` inspeciona uma tag;
- `git push origin <tag>` publica uma tag específica.

## 8. Branches

Um **branch** é uma ramificação do histórico do projeto. Ele permite desenvolver novas funcionalidades, corrigir erros ou realizar experimentos de forma isolada, sem alterar imediatamente o branch principal.

Cada branch aponta para um commit específico. Quando um novo commit é realizado no branch atual, esse apontador avança para o novo commit.

### 8.1. Listando os Branches

Para listar os branches existentes no repositório:

```bash
git branch
```

O branch atual é identificado por um asterisco (`*`):

```text
  main
* testing
```

Nesse exemplo, `testing` é o branch atualmente selecionado.

### 8.2. Criando um Novo Branch
Para criar um branch chamado `testing` a partir do commit atual:

```bash
git branch testing
```

Esse comando cria o branch, mas não muda automaticamente para ele.

Também é possível criar um branch a partir de um commit anterior. Para isso, informe o hash do commit:

```bash
git branch testing <hash-do-commit>
```

Por exemplo:

```bash
git branch testing fdf5493
```

O hash pode ser localizado utilizando:

```bash
git log --oneline
```

Para criar um branch e mudar para ele em um único comando, utilize:

```bash
git checkout -b testing
```

Esse comando equivale a executar:

```bash
git branch testing
git checkout testing
```

### 8.3. Alternando entre Branches
Para mudar para o branch `testing`:

```bash
git checkout testing
```

Ao alternar entre branches, o Git atualiza os arquivos do **Working Directory** para representar o estado do branch selecionado.

> :warning: Antes de mudar de branch, verifique o estado do repositório com `git status`. Alterações ainda não confirmadas podem impedir a troca de branch ou permanecer no **Working Directory** após a mudança.

### 8.4. Excluindo um Branch

Antes de excluir um branch, é importante verificar se seus commits já foram incorporados ao branch em que você está trabalhando. Por exemplo, se as alterações do branch `testing` já foram incorporadas ao branch `main`, o branch `testing` pode ser excluído sem que essas alterações sejam perdidas.

Primeiro, mude para outro branch, pois o Git não permite excluir o branch atualmente selecionado:

```bash
git checkout main
```

Em seguida, para excluir o branch `testing` de maneira segura:

```bash
git branch -d testing
```

A opção `-d` somente permite a exclusão se os commits do branch `testing` já tiverem sido incorporados ao branch atual. Caso ainda existam commits não incorporados, o Git impedirá a exclusão para evitar que essas alterações sejam perdidas.

Para forçar a exclusão, mesmo que existam commits ainda não incorporados:

```bash
git branch -D testing
```

> :warning: A opção `-D` força a exclusão do branch e pode dificultar a recuperação de commits que ainda não tenham sido incorporados a outro branch. Utilize-a apenas quando tiver certeza de que essas alterações não serão mais necessárias.

### 8.5. Visualizando a Organização dos Branches

O comando abaixo mostra o histórico resumido e indica os branches e as tags associados aos commits:

```bash
git log --oneline --decorate
```

Por padrão, o `git log` apresenta somente os commits acessíveis a partir do branch atual. Para representar graficamente as ramificações e mostrar todos os branches:

```bash
git log --oneline --decorate --graph --all
```

![git_log](https://github.com/user-attachments/assets/cb2753a0-d1a2-477b-92de-4478eb6a914a)

![git_branch](https://github.com/user-attachments/assets/f4ffbdf9-aeed-4d6d-80d5-cb5396cd23a7)

Nesse comando:

- `--oneline` exibe cada commit em uma única linha;
- `--decorate` mostra os nomes dos branches e das tags;
- `--graph` representa graficamente as ramificações;
- `--all` inclui todos os branches na visualização.

## 9. Merge

A mesclagem permite incorporar as alterações de um branch em outro.

Por exemplo, para incorporar as alterações do branch `feature` ao branch `main`, primeiro mude para o branch que receberá as alterações:

```bash
git checkout main
```

Em seguida, execute `git merge`, indicando o branch cujas alterações serão incorporadas:

```bash
git merge feature
```

Nesse exemplo, os commits do branch `feature` são incorporados ao histórico do branch `main`.

Após verificar que a mesclagem foi concluída corretamente, o branch `feature` poderá ser excluído:

```bash
git branch -d feature
```

> **Em resumo:**

- `git branch` lista os branches;
- `git branch <nome>` cria um branch;
- `git switch <nome>` muda de branch;
- `git switch -c <nome>` cria e seleciona um branch;
- `git branch -d <nome>` exclui um branch já mesclado;
- `git merge <nome>` integra o branch indicado ao branch atual.
  
## X. Observações

1. As pessoas costumam se surpreender quando descobrem que o Git não considera a adição de um diretório vazio como sendo uma alteração. Isso ocorre porque o Git controla apenas as alterações em *arquivos*, não em diretórios.

## Referências

1. [Introduction to Git, GitHub, and Version Control](https://github.com/microsoft/workshop-library/tree/main/full/intro-git-github-version-control)
2. [Entendendo GIT | (não é um tutorial!)](https://youtu.be/6Czd1Yetaac?si=Qs_UwvCp6nE0mVKo)
3. [Introdução ao controle de versão com o Git](https://learn.microsoft.com/pt-br/training/paths/intro-to-vc-git/)
5. [Markdown Basic Syntax](https://www.markdownguide.org/basic-syntax/)
6. [Emoji cheat sheet](https://github.com/ikatyang/emoji-cheat-sheet/tree/master)
