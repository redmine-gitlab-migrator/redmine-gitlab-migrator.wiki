# Infraestructura de proyecto e infraestructuras de acceso

## Maquinas de produccion en Securitas

## Maquina windows cliente de VPN en AWS (cuenta sistemas)

Existe una maquina windows en amazon a la que se puede conectar por RDP. Algunos clientes no conectan biien, a mi el que mejjor resultado me da es xfreerdp

Datos

IP Elastica   54.76.100.244
User Administrator
PASS: 21ssdoki@#kdp+_AAOKLd0mda.ljsdkj                             ###El pass nuevo !!!

-Pass 7xel.6*roN52Nt5ITb5DGXmfiG!?MFm2-

S.O. windows server 2012 R2

<pre>
xfreerdp --ntlm --ignore-certificate /u:Administrator /p:'21ssdoki@#kdp+_AAOKLd0mda.ljsdkj' /v:54.76.100.244
</pre>

En macOS
<pre>
xfreerdp --ntlm --ignore-certificate -u Administrator -p '21ssdoki@#kdp+_AAOKLd0mda.ljsdkj' 54.76.100.244
</pre>



### Sw instalado

h4. Global Protect client.

!>01_gp_icon.png!

Se trata del cliente de VPN, al arrancar dice fallar la autenticacion y pregunta user y contraseña. Los usuarios y contraseñas están en el keepass.

El cliente se arranca y se queda desconectado en el Systray, hay que volverle a dar a conectar.

!02_ondemand.png!

!03_Connect.png!

A veces se queda como conectado pero enseguida se desconecta y  entra en un bucle de conexion y desconexion ... yo la unica manera que he encontrado de pararlo es apagar la maquina, sera que como es windows...

h4. Putty

!>06_putty_icon.png!
 
Es un cliente de SSH al arrancar muestra una lista de perfiles salvados, hay uno por cada maquna a la que se tiene acceso por SSH.

!putty_ssh_tunel.png!

Al pulsar aparecen las sesiones preconfiguradas, La sesion del servidor *tunel4all* (la unica que existe por el momento) tiene configurado un tunel local, que lleva del puerto 2211 de la maquina de windows al 22 de la maquina destino, por lo que con el puti abierto y autorizado, se puede tirar una conexion ssh contra esa maquina desde cualquier ordenador mediante

<pre>
ssh thckot1@54.76.100.244 -p 2211
       ^         ^             ^
    user        ip win    puerto windows tunelizado con putty
</pre>

<pre>
ssh thckot1@54.76.100.244 -p 2211 (es1webcom01v)
ssh thckot1@54.76.100.244 -p 2212 (es1webcom02v)
ssh thckot1@54.76.100.244 -p 2213 (es1wcapp01v)
ssh thckot1@54.76.100.244 -p 2214 (es1wcapp02v)
ssh thckot1@54.76.100.244 -p 2221 (es2webcom01v)
ssh thckot1@54.76.100.244 -p 2222 (es2webcom02v)
ssh thckot1@54.76.100.244 -p 2223 (es2wcapp01v)
ssh thckot1@54.76.100.244 -p 2224 (es2wcapp02v)
</pre>

h4. Tuneles para Apache/Varnish/MySQL


<pre>
Apache web:

   ssh -L8081:es1webcom01v:8081 thckot1@54.76.100.244 -p 2211 (http://localhost:8081/)
   ssh -L8443:es1webcom02v:443 thckot1@54.76.100.244 -p 2212 (http://localhost:8443/)

Varnish:

   ssh -L8080:es1webcom01v:80 thckot1@54.76.100.244 -p 2211 (http://localhost:8080/)

Apache app:

   ssh -L8080:es1wcapp01v:8080 thckot1@54.76.100.244 -p 2211 (http://localhost:8080/)

MySQL

   ssh -L3306:es1wcmysql01v:3306 thckot1@54.76.100.244 -p 2211 (mysql -u USER -h localhost -P3306 -p)

</pre>

h4. FreeSSD

Se trata de un servidor de SSH de prueba. Permite acceder por SSH sin llear a ver la consola RDP para nada Esta configurado paraa servier en el puerto 2112

h4. Paquetes instalados:

php.x86_64                                                                        5.3.3-27.el6_5                                                              @public_ol6_latest
php-cli.x86_64                                                                    5.3.3-27.el6_5                                                              @public_ol6_latest
php-common.x86_64                                                                 5.3.3-27.el6_5                                                              @public_ol6_latest
php-devel.x86_64                                                                  5.3.3-27.el6_5                                                              @public_ol6_latest
php-gd.x86_64                                                                     5.3.3-27.el6_5                                                              @public_ol6_latest
php-mysql.x86_64                                                                  5.3.3-27.el6_5                                                              @public_ol6_latest
php-pdo.x86_64                                                                    5.3.3-27.el6_5                                                              @public_ol6_latest
php-pear.noarch                                                                   1:1.9.4-4.el6                                                               @public_ol6_latest
php-pecl-apc.x86_64                                                               3.1.9-2.el6                                                                 @public_ol6_latest
php-xml.x86_64                                                                    5.3.3-27.el6_5                                                              @public_ol6_latest
mysql.x86_64                                                                       5.1.73-3.el6_5                                                             @public_ol6_latest
mysql-libs.x86_64                                                                  5.1.73-3.el6_5                                                             @ol6_latest       
httpd.x86_64                                                                   2.2.15-31.0.1.el6_5                                                            @public_ol6_latest
httpd-tools.x86_64                                                             2.2.15-31.0.1.el6_5                                                            @public_ol6_latest
varnish.x86_64                                                                          3.0.5-1.el5.centos                                                          @varnish-3.0
varnish-libs.x86_64                                                                     3.0.5-1.el5.centos                                                          @varnish-3.0
varnish-release.noarch                                                                  3.0-1                                                                       installed