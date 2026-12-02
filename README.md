
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Seletor de Cores</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #dbeafe, #fce7f3);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .cartao {
            background: white;
            width: 100%;
            max-width: 400px;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.12);
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        p {
            color: #777;
            margin-bottom: 20px;
        }

        .visualizacao {
            width: 100%;
            height: 150px;
            background: #3498db;
            border-radius: 12px;
            margin-bottom: 20px;
            transition: background 0.3s;
        }

        input[type="color"] {
            width: 100%;
            height: 55px;
            border: none;
            cursor: pointer;
            margin-bottom: 20px;
        }

        .paleta {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .cor {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid #ddd;
            cursor: pointer;
        }

        .cor:hover {
            transform: scale(1.15);
        }

        .codigos {
            background: #f3f4f6;
            padding: 15px;
            border-radius: 10px;
            text-align: left;
            line-height: 2;
            font-family: monospace;
        }

        .codigos span {
            color: #2563eb;
            font-weight: bold;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 15px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 15px;
        }

        button:hover {
            opacity: 0.85;
        }
    </style>
</head>

<body>

    <div class="cartao">

        <h1>🎨 Seletor de Cores</h1>
        <p>Escolha sua cor favorita!</p>

        <div class="visualizacao" id="visualizacao"></div>

        <input type="color" id="seletor" value="#3498db">

        <h3>Paleta de cores</h3>

        <div class="paleta">
            <button class="cor" style="background:#ff0000" data-cor="#ff0000"></button>
            <button class="cor" style="background:#ff8000" data-cor="#ff8000"></button>
            <button class="cor" style="background:#ffff00" data-cor="#ffff00"></button>
            <button class="cor" style="background:#00cc66" data-cor="#00cc66"></button>
            <button class="cor" style="background:#0099ff" data-cor="#0099ff"></button>
            <button class="cor" style="background:#9933ff" data-cor="#9933ff"></button>
            <button class="cor" style="background:#ff66b2" data-cor="#ff66b2"></button>
            <button class="cor" style="background:#000000" data-cor="#000000"></button>
            <button class="cor" style="background:#808080" data-cor="#808080"></button>
            <button class="cor" style="background:#ffffff" data-cor="#ffffff"></button>
            <button class="cor" style="background:#8b4513" data-cor="#8b4513"></button>
            <button class="cor" style="background:#00cccc" data-cor="#00cccc"></button>
        </div>

        <div class="codigos">
            <div><strong>HEX:</strong> <span id="hex">#3498DB</span></div>
            <div><strong>RGB:</strong> <span id="rgb">rgb(52, 152, 219)</span></div>
        </div>

        <button id="copiar">Copiar código HEX</button>

    </div>

    <script>
        const seletor = document.getElementById("seletor");
        const visualizacao = document.getElementById("visualizacao");
        const hexTexto = document.getElementById("hex");
        const rgbTexto = document.getElementById("rgb");
        const copiar = document.getElementById("copiar");

        function atualizarCor(cor) {

            seletor.value = cor;
            visualizacao.style.backgroundColor = cor;

            hexTexto.textContent = cor.toUpperCase();

            const r = parseInt(cor.slice(1, 3), 16);
            const g = parseInt(cor.slice(3, 5), 16);
            const b = parseInt(cor.slice(5, 7), 16);

            rgbTexto.textContent = `rgb(${r}, ${g}, ${b})`;
        }

        seletor.addEventListener("input", () => {
            atualizarCor(seletor.value);
        });

        document.querySelectorAll(".cor").forEach(botao => {
            botao.addEventListener("click", () => {
                atualizarCor(botao.dataset.cor);
            });
        });

        copiar.addEventListener("click", async () => {
            try {
                await navigator.clipboard.writeText(hexTexto.textContent);
                copiar.textContent = "Código copiado! ✓";
            } catch {
                copiar.textContent = "Não foi possível copiar";
            }

            setTimeout(() => {
                copiar.textContent = "Copiar código HEX";
            }, 2000);
        });

        atualizarCor("#3498db");
    </script>

</body>
</html>
