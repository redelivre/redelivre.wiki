A Rede Livre é uma plataforma web desenvolvida no WordPress.   
Para participar do desenvolvimento da Rede Livre é necessário montar um servidor local e instalar os softwares requeridos.

Requeriments:  
1) Instalar e configurar um servidor LAMP: Linux + Apache + Mysql + PHP   
2) Instalar o git, for clonning and so one  

git clone [redelivre url]

inside redelivre folder:  
Sync submodules with repos and correct branchs  
sh scripts/updatesubs.sh

config wp-config.php (wpmu)  
TODO: Sample

////////////////////append:////////////////  
define('WP_ALLOW_MULTISITE', true);  

and follow:  
http://codex.wordpress.org/Create_A_Network#Switching_between_subdomains_and_subfolders  
