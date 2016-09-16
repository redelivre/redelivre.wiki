Redelivre com o seu Domínio (ex.: projeto foo):

Vc cria na redelivre o foo.redelivre.org.br
e então você quer que o foo.redelivre.org.br vire o foo.com.br, por exemplo
primeiro o a.com.br tem que apontar para redelivre, 2 maneira normalmente usamos

1) DNS da redelivre, vc pede o cadastro e daí incluimos nos nossos servidor e daí é só configurar o dns raiz,
q normalmente é o registro.br para ns1.redelivre.org.br e ns2.redelivre.org.br

2) caso vc tenha acesso ao servidor de DNS já existente, basta criar entradas cname para redelivre.org.br
PS: Migração de DNS para redelivre com e-mail: A redelivre não tem serviço de e-mail, ao migrar o seu dominio para redelivre, se ele tiver um serviço de e-mail (@foo.com.br),
a configuração tem q ser informada antes da migração, para que os servidores de DNS da redelivre possam ser adequados e aponter corretamente

Configurando o seu site:

1. Acesse o painel, e va em ferramentas->Domain Mapping ou adicione a url do site redelivre /wp-admin/tools.php?page=domainmapping,
no nosso exemplo: http://foo.com.br/wp-admin/tools.php?page=domainmapping

2. Adicione o dominio, certificando que não tem espaços, barras ou http://, tem que ser para o nosso exemplo foo.com.br,
cuidado NÃO pode ser "http://foo.com.br" ou "foo.com.br/" ou " foo.com.br" ou "foo.com.br "
Dica, não marque a caixa "Primary domain for this blog" até que vc tenha certeza que o site foo.com.br está abrindo o foo.redelivre.com.br, pois se vc marcar,
vai peder acesso até que esteja apontando, lembrando que DNS tem tempo de propagação que pode ser configurado 1s a até 2 dias, mas normalmente leva entorno de 15min a 2 horas

3. Adicione o domínio com www (www.foo.com.br) a não ser que não queira acessar usando www, se quiser inclusive ele poder ser o primário ao invés do sem www


FAQ:

P1) Posso apontas abacaxi.foo.com.br para um site da redelivre?

R1) Sim, basta no DNS do foo.com.br configurar um cname de abacaxi.foo.com.br para redelivre.org.br, caso o DNS esteja na redelivre, pedir configuração prévia


P2) Posso apontas foo.com.br/abacaxi para um site da redelivre?

R2) Não, a não ser q seja um redirecionamento


P3) Marquei "Primary domain for this blog" e o DNS não estava certo ainda, o que eu faço?

R3) Pedir ajuda a um superadmin, se vc for um superadmin, acesse o painel da rede->Configurações->Domains (/wp-admin/network/settings.php?page=dm_domains_admin), ache o seu domínio (foo.com.br) e exclua