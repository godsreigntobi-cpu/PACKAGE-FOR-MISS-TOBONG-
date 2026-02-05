# PACKAGE-FOR-MISS-TOBONG-
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>A Message...</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    font-family:Arial;
    text-align:center;
    overflow:hidden;
}

/* Screens */
.intro{background:black;color:white;}
.notify{background:#0f172a;color:white;}
.envelope{background:#fce7f3;}
.hack{background:black;color:#00ff00;font-family:monospace;}
.romantic{background:linear-gradient(135deg,#ff9a9e,#fad0c4);}

.container{
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 10px 30px rgba(0,0,0,0.2);
    max-width:420px;
}

/* Envelope */
.envelope-box{
    width:200px;
    height:120px;
    background:#ff4d6d;
    border-radius:10px;
    cursor:pointer;
    display:flex;
    align-items:center;
    justify-content:center;
    color:white;
    font-size:22px;
}

/* Hearts */
.heart{
    position:absolute;
    font-size:20px;
    animation: float 7s linear infinite;
}

@keyframes float{
    0%{transform:translateY(100vh);}
    100%{transform:translateY(-10vh);}
}

/* Shake */
@keyframes shake{
    0%{transform:translateX(0);}
    25%{transform:translateX(-5px);}
    50%{transform:translateX(5px);}
    75%{transform:translateX(-5px);}
    100%{transform:translateX(0);}
}

button{
    padding:12px 25px;
    font-size:16px;
    border:none;
    border-radius:12px;
    cursor:pointer;
    margin:10px;
    background:#ff4d6d;
    color:white;
}
</style>
</head>

<body class="intro">

<div class="container">
    <h1>📽️ A Message For Toning</h1>
    <p>Please wait...</p>
</div>

<script>

/* ===== MOVIE INTRO ===== */
setTimeout(showNotification,2500);

/* ===== FAKE NOTIFICATION ===== */
function showNotification(){
    document.body.className="notify";
    document.body.innerHTML=`
    <div class="container">
        <h2>📱 New Message</h2>
        <p>Unknown Sender sent you a message…</p>
        <button onclick="showEnvelope()">Open</button>
    </div>`;
}

/* ===== ENVELOPE ===== */
function showEnvelope(){
    document.body.className="envelope";
    document.body.innerHTML=`
    <div class="container">
        <div class="envelope-box" onclick="openApology()">💌 Tap to Open</div>
    </div>`;
}

/* ===== APOLOGY FIRST ===== */
function openApology(){
    document.body.innerHTML=`
    <div class="container">
        <h1>Toning ❤️</h1>
        <p>
        I want to sincerely apologize.  
        I never meant to hurt you or make you feel bad.  
        You matter a lot to me and I needed you to hear this first.
        </p>
        <button onclick="startHack()">Continue</button>
    </div>`;
}

/* ===== FAKE HACK ===== */
function startHack(){
    document.body.className="hack";
    document.body.innerHTML="<h1 id='hack'></h1>";
    fakeHack();
}

let hackLines=[
"ACCESSING DEVICE...",
"LOADING DATA...",
"OVERRIDING SECURITY...",
"ERROR...",
"WAIT..."
];
let h=0;

function fakeHack(){
    if(h<hackLines.length){
        document.getElementById("hack").innerHTML+=hackLines[h]+"<br>";
        h++;
        setTimeout(fakeHack,900);
    }else{
        setTimeout(showRomantic,1500);
    }
}

/* ===== ROMANTIC REVEAL ===== */
function showRomantic(){
    document.body.className="romantic";
    document.body.innerHTML=`
    <audio autoplay loop>
        <source src="https://www.bensound.com/bensound-music/bensound-slowmotion.mp3">
    </audio>

    <div class="container">
        <h1 id="title"></h1>
        <p id="msg"></p>
        <div id="buttons" style="display:none;">
            <button onclick="accepted()">Yes ❤️</button>
            <button onclick="needTime()" id="noBtn">I Need Time 🥺</button>
        </div>
    </div>`;
    hearts();
    typeText();
}

/* Hearts */
function hearts(){
    setInterval(()=>{
        let h=document.createElement("div");
        h.className="heart";
        h.innerHTML="💖";
        h.style.left=Math.random()*100+"vw";
        document.body.appendChild(h);
        setTimeout(()=>h.remove(),7000);
    },300);
}

/* Typing */
let t="Toning ❤️";
let m="Okay okay… you’re not hacked 🥹. I just wanted your full attention. I’m deeply sorry and I truly regret my mistakes. You are important to me.";

let ti=0, mi=0;

function typeText(){
    if(ti<t.length){
        document.getElementById("title").innerHTML+=t[ti++];
        setTimeout(typeText,70);
    }else if(mi<m.length){
        document.getElementById("msg").innerHTML+=m[mi++];
        setTimeout(typeText,35);
    }else{
        setTimeout(()=>{
            document.getElementById("msg").innerHTML+="<br><br>Is my apology accepted? 🥹";
            document.getElementById("buttons").style.display="block";
        },1000);
    }
}

/* Endings */
function accepted(){
    document.body.innerHTML=`
    <div style="display:flex;justify-content:center;align-items:center;height:100vh;background:#ff4d6d;color:white;">
        <h1>Thank you Toning ❤️</h1>
    </div>`;
}

function needTime(){
    let btn=document.getElementById("noBtn");
    btn.style.animation="shake 0.5s";
    setTimeout(()=>btn.style.animation="",500);
}

</script>
</body>
</html>
