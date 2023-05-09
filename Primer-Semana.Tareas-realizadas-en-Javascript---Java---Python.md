Pagina 1:

Javascript
Clase 1 Ciclos / Andrea Llavel
//while significa mientras
let contador = 0;
while(contador < 3){
    console.log(contador);
    contador++;     
}
console.log("Fin del ciclo while");      

//do while
let conteo = 0;
do{
    console.log(conteo);
    conteo++;         
}  while(conteo < 3);
  console.log("Fin de ciclo do while");

  //for
  for( let contando = 0; contando < 3; contando++){
    console.log(contando);
  }
  console.log("Fin del ciclo for");

  //Palabra Reservada Break
  for(let contando = 0; contando < 10; contando++){
    if(contando % 2 == 0){
        console.log(contando);
        break;
    }
  }
  console.log("Termina el ciclo al encontrar el primer numero par");

  //Palabra Reservada Continue y Etiquetas Labels
  inicio:
  for(let contando = 0; contando < 10; contando++){
    if(contando % 2 !== 0){
        break inicio;   //ir a la siguiente interacion   
    }
    console.log(contando);
  }
  console.log("Termina el ciclo ");

  
//Etiquetas Labels no estan recomendadas, pero conocerlas y saber el funcionamiento 
//para cambiar el programa para encontrar otras soluciones.

Clase 2 Arreglos /Roberto Perez Bertoli
//let autos = new Array('Ferrari', 'Renault', 'BMW');
const autos = ['Ferrari', 'Renault', 'BMW'];
console.log(autos);

//recorremocs los elementos de un arreglo

console.log(autos[0]);

for(let i=0; i < autos.length;i++){
console.log(i+ ' : '+autos[i]);
};

// Modificamos los elementos del arreglo
autos[1] = 'Citroen';
// Agregamos nuevos elementos al arreglo

autos.push('Audi');// el elemento se agrega al final
console.log(autos);

//Otras formas de agregar elementos al arreglo
autos[autos.length] = 'Plymouth';
console.log(autos);

//Como preguntar si es un arreglo
console.log(Array.isArray(autos));//Devuelve booleano

## Python

Clase 2 Python Manejo de Archivos / Andrea Llavel
# Tarea realizada por Andrea Llavel
# ............**** manejo_archivos.py..........*
# declaramos una variable  
prueba :                        #Crear un archivo a través del método abierto
    archivo  =  open ( 'prueba.txt' , 'w' , encoding = 'utf8' )    # w significa escribir
    archivo _ write ( 'Programamos con diferentes tipos de archivos, ahora txt. \n ' )
    archivo _ write ( 'Los acentos son importantes para las palabras \n ' )
    archivo _ write ( 'como por ejemplo: accion, ejecucion y produccion \n ' )
    archivo _ write ( 'Las letras son: \n r read leer, \n a append anexa, \n w write escribe, \n x crea un archivo' )
    archivo _ write ( ' \n t es para texto o texto, \n b archivos binarios, \n w+ lee y escribe son iguales r+ \n ' )
    archivo _ escribe ( 'Saludos a todos los alumnos de la Tecnicatura \n ' )
    archivo _ escribe ( 'Con esto terminamos' )
excepto  Excepción  como  e :
    imprimir ( e )
finalmente :        #siempre se ejecuta
    archivo _ cerrar ()       # Con esto se debe cerrar el archivo
#archivo.write('Todo quedo perfecto') /este es un error input action excetion
# .......***** Leer_archivo-py.......*****
# para leer un archivo read es el mod por defecto
archivo  =  open ( 'prueba.txt' , 'r' , encoding = 'utf8' )   #las letras son : r(read),a(append),w(write),x(crea)
# imprimir(archivo.leer())
#vamos anexar mas informacion y crea el archivo que no existe con la letra "a"
#print(archivo.read(16))
#print(archivo.read(10)) #Continuamos con la linea anterior
#print(archivo.readline()) #Nos muestra solo la primera linea escrita
#print(archivo.readline()) #Nos muestra la segunda línea de archivos
#No es necesario especificar la ruta de nuestro archivo, pero en caso de que
#se necesita hay que especificarlo.Por ejemplo buscar la ruta para encontrar el archivo,ejemplo c:\\
#vamos a iterar el archivo, cada una de las lineas
#para linea en archivo:
#print(linea): iteramos todos los elementos del archivo
#print(archivo.readlines()[11])
#Anexamos informacion, copiamos a otro
archivo2  =  abrir ( 'copia.txt' , 'w' , codificación = 'utf8' )
archivo2 . escribir ( archivo . leer ())
archivo _ close ()     #Cerramos el primer archivo
archivo2 . cerrar ()    #Cerramos el segundo archivo

print ( 'Se ha terminado el proceso de leer y copiar archivos' )
#Las veces que nosotros copiamos , se anexa a lo que ya estaba copiado
#Si ejecutamos "w" en lugar de "a" quitara el acceso de archivo que tenia
# ..........***** ManejoArchivos.py******...........
clase  ManejoArchivos :
    def  __init__ ( self , nombre ):
        uno mismo nombre  =  nombre

    def  __enter__ ( auto ):
        print ( 'Obtenemos el recurso' . center ( 50 , '-' ))
        uno mismo nombre  =  open ( self . nombre , 'r' , encoding = 'utf8' )     #Encapsulamos el codigo dentro del metodo
        devolverse  a uno mismo . nombre
    def  __exit__ ( self , tipo_exception , valor_exception , traza_error ):
        print ( 'cerramos el recurso' . center ( 50 , '-' ))
        si  uno mismo . nombre :
            uno mismo nombre . cerrar ()    #Cerramos ahí el archivo
   # ........... ***archivos_con_con.py***..............
   from  ManejoArchivos  import  ManejoArchivos
#Manejo de Contexto con: sintaxis simplificada, abre y cierra el archivo
#con open('prueba.txt', 'r', encoding='utf8') como archivo:
    #La ventaja de with es que abre el archivo, pero tambien lo cierra
    #Con esta sintaxis se va a cerrar de manera automatica el archivo
    #se lo conoce como context manager o administrador de recursos
#print(archivo.leer())
    #No hace falta intentarlo, ni el finalmente
    #En este contexto de with lo que se ejecuta de manera automatica
    #Son los metodos: __enter__ ,es donde se abre el archivo.
    #Otro metodo es el que cierra el archivo: __exit__.

con  ManejoArchivos ( 'prueba.txt' ) como  archivo :
    imprimir ( archivo . leer ())
    # ............. ***prueba.txt***....................
    Programamos  con  diferentes  tipos  de  archivos , ahora  txt .
Los  acentos  son  importantes  para  las  palabras
como  por  ejemplo : accion , ejecucion  y  produccion
Las  letras  son :
r  leer  leer ,
un  apéndice  anexo ,
escribimos  escribe , _ 
x  crea  un  archivo
t  es  para  texto  o  text ,
b  archivos  binarios ,
w +  lee  y  escribe  son  iguales  r +
Saludos  a  todos  los  alumnos  de  la  Tecnicatura
Con  esto  terminamos
# ...............***copia.txt***.................
Programamos  con  diferentes  tipos  de  archivos , ahora  txt .
Los  acentos  son  importantes  para  las  palabras
como  por  ejemplo : accion , ejecucion  y  produccion
Las  letras  son :
r  leer  leer ,
un  apéndice  anexo ,
escribimos  escribe , _ 
x  crea  un  archivo
t  es  para  texto  o  text ,
b  archivos  binarios ,
w +  lee  y  escribe  son  iguales  r +
Saludos  a  todos  los  alumnos  de  la  Tecnicatura
Con  esto  terminamos

Clase  3 Proyecto catalogo de peliculas / Rocio Pulitta
#Pelicula.py
clase  Pelicula :
    def  __int__ ( self , nombre ):
        uno mismo _nombre  =  nombre

    def  __str__ ( uno mismo ):
        return  f'Pelicula: { self . _nombre } '

    @ propiedad
    def  nombre ( self ):
        devolverse  a uno mismo . _nombre

    @ nombre . setter
    def  nombre ( self , nombre ):
        uno mismo _nombre  =  nombre
        
 
 #Catalogo_Peliculas.py
 importar  sistema operativo

clase  CatalogoPeliculas :

    ruta_archivo  =  'pelicula.txt'

    @ método de clase
    def  agregar_peliculas ( cls , pelicula ):
        con  open ( cls . ruta_archivo , 'a' , encoding = 'utf8' ) como  archivo :
            archivo _ write ( 'f{pelicula.nombre} \n ' )

    @ método de clase
    def  listar_peliculas ( cls ):
        con  open ( cls . ruta_archivo , 'r' , encoding = 'utf8' ) como  archivo :
            print ( f'Catálogo de peliculas ' . center ( 50 , '-' ))
            imprimir ( archivo . leer ())


    @ método de clase
    por defecto  eliminar_peliculas ( cls ):
        os _ eliminar ( cls . ruta_archivo )
        print ( f'archivo eliminado : { cls . ruta_archivo } ' )
        
        
#test_catalogo_pelicula
del  dominio . Peliculas  importacion  Peliculas
de  servicio . catalogo_peliculas  import  CatalogoPeliculas  as  cp

opción  =  Ninguno
while  opción  !=  4 :
    prueba :
        print ( 'Opciones:' )
        print ( '1. Agregar Pelicula' )
        print ( '2. Listar las peliculas' )
        print ( '3. Eliminar catalogo de peliculas' )
        imprimir ( '4. Salir' )
        opcion  =  int ( input ( 'Digite una opcion de menu (1-4): ' ))
        si  opcion  ==  1 :
            nombre_pelicula  =  input ( 'Digite el nombre de la pelicula:' )
            pelicula  =  Pelicula ( nombre_pelicula )
            cp _ agregar_peliculas ( pelicula )
        elif  opcion  ==  2 :
            cp _ listar_peliculas ()
        elif  opcion  == 3 :
            cp _ eliminar_peliculas ()
    excepto  Excepción  como  e :
        print ( f'Ocurrió un error de tipo: { e } ' )
        opción  =  Ninguno
    más :
        print ( 'Salimos del programa...' )

Clase 4 Postgresql y Python / Roberto Perez Bertoli
Roberto Perez Bertoli
import psycopg2

try:
    connection=psycopg2.connect(
        host = 'localhost',
        user = 'postgres',
        password = 'xxxxxx',
        database = 'test bd'
    )
    print('conexion exitosa')
    cursor=connection.cursor()
    cursor.execute("SELECT version()")
    row = cursor.fetchone()
    print(row)
    cursor.execute("SELECT * FROM persona")
except Exception as ex:
    print(ex)
 ## Java
Clase 1 Laboratorio en Java / Rocio Pulitta
/DispositivoEntrada.java /Rocio Pulitta

package ar.com.system2023.mundopc;

public class DispositivoEntrada {
    private String tipoEntrada;
    private String marca;
    
    public DispositivoEntrada(String tipoEntrada, String marca){
        this.tipoEntrada = tipoEntrada;
        this.marca = marca;
    }

    public String getTipoEntrada() {
        return this.tipoEntrada;
    }

    public void setTipoEntrada(String tipoEntrada) {
        this.tipoEntrada = tipoEntrada;
    }

    public String getMarca() {
        return this.marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    @Override
    public String toString() {
        return "DispositivoEntrada{" + "tipoEntrada=" + tipoEntrada + ", marca=" + marca + '}';
    }
}


//Raton.java
package ar.com.system2023.mundopc;

public class Raton extends DispositivoEntrada{
    private final int idRaton;
    private static int contadorRatones;
    
    public Raton(String tipoEntrada, String marca) {
        super(tipoEntrada, marca);
        this.idRaton = ++Raton.contadorRatones;
        
    }

    @Override
    public String toString() {
        return "Raton{" + "idRaton=" + idRaton + ", "+super.toString()+'}';
    } 
}


//Teclado.java
package ar.com.system2023.mundopc;

public class Teclado extends DispositivoEntrada{
    private final int idTeclado;
    private static int contadorTeclados;
    
    public Teclado(String tipoEntrada, String marca) {
        super(tipoEntrada, marca);
        this.idTeclado = ++Teclado.contadorTeclados;
        
    }

    @Override
    public String toString() {
        return "Teclado{" + "idTeclado=" + idTeclado + ", "+super.toString()+'}';
    }
    
}



//Monitor.java
package ar.com.system2023.mundopc;

public class Monitor {
    private final int idMonitor;
    private String marca;
    private double tamanio;
    private static int contadorMonitores;
    
    private Monitor(){
        this.idMonitor = ++Monitor.contadorMonitores;
    }
    
    public Monitor(String marca, double tamanio){
        this(); //llamamos al constructor vacio
        this.marca = marca;
        this.tamanio = tamanio;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public double getTamanio() {
        return tamanio;
    }


    public void setTamanio(double tamanio) {
        this.tamanio = tamanio;
    }
        //Infresamos manualmente el getldmonitor
    public int getIdMonitor(){
        return this.idMonitor;
    }

    @Override
    public String toString() {
        return "Monitor{" + "idMonitor=" + idMonitor + ", marca=" + marca + ", tamanio=" + tamanio + '}';
    }
     
}



//Monitor.java

package ar.com.system2023.mundopc;

public class Computadora {
    private final int idComputadora;
    private String nombre;
    private Monitor monitor;
    private Teclado teclado;
    private Raton raton;
    private static int contadorComputadoras;
    
    
    
//constructor vacio
    private Computadora(){
    this.idComputadora = ++Computadora.contadorComputadoras;
    }
    
//constructor 2
    public Computadora(String nombre, Monitor monitor, Teclado teclado, Raton raton){
        this();
        this.nombre = nombre;
        this.monitor = monitor;
        this.teclado = teclado;
        this.raton = raton;
    }
    
    public int getidComputadora(){
        return idComputadora;
    }
    
    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public Monitor getMonitor() {
        return monitor;
    }

    public void setMonitor(Monitor monitor) {
        this.monitor = monitor;
    }

    public Teclado getTeclado() {
        return teclado;
    }

    public void setTeclado(Teclado teclado) {
        this.teclado = teclado;
    }

    public Raton getRaton() {
        return raton;
    }

    public void setRaton(Raton raton) {
        this.raton = raton;
    }

    @Override
    public String toString() {
        return "Computadora{" + "idComputadora=" + idComputadora + ", nombre=" + nombre + ", monitor=" + monitor + ", teclado=" + teclado + ", raton=" + raton + '}';
    }
    
    
}



//Orden.java
package ar.com.system2023.mundopc;

public class Orden {
    private final int idOrden;
    private Computadora computadora[]; //Arreglo objetos
    private static int contadorOrdenadores;
    private static final int MAX_COMPUTADORAS = 10;
    private int contadorComputadora; 
    
    //constructor vacio
    public Orden(){
        this.idOrden = ++Orden.contadorOrdenadores;
        this.computadora = new Computadora[Orden.MAX_COMPUTADORAS];
    }
    
    //mETODO PARA AGREGAR UNA NUEVA COMPUTADORA AL ARREGLO
    public void agregarComputadora(Computadora computadora){
        if(this.contadorComputadora < Orden.MAX_COMPUTADORAS){
            this.computadora[this.contadorComputadora++] = computadora;
        }
        else{
            System.out.println("Has superado el limite; "+Orden.MAX_COMPUTADORAS);
        }
    }
    //Mostrar orden
    public void mostrarOrden(){
        System.out.println("orden #: " + this.idOrden);
        System.out.println("Computadora de la orden #: " +this.idOrden);
        for(int i = 0; i < this.contadorComputadora; i++){
            System.out.println(this.computadora[i]);
            
        }
    }
}



//mundoPC.java

package mundopc;

import ar.com.system2023.mundopc.*;

public class mundoPC {
    public static void main(String[] args) {
        Monitor monitorHP = new Monitor("HP", 13); //importar la clase 
        Teclado tecladoHP = new Teclado("Bluetooth", "HP");
        Raton ratonHP = new Raton("Bluetooth", "HP");
        Computadora computadoraHP = new Computadora("Computadora HP", monitorHP, tecladoHP, ratonHP);
        
        //Creamos otro objeto de diferente marca
        Monitor monitorGamer = new Monitor("Gamer", 32);  
        Teclado tecladoGamer = new Teclado("Bluetooth", "Gamer");
        Raton ratonGamer = new Raton("Bluetooth", "Gamer");
        Computadora computadoraGamer = new Computadora("Computadora Gamer", monitorGamer, tecladoGamer, ratonGamer);
        Orden orden1 = new Orden();//Iniciamos el arreglo vacio
        Orden orden2 = new Orden(); //una nueva lista para el objeto orden2
        orden1.agregarComputadora(computadoraHP);
        orden1.agregarComputadora(computadoraGamer);
        
        Computadora computadorasVarias = new Computadora("Computadora de diferentes marcas", monitorHP, tecladoGamer, ratonHP);
        orden2.agregarComputadora(computadorasVarias);
        
        orden1.mostrarOrden();
        orden2.mostrarOrden();
        
        //crear mas objetos de tipo computadora con todos sus elementos
        //completar una lista en el objeto orden1 que llegue a los 10 elementos 
        //probar de estta manera los metodos al maximo rendimiento
    }
}

Clase 2 Java.Bloques y muchos mas / Roberto Perez Bertoli
package test;

public class Test_argumentos_variables {
	public static void main(String[] args) {
		imprimir_numeros(5,3,6,7,89);
		imprimir_numeros(6,3,4,21,5);
		varios_parametros("Roberto", 5,56,7,8,34,23);
	}
	private static void varios_parametros(String nombre, int ...numeros) {
		System.out.println("Nombre: "+nombre);
		imprimir_numeros(numeros);
	}
	private static void imprimir_numeros(int ...numeros) {
		for(int i = 0; i < numeros.length; i++) {
			System.out.println("Elementos: "+numeros[i]);
		}
	}
}
package domain;

public class Persona {
	private final int idPersona;
	private static int contadorPersona;

	static {//bloque de inicializacion estatico
		System.out.println("Ejecucion del bloque estatico");
		++Persona.contadorPersona;
		//idPersona = 10; No es estatico un atributo por eso el error

	}
	{
		//Bloque de inicializacion no estatico (contexto dinamico)
		System.out.println("Ejecucion del bloque no estatico");
		this.idPersona = Persona.contadorPersona++;//incrementamos el atributo

	}
	//Los bloques de inicializacion se ejecutan antes del constructor
	public Persona() {
		System.out.println("Esta es la ejecucion del constructor");

	}
	public int getIdPersona() {
		return this.idPersona;
	}
	@Override
	public String toString() {
		return "Persona [idPersona=" + idPersona + "]";
	}
}
 11 changes: 11 additions & 0 deletions11  

package domain;

public class TestBloqueInicializacion {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Persona persona1= new Persona();
		System.out.println("persona1 = " +persona1);
	}

}

package test;

public class Test_argumentos_variables {
	public static void main(String[] args) {
		imprimir_numeros(5,3,6,7,89);
		imprimir_numeros(6,3,4,21,5);
		varios_parametros("Roberto", 5,56,7,8,34,23);
	}
	private static void varios_parametros(String nombre, int ...numeros) {
		System.out.println("Nombre: "+nombre);
		imprimir_numeros(numeros);
	}
	private static void imprimir_numeros(int ...numeros) {
		for(int i = 0; i < numeros.length; i++) {
			System.out.println("Elementos: "+numeros[i]);
		}
	}
}