📄 Configuração do Diretório /ws no Apache + connectdb.php
📁 1. Mover a pasta ws para o diretório do Apache

No Windows (com XAMPP, WAMP ou Apache standalone), o diretório raiz normalmente é:

C:\xampp\htdocs\


ou

C:\Program Files\Apache24\htdocs\


No Linux (ex.: Ubuntu):

/var/www/html/


👉 Você precisa que a pasta ws fique acessível como:

http://localhost/ws/


Portanto, mova a pasta de:

C:\Users\mmaurin\Desktop\ws


para:

C:\xampp\htdocs\ws


(ou o caminho equivalente ao htdocs do seu Apache)

🌐 2. Testar acesso pelo navegador

Depois de mover, acesse no navegador:

http://localhost/ws/


Se listar os arquivos ou mostrar sua API (ex.: http://localhost/ws/teste.php), está funcionando ✅

Se aparecer erro 403 ou 404, verifique:

Permissões da pasta

Nome correto (ws minúsculo)

Que o Apache está rodando

🧠 3. Criar / Configurar o arquivo connectdb.php

Na raiz da pasta ws, crie ou edite o arquivo connectdb.php:

<?php
	define("HOSTNAME","localhost");      // Endereço do servidor MySQL
	define("USERNAME","usuario_teste");  // Nome de usuário do banco
 	define("PASSWORD","senha_teste");    // Senha do banco
	define("DATABASE","banco_teste");    // Nome do banco de dados

	$dbhandle = new mysqli(HOSTNAME, USERNAME, PASSWORD, DATABASE)
		or die("Erro ao conectar no banco de dados");

	// Define charset UTF-8
	$dbhandle->set_charset("utf8");
?>


👉 Importante:

Use valores reais somente no servidor, mas nunca em exemplos públicos.

Não deixe espaços ou BOM no início do arquivo.

Esse connectdb.php será incluído em todos os scripts .php que precisarem acessar o MySQL.

🔗 4. Exemplo de uso em um script

Exemplo de ws/teste.php:

<?php
	include_once("connectdb.php");

	$result = $dbhandle->query("SELECT 'Conexão OK' AS msg");
	$row = $result->fetch_assoc();
	echo $row['msg'];
?>


Acesse no navegador:

http://localhost/ws/teste.php


Se estiver tudo certo, verá:

Conexão OK

📌 Dica Extra

Se estiver em Linux, garanta que o Apache tem permissão de leitura na pasta ws:

sudo chown -R www-data:www-data /var/www/html/ws
sudo chmod -R 755 /var/www/html/ws
