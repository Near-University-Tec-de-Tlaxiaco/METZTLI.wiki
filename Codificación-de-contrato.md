1. Para iniciar a desarrollar nuestro contrato inteligente debemos tener en cuenta que necesitamos algunos requerimientos muy importantes.
Instalamos Ubuntu en nuestra maquina Windows para poder tener acceso a su consola y a si tener una mejor facilidad de trabajo.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/1.png)

2. Tenemos que tener instalado NodeJS, podemos ejecutar el siguiente comando para su instalación. 
* * sudo apt-get install nodejs 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/2.png)
![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/3.png)

3. Un dato que debemos tener en cuenta es que debemos tener instalado el gestor de paquetes NPM, para instalarlo solo debemos ejecutar el siguiente comando: sudo apt install nodejs

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/4.png)

4. Instalamos Yarn, con ayuda de la consola de Ubuntu, ejecutando el siguiente comando.
* * sudo npm install -g yarn

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/5.png)
![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/6.png)

5. Instalamos NEAR-CLI 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/7.png)

6. Instalamos la siguiente herramienta en nuestro Visual Studio Code 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/8.png)

7. Instalamos el plugin para poder trabajar con WebAssembly en Visual Studio Code 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/9.png)

* ###  CODIFICACION 
1.  Creamos un nuevo proyecto en nuestro editor de código favorito 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/10.png)

2. Para iniciar creamos una carpeta la cual la podemos nombrar como gustemos, en nuestro caso vamos a nombrar nuestra carpeta como “assembly” para hacer referencia a nuestro código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/11.png)

3. Creación de nuestro archivo tipo .JSON: Este archivo de configuración proporciona opciones y configuraciones de CLI para AssemblyScript. 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/12.png)

4. Cuerpo de nuestro JSON para compilar con CLI

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/13.png)

5. Creamos ahora un archivo JSON pero dentro de nuestra carpeta de trabajo, mejor dicho, dentro de nuestra carpeta donde tendremos el código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/14.png)

6. Este archivo tiene como objetivo especificar las opciones del compilador y los archivos de nivel raíz que son necesarios para compilar proyectos de TypeScript.assemblyassembly/tsconfig.json

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/15.png)

7. Creamos en nuestro directorio el archivo as_types.d.ts que se utiliza para definir los tipos que se utilizaran en nuestro proyecto.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/16.png)

8. Insertamos el siguiente código.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/17.png)

9. Debemos ejecutar el siguiente comando para inicializar nuestro proyecto 
* * yarn init

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/18.png)

10. Creamos una clase con el nombre “model” esto representa el manejo de datos y la lógica de nuestro negocio. 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/19.png)

11. Esta clase representa un producto que se puede listar en un mercado. Contiene propiedades básicas que se necesitan para definir un producto.
* Nuestros contratos inteligentes necesitarán almacenar datos en la cadena de bloques. NEAR ofrece diferentes opciones de almacenamiento dependiendo del caso de uso y el tipo de datos.
* Usaremos la clase que ofrece una gran API para almacenar y recuperar datos de la cadena de bloques. Podemos elegir entre los siguientes tipos de colección:Storagenear-sdk-as
> * PersistentMap - una estructura de datos clave-valor.
> * PersistentVector - una estructura de datos similar a una matriz.
> * PersistentDeque - una cola bidireccional.
> * PersistentUnorderedMap - similar pero con funciones adicionales útiles que nos permiten iterar sobre claves, valores, entradas.PersistentMap
Importamos la clase 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/20.png)

12. Creamos la lógica de nuestro negocio en nuestro caso crearemos una clase producto la cual tiene como función almacenar los atributos etc del producto de la tienda.

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/21.png)

13. Agregamos algunos de sus atributos 

![](https://github.com/Near-University-Tec-de-Tlaxiaco/METZTLI/blob/main/22.png)

14. 