git config --list --global --show-origin

git config --global init.defaultBranch main

git config --global core.editor "code --wait"

git config --global alias.lg "log --oneline --graph --decorate --all"

mkdir recettes

ls -a

cat .git/HEAD

echo "Mes Recettes" >> index.html

##??Fichier non suivi : Git ne le connaît pas encore

git add index.html
git commit -m "feat(html): link style.css to index.html"

mkdir css && touch css/style.css

touch crepes.html

touch tarte-pommes.html

touch .env

mkdir node_modules

touch test.txt

touch debug.log

##montre ??

touch .gitignore

touch .DS_Store

git status --short
M REPONSES.md
M css/style.css
?? .DS_Store
?? .env
?? .gitignore
?? debug.log
?? node_modules/
?? recettes/

git check-ignore -v .env

git add .gitignore

git commit -m "gitignore"

touch README.md

git add README.md

git commit -m "docs : add readme"

git commit --amend -m "docs: add README with project description"

echo "BLABLABLA LIGNE ABSURDE" >> index.html

git restore index.html

echo "body {color: aqua;}" >> css/style.css

git add css/style.css

git restore --staged css/style.css

git add css/style.css

git commit -m "modif sans rien perdre"

git shortlog -sn 

git log --oneline

git log --stat

Date:   Tue Dec 22 09:54:15 2026 +0100

    docs: add README with project description

 README.md | 0
 1 file changed, 0 insertions(+), 0 deletions(-)

git show b288afc:index.html

git blame css/style.css

ssh-keygen -t ed25519 -C "bil.refif@gmail.com"

cat ~/.ssh/id_ed25519.pub

ssh -T git@github.com

