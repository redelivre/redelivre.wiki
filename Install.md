A Rede Livre é uma plataforma web desenvolvida no WordPress.   
Para participar do desenvolvimento da Rede Livre é necessário montar um servidor local e instalar os softwares requeridos.

Requeriments:  
1) Instalar e configurar um servidor LAMP: Linux + Apache + Mysql + PHP5 (recommended mods: gd, pdo, mysql, curl)
2) Instalar o git, for cloning and so one  

git clone https://github.com/redelivre/redelivre.git

inside redelivre folder:  
Sync submodules with repos and correct branchs  
sh scripts/updatesubs.sh

**PS: a #RedeLivre devido a algumas melhorias de gestão feitas no WordPress (mu-plugins e não core) e alguns plugins suporta somente o uso no formato subdomínio**

# O primeiro exemplo de wp-config.php (wpmu), para instalar a rede

	<?php
	/** 
	 * As configurações básicas do WordPress.
	 *
	 * Esse arquivo contém as seguintes configurações: configurações de MySQL, Prefixo de Tabelas,
	 * Chaves secretas, Idioma do WordPress, e ABSPATH. Você pode encontrar mais informações
	 * visitando {@link http://codex.wordpress.org/Editing_wp-config.php Editing
	 * wp-config.php} Codex page. Você pode obter as configurações de MySQL de seu servidor de hospedagem.
	 *
	 * Esse arquivo é usado pelo script ed criação wp-config.php durante a
	 * instalação. Você não precisa usar o site, você pode apenas salvar esse arquivo
	 * como "wp-config.php" e preencher os valores.
	 *
	 * @package WordPress
	 */

	// ** Configurações do MySQL - Você pode pegar essas informações com o serviço de hospedagem ** //
	/** O nome do banco de dados do WordPress */
	define('DB_NAME', 'nomedoBD');

	/** Usuário do banco de dados MySQL */
	define('DB_USER', 'username_here');

	/** Senha do banco de dados MySQL */
	define('DB_PASSWORD', 'password_here');

	/** nome do host do MySQL */
	define('DB_HOST', 'localhost');

	/** Conjunto de caracteres do banco de dados a ser usado na criação das tabelas. */
	define('DB_CHARSET', 'utf8');

	/** O tipo de collate do banco de dados. Não altere isso se tiver dúvidas. */
	define('DB_COLLATE', '');

	/**#@+
	 * Chaves únicas de autenticação e salts.
	 *
	 * Altere cada chave para um frase única!
	 * Você pode gerá-las usando o {@link https://api.wordpress.org/secret-key/1.1/salt/ WordPress.org secret-key service}
	 * Você pode alterá-las a qualquer momento para desvalidar quaisquer cookies existentes. Isto irá forçar todos os usuários a fazerem login novamente.
	 *
	 * @since 2.6.0
	 */
	define('AUTH_KEY',         'put your unique phrase here');
	define('SECURE_AUTH_KEY',  'put your unique phrase here');
	define('LOGGED_IN_KEY',    'put your unique phrase here');
	define('NONCE_KEY',        'put your unique phrase here');
	define('AUTH_SALT',        'put your unique phrase here');
	define('SECURE_AUTH_SALT', 'put your unique phrase here');
	define('LOGGED_IN_SALT',   'put your unique phrase here');
	define('NONCE_SALT',       'put your unique phrase here');

	/**#@-*/

	/**
	 * Prefixo da tabela do banco de dados do WordPress.
	 *
	 * Você pode ter várias instalações em um único banco de dados se você der para cada um um único
	 * prefixo. Somente números, letras e sublinhados!
	 */
	$table_prefix  = 'wp_';


	/**
	 * Para desenvolvedores: Modo debugging WordPress.
	 *
	 * altere isto para true para ativar a exibição de avisos durante o desenvolvimento.
	 * é altamente recomendável que os desenvolvedores de plugins e temas usem o WP_DEBUG
	 * em seus ambientes de desenvolvimento.
	 */
	define('WP_DEBUG', true); // Debug

	////////////////////append:////////////////  
	define('WP_ALLOW_MULTISITE', true);
	/* Isto é tudo, pode parar de editar! :) */

	/** Caminho absoluto para o diretório WordPress. */
	if ( !defined('ABSPATH') )
		define('ABSPATH', dirname(__FILE__) . '/');
	
	/** Configura as variáveis do WordPress e arquivos inclusos. */
	require_once(ABSPATH . 'wp-settings.php');

Sigua os passos para instalação da rede:
http://codex.wordpress.org/Create_A_Network#Switching_between_subdomains_and_subfolders  

# Segundo, depois da instalação da rede:

	<?php
	/** 
	 * As configurações básicas do WordPress.
	 *
	 * Esse arquivo contém as seguintes configurações: configurações de MySQL, Prefixo de Tabelas,
	 * Chaves secretas, Idioma do WordPress, e ABSPATH. Você pode encontrar mais informações
	 * visitando {@link http://codex.wordpress.org/Editing_wp-config.php Editing
	 * wp-config.php} Codex page. Você pode obter as configurações de MySQL de seu servidor de hospedagem.
	 *
	 * Esse arquivo é usado pelo script ed criação wp-config.php durante a
	 * instalação. Você não precisa usar o site, você pode apenas salvar esse arquivo
	 * como "wp-config.php" e preencher os valores.
	 *
	 * @package WordPress
	 */

	// ** Configurações do MySQL - Você pode pegar essas informações com o serviço de hospedagem ** //
	/** O nome do banco de dados do WordPress */
	define('DB_NAME', 'nomedoBD');

	/** Usuário do banco de dados MySQL */
	define('DB_USER', 'username_here');

	/** Senha do banco de dados MySQL */
	define('DB_PASSWORD', 'password_here');

	/** nome do host do MySQL */
	define('DB_HOST', 'localhost');

	/** Conjunto de caracteres do banco de dados a ser usado na criação das tabelas. */
	define('DB_CHARSET', 'utf8');

	/** O tipo de collate do banco de dados. Não altere isso se tiver dúvidas. */
	define('DB_COLLATE', '');

	/**#@+
	 * Chaves únicas de autenticação e salts.
	 *
	 * Altere cada chave para um frase única!
	 * Você pode gerá-las usando o {@link https://api.wordpress.org/secret-key/1.1/salt/ WordPress.org secret-key service}
	 * Você pode alterá-las a qualquer momento para desvalidar quaisquer cookies existentes. Isto irá forçar todos os usuários a fazerem login novamente.
	 *
	 * @since 2.6.0
	 */
	define('AUTH_KEY',         'put your unique phrase here');
	define('SECURE_AUTH_KEY',  'put your unique phrase here');
	define('LOGGED_IN_KEY',    'put your unique phrase here');
	define('NONCE_KEY',        'put your unique phrase here');
	define('AUTH_SALT',        'put your unique phrase here');
	define('SECURE_AUTH_SALT', 'put your unique phrase here');
	define('LOGGED_IN_SALT',   'put your unique phrase here');
	define('NONCE_SALT',       'put your unique phrase here');

	/**#@-*/

	/**
	 * Prefixo da tabela do banco de dados do WordPress.
	 *
	 * Você pode ter várias instalações em um único banco de dados se você der para cada um um único
	 * prefixo. Somente números, letras e sublinhados!
	 */
	$table_prefix  = 'wp_';


	/**
	 * Para desenvolvedores: Modo debugging WordPress.
	 *
	 * altere isto para true para ativar a exibição de avisos durante o desenvolvimento.
	 * é altamente recomendável que os desenvolvedores de plugins e temas usem o WP_DEBUG
	 * em seus ambientes de desenvolvimento.
	 */
	define('WP_DEBUG', true); // Debug

	/** RedeLivre
	define('DOMAIN_CURRENT_SITE', 'redelivre.localhost' );
	define( 'MULTISITE', true );
	define( 'SUBDOMAIN_INSTALL', true );
	$base = '/';
	define( 'PATH_CURRENT_SITE', '/' );
	define( 'SITE_ID_CURRENT_SITE', 1 );
	define( 'BLOG_ID_CURRENT_SITE', 1 );
	/**
	 * Redirect to page below when user try to access
	 * a subdomain that doesn't exist.
	 */
	define('NOBLOGREDIRECT', 'http://redelivre.localhost');

	define( 'SUNRISE', 'on' );

	/** FIM RedeLivre */

	////////////////////append:////////////////  
	define('WP_ALLOW_MULTISITE', true);
	/* Isto é tudo, pode parar de editar! :) */

	/** Caminho absoluto para o diretório WordPress. */
	if ( !defined('ABSPATH') )
		define('ABSPATH', dirname(__FILE__) . '/');
	
	/** Configura as variáveis do WordPress e arquivos inclusos. */
	require_once(ABSPATH . 'wp-settings.php');


