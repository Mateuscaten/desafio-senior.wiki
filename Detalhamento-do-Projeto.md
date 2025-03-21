Olá, tudo bem?

O projeto foi desenvolvido utilizando o banco de dados PostgreSQL junto com o Docker Compose. Para garantir a segurança das credenciais de acesso ao banco, criei um arquivo .env para armazenar as variáveis de ambiente com os dados sensíveis.

Para iniciar o projeto, basta adicionar o arquivo .env e executar o seguinte comando:


**docker-compose --env-file dev.env up -d**


Com isso, o ambiente estará configurado e pronto para testes. Também disponibilizei a coleção do Postman para facilitar os testes da API.

Optei por realizar o import do arquivo CSV utilizando MultipartFile. Porém, surgiu uma dúvida sobre os filtros de coluna. Os mesmos foram implementados diretamente no arquivo, mas, caso seja necessário realizar esses filtros no banco de dados, por favor, me avise para que eu possa ajustar.

Estou à disposição para esclarecer qualquer dúvida!

