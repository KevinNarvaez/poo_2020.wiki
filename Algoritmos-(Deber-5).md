1.PLANTEAMIENTO DEL PROBLEMA:


	Elaborar un algoritmo para calcular e imprimir el precio de un terreno del
      cual se tienen los siguientes datos: largo, ancho y precio por metro cuadrado. 
	Si el terreno tiene más de 400 metros cuadrados se hace un descuento de 10 %.


2.ANLALISIS DEL PROBLEMA:



	a.Detectar objetos -> Terreno
	b.Entradas ->           precio
				largo
				ancho
				tamaño
				precio_m
				des
	c.Procesos -> tamaño=largo*ancho
				precio=precio_m*tamaño
				des=precio_m*tamaño*0.10 
				precio=precio_m*tamaño*-des
	d.Salidas ->Presentar: precio

3.DISEÑO DEL PROGRAMA


		a. Diagrama de clases
		b.Algoritmo:
			ALGORITMO CLACULAR PRECIO DE UN TERRENO
				Clase Terreno 
					  precio: Real
				      largo:Real
					  ancho:Real
				      tamaño:Real
				      precio_m:Real
				      des:Real
					Metodo construcctor Terreno(l: Real,a: Real,pm: Real)
					 largo=l
					 ancho=a
					precio_m=pm
					Fin Metodo construcctor Terreno
					Metodo establecerLargo(l: Real)
						largo=l
					Fin Metodo establecerLargo
					Metodo establecerAncho(a:Real)
						ancho=a
					Fin Metodo establecerAncho
					Metodo establecerPrecio_m (pm: Real)
						precio_m=pm
					Fin Metodo establecerPrecio_m
					Metodo calcularPrecio()
						tamaño=largo*ancho
							si(tamaño>400)entonces
								des=precio_m*tamaño*0.10
								precio=precio_m*tamaño*-de
							fin si 
							si(tamaño<=400)entonces
								precio=tamaño*precio_m
							fin si 
					Fin Metodo calcularPrecio
					Metodo obtenerPrecio()Real
						return precio
					Fin Metodo obtenerPrecio
				Fin Clase Terreno
				
				Clase EjecutaTerreno
					Metodo principal
						Declarar variables
							largo: Real
							ancho: Real
							pm: Real
						Solicitar largo, ancho, precio por metro
						Leer largo, ancho, pm
							
						Declarar crear e iniciar objeto 
							Terreno obj= new Terreno(largo, ancho, pm)
						Calcular obj.calcularPrecio()
						Imprimir obj.obtenerPrecio()
					Fin Metodo principal
				Fin Clase EjecutaTerreno	



1.PLANTEAMIENTO DEL PROBLEMA:


	 Elaborar un algoritmo que imprima el costo de un pedido de un  artículo del cual se tiene la 
	 descripción, la cantidad pedida y el precio unitario. Si la cantidad pedida excede de 50 unidades,
	 se hace un descuento de 15%. 


2.ANLALISIS DEL PROBLEMA:



	a.Detectar objetos -> Articulo
	b.Entradas -> costo
				cantidad
				precio_u
				des
	c.Procesos ->costo=precio_u*cantidad
				des=precio_u*cantidad*0.15
				costo=precio_u*cantidad*-des
	d.Salidas ->Presentar: costo


3.DISEÑO DEL PROGRAMA


		a. Diagrama de clases
		b.Algoritmo:
			ALGORITMO CLACULAR COSTO DE UN PEDIDO DE ARTICULO
				Clase Articulo
					costo: Real
					cantidad: Entero
					precio_u: Real
					Metodo constructor Articulo(can: entero, pre: Real)
						cantidad=can
						precio=pre
					Fin Metodo constructor Articulo
					Metodo establecerCantidad(can:Entero)
						cantidad=can
					Fin Metodo establecerCantidad
					Metodo establecerPrecio_u(pre: Real)
						precio_u=pre
					Fin Metodo establecerPrecio_u
					Metodo calcularCosto()
						si(cantidad<=50)entonces
							costo=cantidad*precio_u
						sino
							des=cantidad*precio_u*0.15
							costo=cantidad*precio_u-des
						fin si 
					Fin Metodo calcularCosto
					Metodo obtenerCosto() Real
						return costo
					Fin Metodo obtenerCosto
				Fin Clase Articulo
				
				Clase EjecutaArticulo
					Metodo principal
						Declarar variables
							can: Real
							pre: Real
						Solicitar cantidad, precio unitario
						Leer can, pre
							
						Declarar crear e iniciar objeto 
							Articulo obj= new Articulo(can, pre)
						Calcular obj.calcularCosto()
						Imprimir obj.obtenerCosto()
					Fin Metodo principal
				Fin Clase EjecutaArticulo




1.PLANTEAMIENTO DEL PROBLEMA:


	  Elaborar un algoritmo que lea los datos de un estudiante (nombre y tres calificaciones parciales) 
	  e imprima el nombre y la calificación final de acuerdo a lo siguiente: para aprobar el curso debe 
	  tener 70 o más en cada una de las tres calificaciones, la calificación final será el promedio. 
	  En caso de haber reprobado uno o más exámenes ordinarios, la calificación final será NA (No Acreditado).
 


2.ANLALISIS DEL PROBLEMA:


	a.Detectar objetos -> Estudiante
	b.Entradas ->nombre
				 calificacion1
				 calificación2
				 calificación3
				 calificacion_final
				 promedio
	c.Procesos ->promedio=(calificacion1+calificacion2+calificacion3)/3
				calificacion_final=promedio
				calificacion_final="NA (No Acreditado)"
	
	d.Salidas ->Presentar: nombre, calificacion_final


3.DISEÑO DEL PROGRAMA


		a. Diagrama de clases
		b.Algoritmo:
			ALGORITMO CLACULAR DAROS DE UN ESTUDIANTE
				Clase Estudiante
					nombre: Cadena
					calificacion1: Real
					calificación2: Real
					calificación3: Real
					calificacion_final=Cadena
					promedio: Real
					Metodo constructor Estudiante(nom: cadena, c1: Real,c2:Real,c3: Real)
						nombre=nom
						calificacion1=c1
						calificacion2=c2
						calificacion3=c3
					Fin Metodo constructor Estudiante
					Metodo establecerNombre(nom:Cadena)
						nombre=nom
					Fin Metodo establecerNombre
					Metodo establecerCalificacion1(c1:Entero)
						calificacion1=c1
					Fin Metodo establecerCalificacion1
					Metodo establecerCalificacion2(c2:Entero)
						calificacion2=c2
					Fin Metodo establecerCalificacion2
					Metodo establecerCalificacion3(c3:Entero)
						calificacion3=c3
					Fin Metodo establecerCalificacion3
					Metodo calcularCalificacion_final()
						si(calificacion1>=70&&calificacion2>=70$$calificacion3>=70)entonces
							promedio=(calificacion1+calificacion2+calificacion3)/3
							calificacion_final=promedio
						sino
							calificacion_final="NA (No Acreditado)"
						fin si 
					Fin Metodo calcularCalificacion_final
					Metodo obtenerNombre() Real
						return Nombre
					Fin Metodo obtenerNombre
					Metodo obtenerCalificacion_final() Cadena
						return costo
					Fin Metodo obtenerCalificacion_final
				Fin Clase Estudiante
				
				Clase EjecutaEstudiante
					Metodo principal
					declarar variables
						nom: Cadena
						c1: Real
						c2: Real
						c3: Real
						Solicitar calificacion1, calificacion2, calificacion3, nombre
						Leer c1, c2, c3, nom
						Declarar crear e iniciar objeto 
							Estudiante obj= new Estudiante(c1, c2, c3, nom)
						Calcular obj.calcularCalificacion_final()
						Imprimir obj.obtenerCalificacion_final()
					Fin Metodo principal
				Fin Clase EjecutaEstudiante
				





1.PLANTEAMIENTO DEL PROBLEMA:


	  De acuerdo con la clase de sus ángulos, los triángulos se clasifican en: 
	  Rectángulo tiene un ángulo recto (igual a 90°)
	  Obtusángulo tiene un ángulo obtuso (mayor que 90° pero menor 180°) 
	  Acutángulo los tres ángulos son agudos (menor que 90°) 


2.ANLALISIS DEL PROBLEMA:


	a.Detectar objetos -> Triangulo
	b.Entradas ->triangulo
				 angulo1
				 angulo2
				 angulo3
	c.Procesos ->triangulo="Triangulo rectangulo"
				 triangulo="Triangulo obtusangulo"
				 triangulo="Triangulo acutangulo"
	
	d.Salidas ->Presentar:triangulo
3.DISEÑO DEL PROGRAMA


		a. Diagrama de clases
		b.Algoritmo:
			ALGORITMO CLACULAR CLASIFICACION DE LOS TRIANGULOS
				Clase Triangulo
					triangulo: Cadena
					angulo1: Real
					angulo2: Real
					angulo3: Real
					Metodo constructor Triangulo(a1: Real,a2:Real,a3: Real)
						nombre=nom
						angulo1=a1
						angulo2=a2
						angulo3=a3
					Fin Metodo constructor Triangulo
					Metodo establecerangulo1(a1:Real)
						angulo1=a1
					Fin Metodo establecerangulo1
					Metodo establecerangulo2(a2:Real)
						angulo2=a2
					Fin Metodo establecerangulo2
					Metodo establecerangulo3(a3:Real)
						angulo3=a3
					Fin Metodo establecerangulo3
					Metodo calcularTriangulo()
						si(angulo1=90||angulo2=90||angulo3=90)entonces
							triangulo="Triangulo rectangulo"
						fin si
						si(angulo1>90&&angulo1<180||angulo2>90&&angulo2<180||angulo3>90&&angulo3<180)entonces
							triangulo="Triangulo obtusangulo"
						fin si 
						si(angulo1<90||angulo2<90||angulo3<90)entonces
						triangulo="Triangulo acutangulo"
						fin si
					Fin Metodo calcularTriangulo
					Metodo obtenerTriangulo() Cadena
						return triangulo
					Fin Metodo obtenerTriangulo
				Fin Clase Triangulo
				
				Clase EjecutaTriangulo
					Metodo principal
					declarar variables
						a1: Real
						a2: Real
						a3: Real
						Solicitar angulo 1, angulo 2, angulo 3
						Leer a1, a2, a3
						Declarar crear e iniciar objeto 
							Triangulo obj= new Triangulo(a1, a2, a3)
						Calcular obj.calcularTriangulo()
						Imprimir obj.obtenerTriangulo()
					Fin Metodo principal
				Fin Clase EjecutaTriangulo






 1.PLANTEAMIENTO DEL PROBLEMA:


	 Elaborar un algoritmo que permita hacer conversiones de temperaturas entre grados Fahrenheit,
	 Celsius, Kelvin y Rankine. Primero debe preguntar qué tipo de grados quiere convertir. Por ejemplo:
	 si se le indica que se desea convertir una temperatura en grados Fahrenheit, debe leer la cantidad de
	 grados y luego calcular e imprimir su equivalente en grados Celsius, Kelvin y Rankine, y así debe hacer 
	 lo mismo para cada uno de los otros tipos.
	 Para convertir a Celsius a la temperatura Fahrenheit se le resta 32 y se multiplica por 5/9.
	 Para convertir a Kelvin, se le suma 273 a los grados Celsius. 
	 Para convertir a Rankine a los grados Fahrenheit se le suma 460. 


2.ANLALISIS DEL PROBLEMA:


	a.Detectar objetos -> Temperatura
	b.Entradas ->            tipo
				 grado
                                 fahrenheit
				 celsiuis
                                 kelvin
                                 rankine
	c.Procesos ->            celsius=grado-32*5/9
		                 kelvin=celsius+273
			         rankine=grado+460
                                 fahrenheit=grado+32*9.5
				 kelvin=grado+273
			         rankine=fahrenheit+460
                                 celsius=grado-273
			         fahrenheit=grado+32*9/5
				 rankine=fahrenheit+460
                                 fahrenheit=grado-460
			         celsius=fahrenheit-32*5/9
				 kelvin=celsius+273
	
	d.Salidas ->Presentar:


3.DISEÑO DEL PROGRAMA


		a. Diagrama de clases
		b.Algoritmo:
			ALGORITMO PARA CONVERCIONES DE TEMPERATURAS
				Clase Temperatura
					tipo: Entero
					grado: Real
					fahrenheit: Real
					celsius:Real
					kelvin :Real
					rankine:Real
					Metodo constructor Temperatura(ti: entero, g:Real)
						tipo= ti
						grado= g
					Fin Metodo constructor Temperatura
					Metodo establecerTipo(ti:Entero)
						tipo=ti
					Fin Metodo establecerTipo1
					Metodo establecerGrado(g:Real)
						grado=g
					Fin Metodo establecerGrado
					Metodo convertidor() Real
						si(tipo=1)entonces//Fahrenheit
							celsius=grado-32*5/9
							kelvin=celsius+273
							rankine=grado+460
						fin si entonces
						si (tipo=2)entonces//Celsius
						         fahrenheit=grado+32*9.5
						         kelvin=grado+273
						         rankine=fahrenheit+460
							
						fin si
						si(tipo=3)entonces//Kelvin
						         celsius=grado-273
						         fahrenheit=grado+32*9/5
						         rankine=fahrenheit+460
							
						fin si
						si (tipo=4)entonces//Rankine
						        fahrenheit=grado-460
						        celsius=fahrenheit-32*5/9
						        kelvin=celsius+273
							
						fin si 
					Fin Metodo convertidor
					Metodo obtenerFahrenheit() Real
						return fahrenheit
					Fin Metodo obtenerFahrenheit
					Metodo obtenerCelsius() Real
						return celsius
					Fin Metodo obtenerCelsius
					Metodo obtenerKelvin() Real
						return kelvin
					Fin Metodo obtenerKelvin
					Metodo obtenerRankine() Real
						return rankine
					Fin Metodo obtenerRankine
				Fin Clase Temperatura

				Clase EjecutaTemperatura
					Metodo principal
					declarar variables
						ti: Real
						g: Real
						
						Solicitar tipo de temperatura,el grado a calcular 
						Leer ti, g
						Declarar crear e iniciar objeto 
							Temperatura obj= new Temperatura(ti, g)
						Calcular obj.convertir()
						
						si(ti=1)entonces
								Imprimir obj.obtenerCelsius()
										obj.getKelvin()
										obj.getRankine() 
						fin si 
						si(ti=2)entonces
								Imprimir obj.obtenerFahrenheit()
										obj.obtenerKelvin()
										obj.obtenerRankine() 
						fin si 
							si(ti=3)entonces
								Imprimir obj.obtenerFahrenheit()
										obj.obtenerCelsius()
										obj.obtenerRankine() 
						fin si  
							si(ti=4)entonces
								Imprimir obj.obtenerFahrenheit()
										obj.obtenerKelvin()
										obj.obtenerCelsius() 
						fin si 
       
					Fin Metodo principal
				Fin Clase EjecutaTemperatura
			