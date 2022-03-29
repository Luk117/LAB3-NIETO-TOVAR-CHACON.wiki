# Verificaciones PUNTO 3 AL 5



### 3. Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada y documente lo encontrado.

Para verificar esto ingresamos a la consola de comandos de cada pc y utilizamos el comando ipconfig para verificar que las direcciones quedaran 
correctamente


PC1

![image](https://user-images.githubusercontent.com/78616272/160510834-5dc911ff-731b-4d16-91e5-40cb2a893228.png)

PC2

![image](https://user-images.githubusercontent.com/78616272/160510994-7458d53d-4867-4921-9bb7-65c9e2a7c3ac.png)

PC3

![image](https://user-images.githubusercontent.com/78616272/160511199-c3ab815b-26b1-4e80-9fa4-4496ca9a7abf.png)

PC4

![image](https://user-images.githubusercontent.com/78616272/160511284-298a16a2-3262-4a23-a4e2-ca8a9ac0488e.png)

PC5

![image](https://user-images.githubusercontent.com/78616272/160511382-bc4033b1-5982-4e0a-86a0-afea22491976.png)

PC6

![image](https://user-images.githubusercontent.com/78616272/160511514-8f154847-c9cf-418d-9de8-56c7dab9feca.png)


### 4.Verifique que se haya asignado correctamente las direcciones IP y que estén activas cada una de las interfaces del router R1. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada y documente lo encontrado.


Se utiliza el comando sh ip int brief para visualizar la configuracion:

![image](https://user-images.githubusercontent.com/78616272/160512477-68ebf08a-ab3c-4c88-b616-b0488d345ec4.png)



Router 1 tomo las configuraciones de ip como se evidencia aca

![image](https://user-images.githubusercontent.com/78616272/160509817-98cf2acc-5784-4add-b942-c96f046d79d4.png)


Switch 2 tambien tomo las configuraciones realizadas

![image](https://user-images.githubusercontent.com/78616272/160509869-bf171465-771a-4f7a-aec8-6a0e7e3bea4e.png)

### 5.Verifique que haya conectividad entre las PCs pertenecientes a la red LAN. ¿Qué comandos TCP/IP debe  utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? Capture la verificación realizada y documente lo encontrado

Para hacer esto desde el cmd de cada equipo podemos usar el comando ping con la ip del equipo al cual queremos probar la conexión. A continuación se hará la demostración comprobando la conexión del PC1 a todos los otros equipos, mostrando que los paquetes se reciben exitosamente y por ende hay conexión.

Así como se conecta el PC1 a cualquier equipo, el resto de terminales pueden hacerle ping a cualquier otro equipo con su ip

PC1 A PC2

![image](https://user-images.githubusercontent.com/78616272/160513536-48fa799c-e6d8-4d99-b7f9-5e584bb5fe9a.png)

PC1 A PC3

![image](https://user-images.githubusercontent.com/78616272/160513611-9c938ae9-3d60-422c-9991-1fc5659eb60d.png)

PC1 A PC4

![image](https://user-images.githubusercontent.com/78616272/160513682-4dccaa2b-7fc7-4303-827e-a4e926f0297a.png)

PC1 A PC5

![image](https://user-images.githubusercontent.com/78616272/160513765-fe0af95d-d321-42e1-83a7-9039a9c40a1e.png)

PC1 A PC6

![image](https://user-images.githubusercontent.com/78616272/160513929-3dae7979-1b44-43d6-99b8-ab81ad8ece1a.png)

PC1 A una direccion que no existe para probar que la conexion es autentica

![image](https://user-images.githubusercontent.com/78616272/160514019-9d13115f-7cfa-4860-b6ab-ef9f8323826e.png)








