
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HAPPY 19.19 SAYANG</title>

<style>
body{
  margin:0;
  font-family:'Poppins',sans-serif;
  background:linear-gradient(135deg,#FFB6C1,#FADADD,#ADD8E6,#F0F9FF);
  background-size:500% 500%;
  animation:bgMove 25s ease infinite;
  overflow-x:hidden;
}
@keyframes bgMove{
  0%{background-position:0% 50%}
  50%{background-position:100% 50%}
  100%{background-position:0% 50%}
}

/* ===== DECORATIONS LAYER ===== */
.decor{
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:1;
}

/* sparkles */
.sparkle{
  position:absolute;
  width:6px;height:6px;
  border-radius:50%;
  background:radial-gradient(circle,#fff,#FFB6C1,#ADD8E6);
  box-shadow:0 0 15px white;
  animation:floatUp linear infinite;
}
@keyframes floatUp{
  from{transform:translateY(120vh) scale(.5)}
  to{transform:translateY(-20vh) scale(1.4)}
}

/* falling flowers */
.flower{
  position:absolute;
  font-size:20px;
  animation:fall linear infinite;
}
@keyframes fall{
  from{transform:translateY(-10vh) rotate(0deg)}
  to{transform:translateY(110vh) rotate(360deg)}
}

/* butterflies */
.butterfly{
  position:absolute;
  font-size:24px;
  animation:fly 16s ease-in-out infinite;
}
@keyframes fly{
  0%{transform:translate(-10vw,60vh)}
  50%{transform:translate(110vw,20vh)}
  100%{transform:translate(-10vw,60vh)}
}

/* moon & clouds */
.moon{
  position:fixed;
  top:40px;right:40px;
  font-size:60px;
  animation:moonMove 40s linear infinite;
}
@keyframes moonMove{
  from{transform:translateX(0)}
  to{transform:translateX(-200px)}
}
.cloud{
  position:fixed;
  font-size:40px;
  top:120px;
  animation:cloudMove 60s linear infinite;
}
@keyframes cloudMove{
  from{left:-20%}
  to{left:120%}
}

/* fairy lights */
.lights{
  position:fixed;
  top:0;left:0;right:0;
  display:flex;
  justify-content:space-around;
  z-index:2;
}
.lights span{
  width:10px;height:10px;
  border-radius:50%;
  background:#FFF7C2;
  box-shadow:0 0 15px #FFF7C2;
  animation:blink 2s infinite alternate;
}
@keyframes blink{
  from{opacity:.4}
  to{opacity:1}
}

/* ===== OPENING ===== */
.opening{
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.15);
  display:flex;
  justify-content:center;
  align-items:center;
  z-index:999;
}
.open-card{
  background:white;
  padding:70px 50px;
  border-radius:50px;
  text-align:center;
  animation:glow 3s infinite;
}
@keyframes glow{
  50%{box-shadow:0 0 80px #FFB6C1}
}
.open-card button{
  margin-top:20px;
  padding:14px 35px;
  border:none;
  border-radius:30px;
  background:linear-gradient(135deg,#FFB6C1,#ADD8E6);
  color:white;
  font-size:14px;
}

/* ===== SECTIONS ===== */
.section{
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:90px 20px;
  position:relative;
  z-index:3;
}
.wrapper{
  max-width:1100px;
  display:grid;
  grid-template-columns:1fr 1.4fr 1fr;
  gap:45px;
}

.book{position:relative}
.page{
  position:absolute;
  width:50%;
  top:0;bottom:0;
  background:#FFF;
  transition:1.3s ease;
}
.page.left{left:0}
.page.right{right:0}
.book.open .left{transform:translateX(-100%)}
.book.open .right{transform:translateX(100%)}

.text{
  background:rgba(255,255,255,.96);
  padding:45px;
  border-radius:45px;
  text-align:center;
}

.photo{
  opacity:0;
  transform:translateY(60px);
  transition:1s ease;
}
.photo.show{
  opacity:1;
  transform:none;
}
.frame{
  padding:18px;
  border-radius:36px;
  animation:glow 3s infinite;
}
.frame img{
  width:210px;height:280px;
  border-radius:26px;
  object-fit:cover;
}

.footer{
  text-align:center;
  margin-top:30px;
}
.back{
  margin-top:15px;
  padding:12px 30px;
  border:none;
  border-radius:30px;
  background:linear-gradient(135deg,#FFB6C1,#ADD8E6);
  color:white;
}

@media(max-width:900px){
  .wrapper{grid-template-columns:1fr}
}
</style>
</head>

<body>

<!-- AUDIO -->
<audio id="bgm" loop>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<!-- DECOR -->
<div class="decor" id="decor"></div>
<div class="moon">🌙</div>
<div class="cloud" style="top:140px;">☁️</div>
<div class="cloud" style="top:200px;animation-duration:80s">☁️</div>

<div class="lights">
  <span></span><span></span><span></span><span></span><span></span>
</div>

<!-- OPENING -->
<div class="opening" id="opening">
  <div class="open-card">
    <h2>✨ Klik di sini ✨</h2>
    <p>untuk membuka hadiah kecil ini</p>
    <button onclick="start()">Masuk Cerita 💖</button>
  </div>
</div>

<!-- PAGE 1 -->
<section class="section">
<div class="wrapper">
  <div class="photo"><div class="frame"><img src="foto1.jpg.jpeg"></div></div>
  <div class="book">
    <div class="page left"></div><div class="page right"></div>
    <div class="text">
      <h1>HAPPY 19.19 SAYANG</h1>
      <p>Happy birthday sayangkuuu, selamatt 19 tahun sayangnya akuu. Tanggal 19 dan hari ini umurmu juga 19, cantikk banget angkanya 19.19 semoga dengan angka yang cantik ini juga kamu selalu dikelilingi keberkahan dan keberuntungan💖💖. Semoga di umur yang ke 19 ini kamu selalu diberi kesehatan mental dan fisik, semoga panjang umur, tambah pinter, diijabah doa doa dan segala keinginannya, tambah nurut sama orang tua, segala doa dan harapan terbaik buat kamu, semoga juga kita selalu langgeng sampai ke jenjang yang serius aamiin💐💐💐</p>
    </div>
  </div>
  <div class="photo"><div class="frame"><img src="foto2.jpg.jpeg"></div></div>
</div>
</section>

<!-- PAGE 2 -->
<section class="section">
<div class="wrapper">
  <div class="photo"><div class="frame"><img src="foto3.jpg.jpeg"></div></div>
  <div class="book">
    <div class="page left"></div><div class="page right"></div>
    <div class="text">
      <p>HAIII KAMUUU, semogaa suka yaa sama hadiahh kecil ini dari akuu💝💝. Jangan dilihat dari harga atau dari sederhananyaa, lihat dari isinyaa yaa dan semoga sajaa pacarku ini sukaa. Aku ga bisa ngasih apa apa buat kamuu dan ini yang aku bisaa hehehe mianhae🫰🏻. Semogaa kita bisa sama sama terus sampai ke jenjang paling serius, semoga kita dijauhkan dari masalah masalah yang bikin kita salah paham. Tidak bosan bosannya aku bilang aku selalu bersyukur bisa ketemu sama kamu, nyaman sama kamu, dan seribu sayangku buat kamuu WOPYUUU SAYANGKUU🤍🤍</p>
    </div>
  </div>
  <div class="photo"><div class="frame"><img src="foto4.jpg.jpeg"></div></div>
</div>
</section>

<!-- PAGE 3 -->
<section class="section">
<div class="wrapper">
  <div class="photo"><div class="frame"><img src="foto5.jpg.jpeg"></div></div>
  <div class="book">
    <div class="page left"></div><div class="page right"></div>
    <div class="text">
      <p>Last dari akuu di hadiah kecil inii🫶🏻🫶🏻, semogaa kamu setelah lulus segera diijabah apa yang diinginkan, semoga kalau kamu kuliah dimudahkan mendaftar sesuai dengan keinginan, semoga kalau mau kerja kalau pas ngelamar langsung bisa diterima, dilancarkan jalannya dalam meraih cita cita ya sayangg❤️❤️. Jangan pernah ngerasa sendiri yaa, aku sama keluargamuu selalu ada buat kamuu, temen temenmuu juga selalu ada buat kamuu. Seribu maaf dari aku buat segala kesalahanku yaa dan semoga ga akan ada lagi kesalahpahaman di antara kita. 19 tahun udah mau memasuki fase dewasa dan semoga kamu dijauhkan dari hal hal negatif, ditambah semangat ibadahnya, selalu bijak dalam mengambil keputusan, dan jangan pernah lupa sama aku yaa💕💕. Sekali lagi SELAMATT 19 TAHUNN SAYANGKUU🥳🥳 
WOPYUUUU SAYANGGG🩷🩷💐💐</p>
      <div class="footer">
        <div>Made with Love 💖</div>
        <div>-Adlany Naura Ahreisy (Ecy)</div>
        <button class="back" onclick="scrollTo({top:0,behavior:'smooth'})">
          Kembali ke Awal Cerita ✨
        </button>
      </div>
    </div>
  </div>
  <div class="photo"><div class="frame"><img src="foto6.jpg.jpeg"></div></div>
</div>
</section>

<script>
function start(){
  document.getElementById("opening").style.display="none";
  document.getElementById("bgm").play();
}

// sparkles, flowers, butterflies
const decor=document.getElementById("decor");
for(let i=0;i<120;i++){
  let s=document.createElement("div");
  s.className="sparkle";
  s.style.left=Math.random()*100+"vw";
  s.style.animationDuration=6+Math.random()*6+"s";
  decor.appendChild(s);
}
for(let i=0;i<45;i++){
  let f=document.createElement("div");
  f.className="flower";
  f.innerHTML="🌸";
  f.style.left=Math.random()*100+"vw";
  f.style.animationDuration=8+Math.random()*6+"s";
  decor.appendChild(f);
}
for(let i=0;i<3;i++){
  let b=document.createElement("div");
  b.className="butterfly";
  b.innerHTML="🦋";
  decor.appendChild(b);
}

// scroll animations
document.querySelectorAll(".photo").forEach(p=>{
  new IntersectionObserver(e=>{
    if(e[0].isIntersecting) p.classList.add("show");
  }).observe(p);
});
document.querySelectorAll(".book").forEach(b=>{
  new IntersectionObserver(e=>{
    if(e[0].isIntersecting) b.classList.add("open");
  },{threshold:.6}).observe(b);
});
</script>

</body>
</html>
