<!DOCTYPE html>
<html>
<head>
    <title>WORKSHOP: Taller de desarrollo de aplicaciones multiplataforma con XAMARIN Forms</title>
</head>
<body>

    <h1 id="workshop-taller-de-desarrollo-de-aplicaciones-multiplataforma-con-xamarin-forms">WORKSHOP: Taller de desarrollo de aplicaciones multiplataforma con XAMARIN Forms</h1>
<ol>
<li>Abrimos Visual Studio Community Edition y seleccionamos crear un nuevo proyecto móvil multiplataforma</li>
<li><img src="https://github.com/ralvaradot/AppRepublicana/AppRepublicana/AppRepublicana/Img001.png" alt="Inicio Visual Studio 2017" /></li>
<li>O en su defecto en el menú File, New, Project…</li>
<li><img src="Img002.png" alt="Img002" /></li>
<li>Esto nos abre una nueva ventana.</li>
<li>En la parte izquierda seleccionamos Cross Platform y en la parte central seleccionamos Xamarin Forms como aparece en la imagen siguiente:</li>
<li><img src="Img003.png" alt="Img003" /></li>
<li></li>
<li>Colocamos el nombre de nuestra App en la casilla “Name” o nombre, si deseamos colocar los archivos de la aplicación en otra carpeta hacemos clic en el botón “Browse…” y seleccionamos la ruta del disco duro, luego presionamos el botón OK de la parte inferior derecha para iniciar el proceso de creación de la aplicación.</li>
<li>Si seleccionamos el botón browse nos mostrara algo como esto:</li>
<li><img src="Img004.png" alt="Img004" /></li>
<li>Aquí ubicamos la ruta en nuestro disco duro en donde quedara el App.</li>
<li>
<ol start="13">
<li><img src="Img005.png" alt="Img005" /></li>
</ol>
</li>
<li>Damos clic al botón OK</li>
<li><img src="Img006.png" alt="Img006" /></li>
<li>Nos muestra la pantalla anterior aquí seleccionamos la estrategia de compartir el código, les recomiendo seleccionar .NET Standard y una aplicación en blanco como la selección de la pantalla y damos clic al botón OK</li>
<li><img src="Img007.png" alt="Img007" /></li>
<li>Nos muestra una pantalla como esta, indicando que está trabajando, esto tardara unos minutos.</li>
<li>Al finalizar nuestra pantalla será similar a esta:</li>
<li><img src="Img008.png" alt="Img008" /></li>
<li>A la derecha tenemos el Explorador de la solución arriba y la ventana de propiedades abajo, a la izquierda tenemos la ventana de código o de XAML. XAML es un lenguaje de marcado basado en XML que sirve para dibujar las pantallas en Xamarin Forms.</li>
<li>La solución completa que se crea, se crea con 4 proyectos:</li>
<li><img src="Img009.png" alt="Img009" /></li>
<li>EL primer proyecto es el proyecto compartido en donde vamos a colocar todo el código de nuestro App, los formularios o pantallas, etc.</li>
<li>EL segundo proyecto es el proyecto Android, en este estará todo lo relacionado con esta plataforma.</li>
<li>El tercer proyecto es el proyecto iOS, en este proyecto estará lo relacionado específicamente para esta plataforma.</li>
<li>El cuarto proyecto es el proyecto UWP o de Windows 10, aquí estará lo relacionado a esta plataforma.</li>
<li>Como se observa el proyecto Android está en negrita indicando que es el proyecto por defecto si lanzamos nuestra aplicación se iniciara el emulador de Android y se ejecutara nuestra aplicación en este emulador.</li>
<li><img src="Img010.png" alt="Img010" /></li>
<li>En el explorador en el proyecto compartido o .NET Standard encontramos dos archivos. App.xaml, este archivo sirve para incluir o configurar el aspecto grafico de nuestra aplicación utilizando lo que se conoce como estilos. El archivo MainPage.xaml, es el archivo principal de nuestra aplicación que nos crea de manera automática Visual Studio, es el que aparece en la imagen, que solo contiene un Label que se centra tanto vertical como horizontalmente en la pantalla.</li>
<li>Ejecutemos nuestra app y veremos que sucede. Para esto hacemos clic en la parte superior de la pantalla en donde indica el emulador de Android a ejecutar, este proceso puede tardar unos minutos dependiendo que la memoria dl PC, del procesador y de que tantas aplicaciones se estén ejecutando en el momento.</li>
<li><img src="Img011.png" alt="Img011" /></li>
<li><img src="Img012.png" alt="Img012" /></li>
<li><img src="Img013.png" alt="Img013" /></li>
<li>Aquí carga el emulador de Android, después de presionar ok es la imagen de la derecha</li>
<li><img src="Img014.png" alt="Img014" /></li>
<li>En la pantala de visual studio vemos los avances del despliegue.</li>
<li><img src="Img015.png" alt="Img015" /></li>
<li>Aquí ya está la aplicación ejecutándose en el emulador de Android, ahora vamos a ejecutar la misma aplicación en UWP.</li>
<li><img src="Img016.png" alt="Img016" /></li>
<li>Seleccionamos el proyecto UWP, damos clic derecho y en el menú, seleccionamos Set as StartUp Project para que ahora se ejecute el proyecto de Windows 10.</li>
<li><img src="Img017.png" alt="Img017" /></li>
<li>Se observa que el proyecto queda en negrita. Para ejecutar damos clic en Local Machine como este seleccionado en el cuadro rojo de la imagen.</li>
<li>Ahora se lanzará la aplicación en el Windows 10 con las mismas características.</li>
<li></li>
<li><img src="Img018.png" alt="Img018" /></li>
<li>Ahora vamos a crear una pantalla de inicio de sesión para nuestra aplicación.</li>
<li>Regresamos a VS, y allí en la pantalla de MainPage.xaml, vamos a eliminar el contenido que tiene del label y vamos a crear nuevo código Xaml para dibujar nuestra app.</li>
<li>Podemos adicionar una ventana de un visualizador de la pantalla, depende de la versión que este instalada, esto lo hacemos, dando clic en el menú View, Other Windows, Xamarin forms Previewer</li>
<li><img src="Img019.png" alt="Img019" /></li>
<li>Luego arrastramos la ventana y la anclamos en el sitio que más nos guste de nuestro IDE.</li>
<li>El control StackLayout es un control que puede contener a otros y su comportamiento es apilarlos uno encima de otro de manera vertical, por defecto, este control también puede hacer lo mismo, pero de manera horizontal.</li>
<li><img src="Img020.png" alt="Img020" /></li>
<li>Seleccionamos y eliminamos el control label</li>
</ol>
<pre><code class="language-&lt;language&gt;">55.	&lt;Label Text=&quot;Ingreso al sistema&quot;&gt;&lt;/Label&gt;
</code></pre>
<ol start="56">
<li>Agregamos el control Label que colocaremos como título de nuestra app, ahora vamos a configurarlo.</li>
<li><img src="Img021.png" alt="Img021" /></li>
<li>Utilizamos Center and expand para que utilice todo el espacio que haya en la pantalla.</li>
<li>Creamos un StackLayout y le damos orientación horizontal e incluimos el label del titulo allí, y cambiamos el backgoud al Stacklayout.</li>
<li>Le colocamos un color al texto</li>
</ol>
<pre><code class="language-&lt;language&gt;">61.	 62.	        &lt;!--Cuerpo del formulario --&gt;
63.	        &lt;StackLayout VerticalOptions=&quot;CenterAndExpand&quot;&gt;
64.	            &lt;Label Text=&quot;Usuario&quot;&gt;&lt;/Label&gt;
65.	            &lt;Entry x:Name=&quot;eUsuario&quot; Placeholder=&quot;Digite su Usuario&quot;&gt;
66.	            &lt;/Entry&gt;
67.	            &lt;Label Text=&quot;Clave&quot;&gt;&lt;/Label&gt;
68.	            &lt;Entry x:Name=&quot;eClave&quot; Placeholder=&quot;Digite su Clave&quot;
69.	                   Keyboard=&quot;Numeric&quot;
70.	                   &gt;&lt;/Entry&gt;
71.	            &lt;Button x:Name=&quot;BtnAutenticar&quot; Text=&quot;Autenticar&quot;
72.	                    BorderRadius=&quot;20&quot; BorderWidth=&quot;40&quot;
73.	                    BackgroundColor=&quot;LightGreen&quot;
74.	                    &gt;&lt;/Button&gt;
75.	        &lt;/StackLayout&gt;76.	
77.	Cambiamos el código del Stack Layout por el que aparece en el fragmento anterior, esto se vera de la siguiente manera en la pantalla de VS.
</code></pre>
<ol start="78">
<li><img src="Img022.png" alt="Img022" /></li>
<li>Aquí con esta pantalla podremos ir viendo como se ve nuestra pantalla antes de ejecutar el aplicativo.</li>
<li>Veamos cómo se ve ejecutando nuestro app.</li>
<li>Digitamos un usuario y una clave:</li>
<li><img src="Img023.png" alt="Img023" />  <img src="Img024.png" alt="Img024" /></li>
<li>Vamos a darle funcionalidad a nuestro boton inluimos un atributo Clicked que es el evento click del boton,</li>
<li><img src="Img025.png" alt="Img025" /></li>
<li><img src="Img026.png" alt="Img026" /></li>
<li>Visual Studio nos genera el nombre del método a ejecutar en el evento clic del botón y nos abre la ventana de código C# o Code Behind para escribir el código en C#.</li>
<li><img src="Img027.png" alt="Img027" /></li>
<li>Observamos en el recuadro rojo que nos muestra la plantilla del evento clic del botón.</li>
<li>Aquí colocaremos el código para llamar a otra pantalla de nuestra app.</li>
</ol>
<pre><code class="language-&lt;language&gt;">private void BtnAutenticar_Clicked(object sender, EventArgs e)
{
    this.Navigation.PushAsync();
}
</code></pre>
<ol start="90">
<li>Como observamos el método termina en Async, esto indica que es un método asincrónico, para que la aplicación continúe su ejecución sin esperar la respuesta de la acción a realizar.</li>
<li></li>
</ol>
<pre><code class="language-&lt;language&gt;">private async void BtnAutenticar_Clicked(object sender, EventArgs e)
{
    await this.Navigation.PushAsync();
}
</code></pre>
<ol start="92">
<li></li>
<li>Ahora nos toca crear una nueva pantalla para llamarla y colocarla como parámetro al método PushAsync.</li>
<li>Damos clic derecho en el proyecto NET estándar y seleccionamos Add</li>
<li><img src="Img028.png" alt="Img028" /></li>
<li>Esto abre una nueva pantalla que permite que creemos nuestra pantalla</li>
<li><img src="Img029.png" alt="Img029" /></li>
<li>En la parte izquierda ubicamos Xamarin Forms, en el centro ubicamos Content Page, en la parte inferior colocamos el nombre de nuestra pantalla y en la parte derecha inferior damos clic al botón Add para adicionar la pantalla.</li>
<li>Adicionamos el código para llamar a la pantalla nueva</li>
</ol>
<pre><code class="language-&lt;language&gt;">100.	await this.Navigation.PushAsync(new MenuPage());
</code></pre>
<ol start="101">
<li>Abrimos la pantalla creada y la modificamos de acuerdo a lo que se necesita.</li>
<li><img src="Img030.png" alt="Img030" /></li>
<li>Ejecutamos</li>
<li>Creamos nuestras pantallas de acuerdo con los botones de nuestra pantalla de Menú, ahora damos clic derecho en el nombre del proyecto NET Standard, le damos clic al botón Add, New Item, y nos muestra la siguiente pantalla.</li>
<li><img src="Img031.png" alt="Img031" /></li>
<li>En la parte izquierda seleccionamos Xamarin.Forms, en la parte central ubicamos Content Page, colocamos en nombre en la caja de texto de la parte inferior y por último, damos clic en el botón Add y se crea el nuevo formulario.</li>
<li>Esto nos crea la página de la siguiente manera:</li>
<li><img src="Img032.png" alt="Img032" /></li>
<li>Le adicionamos en la parte superior el atributo de título a la página.</li>
<li><img src="Img033.png" alt="Img033" /></li>
<li>Creamos también ClientePage, PedidoPage y ProductoPage, con esto crearemos 4 pantallas diferentes que se llamaran desde la página de Menú.</li>
<li>Ahora vamos a configurar la Navegación de nuestra App</li>
<li>Lo primero es ir a la primera página que llamamos, que es la página MainPage, y en la vista de XAML, recuerde agregar el atributo Title, debe quedar similar a los siguiente:</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot; ?&gt;
&lt;ContentPage xmlns=&quot;http://xamarin.com/schemas/2014/forms&quot;
             xmlns:x=&quot;http://schemas.microsoft.com/winfx/2009/xaml&quot;
             xmlns:local=&quot;clr-namespace:AppRepublicana&quot;
             x:Class=&quot;AppRepublicana.MainPage&quot;
114.	             Title=&quot;Ingreso al sistema&quot;&gt;
</code></pre>
<ol start="115">
<li>Ahora vamos al archivo App.xaml.cs para correguir algunas cosas y que nos empiece a funcionar como debe la navegación.</li>
</ol>
<pre><code class="language-&lt;language&gt;">public App ()
{
	InitializeComponent();

	MainPage = new NavigationPage(new MainPage());
116.	}
</code></pre>
<ol start="117">
<li>Como se aprecia el llamado ahora es con un new NavigationPage y se le pasa como parámetro la página que deseamos muestre inicialmente, en nuestro caso será la página de login.</li>
<li>Al ejecutar después de estos cambios, veremos los siguiente:</li>
<li><img src="Img034.png" alt="Img034" />  <img src="Img035.png" alt="Img035" /></li>
<li>Observamos que en la parte superior izquierda aparece una flecha de atrás, en Android la podremos eliminar, pero para iOS es necesaria pues en iOS no hay un botón hardware de atrás.</li>
<li>Vamos a eliminar el label con el título y el titulo lo colocamos en la parte superior de la barra de navegación.</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;ContentPage xmlns=&quot;http://xamarin.com/schemas/2014/forms&quot;
             xmlns:x=&quot;http://schemas.microsoft.com/winfx/2009/xaml&quot;
             x:Class=&quot;AppRepublicana.MenuPage&quot;&gt;
    &lt;ContentPage.Content&gt;
        &lt;Grid&gt;
            &lt;Grid.RowDefinitions&gt;
                &lt;RowDefinition Height=&quot;40&quot; 
                               &gt;&lt;/RowDefinition&gt;
                &lt;RowDefinition Height=&quot;*&quot;&gt;&lt;/RowDefinition&gt;
                &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
            &lt;/Grid.RowDefinitions&gt;
            &lt;StackLayout Orientation=&quot;Horizontal&quot; 
                         Grid.Row=&quot;0&quot;
                         BackgroundColor=&quot;DarkBlue&quot;
                         VerticalOptions=&quot;Center&quot;
                         HorizontalOptions=&quot;Center&quot;&gt;
                &lt;Label Text=&quot;Menu Principal&quot; 
                       TextColor=&quot;White&quot;
                       &gt;&lt;/Label&gt;
122.	            &lt;/StackLayout&gt;
</code></pre>
<ol start="123">
<li>En amarillo tenemos el label el cual vamos a eliminar y en la parte superior colocamos el text del label en la propiedad Title. De acuerdo a esto ahora se verá asi:</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot; ?&gt;
&lt;ContentPage xmlns=&quot;http://xamarin.com/schemas/2014/forms&quot;
             xmlns:x=&quot;http://schemas.microsoft.com/winfx/2009/xaml&quot;
             x:Class=&quot;AppRepublicana.MenuPage&quot;
124.	             Title=&quot;Menu Principal&quot;&gt;
</code></pre>
<ol start="125">
<li>Ahora ejecutamos nuestro App y veremos las diferentes pantallas que hemos creado, asi como los botones que acabamos de modificar el texto.</li>
<li><img src="Img036.png" alt="Img036" />   <img src="Img037.png" alt="Img037" /></li>
<li>Ahora vamos a darle un margen a la primera pantalla, y a que los botones de la pantalla menú se vean diferentes y le colocamos los eventos para que llamen a las otras páginas que hemos creado.</li>
<li>Lo primero a nuestra página MainPage le cambiamos el título:</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;ContentPage xmlns=&quot;http://xamarin.com/schemas/2014/forms&quot;
             xmlns:x=&quot;http://schemas.microsoft.com/winfx/2009/xaml&quot;
             xmlns:local=&quot;clr-namespace:AppRepublicana&quot;
             x:Class=&quot;AppRepublicana.MainPage&quot;
129.	             Title=&quot;App Universidad Republicana&quot;&gt;
</code></pre>
<ol start="130">
<li>Ahora vamos a darle un margen a la página para que no se vean los textos pegados a la izquierda, para esto en el StackLayout principal usaremos el atributo Padding y le daremos 20 como valor a la propiedad para el espacio que deseamos.</li>
</ol>
<pre><code class="language-&lt;language&gt;">131.	    &lt;StackLayout Padding=&quot;20&quot;&gt;
132.	        &lt;!-- Place new controls here --&gt;
133.	        &lt;!-- Titulo --&gt;134.	
</code></pre>
<ol start="135">
<li>Si ejecutamos ahora se vera de la siguiente forma:</li>
<li><img src="Img038.png" alt="Img038" /></li>
<li>Como se aprecia en la imagen se mucho mejor ahora con los espacios alrededor del StackPanel.</li>
<li>Para modificar el aspecto de los botones del menú crearemos lo que se conoce como un Estilo, en XAML, esto lo haremos en el archivo App.xaml.</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot; ?&gt;
&lt;Application xmlns=&quot;http://xamarin.com/schemas/2014/forms&quot;
             xmlns:x=&quot;http://schemas.microsoft.com/winfx/2009/xaml&quot;
             x:Class=&quot;AppRepublicana.App&quot;&gt;
	&lt;Application.Resources&gt;
        &lt;ResourceDictionary&gt;
            &lt;Style TargetType=&quot;Button&quot;&gt;
                &lt;Setter Property=&quot;BorderRadius&quot; Value=&quot;20&quot;&gt;&lt;/Setter&gt;
                &lt;Setter Property=&quot;BorderWidth&quot; Value=&quot;40&quot;&gt;&lt;/Setter&gt;
                &lt;Setter Property=&quot;BackgroundColor&quot; Value=&quot;DarkOrange&quot;&gt;&lt;/Setter&gt;
            &lt;/Style&gt;
        &lt;/ResourceDictionary&gt;
	&lt;/Application.Resources&gt;
139.	&lt;/Application&gt;
</code></pre>
<ol start="140">
<li>Ahora adicionamos el resourceDictionary y dentro los estilos que vayamos creando, en este caso este estilo es general a todos los botones de la aplicación, este es un estilo global y para todo botón que se adicione al App.</li>
<li><img src="Img039.png" alt="Img039" /></li>
<li>Pero los valores de altura del botón siguen llenando todo el espacio disponible, coloquemos en el estilo una altura a los botones y volvamos a ejecutar.</li>
</ol>
<pre><code class="language-&lt;language&gt;">143.	  &lt;Style TargetType=&quot;Button&quot;&gt;
144.	      &lt;Setter Property=&quot;BorderRadius&quot; Value=&quot;20&quot;&gt;&lt;/Setter&gt;
145.	      &lt;Setter Property=&quot;BorderWidth&quot; Value=&quot;40&quot;&gt;&lt;/Setter&gt;
146.	      &lt;Setter Property=&quot;BackgroundColor&quot; Value=&quot;DarkOrange&quot;&gt;&lt;/Setter&gt;
147.	      &lt;Setter Property=&quot;HeightRequest&quot; Value=&quot;40&quot;&gt;&lt;/Setter&gt;
148.	  &lt;/Style&gt;
    149.	
</code></pre>
<ol start="150">
<li>Ahora nos toca ir a la pantalla de MenuPage y agregar unos Stacklayout y colocar dentro los botones, y cambiar los Grid.Column y Grid.Row en cada StackLayout y quitarlos de los botones. Nuestro código xaml debe quedar de la siguiente manera:</li>
</ol>
<pre><code class="language-&lt;language&gt;">                &lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;0&quot;&gt;
                    &lt;Button x:Name=&quot;BtnUno&quot; Text=&quot;Ciudades&quot; 
                        Clicked=&quot;BtnUno_Clicked&quot;
                        &gt;&lt;/Button&gt;
                &lt;/StackLayout&gt;
                &lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;0&quot;&gt;
                    &lt;Button x:Name=&quot;BtnDos&quot; Text=&quot;Clientes&quot; 
                        &gt;&lt;/Button&gt;
                &lt;/StackLayout&gt;
                &lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;1&quot;&gt;
                    &lt;Button x:Name=&quot;BtnTres&quot; Text=&quot;Opcion Tres&quot; 
                        &gt;&lt;/Button&gt;
                &lt;/StackLayout&gt;
                &lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;1&quot;&gt;
                    &lt;Button x:Name=&quot;BtnCuatro&quot; Text=&quot;Opcion Cuatro&quot; 
                        &gt;&lt;/Button&gt;
151.	         &lt;/StackLayout&gt;
</code></pre>
<ol start="152">
<li>Ejecutemos y veamos cómo se ve nuestra App.</li>
<li><img src="Img040.png" alt="Img040" /></li>
<li>Adicionemos los eventos Clicked a los botones y coloquemos el código a cada uno de ellos.</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;0&quot;&gt;
    &lt;Button x:Name=&quot;BtnUno&quot; Text=&quot;Ciudades&quot; 
        Clicked=&quot;BtnUno_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;0&quot;&gt;
    &lt;Button x:Name=&quot;BtnDos&quot; Text=&quot;Clientes&quot; 
            Clicked=&quot;BtnDos_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;1&quot;&gt;
    &lt;Button x:Name=&quot;BtnTres&quot; Text=&quot;Productos&quot; 
            Clicked=&quot;BtnTres_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;1&quot;&gt;
    &lt;Button x:Name=&quot;BtnCuatro&quot; Text=&quot;Pedidos&quot; 
            Clicked=&quot;BtnCuatro_Clicked&quot;
        &gt;&lt;/Button&gt;
155.	&lt;/StackLayout&gt;
</code></pre>
<ol start="156">
<li>Ahora ya tenemos cada botón con un evento, vamos al código C# y llamemos a cada uno de las formularios que creamos antes.</li>
<li><img src="Img041.png" alt="Img041" />  <img src="Img042.png" alt="Img042" /></li>
<li><img src="Img043.png" alt="Img043" />  <img src="Img044.png" alt="Img044" /></li>
<li><img src="Img045.png" alt="Img045" />  <img src="Img046.png" alt="Img046" /></li>
<li>Hasta aquí ya hemos probado y verificado la navegación de nuestro App, ahora vamos a corregir algunos aspectos de visualización, por ejemplo, los botones del menú principal están en la parte superior de la celada en el Grid, centrémoslos verticalmente, para que se vean mejor.</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;0&quot; VerticalOptions=&quot;Center&quot;&gt;
    &lt;Button x:Name=&quot;BtnUno&quot; Text=&quot;Ciudades&quot; 
        Clicked=&quot;BtnUno_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;0&quot; VerticalOptions=&quot;Center&quot;&gt;
    &lt;Button x:Name=&quot;BtnDos&quot; Text=&quot;Clientes&quot; 
            Clicked=&quot;BtnDos_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;1&quot; Grid.Row=&quot;1&quot; VerticalOptions=&quot;Center&quot;&gt;
    &lt;Button x:Name=&quot;BtnTres&quot; Text=&quot;Productos&quot; 
            Clicked=&quot;BtnTres_Clicked&quot;
        &gt;&lt;/Button&gt;
&lt;/StackLayout&gt;
&lt;StackLayout Grid.Column=&quot;2&quot; Grid.Row=&quot;1&quot; VerticalOptions=&quot;Center&quot;&gt;
    &lt;Button x:Name=&quot;BtnCuatro&quot; Text=&quot;Pedidos&quot; 
            Clicked=&quot;BtnCuatro_Clicked&quot;
        &gt;&lt;/Button&gt;
161.	&lt;/StackLayout&gt;
</code></pre>
<ol start="162">
<li>A cada uno de los StackLayout que contienen los botones, le agregamos el atributo VerticalOptions y le asignamos el valor Center, con esto el aspecto de esta pantalla mejora mucho.</li>
<li><img src="Img047.png" alt="Img047" /></li>
<li>Ya que tenemos desarrollada la pantalla de Clientes, vamos a mejorar su presentación, para ello vamos a crear un Grid y a incluir los controles que ya hemos visto en este Grid para que armonice el ancho de columnas de la izquierda y el de la derecha las cajas de texto, además, eliminaremos el label con el título, pues ya en la barra de navegación tenemos el título.</li>
<li>Vamos a cambiar el código XAML por el siguiente:</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;Grid Padding=&quot;10&quot;&gt;
    &lt;Grid.RowDefinitions&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
        &lt;RowDefinition Height=&quot;30&quot;&gt;&lt;/RowDefinition&gt;
    &lt;/Grid.RowDefinitions&gt;
    &lt;Grid.ColumnDefinitions&gt;
        &lt;ColumnDefinition Width=&quot;80&quot;&gt;&lt;/ColumnDefinition&gt;
        &lt;ColumnDefinition Width=&quot;*&quot;&gt;&lt;/ColumnDefinition&gt;
    &lt;/Grid.ColumnDefinitions&gt;

    &lt;Label Text=&quot;NIT: &quot;
               Grid.Row=&quot;0&quot; Grid.Column=&quot;0&quot;
               &gt;&lt;/Label&gt;
    &lt;Entry x:Name=&quot;ENit&quot; Placeholder=&quot;Nit del cliente&quot;
               Grid.Row=&quot;0&quot; Grid.Column=&quot;1&quot;
               Keyboard=&quot;Numeric&quot;&gt;&lt;/Entry&gt;

    &lt;Label Text=&quot;Razon Social: &quot;
               Grid.Row=&quot;1&quot; Grid.Column=&quot;0&quot;
               &gt;&lt;/Label&gt;
    &lt;Entry x:Name=&quot;ERazon&quot; Placeholder=&quot;Razon social&quot;
               Grid.Row=&quot;1&quot; Grid.Column=&quot;1&quot;
               Keyboard=&quot;Text&quot;&gt;&lt;/Entry&gt;

    &lt;Label Text=&quot;Contacto: &quot;
           Grid.Row=&quot;2&quot; Grid.Column=&quot;0&quot;
           &gt;&lt;/Label&gt;
    &lt;Entry x:Name=&quot;EContacto&quot; Placeholder=&quot;Nombre contacto&quot;
               Grid.Row=&quot;2&quot; Grid.Column=&quot;1&quot;
               Keyboard=&quot;Text&quot;&gt;&lt;/Entry&gt;

    &lt;Label Text=&quot;Email: &quot;
               Grid.Row=&quot;3&quot; Grid.Column=&quot;0&quot;
               &gt;&lt;/Label&gt;
    &lt;Entry x:Name=&quot;EEmail&quot; Placeholder=&quot;Correo electronico&quot;
               Grid.Row=&quot;3&quot; Grid.Column=&quot;1&quot;
               Keyboard=&quot;Email&quot;&gt;&lt;/Entry&gt;

    &lt;Label Text=&quot;Celular: &quot;
               Grid.Row=&quot;4&quot; Grid.Column=&quot;0&quot;
               &gt;&lt;/Label&gt;
    &lt;Entry x:Name=&quot;ECelular&quot; Placeholder=&quot;Numero del celular&quot;
               Grid.Row=&quot;4&quot; Grid.Column=&quot;1&quot;
               &gt;&lt;/Entry&gt;

    &lt;Button x:Name=&quot;BtnGrabar&quot; Text=&quot;Guardar&quot;
                Grid.Row=&quot;5&quot; Grid.Column=&quot;1&quot;
            &gt;&lt;/Button&gt;

166.	&lt;/Grid&gt;
</code></pre>
<ol start="167">
<li>Ahora ejecutamos y vemos como se ve nuestro App</li>
<li><img src="Img048.png" alt="Img048" /></li>
<li>Se aprecia que las letras están recortadas en la parte superior, asi que vamos a aumentar el alto de las filas.</li>
</ol>
<pre><code class="language-&lt;language&gt;">&lt;Grid.RowDefinitions&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
    &lt;RowDefinition Height=&quot;40&quot;&gt;&lt;/RowDefinition&gt;
170.	&lt;/Grid.RowDefinitions&gt;
</code></pre>
<ol start="171">
<li>Después del ajuste, nuestra pantalla se ve asi:</li>
<li><img src="Img049.png" alt="Img049" /></li>
<li></li>
</ol>


</body>
</html>
