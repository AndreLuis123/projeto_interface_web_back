
# Módulo BackEnd - Tarefa Interface WEB -- StackX

## Objetivo

- Criar uma interface web que consuma os dados da API [Random User Generator](http://randomuser.meLinks)

### Recursos utilizados

- Persisência de dados
  - Banco de dados não relacional (NoSQL) `MongoDB`
  - Biblioteca `Mongoose`, para definição da estrutura de dados usando esquema, validação e operações `CRUD`

- Desenvolvimento da página WEB
  - Template engine `EJS`

### Clonando o projeto

- Requsitos necessários
  - Ter o `Git` instalado localmente
    - [Guia para download e instalação](https://git-scm.com/docs)

  - Ter uma conta no `GitHub`
    - [Guia para criar conta](https://docs.github.com/pt)

- Clone por `HTTPS`
  - ```git clone https://github.com/AndreLuis123/projeto-interface-web.git```

- Clone por `SSH`
  - ```git clone git@github.com:AndreLuis123/projeto-interface-web.git```

### Executando projeto

- Requisito necessário ter o `NodeJs` instalado localmente
  - [Guia para download e instalação](https://nodejs.org/en/download)

- Acessar local do projeto clonado/baixado
  - ```interface-web```

- Instalar dependências
  - ```npm i``` ou ```npm install```

- Gerar string de conexão do MongoDB para manipulação de dados;

- Instruções para o arquivo que armazenará as informações para conexão com DB e porta
  - Na raiz do projeto, criar um arquivo denomindado `.env`
  
  - Adicionar no arquivo a string de conexão para o DB `MongoDB`
    - ```MONGO_URI=substituir-com-sua-string-de-conexao-com-o-banco-de-dados```
  
  - Adicionar no arquivo a porta que será servida a aplicação
    - ```PORT=3000```

- Executar servidor/aplicação
  - ```npm run start```

- Acessar interface pelo navegador
  - ```http://localhost:3000/```
# projeto_interface_web_1
# projeto_interface_web_back
# projeto_interface_web_back
