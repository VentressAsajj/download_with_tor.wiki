# Instalación
```bash
apt-get install tor tor-geoipdb privoxy
```
# Configurando TOR
```bash
tor --hash-password passhere 
```
En el párrafo anterior hemos generado un hash de la clave ( passhere ) el cual lo debemos indicar en el fichero de configuración de tor.<p>
Copia el hash generado en el fichero **/etc/tor/torrc** y activa la autenticación en tor ( socks5 )
```bash
ControlPort 9051
HashedControlPassword generatedhash
```

# Configurando privoxy
Añade las siguientes lineas en el fichero de configuración de privoxy **/etc/privoxy/config**<p>
```bash
forward-socks5t   /               127.0.0.1:9050 .
listen-address  127.0.0.1:8118
``` 
Las siguientes lineas son opcionales<p>
```bash
keep-alive-timeout 600
default-server-timeout 600
socket-timeout 600
```
Reiniciamos servicios
```bash
service tor restart
service privoxy restart
```

# Test 
Comprueba que funciona el proxy y tor. Ejecuta los siguientes comandos. El primero te dará tu IP pública, el segundo la
ip del nodo de salida de tor, última te dará lo mismo que la anterior pero realizando la petición a través de el proxy (privoxy).    
```bash
curl http://ifconfig.me 
torify curl http://ifconfig.me
curl -x 127.0.0.1:8118 https://ifconfig.me
