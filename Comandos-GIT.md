Configurar um nome de usuário e um email para registrar quem está fazendo as alterações:
   $ git config –global user.name “Fulano”
   $ git config –global user.email “usuario@email.com”

Para consultar
   $ git config –global user.name
   $ git config –global user.email

Ou para todos parametros:
   $ git config –global –list

*Outros parametros podem ser utilizados

Criar um repositório( Em pasta que possui algum conteúdo ou para um novo projeto):
   $ git init

Para copiar um projeto existente utilize "git clone"

A pasta “.git” criada na raiz do diretório possui arquivos de configurações do git.

Adicionar um ou mais arquivos ao repositório (ao repositório e não a pasta)
   $ git add . ou
   $ git add –all
É possível passar como parâmetro o nome de arquivo mas na prática é pouco usual

Após adicionar o arquivo é necessário fazer o "commit" das alteração
   $ git commit -m “Mensagem do Commit”

Utilize a mensagem pensando em rastrear esse commit no futuro. Não é necessário incluir a data pois o Git já grava essa informaçãop por padrão

É possivel verificar o histórico de atualizações com o comando:
   $ git log

Ver as alterações feitas. Pegue o id dos Commit’s a serem comparados através do comando “git log” :
   $ git diff <chave do commit 1>  <chave do commit 2>

Log com mais opções – Mostra as ações realizadas nos arquivos ou pastas:
   $ git log –stat

Usando commits anteriores – voltando o conteúdo do arquivo do commits (Muito eficiente quando ocorre problemas):
   $ git checkout <chave do commit antigo>

* No caso acima o git cria uma nova Brench e retorna para o Commit.

Para retornarmos para a Branch printcipal realizamos o seguinte comando.
   $ git checkout main



   Desfazer alterações em arquivos antes mesmo de ter feito commit ou seja,
   retorná-lo ao estado original:
   $ git checkout

   Desfazer alterações em todos os arquivos modificados(só funciona para
   arquivos mapeado pelo git):
   $ git reset –hard

   Para apagar arquivos que não estão rastreados pelo GIT:
   consulta os arquivos: $ git clean -n
   Apagando os arquivos: $ git clean -f
   Selecionando arquivo que quer apagar: $ git clean -i

   Ignorando arquivos para não serem rastreado pelo GIT (Log,dll,etc):
   Criar um arquivo chamado “.gitignore”, dentro do arquivo colocar os
   arquivos ou pastas que não quer que o GIT rastreie.
   Ex: *.exe
   *.log
   *.java

   Caso o arquivo já esteja sendo rastreado e deseja ignorá-lo.

   Remove todos os arquivos do rastreamento:
   $ git rm -r –cached .
   $ git commit -m “Arrumando arquivos que não devem ser versionados”

   CLONANDO PROJETOS/REPOSITORIOS

 Criar uma pasta, acessá-la com cd. Execudar comando "git clone <url/path>" - todo o repositório, inclusive as Branch serão baixadas.

   Exemplo $ git clone /home/usuario/Documents/Cursos/Git/projetos/

 Com o comando "git log" podemos ver que além dos arquivos foi clonado todo o histórico do projeto.

   FALANDO DO GITHUB
   https://github.com
   Possível criar conta free, porém os repositórios criados na conta free
   serão públicos.

   Após criar uma conta no GitHub crie um novo Repositório git.
   pegue a url desse novo repositório e baixe-o em seu computador:
   $ git clone https://github.com/guilherme-ac/cursogitguilherme.git

   Acesse a pasta de o comando “git status” e veja que está na Banch main.
   Crie um arquivo “touch teste”.
   Ratreio o arquivo: $ git add teste.txt
   Comita a anteração: $ git commit -m “Versionamento inicial”

   Para enviar as alterações para o Servidor usamos o “git push”. Toda a
   configuração do push está em .git/config
   $ git push

   Obs: $ git push origin main

   Acesse o arquivo no servidor github para ver que o arquvo já está lá.
   No servidor github faça uma alteração do arquivo e dê o commit.

   Agora atualize o repositório local:
   $ git pull

     ----------------------------------------------------------------------

   BITBUCKET – Repositórios privados com contas gratuítas

     ----------------------------------------------------------------------

## CONCEITOS DE BRANCH
Branch Padrão (main ou master) é criada pelo GIT. Ela é a versão atual do que está sendo versionado.

É uma boa prática desenvolver em outra Branch que podemos chamar de “develop”.
No git podemos criar quantas Branch quisermos, por exemplo, uma branch por desenvolvedor.
Cria-se as Branch dos desenvolvedores a partir da branch Develop.

Diagrama ideal de Branch:
Master >
        Developer
                > Dev1
                > Dev2
                  ...
                > DevN

     ----------------------------------------------------------------------

   Criando Branch
   $ git branch develop

   Listar as Branch (O * mostra qual Branch estamos)
   $ git branch

   Trocar de branch:
   $ git checkout develop

   Criar e já usar a nova branch
   $ git checkout -b TASK-1

   Faças algumas anterações nessa nova branch e depois tente subi-la para o
   servidor github:
   $ git push

   Vai informar que não existe essa bransh lá no servidor github. Use o
   seguinte comando para enviar o repositório e já criar a branch:
   $ git push –set-upstream origin develop OU $ git push -u origin develop

   Esse comando cria uma bransh com nome develop no servidor remoto. Poderia
   usar qualquer nome, mas por organização costuma-se usar o mesmo. a branch
   remota será mapeada com a branch local.

     ----------------------------------------------------------------------

   Caso tente trocar de Branch sem dar o “Commit” o git não vai permitir a
   troca de branch. Desfaça as alterações ou dê o Commit:
   $ git reset –hard ou $ git commit -a -m “”

     ----------------------------------------------------------------------

   RENOMEANDO BRANCH LOCAL
   Criando uma granch a partir da outra
   $ git checkout -b super-funcionalidade

   Estando na branch que quer renomear utilize o sequinte comando:
   $ git branch -m super-func

   Trocar o nome da branch estando em outra branch:
   $ git branch -m super-func super-funcionalidade

   RENOMEANDO BRANCH REMOTA
   Garanta que sua cópia estava fiel do servidor
   $ git pull

 Renomei a branch local

     * $ git branch -m super-func Apaga a branch antiga no servidor
       $ git push origin –delete super-funcionalidade Envia a branch
       renomeada
       $ git push -u origin super-func

     ----------------------------------------------------------------------

   Diferença nos comando “git push origem ” e “git push -u origem “
   Se utilizar o -u você já diz para o git criar a branch no servidor e
   mapear à branch local

   Caso tenha feito o push sem a opção “-u”, na hora de baixar com o pull vai
   dizer que sua branch não está rastreada.

   Para baixar a branch em questão utilize:
   Baixa os arquivos do servidor para a branch func1
   $ git pull origin func1

   Caso queira arrumar o rastreamento faça:
   $ git branch –set-upstream-to=origin/

     ----------------------------------------------------------------------

   CRIANDO BRANCH SIMULANDO 2 DESENVOLVEDORES

   O desenvolvedor 1 cria uma branch no repositório local e envia para o
   servidor:
   $ git branch task-1
   $ git push -u origin task-1 # envia a branch para o servidor

   O desenvolvedor 2 cria uma branch em seu repositório local e tbm envia
   para o servidor:
   $ git branch task-2
   $ git push -u origin task-2 # envia a branch para o servidor

   Quando o desenvolvedor 1 for acessar a branch task-2 não vai conseguir
   pois ainda não está em seu repositório local então deve-se fazer um git
   pull para atualizar o repo local:
   $ git pull
   $ git checkout task-2

     ----------------------------------------------------------------------

   MESCLANDO BRANCH na MASTER

   Acesse a branch master e dê o comando merge passando a branch que quer
   trazer pra master:
   $ git checkout master
   $ git merge develop

     ----------------------------------------------------------------------

   Removendo uma branch do seu computador:
   $ git branch -d

   Listar branch remotas:
   $ git branch -r

   Lista branch locais e remotas:
   $ git branch -a

   Recuperando do servidor a branch apagada:
   $ git branch

   Exemplo excluindo Branch locais:
   $ git checkout develop # saia da branch que vai deletar indo para outra.
   $ git branch -d TASK-1 # Deleta a branch TASK-1 – use o -D para forçar
   remoção da branch local.

   APAGANDO BRANCH DO SERVIDOR
   Quando apagamos uma branch local e realizamos o push, não apagamos a
   branch remota. Observação: quando for apagar Branch remota aliar com a
   equipe de desenvolvimento, garanta que ninguem mais esteja usando a Branch
   localmente.

   Criando e já entrando em uma nova branch local:
   $ $ git checkout -b funcionalidade1 # este comendo é o mesmo que fizer
   “git branch funcionalidade1” e depois “git checkout funcionalidade1”

   Enviando nova branch para o servidor:
   $ git push origin funcionalidade1

   Realize alguma alteração em algum arquivo
   Removendo a branch funcionalidade1 local e do servidor:
   $ git branch -d funcionalidade1

   Caso dê erro por estar logado na branch, saia dela e repita o comando:
   $ git checkout develop

   Por haver alterações e não tê-las enviado para o servidor, o git vai
   reclamar. Mas caso tenha certeza de que quer excluir a branch use a opção
   “-D”.
   $ git branch -D funcionalidade1

   Outra opção é fazer o menge para a outra branch
   $ git merge funionalidade1

   Agora pode-se apagar a banch local:
   $ git branch -d funcionalidade1

   E podemos apagar a branch do servidor:
   $ git push origin –delete funcionalidade1

   ou
   $ git push origin :funcionalidade1

   POSSIVEIS CONFLITOS DE MERGE
   Para evitar conflitos no push, faça sempre o “git pull” na master antes de
   fazer o push

        ######### Comando úteis

   Inspecionando um Remoto
   Se você quer ver mais informação sobre algum remoto em particular, você
   pode usar o comando git remote show [nome-remoto]. Se você rodar este
   comando com um nome específico, como origin, você verá algo assim: ex: git
   remote show origin
   $ git remote -v

        #

   Cenário ideal:

   Master > Developer > Branch de desenvolvimento.

   A branch Master é o ambiente de Produção > A Branch Developer é onde todas
   as Branches dos desenvolvedores se encontram (Homologação)
   Cada desenvolvedor usa usa branch e depois mergian na Branch Developer.

        #

   Pull request é a solicitação de revisão antes de acontecer o Merge >
   Geralmente um desenvolverdor fazer o Pull requeste e outro desenvolvedor
   Confirma e realiza o Merge.

        #

   Criação e listagem de tag: A tag serve para marcar os commits ou um bloco
   de commits. As tag são geralmente usadas para marcar versão do código, o
   que deixa melhor organizado.

 $ git log --oneline

   Criando a tag:
   $ git tab -a v1.0 -m “Versão 1 do sistema”

   Listando as tags existentes:
   $ git tag

        #

   Enviando tag para o repositório

   Use o seguinte comando para enviar a tag para o servidor:
   $ git push origin v1.0

   Ao abrir no gitHub estará como “Releases” – O código da versão estará
   compactado.

        #

   Utilizando um tag

   Fazendo checkout em uma tag:
   $ git checkout v1.0

   Podemos criar uma Branch a partir de uma tag para podermos trabalhar a
   partir do ponto da tag:
   $ git checkout v1.0 # faça alguma anteração e faço um commit e depois faça
   checkout em outra branch:
   $ git checkout master # vai avisar que tem alterações não salvas e o id do
   commit
   $ git branch e05309d # crie a nova branch a partir do id do commit.

   Por exemplo se a aplicação estiver na versão 3.0 e quisermos voltar para a
   vesão 1.0 e para fazer um “fork” da aplicação, utilizamos os passos
   descritos a cima.

        #

   Removendo tag local e depois no servidor

   Removendo local:
   $ git tag -d v1.0

   Removendo no servidor:
   $ git push –delete origin v1.0

        #

   Como criar Tag de um commit específico

   Liste os commits:
   $ git log –oneline

   Faça checkout no commit usando o id do mesmo:
   $ git checkout

   Agora faça a criação da tag:
   $ git tag v0.0 -m “Versão inicial”

   Enviando para o servidor:
   $ git push origin v0.0

   Outra maneira de fazer a criação da tag de um commit específico:
   $ git tag -a

        #

   STASH – Uso e criação
   O stash é utilizado quando você tem a necessidade de mudar de Branch mas
   não que “Commitar” nem perder as anterações da Branch em que está
   trabalhando. O Stash guarda em memória aquele estado e você retorna ao
   estado inicial da branch.

 $ git stash ou git stash save "Algum comentario"

   Listando
   $ git stash list

   Aplicando o ultimo stash (porem o stash ainda fica salvo)
   $ git stash apply

   Aplicando o último stash e já removendo:
   $ git stash pop

   Só removendo um stash:
   $ git stash list # lista os stash e pegue o id do stash
   $ git stash drop stash@{1}

        #

   Desfazendo commits locais

 $ git reset --hard HEAD~1

   O numero no final condiz com quantos commits quer desfazer.

        #

   Ascrecentando alterações em um commit

   Supomos que você fez anterações as “Comitou” e lembrou que tinha mais uma
   pequena alteração que gostaria de regitrar neste mesmo commit.
   $ git commit –amend

        #

# Rebase – Similar ao merge, porém ele junta dos commits a branch indicada no final da branch utilizado.
  $ git rebase

# Log "gráfico": git log –graph

# Git Revert – volta o último commit porém não apaga o commit atual –
  Diferente do “git reset”, pois este apaga seu commit e volta para o estado do outro commit

# Git fetch – Traz as alterações do repositório remoto mas não as aplica localmente.
  Para aplicá-la é necessário rodar o comando “git merge”.

Referencias de comandos: https://git-scm.com/book/pt-br/v1

Artigo de Referencia em: https://www.guilhermearaujo.com.br/