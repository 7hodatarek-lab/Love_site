<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mahmoud ❤️ Malak</title>

<style>
body{
  margin:0;
  font-family:Arial;
  text-align:center;
  color:white;
  background: linear-gradient(-45deg,#ff0000,#ff4b6e,#ff7eb3,#ff0000);
  background-size:400% 400%;
  animation: bgMove 10s infinite alternate;
  overflow-x:hidden;
}
@keyframes bgMove{
  0%{background-position:0% 50%;}
  100%{background-position:100% 50%;}
}

#login{
  margin-top:100px;
}
input{
  padding:10px;
  border-radius:10px;
  border:none;
}
button{
  padding:10px 20px;
  border:none;
  border-radius:10px;
  background:#ff4b6e;
  color:white;
  cursor:pointer;
}

#counter{
  display:flex;
  justify-content:center;
  margin:30px 0;
}

.counter-box{
  background:rgba(0,0,0,0.3);
  border:3px solid white;
  border-radius:30px;
  padding:25px;
  width:320px;
  box-shadow:0 0 30px white,0 0 60px #ff4b6e;
}

.counter-row{
  display:flex;
  justify-content:space-between;
  margin:12px 0;
}

.counter-item{
  flex:1;
  margin:5px;
  padding:12px;
  background:linear-gradient(45deg,#ff4b6e,#ff9ccf);
  border-radius:15px;
  font-size:20px;
  font-weight:bold;
}

.center-heart{
  font-size:30px;
  animation:pulse 1s infinite;
}
@keyframes pulse{
  0%{transform:scale(1);}
  50%{transform:scale(1.4);}
  100%{transform:scale(1);}
}

.heart{
  position:fixed;
  bottom:-10px;
  color:white;
  animation:floatUp 6s linear infinite;
}
@keyframes floatUp{
  0%{transform:translateY(0);opacity:1;}
  100%{transform:translateY(-800px);opacity:0;}
}

.gallery img{
  width:280px;
  margin:15px;
  border-radius:25px;
  box-shadow:0 15px 30px rgba(0,0,0,0.4);
  transition: transform 0.3s, box-shadow 0.3s;
}
.gallery img:hover{
  transform: scale(1.1);
  box-shadow:0 20px 40px rgba(0,0,0,0.5);
}

#romantic p{
  margin:8px 0;
  font-size:18px;
  color:#fff5f5;
  text-shadow:1px 1px 5px #ff4b6e;
}
</style>
</head>
<body>

<div id="login">
<h2>ادخل التاريخ ❤️</h2>
<input type="password" id="password" placeholder="25/8">
<button onclick="check()">دخول</button>
<p id="error"></p>
</div>

<div id="site" style="display:none;">
<h1>Mahmoud ❤️ Malak</h1>
<h2>اعترفنا بحبنا من 5/7/2025</h2>

<div id="counter"></div>

<div class="gallery">
  <img src="https://i.postimg.cc/G3QHg63z/photo1.jpg" alt="صورة ملك وكوكو">
</div>

<div id="romantic">
<p>دي حاجه بسيطه عشانك ينور عيني عشان نفتكر بعض ونفضل مع بعض وربنا يخلينا لبعض يا كوكو ❤️</p>
<p>انتي احلي حاجه في حياتي وربنا يخليكي ليا وميحرمنيش منك ابدا يا ام العيال 😘🫣</p>
</div>
</div>

<audio id="bgMusic" loop>
  <source src="https://cdn.pixabay.com/download/audio/2023/01/12/audio_95933f57c1.mp3" type="audio/mpeg">
</audio>

<script>
let startDate=new Date("2025-08-25T00:00:00");

setInterval(()=>{
let now=new Date();
let diff=now-startDate;

let days=Math.floor(diff/(1000*60*60*24));
let hours=Math.floor((diff/(1000*60*60))%24);
let minutes=Math.floor((diff/(1000*60))%60);
let seconds=Math.floor((diff/1000)%60);

document.getElementById("counter").innerHTML=`
<div class="counter-box">
<div class="counter-row">
<div class="counter-item">${minutes} دقيقة</div>
<div class="counter-item">${seconds} ثانية</div>
</div>
<div class="center-heart">❤️</div>
<div class="counter-row">
<div class="counter-item">${hours} ساعة</div>
<div class="counter-item">${days} يوم</div>
</div>
</div>
`;
},1000);

function check(){
if(document.getElementById("password").value==="25/8"){
document.getElementById("login").style.display="none";
document.getElementById("site").style.display="block";

let music=document.getElementById("bgMusic");
music.volume=0.8; // رفع الصوت
music.play();

hearts();
}else{
document.getElementById("error").innerHTML="غلط 😅";
}
}

function hearts(){
setInterval(()=>{
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"%";
heart.style.fontSize=(Math.random()*20+15)+"px";
document.body.appendChild(heart);
setTimeout(()=>heart.remove(),6000);
},800);
}
</script>
</body>
</html>
