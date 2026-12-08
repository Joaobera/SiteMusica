Este projeto contém uma estrutura simples com frontend (HTML, CSS e JS) para tornar atrativa a interação com uma API em C# (.NET) que busca o caminho das musicas no banco de dados MySQL.

------------------------------------------------------------------------------------------------------------------------------------------------

ATENÇÃO!!!

    Para conseguir rodar o projeto, é necessário ter o Docker Desktop em seu dispositivo!

------------------------------------------------------------------------------------------------------------------------------------------------

Com o Docker Desktop instalado e configurado, deixe ele aberto em segundo plano.

Abra seu terminal e acesse a pasta SiteMusica (a pasta do projeto, não esqueça de baixar os arquivos).

No terminal, com a pasta SiteMusica acessada, digite:

    docker compose up -d

Após isso, digite no terminal:

    docker compose ps

Ele deverá mostrar três containers se tudo ocorreu corretamente.

------------------------------------------------------------------------------------------------------------------------------------------------

Com os containers configurados, agora é preciso inserir os registros na tabela Musica.

No seu terminal, digite:

    docker exec -it mysqldb_container mysql -uroot -pteste meu_banco 

No seu terminal terá uma mensagem te informando que você entrou no monitor do MySQL.

Nesse novo caminho, digite:

    INSERT INTO Musica (caminho)
    VALUES 
        ('musica-01.mp3'),
        ('musica-02.mp3'),
        ('musica-03.mp3'),
        ('musica-04.mp3'),
        ('musica-05.mp3');

Com os registros inseridos, digite no terminal:

    exit;

------------------------------------------------------------------------------------------------------------------------------------------------

Tendo terminado as etapas anteriores, abra seu navegador de preferência.

Com o navegador aberto, digite na URL:

    localhost:3000

Com isso feito, aumente o volume, ouça as musicas e analise a seção de cadastro.

------------------------------------------------------------------------------------------------------------------------------------------------




    



