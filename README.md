
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

mkdir git-lab
cd git-lab
git init


echo "# Git Lab" > README.md
echo "Hello Git" > app.txt


git add .
git commit -m "Initial commit"

git log --oneline

git remote add origin https://github.com/USERNAME/git-lab.git
git branch -M main
git push -u origin main


git clone https://github.com/USERNAME/git-lab.git


1.	Open README.md.
2.	Click Edit.

git fetch origin

git pull origin main

type README.md


git checkout -b feature-login

echo "Login feature" > login.txt


git add .
git commit -m "Add login feature"

git checkout main


git merge feature-login


echo "Temporary change" >> app.txt
git commit -am "Wrong commit"

git reset --soft HEAD~1


git reset --hard HEAD

git branch -d feature-login

git push origin --delete feature-login

git rm login.txt
git commit -m "Delete login file"
git push origin main
Experiment completed






