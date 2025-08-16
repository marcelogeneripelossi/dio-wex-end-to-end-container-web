Este Passo a Passo simples ajuda a criar e executar uma aplicação web em um contêiner Apache usando o Docker Compose.
### Passo 1: Criar o Projeto
Primeiro, crie uma estrutura de diretórios para o seu projeto. Recomendamos que você organize os arquivos da seguinte forma:
````
my-web-app/
├── html/
│   └── index.html
└── docker-compose.yml
````
### Passo 2: Criar a Aplicação HTML
Dentro da pasta html, crie um arquivo chamado index.html. Este será o seu "Olá, Mundo". Você pode deixá-lo simples ou adicionar estilos e scripts para torná-lo mais robusto.
Exemplo de html/index.html:
````
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Aplicação Dockerizada</title>
    <style>
        body {
            font-family: sans-serif;
            background-color: #f0f0f0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            text-align: center;
        }
        .container {
            background-color: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        h1 {
            color: #333;
        }
        p {
            color: #666;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Olá, Mundo!</h1>
        <p>Minha primeira aplicação web rodando em um contêiner Apache.</p>
    </div>
</body>
</html>
````
### Passo 3: Criar o Arquivo Docker Compose
Agora, na raiz do seu projeto (my-web-app/), crie o arquivo docker-compose.yml. Este arquivo definirá o serviço do contêiner Apache.
Exemplo de docker-compose.yml:
````
# Define a versão do Docker Compose a ser usada
version: '3.8'

# Define os serviços (contêineres) que serão executados
services:
  # Nome do nosso serviço, pode ser qualquer coisa
  webserver:
    # A imagem Docker que queremos usar. 'httpd' é a imagem oficial do Apache
    image: httpd:latest
    # Mapeia a porta 8080 da sua máquina para a porta 80 do contêiner
    ports:
      - "8080:80"
    # Mapeia a pasta 'html' do seu projeto para a pasta de arquivos do Apache dentro do contêiner
    # O './' refere-se ao diretório atual onde o arquivo docker-compose.yml está
    volumes:
      - ./html:/usr/local/apache2/htdocs/
````
### Passo 4: Executar o Projeto com Docker Compose
Com os arquivos criados, abra o seu terminal na pasta raiz do projeto (my-web-app/) e execute o seguinte comando:
````
docker-compose up
````
Este comando fará o seguinte:
- Baixará a imagem do Apache (httpd) (se ainda não a tiver).
- Criará e iniciará o contêiner webserver.
- Mapeará o conteúdo da sua pasta html para o diretório de arquivos do Apache no contêiner.
Se tudo estiver correto, você verá a saída no terminal.

### Passo 5: Acessar a Aplicação
Abra seu navegador e navegue para o endereço http://localhost:8080. Você deverá ver a página "Olá, Mundo!" que você criou.

### Passo 6: Subir para o GitHub
1) Inicializar o Repositório Git:
````
git init
````
2) Adicionar os Arquivos:
````
git add .
````
3) Criar o Primeiro Commit:
````
git commit -m "feat: Adiciona Docker Compose para aplicação web em Apache"
````
4) Criar o Repositório no GitHub: Vá até o seu perfil no GitHub e crie um novo repositório vazio. Copie a URL.

5) Adicionar o Repositório Remoto:
````
git remote add origin <URL-do-seu-repositorio>
````
6) Fazer o Push dos Arquivos:
````
git push -u origin main
````
Pronto! Agora seu projeto está no GitHub e qualquer pessoa poderá cloná-lo, executar o ___docker-compose up___ e ter a aplicação rodando em segundos.
