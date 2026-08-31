# aula-git-github

----------------------------------------------------------------------------------------------------------------
Comandos Básicos
----------------------------------------------------------------------------------------------------------------
git init //Inicia um repositório e começa a observar as alterações do projeto.
git add . //Realiza adições na staging area.
git commit -m 'mensagem' //Cria uma versão.
git remote add origin <url do repositório remoto> //Associar o repositório local ao repositório
remoto.
git push origin main //Realizar envio do repositório local para o repositório remoto.

----------------------------------------------------------------------------------------------------------------
Comandos Principais
----------------------------------------------------------------------------------------------------------------
git --version //Reportar a versão do sistema.
git config //Configurar o sistema.
git init //Inicia um repositório e começa a observar as alterações do projeto.
git status //Reportar o estado do repositório.
git add . //Realiza adições na staging area.
git commit -m 'mensagem' //Cria uma versão.
git log //Histórico dos commits realizados.
git shortlog //Histórico resumido dos commits realizados.
git show <id do commit> //Apresenta informação sobre um commit.
git diff //Exibe diferenças entre alterações.
git remote add origin <url do repositório remoto> //Associar o repositório local ao repositório
remoto.
git remote //Listar a associação criada.
git remote –v //Listar detalhes sobre a associação criada.
git push origin main //Realizar envio do repositório local para o repositório remoto.
git push -u origin main //Realizar envio do repositório local para o repositório remoto.
-u: para não ter que informar “origin” e “main” nas próximas vezes que o repositório local tiver
que ser enviado para o repositório remoto.
origin: repositório remoto.
main: para enviar do “branch” “main” local, para o “branch” “main” remoto. Se o “branch” “main”
remoto não existir, ele é criado. Equivale a:
git push -u origin main:main
Que significa:
git push -u origin <branch local>:<branch remoto>
git push //Enviar do repositório local para o repositório remoto.
git fetch origin //Buscar o repositório remoto para o repositório local, sem realizar o “merge”
dos “branchs”.
git pull //Realiza o “merge” dos “branchs”.
git pull origin //Buscar o repositório remoto para o repositório local, realizando o “merge” dos
“branchs”.
