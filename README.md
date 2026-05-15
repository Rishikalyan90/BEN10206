
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BEN 10 SOLO SEARCH AI</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@400;600;700&display=swap" rel="stylesheet">

<style>
:root{
    --green:#72ff00;
    --dark:#020402;
    --card:#081108;
    --text:#ffffff;
    --glow:#a2ff4d;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:radial-gradient(circle at top,#0a1706,#020402 70%);
    color:white;
    font-family:'Rajdhani',sans-serif;
    overflow-x:hidden;
    min-height:100vh;
}

canvas{
    position:fixed;
    inset:0;
    z-index:-1;
}

header{
    text-align:center;
    padding:70px 20px 30px;
}

.logo{
    font-size:70px;
    font-family:'Orbitron',sans-serif;
    color:var(--green);
    letter-spacing:5px;
    text-shadow:
    0 0 10px var(--green),
    0 0 30px var(--green),
    0 0 60px var(--green);
    animation:pulse 2s infinite alternate;
}

@keyframes pulse{
    from{
        transform:scale(1);
        filter:brightness(1);
    }
    to{
        transform:scale(1.04);
        filter:brightness(1.5);
    }
}

.sub{
    margin-top:15px;
    font-size:18px;
    letter-spacing:4px;
    opacity:.9;
}

.rishi{
    margin-top:18px;
    display:inline-block;
    padding:10px 24px;
    border:2px solid var(--green);
    border-radius:40px;
    color:var(--green);
    font-weight:700;
    font-size:18px;
    box-shadow:0 0 20px rgba(114,255,0,.5);
    animation:flash 1.5s infinite alternate;
}

@keyframes flash{
    from{
        box-shadow:0 0 10px rgba(114,255,0,.4);
    }
    to{
        box-shadow:0 0 35px rgba(114,255,0,1);
    }
}

.searchWrap{
    display:flex;
    justify-content:center;
    margin-top:40px;
    padding:0 15px;
}

.searchBox{
    width:100%;
    max-width:900px;
    display:flex;
    gap:15px;
    flex-wrap:wrap;
}

.searchBox input{
    flex:1;
    min-width:250px;
    padding:20px;
    border-radius:18px;
    border:2px solid rgba(114,255,0,.25);
    background:rgba(0,0,0,.4);
    backdrop-filter:blur(12px);
    color:white;
    font-size:18px;
    outline:none;
    transition:.4s;
}

.searchBox input:focus{
    border-color:var(--green);
    box-shadow:
    0 0 20px rgba(114,255,0,.5),
    0 0 50px rgba(114,255,0,.3);
    transform:scale(1.02);
}

.searchBox button{
    padding:18px 32px;
    border:none;
    border-radius:18px;
    background:linear-gradient(45deg,#5eff00,#9eff00);
    color:black;
    font-size:17px;
    font-weight:900;
    cursor:pointer;
    transition:.4s;
    position:relative;
    overflow:hidden;
}

.searchBox button::before{
    content:'';
    position:absolute;
    top:0;
    left:-100%;
    width:100%;
    height:100%;
    background:rgba(255,255,255,.4);
    transition:.5s;
}

.searchBox button:hover::before{
    left:100%;
}

.searchBox button:hover{
    transform:translateY(-5px) scale(1.05);
    box-shadow:
    0 0 25px var(--green),
    0 0 60px rgba(114,255,0,.5);
}

.loader{
    width:70px;
    height:70px;
    border-radius:50%;
    border:6px solid rgba(255,255,255,.1);
    border-top:6px solid var(--green);
    animation:spin 1s linear infinite;
    margin:40px auto;
    box-shadow:0 0 30px var(--green);
}

@keyframes spin{
    100%{ transform:rotate(360deg); }
}

#aiBox{
    width:92%;
    max-width:1100px;
    margin:30px auto;
    padding:30px;
    border-radius:22px;
    background:rgba(0,0,0,.35);
    border:1px solid rgba(114,255,0,.3);
    backdrop-filter:blur(15px);
    display:none;
    box-shadow:0 0 30px rgba(114,255,0,.15);
}

#aiBox h2{
    color:var(--green);
    margin-bottom:12px;
    font-size:28px;
}

.grid{
    width:92%;
    max-width:1450px;
    margin:40px auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.card{
    position:relative;
    overflow:hidden;
    background:rgba(255,255,255,.04);
    border:1px solid rgba(114,255,0,.15);
    padding:28px;
    border-radius:22px;
    cursor:pointer;
    transition:.45s;
    backdrop-filter:blur(14px);
}

.card::before{
    content:'';
    position:absolute;
    inset:0;
    background:linear-gradient(120deg,transparent,rgba(114,255,0,.12),transparent);
    transform:translateX(-100%);
}

.card:hover::before{
    transform:translateX(100%);
    transition:1s;
}

.card:hover{
    transform:translateY(-12px) scale(1.03);
    border-color:var(--green);
    box-shadow:
    0 0 20px rgba(114,255,0,.4),
    0 0 60px rgba(114,255,0,.2);
}

.card h3{
    color:var(--green);
    margin-bottom:15px;
    font-size:24px;
}

#images{
    width:92%;
    max-width:1450px;
    margin:50px auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:20px;
}

#images img{
    width:100%;
    height:230px;
    object-fit:cover;
    border-radius:22px;
    transition:.45s;
    border:2px solid transparent;
}

#images img:hover{
    transform:scale(1.05) rotate(1deg);
    border-color:var(--green);
    box-shadow:0 0 35px rgba(114,255,0,.5);
}

.modal{
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.96);
    display:none;
    z-index:999;
    overflow-y:auto;
    padding:100px 20px 40px;
}

.modalContent{
    max-width:1100px;
    margin:auto;
    background:#071007;
    border-radius:24px;
    padding:35px;
    border:1px solid rgba(114,255,0,.3);
    box-shadow:0 0 50px rgba(114,255,0,.2);
}

.closeBtn{
    position:fixed;
    top:20px;
    right:30px;
    font-size:42px;
    cursor:pointer;
    color:var(--green);
}

footer{
    text-align:center;
    padding:40px 20px;
    font-size:18px;
}

footer span{
    color:var(--green);
    font-weight:900;
    text-shadow:0 0 20px var(--green);
}

@media(max-width:700px){
    .logo{
        font-size:42px;
    }

    .searchBox{
        flex-direction:column;
    }
}
</style>
</head>
<body>

<canvas id="galaxy"></canvas>

<header>
    <h1 class="logo">BEN 10 SEARCH AI</h1>
    <p class="sub">ULTIMATE OMNITRIX UNIVERSAL SEARCH ENGINE</p>

    <div class="rishi">⚡ DEVELOPED BY RISHI KALYAN ⚡</div>

    <div class="searchWrap">
        <div class="searchBox">
            <input type="text" id="searchInput" placeholder="Search the universe like Ben 10...">
            <button onclick="searchWikipedia()">OMNISEARCH</button>
        </div>
    </div>
</header>

<div id="aiBox">
    <h2>ALIEN AI SUMMARY</h2>
    <p id="aiText"></p>
</div>

<div id="results" class="grid"></div>
<div id="images"></div>

<div class="modal" id="modal">
    <div class="closeBtn" onclick="closeModal()">✕</div>

    <div class="modalContent">
        <h2 id="articleTitle"></h2>
        <p id="articleContent"></p>
    </div>
</div>

<footer>
    POWERED WITH OMNITRIX ENERGY BY <span>RISHI KALYAN</span>
</footer>

<script>
/* PARTICLE BACKGROUND */
const canvas = document.getElementById('galaxy');
const ctx = canvas.getContext('2d');

let particles = [];

function resizeCanvas(){
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
}

resizeCanvas();
window.addEventListener('resize', resizeCanvas);

for(let i=0;i<220;i++){
    particles.push({
        x:Math.random()*canvas.width,
        y:Math.random()*canvas.height,
        radius:Math.random()*2.5,
        speed:Math.random()*0.8+0.2
    });
}

function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);

    particles.forEach(p=>{
        ctx.beginPath();
        ctx.arc(p.x,p.y,p.radius,0,Math.PI*2);
        ctx.fillStyle='#72ff00';
        ctx.shadowBlur=15;
        ctx.shadowColor='#72ff00';
        ctx.fill();

        p.y += p.speed;

        if(p.y > canvas.height){
            p.y = 0;
            p.x = Math.random()*canvas.width;
        }
    });

    requestAnimationFrame(animate);
}

animate();

const input = document.getElementById('searchInput');
const results = document.getElementById('results');
const images = document.getElementById('images');
const aiBox = document.getElementById('aiBox');

input.addEventListener('keydown', e=>{
    if(e.key==='Enter') searchWikipedia();
});

async function searchWikipedia(){
    const query = input.value.trim();

    if(!query){
        alert('Enter something to activate Omnitrix Search!');
        return;
    }

    document.body.style.filter='brightness(1.2)';

    results.innerHTML = `<div class="loader"></div>`;
    images.innerHTML = '';
    aiBox.style.display = 'none';

    try{
        const url = `https://en.wikipedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(query)}&format=json&origin=*`;

        const response = await fetch(url);
        const data = await response.json();

        renderResults(data.query.search);
        loadImages(query);

        setTimeout(()=>{
            document.body.style.filter='brightness(1)';
        },500);

    }catch(err){
        results.innerHTML = `<div style="text-align:center;color:red;">Omnitrix Search Failed</div>`;
    }
}

function renderResults(arr){
    results.innerHTML='';

    if(arr.length===0){
        results.innerHTML = `<div style="text-align:center;color:#72ff00;">No Alien Results Found</div>`;
        return;
    }

    arr.forEach(item=>{
        const card = document.createElement('div');
        card.className='card';

        const clean = item.snippet.replace(/<[^>]*>?/gm,'');

        card.innerHTML = `
            <h3>${item.title}</h3>
            <p>${clean}...</p>
        `;

        card.onclick = ()=> openArticle(item.pageid,item.title);

        results.appendChild(card);
    });
}

async function loadImages(query){
    images.innerHTML = `<div class="loader" style="grid-column:1/-1"></div>`;

    try{
        const url = `https://en.wikipedia.org/w/api.php?action=query&prop=pageimages&format=json&piprop=thumbnail&pithumbsize=600&generator=search&gsrsearch=${encodeURIComponent(query)}&origin=*`;

        const response = await fetch(url);
        const data = await response.json();

        images.innerHTML='';

        if(data.query && data.query.pages){
            const pages = Object.values(data.query.pages);

            pages.forEach(page=>{
                if(page.thumbnail){
                    const img = document.createElement('img');
                    img.src = page.thumbnail.source;
                    img.alt = page.title;
                    images.appendChild(img);
                }
            });
        }

    }catch(e){
        images.innerHTML='';
    }
}

async function openArticle(pageId,title){
    const modal = document.getElementById('modal');

    modal.style.display='block';
    document.body.style.overflow='hidden';

    document.getElementById('articleTitle').innerText = title;
    document.getElementById('articleContent').innerText = 'Loading Alien Data...';

    try{
        const url = `https://en.wikipedia.org/w/api.php?action=query&prop=extracts&pageids=${pageId}&explaintext=1&format=json&origin=*`;

        const response = await fetch(url);
        const data = await response.json();

        const text = data.query.pages[pageId].extract;

        document.getElementById('articleContent').innerText = text.substring(0,5000);

        aiBox.style.display='block';

        document.getElementById('aiText').innerText = text.substring(0,400)+'...';

    }catch(e){
        document.getElementById('articleContent').innerText = 'Failed to load article.';
    }
}

function closeModal(){
    document.getElementById('modal').style.display='none';
    document.body.style.overflow='auto';
}

window.onclick = (e)=>{
    if(e.target.id==='modal') closeModal();
};
</script>

</body>
</html>
```
