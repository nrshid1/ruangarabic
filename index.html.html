<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<title>Ruang Arabic, prototipe aplikasi membaca bahasa Arab</title>
<meta name="claude:search" content="Prototipe interaktif aplikasi mobile Ruang Arabic untuk melatih membaca bahasa Arab tingkat pemula. Pengguna membaca teks pendek berharakat, menyalakan atau mematikan harakat, mengetuk kata untuk melihat arti, lalu mengerjakan kuis pemahaman. Tampilan seperti layar ponsel dengan delapan layar.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&display=swap">
<style>
:root{--bg:#fff;--card:#fff;--ink:#0f3d24;--mut:#4a5f52;--pri:#14532d;--onpri:#fff;--acc:#d4a017;--line:#d6e0d3;--ok:#1b7a43;--bad:#b3261e;--fs:16px;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media not all{:root:not([data-theme="light"]){--bg:#0f1a13;--card:#18281e;--ink:#e8f1ea;--mut:#a3b8a8;--pri:#6fd09a;--onpri:#0a2214;--line:#2f4636;--ok:#62d08c;--bad:#ff8a80;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1a13;--card:#18281e;--ink:#e8f1ea;--mut:#a3b8a8;--pri:#6fd09a;--onpri:#0a2214;--line:#2f4636;--ok:#62d08c;--bad:#ff8a80;color-scheme:dark}
:root[data-hc="1"]{--ink:#000;--mut:#000;--line:#000;--pri:#0b4d27;--bg:#fff;--card:#fff}
@media not all{:root[data-hc="1"]:not([data-theme="light"]){--ink:#fff;--mut:#fff;--line:#fff;--pri:#9af5bf;--bg:#000;--card:#000;--onpri:#000}}
*,*:before,*:after{box-sizing:inherit}
html,body{margin:0;background:var(--bg);color:var(--ink);font:var(--fs)/1.5 system-ui,-apple-system,"Segoe UI",Arial,sans-serif}
.app{max-width:420px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column;background:var(--bg)}
header{background:var(--ink);color:var(--bg);border-bottom:4px solid var(--acc);padding:14px 18px;display:flex;align-items:center;gap:10px}
header .back{background:none;border:0;color:inherit;font-size:1.3em;cursor:pointer;padding:4px 8px}
main{flex:1;padding:18px;overflow-wrap:anywhere}
h1,h2{margin:0 0 10px;line-height:1.25}h1{font-size:1.5em}h2{font-size:1.2em}
p{margin:0 0 10px}.mut{color:var(--mut)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin-bottom:12px}
.btn{display:block;width:100%;padding:13px 16px;border-radius:10px;border:2px solid var(--pri);background:var(--pri);color:var(--onpri);font:inherit;font-weight:700;cursor:pointer;text-align:center;margin-bottom:10px}
.btn.alt{background:transparent;color:var(--pri)}
.btn:disabled{opacity:.5;cursor:not-allowed}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.ar{font-family:"Amiri","Traditional Arabic","Noto Naskh Arabic",serif;direction:rtl;unicode-bidi:isolate;line-height:2}
.word{font-size:calc(var(--fs)*3);text-align:center;margin:6px 0}
.sent{font-size:calc(var(--fs)*1.7);text-align:center}
.line{font-size:calc(var(--fs)*1.75);text-align:right;margin-bottom:4px}
.w{font:inherit;color:inherit;background:none;border:0;border-bottom:2px dotted var(--line);border-radius:4px;padding:0 3px;margin:0 1px;cursor:pointer}
.w.on{background:var(--acc);color:#1b1400;border-bottom-color:transparent}
.tr{direction:ltr;font-size:.9em;color:var(--mut);margin:0 0 10px}
.row{display:flex;gap:10px}.row>*{flex:1}
.item{display:flex;align-items:center;justify-content:space-between;width:100%;gap:10px;text-align:left;font:inherit;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:10px;cursor:pointer}
.item[disabled]{opacity:.55;cursor:not-allowed}
.opt{display:block;width:100%;text-align:left;font:inherit;color:inherit;background:var(--card);border:2px solid var(--line);border-radius:10px;padding:12px;margin-bottom:8px;cursor:pointer}
.opt.ok{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 15%,var(--card))}
.opt.bad{border-color:var(--bad);background:color-mix(in srgb,var(--bad) 15%,var(--card))}
.bar{height:12px;border-radius:6px;background:var(--line);overflow:hidden}.bar i{display:block;height:100%;background:var(--acc)}
nav{display:grid;grid-template-columns:repeat(5,1fr);background:var(--card);border-top:3px solid var(--acc);position:sticky;bottom:0}
nav button{background:none;border:0;padding:10px 2px;font:inherit;font-size:.78em;color:var(--mut);cursor:pointer}
nav button[aria-current="page"]{color:var(--pri);font-weight:700;box-shadow:inset 0 3px 0 var(--acc)}
.tag{display:inline-block;background:var(--acc);color:#1b1400;border-radius:6px;padding:1px 8px;font-size:.8em;font-weight:700}
label.sw{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:8px 0}
input[type=checkbox]{width:22px;height:22px;accent-color:var(--pri)}
input[type=range]{width:100%;accent-color:var(--pri)}
#toast{position:fixed;left:50%;bottom:76px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:10px;font-size:.9em;opacity:0;pointer-events:none;transition:opacity .2s;max-width:90%}
#toast.on{opacity:1}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="app">
<header><button class="back" id="back" aria-label="Kembali" hidden>‹</button><b id="ttl">Ruang Arabic</b></header>
<main id="main" aria-live="polite"></main>
<nav id="nav" aria-label="Menu utama" hidden></nav>
</div>
<div id="toast" role="status"></div>
<script>
var P_R=[
[[["ذَهَبَ","kata kerja","pergi"],["أَحْمَدُ","kata benda","Ahmad, nama orang"],["إِلَى","huruf","ke"],["الْمَكْتَبَةِ","kata benda","perpustakaan"]],"Ahmad pergi ke perpustakaan."],
[[["اسْتَعَارَ","kata kerja","meminjam"],["كِتَابًا","kata benda","sebuah buku"],["جَدِيدًا","kata sifat","baru"]],"Ia meminjam sebuah buku baru."],
[[["قَرَأَ","kata kerja","membaca"],["الْكِتَابَ","kata benda","buku itu"],["فِي","huruf","di"],["الْبَيْتِ","kata benda","rumah"]],"Ia membaca buku itu di rumah."],
[[["كَانَ","kata kerja","adalah, dahulu adalah"],["الْكِتَابُ","kata benda","buku itu"],["مُفِيدًا","kata sifat","bermanfaat"],["جِدًّا","kata keterangan","sangat"]],"Buku itu sangat bermanfaat."],
[[["ثُمَّ","huruf","kemudian"],["أَعَادَهُ","kata kerja","mengembalikannya"],["إِلَى","huruf","ke"],["الْمَكْتَبَةِ","kata benda","perpustakaan"]],"Kemudian ia mengembalikannya ke perpustakaan."]];
var P_Q=[
["Ke mana Ahmad pergi?","Perpustakaan",["Pasar","Sekolah","Masjid"]],
["Apa yang dipinjam Ahmad?","Sebuah buku baru",["Sebuah kamus lama","Sebuah pensil","Sebuah majalah"]],
["Di mana Ahmad membaca buku itu?","Di rumah",["Di perpustakaan","Di sekolah","Di taman"]],
["Apa yang Ahmad lakukan setelah membaca?","Mengembalikan buku ke perpustakaan",["Menjual buku itu","Memberikan buku kepada adik","Menyimpan buku di sekolah"]]];
var M_R=[
[[["أَسْتَيْقِظُ","kata kerja","aku bangun"],["كُلَّ","kata benda","setiap"],["صَبَاحٍ","kata benda","pagi"],["قَبْلَ","kata keterangan","sebelum"],["صَلَاةِ","kata benda","salat"],["الْفَجْرِ","kata benda","fajar, waktu Subuh"]],"Aku bangun setiap pagi sebelum salat Subuh."],
[[["ثُمَّ","huruf","kemudian"],["أَتَوَضَّأُ","kata kerja","aku berwudu"],["وَأُصَلِّي","kata kerja","dan aku salat"],["فِي","huruf","di"],["الْمَسْجِدِ","kata benda","masjid"]],"Kemudian aku berwudu dan salat di masjid."],
[[["بَعْدَ","kata keterangan","setelah"],["ذَلِكَ","kata ganti","itu"],["أَتَنَاوَلُ","kata kerja","aku menyantap"],["الْفُطُورَ","kata benda","sarapan"],["مَعَ","kata keterangan","bersama"],["أُسْرَتِي","kata benda","keluargaku"]],"Setelah itu aku sarapan bersama keluargaku."],
[[["وَأَخِيرًا","kata keterangan","dan terakhir"],["أَذْهَبُ","kata kerja","aku pergi"],["إِلَى","huruf","ke"],["الْمَدْرَسَةِ","kata benda","sekolah"],["مَاشِيًا","kata sifat","dengan berjalan kaki"]],"Terakhir aku pergi ke sekolah dengan berjalan kaki."]];
var M_Q=[["Kapan penulis bangun setiap pagi?","Sebelum salat Subuh",["Setelah salat Subuh","Setelah sarapan","Menjelang siang"]],["Di mana penulis salat?","Di masjid",["Di rumah","Di sekolah","Di perpustakaan"]],["Dengan siapa penulis sarapan?","Dengan keluarganya",["Dengan gurunya","Dengan temannya","Sendirian"]],["Bagaimana penulis pergi ke sekolah?","Berjalan kaki",["Naik bus","Naik sepeda","Diantar ayah"]]];
var A_R=[
[[["الْوَقْتُ","kata benda","waktu"],["كَالسَّيْفِ","kata benda","bagaikan pedang"],["إِنْ","huruf","jika"],["لَمْ","huruf","tidak, untuk masa lampau"],["تَقْطَعْهُ","kata kerja","engkau memotongnya"],["قَطَعَكَ","kata kerja","ia memotongmu"]],"Waktu bagaikan pedang, jika engkau tidak memotongnya, ia yang memotongmu."],
[[["مَنْ","kata ganti","siapa yang"],["يُحْسِنْ","kata kerja","ia pandai melakukan"],["إِدَارَةَ","kata benda","pengelolaan"],["وَقْتِهِ","kata benda","waktunya"],["يَنْجَحْ","kata kerja","ia berhasil"],["فِي","huruf","dalam"],["دِرَاسَتِهِ","kata benda","belajarnya"],["وَحَيَاتِهِ","kata benda","dan hidupnya"]],"Siapa yang pandai mengelola waktunya, ia berhasil dalam belajar dan hidupnya."],
[[["لِذَلِكَ","kata keterangan","karena itu"],["يَنْبَغِي","kata kerja","seyogianya"],["أَنْ","huruf","bahwa"],["نَضَعَ","kata kerja","kita membuat"],["جَدْوَلًا","kata benda","jadwal"],["يَوْمِيًّا","kata sifat","harian"],["وَنَلْتَزِمَ","kata kerja","dan kita berkomitmen"],["بِهِ","huruf","padanya"]],"Karena itu seyogianya kita membuat jadwal harian dan berkomitmen padanya."]];
var A_Q=[["Waktu diibaratkan dengan apa?","Pedang",["Air","Cahaya","Angin"]],["Apa hasil bagi orang yang pandai mengelola waktu?","Berhasil dalam belajar dan hidupnya",["Menjadi kaya raya","Terbebas dari tugas","Mendapat banyak teman"]],["Apa saran teks agar waktu terkelola?","Membuat jadwal harian dan berkomitmen padanya",["Mengurangi jam tidur","Menunda pekerjaan","Belajar hanya pada malam hari"]]];
var T={pemula:{n:"Ahmad di perpustakaan",r:P_R,q:P_Q,k:"5 kalimat"},menengah:{n:"Rutinitas pagi",r:M_R,q:M_Q,k:"4 kalimat"},mahir:{n:"Nilai sebuah waktu",r:A_R,q:A_Q,k:"3 kalimat"}};
var LV=["pemula","menengah","mahir"];
var R=P_R,Q=P_Q;
function setLvl(l){S.lvl=l;R=T[l].r;Q=T[l].q;S.sel=null;S.q=[];S.op[l]=1}
var S={lvl:"pemula",op:{},scr:"onb",q:[],qi:0,pick:null,ans:[],best:null,tap:{},sel:null,tr:false,fs:1,hc:false,har:true,dark:false};
var NAV=[["home","Beranda"],["menu","Bacaan"],["quiz","Kuis"],["prof","Profil"],["set","Atur"]];
var TT={onb:"Ruang Arabic",home:"Beranda",menu:"Menu bacaan",read:"Ahmad di perpustakaan",quiz:"Kuis pemahaman",fb:"Umpan balik",prof:"Profil dan progres",set:"Pengaturan aksesibilitas"};
function ar(t){return S.har?t:t.replace(/[\u064B-\u0652\u0670]/g,"")}
function esc(t){return String(t).replace(/[&<>]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;"}[c]})}
function shuf(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1)),t=a[i];a[i]=a[j];a[j]=t}return a}
function toast(m){var t=document.getElementById("toast");t.textContent=m;t.className="on";clearTimeout(toast.h);toast.h=setTimeout(function(){t.className=""},2200)}
function go(s){S.scr=s;render();window.scrollTo(0,0)}
function startQuiz(){S.q=Q.map(function(q){return{t:q[0],c:q[1],o:shuf([q[1]].concat(q[2]))}});S.qi=0;S.pick=null;S.ans=[];go("quiz")}
function view(){
var s=S.scr,h="";
if(s==="onb"){h='<div class="card" style="text-align:center"><div class="ar word" lang="ar" aria-label="Marhaban, selamat datang">'+ar("مَرْحَبًا")+'</div><h1>Ruang Arabic</h1><p class="mut" style="margin:0">Latih membaca bahasa Arab lewat bacaan pendek berharakat. Ketuk kata untuk melihat artinya.</p></div><div class="card"><h2>Sebelum mulai</h2><p>Data belajar hanya tersimpan di perangkat ini. Tidak perlu akun, nomor telepon, atau lokasi.</p><p style="margin:0">Ukuran huruf, kontras, dan harakat bisa diubah kapan saja di menu Atur.</p></div><button class="btn" data-go="home">Mulai membaca</button><button class="btn alt" data-go="set">Atur tampilan dulu</button>'}
else if(s==="home"){h='<h1>Assalamu’alaikum</h1><p class="mut">Siap membaca hari ini.</p><div class="card"><span class="tag">Bacaan hari ini</span><h2 style="margin-top:8px">'+T[S.lvl].n+'</h2><p class="mut">Tingkat '+S.lvl+', '+T[S.lvl].k+'. Kata yang sudah diketuk: '+Object.keys(S.tap).length+'.</p><button class="btn" data-go="read">Buka bacaan</button></div><div class="row"><button class="btn alt" data-quiz="1">Kuis</button><button class="btn alt" data-go="menu">Semua bacaan</button></div>'}
else if(s==="menu"){h='<h2>Pilih tingkat</h2>'+LV.map(function(l){return'<button class="item" data-lvl="'+l+'"><span><b>'+T[l].n+'</b><br><span class="mut">'+T[l].k+'</span></span><span class="tag">'+l.charAt(0).toUpperCase()+l.slice(1)+'</span></button>'}).join("")+'<p class="mut">Setiap tingkat memuat satu bacaan dan kuisnya.</p>'}
else if(s==="read"){S.op[S.lvl]=1;h='<div class="card"><label class="sw" style="padding-top:0"><span><b>Harakat</b></span><input type="checkbox" id="hr"'+(S.har?" checked":"")+'></label><label class="sw" style="padding-bottom:0"><span><b>Terjemahan kalimat</b></span><input type="checkbox" id="tr"'+(S.tr?" checked":"")+'></label></div><div class="card">'+R.map(function(r,i){return'<div class="ar line" lang="ar">'+r[0].map(function(w,j){var k=i+"-"+j;return'<button class="w'+(S.sel===k?" on":"")+'" data-w="'+k+'">'+ar(w[0])+'</button>'}).join(" ")+'</div>'+(S.tr?'<p class="tr">'+esc(r[1])+'</p>':"")}).join("")+'</div>';
if(S.sel){var p=S.sel.split("-"),w=R[p[0]][0][p[1]];h+='<div class="card"><div class="ar sent" lang="ar">'+w[0]+'</div><p style="text-align:center;margin:0"><b>'+esc(w[2])+'</b></p><p class="mut" style="text-align:center;margin:0">Jenis kata: '+esc(w[1])+'</p></div>'}else h+='<p class="mut">Ketuk kata mana pun untuk melihat artinya.</p>';
h+='<button class="btn" data-quiz="1">Kerjakan kuis pemahaman</button>'}
else if(s==="quiz"){if(!S.q.length){startQuiz();return view()}var q=S.q[S.qi],ans=S.pick!==null;h='<p class="mut">Soal '+(S.qi+1)+' dari '+S.q.length+'</p><div class="card"><p style="margin:0"><b>'+esc(q.t)+'</b></p></div>'+q.o.map(function(o,k){var c="opt";if(ans){if(o===q.c)c+=" ok";else if(k===S.pick)c+=" bad"}return'<button class="'+c+'" data-opt="'+k+'"'+(ans?" disabled":"")+'>'+esc(o)+'</button>'}).join("")+(ans?'<p><b>'+(q.o[S.pick]===q.c?"Benar.":"Belum tepat.")+'</b> Jawaban yang tepat: '+esc(q.c)+'.</p><button class="btn" data-next="1">'+(S.qi===S.q.length-1?"Lihat hasil":"Soal berikutnya")+'</button>':"")+'<button class="btn alt" data-go="read">Buka bacaan lagi</button>'}
else if(s==="fb"){var sc=S.ans.filter(function(a){return a.ok}).length,bad=S.ans.filter(function(a){return !a.ok});h='<div class="card" style="text-align:center"><p class="mut">Skor Anda</p><h1>'+sc+' dari '+S.ans.length+'</h1><p style="margin:0">'+(sc===S.ans.length?"Semua benar. Coba baca tanpa harakat.":sc>=3?"Sudah baik. Baca ulang bagian yang masih salah.":"Baca ulang teksnya, lalu coba lagi.")+'</p></div>'+(bad.length?'<h2>Perlu dibaca ulang</h2>'+bad.map(function(a){return'<div class="card"><p><b>'+esc(a.t)+'</b></p><p class="mut" style="margin:0">Jawaban yang tepat: '+esc(a.c)+'.</p></div>'}).join(""):"")+'<button class="btn" data-go="read">Baca ulang teks</button><button class="btn alt" data-quiz="1">Kuis lagi</button><button class="btn alt" data-go="prof">Lihat progres</button>'}
else if(s==="prof"){h='<div class="card"><h2>Profil</h2><p class="mut" style="margin:0">Pelajar tamu, data hanya di perangkat ini.</p></div><div class="card"><p><b>Bacaan dibuka</b></p><div class="bar" aria-hidden="true"><i style="width:'+Math.round(Object.keys(S.op).length/3*100)+'%"></i></div><p class="mut" style="margin-top:6px">'+Object.keys(S.op).length+' dari 3 tingkat</p><p><b>Kata yang diketuk</b></p><p class="mut">'+Object.keys(S.tap).length+' kata berbeda</p><p><b>Skor kuis terbaik</b></p><p class="mut" style="margin:0">'+(S.best===null?"Belum ada kuis.":S.best+" dari "+Q.length)+'</p></div><button class="btn alt" data-reset="1">Hapus data belajar</button>'}
else if(s==="set"){var L=["Normal","Besar","Sangat besar"];h='<div class="card"><label for="fs"><b>Ukuran huruf</b></label><input id="fs" type="range" min="0" max="2" step="1" value="'+S.fs+'" aria-valuetext="'+L[S.fs]+'"><p class="mut" style="margin:4px 0 0">'+L[S.fs]+'</p></div><div class="card"><label class="sw"><span><b>Kontras tinggi</b><br><span class="mut">Teks hitam atau putih pekat</span></span><input type="checkbox" id="hc"'+(S.hc?" checked":"")+'></label><label class="sw"><span><b>Mode gelap</b><br><span class="mut">Kurangi silau di malam hari</span></span><input type="checkbox" id="dk"'+(S.dark?" checked":"")+'></label><label class="sw"><span><b>Tampilkan harakat</b><br><span class="mut">Matikan untuk latihan membaca</span></span><input type="checkbox" id="hr"'+(S.har?" checked":"")+'></label></div><div class="card"><p><b>Pembaca layar</b></p><p class="mut" style="margin:0">Setiap kata Arab berupa tombol yang bisa dijangkau dengan papan ketik. Arti kata dibacakan sebagai teks biasa.</p></div><div class="card"><p><b>Privasi</b></p><p class="mut" style="margin:0">Tidak ada akun dan tidak ada pelacakan. Progres dapat dihapus dari menu Profil.</p></div>'}
return h}
function bind(id,key){var e=document.getElementById(id);if(e)e.onchange=function(){S[key]=e.checked;render()}}
function render(){
var s=S.scr;document.getElementById("main").innerHTML=view();
document.getElementById("ttl").textContent=(s==="read"?T[S.lvl].n:TT[s]);
document.getElementById("back").hidden=(s==="onb"||s==="home");
var n=document.getElementById("nav");n.hidden=(s==="onb");
var act={home:"home",menu:"menu",read:"menu",quiz:"quiz",fb:"quiz",prof:"prof",set:"set"}[s];
n.innerHTML=NAV.map(function(x){return'<button data-nav="'+x[0]+'"'+(x[0]===act?' aria-current="page"':"")+'>'+x[1]+'</button>'}).join("");
var r=document.documentElement;r.style.setProperty("--fs",[16,19,22][S.fs]+"px");
if(S.hc)r.setAttribute("data-hc","1");else r.removeAttribute("data-hc");
if(S.dark)r.setAttribute("data-theme","dark");else r.removeAttribute("data-theme");
var f=document.getElementById("fs");if(f)f.oninput=function(){S.fs=+f.value;render();document.getElementById("fs").focus()};
bind("hc","hc");bind("dk","dark");bind("hr","har");bind("tr","tr")}
document.addEventListener("click",function(e){var t=e.target.closest("[data-go],[data-lvl],[data-nav],[data-w],[data-opt],[data-next],[data-quiz],[data-reset],#back");if(!t||t.disabled)return;var d=t.dataset;
if(t.id==="back"){go({read:"menu",quiz:"home",fb:"home",menu:"home",prof:"home",set:"home"}[S.scr]||"home");return}
if(d.lvl){setLvl(d.lvl);go("read");return}
if(d.go){go(d.go);return}
if(d.nav){if(d.nav==="quiz")startQuiz();else go(d.nav);return}
if(d.w){S.sel=d.w;S.tap[d.w.split("-").length&&R[d.w.split("-")[0]][0][d.w.split("-")[1]][0]]=1;render();return}
if(d.quiz){startQuiz();return}
if(d.opt!==undefined){var q=S.q[S.qi];S.pick=+d.opt;S.ans.push({ok:q.o[S.pick]===q.c,t:q.t,c:q.c});render();return}
if(d.next){if(S.qi===S.q.length-1){var sc=S.ans.filter(function(a){return a.ok}).length;if(S.best===null||sc>S.best)S.best=sc;go("fb")}else{S.qi++;S.pick=null;render()}return}
if(d.reset){S.tap={};S.best=null;S.op={};S.sel=null;render();toast("Data belajar dihapus.")}});
render();
</script>
</body>
</html>
