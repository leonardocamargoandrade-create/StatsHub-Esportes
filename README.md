<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SportZone</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
scroll-behavior:smooth;
}

body{
background:#0f172a;
color:white;
}

header{
background:#111827;
padding:20px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

.hero{
display:flex;
justify-content:center;
align-items:center;
padding:80px 8%;
flex-wrap:wrap;
gap:40px;
}

.hero img{
width:450px;
border-radius:20px;
}

.hero-text{
max-width:500px;
}

.hero h1{
font-size:55px;
margin-bottom:20px;
}

.hero p{
margin-bottom:25px;
line-height:1.6;
}

button{
padding:15px 30px;
border:none;
border-radius:40px;
background:#22c55e;
font-size:17px;
cursor:pointer;
font-weight:bold;
}

section{
padding:70px 8%;
}

h2{
text-align:center;
margin-bottom:40px;
font-size:40px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:#1e293b;
padding:25px;
border-radius:15px;
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
background:#22c55e;
}

.galeria{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.galeria img{
width:100%;
height:220px;
object-fit:cover;
border-radius:15px;
}

.numeros{
display:flex;
justify-content:center;
gap:60px;
flex-wrap:wrap;
text-align:center;
}

.numero{
font-size:50px;
font-weight:bold;
color:#22c55e;
}

footer{
background:#111827;
text-align:center;
padding:25px;
margin-top:50px;
}

form{
max-width:500px;
margin:auto;
display:flex;
flex-direction:column;
gap:15px;
}

input,textarea{
padding:15px;
border:none;
border-radius:10px;
}

@media(max-width:800px){

.hero h1{
font-size:40px;
}

.hero img{
width:100%;
}

}
</style>

</head>

<body>

<header>

<h2>SportZone</h2>

<nav>

<a href="#">Início</a>
<a href="#esportes">Esportes</a>
<a href="#galeria">Galeria</a>
<a href="#contato">Contato</a>

</nav>

</header>

<section class="hero">

<div class="hero-text">

<h1>Viva o esporte.</h1>

<p>
Acompanhe modalidades esportivas, descubra dicas de treino
e inspire-se para manter uma vida saudável.
</p>

<button>Começar</button>

</div>

<img src="https://images.unsplash.com/photo-1517649763962-0c623066013b?w=900">

</section>

<section id="esportes">

<h2>Modalidades</h2>

<div class="cards">

<div class="card">
<h3>⚽ Futebol</h3>
<p>O esporte mais popular do mundo.</p>
</div>

<div class="card">
<h3>🏀 Basquete</h3>
<p>Velocidade, estratégia e emoção.</p>
</div>

<div class="card">
<h3>🏐 Vôlei</h3>
<p>Precisão e trabalho em equipe.</p>
</div>

<div class="card">
<h3>🏃 Atletismo</h3>
<p>Superação e desempenho físico.</p>
</div>

<div class="card">
<h3>🚴 Ciclismo</h3>
<p>Resistência e aventura.</p>
</div>

<div class="card">
<h3>🏊 Natação</h3>
<p>Saúde, técnica e condicionamento.</p>
</div>

</div>

</section>

<section id="galeria">

<h2>Galeria</h2>

<div class="galeria">

<img src="https://images.unsplash.com/photo-1517466787929-bc90951d0974?w=700">

<img src="https://images.unsplash.com/photo-1546519638-68e109498ffc?w=700">

<img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=700">

<img src="https://images.unsplash.com/photo-1518611012118-696072aa579a?w=700">

</div>

</section>

<section>

<h2>Nossa Comunidade</h2>

<div class="numeros">

<div>

<div class="numero" id="a">0</div>

<p>Atletas</p>

</div>

<div>

<div class="numero" id="b">0</div>

<p>Eventos</p>

</div>

<div>

<div class="numero" id="c">0</div>

<p>Treinos</p>

</div>

</div>

</section>

<section id="contato">

<h2>Contato</h2>

<form>

<input placeholder="Nome">

<input type="email" placeholder="Email">

<textarea rows="5" placeholder="Mensagem"></textarea>

<button>Enviar</button>

</form>

</section>

<footer>

<p>© 2026 SportZone | Projeto HTML + CSS + JavaScript</p>

</footer>

<script>

function contador(id,max){

let n=0;

let tempo=setInterval(()=>{

n++;

document.getElementById(id).innerHTML=n;

if(n>=max){

clearInterval(tempo);

}

},8);

}

contador("a",800);

contador("b",150);

contador("c",3000);

</script>

</body>
</html>
