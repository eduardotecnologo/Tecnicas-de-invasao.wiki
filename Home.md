Erro na inicializacao do Apache2
«Failed to start apache2.service: Unit apache2.service not found.
Solucao
«sudo apt-get -o DPkg::Options::="--force-confmiss" --reinstall install apache2
