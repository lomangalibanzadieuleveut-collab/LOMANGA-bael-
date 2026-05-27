# LOMANGA-bael-
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calcul BAEL - Trois Moments - LOMANGA</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Segoe UI',Arial,sans-serif;background:linear-gradient(135deg,#1a1a2e,#16213e,#0f3460);color:#fff;padding:15px;min-height:100vh}
.container{max-width:600px;margin:0 auto}
.salut{text-align:center;color:#e94560;font-size:1.2em;font-weight:bold;margin-bottom:5px;letter-spacing:2px}
h1{text-align:center;font-size:1.4em;margin-bottom:3px}
.sub{text-align:center;color:#a0a0b0;margin-bottom:20px;font-size:.9em}
.card{background:rgba(255,255,255,.05);border-radius:12px;padding:15px;margin-bottom:12px;border:1px solid rgba(255,255,255,.1)}
h2{color:#e94560;margin-bottom:10px;font-size:1em}
.row{display:grid;grid-template-columns:1fr 1fr 1fr 35px;gap:6px;margin-bottom:6px;align-items:end}
.row input{padding:10px;border-radius:8px;border:1px solid #444;background:#222;color:#fff;font-size:.85em;width:100%}
.btn-s{background:#e94560;color:#fff;border:none;border-radius:6px;padding:8px 10px;cursor:pointer;font-size:.8em}
.btn{background:linear-gradient(135deg,#e94560,#c73e54);color:#fff;border:none;padding:14px 35px;border-radius:10px;font-size:1em;font-weight:bold;cursor:pointer;display:block;margin:15px auto;box-shadow:0 4px 15px rgba(233,69,96,.4)}
.res{display:none;margin-top:10px}
.res.show{display:block}
.rl{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid rgba(255,255,255,.08);font-size:.9em}
.val{font-weight:bold;color:#e94560}
.ok{color:#4ade80}
.warn{color:#fbbf24}
.tr{background:rgba(0,0,0,.2);padding:10px;border-radius:8px;margin:6px 0;border-left:3px solid #e94560}
.tr h4{color:#e94560;margin-bottom:6px;font-size:.95em}
.fm{margin-top:10px;padding:10px;background:rgba(0,0,0,.3);border-radius:6px;font-family:monospace;font-size:.75em;color:#a0d2eb;white-space:pre-wrap}
</style>
</head>
<body>
<div class="container">
<div class="salut">Dieu le veut — LOMANGA</div>
<h1>Méthode des Trois Moments</h1>
<p class="sub">Poutre continue hyperstatique — BAEL 91</p>

<div class="card">
<h2>📐 Travées</h2>
<div id="trs">
<div class="row">
<input type="number" placeholder="Portée L (m)" class="L" value="6">
<input type="number" placeholder="Charge p (kN/m)" class="p" value="20">
<input type="number" placeholder="EI" class="EI" value="1">
<button class="btn-s" onclick="rm(this)">✕</button>
</div>
<div class="row">
<input type="number" placeholder="Portée L (m)" class="L" value="8">
<input type="number" placeholder="Charge p (kN/m)" class="p" value="20">
<input type="number" placeholder="EI" class="EI" value="1">
<button class="btn-s" onclick="rm(this)">✕</button>
</div>
</div>
<button class="btn-s" onclick="ad()" style="margin-top:8px">+ Ajouter travée</button>
</div>

<button class="btn" onclick="calc()">🚀 Calculer les moments</button>

<div id="res" class="res">
<div class="card"><h2>📊 Moments sur appuis</h2><div id="app"></div></div>
<div class="card"><h2>📈 Moments en travée</h2><div id="trv"></div></div>
<div class="card"><h2>📋 Récapitulatif</h2><div id="rcp"></div><div class="fm" id="fm"></div></div>
</div>
</div>

<script>
function ad(){
var d=document.createElement('div');d.className='row';
d.innerHTML='<input type="number" placeholder="Portée L (m)" class="L" value="6"><input type="number" placeholder="Charge p (kN/m)" class="p" value="20"><input type="number" placeholder="EI" class="EI" value="1"><button class="btn-s" onclick="rm(this)">✕</button>';
document.getElementById('trs').appendChild(d)}
function rm(b){if(document.querySelectorAll('.row').length>1)b.parentElement.remove()}

function calc(){
var rows=document.querySelectorAll('.row'),n=rows.length,L=[],p=[],EI=[];
rows.forEach(function(r){L.push(+r.querySelector('.L').value||0);p.push(+r.querySelector('.p').value||0);EI.push(+r.querySelector('.EI').value||1)});
var nApp=n+1,M=new Array(nApp).fill(0);

if(n>1){
var A=[],B=[];
for(var i=1;i<n;i++){
var row=new Array(n-1).fill(0);
if(i>1)row[i-2]=L[i-1];
row[i-1]=2*(L[i-1]+L[i]);
if(i<n-1)row[i]=L[i];
A.push(row);
var og=p[i-1]*Math.pow(L[i-1],3)/(24*EI[i-1]);
var od=p[i]*Math.pow(L[i],3)/(24*EI[i]);
B.push(-6*(og+od))}
var sol=gs(A,B);
for(var i=1;i<n;i++)M[i]=sol[i-1]}

var trvHTML='',rcpHTML='',maxM=-Infinity,minM=Infinity,maxTr=0,maxX=0;
for(var i=0;i<n;i++){
var li=L[i],pi=p[i],Mi=M[i],Mi1=M[i+1];
var M0=pi*li*li/8;
var xMax=li/2-(Mi1-Mi)/(pi*li);
var Mmax;
if(xMax>0&&xMax<li)Mmax=pi*xMax*(li-xMax)/2+Mi*(1-xMax/li)+Mi1*(xMax/li);
else Mmax=Math.max(pi*li*li/2+Mi,Mi1);
var Mmin=Math.min(Mi,Mi1,Mmax);
var Rg=pi*li/2+(Mi1-Mi)/li;
var Rd=pi*li/2-(Mi1-Mi)/li;

trvHTML+='<div class="tr"><h4>Travée '+(i+1)+' (L='+li+'m, p='+pi+'kN/m)</h4>'+
'<div class="rl"><span>Moment appui gauche M'+i+'</span><span class="val">'+Mi.toFixed(2)+' kN.m</span></div>'+
'<div class="rl"><span>Moment appui droit M'+(i+1)+'</span><span class="val">'+Mi1.toFixed(2)+' kN.m</span></div>'+
'<div class="rl"><span>Moment isostatique M₀</span><span class="val">'+M0.toFixed(2)+' kN.m</span></div>'+
'<div class="rl"><span>Moment max en travée</span><span class="val ok">'+Mmax.toFixed(2)+' kN.m</span></div>'+
'<div class="rl"><span>Position x du Mmax</span><span class="val">'+xMax.toFixed(2)+' m</span></div>'+
'<div class="rl"><span>Réaction gauche Rg</span><span class="val">'+Rg.toFixed(2)+' kN</span></div>'+
'<div class="rl"><span>Réaction droite Rd</span><span class="val">'+Rd.toFixed(2)+' kN</span></div></div>';

if(Mmax>maxM){maxM=Mmax;maxTr=i+1;maxX=xMax}
if(Mmin<minM)minM=Mmin}

var appHTML='';
for(var i=0;i<nApp;i++){
appHTML+='<div class="rl"><span>Moment sur appui '+i+' (M'+i+')</span><span class="val '+(M[i]<=0?'ok':'warn')+'">'+M[i].toFixed(2)+' kN.m</span></div>'}

rcpHTML='<div class="rl"><span>Moment max en travée</span><span class="val ok">'+maxM.toFixed(2)+' kN.m (Travée '+maxTr+', x='+maxX.toFixed(2)+'m)</span></div>'+
'<div class="rl"><span>Moment min (sur appui)</span><span class="val">'+minM.toFixed(2)+' kN.m</span></div>';

document.getElementById('app').innerHTML=appHTML;
document.getElementById('trv').innerHTML=trvHTML;
document.getElementById('rcp').innerHTML=rcpHTML;
document.getElementById('fm').textContent='Formule de Clapeyron (Trois Moments):\nM_{i-1}×L_i + 2×(L_i+L_{i+1})×M_i + M_{i+1}×L_{i+1} = -6×EI×(ω_g+ω_d)\n\nAvec charge répartie uniforme:\nω = p×L³ / (24×EI)\n\nMoment en travée:\nM(x) = p×x×(L-x)/2 + M_w×(1-x/L) + M_e×(x/L)\n\nPosition du moment max:\nx_max = L/2 - (M_e-M_w)/(p×L)';
document.getElementById('res').classList.add('show')}

function gs(A,B){
var n=B.length;
for(var i=0;i<n;i++){
var maxRow=i;
for(var k=i+1;k<n;k++)if(Math.abs(A[k][i])>Math.abs(A[maxRow][i]))maxRow=k;
var tmp=A[i];A[i]=A[maxRow];A[maxRow]=tmp;
tmp=B[i];B[i]=B[maxRow];B[maxRow]=tmp;
for(var k=i+1;k<n;k++){
var f=A[k][i]/A[i][i];
for(var j=i;j<n;j++)A[k][j]-=f*A[i][j];
B[k]-=f*B[i]}}
var x=new Array(n).fill(0);
for(var i=n-1;i>=0;i--){
var s=0;
for(var j=i+1;j<n;j++)s+=A[i][j]*x[j];
x[i]=(B[i]-s)/A[i][i]}
return x}
</script>
</body>
</html>
