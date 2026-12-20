<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#b4541f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Atayu POS">
<link rel="manifest" href="/manifest.json">
<link rel="icon" href="/icons/icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/icons/apple-touch-icon.png">
<title>Atayu's Beer House · Mesas y cuentas</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f6f1e9;--surface:#fffdf9;--ink:#2a1f17;--mute:#7a6a5c;--line:#e3d8c9;--acc:#b4541f;--acc-soft:#f6dfd0;--ok:#2f7d4f;--ok-soft:#d9eddf;--warn:#9a6a00;--warn-soft:#f8e8bd;--bad:#b3261e;--bad-soft:#f7d9d6;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17120f;--surface:#241c17;--ink:#f3e9dc;--mute:#a8998a;--line:#3a2f27;--acc:#f08a4b;--acc-soft:#4a2c1b;--ok:#6fcf97;--ok-soft:#1d3a29;--warn:#f0c14b;--warn-soft:#41330d;--bad:#ff8a80;--bad-soft:#4a1f1c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#17120f;--surface:#241c17;--ink:#f3e9dc;--mute:#a8998a;--line:#3a2f27;--acc:#f08a4b;--acc-soft:#4a2c1b;--ok:#6fcf97;--ok-soft:#1d3a29;--warn:#f0c14b;--warn-soft:#41330d;--bad:#ff8a80;--bad-soft:#4a1f1c;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "DM Sans",system-ui,sans-serif;padding-bottom:84px}
.wrap{max-width:560px;margin:0 auto;padding:0 16px}
h1,h2,.big{font-family:"Fraunces",Georgia,serif;margin:0}
h2{font-size:21px;margin:4px 0 12px}
header{padding:20px 0 12px}
.lbl,.mute{color:var(--mute);font-size:14px}
.big{font-size:40px;font-weight:800;letter-spacing:-1px;line-height:1.1}
.pill{font-size:12px;padding:3px 9px;border-radius:99px;font-weight:600;display:inline-block}
.p-ok{background:var(--ok-soft);color:var(--ok)}.p-warn{background:var(--warn-soft);color:var(--warn)}.p-bad{background:var(--bad-soft);color:var(--bad)}.p-acc{background:var(--acc-soft);color:var(--acc)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:14px;margin-bottom:10px}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.mesa{text-align:left;font:inherit;color:inherit;cursor:pointer;min-height:76px;padding:10px;margin:0;min-width:0}
.mesa b{font-family:"Fraunces",Georgia,serif;font-size:16px;display:block}
.mesa .cli{font-size:13px;font-weight:700;color:var(--acc);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.mesa .amt{font-weight:700;font-size:14px;margin-top:4px}
.sm{font-size:13px}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:12px}
.chip{border:1px solid var(--acc);background:var(--acc-soft);color:var(--ink);border-radius:99px;padding:8px 12px;font-size:14px;font-weight:600}
.chip span{color:var(--acc);font-weight:700}
.chip:disabled{opacity:.45}
.step .del{color:var(--bad);border-color:var(--bad);font-size:15px;margin-left:4px}
.line{padding:10px 12px}
.ck{display:flex;align-items:center;gap:10px;margin:14px 0 10px;font-size:15px}
.ck input{width:22px;height:22px;flex:none}
details.cat{border-top:1px solid var(--line);margin-top:8px;padding-top:8px}
details.cat summary{cursor:pointer;list-style:none}
details.cat summary::-webkit-details-marker{display:none}
details.cat .row{padding:3px 0 0 8px}
.mesa.open{border-color:var(--acc);background:var(--acc-soft)}
input,select{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px 12px;width:100%}
input:focus,select:focus,button:focus-visible{outline:2px solid var(--acc);outline-offset:1px}
label.f{display:block;font-size:14px;color:var(--mute);margin:12px 0 4px}
button{font:inherit;cursor:pointer}
.btn{background:var(--acc);color:#fff;border:0;border-radius:10px;padding:12px 16px;font-weight:700;width:100%}
.btn.sec{background:transparent;color:var(--acc);border:1px solid var(--acc)}
.btn.sm{width:auto;padding:8px 12px;font-size:14px}
.btn.ok{background:var(--ok);color:#fff}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .btn:not(.sec){color:#1b130d}}
.step{display:flex;align-items:center;gap:8px}
.step button{width:34px;height:34px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);font-size:20px;line-height:1}
.step span{min-width:22px;text-align:center;font-weight:700}
.seg{display:flex;gap:6px;flex-wrap:wrap}
.seg button{flex:1;padding:9px 6px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);white-space:nowrap}
.seg button.on{background:var(--acc);color:#fff;border-color:var(--acc);font-weight:700}
.pick{display:flex;justify-content:space-between;width:100%;text-align:left;background:var(--surface);color:var(--ink);border:1px solid var(--line);border-radius:12px;padding:11px 12px;margin-bottom:6px}
.pick:disabled{opacity:.45}
nav{position:fixed;left:0;right:0;bottom:0;background:var(--surface);border-top:1px solid var(--line);display:flex;padding:8px 6px calc(8px + env(safe-area-inset-bottom,0px))}
nav button{flex:1;border:0;background:none;color:var(--mute);padding:8px 2px;font-size:12px;font-weight:500;border-radius:10px;white-space:nowrap}
nav button.on{color:var(--acc);font-weight:700;background:var(--acc-soft)}
.sheet{position:fixed;inset:0;background:rgba(0,0,0,.5);display:flex;align-items:flex-end;justify-content:center;z-index:20}
.sheet>div{background:var(--bg);width:100%;max-width:560px;max-height:92vh;overflow:auto;border-radius:18px 18px 0 0;padding:18px 16px calc(18px + env(safe-area-inset-bottom,0px))}
.mv{padding:8px 0;border-top:1px solid var(--line)}
.toast{position:fixed;left:50%;bottom:96px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:99px;font-size:14px;z-index:40;max-width:90%}
.empty{text-align:center;color:var(--mute);padding:26px 8px}
.inv-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-top:8px;text-align:center;font-size:13px}
.inv-box{background:var(--bg);border-radius:8px;padding:6px 4px}
.inv-box span{display:block;color:var(--mute);font-size:11px}
.ticket{font-family:ui-monospace,Menlo,Consolas,monospace;font-size:14px;background:#fff;color:#111;border-radius:6px;padding:16px;max-width:320px;margin:0 auto 12px}
.ticket .t{display:flex;justify-content:space-between;gap:8px}
.ticket hr{border:0;border-top:1px dashed #777;margin:8px 0}
@media print{body>*:not(#modal){display:none!important}.sheet{position:static;background:none}.sheet>div{max-height:none;background:none;padding:0}.noprint{display:none!important}.ticket{margin:0;width:58mm;max-width:58mm;font-size:11px;padding:2mm}}
</style>
</head>
<body>
<div class="wrap" id="app"></div>
<nav id="nav"></nav>
<div id="modal"></div>
<script>
var K='bar-v3',S,view='mesas',tid=null,cat='todo',pq='',ck=null,pcat='todo',pq2='';
var CATS=[['bebida','Bebidas','Bebidas'],['licor','Medias, tragos y botellas','Medias/Tragos'],['cigarro','Cigarros','Cigarros'],['comida','Comida (cocina)','Comida'],['extra','Extras y botanas','Extras']];
function catName(c){var r=CATS.filter(function(x){return x[0]==c})[0];return r?r[1]:'Otros'}
function catSeg(cur,fn){return '<div class="seg" style="margin-bottom:10px">'+[['todo','Todo','Todo']].concat(CATS).map(function(c){return '<button class="'+(cur==c[0]?'on':'')+'" onclick="'+fn+'(\''+c[0]+'\')">'+c[2]+'</button>'}).join('')+'</div>'}
function pad(n){return n<10?'0'+n:''+n}
function today(){var d=new Date();return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate())}
function hora(){return new Date().toLocaleTimeString('es-NI',{hour:'2-digit',minute:'2-digit'})}
function uid(){return Math.random().toString(36).slice(2,9)}
function money(n){return 'C$'+Number(n).toLocaleString('es-NI',{minimumFractionDigits:2,maximumFractionDigits:2})}
function esc(s){return String(s).replace(/[&<>"']/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]})}
function fdate(s){var p=s.split('-');return p[2]+'/'+p[1]+'/'+p[0].slice(2)}

// [nombre, categoría, precio, costo, existencia, controla existencias]
var BASE=[
  // Bebidas y Cigarros (con control de inventario)
  ['Cerveza Toña','bebida',45,30,48,true],
  ['Cerveza Victoria','bebida',45,30,48,true],
  ['Coca-Cola','bebida',25,15,36,true],
  ['Agua embotellada','bebida',20,10,30,true],
  ['Cigarros Casino (cajetilla)','cigarro',75,58,20,true],
  ['Cigarro suelto','cigarro',6,4,40,true],
  // Medias servidas, tragos y botellas (precios editables en Productos)
  ['Media servida','licor',120,0,0,false],
  ['Trago servido','licor',60,0,0,false],
  ['Botella de ron','licor',650,450,6,true],
  // Extras y botanas
  ['Maní','extra',30,15,0,false],
  ['Hielo extra','extra',20,0,0,false],
  // Comida - Tajadas y Plátanos
  ['Tajadas de Res','comida',220,0,0],
  ['Tajadas de Cerdo','comida',200,0,0],
  ['Tajadas de Pollo','comida',200,0,0],
  ['Tajadas mixta','comida',380,0,0],
  ['Tajadas con queso','comida',170,0,0],
  ['Tostones mixtos','comida',200,0,0],
  ['Moronga c/ tostones','comida',150,0,0],
  ['Nachos','comida',200,0,0],
  ['Canasta Plátano Frijoles y queso','comida',180,0,0],
  ['Canasta Plátano Carne y queso','comida',220,0,0],
  // Comida - Alas y Platos
  ['Alas de 12 piezas','comida',470,0,0],
  ['Alas de 6 piezas','comida',250,0,0],
  ['Alas de 4 piezas','comida',170,0,0],
  ['Alas Barbacoa','comida',250,0,0],
  ['Alas búfalo','comida',250,0,0],
  ['Fajitas de pollo','comida',200,0,0],
  ['Pollo a la plancha','comida',200,0,0],
  ['Costilla de cerdo','comida',250,0,0],
  ['Tacos 3 piezas','comida',200,0,0],
  ['Salchipapa','comida',120,0,0],
  ['Maruchan','comida',80,0,0]
];
var NMESAS=15;
function mkP(p,id){return {id:id,name:p[0],cat:p[1],price:p[2],cost:p[3],stock:p[4],track:!!p[5]}}
function seed(){
  var t=[];for(var i=1;i<=NMESAS;i++)t.push({id:'m'+i,name:'Mesa '+i,client:'',items:[]});
  t.push({id:'mb',name:'Barra',client:'',items:[]});
  return {
    v:4,
    name:"Atayu's Beer House",
    products:BASE.map(function(p,i){return mkP(p,'p'+i)}),
    tables:t,
    sales:[],
    inv:{open:false,openedAt:'',items:{},history:[]}
  };
}
// Actualiza datos guardados de versiones anteriores sin perder nada
function migrate(d){
  if(!d.inv)d.inv={open:false,openedAt:'',items:{},history:[]};
  if(!d.inv.items)d.inv.items={};
  if(!d.sales)d.sales=[];
  d.products.forEach(function(p){if(p.track===undefined)p.track=p.cat!='comida';if(p.cost===undefined)p.cost=0;if(p.stock===undefined)p.stock=0});
  if((d.v||0)<4){
    var have={};d.products.forEach(function(p){have[p.name.toLowerCase()]=1});
    BASE.forEach(function(p){if(p[1]!='licor'&&p[1]!='extra')return;if(have[p[0].toLowerCase()])return;var np=mkP(p,uid());d.products.push(np);if(np.track&&d.inv.open)d.inv.items[np.id]={start:np.stock,in:0,real:''}});
  }
  var names={};d.tables.forEach(function(t){names[t.name.toLowerCase()]=1;if(t.client===undefined)t.client=''});
  for(var i=1;i<=NMESAS;i++){if(!tbIn(d,'m'+i)&&!names['mesa '+i])d.tables.push({id:'m'+i,name:'Mesa '+i,client:'',items:[]})}
  var num=function(t){var m=/^m(\d+)$/.exec(t.id);return m?+m[1]:1e6};
  d.tables=d.tables.map(function(t,i){return [t,i]}).sort(function(a,b){return (num(a[0])-num(b[0]))||(a[1]-b[1])}).map(function(x){return x[0]});
  d.v=4;
  return d;
}
function tbIn(d,id){return d.tables.filter(function(t){return t.id==id})[0]}
function load(){
  try{
    var r=localStorage.getItem(K);
    if(r)return migrate(JSON.parse(r));
  }catch(e){}
  return seed();
}
function save(){try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}}
function toast(t){var d=document.createElement('div');d.className='toast';d.setAttribute('role','status');d.textContent=t;document.body.appendChild(d);setTimeout(function(){d.remove()},2200)}
function tb(id){return S.tables.filter(function(t){return t.id==id})[0]}
function pr(id){return S.products.filter(function(p){return p.id==id})[0]}
function tot(t){return t.items.reduce(function(s,l){return s+l.price*l.qty},0)}
function setView(v){view=v;render()}
function rerender(){setTimeout(function(){var a=document.activeElement,id=a&&a.id;render();if(id){var e=document.getElementById(id);if(e&&e!==document.activeElement){e.focus();try{e.select()}catch(x){}}}},0)}
function closeM(){document.getElementById('modal').innerHTML='';tid=null;ck=null;render()}
function sheet(h){document.getElementById('modal').innerHTML='<div class="sheet" onclick="if(event.target==this)closeM()"><div>'+h+'</div></div>'}
function pending(){var n=0;S.tables.forEach(function(t){t.items.forEach(function(l){if(l.kit=='pend')n+=l.qty})});return n}

function render(){
  var h=view=='mesas'?vMesas():view=='cocina'?vCocina():view=='conteo'?vConteo():view=='prod'?vProd():vCaja();
  document.getElementById('app').innerHTML=h;
  var n=pending();
  var tabs=[
    ['mesas','Mesas'],
    ['cocina','Cocina'+(n?' ('+n+')':'')],
    ['conteo','Conteo'],
    ['prod','Productos'],
    ['caja','Caja']
  ];
  document.getElementById('nav').innerHTML=tabs.map(function(t){
    return '<button class="'+(view==t[0]?'on':'')+'" onclick="setView(\''+t[0]+'\')">'+t[1]+'</button>';
  }).join('');
}

function vMesas(){
  var ab=S.tables.filter(function(t){return t.items.length}).length;
  var h='<header><h1>'+esc(S.name)+'</h1><div class="lbl">'+ab+' de '+S.tables.length+' mesas con cuenta abierta</div></header><div class="grid3">';
  S.tables.forEach(function(t){var s=tot(t),n=t.items.reduce(function(a,l){return a+l.qty},0);h+='<button class="card mesa'+(t.items.length?' open':'')+'" onclick="openT(\''+t.id+'\')"><b>'+esc(t.name)+'</b>'+(t.client?'<div class="cli">'+esc(t.client)+'</div>':'')+'<div class="mute sm">'+(t.items.length?n+' art.':'Libre')+'</div>'+(t.items.length?'<div class="amt">'+money(s)+'</div>':'')+'</button>'});
  h+='</div><div class="card" style="margin-top:6px"><label class="f" style="margin-top:0" for="nm">Nueva mesa</label><div class="row"><input id="nm" placeholder="Ej. Terraza"><button class="btn sm" onclick="addMesa()">Agregar</button></div></div>';
  return h;
}
function addMesa(){var v=document.getElementById('nm').value.trim();if(!v)return toast('Escribe el nombre de la mesa');S.tables.push({id:uid(),name:v,client:'',items:[]});save();render()}
function openT(id){tid=id;ck=null;drawT()}
function setCli(v){var t=tb(tid);t.client=v.trim();save();toast(t.client?'Cliente: '+t.client:'Nombre de cliente borrado')}
function setCat(c){cat=c;drawT()}
function drawT(){
  var sf=document.activeElement&&document.activeElement.id=='sq';
  var t=tb(tid),h='<div class="row"><h2>'+esc(t.name)+'</h2><button class="btn sec sm" onclick="closeM()">Cerrar</button></div>';
  h+='<label class="f" style="margin-top:0" for="cl">Nombre del cliente</label><input id="cl" placeholder="Ej. Don Carlos" value="'+esc(t.client||'')+'" onchange="setCli(this.value)" style="margin-bottom:12px">';
  var Q=S.products.filter(function(p){return p.cat=='licor'||p.cat=='extra'});
  if(Q.length){
    h+='<div class="lbl" style="margin-bottom:6px">Rápido: medias, tragos y extras</div><div class="chips">'+Q.map(function(p){var out=p.track&&p.stock<=0;return '<button class="chip" '+(out?'disabled':'')+' onclick="add(\''+p.id+'\')">+ '+esc(p.name)+' <span>'+money(p.price)+'</span></button>'}).join('')+'</div>';
  }
  if(!t.items.length)h+='<div class="mute" style="margin-bottom:10px">Cuenta vacía. Agrega lo que pide el cliente.</div>';
  t.items.forEach(function(l){
    h+='<div class="card line"><div class="row"><div style="min-width:0"><b>'+esc(l.name)+'</b><div class="mute">'+money(l.price)+' c/u · '+money(l.price*l.qty)+(l.kit=='pend'?' · <span style="color:var(--warn)">en cocina</span>':l.kit=='listo'?' · <span style="color:var(--ok)">servido</span>':'')+'</div></div><div class="step"><button aria-label="Restar uno de '+esc(l.name)+'" onclick="dec(\''+l.id+'\')">−</button><span>'+l.qty+'</span><button aria-label="Sumar uno de '+esc(l.name)+'" onclick="inc(\''+l.id+'\')">+</button><button class="del" aria-label="Eliminar '+esc(l.name)+'" onclick="delL(\''+l.id+'\')">✕</button></div></div></div>';
  });
  h+='<div class="card row"><span>Subtotal</span><span class="big" style="font-size:28px">'+money(tot(t))+'</span></div>';
  if(t.items.length)h+='<button class="btn ok" onclick="checkout()">Cobrar cuenta</button><div style="height:8px"></div>';
  h+='<h2 style="margin-top:14px">Agregar pedido</h2>'+catSeg(cat,'setCat')+'<input id="sq" placeholder="Buscar producto" value="'+esc(pq)+'" oninput="pq=this.value;drawT()" style="margin-bottom:10px">';
  var L=S.products.filter(function(p){return (cat=='todo'||p.cat==cat)&&p.name.toLowerCase().indexOf(pq.toLowerCase())>-1});
  if(!L.length)h+='<div class="empty">Sin resultados.</div>';
  L.forEach(function(p){var out=p.track&&p.stock<=0;h+='<button class="pick" '+(out?'disabled':'')+' onclick="add(\''+p.id+'\')"><span>'+esc(p.name)+'</span><span><b>'+money(p.price)+'</b>'+(p.track?' <span class="mute">· '+p.stock+'</span>':'')+'</span></button>'});
  if(t.items.length)h+='<div style="margin-top:14px"><button class="btn sec" style="color:var(--bad);border-color:var(--bad)" onclick="cancelT()">Cancelar cuenta</button></div>';
  var sc=document.querySelector('.sheet>div'),top=sc?sc.scrollTop:0;
  sheet(h);
  sc=document.querySelector('.sheet>div');if(sc)sc.scrollTop=top;
  if(sf){var e=document.getElementById('sq');if(e){e.focus();var n=e.value.length;try{e.setSelectionRange(n,n)}catch(x){}}}
}
function add(pid){
  var t=tb(tid),p=pr(pid);if(!p)return;if(p.track&&p.stock<=0)return toast('Sin existencias de '+p.name);
  var kit=p.cat=='comida'?'pend':'',l=t.items.filter(function(x){return x.pid==pid&&x.kit==kit&&x.price==p.price&&x.name==p.name})[0];
  if(l)l.qty++;else t.items.push({id:uid(),pid:pid,name:p.name,cat:p.cat,price:p.price,cost:p.cost,qty:1,kit:kit});
  if(p.track)p.stock--;save();drawT();
}
function line(lid){return tb(tid).items.filter(function(x){return x.id==lid})[0]}
function inc(lid){
  var l=line(lid),p=pr(l.pid);
  if(l.kit=='listo'&&p)return add(l.pid); // otro plato: vuelve a cocina
  if(p&&p.track){if(p.stock<=0)return toast('Sin existencias de '+p.name);p.stock--}
  l.qty++;save();drawT();
}
function dec(lid){var t=tb(tid),l=line(lid),p=pr(l.pid);l.qty--;if(p&&p.track)p.stock++;if(l.qty<=0)t.items=t.items.filter(function(x){return x.id!=lid});save();drawT()}
function delL(lid){
  var t=tb(tid),l=line(lid),p=pr(l.pid);
  if(l.qty>1&&!confirm('¿Eliminar '+l.qty+' × '+l.name+' de la cuenta?'))return;
  if(p&&p.track)p.stock+=l.qty;
  t.items=t.items.filter(function(x){return x.id!=lid});save();drawT();toast('Eliminado: '+l.name);
}
function cancelT(){if(!confirm('¿Cancelar toda la cuenta de esta mesa?'))return;var t=tb(tid);t.items.forEach(function(l){var p=pr(l.pid);if(p&&p.track)p.stock+=l.qty});t.items=[];t.client='';save();closeM();toast('Cuenta cancelada y existencias devueltas')}
function checkout(){var s=tot(tb(tid));ck={tip:true,amt:Math.round(s*10)/100,method:'Efectivo'};drawCk()}
function drawCk(){
  var t=tb(tid),s=tot(t),tip=ck.tip?(+ck.amt||0):0;
  sheet('<div class="row"><h2>Cobrar · '+esc(t.name)+'</h2><button class="btn sec sm" onclick="drawT()">Volver</button></div><div class="card row"><span>Subtotal</span><b>'+money(s)+'</b></div>'+
   '<label class="f">Propina (10% opcional)</label><div class="seg"><button class="'+(ck.tip?'on':'')+'" onclick="ck.tip=true;drawCk()">Con propina</button><button class="'+(!ck.tip?'on':'')+'" onclick="ck.tip=false;drawCk()">Sin propina</button></div>'+
   (ck.tip?'<label class="f" for="ta">Monto de propina (puedes cambiarlo)</label><input id="ta" type="number" inputmode="decimal" min="0" step="0.01" value="'+ck.amt+'" onchange="ck.amt=parseFloat(this.value)||0;drawCk()">':'')+
   '<label class="f">Forma de pago</label><div class="seg">'+['Efectivo','Tarjeta','Transferencia'].map(function(m){return '<button class="'+(ck.method==m?'on':'')+'" onclick="ck.method=\''+m+'\';drawCk()">'+m+'</button>'}).join('')+'</div>'+
   '<div class="card row" style="margin-top:16px"><span>Total a cobrar</span><span class="big" style="font-size:30px">'+money(s+tip)+'</span></div><button class="btn ok" onclick="pay()">Confirmar cobro</button>');
}
function pay(){
  var t=tb(tid),s=tot(t),tip=ck.tip?(+ck.amt||0):0;
  var sale={id:uid(),date:today(),time:hora(),table:t.name,client:t.client||'',items:t.items.map(function(l){return {name:l.name,cat:l.cat||(pr(l.pid)||{}).cat||'',price:l.price,cost:l.cost,qty:l.qty}}),sub:s,tip:tip,total:s+tip,method:ck.method,profit:t.items.reduce(function(a,l){return a+(l.price-l.cost)*l.qty},0)};
  S.sales.push(sale);t.items=[];t.client='';save();tid=null;ck=null;ticket(sale);
}
function ticket(s){
  var h='<div class="ticket"><div style="text-align:center"><b>'+esc(S.name)+'</b><br>'+fdate(s.date)+' '+esc(s.time)+'<br>'+esc(s.table)+(s.client?' · '+esc(s.client):'')+'</div><hr>'+
   s.items.map(function(l){return '<div class="t"><span>'+l.qty+' × '+esc(l.name)+'</span><span>'+money(l.qty*l.price)+'</span></div>'}).join('')+'<hr><div class="t"><span>Subtotal</span><span>'+money(s.sub)+'</span></div>'+
   (s.tip>0?'<div class="t"><span>Propina</span><span>'+money(s.tip)+'</span></div>':'')+'<div class="t"><b>TOTAL</b><b>'+money(s.total)+'</b></div><div class="t"><span>Pago</span><span>'+esc(s.method)+'</span></div><hr><div style="text-align:center">¡Gracias por su visita!</div></div>'+
   '<div class="noprint"><p class="mute" style="text-align:center">Para imprimir o guardar PDF usa Imprimir en tu navegador.</p><button class="btn" style="margin-bottom:8px" onclick="window.print()">Imprimir ticket</button><button class="btn sec" onclick="closeM()">Listo</button></div>';
  sheet(h);render();
}
function vCocina(){
  var h='<header><h1>Cocina</h1><div class="lbl">Platos pendientes por preparar</div></header>',n=0;
  S.tables.forEach(function(t){t.items.forEach(function(l){if(l.kit=='pend'){n++;h+='<div class="card row"><div><b>'+l.qty+' × '+esc(l.name)+'</b><div class="mute">'+esc(t.name)+'</div></div><button class="btn ok sm" onclick="listo(\''+t.id+'\',\''+l.id+'\')">Servido</button></div>'}})});
  if(!n)h+='<div class="empty">No hay pedidos pendientes en cocina.</div>';
  return h;
}
function listo(tid2,lid){var l=tb(tid2).items.filter(function(x){return x.id==lid})[0];var o=tb(tid2).items.filter(function(x){return x.pid==l.pid&&x.kit=='listo'&&x.price==l.price&&x.name==l.name})[0];if(o){o.qty+=l.qty;tb(tid2).items=tb(tid2).items.filter(function(x){return x.id!=lid})}else l.kit='listo';save();render()}

/* ==================== CONTEO FÍSICO: ARRANQUE Y CIERRE ==================== */
function vConteo(){
  var tracked=S.products.filter(function(p){return p.track});
  var h='<header><h1>Conteo físico</h1><div class="lbl">'+(S.inv.open?'Turno abierto desde '+esc(S.inv.openedAt):'Arranque de inventario pendiente')+'</div></header>';

  if(!S.inv.open){
    h+='<div class="card" style="background:var(--acc-soft);border-color:var(--acc)"><b>1. Arranque del turno</b><div class="mute">Confirma o corrige cuántas unidades físicas hay en barra/frío antes de empezar a vender.</div></div>';
    tracked.forEach(function(p){
      h+='<div class="card row"><div><b>'+esc(p.name)+'</b><div class="mute">Stock actual en sistema: '+p.stock+'</div></div><input id="ar_'+p.id+'" type="number" inputmode="numeric" min="0" value="'+p.stock+'" style="width:90px;text-align:center;font-weight:700" aria-label="Arranque de '+esc(p.name)+'"></div>';
    });
    h+='<button class="btn ok" style="margin-top:6px" onclick="iniciarArranque()">Guardar Arranque e Iniciar Turno</button>';
  } else {
    h+='<div class="card" style="background:var(--ok-soft);border-color:var(--ok)"><b>Turno en curso</b><div class="mute">Al finalizar, ingresa el conteo físico real de cada producto para ver sobrantes o faltantes.</div></div>';
    var difTotal=0;
    tracked.forEach(function(p){
      var rec=S.inv.items[p.id]||{start:p.stock,in:0,real:''};
      var vendido=(rec.start+rec.in)-p.stock;
      var hasReal=(rec.real!==''&&rec.real!==null&&rec.real!==undefined);
      var realVal=hasReal?parseInt(rec.real,10):null;
      var diff=hasReal?(realVal-p.stock):null;
      if(diff!==null)difTotal+=diff*p.cost;
      var badge=diff===null?'<span class="pill p-acc">Sin contar</span>':diff===0?'<span class="pill p-ok">Cuadrado (0)</span>':diff<0?'<span class="pill p-bad">Falta '+Math.abs(diff)+' ('+money(diff*p.cost)+')</span>':'<span class="pill p-warn">Sobra +'+diff+' ('+money(diff*p.cost)+')</span>';
      h+='<div class="card"><div class="row"><b>'+esc(p.name)+'</b>'+badge+'</div>'+
        '<div class="inv-grid"><div class="inv-box"><span>Arranque</span><b>'+rec.start+'</b></div><div class="inv-box"><span>Entradas</span><b>'+rec.in+'</b></div><div class="inv-box"><span>Vendido</span><b>'+vendido+'</b></div><div class="inv-box"><span>Teórico</span><b>'+p.stock+'</b></div></div>'+
        '<div class="row" style="margin-top:10px"><span class="mute">Conteo físico real:</span><input type="number" inputmode="numeric" min="0" placeholder="Ej. '+p.stock+'" value="'+(hasReal?realVal:'')+'" id="re_'+p.id+'" aria-label="Conteo real de '+esc(p.name)+'" style="width:100px;text-align:center;font-weight:700" onchange="setReal(\''+p.id+'\',this.value)"></div></div>';
    });
    h+='<div class="card row"><span>Balance de diferencias (al costo)</span><b style="color:'+(difTotal<0?'var(--bad)':difTotal>0?'var(--warn)':'var(--ok)')+'">'+money(difTotal)+'</b></div>';
    h+='<button class="btn" style="margin-bottom:8px" onclick="cerrarInventario()">Cerrar Inventario y Ajustar Stock</button>';
    h+='<button class="btn sec" onclick="cancelarArranque()">Cancelar arranque</button>';
  }

  if(S.inv.history&&S.inv.history.length){
    h+='<h2 style="margin-top:20px">Últimos cierres</h2>';
    S.inv.history.slice().reverse().slice(0,5).forEach(function(c){
      h+='<div class="mv"><div class="row"><b>'+fdate(c.date)+' · '+esc(c.time)+'</b><span class="pill '+(c.diffCost<0?'p-bad':c.diffCost>0?'p-warn':'p-ok')+'">'+money(c.diffCost)+'</span></div><div class="mute">'+c.items.length+' productos contados · '+c.descuadres+' con diferencia</div></div>';
    });
  }
  return h;
}

function iniciarArranque(){
  var items={};
  S.products.filter(function(p){return p.track}).forEach(function(p){
    var el=document.getElementById('ar_'+p.id);
    var v=el?parseInt(el.value,10):p.stock;
    if(isNaN(v)||v<0)v=0;
    p.stock=v;
    items[p.id]={start:v,in:0,real:''};
  });
  S.inv.open=true;
  S.inv.openedAt=fdate(today())+' '+hora();
  S.inv.items=items;
  save();
  toast('Arranque guardado. ¡Buen turno!');
  render();
}

function setReal(pid,val){
  if(!S.inv.items[pid])return;
  S.inv.items[pid].real=val===''?'':Math.max(0,parseInt(val,10)||0);
  save();
  rerender();
}

function cerrarInventario(){
  var tracked=S.products.filter(function(p){return p.track});
  var sin=tracked.filter(function(p){var r=S.inv.items[p.id];return !r||r.real===''||r.real===null||r.real===undefined}).length;
  if(sin&&!confirm(sin+' producto(s) sin contar. Se tomará el stock teórico como conteo real. ¿Cerrar inventario?'))return;
  var summary=[],diffCost=0,descuadres=0;
  tracked.forEach(function(p){
    var rec=S.inv.items[p.id]||{start:p.stock,in:0,real:''};
    var hasReal=(rec.real!==''&&rec.real!==null&&rec.real!==undefined);
    var realVal=hasReal?parseInt(rec.real,10):p.stock;
    var diff=realVal-p.stock;
    if(diff!==0){descuadres++;diffCost+=diff*p.cost;}
    summary.push({name:p.name,start:rec.start,in:rec.in,teorico:p.stock,real:realVal,diff:diff});
    p.stock=realVal;
  });
  if(!S.inv.history)S.inv.history=[];
  S.inv.history.push({date:today(),time:hora(),diffCost:diffCost,descuadres:descuadres,items:summary});
  S.inv.open=false;
  S.inv.openedAt='';
  S.inv.items={};
  save();
  toast('Inventario cerrado y stock ajustado');
  render();
}

function cancelarArranque(){
  if(!confirm('¿Cancelar el arranque? Se perderán los conteos de este turno.'))return;
  S.inv.open=false;
  S.inv.openedAt='';
  S.inv.items={};
  save();
  toast('Arranque cancelado');
  render();
}
/* ======================================================================== */

function setPcat(c){pcat=c;render()}
function psIn(v){pq2=v;render();var e=document.getElementById('ps');if(e){e.focus();var n=e.value.length;try{e.setSelectionRange(n,n)}catch(x){}}}
function vProd(){
  var h='<header><h1>Productos</h1><div class="lbl">Menú, presentaciones, extras, precios y existencias</div></header>'+
   '<button class="btn" style="margin-bottom:12px" onclick="editP()">+ Nuevo producto, presentación o extra</button>'+
   catSeg(pcat,'setPcat')+'<input id="ps" placeholder="Buscar producto" value="'+esc(pq2)+'" oninput="psIn(this.value)" style="margin-bottom:10px">';
  var L=S.products.filter(function(p){return (pcat=='todo'||p.cat==pcat)&&p.name.toLowerCase().indexOf(pq2.toLowerCase())>-1});
  if(!L.length)h+='<div class="empty">No hay productos en esta categoría.</div>';
  L.forEach(function(p){
    h+='<div class="card"><div class="row"><div style="min-width:0"><b>'+esc(p.name)+'</b><div class="mute sm">'+catName(p.cat)+'</div></div>'+(p.track?'<span class="pill '+(p.stock<=0?'p-bad':p.stock<=6?'p-warn':'p-ok')+'">'+p.stock+' en stock</span>':p.cat=='comida'?'<span class="pill p-acc">Cocina</span>':'<span class="pill p-acc">Sin inventario</span>')+'</div>'+
     '<div class="row" style="margin-top:10px;flex-wrap:wrap"><span class="mute">Precio</span><input id="pp_'+p.id+'" type="number" inputmode="decimal" min="0" step="0.5" value="'+p.price+'" style="width:90px" onchange="setF(\''+p.id+'\',\'price\',this.value)" aria-label="Precio de '+esc(p.name)+'">'+
     (p.track?'<input id="en_'+p.id+'" type="number" inputmode="numeric" min="1" placeholder="Cant." style="flex:1 1 70px" aria-label="Cantidad que entra de '+esc(p.name)+'"><button class="btn sm" onclick="entrada(\''+p.id+'\')">Entrada</button>':'<span style="flex:1"></span>')+
     '<button class="btn sec sm" onclick="editP(\''+p.id+'\')">Editar</button></div></div>';
  });
  return h;
}
function setF(id,f,v){v=parseFloat(v);if(v>=0){pr(id)[f]=v;save();toast('Actualizado')}rerender()}
function entrada(id){
  var n=parseInt(document.getElementById('en_'+id).value,10);
  if(!(n>0))return toast('Escribe una cantidad mayor a 0');
  pr(id).stock+=n;
  if(S.inv&&S.inv.open&&S.inv.items[id]){S.inv.items[id].in+=n;}
  save();toast('Entraron '+n+' unidades');render();
}
function catDef(c){var e=document.getElementById('e_t');if(e)e.checked=(c=='bebida'||c=='cigarro')}
function editP(id){
  var p=id?pr(id):{name:'',cat:pcat!='todo'?pcat:'bebida',price:'',cost:'',stock:'',track:null};
  if(p.track===null)p.track=(p.cat=='bebida'||p.cat=='cigarro');
  var lock=id&&p.track&&S.inv.open;
  sheet('<div class="row"><h2>'+(id?'Editar producto':'Nuevo producto')+'</h2><button class="btn sec sm" onclick="closeM()">Cerrar</button></div>'+
   '<label class="f" for="e_n">Nombre</label><input id="e_n" value="'+esc(p.name)+'" placeholder="Ej. Media servida Flor de Caña 7 años">'+
   '<label class="f" for="e_c">Categoría</label><select id="e_c" onchange="catDef(this.value)">'+CATS.map(function(c){return '<option value="'+c[0]+'"'+(p.cat==c[0]?' selected':'')+'>'+c[1]+'</option>'}).join('')+'</select>'+
   '<div class="grid"><div><label class="f" for="e_p">Precio de venta (C$)</label><input id="e_p" type="number" inputmode="decimal" min="0" step="0.5" value="'+p.price+'"></div><div><label class="f" for="e_co">Costo (C$, opcional)</label><input id="e_co" type="number" inputmode="decimal" min="0" step="0.5" value="'+p.cost+'"></div></div>'+
   '<label class="ck"><input type="checkbox" id="e_t"'+(p.track?' checked':'')+(lock?' disabled':'')+'> Controlar existencias (aparece en Conteo)</label>'+
   '<label class="f" for="e_s" style="margin-top:0">Existencia'+(id?'':' inicial')+'</label><input id="e_s" type="number" inputmode="numeric" min="0" value="'+(p.stock===''?'':p.stock)+'"'+(lock?' disabled':'')+'>'+
   (lock?'<div class="mute sm" style="margin-top:4px">Hay un turno de conteo abierto: ajusta la existencia con Entrada o en Conteo.</div>':'<div class="mute sm" style="margin-top:4px">Solo cuenta si controla existencias. La comida va a cocina.</div>')+
   '<div style="margin-top:16px"><button class="btn" onclick="saveP('+(id?'\''+id+'\'':'')+')">Guardar</button></div>'+
   (id?'<div style="margin-top:8px"><button class="btn sec" style="color:var(--bad);border-color:var(--bad)" onclick="delP(\''+id+'\')">Eliminar producto</button></div>':''));
  if(!id){var e=document.getElementById('e_n');if(e)e.focus()}
}
function saveP(id){
  var n=document.getElementById('e_n').value.trim(),c=document.getElementById('e_c').value,
      pv=parseFloat(document.getElementById('e_p').value),co=parseFloat(document.getElementById('e_co').value)||0,
      tr=document.getElementById('e_t').checked,se=document.getElementById('e_s'),st=Math.max(0,parseInt(se.value,10)||0);
  if(!n)return toast('Escribe el nombre');
  if(!(pv>=0))return toast('Escribe un precio válido');
  if(co<0)co=0;
  var dup=S.products.filter(function(p){return p.id!=id&&p.name.toLowerCase()==n.toLowerCase()})[0];
  if(dup)return toast('Ya existe un producto con ese nombre');
  var p;
  if(id){
    p=pr(id);var was=p.track;
    p.name=n;p.cat=c;p.price=pv;p.cost=co;
    if(!se.disabled){p.track=tr;p.stock=tr?st:0}
    if(S.inv.open){if(p.track&&!was)S.inv.items[id]={start:p.stock,in:0,real:''};if(!p.track&&was)delete S.inv.items[id]}
  }else{
    p={id:uid(),name:n,cat:c,price:pv,cost:co,stock:tr?st:0,track:tr};
    S.products.push(p);
    if(p.track&&S.inv.open)S.inv.items[p.id]={start:p.stock,in:0,real:''};
  }
  save();closeM();toast(id?'Producto actualizado':'Producto agregado');
}
function delP(id){
  var p=pr(id),enUso=S.tables.some(function(t){return t.items.some(function(l){return l.pid==id})});
  if(!confirm('¿Eliminar "'+p.name+'" del menú?'+(enUso?' Está en cuentas abiertas: esas líneas se quedan en la cuenta.':'')))return;
  S.products=S.products.filter(function(x){return x.id!=id});
  if(S.inv.items)delete S.inv.items[id];
  save();closeM();toast('Producto eliminado');
}
function vCaja(){
  var d=today(),L=S.sales.filter(function(s){return s.date==d}),v=0,tp=0,g=0,m={Efectivo:0,Tarjeta:0,Transferencia:0},bc={};
  L.forEach(function(s){v+=s.sub;tp+=s.tip;g+=s.profit;m[s.method]=(m[s.method]||0)+s.total;
    s.items.forEach(function(it){var c=it.cat||(S.products.filter(function(p){return p.name==it.name})[0]||{}).cat||'otros';
      var b=bc[c]||(bc[c]={qty:0,amt:0,it:{}});b.qty+=it.qty;b.amt+=it.qty*it.price;
      var x=b.it[it.name]||(b.it[it.name]={qty:0,amt:0});x.qty+=it.qty;x.amt+=it.qty*it.price})});
  var h='<header><div class="lbl">Ventas de hoy (sin propina)</div><div class="big">'+money(v)+'</div><div style="margin-top:10px;display:flex;gap:8px;flex-wrap:wrap"><span class="pill p-ok">Ganancia '+money(g)+'</span><span class="pill p-acc">Propinas '+money(tp)+'</span><span class="pill p-warn">'+L.length+' cuentas</span></div></header>'+
   '<div class="card"><b>Cobrado por forma de pago</b><div class="row mute" style="margin-top:8px"><span>Efectivo (en caja)</span><b style="color:var(--ink)">'+money(m.Efectivo)+'</b></div><div class="row mute"><span>Tarjeta</span><span>'+money(m.Tarjeta)+'</span></div><div class="row mute"><span>Transferencia</span><span>'+money(m.Transferencia)+'</span></div></div>';
  var keys=CATS.map(function(c){return c[0]}).concat(['otros']).filter(function(k){return bc[k]});
  if(keys.length){
    h+='<div class="card"><b>Vendido hoy por categoría</b>';
    keys.forEach(function(k){var b=bc[k];
      h+='<details class="cat"'+(k=='licor'||k=='extra'?' open':'')+'><summary class="row"><span>'+catName(k)+' <span class="mute">· '+b.qty+'</span></span><b>'+money(b.amt)+'</b></summary>'+
       Object.keys(b.it).map(function(n){return '<div class="row mute sm"><span>'+b.it[n].qty+' × '+esc(n)+'</span><span>'+money(b.it[n].amt)+'</span></div>'}).join('')+'</details>';
    });
    h+='</div>';
  }
  h+='<h2 style="margin-top:16px">Cuentas de hoy</h2>';
  if(!L.length)h+='<div class="empty">Aún no hay cuentas cobradas hoy.</div>';
  L.slice().reverse().forEach(function(s){h+='<div class="mv"><div class="row"><span>'+esc(s.time)+' · '+esc(s.table)+(s.client?' · '+esc(s.client):'')+'</span><b>'+money(s.total)+'</b></div><div class="mute">'+esc(s.method)+(s.tip>0?' · propina '+money(s.tip):'')+' <a href="#" onclick="verT(\''+s.id+'\');return false" style="color:var(--acc)">Ver recibo</a></div></div>'});
  h+='<div class="card" style="margin-top:16px"><label class="f" style="margin-top:0" for="bn">Nombre del bar (sale en el recibo)</label><input id="bn" value="'+esc(S.name)+'" onchange="S.name=this.value.trim()||\'Atayu\\\'s Beer House\';save();render()"></div>';
  return h;
}
function verT(id){ticket(S.sales.filter(function(s){return s.id==id})[0])}
S=load();save();render();
if('serviceWorker' in navigator&&location.protocol!='file:'){window.addEventListener('load',function(){navigator.serviceWorker.register('/sw.js').catch(function(){})})}
</script>
</body>
</html>
<script async src="/.netlify/scripts/ar" data-netlify-deploy-id="6b27fc9226d37afe641ee764" data-netlify-site-id="2920092e-b337-413b-970d-3dc041d7756b" data-agent-runner-id="6b27fac43e12be243304c7df"></script>
<script async src="/.netlify/scripts/hud?variant=owner-private" data-nf-variant="owner-private" data-netlify-site-id="2920092e-b337-413b-970d-3dc041d7756b" data-app-host="app.netlify.com"></script>
