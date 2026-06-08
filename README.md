<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GTA V Guide</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Tahoma,sans-serif;
}

body{
background:#0f0f0f;
color:white;
}

header{
height:70vh;
background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.7)),
url("https://images.unsplash.com/photo-1542751371-adc38448a05e?w=1600");
background-size:cover;
background-position:center;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

header h1{
font-size:55px;
color:#00ff66;
text-shadow:0 0 15px #00ff66;
}

header p{
margin-top:15px;
font-size:20px;
max-width:700px;
}

.btn{
margin-top:20px;
background:#00ff66;
color:black;
padding:12px 25px;
border-radius:30px;
font-weight:bold;
text-decoration:none;
}

section{
padding:40px 20px;
}

.title{
text-align:center;
font-size:35px;
margin-bottom:25px;
color:#00ff66;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:#1b1b1b;
border-radius:15px;
overflow:hidden;
transition:.3s;
box-shadow:0 0 10px rgba(0,255,102,.15);
}

.card:hover{
transform:translateY(-8px);
}

.card img{
width:100%;
height:180px;
object-fit:cover;
}

.card h3{
padding:15px;
}

.card p{
padding:0 15px 15px;
color:#ccc;
}

footer{
text-align:center;
padding:30px;
background:#181818;
margin-top:30px;
}

.search{
width:90%;
max-width:500px;
display:block;
margin:0 auto 25px;
padding:12px;
border:none;
border-radius:25px;
font-size:16px;
}
</style>
</head>

<body>

<header>
<h1>🎮 GTA V GUIDE</h1>
<p>أفضل السيارات النادرة، الأسرار، طرق جمع المال وأماكن المقتنيات في GTA V</p>
<a href="#guide" class="btn">ابدأ الاستكشاف</a>
</header>

<section id="guide">

<h2 class="title">ابحث في الدليل</h2>

<input
type="text"
class="search"
id="search"
placeholder="ابحث عن سيارة أو سر..."
>

<div class="cards" id="cards">

<div class="card">
<img src="https://picsum.photos/600/400?1">
<h3>🚗 السيارات النادرة</h3>
<p>أماكن العثور على Adder و Zentorno وغيرها.</p>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?2">
<h3>💰 جمع المال</h3>
<p>أفضل طرق الربح في طور القصة.</p>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?3">
<h3>🛸 أجزاء المركبة الفضائية</h3>
<p>دليل جمع القطع الخمسين.</p>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?4">
<h3>👻 أسرار GTA V</h3>
<p>الشبح، اليتي، والأماكن الغامضة.</p>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?5">
<h3>🎭 الشخصيات</h3>
<p>مايكل، فرانكلين، وتريفور.</p>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?6">
<h3>🗺️ الخريطة</h3>
<p>أهم المواقع والكنوز المخفية.</p>
</div>

</div>

</section>

<footer>
<p>GTA V GUIDE © 2026</p>
</footer>

<script>
const search = document.getElementById("search");

search.addEventListener("keyup", function(){

const value = this.value.toLowerCase();

document.querySelectorAll(".card").forEach(card => {

const text = card.innerText.toLowerCase();

card.style.display =
text.includes(value)
? "block"
: "none";

});

});
</script>

</body>
</html>
