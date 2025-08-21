# DIO | Resumos Git e Github

Repositório para armazenar resumos sobre Git e Github

## 📚 Documentação

- [Documentação Git](https://git-scm.com/doc)
- [Documentação Github](https://docs.github.com/)

## Site bom pra fazer READMEs

- [readme.so](https://readme.so/pt)

## 💻 Comandos importantes

inicia a branch

`git init`

Adiciona os arquivos escolhidos ou . para adicionar todos arquivos do repositório

`git add .`

Realiza o commit

`git commit -m"Mensagem"`

ve o status e o nome da branch

`git status`

mostra todos commits realizados

`git log`

Adiciona o repositório local ao remoto

`git remote add origin URL`

Faz o upload do repositório local para o remoto

`git push -u origin main`

Cria uma branch

`git branch nome`

Cria uma branch e muda para ela

`git checkout -b nome`

Troca de branch

`git checkout nome`

Mostra as branchs e os commits em cada uma

`git branch -v`

Deleta uma branch

`git branch -d nome`

Mescla a branch selecionada com a main

`git merge nome`

Deleta um commit (o numero depois de ^ é a quantidade de commits removidos)

`git reset --hard HEAD^1`

Atualiza o repositório local em relação ao remoto

`git pull`

Atualiza o repositório remoto mas não altera o local

`git fetch origin main`

Mostra a diferença da branch remota e a branch local

`git diff`

Clona apenas uma branch do repositório

`git clone URL --branch nome --single-branch`

Armazena alterações

`git stash`

Mostra alterações armazenadas

`git stash list`

Puxa as alterações

`git stash pop`





