# Ak-sungurlar-gazetesi-
Ak sungurlar gazetesi 
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Ak Sungurlar Gazetesi</title>
<style>
body{margin:0;font-family:Arial;background:#0b0b0b;color:#fff}
header{background:#000;padding:15px;text-align:center;border-bottom:2px solid #D4AF37}
header h1{margin:0;color:#D4AF37}
nav{display:flex;justify-content:center;gap:15px;padding:10px;background:#111;flex-wrap:wrap}
nav a{color:#fff;text-decoration:none}
.container{padding:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:15px}
.card{background:#111;padding:15px;border-radius:10px;cursor:pointer;border:1px solid #222}
.card img{width:100%;border-radius:8px;margin-bottom:10px}
.card h3{color:#D4AF37}
.hidden{display:none}
.admin{background:#111;padding:15px;margin-top:20px;border-radius:10px}
input,textarea,select{width:100%;margin:5px 0;padding:10px;border:none;border-radius:5px;background:#222;color:#fff}
button{background:#D4AF37;border:none;padding:10px;border-radius:5px;cursor:pointer}
.topbar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:10px}
.tag{background:#D4AF37;color:#000;padding:3px 8px;border-radius:5px;font-size:12px}
.comment{background:#1a1a1a;padding:8px;margin-top:5px;border-radius:5px}
</style>
</head>
<body>

<header>
<h1>AK SUNGURLAR GAZETESİ</h1>
<p>Gücün ve Gerçeğin Sesi</p>
</header>

<nav>
<a href="#" onclick="showHome()">Ana Sayfa</a>
<a href="#" onclick="login()">Admin</a>
</nav>

<div class="container" id="home">
<div class="topbar">
<input id="search" placeholder="Haber ara..." oninput="render()" />
<select id="categoryFilter" onchange="render()">
<option value="">Tüm Kategoriler</option>
<option>Gündem</option>
<option>Analiz</option>
<option>Savunma</option>
<option>Ekonomi</option>
</select>
</div>
<h2>Son Haberler</h2>
<div class="grid" id="newsList"></div>
</div>

<div class="container hidden" id="detail">
<button onclick="showHome()">← Geri</button>
<h2 id="detailTitle"></h2>
<p id="detailMeta"></p>
<img id="detailImage" style="width:100%;border-radius:10px" />
<p id="detailContent"></p>

<h3>Yorumlar</h3>
<div id="comments"></div>
<input id="commentInput" placeholder="Yorum yaz" />
<button onclick="addComment()">Gönder</button>

<button onclick="deleteNews()">Sil</button>
</div>

<div class="container hidden" id="admin">
<h2>Admin Panel</h2>
<div class="admin">
<input id="title" placeholder="Başlık" />
<textarea id="content" placeholder="İçerik"></textarea>
<select id="category">
<option>Gündem</option>
<option>Analiz</option>
<option>Savunma</option>
<option>Ekonomi</option>
</select>
<input id="image" placeholder="Görsel URL" />
<button onclick="addNews()">Ekle</button>
</div>
</div>

<script>
let currentIndex=null;
let news=JSON.parse(localStorage.getItem('news'))||[];

function render(){
const list=document.getElementById('newsList');
const search=document.getElementById('search').value.toLowerCase();
const filter=document.getElementById('categoryFilter').value;
list.innerHTML='';

news.filter(n=>{
return (!filter||n.category===filter)&&n.title.toLowerCase().includes(search);
}).forEach((n,i)=>{
list.innerHTML+=`<div class="card" onclick="openDetail(${i})">
${n.image?`<img src="${n.image}"/>`:''}
<h3>${n.title}</h3>
<span class="tag">${n.category}</span>
<p>${n.date}</p>
</div>`;
});

localStorage.setItem('news',JSON.stringify(news));
}

function openDetail(i){
currentIndex=i;
document.getElementById('home').classList.add('hidden');
document.getElementById('detail').classList.remove('hidden');
let n=news[i];
document.getElementById('detailTitle').innerText=n.title;
document.getElementById('detailContent').innerText=n.content;
document.getElementById('detailMeta').innerText=n.category+' | '+n.date;
document.getElementById('detailImage').src=n.image||'';
renderComments();
}

function deleteNews(){
if(currentIndex!==null){
news.splice(currentIndex,1);
showHome();
render();
}
}

function showHome(){
document.getElementById('home').classList.remove('hidden');
document.getElementById('detail').classList.add('hidden');
document.getElementById('admin').classList.add('hidden');
}

function login(){
let pass=prompt('Admin şifre');
if(pass==='1234'){
document.getElementById('admin').classList.remove('hidden');
document.getElementById('home').classList.add('hidden');
}else{alert('Hatalı');}
}

function addNews(){
const title=document.getElementById('title').value;
const content=document.getElementById('content').value;
const category=document.getElementById('category').value;
const image=document.getElementById('image').value;
if(title&&content){
news.unshift({title,content,category,image,date:new Date().toLocaleString(),comments:[]});
render();
alert('Eklendi');
}
}

function addComment(){
let text=document.getElementById('commentInput').value;
if(text&&currentIndex!==null){
news[currentIndex].comments=news[currentIndex].comments||[];
news[currentIndex].comments.push(text);
document.getElementById('commentInput').value='';
renderComments();
}
}

function renderComments(){
let div=document.getElementById('comments');
div.innerHTML='';
(news[currentIndex].comments||[]).forEach(c=>{
div.innerHTML+=`<div class="comment">${c}</div>`;
});
}

render();
</script>

</body>
</html>
