Welcome to the bibliotecapython wiki!

Acessar web2py
localhost:8000

Entrar no terminal e entrar em web2py$ cd applications/
...web2py/applications# ls
admin examples _init_.py ...
"mateteca$ ls"...

entrar no diretorio dentro da aplicação.

entrar em gitub e copiar "Clone or download", ao lado direito, hoje está com uma cor verde.

obs: confirgurar SVN no github.

no terminal, dentro de /mateteca$ git ini/t (enter)

mateteca$ git status (enter)

git add -- all (enter)

git commit -m"commit inicial" (Enter)

para subir par ao repositório:

ir no ditretório adicionar git remote add (dar um nome para o repositório:) origin

(digitar:) git remote
(vai puxar:) origin

git push origin master

(escolher uma licença: pois vai dar conflito de LICENÇAS)

(tem que instalar o mergetool antes)
git mergetool
(ou sem a instalação:)
git pull origin master

(depois de subir o repositório para o Github, abrir o web2py no editor de texto.)

web2python python -a 1234

(modelo MVC: VIEW, MODEL, CONTROLLER)
(Controle conversa com o Model e entrega para View)

sqlite

modelo MVC
acessar controllers, default.py

função: def index():
    response.flash = T("Bem-vindo à bibilioteca")
    return locals()

(a função T retrata os arquivos de idioma)

def user ():
"""
exposes:
...

(dentro de View, default, estará o meu aplicativo index.HTML)

(layout.html, dentro de views,  default)

(excluir : block red, linha 35 até a 44, inclusive)

(excluir 55 até 57)

(excluir linha 59 e 60)

(excluir da 62 até a 69)

((excl 63 E 65) deixar a 64)

(excl 66 até a 73)

(excl 67 = {block footer})

(excl na 62 a class e estrver: "row")

(excl na linha 76)

(excluir a linha 79 )

(Atualizar a página, que nao pode dar erro)


