* Adicione um remote que aponte para o repositório de origem com o comando:

``git remote add upstream https://github.com/pythonclub/pythonclub.github.io.git``

* Agora você vai ter um remote chamado ``origin`` e o recém adicionado ``upstream`` para conferir digite

``git remote -v``

* Com o comando abaixo baixe as alterações do remote ``upstream``

``git fetch upstream``

* Você pode notar que os remotes não estão sincronizados.

``git branch -va``

* Garanta que você está na branch ``pelican``

``git checkout pelican``

* Faça o merge da branch ``pelican`` do ``upstream`` no seu repositório local.

``git rebase upstream/pelican``

* Envie para o Github

``git push``

* E então inicie suas alterações.