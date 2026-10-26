Esse projeto apresenta um site de musica onde você é capaz de filtrar pelo nome a musica desejada e fazer cadastro para liberar acesso de outras musicas.
O site conta com uma API feita com a linguagem C# (.NET) através do Entity Framework, e um banco de dados com o MySQL.

Pré Requisitos:

-------------------

** .NET SDK 10.0 **
**  MySQL Server ** 

-------------------

IMPORTANTE!!!

SIGA OS PASSOS ABAIXO:


-----------------------------------------------------------------------------------------------------------------------------
MySQL

    Para começar, crie seu banco de dados com o seguinte código no seu MySQL:

        CREATE DATABASE aqui_o_nome_que_desejar;

        USE nome_que_escolheu_para_o_banco;

    * Após inserir os códigos, não feche o MySQL ainda, deixe ele em segundo plano e prossiga as proximas etapas.

-------------------------------------------------------------------------------------------------------------------------------

Conexão

    ### Na pasta API, você encontrará o arquivo appSettings.json, nele você verá essa linha:

            "ConnectionStrings": {"conexao": "server=localhost;database=nome_do_seu_banco;user=root;password=SuaSenhaMySQL"},

        * Troque as informações genéricas (nome_do_seu_banco, SuaSenhaMySQL) por seus dados reais para prosseguir com a conexão.

---------------------------------------------------------------------------------------------------------------------------------

.NET

    Tenha a versão SDK .NET 10.0

    ### Verifique se você tem o Entity Framework Tools

        Abra o terminal e digite:
        
                dotnet ef


        * se já tem instalado, insira:

                dotnet tool update --global dotnet-ef


        * Se não tiver o ef instalado e der erro, digite:

                dotnet tool install --global dotnet-ef

        
    ### Após a etapa anterior, insira isso no seu terminal:

        dotnet ef database update

    
    ### Após todas as etapas, insira no terminal:

        dotnet run

-------------------------------------------------------------------------------------------------------------------------

MySQL

    ### Volte para seu banco e insira o seguinte código:

        INSERT INTO musica (caminho)
        VALUES
            ('musica-01.mp3'),
            ('musica-02.mp3'),
            ('musica-03.mp3'),
            ('musica-04.mp3'),
            ('musica-05.mp3'); 

------------------------------------------------------------------------------------------------------------------------

    
