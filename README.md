```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Taekwondo - Arte Marcial Coreana</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-: Arial, sans-serif;
        }

        body {
            background: #f4f4f4;
            color: #222;
        }

        header {
            background: #111;
            color: white;
            padding: 30px;
            text-align: center;
        }

        header h1 {
            font-size: 40px;
        }

        nav {
            background: #d90429;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        section {
            padding: 40px;
            max-width: 1000px;
            margin: auto;
        }

        h2 {
            color: #d90429;
            margin-bottom: 20px;
        }

        .imagem {
            width: 100%;
            max-height: 400px;
            object-fit: cover;
            border-radius: 10px;
            margin: 20px 0;
        }

        .cards {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            flex: 1;
            min-width: 250px;
            box-shadow: 0 0 10px #ccc;
        }

        footer {
            background: #111;
            color: white;
            text-align: center;
            padding: 20px;
        }

        ul {
            margin-left: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>🥋 Taekwondo</h1>
    <p>A arte marcial coreana dos chutes e da disciplina</p>
</header>

<nav>
    <a href="#historia">História</a>
    <a href="#modalidades">Modalidades</a>
    <a href="#beneficios">Benefícios</a>
</nav>


<section id="historia">

<h2>História do Taekwondo</h2>

<img class="imagem" 
src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Taekwondo_training.jpg/800px-Taekwondo_training.jpg">

<p>
O Taekwondo é uma arte marcial criada na Coreia, conhecida principalmente
pelos seus chutes rápidos, movimentos de defesa e disciplina.
A palavra Taekwondo significa:
</p>

<ul>
    <li><b>Tae:</b> pés e chutes</li>
    <li><b>Kwon:</b> mãos e golpes</li>
    <li><b>Do:</b> caminho ou disciplina</li>
</ul>

<p>
Além de uma luta, o Taekwondo ensina respeito, concentração,
autocontrole e perseverança.
</p>

</section>


<section id="modalidades">

<h2>Modalidades do Taekwondo</h2>

<div class="cards">

<div class="card">
<h3>🥇 Kyorugi (Combate)</h3>
<p>
É a modalidade de luta entre dois atletas.
O objetivo é marcar pontos usando técnicas de chutes e golpes permitidos.
</p>
</div>


<div class="card">
<h3>🥋 Poomsae</h3>
<p>
São sequências de movimentos que simulam ataques e defesas contra
adversários imaginários, avaliando técnica e precisão.
</p>
</div>


<div class="card">
<h3>💪 Quebramento</h3>
<p>
Modalidade onde o praticante demonstra força e técnica quebrando
objetos como tábuas.
</p>
</div>

</div>

</section>


<section id="beneficios">

<h2>Benefícios do Taekwondo</h2>

<img class="imagem"
src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Taekwondo_kick.jpg/800px-Taekwondo_kick.jpg">

<ul>
    <li>Melhora do condicionamento físico</li>
    <li>Aumento da flexibilidade</li>
    <li>Desenvolvimento da disciplina</li>
    <li>Maior confiança e concentração</li>
    <li>Aprendizado de defesa pessoal</li>
</ul>

</section>


<section>

<h2>Conclusão</h2>

<p>
O Taekwondo é muito mais do que uma luta: é uma filosofia de vida baseada
em respeito, disciplina e evolução pessoal. Milhões de pessoas praticam
essa arte marcial em todo o mundo.
</p>

</section>


<footer>
<p>Site criado para apresentação sobre Taekwondo - 2026</p>
</footer>

</body>
</html>
```