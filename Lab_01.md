# Módulo 1: Exploración de ASP.NET Core

# Laboratorio: Exploración de ASP.NET Core

> **Sobre esta traducción:** Se conservan los nombres de proyectos, archivos, plantillas, opciones de interfaz y fragmentos de código tal como aparecen en el material. El texto proporcionado omite varios bloques de código del ejercicio 1; se indican en su lugar sin inventarlos. En el ejercicio 3 se señalan dos referencias a carpetas y proyectos que parecen errores del original.

## Escenario general

Trabajas como desarrollador júnior en Adventure Works. Un desarrollador sénior te ha pedido que investigues la posibilidad de crear una aplicación web con ASP.NET Core para los clientes de la organización, similar a una que vio en Internet. La aplicación promoverá una comunidad de ciclistas que utilizan equipos de Adventure Works y permitirá que sus miembros compartan experiencias. La iniciativa busca aumentar la popularidad de Adventure Works Cycles y, con ello, sus ventas.

Se te ha pedido que comiences a planificar la aplicación y examines los modelos de programación disponibles para quienes desarrollan con ASP.NET Core. Para ello, crearás aplicaciones web básicas con tres modelos diferentes: Razor Pages, Web API y MVC.

## Ejercicio 1: Exploración de una aplicación Razor Pages

### Escenario

En este ejercicio crearás una aplicación sencilla de Razor Pages y explorarás su estructura.

Las tareas principales son crear la aplicación, explorar su estructura, agregar una función sencilla y ejecutarla.

### Tarea 1: Crear una aplicación Razor Pages

1. Inicia **Visual Studio**.
2. En la ventana **Start Page - Microsoft Visual Studio**, abre el menú **File**, elige **New** y luego **Project**.
3. En **Create a new project**, verifica que esté seleccionado **C#** en la lista de lenguajes.
4. Selecciona **ASP.NET Core Web App** y haz clic en **Next**.
5. En **Project Name**, escribe `ActorsRazorPages` y haz clic en **Next**.
6. En **Additional information**, selecciona **.NET 8.0 (Long-term support)** en la lista superior.
7. Asegúrate de que **Configure for HTTPS** no esté marcada. Deja las demás opciones con sus valores predeterminados.
8. Haz clic en **Create**.
9. En Visual Studio, abre el menú **Debug** y elige **Start Without Debugging**. Espera a que se abra Microsoft Edge.

   > **Nota:** Si se te pide confiar en el certificado SSL de IIS Express, haz clic en **Yes**.

10. En Edge, haz clic en **Privacy** en la barra de navegación para revisar esa página.
11. Cierra Edge.

### Tarea 2: Explorar la estructura de la aplicación

1. En **Solution Explorer**, expande **Pages** y abre `_ViewStart.cshtml`.
2. Observa que el valor de `Layout` es `"_Layout"`.

   > **Nota:** Esto indica que los archivos de **Pages** utilizan el mismo diseño, definido en `~/Pages/Shared/_Layout.cshtml`.

3. Dentro de **Pages**, abre `Privacy.cshtml`.
4. Examina el código Razor y comprueba que no contiene enlaces a archivos `.css`.
5. Expande **Pages > Shared** y abre `_Layout.cshtml`.
6. En el elemento `head`, observa el enlace a `~/css/site.css`.
7. Expande **wwwroot > css** y abre `site.css`.

   > **Nota:** Esta es la hoja de estilos CSS que se aplica desde `_Layout.cshtml`.

### Tarea 3: Agregar una función sencilla

1. Haz clic derecho en **Pages**, elige **Add > Razor Page…**.
2. En **Add New Scaffolded Item**, selecciona **Razor Page - Empty** y haz clic en **Add**.
3. En **Name**, escribe `TestPage.cshtml` y haz clic en **Add**.
4. En `TestPage.cshtml`, reemplaza el contenido que aparece debajo de la línea `@model` con el código indicado en el laboratorio.

   > **Código ausente:** El texto proporcionado no incluye el bloque que se debe insertar aquí.

5. En **Solution Explorer**, expande **Pages > Shared** y abre `_Layout.cshtml`.
6. Localiza el código indicado por el laboratorio y coloca el cursor después de él. Pulsa **Enter** e introduce el código nuevo.

   > **Código ausente:** El texto proporcionado no incluye el código que se debe localizar ni el que se debe agregar.

7. Haz clic derecho en el proyecto **ActorsRazorPages** y elige **Add > New Folder**.
8. Escribe `Models` y pulsa **Enter**.
9. Haz clic derecho en **Models** y elige **Add > Class…**.
10. En **Name**, escribe `Actor.cs` y haz clic en **Add**.
11. En `Actor.cs`, coloca el cursor después de la segunda llave de apertura `{`, pulsa **Enter** e introduce el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

12. Haz clic derecho en **Models** y elige **Add > New Item…**.
13. Selecciona **Interface**.
14. En **Name**, escribe `IData.cs` y haz clic en **Add**.
15. En la interfaz `IData`, comprueba que la palabra `interface` esté precedida por `public`; agrégala si hace falta.
16. Coloca el cursor después de la segunda llave de apertura `{`, pulsa **Enter** e introduce el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

17. Haz clic derecho en **Models** y elige **Add > Existing Item…**.
18. Ve a `D:\Allfiles\Mod01\Labfiles\01_ActorsRazorPages_begin`, selecciona `Data.cs` y haz clic en **Add**.

    > **Nota:** Examina el contenido de `Data.cs`. Es posible que aparezcan advertencias sobre propiedades que no aceptan valores nulos. No impiden que el código se ejecute. Para suprimirlas, abre **Properties** del proyecto **ActorsRazorPages** y, en la pestaña **Build**, cambia **Nullable** a **Disable**.

19. Haz clic derecho en **wwwroot** y elige **Add > New Folder**.
20. Escribe `images` y pulsa **Enter**.
21. Haz clic derecho en la carpeta **images** y elige **Add > Existing Item…**.
22. Ve a `D:\Allfiles\Mod01\Labfiles\01_ActorsRazorPages_begin\Images`, cambia el filtro a **All Files (*.*)**, selecciona todas las imágenes y haz clic en **Add**.
23. Haz clic derecho en **Pages** y elige **Add > New Folder**.
24. Escribe `Actors` y pulsa **Enter**.
25. Haz clic derecho en **Pages > Actors** y elige **Add > Razor Page…**.
26. En **Add New Scaffolded Item**, haz clic en **Add**.
27. En **Name**, escribe `Index` y haz clic en **Add**.
28. Expande `Index.cshtml`, abre `Index.cshtml.cs`, selecciona el código indicado por el laboratorio y elimínalo.

    > **Código ausente:** El texto proporcionado no muestra qué código se debe seleccionar.

29. Al final de la instrucción `using Microsoft.AspNetCore.Mvc.RazorPages`, pulsa **Enter** y agrega el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

30. Dentro de la clase de `Index.cshtml.cs`, coloca el cursor después de la segunda llave de apertura `{`, pulsa **Enter** e introduce el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

31. Abre **Pages > Actors > Index.cshtml** y reemplaza el contenido que aparece debajo de `@model` con el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

32. Haz clic derecho en **Pages > Actors** y elige **Add > Existing Item…**.
33. Ve a `D:\Allfiles\Mod01\Labfiles\01_ActorsRazorPages_begin\Pages`, cambia el filtro a **All Files (*.*)**, selecciona `Details.cshtml.cs` y `Details.cshtml`, y haz clic en **Add**.

    > **Nota:** Examina el contenido de ambos archivos.

34. Abre `Program.cs` y agrega al principio del archivo el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

35. Después de `builder.Services.AddRazorPages();`, pulsa **Enter** e introduce el código indicado.

    > **Código ausente:** El texto proporcionado no incluye ese bloque.

36. Abre **Pages > Shared > _Layout.cshtml**, localiza el código indicado, coloca el cursor después, pulsa **Enter** e introduce el código nuevo.

    > **Código ausente:** El texto proporcionado no incluye ninguno de esos dos bloques.

### Tarea 4: Ejecutar la aplicación

1. En Visual Studio, elige **File > Save All**.
2. Elige **Debug > Start Without Debugging**.
3. Visita las páginas **Test Page** y **Actors** que agregaste.

   > **Nota:** La página **Test Page** debe mostrar el título **Test Page** y el texto **“This is a Test Page”**. La página **Actors** corresponde a `Index.cshtml` dentro de la carpeta **Actors**.

4. En la página **Actors**, haz clic en **Details** junto a cualquiera de los actores.

   > **Nota:** El navegador debe mostrar `Details.cshtml`, dentro de **Actors**.

5. Comprueba que `site.css` aplica estilos a todas las páginas.
6. Cierra Edge y luego Visual Studio.

**Resultado:** Habrás creado en Visual Studio una aplicación Razor Pages sencilla y funcional.

## Ejercicio 2: Exploración de una aplicación Web API

### Escenario

En este ejercicio crearás una aplicación sencilla de Web API y explorarás su estructura. Las tareas principales son crearla, examinar su estructura, agregarle una función sencilla y ejecutarla.

### Tarea 1: Crear una aplicación Web API

1. Inicia **Visual Studio**.
2. En **Start Page - Microsoft Visual Studio**, elige **File > New > Project**.
3. En **Create a new project**, verifica que **C#** esté seleccionado como lenguaje.
4. Selecciona **ASP.NET Core Web API** y haz clic en **Next**.
5. En **Project Name**, escribe `CakeStoreApi` y haz clic en **Next**.
6. En **Additional information**, selecciona **.NET 8.0 (Long-term support)**.
7. Comprueba que **Configure for HTTPS** no esté marcada y conserva los demás valores predeterminados.

> **Observación:** En el texto proporcionado, esta tarea termina aquí y no incluye expresamente el paso de hacer clic en **Create**. Para continuar con la tarea 2, crea el proyecto.

### Tarea 2: Explorar la estructura de la aplicación

1. En **Solution Explorer**, expande **Controllers** y abre `WeatherForecastController.cs`.

   > **Nota:** El método `Get()` devuelve una matriz de pronósticos.

2. Elige **Debug > Start Without Debugging**.

   > **Nota:** El navegador muestra una página de Swagger con los métodos de la API, sus parámetros, si los hay, y sus respuestas. Swagger permite mostrar API que cumplen la especificación OpenAPI.

3. En Edge, expande el método **Get** para ver que no recibe parámetros y responde con un objeto JSON.
4. En Swagger, haz clic en **Try it out** y luego en **Execute**.

   > **Nota:** Swagger muestra la solicitud y la respuesta. El cuerpo de la respuesta es una matriz JSON de pronósticos del tiempo.

5. Cierra Edge.

### Tarea 3: Agregar una función sencilla

1. En **Solution Explorer**, haz clic derecho en **CakeStoreApi** y elige **Add > New Folder**.
2. Escribe `Models` y pulsa **Enter**.
3. Haz clic derecho en **Models** y elige **Add > Class…**.
4. En **Name**, escribe `CakeStore` y haz clic en **Add**.
5. Dentro de la clase de `CakeStore.cs`, después de la segunda llave de apertura `{`, introduce:

   ```csharp
   public int Id { get; set; }
   public string CakeType { get; set; }
   public int Quantity { get; set; }
   ```

6. Haz clic derecho en **Models** y elige **Add > New Item…**.
7. Selecciona **Interface**.
8. En **Name**, escribe `IData` y haz clic en **Add**.
9. Comprueba que la declaración de la interfaz `IData` incluya `public`; agrégalo si es necesario.
10. Dentro de la interfaz, después de la segunda llave de apertura `{`, introduce:

    ```csharp
    List<CakeStore> CakesList { get; set; }
    List<CakeStore> CakesInitializeData();
    CakeStore GetCakeById(int? id);
    ```

11. Haz clic derecho en **Models** y elige **Add > Existing Item…**.
12. Ve a `D:\Allfiles\Mod01\Labfiles\02_CakeStoreApi_begin`, selecciona `Data.cs` y haz clic en **Add**.

    > **Nota:** Examina el contenido de `Data.cs`.

13. Haz clic derecho en **Controllers** y elige **Add > Controller**.
14. En **Add New Scaffolded Item**, selecciona **API** y luego **API Controller - Empty**. Haz clic en **Add**.
15. En **Name**, escribe `CakeStoreApiController` y haz clic en **Add**.
16. En `CakeStoreApiController.cs`, después de la instrucción `using Microsoft.AspNetCore.Mvc`, agrega:

    ```csharp
    using CakeStoreApi.Models;
    ```

17. Dentro de la clase del controlador, después de la segunda llave de apertura `{`, introduce:

    ```csharp
    private IData _data;

    public CakeStoreApiController(IData data)
    {
        _data = data;
    }

    [HttpGet("/api/CakeStore")]
    public ActionResult<List<CakeStore>> GetAll()
    {
        return _data.CakesInitializeData();
    }

    [HttpGet("/api/CakeStore/{id}", Name = "GetCake")]
    public ActionResult<CakeStore> GetById(int? id)
    {
        var item = _data.GetCakeById(id);
        if (item == null)
        {
            return NotFound();
        }
        return new ObjectResult(item);
    }
    ```

    > **Nota:** El contenido de los atributos `HttpGet` indica las URL que se deben usar para llamar a cada acción.

18. Abre `Program.cs`.
19. Agrega al principio del archivo:

    ```csharp
    using CakeStoreApi.Models;
    ```

20. Después de `builder.Services.AddSwaggerGen();`, introduce:

    ```csharp
    builder.Services.AddSingleton<IData, Data>();
    ```

### Tarea 4: Ejecutar la aplicación

1. En Visual Studio, elige **File > Save All**.
2. Elige **Debug > Start Without Debugging**.
3. En Edge, expande el método **Get** de **CakeStoreApi**. Comprueba que no recibe parámetros y responde con JSON.
4. Haz clic en **Try it out** y luego en **Execute**.

   > **Nota:** Swagger muestra la solicitud y una respuesta JSON con el inventario de pasteles. También aparece una segunda variante de GET que recibe un parámetro entero.

5. Contrae el primer método **Get** y expande el segundo, que recibe el parámetro `id`.
6. Haz clic en **Try it out**, escribe `2` como valor de `id` y luego haz clic en **Execute**.

   > **Nota:** La respuesta contiene un solo elemento del inventario: el pastel de fresa, cuyo `id` es `2`.

7. Observa la dirección del navegador, que debería tener la forma `localhost:[puerto]/swagger/index.html`. Sustitúyela por `localhost:[puerto]/api/CakeStore/2`, usando el número de puerto real, y pulsa **Enter**.

   > **Nota:** El navegador muestra directamente el JSON del pastel de fresa. También puedes probar `localhost:[puerto]/api/CakeStore/`, sin `id`.

8. Cierra Edge.
9. En Visual Studio, elige **File > Exit**.

**Resultado:** Habrás creado en Visual Studio una aplicación Web API sencilla con ASP.NET Core.

## Ejercicio 3: Exploración de una aplicación MVC

### Escenario

En este ejercicio crearás una aplicación MVC sencilla y explorarás su estructura. Las tareas principales son crear la aplicación, explorar su estructura, agregar una función sencilla y ejecutarla.

### Tarea 1: Crear una aplicación MVC

1. Inicia **Visual Studio**.
2. En **Start Page - Microsoft Visual Studio**, elige **File > New > Project**.
3. En **Create a new project**, verifica que esté seleccionado **C#**.
4. Selecciona **ASP.NET Core Web App (Model-View-Controller)** y haz clic en **Next**.
5. En **Project Name**, escribe `AnimalsMvc` y haz clic en **Next**.
6. En **Additional information**, selecciona **.NET 8.0 (Long-term support)**.
7. Asegúrate de que **Configure for HTTPS** no esté marcada y deja las demás opciones con sus valores predeterminados.
8. Haz clic en **Create**.
9. En Visual Studio, elige **Debug > Start Without Debugging**.
10. En Edge, haz clic en **Privacy** en la barra de navegación y revisa su contenido.
11. Cierra Edge.
12. En Visual Studio, elige **Debug > Stop Debugging**.

### Tarea 2: Explorar la estructura de la aplicación

> **Posible error del original:** En varios pasos de esta tarea aparece **ActorsRazorPages**. El proyecto que se creó en este ejercicio es **AnimalsMvc**. También se menciona **Pages > Shared**, aunque en MVC corresponde **Views > Shared**.

1. En **Solution Explorer** del proyecto **AnimalsMvc**, observa que no existe una carpeta **Pages**. Expande **Views** y abre `_ViewStart.cshtml`.
2. Observa que el valor de `Layout` es `"_Layout"`, igual que en el ejemplo de Razor Pages del ejercicio 1.
3. En **Views > Home**, abre `Privacy.cshtml`.
4. Examina el código Razor y comprueba que no contiene enlaces a archivos `.css`.
5. Expande **Views > Shared** y abre `_Layout.cshtml`.
6. En el elemento `head`, observa el enlace a `~/css/site.css`.

   > **Nota:** Esta hoja de estilos se aplica desde `_Layout.cshtml` de la misma forma que en Razor Pages. El archivo de diseño es algo diferente porque esta aplicación utiliza MVC; por ejemplo, cambian los enlaces de navegación.

7. El original indica cerrar Edge en este punto. Si sigue abierto, ciérralo.

### Tarea 3: Agregar una función sencilla

1. En **Solution Explorer**, expande **Controllers**, abre `HomeController.cs` y localiza:

   ```csharp
   public IActionResult Error()
   {
       return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
   }
   ```

2. Después de la llave de cierre `}` de ese método, pulsa **Enter** y agrega:

   ```csharp
   public IActionResult TestPage()
   {
       return View();
   }
   ```

3. Haz clic derecho en el código agregado y selecciona **Add View…**.
4. En **Add New Scaffolded Item**, comprueba que esté seleccionada **Razor View**, no **Razor View - Empty**, y haz clic en **Add**.
5. En **Add Razor View**, verifica que **View name** sea `TestPage` y que **Template** sea **Empty (without model)**.
6. Desmarca **Create as a partial view**, marca **Use a layout page** y haz clic en **Add**.

   > **Nota:** Visual Studio tardará un momento en generar la vista.

7. En `TestPage.cshtml`, selecciona:

   ```html
   <h1>TestPage</h1>
   ```

8. Sustitúyelo por:

   ```html
   <h2>This is a Test Page</h2>
   ```

9. En **Views > Shared**, abre `_Layout.cshtml` y localiza:

   ```html
   <li class="nav-item">
       <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
   </li>
   ```

10. Después de ese bloque, agrega:

    ```html
    <li>
        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="TestPage">Test Page</a>
    </li>
    ```

11. Haz clic derecho en **Models** y elige **Add > Class…**.
12. En **Name**, escribe `Animal` y haz clic en **Add**.
13. Dentro de la clase de `Animal.cs`, después de la segunda llave de apertura `{`, introduce:

    ```csharp
    public int Id { get; set; }
    public string Name { get; set; }
    public string ImageName { get; set; }
    public string UniqueInformation { get; set; }
    public string Category { get; set; }
    ```

14. Haz clic derecho en **Models** y elige **Add > New Item…**.
15. Selecciona **Interface**.
16. En **Name**, escribe `IData` y haz clic en **Add**.
17. Comprueba que la interfaz esté declarada como `public`.
18. Dentro de la interfaz, después de la segunda llave de apertura `{`, introduce:

    ```csharp
    List<Animal> AnimalsList { get; set; }
    List<Animal> AnimalsInitializeData();
    Animal GetAnimalById(int? id);
    ```

19. Haz clic derecho en **Models** y elige **Add > Existing Item…**.
20. Ve a `D:\Allfiles\Mod01\Labfiles\03_AnimalsMvc_begin`, selecciona `Data.cs` y haz clic en **Add**.

    > **Nota:** Examina el contenido de `Data.cs`.

21. Haz clic derecho en **Models** y elige **Add > Class…**.
22. En **Name**, escribe `IndexViewModel` y haz clic en **Add**.
23. Dentro de la clase de `IndexViewModel.cs`, agrega:

    ```csharp
    public List<Animal> Animals { get; set; }
    ```

24. Haz clic derecho en **Controllers** y elige **Add > Controller**.
25. En **Add New Scaffolded Item**, selecciona **MVC Controller - Empty** y haz clic en **Add**.
26. En **Name**, escribe `AnimalsController` y haz clic en **Add**.
27. En `AnimalsController.cs`, después de `using Microsoft.AspNetCore.Mvc`, agrega:

    ```csharp
    using AnimalsMvc.Models;
    ```

28. Selecciona y elimina el método generado:

    ```csharp
    public IActionResult Index()
    {
        return View();
    }
    ```

29. Dentro de la clase de `AnimalsController.cs`, después de la segunda llave de apertura `{`, introduce:

    ```csharp
    private IData _tempData;

    public AnimalsController(IData tempData)
    {
        _tempData = tempData;
    }

    public IActionResult Index()
    {
        List<Animal> animals = _tempData.AnimalsInitializeData();
        IndexViewModel indexViewModel = new IndexViewModel();
        indexViewModel.Animals = animals;
        return View(indexViewModel);
    }

    public IActionResult Details(int? id)
    {
        var model = _tempData.GetAnimalById(id);
        if (model == null)
        {
            return NotFound();
        }
        return View(model);
    }
    ```

30. Haz clic derecho en **wwwroot** y elige **Add > New Folder**.
31. Escribe `images` y pulsa **Enter**.
32. Haz clic derecho en **images** y elige **Add > Existing Item…**.
33. Ve a `D:\Allfiles\Mod01\Labfiles\03_AnimalsMvc_begin\Images`, cambia el filtro a **All Files (*.*)**, selecciona todas las imágenes y haz clic en **Add**.
34. En `AnimalsController.cs`, localiza `public IActionResult Index()`, haz clic derecho sobre ese código y elige **Add View…**.
35. En **Add New Scaffolded Item**, selecciona **Razor View**, no **Razor View - Empty**, y haz clic en **Add**.
36. En **Add Razor View**, verifica que **View name** sea `Index` y que **Template** sea **Empty (without model)**.
37. Desmarca **Create as a partial view**, marca **Use a layout page** y haz clic en **Add**.

    > **Nota:** Visual Studio tardará un momento en generar la vista.

38. Borra todo el contenido de `Index.cshtml` y escribe:

    ```cshtml
    @model AnimalsMvc.Models.IndexViewModel
    @{
        ViewData["Title"] = "Index";
    }

    <h2>Index</h2>

    <table class="table">
        <thead>
            <tr>
                <th>
                    @Html.DisplayNameFor(model => model.Animals[0].Name)
                </th>
                <th>
                    @Html.DisplayNameFor(model => model.Animals[0].Category)
                </th>
                <th></th>
            </tr>
        </thead>
        <tbody>
            @foreach (var item in Model.Animals)
            {
                <tr>
                    <td>
                        @Html.DisplayFor(modelItem => item.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(modelItem => item.Category)
                    </td>
                    <td>
                        <a asp-action="Details" asp-route-id="@item.Id">Details</a>
                    </td>
                </tr>
            }
        </tbody>
    </table>
    ```

39. En **Controllers**, abre `AnimalsController.cs`, localiza `public IActionResult Details(int? id)`, haz clic derecho sobre ese código y elige **Add View…**.
40. En **Add New Scaffolded Item**, selecciona **Razor View**, no **Razor View - Empty**, y haz clic en **Add**.
41. En **Add Razor View**, verifica que **View name** sea `Details` y que **Template** sea **Empty (without model)**.
42. Desmarca **Create as a partial view**, marca **Use a layout page** y haz clic en **Add**.
43. Borra todo el contenido de `Details.cshtml` y escribe:

    ```cshtml
    @model AnimalsMvc.Models.Animal
    @{
        ViewData["Title"] = "Details";
    }
    <h2>Details</h2>
    <div>
        <h4>Animal</h4>
        <hr />
        <dl class="dl-horizontal">
            <dt>
                @Html.DisplayNameFor(model => model.Name)
            </dt>
            <dd>
                @Html.DisplayFor(model => model.Name)
            </dd>
            <dt>
                @Html.DisplayNameFor(model => model.Category)
            </dt>
            <dd>
                @Html.DisplayFor(model => model.Category)
            </dd>
            <dt>
                @Html.DisplayNameFor(model => model.UniqueInformation)
            </dt>
            <dd>
                @Html.DisplayFor(model => model.UniqueInformation)
            </dd>
        </dl>
        <div style="padding:10px;">
            @if (Model.ImageName != "")
            {
                <img src="~/images/@Model.ImageName" alt="Sample Image" height="300" />
            }
        </div>
    </div>
    <div>
        <a asp-action="Index">Back to List</a>
    </div>
    ```

44. En **Views > Shared**, abre `_Layout.cshtml` y localiza el enlace a **Test Page**:

    ```html
    <li>
        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="TestPage">Test Page</a>
    </li>
    ```

45. Después de ese bloque, agrega:

    ```html
    <li>
        <a class="nav-link text-dark" asp-area="" asp-controller="Animals" asp-action="Index">Animals</a>
    </li>
    ```

46. Abre `Program.cs`.
47. Después de `builder.Services.AddControllersWithViews();`, agrega:

    ```csharp
    builder.Services.AddSingleton<IData, Data>();
    ```

    > **Nota:** También se necesita `using AnimalsMvc.Models;` al principio de este archivo; según el original, Visual Studio lo agrega automáticamente.

### Tarea 4: Ejecutar la aplicación

1. En Visual Studio, elige **File > Save All**.
2. Elige **Debug > Start Without Debugging**.
3. En Edge, haz clic en **Test Page** en la barra de navegación.

   > **Nota:** Debe aparecer el texto **“This is a Test Page”**.

4. Desde **Test Page**, haz clic en **Animals** en la barra de navegación.

   > **Nota:** Debe aparecer la vista `Index.cshtml` de **Animals**.

5. Selecciona un animal y haz clic en **Details**.

   > **Nota:** Debe aparecer la vista `Details.cshtml` de **Animals**.

6. Comprueba que todas las páginas utilicen el diseño y los estilos estándar del sitio.
7. Cierra Edge.
8. En Visual Studio, elige **File > Exit**.

**Resultado:** Habrás creado en Visual Studio una aplicación MVC sencilla.
