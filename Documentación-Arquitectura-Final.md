## Vista Funcional
![](https://res.cloudinary.com/drfggfn8f/image/upload/v1589176224/jypj9rxrxnklzf5s8f9w.png)

En este diagrama se muestran los diferentes componentes de la arquitectura de la aplicación y las interfaces o conectores que existen entre ellos. Las decisiones más importantes a destacar en este diagrama son el uso de un webhook para que el servicio B notifique al servicio A que ya acabó de procesar un subproceso y el uso de web sockets para que el servicio A notifique al cliente web. Las ventajas de usar el webhook, es que es una comunicación más directa entre los 2 servicios lo que favorece la latencia. Sin embargo, existe un trade-off ya que esto genera un mayor acoplamiento entre los 2 componentes, pero como el requerimiento era ofrecer un servicio en tiempo real, se decidió favorecer la latencia. De igual manera, el uso se websockets permite llevar la información al cliente en un tiempo cercano al real.

## Vista de Despliegue
![](https://res.cloudinary.com/drfggfn8f/image/upload/v1589175798/cvlokrmcdcpust3msgbq.png)

## Vista de Información
![](https://res.cloudinary.com/drfggfn8f/image/upload/v1589175798/ne7p4tlsjzuwh2cjwlin.png)