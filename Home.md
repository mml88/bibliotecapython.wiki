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

atom.io

abrir a pasta models e arquivo db.py

é um arquivo de banco 

retirar... e escrever no lugar: mateteca/appadmin

enter

auth-user (abrir)

adicionar novo registro

me registrar

dar um "submit"

tem que dar uma mensagem à esquerda: "novo registro criado"

abrir default de controller novamente e escrever na linha 11... @auth.requires_login()
def index():

atualizar a página da aplicação (deletartudo após: meteteca na barra de navegação)

abaixo de def index():
def user():
defaut/user/logout
Access Control (ler tudoooo!!!)

registricions on registration: busca o código!
em db.py (model)(colar a linha: actions disabled.append('register') dentro de db.py, na linha 111)
atualizar e verificar o 104 NOT FOUND NA TELA!

Apagar default na navegação e escrever user/profile com ele logado

e dar enter

voltar em default.py e criar uma função na linha 16 
def cadastrar_livro():
   response.flash = T("Cadastrar Livro")
   return locals()

atualizar o caminha na navegação...: cadastrar_livro

entrar em index e salvar como: cadastrar_livro.html

@auth.requires_membership("admin") (<!-- exlcuir isso: group_id, user_id, role) -->
(ir na documentação, em ACCESS CONTROL E EM COMBINIG REQUIREMENTS)
def index():

def cadastrar_livro():
   response.flash = T("Cadastrar Livro")

entrar em appadmin na tabela auth.group ... admin e escrever! papel: admin e descrição oque quiser

appadmin (para colocar o usuário no grupo)

auth_membership e cadastrar o usuário

abrir model, db.py, copiar a linha 116 na linha 145

mudar o nome de 'mytable' para "db.define_table('livros', (enter)
                             Field('titulo', 'string'),
                             Field('isbn', 'string'),
                             Field('descricao', 'text'),
                             Field('ano_pub', 'datetime'),
                             Field('ed', 'string')
                             Field('capa', 'upload'),
                             auth.signature
                          )

a diferença do texto e da string é o tamanho e a memória!

salvar tudo! e atualizar a publicação.

entrar em appadmin

voltar em defaut.py... função def cadastar_livro e escrever, abaixo de response.flash:
form=SQLFORM(db.livros)

abrir cadastar_livro.html
e colocar a formula: {{=form}}

abrir o pdf... e digitar: SQLFORM

MODIFI Controller: copiar função:

abaixo do form = sqlform
cuidar a identação...
if
else
else
tem que estar identado com "form"
no if mudar = 'Registro Cadastrado com Sucesso'
ou else = 'Houve um Erro: '+str(form.errors)
ou else = 'Deu merda'

abrir index.html
<ul>
<li>
<a href="{{=URL(c='default', f='cadastrar_livro')}}">Cadastrar Livro</a>
</li>

<li>
<a href="{{=URL(c='default', f='alterar_livro')}}"">ALterar Livro</a>
</li>

<li>
<a href="{{=URL(c='default', f='listar_livros')}}"">Listar Livros</a>
</li>

</ul>

em default.py, linha 29... auth.requires_membership
def alterar_livro():
copiar a anterior!!!

em SQLFORM
COPIAR = SQLFORM(table, record=None,
                 deletable=True...

colocar abaixo de response.flash - t(alterar livro)

id_livro = ''

form =sqlform(db.livros, record=id_livro, deletable=true)

em index.html excluir "alterar livro" que é uma <li>

na default.py

linha 45, depois de auth.requires_membership("admin")

antes de def user():

escrever: def listar_livros():
livros = db(db.livros.id > 0 ).select()

salvar

return locals()

salvar

copiar cadastrar_livro e salvar como listar_livros e salvar

abrir uma nova tela na navegação em branco

Alterar Livro = fazer um arquivo novo em View

(ver fotos)

...

função linha45 
def listar_livros():
#livros = db(db.;livros..id > 0) .select()
livros = SQLFORM.grid(db.livros)
return locals()

ir em Listar_livros.html
escrever entre as div apos apagar o que está lá...
{{=livros}}

lá no início em default.py colocar abaixo de response.flash = T('Cadastrar Livros')
form = crud.create(db.livros)

entrar em db.py, linha 83, e acrescentar , Crud, apos PluginManeger

na linha 89 = crud = CRud()

ir em SQLFORM, na web, captitulo 7, crtl F = Crud

db.py e colar o que faltou

desativar comentário #return locals () retirando a hashtag

linha 37 
form = crud.update(db.livros, id_livros)

colocar no navegador
mateteca/default/alterar_livro/1


dar um commit para subir para github

git add views
gist star
git add models/
git add controlers/
git startus

nunca por a languages no git, para não ser rastreada, 

fazer o comit
git commit -m"IMlementação de crud"

git push
git push origin master
susuario 
senha
*****

e assim sobe para o repositório

git - relsi

