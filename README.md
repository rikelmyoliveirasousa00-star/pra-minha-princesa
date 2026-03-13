<!DOCTYPE html>
<html lang="pt-BR">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Nosso Amor</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:linear-gradient(135deg,#ff4d6d,#ff8fab);
color:white;
text-align:center;
overflow-x:hidden;
}

/* header */

header{
padding:40px;
font-size:40px;
font-weight:bold;
}

/* contador */

.contador{
font-size:22px;
margin-bottom:40px;
}

/* galeria */

.galeria{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:40px;
}

.galeria img{
width:100%;
height:300px;
object-fit:cover;
border-radius:15px;
transition:0.4s;
}

.galeria img:hover{
transform:scale(1.05);
}

/* historia */

.historia{
max-width:800px;
margin:auto;
padding:20px;
font-size:20px;
line-height:1.6;
}

/* musica */

.musica{
margin:40px;
}

/* carta */

.carta{
background:white;
color:#333;
max-width:500px;
margin:auto;
padding:30px;
border-radius:15px;
margin-top:40px;
}

/* corações */

.heart{
position:fixed;
top:-10px;
font-size:25px;
animation:cair linear infinite;
}

@keyframes cair{

0%{
transform:translateY(-10px);
opacity:1;
}

100%{
transform:translateY(100vh);
opacity:0;
}

}

</style>

</head>

<body>

<header>

Rikelmy ❤️ Beatriz

</header>

<div class="contador" id="contador">

Carregando tempo juntos...

</div>

<section class="historia">

<h2>Nossa História</h2>

<p>

Toda grande história de amor começa de um jeito simples.
A nossa começou no momento em que nossos caminhos se cruzaram pela primeira vez no dia de sabado quando vc foi me ajudar nunca vou esquecer. Talvez naquele dia nós não imaginássemos o quanto nossas vidas iriam mudar, mas algo especial já estava começando ali.

Com o tempo, cada conversa, cada risada e cada momento juntos foram aproximando ainda mais nossos corações. Aos poucos, fomos descobrindo que não era apenas amizade ou coincidência… era algo muito maior. Era carinho, cumplicidade e um sentimento que crescia a cada dia.

Você chegou na minha vida e trouxe algo que eu nem sabia que precisava: alegria, paz e um amor verdadeiro. Seu sorriso se tornou uma das minhas coisas favoritas no mundo, e estar ao seu lado faz qualquer dia se tornar especial.

Nosso amor é feito de momentos simples, mas que significam tudo para nós. Conversas, risadas, lembranças e sonhos que estamos construindo juntos, passo a passo.

E se tem uma coisa que eu sei com certeza, é que conhecer você foi uma das melhores coisas que já aconteceu na minha vida. Porque ao seu lado eu aprendi que amar não é apenas sentir, é cuidar, respeitar e escolher a mesma pessoa todos os dias.

E eu escolho você. Hoje, amanhã e todos os dias que ainda virão. ❤️

</p>

</section>

<section class="galeria">

<img src="c:\Users\rikel\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\7F9E1419F274EBB382D82D38B7CFBB39F5B38CB7\transfers\2026-11\WhatsApp Image 2026-03-12 at 20.19.45.jpeg">
<img src="c:\Users\rikel\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\7F9E1419F274EBB382D82D38B7CFBB39F5B38CB7\transfers\2026-11\WhatsApp Image 2026-03-12 at 20.19.46.jpeg">
<img src="c:\Users\rikel\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\7F9E1419F274EBB382D82D38B7CFBB39F5B38CB7\transfers\2026-10\WhatsApp Image 2026-03-05 at 14.53.09.jpeg">
<img src="c:\Users\rikel\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\7F9E1419F274EBB382D82D38B7CFBB39F5B38CB7\transfers\2026-11\WhatsApp Image 2026-03-12 at 20.19.45 (1).jpeg">

</section>

<section class="musica">

<h2>Eu dedico essa pra vccê meu amor😘</h2>

<audio controls autoplay loop>

<source src="c:\Users\rikel\AppData\Local\Packages\5319275A.WhatsAppDesktop_cv1g1gvanyjgm\LocalState\sessions\7F9E1419F274EBB382D82D38B7CFBB39F5B38CB7\transfers\2026-11\WhatsApp Audio 2026-03-12 at 20.42.12.mpeg" type="audio/mpeg">

</audio>

</section>

<section class="carta">

<h2>💌 para você meu amor🥰😘</h2>

<p>
Talvez você nunca entenda o tamanho do sentimento que mora aqui dentro de mim. Você chegou de forma simples, como quem não queria nada, e acabou se tornando alguém impossível de esquecer.
Com você eu aprendi que o amor não precisa ser exagerado para ser verdadeiro. Às vezes ele vive nas pequenas conversas, nos olhares silenciosos e nas vezes em que apenas estar perto já basta.
Você se tornou parte dos meus pensamentos, das minhas lembranças e de tudo aquilo que eu desejo guardar no coração. Não sei o que o futuro reserva, mas sei que, em algum lugar da minha história, sempre vai existir um capítulo com o seu nome.
Porque, de todas as pessoas que passaram pela minha vida, você foi e sempre vai ser o grande amor dela, e quero que saiba que você sempre pode contar comigo pra tudo te amo minha princesinha linda, agradeço a Deus todos os dias por ter colocado vc na minha vida🥹💋🫶🏻.
</p>

</section>

<script>

/* contador */

const dataInicio = new Date("2025-09-14")

function atualizarContador(){

const agora = new Date()

let diff = agora - dataInicio

let dias = Math.floor(diff / (1000*60*60*24))

let horas = Math.floor(diff / (1000*60*60)) % 24

let minutos = Math.floor(diff / (1000*60)) % 60

let segundos = Math.floor(diff / 1000) % 60

document.getElementById("contador").innerHTML =
`Estamos juntos há ❤️ ${dias} dias ${horas}h ${minutos}m ${segundos}s`

}

setInterval(atualizarContador,1000)

atualizarContador()

/* corações */

function criarCoracao(){

const coracao = document.createElement("div")

coracao.classList.add("heart")

coracao.innerHTML = ["❤️","💖","🥹","🥰💘"][Math.floor(Math.random()*4)]

coracao.style.left = Math.random()*100+"vw"

coracao.style.animationDuration = (3+Math.random()*5)+"s"

document.body.appendChild(coracao)

setTimeout(()=>{
coracao.remove()
},8000)

}

setInterval(criarCoracao,300)

</script>

</body>
</html>
