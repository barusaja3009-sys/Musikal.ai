<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MelodyAI</title>

<style>
body{
font-family:Arial,sans-serif;
background:#0f172a;
color:white;
margin:0;
}

header{
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-size:24px;
font-weight:bold;
}

.hero{
text-align:center;
padding:80px 20px;
}

.hero h1{
font-size:48px;
}

input,select{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:8px;
}

button{
background:#7c3aed;
color:white;
padding:12px 24px;
border:none;
border-radius:8px;
cursor:pointer;
}

.generator{
max-width:600px;
margin:auto;
padding:20px;
}

.card{
background:#1e293b;
padding:20px;
border-radius:12px;
margin-top:20px;
}
</style>
</head>

<body>

<header>
<div class="logo">🎵 MelodyAI</div>
<button>Login</button>
</header>

<section class="hero">
<h1>Buat Lagu dengan AI</h1>
<p>Masukkan ide dan AI akan membuat lagu untuk Anda.</p>
</section>

<section class="generator">
<div class="card">

<input
id="prompt"
placeholder="Contoh: Lagu pop romantis tentang hujan"
/>

<select id="genre">
<option>Pop</option>
<option>Rock</option>
<option>Jazz</option>
<option>EDM</option>
</select>

<button onclick="generateMusic()">
Generate Music
</button>

<div id="result"></div>

</div>
</section>

<script>
function generateMusic(){

const prompt =
document.getElementById("prompt").value;

const genre =
document.getElementById("genre").value;

document.getElementById("result").innerHTML =
`
<br>
<h3>Musik Sedang Diproses...</h3>
<p>Prompt: ${prompt}</p>
<p>Genre: ${genre}</p>
`;

}
</script>

</body>
</html># Musikal.ai
