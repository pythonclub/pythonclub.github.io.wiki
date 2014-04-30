* Adicione um remote que aponte para o repositório principal com o comando

``git remote add upstream https://github.com/pythonclub/pythonclub.github.io.git``

* Agora você vai ter um remote chamado ``origin`` e o recém adicionado ``upstream`` para conferir digite

``git remote -v``

* 

``git fetch upstream``

* 

``git branch -va``

* 

``git checkout pelican``

* 

``git merge upstream/pelican``

* 

``git push``