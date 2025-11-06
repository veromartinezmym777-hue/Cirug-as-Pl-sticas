
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Integración de Páginas Web</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 0;
        }

        .button-container {
            margin-top: 20px;
        }
 
        button {
            margin: 10px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }

        iframe {
            width: 90%;
            height: 600px;
            margin-top: 20px;
            border: 1px solid #ccc;
        }
    </style>
</head>
<body>

    <h1>Explora las siguientes páginas</h1>

    <div class="button-container">
        <button onclick="cargarPagina('file:///C:/Users/bel-s208-lt-038.UMD/Desktop/Formulario%20clientes.html')">Formulario de clientes</button>
        <button onclick="cargarPagina('file:///C:/Users/bel-s208-lt-038.UMD/Desktop/Juego.html')">Juego</button>
        <button onclick="cargarPagina('file:///C:/Users/bel-s208-lt-038.UMD/Desktop/Cirujiasplasticas.html')">Cirujiasplasticas</button>
    </div>

    <iframe id="visor" src="" title="Visor de páginas"></iframe>

    <script>
        function cargarPagina(url) {
            document.getElementById('visor').src = url;
        }
    </script>

</body>
</html>
