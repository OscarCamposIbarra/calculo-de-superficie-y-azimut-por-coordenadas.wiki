![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/programaci%C3%B3n.jpg?raw=true)	



# Cálculo de superficies, distancias y azimut de un terreno 
* *** Oscar Campos (1), Edgar Rosales (2), Fernando Carrillo (3)**
* * Universidad de Colima, Campus Coquimatlán, Facultad de Ingeniería Civil, 28400, ocampos@ucol.mx, edgargabriel_rosales@ucol.mx, luisfernando_carrillo@ucol.mx

*1. Resumen*
Programa que pueda obtener la superficie, distancia y azimut con datos reales del usuario.

**Abstract:**
Program that can obtain the surface, distance and data with the real data of the user.


2. **Palabras clave:** Programa que calcula la superficie, distancia y azimut.

**Keywords:** Program that calculates the surface, distance and azimuth.


**1. 	Introducción **
La topografía es la ciencia que estudia la superficie terrestre, con el siguiente programa queremos ayudar a obtener la superficie, distancia y azimut de un terreno.
Este proyecto está ideado para crear una aplicación capaz solucionar pequeños problemas en este campo de estudio, dando pues la respuesta al nombre de los tipos de enlaces vistos en clase.
Con este programa queremos hacer que el usuario haga los cálculos de su levantamiento topográfico de manera rápida y con cero fallas, ya que, los cálculos que el programa realiza son muy extensos a mano.
El siguiente programa fue realizado con el lenguaje de programación “Python” y utilizamos las fórmulas matemáticas necesarias.
En este nivel de estudios que se lleva alcanzado en la carrera de Ingeniero Topógrafo Geomático he podido realizar diferentes prácticas de levantamiento de pequeñas extensiones de tierra utilizando diferentes métodos y cálculos matemáticos que el profesor de la materia de topografía 1 nos ha enseñado. 

2.**Desarrollo **
En la primera parte de nuestro trabajo importé lo necesario para que mi programa pueda compilar correctamente.
 
Math es para que se puedan realizar operaciones y tkinter es para que se puedan hacer ventanas. 
Después creamos la primera ventana, que dicha ventana es la ventana padre, que contendrá los demás cálculos.

<pre><code>import math
import tkinter as tk
from tkinter import *</code></pre>



Math es para que se puedan realizar operaciones y tkinter es para que se puedan hacer ventanas. 
Después creamos la primera ventana, que dicha ventana es la ventana padre, que contendrá los demás cálculos.

<pre><code>ventana=tk.Tk()
ventana.title("Ventana bien padre")
ventana.geometry('380x300+500+200')
ventana.configure(background='dark turquoise')
l1=tk.Label(ventana,text="Escoja lo que desee calcular",bg="light blue", fg="black")
l1.pack(padx=5, pady=5,ipadx=5, ipady=5)
</code></pre>

Esta ventana tiene parámetros que yo le ingresé a mi gusto.
En esa misma ventana le agregamos cuatro botones que serán los que dirijan a los 3 cálculos y el último es un botón de salir.
<pre><code>#Botones de superficie, distancia y azimut
bs=tk.Button(ventana, text="Superficie",fg="black", bg="rosy brown",width="10", command=abrirventana1)
bs.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)

bd=tk.Button(ventana, text="Distancia",fg="black",bg="rosy brown",width="10",command=abrirventana2)
bd.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)

ba=tk.Button(ventana, text="Azimut",fg="black",bg="rosy brown",width="10",command=abrirventana3)
ba.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)

bsal=tk.Button(ventana, text="Salir",fg="black",bg="rosy brown",width="10",command=ventana.destroy)
bsal.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)

ventana.mainloop()</code></pre>

EL comando “ventana.mainloop()” es para que no se cierre al momento de ejecutarlo y que nos dé tiempo para ver el contenido.
El comando “command=abrirventana1” nos ayuda a abrir la primera ventana, que en este caso es la de supericie.

<pre><code>#Comandos que hará cada botón
def abrirventana1():
    ventana.withdraw()
    win=tk.Toplevel()
    win.geometry('300x300+500+200')
    win.configure(background='dark turquoise')
    def borrar():
        datoa.delete(0, tk.END)
        datob.delete(0, tk.END)
        datoc.delete(0, tk.END)
    def superficie():
        a=float(datoa.get())
        b=float(datob.get())
        c=float(datoc.get())
        s=(a+b+c)/2
        p=s*((s-a)*(s-b)*(s-c))
        if p<0:
            return var.set("La raíz cuadrada dio numeros imaginarios")
        else:
            superficie=float(math.sqrt(p))
            return var.set(superficie)
    e1=tk.Label(win,text="Ingrese los parámetros a, b y c",bg="light blue", fg="black")
    e1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoa=tk.Entry(win, width="20")
    datoa.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datob=tk.Entry(win, width="20")
    datob.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoc=tk.Entry(win, width="20")
    datoc.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bing=tk.Button(win, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=superficie)
    bing.pack(side=tk.TOP)
    var=tk.StringVar()
    e2=tk.Label(win,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    e2.pack()
    bog=tk.Button(win, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana2():
    ventana.withdraw()
    pop=tk.Toplevel()
    pop.geometry('300x300+500+200')
    pop.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def distancia():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        d=math.sqrt((x2-x1)**2 + (y2-y1)**2)
        return var.set(d)
    f1=tk.Label(pop,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(pop, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(pop, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(pop, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(pop, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(pop, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=distancia)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(pop,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(pop, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana3():
    ventana.withdraw()
    gag=tk.Toplevel()
    gag.geometry('300x300+500+200')
    gag.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def azimut():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        azi1 = math.atan(x2 - x1 / y2 - y1)
        azi2 = (math.degrees(azi1)*400) / 360
        return var.set(azi2)
    f1=tk.Label(gag,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(gag, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(gag, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(gag, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(gag, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(gag, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=azimut)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(gag,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(gag, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
</code></pre>


En esta parte tiene el acomodo y el diseño de la ventana a mi gusto, tiene 3 cajas de texto, que sirven para que el usuario le pueda ingresar los valores, contiene dos botones, uno para ingresar el resultado y que te arroje los datos y el otro para borrar, y por último y más importante creamos las variables, donde utilizando los comandos float e input, se le pedirá al usuario que ingrese los datos correspondientes a su distancia de su polígono en este caso son a, b, c. Después sacaremos la fórmula del semiperímetro que esta nos ayudará para calcular las mediciones de nuestro terreno, ya ingresados los datos a, b, c dividido entre dos nos da lo que es el semiperímetro.
<pre><code>a=int(input('Ingresa el valor de a: '))
b=int(input('Ingresa el valor de b: '))
c=int(input('Ingresa el valor de c: '))

s=(a+b+c)/2</code></pre>

Para el cálculo de la cual sacaremos lo que son nuestra superficie.
<pre><code>print(s)
p=s*((s-a)*(s-b)*(s-c))
superficie=float(math.sqrt(p))
print(superficie)</code></pre>

En la segunda ventana tiene exactamente el mismo acomodo que la primera, pero en esta vetana tiene cuatro cajas de texto, que nos servirán para que ingrese las coordenadas de dos puntos, que son x1, y1 y x2, y2.

<pre><code>def abrirventana1():
    ventana.withdraw()
    win=tk.Toplevel()
    win.geometry('300x300+500+200')
    win.configure(background='dark turquoise')
    def borrar():
        datoa.delete(0, tk.END)
        datob.delete(0, tk.END)
        datoc.delete(0, tk.END)
    def superficie():
        a=float(datoa.get())
        b=float(datob.get())
        c=float(datoc.get())
        s=(a+b+c)/2
        p=s*((s-a)*(s-b)*(s-c))
        if p<0:
            return var.set("La raíz cuadrada dio numeros imaginarios")
        else:
            superficie=float(math.sqrt(p))
            return var.set(superficie)
    e1=tk.Label(win,text="Ingrese los parámetros a, b y c",bg="light blue", fg="black")
    e1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoa=tk.Entry(win, width="20")
    datoa.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datob=tk.Entry(win, width="20")
    datob.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoc=tk.Entry(win, width="20")
    datoc.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bing=tk.Button(win, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=superficie)
    bing.pack(side=tk.TOP)
    var=tk.StringVar()
    e2=tk.Label(win,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    e2.pack()
    bog=tk.Button(win, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana2():
    ventana.withdraw()
    pop=tk.Toplevel()
    pop.geometry('300x300+500+200')
    pop.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def distancia():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        d=math.sqrt((x2-x1)**2 + (y2-y1)**2)
        return var.set(d)
    f1=tk.Label(pop,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(pop, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(pop, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(pop, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(pop, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(pop, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=distancia)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(pop,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(pop, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana3():
    ventana.withdraw()
    gag=tk.Toplevel()
    gag.geometry('300x300+500+200')
    gag.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def azimut():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        azi1 = math.atan(x2 - x1 / y2 - y1)
        azi2 = (math.degrees(azi1)*400) / 360
        return var.set(azi2)
    f1=tk.Label(gag,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(gag, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(gag, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(gag, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(gag, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(gag, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=azimut)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(gag,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(gag, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)</code></pre>

En este proceso calculamos la superficie, con la primera línea de código colocamos lo que la fórmula para calcular la superficie nos indica, y como línea que continua obtuvimos la raíz cuadrada de la línea de código anterior, posteriormente imprimimos la superficie.

<pre><code>#Calcular las coordenadas

x1=float(input('Coordenada x1: '))
x2=float(input('Coordenada x2: '))
y1=float(input('Coordenada y1: '))
y2=float(input('Coordenada y2: '))</code></pre>

A continuación, pedimos dos coordenadas x y dos coordenadas y2, para que a podamos obtener la distancia y el azimut.
<pre><code>d=math.sqrt((x2-x1)**2 + (y2-y1)**2)
print('Distancia: ',d)</code></pre>

En estas líneas de hicimos la fórmula para sacar distancia y la imprimimos.

En la tercer y última ventana calculamos el azimut, el orden de todo es como la ventana dos.
<pre><code>def abrirventana1():
    ventana.withdraw()
    win=tk.Toplevel()
    win.geometry('300x300+500+200')
    win.configure(background='dark turquoise')
    def borrar():
        datoa.delete(0, tk.END)
        datob.delete(0, tk.END)
        datoc.delete(0, tk.END)
    def superficie():
        a=float(datoa.get())
        b=float(datob.get())
        c=float(datoc.get())
        s=(a+b+c)/2
        p=s*((s-a)*(s-b)*(s-c))
        if p<0:
            return var.set("La raíz cuadrada dio numeros imaginarios")
        else:
            superficie=float(math.sqrt(p))
            return var.set(superficie)
    e1=tk.Label(win,text="Ingrese los parámetros a, b y c",bg="light blue", fg="black")
    e1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoa=tk.Entry(win, width="20")
    datoa.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datob=tk.Entry(win, width="20")
    datob.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    datoc=tk.Entry(win, width="20")
    datoc.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bing=tk.Button(win, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=superficie)
    bing.pack(side=tk.TOP)
    var=tk.StringVar()
    e2=tk.Label(win,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    e2.pack()
    bog=tk.Button(win, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana2():
    ventana.withdraw()
    pop=tk.Toplevel()
    pop.geometry('300x300+500+200')
    pop.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def distancia():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        d=math.sqrt((x2-x1)**2 + (y2-y1)**2)
        return var.set(d)
    f1=tk.Label(pop,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(pop, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(pop, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(pop, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(pop, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(pop, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=distancia)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(pop,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(pop, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)
    
def abrirventana3():
    ventana.withdraw()
    gag=tk.Toplevel()
    gag.geometry('300x300+500+200')
    gag.configure(background='dark turquoise')
    def borrar():
        coorx1.delete(0, tk.END)
        coorx2.delete(0, tk.END)
        coory1.delete(0, tk.END)
        coory2.delete(0, tk.END)
    def azimut():
        x1=float(coorx1.get())
        x2=float(coorx2.get())
        y1=float(coory1.get())
        y2=float(coory2.get())
        azi1 = math.atan(x2 - x1 / y2 - y1)
        azi2 = (math.degrees(azi1)*400) / 360
        return var.set(azi2)
    f1=tk.Label(gag,text="Ingrese las coordenadas X1, X2, Y1 y Y2",bg="light blue", fg="black")
    f1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx1=tk.Entry(gag, width="20")
    coorx1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coorx2=tk.Entry(gag, width="20")
    coorx2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory1=tk.Entry(gag, width="20")
    coory1.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    coory2=tk.Entry(gag, width="20")
    coory2.pack(padx=5, pady=5,ipadx=5, ipady=5, fill=tk.X)
    bog=tk.Button(gag, text="Ingresar",fg="dark slate grey", bg="azure",width="10",command=azimut)
    bog.pack(side=tk.TOP)
    var=tk.StringVar()
    f2=tk.Label(gag,textvariable=var,bg="slate gray", fg="black",padx=5, pady=5, width=50)
    f2.pack()
    bog=tk.Button(gag, text="Borrar",fg="dark slate grey", bg="azure",width="10",command=borrar)
    bog.pack(side=tk.TOP)</code></pre>

formula para hallar el azimut
<pre><code># Formula para hallar el azimut
azi1 = math.atan(x2 - x1 / y2 - y1)
azi2 = (math.degrees(azi1)*400) / 360
print('Azimut: ', azi2)</code></pre>

Para finalizar realizamos la fórmula para obtener el azimut, y posteriormente lo imprimimos.

**3. 	Manejo de datos**
Al momento de ingresarle los datos de a, b y c, se resolverá la fórmula del semiperímetro y resolviendo eso, se podrá realizar la fórmula de la superficie.

(({ 'ingresa el valor de a: 10 '
    ingresa el valor de b: 10
    ingresa el valor de c: 10
    15.0
   43.30127018922193
}))


El programa realiza Distancias y Coordenadas, las cuales, en cada una de estas, en las coordenadas maneja “x y y” para esto se manejarán en columnas para su desarrollo del programa ya que este lo ara automáticamente te dará los resultados que tu adquieras, para esto se utilizarán las proyecciones corregidas ya que estamos trabajando con eso.
Primero lo que realizara el programa es pedirte las coordenadas arbitrarias y dos más para así poder trabajar, además cuando las des, el programa compilara en la cual te dará el azimut y distancias.

Con base de estas coordenadas realizamos las fórmulas de distancia y azimut.

Este programa realizado es de gran utilidad para las personas que trabajan en el área de ingenieros u otras carreras ya que es fácil de utilizar, además es eficiente y también es una de las cosas de las cuales los ing.
Topógrafos la ocupan para un mejoramiento. Este programa maneja con Python para su mejoramiento ya establecido, el Python que utilizamos corre en Windows.

**4. 	Resultados**
En programa se compila correctamente y hace lo que escribimos desde un inicio, y lo muestra de una manera sencilla y entendible, para cuando el usuario lo ejecute logre saber qué hacer.
La primera ventana se muestra al momento de correrlo, y se muestran los 4 botones: el primero es de superficie, el segundo es de distancia, el tercero es de azimut y por ultimo le agregué un botón de salir.

![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/pro.png?raw=true)

Al cliquear el botón de “Salir”, automáticamente se cerrará el programa.
Al cliquear el botón de “superficie”, se abrirá la ventana correspondiente y el usuario podrá ingresar los datos deseados y al cliquear ingresar, te dará el resultado:

![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/sup.png?raw=true)

Al hacer clic en “Distancia”, el usuario podrá ingresar los datos correspondientes y al cliquear ingresar, te dará el resultado:

![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/dis.png?raw=true)

Al hacer clic en “Azimut”, podrás ingresar los datos y al cliquear ingresar, te dará el resultado:

![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/azi.png?raw=true)


A todos las ventanas con título “Ventana bien padre” le agregué un botón de borrar, lo que hace este botón es borrar todo el contenido que esté en las cajas de texto, para que así pueda el usuario ingresar más datos.

![](https://github.com/OscarCamposIbarra/calculo-de-superficie-y-azimut-por-coordenadas/blob/89ab45124093e9928d11b22393453c1454191d27/git/botonborrar.png?raw=true)

Aunque al principio de este apartado escribí que el programa había quedado como nosotros quisimos, cabe decir que hubo algo que nos hubiera gustado agregar pero no encontramos cómo hacerlo. Queríamos agregar un botón en las ventanas hijas, las que llevan como título “Ventana bien padre”, dicho botón tenía que regresarnos a la ventana madre, para que desde la ventana madre se salieran del programa. 

**5. 	Conclusión **

**Oscar Ignacio Campos Ibarra:** 
Con el siguiente programa me permite obtener varios valores que son útiles para los levantamientos topográficos que realizaré en un futuro. A pesar de que en el programa solo le puedo meter pocos datos, me sirve para lo que quiero realizar. El objetivo que esperaba de este programa me fue satisfactorio, aunque nos hubiera gustado que fuera un poco mejor.

**Edgar Gabriel Rosales Figueroa:**
La realización de este proyecto, en el ámbito personal me ayudo a saber desarrollar un programa con el cual podemos hacer nuestro trabajo de campo más sencillo ya que, nos ahorran tiempo y no es necesario tener que usar una calculadora convencional. El proyecto puede ser desarrollado más afondo para así obtener todos los cálculos necesarios que se necesitan en un levantamiento topográfico, para con el fin de solo ingresar un archivo de datos en ventanas que arroje el programa y el este identifique los datos y realice los cálculos necesario para nuestro levantamiento.

*Luis Fernando Carrillo Cruz:*
El proyecto salió de la mejor manera posible, me gusta mucho el resultado y pienso que le otorgamos mucha dedicación al programa.
Mi entendimiento en programación ha mejorado al realizar este proyecto.

**6. 	Bibliografía**

cctmexico. (27 may 2017). TkInter para Python: ¿Cómo activar una segunda ventana, con un botón y una condición? (Básico). 08/06/2019, de cctmexico Sitio web: 

https://www.youtube.com/watch?v=hky6aQw65lw&list=LLdtz3RJMxLq-f6MObh8cK1Q&index=4&t=0s

cctmexico. (21 abril 2017). TkInter para Python: Programar los botones, suma de dos números (Básico). 08/06/2019, de cctmexico Sitio web: 

https://www.youtube.com/watch?v=D4_SQawLwQs&list=LLdtz3RJMxLq-f6MObh8cK1Q&index=2

El link de GitHub es:
https://github.com/OscarCamposIbarra/Programacion 
















