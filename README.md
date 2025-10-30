<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mi Página Personal</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #f4f4f9;
      color: #222;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    header {
      background: #4a6cf7;
      color: white;
      width: 100%;
      text-align: center;
      padding: 1rem 0;
    }
    main {
      max-width: 800px;
      width: 90%;
      background: white;
      margin: 2rem 0;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    textarea {
      width: 100%;
      height: 300px;
      font-size: 1rem;
      padding: 1rem;
      border: 1px solid #ccc;
      border-radius: 8px;
      resize: vertical;
      display: none;
    }
    #saveBtn {
      display: none;
      margin-top: 1rem;
      padding: 0.7rem 1.2rem;
      background: #4a6cf7;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    #saveBtn:hover {
      background: #3755d8;
    }
    #content {
      white-space: pre-wrap;
      word-wrap: break-word;
    }
    @media (max-width: 600px) {
      main { padding: 1rem; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Mi Página Personal</h1>
  </header>
  <main>
    <div id="content">Bienvenido a mi página. Solo yo puedo editar este texto.</div>
    <textarea id="editor"></textarea>
    <button id="saveBtn">Guardar cambios</button>
  </main>

  <script>
    const PASSWORD = "2013"; // 🔒 Cambia esto por tu propia contraseña
    const content = document.getElementById("content");
    const editor = document.getElementById("editor");
    const saveBtn = document.getElementById("saveBtn");

    // Cargar texto guardado
    if (localStorage.getItem("pageContent")) {
      content.textContent = localStorage.getItem("pageContent");
    }

    // Pregunta si eres el dueño
    const pass = prompt("Introduce la contraseña si eres el dueño (deja vacío para solo leer):");
    if (pass === PASSWORD) {
      editor.style.display = "block";
      saveBtn.style.display = "inline-block";
      editor.value = content.textContent;

      saveBtn.onclick = () => {
        localStorage.setItem("pageContent", editor.value);
        content.textContent = editor.value;
        alert("Contenido guardado ✅");
      };
    }
  </script>
</body>
</html>
