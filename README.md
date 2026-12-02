[Uploading index (1).html…]()
# -polinas-.github.io
A system for small bakeries that helps forecast demand, plan baking schedules, and monitor waste.
<!doctype html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ShelfLife — управление производством пекарни</title>
<style>
:root{--bg:#faf7f2;--card:#fff;--ink:#1b2a41;--mut:#6b7686;--line:#e6dfd2;--navy:#1f3a5f;--btn:#1f3a5f;--btnink:#fff;--sand:#c9a96a;--bad:#b3402f;--warn:#b57a10;--ok:#2f7d5b;--soft:#f3ecdc;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#111a26;--card:#18243a;--ink:#eef1f6;--mut:#9aa6b8;--line:#2b3a52;--navy:#8fb3e8;--btn:#8fb3e8;--btnink:#10213a;--sand:#d8bd84;--bad:#ef8a78;--warn:#e3b04f;--ok:#6fcba0;--soft:#1f2d46}}
:root[data-theme=dark]{--bg:#111a26;--card:#18243a;--ink:#eef1f6;--mut:#9aa6b8;--line:#2b3a52;--navy:#8fb3e8;--btn:#8fb3e8;--btnink:#10213a;--sand:#d8bd84;--bad:#ef8a78;--warn:#e3b04f;--ok:#6fcba0;--soft:#1f2d46}
html,body{height:100%}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.app{display:grid;grid-template-columns:220px 1fr;min-height:100%}
aside{background:var(--card);border-right:1px solid var(--line);padding:18px 12px;position:sticky;top:0;height:100vh;overflow:auto}
.logo{font-weight:700;font-size:20px;color:var(--navy);padding:4px 10px 16px}.logo span{color:var(--sand)}
aside button{display:block;width:100%;text-align:left;background:none;border:0;color:var(--ink);padding:10px 12px;border-radius:8px;font:inherit;cursor:pointer;margin-bottom:2px}
aside button.on{background:var(--soft);font-weight:600;color:var(--navy)}
main{padding:22px clamp(14px,3vw,34px);max-width:1200px;width:100%}
h1{font-size:22px;margin:0 0 4px}h2{font-size:16px;margin:0 0 10px}
.mut{color:var(--mut);font-size:13px}
.top{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:10px;margin-bottom:16px}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));margin-bottom:14px}
.k,.c{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px}
.c{margin-bottom:14px}.two{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}.two .c{margin:0}
.kt{font-size:12px;color:var(--mut)}.kv{font-size:26px;font-weight:700;color:var(--navy)}.kv.r{color:var(--bad)}.kv.a{color:var(--warn)}.ks{font-size:12px;color:var(--mut)}
.tw{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:560px}
th,td{text-align:left;padding:8px 10px;border-bottom:1px solid var(--line);white-space:nowrap;font-size:14px}th{font-size:12px;color:var(--mut);font-weight:600}
input,select,textarea{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:7px 9px;max-width:100%}
td input[type=number]{width:84px}textarea{width:100%}
.btn{background:var(--btn);color:var(--btnink);border:0;border-radius:8px;padding:8px 14px;font:inherit;font-weight:600;cursor:pointer}
.btn.s{background:var(--soft);color:var(--navy)}.btn.bad{background:var(--bad);color:#fff}
.b{display:inline-block;border-radius:20px;padding:2px 9px;font-size:12px;font-weight:600}
.b.r{background:#f6d9d3;color:#8d2b1c}.b.a{background:#f8e8c5;color:#7a5006}.b.ok{background:#d6eddf;color:#1d5c40}.b.g{background:var(--soft);color:var(--mut)}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:12px}
.ch{width:100%;height:auto}.lg{display:flex;gap:14px;font-size:12px;color:var(--mut);margin-top:4px}.lg i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:5px}
.hb{display:grid;grid-template-columns:110px 1fr 70px;gap:8px;align-items:center;font-size:13px;margin:6px 0}.hb span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.hb i{background:var(--soft);height:10px;border-radius:5px;overflow:hidden}.hb u{display:block;height:100%;background:var(--navy)}.hb b{text-align:right}
.warn{background:#f8e8c5;color:#6b4604;border-radius:10px;padding:10px 14px;margin-bottom:12px;font-size:14px}
.pos{color:var(--ok)}.neg{color:var(--bad)}
#toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--navy);color:var(--btnink);padding:10px 16px;border-radius:10px;opacity:0;transition:.2s;pointer-events:none;z-index:9}#toast.on{opacity:1}
#tour{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(12px + env(safe-area-inset-bottom,0px));width:min(580px,calc(100% - 24px));background:var(--card);border:1px solid var(--navy);border-radius:14px;padding:14px 16px;box-shadow:0 8px 30px rgba(0,0,0,.25);z-index:8}#tour[hidden]{display:none}#tour p{margin:4px 0 10px}body.tr main{padding-bottom:320px}
@media(max-width:800px){.app{display:block}aside{position:sticky;top:0;height:auto;z-index:5;display:flex;overflow-x:auto;padding:8px;border-right:0;border-bottom:1px solid var(--line);padding-top:calc(8px + env(safe-area-inset-top,0px))}.logo{display:none}aside button{width:auto;white-space:nowrap;margin:0 2px}}
</style></head><body>
<div class="app"><aside><div class="logo">Shelf<span>Life</span></div><nav id="nav"></nav></aside><main id="main"></main></div><div id="tour" hidden></div><div id="toast"></div>
<script>
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const iso=d=>{const x=new Date(d);return x.getFullYear()+'-'+String(x.getMonth()+1).padStart(2,'0')+'-'+String(x.getDate()).padStart(2,'0')};
const addD=(s,n)=>{const d=new Date(s+'T12:00:00');d.setDate(d.getDate()+n);return iso(d)};
const TODAY=iso(new Date()),TOM=addD(TODAY,1);
const wd=s=>new Date(s+'T12:00:00').getDay(),DN=['вс','пн','вт','ср','чт','пт','сб'];
const fmtD=s=>s.slice(8)+'.'+s.slice(5,7),fm=n=>Math.round(n).toLocaleString('ru-RU')+' ₽';
const uid=()=>Math.random().toString(36).slice(2,9),nowT=()=>new Date().toTimeString().slice(0,5);
const HOL={'01-01':'Новогодние каникулы','01-02':'Новогодние каникулы','01-03':'Новогодние каникулы','01-04':'Новогодние каникулы','01-05':'Новогодние каникулы','01-06':'Новогодние каникулы','01-07':'Рождество','01-08':'Новогодние каникулы','02-23':'День защитника Отечества','03-08':'Международный женский день','05-01':'Праздник Весны и Труда','05-09':'День Победы','06-12':'День России','11-04':'День народного единства','12-31':'Канун Нового года'};
const spName=d=>(S.sp&&S.sp[d])||(S.hol!==false&&HOL[d.slice(5)])||'';
const RS=[['unsold','Не продалось'],['spoiled','Испортилось'],['damaged','Повреждено'],['error','Ошибка производства']];
let S={products:[],sales:{},batches:[],plans:{},demo:false},P=14,page='dash',SOLD={},ID=TODAY,SA=false,ref=null,lastJson='',armed=null,tt;
const wo=b=>(b.wl||[]).reduce((s,x)=>s+x.q,0),rem=b=>b.qty-(SOLD[b.id]||0)-wo(b),prod=id=>S.products.find(p=>p.id==id);
const days=n=>{const a=[];for(let k=n-1;k>=0;k--)a.push(addD(TODAY,-k));return a};
const sumSales=d=>S.products.reduce((s,p)=>s+(S.sales[d+'|'+p.id]||0),0);
const woList=()=>{const a=[];S.batches.forEach(b=>(b.wl||[]).forEach(w=>{const p=prod(b.pid);if(p)a.push({d:w.d,q:w.q,r:w.r||'unsold',p,b})}));return a};
const woDay=d=>woList().filter(x=>x.d==d).reduce((s,x)=>s+x.q,0),lossDay=d=>woList().filter(x=>x.d==d).reduce((s,x)=>s+x.q*x.p.cost,0);
function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('on');clearTimeout(tt);tt=setTimeout(()=>e.classList.remove('on'),2200)}
function arm(el,fn){if(armed===el){armed=null;fn();return}armed=el;const t=el.textContent;el.textContent='Точно?';el.classList.add('bad');setTimeout(()=>{if(armed===el){armed=null;el.textContent=t;el.classList.remove('bad')}},3000)}
/* --- расчёты --- */
function alloc(){const sold={};S.batches.forEach(b=>sold[b.id]=0);
 S.products.forEach(p=>{const bs=S.batches.filter(b=>b.pid==p.id).sort((a,b)=>a.exp<b.exp?-1:a.exp>b.exp?1:a.made<b.made?-1:1);
  Object.keys(S.sales).filter(k=>k.endsWith('|'+p.id)).map(k=>k.split('|')[0]).sort().forEach(d=>{let q=S.sales[d+'|'+p.id];
   for(const b of bs){if(q<=0)break;if(b.made.slice(0,10)>d||b.exp<d)continue;const t=Math.min(b.qty-sold[b.id],q);if(t>0){sold[b.id]+=t;q-=t}}})});return sold}
function usable(pid,date){return S.batches.filter(b=>b.pid==pid&&b.exp>=date&&rem(b)>0).reduce((s,b)=>s+rem(b),0)}
function fc(pid,date,ign){const ds=[];const sp=!ign&&!!spName(date);for(let k=1;k<=(sp?400:56);k++){const d=addD(date,-k),q=S.sales[d+'|'+pid];if(q!==undefined&&(!!spName(d))==sp)ds.push({d,q,q0:q,so:!!S.so[d+'|'+pid]})}const ok0=ds.filter(x=>!x.so),m0=ok0.length?ok0.reduce((s,x)=>s+x.q,0)/ok0.length:0,nso=ds.filter(x=>x.so).length;ds.forEach(x=>{if(x.so)x.q=Math.max(x.q,m0)});if(sp&&!ds.length){const r=fc(pid,date,1);return r&&{...r,conf:'Низкая',sp:spName(date),fb:1}}
 const same=ds.filter(x=>wd(x.d)==wd(date)).slice(0,4);let f,m,base;if(sp){base=ds.slice(0,4);f=base.reduce((s,x)=>s+x.q,0)/base.length;m='среднее по '+base.length+' прошлым праздничным/особым дням ('+spName(date)+')'}else 
 if(same.length>=2){const w=[4,3,2,1];let s=0,t=0;same.forEach((x,i)=>{s+=x.q*w[i];t+=w[i]});f=s/t;base=same;m='взвешенное среднее по '+same.length+' прошлым дням недели («'+DN[wd(date)]+'»), свежие весят больше'}
 else if(ds.length>=3){base=ds.slice(0,7);f=base.reduce((s,x)=>s+x.q,0)/base.length;m='среднее за последние '+base.length+' дн. (по этому дню недели данных мало)'}
 else return null;
 const mean=base.reduce((s,x)=>s+x.q,0)/base.length,sd=Math.sqrt(base.reduce((s,x)=>s+(x.q-mean)**2,0)/base.length),cv=mean?sd/mean:1;
 const conf=sp?'Низкая':same.length>=4&&cv<.2?'Высокая':same.length>=3&&cv<.35?'Средняя':'Низкая';
 const l7=ds.filter(x=>x.d>=addD(date,-7));
 return{f,m,sd,conf,nso,sp:sp?spName(date):'',recent:l7.length?l7.reduce((s,x)=>s+x.q,0)/l7.length:null,h:ds.slice(0,7).reverse().map(x=>x.q0)}}
function why(p){const f=fc(p.id,TOM),u=usable(p.id,TOM);if(!f)return '«'+esc(p.name)+'»: данных пока недостаточно для прогноза (нужно хотя бы 3 дня продаж), рекомендация не рассчитана.';
 const n=Math.round(f.f),rec=Math.max(0,Math.ceil(f.f)-u),sv=S.plans[TOM+'|'+p.id];
 let t='На завтра прогнозируется '+n+' шт «'+esc(p.name)+'». Рекомендуется приготовить '+rec+' шт. В расчёте учтены: '+f.m+'; пригодные к продаже остатки — '+u+' шт (просроченное не считается).';
 if(f.recent){const ch=(f.f-f.recent)/f.recent*100;if(Math.abs(ch)>=5)t+=' Это на '+Math.abs(ch).toFixed(0)+'% '+(ch>0?'выше':'ниже')+' средних продаж за последнюю неделю.'}
 if(f.sp)t+=f.fb?' Завтра — '+f.sp+': таких дней в истории ещё нет, поэтому прогноз построен как для обычного дня. Спрос, скорее всего, отличается: скорректируйте план вручную и укажите причину.':' Завтра — '+f.sp+': прогноз построен только по прошлым праздничным/особым дням, обычные дни не использовались.';if(f.nso)t+=' В выборке '+f.nso+' дн. с нехваткой товара: спрос в эти дни оценён не ниже среднего, а не по фактическим продажам.';
 if(sv&&sv.why)t+=' Ваш план: '+sv.plan+' шт, причина изменения: '+esc(sv.why)+'.';return t}
function lostRev(a,z){let t=0,n=0;S.products.forEach(p=>{for(let d=a;d<=z;d=addD(d,1)){if(!S.so[d+'|'+p.id])continue;n++;const o=[];for(let k=1;k<=28;k++){const e=addD(d,-k),q=S.sales[e+'|'+p.id];if(q!==undefined&&!S.so[e+'|'+p.id]&&wd(e)==wd(d))o.push(q)}if(o.length){const m=o.reduce((s,x)=>s+x,0)/o.length;t+=Math.max(0,m-(S.sales[d+'|'+p.id]||0))*p.price}}});return{t,n}}
function effect(){const bs=S.batches.filter(b=>prod(b.pid));if(!bs.length)return null;const first=bs.map(b=>b.made.slice(0,10)).sort()[0];if(addD(first,14)>TODAY)return null;
 const win=(a,z)=>{let pr=0,wl=0;bs.forEach(b=>{const d=b.made.slice(0,10);if(d>=a&&d<=z)pr+=b.qty*prod(b.pid).cost});woList().forEach(w=>{if(w.d>=a&&w.d<=z)wl+=w.q*w.p.cost});return{pr,wl}};
 const b0=win(first,addD(first,6)),n0=win(addD(TODAY,-6),TODAY);if(!b0.pr||!n0.pr)return null;const r0=b0.wl/b0.pr,r1=n0.wl/n0.pr;return{r0,r1,save:Math.max(0,(r0-r1)*n0.pr)}}
function pstat(p,a,z){let sold=0;for(let d=a;d<=z;d=addD(d,1))sold+=S.sales[d+'|'+p.id]||0;
 const wu=woList().filter(x=>x.p.id==p.id&&x.d>=a&&x.d<=z).reduce((s,x)=>s+x.q,0),rev=sold*p.price,gp=rev-sold*p.cost;return{sold,wu,rev,gp,loss:wu*p.cost}}
/* --- хранение --- */
function save(){lastJson=JSON.stringify(S);try{localStorage.setItem('sl',lastJson)}catch(e){}
 if(ref){clearTimeout(save.t);save.t=setTimeout(()=>ref.set({json:lastJson}).catch(()=>toast('Нет прав на запись в общую базу')),400)}}
function commit(){save();render()}
async function init(){try{const l=localStorage.getItem('sl');if(l){S=JSON.parse(l);lastJson=l}}catch(e){}
 render();try{if(!localStorage.getItem('sl_tour'))tour(0)}catch(e){}let db=null;try{db=await claude.use('db')}catch(e){}
 if(db){ref=db.doc('app/state');ref.onSnapshot(sn=>{if(sn.exists){const j=sn.data().json;if(j&&j!==lastJson){try{S=JSON.parse(j);lastJson=j;render()}catch(e){}}}else if(S.products.length){save()}else{seed();commit()}},()=>{})}
 else if(!S.products.length&&!localStorage.getItem('sl')){seed();commit()}}
function seed(){const R=[['Круассан',110,38,1],['Багет',90,28,2],['Булочка с корицей',95,30,1],['Чиабатта',120,40,2],['Эклер',140,55,2],['Хлеб ржаной',130,45,3]];
 S={products:R.map((p,i)=>({id:'d'+i,name:p[0],price:p[1],cost:p[2],shelf:p[3]})),sales:{},batches:[],plans:{},so:{},demo:true};
 let r=7;const rnd=()=>(r=r*16807%2147483647)/2147483647,base=[48,36,40,22,18,26],wf=[1.15,.85,.9,.9,.95,1.1,1.3];
 for(let k=28;k>=0;k--){const d=addD(TODAY,-k);S.products.forEach((p,i)=>{const v=base[i]*wf[wd(d)];if(k>0)S.sales[d+'|'+p.id]=Math.round(v*(.85+.3*rnd()));
  S.batches.push({id:uid(),pid:p.id,made:d+'T06:30',qty:Math.round(v*1.12),exp:addD(d,p.shelf-1),wl:[]})})}
 SOLD=alloc();S.batches.forEach(b=>{const r=b.qty-SOLD[b.id];if(b.exp<TODAY&&r>0)b.wl=[{d:addD(b.exp,1),q:r,r:'unsold'}]})}
/* --- компоненты --- */
function tbl(h,rows){return '<div class="tw"><table><thead><tr>'+h.map(x=>'<th>'+x+'</th>').join('')+'</tr></thead><tbody>'+rows.map(r=>'<tr>'+r.map(c=>'<td>'+c+'</td>').join('')+'</tr>').join('')+'</tbody></table></div>'}
const card=(t,v,s,c)=>`<div class="k"><div class="kt">${t}</div><div class="kv ${c||''}">${v}</div><div class="ks">${s||''}</div></div>`;
const bdg=(t,c)=>`<span class="b ${c}">${t}</span>`;
const perSel=()=>`<label class="mut">Период: <select onchange="P=+this.value;render()">${[7,14,30,60].map(n=>`<option value="${n}" ${n==P?'selected':''}>${n} дн.</option>`).join('')}</select></label>`;
const lg=a=>'<div class="lg">'+a.map(x=>`<span><i style="background:${x[1]}"></i>${x[0]}</span>`).join('')+'</div>';
function axis(lb,x,h){let s='';lb.forEach((l,i)=>{if(lb.length<=14||i%Math.ceil(lb.length/10)==0)s+=`<text x="${x(i)}" y="${h+16}" font-size="10" text-anchor="middle" fill="var(--mut)">${fmtD(l)}</text>`});return s}
function bars(lb,ser,col,h=150){const W=600,m=28,n=lb.length,gw=(W-m)/n,bw=Math.max(2,gw/(ser.length+1)),mx=Math.max(1,...ser.flat());
 let s=`<svg viewBox="0 0 ${W} ${h+22}" class="ch"><text x="0" y="10" font-size="10" fill="var(--mut)">${Math.round(mx)}</text>`;
 ser.forEach((a,si)=>a.forEach((v,i)=>{const bh=v/mx*h;s+=`<rect x="${m+i*gw+si*bw+bw/2}" y="${h-bh+4}" width="${bw}" height="${bh}" fill="${col[si]}" rx="1"/>`}));
 return s+axis(lb,i=>m+i*gw+gw/2,h)+'</svg>'}
function line(lb,ser,col,h=150){const W=600,m=28,n=lb.length,mx=Math.max(1,...ser.flat()),x=i=>m+(n>1?i*(W-m-6)/(n-1):0),y=v=>h-v/mx*h+4;
 let s=`<svg viewBox="0 0 ${W} ${h+22}" class="ch"><text x="0" y="10" font-size="10" fill="var(--mut)">${Math.round(mx)}</text>`;
 ser.forEach((a,si)=>s+=`<polyline fill="none" stroke="${col[si]}" stroke-width="2" points="${a.map((v,i)=>x(i)+','+y(v)).join(' ')}"/>`);return s+axis(lb,x,h)+'</svg>'}
const hbar=(a,f)=>{const m=Math.max(1,...a.map(x=>x.v));return a.length?a.map(x=>`<div class="hb"><span>${esc(x.n)}</span><i><u style="width:${x.v/m*100}%"></u></i><b>${f(x.v)}</b></div>`).join(''):'<p class="mut">Нет данных</p>'};
const C1='var(--navy)',C2='var(--bad)',C3='var(--sand)';
const empty=()=>`<div class="c">Пока нет изделий. Добавьте их в разделе «Данные» или загрузите демо-данные.</div>`;
/* --- страницы --- */
function vDash(){if(!S.products.length)return empty();const ds=days(P);let fT=0,rT=0,nf=0,stock=0,soon=0,exp=0;
 S.products.forEach(p=>{const f=fc(p.id,TOM);if(f){fT+=f.f;rT+=Math.max(0,Math.ceil(f.f)-usable(p.id,TOM))}else nf++});
 S.batches.forEach(b=>{const r=rem(b);if(r<=0)return;if(b.exp<TODAY)exp+=r;else{stock+=r;if(b.exp<=TOM)soon+=r}});
 const wl=woList(),inP=wl.filter(x=>x.d>=ds[0]),woP=inP.reduce((s,x)=>s+x.q,0),lossP=inP.reduce((s,x)=>s+x.q*x.p.cost,0);
 const top=S.products.map(p=>({n:p.name,v:pstat(p,ds[0],TODAY).sold})).sort((a,b)=>b.v-a.v).slice(0,5),left=S.products.map(p=>({n:p.name,v:pstat(p,ds[0],TODAY).wu})).filter(x=>x.v>0).sort((a,b)=>b.v-a.v).slice(0,5);
 const noToday=S.products.every(p=>S.sales[TODAY+'|'+p.id]===undefined);
 return `<div class="top"><div><h1>Главная панель</h1><div class="mut">Сегодня ${fmtD(TODAY)}, прогноз на ${DN[wd(TOM)]} ${fmtD(TOM)}</div></div>${perSel()}</div>
 ${spName(TOM)?'<div class="warn">Завтра — '+esc(spName(TOM))+': спрос может заметно отличаться от обычного дня. Проверьте рекомендации и при необходимости измените план.</div>':''}
 ${noToday?'<div class="warn">Продажи за сегодня ещё не внесены — прогноз и остатки пока считаются без них. Раздел «Ввод дня».</div>':''}
 ${nf?`<div class="warn">Для ${nf} изд. недостаточно данных для прогноза (нужно хотя бы 3 дня продаж).</div>`:''}
 <div class="grid">${card('Прогноз продаж на завтра',Math.round(fT)+' шт','сумма по изделиям с прогнозом')}${card('Рекомендуемое производство',rT+' шт','прогноз минус пригодные остатки')}${card('На складе (годно)',stock+' шт','')}${card('Истекает сегодня/завтра',soon+' шт','',soon?'a':'')}${card('Просрочено, не списано',exp+' шт','требуется списание',exp?'r':'')}</div>
 <div class="grid">${card('Списано сегодня',woDay(TODAY)+' шт',fm(lossDay(TODAY))+' (себестоимость)')}${card('Списано за период',woP+' шт','за '+P+' дн.')}${card('Потери за период',fm(lossP),'себестоимость списанного','r')}</div>
 <div class="two"><div class="c"><h2>Продажи и списания по дням</h2>${bars(ds,[ds.map(sumSales),ds.map(woDay)],[C1,C2])}${lg([['Продано',C1],['Списано',C2]])}</div>
 <div class="c"><h2>Динамика финансовых потерь, ₽</h2>${line(ds,[ds.map(lossDay)],[C2])}</div>
 <div class="c"><h2>Чаще всего продаются</h2>${hbar(top,v=>v+' шт')}</div><div class="c"><h2>Чаще всего остаются непроданными</h2>${hbar(left,v=>v+' шт')}</div></div>`}
function vFc(){if(!S.products.length)return empty();
 const rows=S.products.map(p=>{const f=fc(p.id,TOM);if(!f)return [esc(p.name),'<span class="mut">Недостаточно данных (нужно ≥3 дней продаж)</span>','','','',''];
 const ch=f.recent?(f.f-f.recent)/f.recent*100:0;
 return [esc(p.name),`<b>${Math.round(f.f)} шт</b> <span class="mut">(обычно ${Math.max(0,Math.round(f.f-f.sd))}–${Math.round(f.f+f.sd)})</span>`,f.h.join(' · '),`<span class="${ch>=0?'pos':'neg'}">${ch>=0?'+':''}${ch.toFixed(0)}%</span>`,f.conf,`<span class="mut">${f.m}</span>`]});
 return `<div class="top"><div><h1>Прогноз продаж на ${DN[wd(TOM)]} ${fmtD(TOM)}</h1><div class="mut">Простая прозрачная модель, без «искусственного интеллекта». Уверенность оценивается по разбросу прошлых продаж и не является гарантией.</div></div></div>
 <div class="c">${tbl(['Изделие','Прогноз','Факт последних дней (старые → новые)','Спрос к средним 7 дн.','Уверенность','Метод'],rows)}</div>
 <div class="c"><h2>Почему такие числа</h2>${S.products.map(p=>'<p>'+why(p)+'</p>').join('')}</div>`}
function vPlan(){if(!S.products.length)return empty();let tr=0,tp=0;
 const rows=S.products.map(p=>{const f=fc(p.id,TOM),u=usable(p.id,TOM),rec=f?Math.max(0,Math.ceil(f.f)-u):null,sv=S.plans[TOM+'|'+p.id],val=sv?sv.plan:(rec===null?'':rec);if(rec!==null)tr+=rec;tp+=+val||0;
 return [esc(p.name),f?Math.round(f.f):'—',u,rec===null?'<span class="mut">нет прогноза</span>':'<b>'+rec+'</b>',`<input type=number min=0 class="pl" data-id="${p.id}" data-rec="${rec===null?'':rec}" value="${val}" oninput="pdiff(this)">`,`<span id="df${p.id}"></span>`,`<input class="pw" data-id="${p.id}" placeholder="если план отличается" value="${sv&&sv.why?esc(sv.why):''}">`]});
 setTimeout(()=>document.querySelectorAll('.pl').forEach(pdiff),0);
 return `<div class="top"><div><h1>Производство на ${DN[wd(TOM)]} ${fmtD(TOM)}</h1><div class="mut">Рекомендация = прогноз − остатки, пригодные к продаже завтра. Просроченное в остатки не входит.</div></div><button class="btn" onclick="savePlan()">Сохранить план</button></div>
 <div class="c">${tbl(['Изделие','Прогноз, шт','Пригодные остатки','Рекомендация ShelfLife','Мой план','Разница (план − рекомендация)','Причина изменения'],rows)}<p class="mut">Итого рекомендовано: ${tr} шт · в плане: ${tp} шт. Фактическое производство вносится в «Вводе дня».</p></div>
 <div class="c"><h2>Почему такая рекомендация</h2>${S.products.map(p=>'<p>'+why(p)+'</p>').join('')}</div>`}
function pdiff(i){const r=i.dataset.rec,e=document.getElementById('df'+i.dataset.id);if(r===''||i.value===''){e.textContent='';return}const d=+i.value-+r;e.textContent=(d>0?'+':'')+d+' шт';e.className=d==0?'':d>0?'pos':'neg'}
function savePlan(){let bad=0;const W={};document.querySelectorAll('.pw').forEach(i=>W[i.dataset.id]=i.value.trim());
 document.querySelectorAll('.pl').forEach(i=>{if(i.value==='')return;const r=i.dataset.rec===''?null:+i.dataset.rec,w=W[i.dataset.id];if(r!==null&&+i.value!==r&&!w){bad++;return}S.plans[TOM+'|'+i.dataset.id]={rec:r,plan:+i.value,why:w||''}});
 toast(bad?'Для '+bad+' изд. укажите причину изменения — они не сохранены':'План сохранён');if(bad)save();else commit()}
function vInv(){if(!S.products.length)return empty();const f={};S.products.forEach(p=>{const x=fc(p.id,TOM);f[p.id]=x?Math.ceil(x.f):null});
 const bs=S.batches.filter(b=>prod(b.pid)&&(SA||rem(b)>0)).sort((a,b)=>a.exp<b.exp?-1:a.exp>b.exp?1:a.made<b.made?-1:1);
 const rows=bs.map(b=>{const r=rem(b);let st;if(r<=0)st=bdg('Закрыта','g');else if(b.exp<TODAY)st=bdg('Срок истёк — списать','r');else if(b.exp<=TOM)st=bdg(b.exp==TODAY?'Истекает сегодня':'Истекает завтра','a');else st=bdg('Годна','ok');
 if(r>0&&b.exp>=TODAY&&f[b.pid]!==null&&usable(b.pid,TOM)>f[b.pid])st+=' '+bdg('Остаток больше спроса','a');
 return [esc(pName(b.pid)),b.made.replace('T',' '),fmtD(b.exp),`<input type=number min=0 value="${b.qty}" onchange="setQ('${b.id}',this.value)">`,SOLD[b.id]||0,wo(b),'<b>'+r+'</b>',st,r>0?`<input type=number min=1 max="${r}" value="${r}" id="w${b.id}"> <select id="wr${b.id}">${RS.map(x=>`<option value="${x[0]}">${x[1]}</option>`).join('')}</select> <button class="btn s" onclick="doWO('${b.id}')">Списать</button>`:'',`<button class="btn s" onclick="arm(this,()=>delB('${b.id}'))">×</button>`]});
 return `<div class="top"><div><h1>Остатки и сроки годности</h1><div class="mut">Партии идут по FIFO: продажи сначала списываются с партии с ближайшим сроком.</div></div><label class="mut"><input type=checkbox ${SA?'checked':''} onchange="SA=this.checked;render()"> показывать закрытые партии</label></div>
 <div class="c"><h2>Добавить партию / остаток</h2><div class="row"><select id="bp" onchange="bdef()">${S.products.map(p=>`<option value="${p.id}">${esc(p.name)}</option>`).join('')}</select><input type=number min=1 id="bq" placeholder="Кол-во"><input type="datetime-local" id="bm" value="${TODAY}T${nowT()}"><label class="mut">Годен до <input type=date id="be"></label><button class="btn" onclick="addB()">Добавить</button></div></div>
 <div class="c">${rows.length?tbl(['Изделие','Произведено','Годен до','Кол-во','Продано','Списано','Остаток','Статус','Списание',''],rows):'<p class="mut">Партий с остатком нет.</p>'}</div>`}
const pName=id=>{const p=prod(id);return p?p.name:'—'};
function bdef(){const p=prod($('#bp').value),m=$('#bm').value.slice(0,10)||TODAY;$('#be').value=addD(m,p.shelf-1)}
function addB(){const q=+$('#bq').value,m=$('#bm').value;if(!(q>0)||!m){toast('Укажите количество и время');return}const p=prod($('#bp').value),e=$('#be').value||addD(m.slice(0,10),p.shelf-1);S.batches.push({id:uid(),pid:p.id,made:m,qty:q,exp:e,wl:[]});toast('Партия добавлена');commit()}
function doWO(id){const b=S.batches.find(x=>x.id==id),v=+document.getElementById('w'+id).value,r=rem(b);if(!(v>0)){toast('Введите количество');return}if(v>r){toast('Больше остатка ('+r+')');return}(b.wl=b.wl||[]).push({d:TODAY,q:v,r:document.getElementById('wr'+id).value});toast('Списание записано');commit()}
function setQ(id,v){const b=S.batches.find(x=>x.id==id),min=(SOLD[id]||0)+wo(b);b.qty=Math.max(+v||0,min);if((+v||0)<min)toast('Не меньше уже проданного и списанного ('+min+')');commit()}
function delB(id){S.batches=S.batches.filter(b=>b.id!=id);commit()}
function vFin(){if(!S.products.length)return empty();const ds=days(P),a=ds[0],z=TODAY,pa=addD(a,-P),pz=addD(a,-1);
 const st=S.products.map(p=>({p,...pstat(p,a,z)})),T=st.reduce((t,x)=>({rev:t.rev+x.rev,gp:t.gp+x.gp,loss:t.loss+x.loss,wu:t.wu+x.wu}),{rev:0,gp:0,loss:0,wu:0});
 const prevLoss=S.products.reduce((s,p)=>s+pstat(p,pa,pz).loss,0),dl=prevLoss?(T.loss-prevLoss)/prevLoss*100:null,wk=[1,7,30].map(n=>S.products.reduce((s,p)=>s+pstat(p,addD(TODAY,-(n-1)),TODAY).loss,0));
 const byR=RS.map(x=>({n:x[1],v:woList().filter(w=>w.d>=a&&w.r==x[0]).reduce((s,w)=>s+w.q*w.p.cost,0)})).filter(x=>x.v>0),L=lostRev(a,z);
 const rows=st.map(x=>[esc(x.p.name),fm(x.p.price),fm(x.p.cost),x.sold,fm(x.rev),fm(x.gp),x.wu,'<b>'+fm(x.loss)+'</b>']);
 const byL=[...st].sort((x,y)=>y.loss-x.loss).filter(x=>x.loss>0).slice(0,5).map(x=>({n:x.p.name,v:x.loss})),byP=[...st].sort((x,y)=>y.gp-x.gp);
 return `<div class="top"><div><h1>Финансовые потери</h1><div class="mut">Потери = списано × себестоимость. Это фактические затраты, а не упущенная выручка.</div></div>${perSel()}</div>
 <div class="grid">${card('Потери за период',fm(T.loss),T.wu+' шт списано','r')}${card('Сравнение с предыдущими '+P+' дн.',dl===null?'—':(dl>0?'+':'')+dl.toFixed(0)+'%','было '+fm(prevLoss),dl>0?'r':'')}${card('Выручка',fm(T.rev),'')}${card('Валовая прибыль',fm(T.gp),'выручка − себестоимость проданного')}${card('Прибыль после потерь',fm(T.gp-T.loss),'')}</div>
 <div class="grid">${card('Потери за день',fm(wk[0]),'')}${card('Потери за 7 дней',fm(wk[1]),'')}${card('Потери за 30 дней',fm(wk[2]),'')}${card('Упущенная выручка (оценка)',fm(L.t),L.n+' дн. с нехваткой товара; это оценка, не факт и не потери')}</div>
 <div class="c"><h2>По изделиям</h2>${tbl(['Изделие','Цена','Себестоимость','Продано','Выручка','Валовая прибыль','Списано, шт','Потери'],rows)}</div>
 <div class="two"><div class="c"><h2>Потери по дням, ₽</h2>${line(ds,[ds.map(lossDay)],[C2])}</div><div class="c"><h2>Наибольшие потери</h2>${hbar(byL,fm)}</div>
 <div class="c"><h2>Потери по причинам списания</h2>${hbar(byR,fm)}</div><div class="c"><h2>Самые прибыльные</h2>${hbar(byP.slice(0,3).map(x=>({n:x.p.name,v:Math.max(0,x.gp)})),fm)}</div><div class="c"><h2>Наименее прибыльные</h2>${hbar(byP.slice(-3).reverse().map(x=>({n:x.p.name,v:Math.max(0,x.gp)})),fm)}</div></div>
 <p class="mut">Упущенные продажи из-за отсутствия товара здесь не считаются: для этого нужно фиксировать момент, когда товар закончился. Это возможное расширение после пилота.</p>`}
function vInp(){if(!S.products.length)return empty();
 const rows=S.products.map(p=>{const q=S.sales[ID+'|'+p.id],mk=S.batches.filter(b=>b.pid==p.id&&b.made.slice(0,10)==ID).reduce((s,b)=>s+b.qty,0);
 return [esc(p.name),`<input type=number min=0 class="si" data-id="${p.id}" value="${q===undefined?'':q}">`,mk,`<input type=number min=0 class="pi" data-id="${p.id}" placeholder="0">`,fmtD(addD(ID,p.shelf-1)),`<label><input type=checkbox class="so" data-id="${p.id}" ${S.so[ID+'|'+p.id]?'checked':''}> закончилось</label>`]});
 return `<div class="top"><div><h1>Ввод дня</h1><div class="mut">Продажи за день перезаписываются; произведённое количество создаёт новую партию.</div></div><label class="mut">Дата <input type=date value="${ID}" onchange="ID=this.value||TODAY;render()"></label></div>
 <div class="c">${tbl(['Изделие','Продано за день, шт','Уже произведено в этот день','Новая партия, шт','Срок годности партии','Закончилось раньше закрытия?'],rows)}<p><button class="btn" onclick="saveDay()">Сохранить день</button></p></div>`}
function saveDay(){document.querySelectorAll('.so').forEach(i=>{const k=ID+'|'+i.dataset.id;if(i.checked)S.so[k]=1;else delete S.so[k]});document.querySelectorAll('.si').forEach(i=>{if(i.value!=='')S.sales[ID+'|'+i.dataset.id]=Math.max(0,Math.round(+i.value))});
 document.querySelectorAll('.pi').forEach(i=>{const q=+i.value,p=prod(i.dataset.id);if(q>0)S.batches.push({id:uid(),pid:p.id,made:ID+'T'+(ID==TODAY?nowT():'06:00'),qty:q,exp:addD(ID,p.shelf-1),wl:[]})});toast('День сохранён');commit()}
function vRes(){if(!S.products.length)return empty();const EF=effect(),ds=days(Math.max(P,14));let A=0,E=0,B=0,pp={};const dayF=[],dayA=[];
 ds.forEach(d=>{let f1=0,a1=0;S.products.forEach(p=>{const a=S.sales[d+'|'+p.id];if(a===undefined)return;const f=fc(p.id,d);if(!f)return;f1+=f.f;a1+=a;A+=a;E+=Math.abs(f.f-a);B+=f.f-a;const x=pp[p.id]||(pp[p.id]={n:0,a:0,e:0,b:0});x.n++;x.a+=a;x.e+=Math.abs(f.f-a);x.b+=f.f-a});dayF.push(f1);dayA.push(a1)});
 const prow=S.products.filter(p=>pp[p.id]).map(p=>{const x=pp[p.id];return [esc(p.name),x.n,(x.e/Math.max(1,x.a)*100).toFixed(0)+'%',(x.b>=0?'+':'')+(x.b/Math.max(1,x.a)*100).toFixed(0)+'%']});
 const pd=Object.keys(S.plans).map(k=>k.split('|')[0]).filter((d,i,a)=>a.indexOf(d)==i).sort().reverse().slice(0,14).map(d=>{let r=0,pl=0,mk=0,sl=0;S.products.forEach(p=>{const x=S.plans[d+'|'+p.id];if(x){r+=x.rec||0;pl+=x.plan}mk+=S.batches.filter(b=>b.pid==p.id&&b.made.slice(0,10)==d).reduce((s,b)=>s+b.qty,0);sl+=S.sales[d+'|'+p.id]||0});return [fmtD(d),r,pl,mk,sl]});
 const wk=[3,2,1,0].map(w=>{const z=addD(TODAY,-7*w),a=addD(z,-6);const t=S.products.reduce((t,p)=>{const s=pstat(p,a,z);const pr=S.batches.filter(b=>b.pid==p.id&&b.made.slice(0,10)>=a&&b.made.slice(0,10)<=z).reduce((s,b)=>s+b.qty,0);return{sold:t.sold+s.sold,wu:t.wu+s.wu,loss:t.loss+s.loss,pr:t.pr+pr}},{sold:0,wu:0,loss:0,pr:0});return {l:fmtD(a)+'–'+fmtD(z),...t}});
 return `<div class="top"><div><h1>Результаты теста</h1><div class="mut">Проверка на истории: для каждого дня прогноз строится только по данным до этого дня.</div></div>${perSel()}</div>
 ${A?`<div class="grid">${card('Средняя ошибка прогноза',(E/A*100).toFixed(0)+'%','WAPE: сумма |прогноз − факт| / сумма фактов')}${card('Смещение',(B>=0?'+':'')+(B/A*100).toFixed(0)+'%','плюс — прогноз завышает спрос')}${card('Проверено наблюдений',Object.values(pp).reduce((s,x)=>s+x.n,0),'дней × изделий')}</div>`:'<div class="warn">Пока мало данных для оценки точности — нужно несколько дней продаж.</div>'}
 <div class="c"><h2>Оценка эффекта от ShelfLife</h2>${EF?`<p>Доля потерь от себестоимости произведённого: первые 7 дней данных — <b>${(EF.r0*100).toFixed(1)}%</b>, последние 7 дней — <b>${(EF.r1*100).toFixed(1)}%</b>. Ориентировочная экономия за последние 7 дней: <b>${fm(EF.save)}</b>.</p><p class="mut">Грубая оценка: на разницу влияют не только рекомендации, но и сезон, погода, ассортимент.</p>`:'<p class="mut">Оценка появится, когда накопится не менее 14 дней данных.</p>'}</div>
 <div class="two"><div class="c"><h2>Прогноз и факт, всего шт</h2>${line(ds,[dayF,dayA],[C3,C1])}${lg([['Прогноз',C3],['Факт',C1]])}</div><div class="c"><h2>По изделиям</h2>${tbl(['Изделие','Дней','Ошибка','Смещение'],prow)}</div></div>
 <div class="c" style="margin-top:14px"><h2>Рекомендация, план и факт производства</h2>${pd.length?tbl(['Дата','Рекомендовано','План','Произведено','Продано'],pd):'<p class="mut">Сохраняйте план в разделе «Производство» — здесь появится сравнение.</p>'}</div>
 <div class="c"><h2>Списания и потери по неделям</h2>${bars(wk.map((w,i)=>addD(TODAY,-7*(3-i))),[wk.map(w=>w.loss)],[C2])}${tbl(['Неделя','Продано','Списано','Доля списаний от произведённого','Потери'],wk.map(w=>[w.l,w.sold,w.wu,w.pr?(w.wu/w.pr*100).toFixed(0)+'%':'—',fm(w.loss)]))}</div>`}
function vData(){return `<div class="top"><div><h1>Данные</h1><div class="mut">${ref?'Данные хранятся в общей базе: все, у кого есть доступ с правом редактирования, видят одно и то же.':'Данные хранятся только в этом браузере на этом устройстве. Делайте резервную копию (JSON) и переносите её на другие устройства.'}</div></div></div>
 <div class="c"><h2>Изделия</h2>${tbl(['Название','Цена, ₽','Себестоимость, ₽','Срок годности, дн.',''],S.products.map(p=>[`<input value="${esc(p.name)}" onchange="eP('${p.id}','name',this.value)">`,`<input type=number min=0 value="${p.price}" onchange="eP('${p.id}','price',this.value)">`,`<input type=number min=0 value="${p.cost}" onchange="eP('${p.id}','cost',this.value)">`,`<input type=number min=1 value="${p.shelf}" onchange="eP('${p.id}','shelf',this.value)">`,`<button class="btn s" onclick="arm(this,()=>dP('${p.id}'))">Удалить</button>`]))}
 <div class="row" style="margin-top:12px"><input id="np" placeholder="Название"><input id="npp" type=number min=0 placeholder="Цена"><input id="npc" type=number min=0 placeholder="Себестоимость"><input id="nps" type=number min=1 placeholder="Срок, дн." value="1"><button class="btn" onclick="aP()">Добавить изделие</button></div></div>
 <div class="c"><h2>Праздники и особые дни</h2><p class="mut">В такие дни спрос обычно отличается. Обычные дни прогноза их не используют, а прогноз на праздник строится по прошлым праздникам. Подвижные праздники (Пасха, Масленица и др.) и местные события добавьте вручную.</p><label><input type=checkbox ${S.hol!==false?'checked':''} onchange="S.hol=this.checked;commit()"> учитывать государственные праздники РФ (фиксированные даты)</label>${Object.keys(S.sp).length?tbl(['Дата','Название',''],Object.keys(S.sp).sort().map(d=>[d,esc(S.sp[d]),`<button class="btn s" onclick="arm(this,()=>dSp('${d}'))">Удалить</button>`])):''}<div class="row" style="margin-top:10px"><input type=date id="sd"><input id="sn" placeholder="Название (например, Масленица)"><button class="btn" onclick="aSp()">Добавить день</button></div></div>
 <div class="c"><h2>Импорт продаж из CSV</h2><p class="mut">Формат строк: дата;изделие;количество (например 2026-12-01;Багет;35 или 01.12.2026;Багет;35). Excel сохраните как CSV. Названия должны совпадать с изделиями.</p><input type=file accept=".csv,.txt" onchange="imp(this)"></div>
 <div class="c"><h2>Экспорт отчётов (CSV для Excel)</h2><div class="row"><button class="btn s" onclick="ex('s')">Продажи</button><button class="btn s" onclick="ex('w')">Списания</button><button class="btn s" onclick="ex('f')">Прогноз и производство</button><button class="btn s" onclick="ex('p')">Финансы за период (${P} дн.)</button><button class="btn s" onclick="ex('j')">Резервная копия (JSON)</button></div><div id="exp"></div></div>
 <div class="c"><h2>Демо-данные и восстановление</h2><p class="mut">Восстановить из резервной копии (JSON): <input type=file accept=".json" onchange="impJ(this)"></p><div class="row"><button class="btn s" onclick="arm(this,()=>{seed();commit();toast('Демо загружено')})">Загрузить демо</button><button class="btn s" onclick="arm(this,()=>{S={products:[],sales:{},batches:[],plans:{},demo:false};commit();toast('База очищена')})">Очистить всё и начать с чистой базы</button></div></div>`}
function aSp(){const d=$('#sd').value,n=$('#sn').value.trim();if(!d||!n){toast('Укажите дату и название');return}S.sp[d]=n;commit();toast('День добавлен')}
function dSp(d){delete S.sp[d];commit()}
function eP(id,k,v){const p=prod(id);p[k]=k=='name'?v.trim()||p.name:Math.max(k=='shelf'?1:0,+v||0);commit()}
function dP(id){S.products=S.products.filter(p=>p.id!=id);S.batches=S.batches.filter(b=>b.pid!=id);Object.keys(S.sales).forEach(k=>{if(k.endsWith('|'+id))delete S.sales[k]});commit()}
function aP(){const n=$('#np').value.trim();if(!n){toast('Введите название');return}S.products.push({id:uid(),name:n,price:+$('#npp').value||0,cost:+$('#npc').value||0,shelf:Math.max(1,+$('#nps').value||1)});commit();toast('Изделие добавлено')}
function imp(inp){const f=inp.files[0];if(!f)return;const rd=new FileReader();rd.onload=()=>{const L=String(rd.result).replace(/^\ufeff/,'').split(/\r?\n/).filter(x=>x.trim()),sp=(L[0].match(/;/g)||[]).length>=(L[0].match(/,/g)||[]).length?';':',';let ok=0,bad=0;const unk=new Set();
 L.forEach(l=>{const c=l.split(sp).map(x=>x.trim().replace(/^"|"$/g,''));let d=c[0];const m=d.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);if(m)d=m[3]+'-'+m[2].padStart(2,'0')+'-'+m[1].padStart(2,'0');if(!/^\d{4}-\d\d-\d\d$/.test(d))return;
  const p=S.products.find(x=>x.name.toLowerCase()==(c[1]||'').toLowerCase()),q=+(c[2]||'').replace(',','.');if(!p){unk.add(c[1]);return}if(!(q>=0)){bad++;return}S.sales[d+'|'+p.id]=Math.round(q);ok++});
 commit();toast('Импортировано строк: '+ok+(unk.size?'; неизвестные изделия: '+[...unk].join(', '):'')+(bad?'; ошибок: '+bad:''))};rd.readAsText(f)}
function csv(r){return '\ufeff'+r.map(x=>x.map(c=>{c=String(c);return /[;"\n]/.test(c)?'"'+c.replace(/"/g,'""')+'"':c}).join(';')).join('\r\n')}
async function ex(t){let r,n;const ds=days(P);
 if(t=='s'){n='prodazhi.csv';r=[['Дата','Изделие','Продано']];Object.keys(S.sales).sort().forEach(k=>{const[d,id]=k.split('|');if(prod(id))r.push([d,pName(id),S.sales[k]])})}
 if(t=='w'){n='spisaniya.csv';r=[['Дата списания','Изделие','Партия произведена','Кол-во','Причина','Себестоимость','Потери, ₽']];woList().sort((a,b)=>a.d<b.d?-1:1).forEach(x=>r.push([x.d,x.p.name,x.b.made.replace('T',' '),x.q,(RS.find(y=>y[0]==x.r)||[0,x.r])[1],x.p.cost,x.q*x.p.cost]))}
 if(t=='f'){n='prognoz.csv';r=[['Изделие','Прогноз на '+TOM,'Пригодные остатки','Рекомендация','План сотрудника']];S.products.forEach(p=>{const f=fc(p.id,TOM),u=usable(p.id,TOM),pl=S.plans[TOM+'|'+p.id];r.push([p.name,f?f.f.toFixed(1):'нет данных',u,f?Math.max(0,Math.ceil(f.f)-u):'',pl?pl.plan:''])})}
 if(t=='p'){n='finansy.csv';r=[['Изделие','Цена','Себестоимость','Продано','Выручка','Валовая прибыль','Списано, шт','Потери, ₽']];S.products.forEach(p=>{const x=pstat(p,ds[0],TODAY);r.push([p.name,p.price,p.cost,x.sold,x.rev,x.gp,x.wu,x.loss])})}
 if(t=='j')n='shelflife-backup.json';const data=t=='j'?JSON.stringify(S):csv(r);try{const d=await claude.use('downloads');if(d){await d.save({filename:n,data});return}}catch(e){if(e&&e.code=='declined')return}
 try{const u=URL.createObjectURL(new Blob([data],{type:'text/plain'}));const a=document.createElement('a');a.href=u;a.download=n;document.body.appendChild(a);a.click();a.remove()}catch(e){}
 $('#exp').innerHTML='<p class="mut">Скачивание недоступно — скопируйте текст и вставьте в Excel:</p><textarea rows=8 readonly>'+esc(data)+'</textarea>'}
const PG={dash:['Главная',vDash],fc:['Прогноз продаж',vFc],plan:['Производство',vPlan],inv:['Остатки и сроки',vInv],fin:['Финансы',vFin],inp:['Ввод дня',vInp],res:['Результаты теста',vRes],data:['Данные',vData]};
function impJ(i){const f=i.files[0];if(!f)return;const rd=new FileReader();rd.onload=()=>{try{const o=JSON.parse(rd.result);if(!o.products)throw 0;S=o;commit();toast('Данные восстановлены')}catch(e){toast('Не удалось прочитать файл')}};rd.readAsText(f)}
const TOUR=[
['dash','Главная панель','Итог дня. «Прогноз продаж на завтра» — сколько ожидается продать. «Рекомендуемое производство» — сколько печь с учётом остатков. «На складе» — годные изделия. «Истекает сегодня/завтра» — продать в первую очередь. «Просрочено, не списано» — нужно списать. Графики показывают продажи, списания и потери по дням, а также самые ходовые и чаще всего остающиеся изделия. Период выбирается справа сверху.'],
['fc','Прогноз продаж','«Прогноз» — ожидаемые продажи на завтра, в скобках типичный разброс. «Факт последних дней» — продажи от старых к новым. «Спрос к средним 7 дн.» — насколько прогноз выше или ниже последней недели. «Уверенность» зависит от стабильности прошлых продаж. Внизу простыми словами объяснено, откуда взялось каждое число.'],
['plan','Производство','«Пригодные остатки» — только то, что ещё можно продать завтра, просроченное не считается. «Рекомендация» = прогноз минус остатки. В «Мой план» впишите, сколько будете печь. «Разница» показывает отличие от рекомендации. Если план отличается, напишите причину и нажмите «Сохранить план».'],
['inv','Остатки и сроки','Каждая строка — партия. «Годен до» — последний день продажи. «Кол-во» можно исправить. «Продано» считается автоматически по FIFO: сначала уходят партии с ближайшим сроком. «Остаток» = количество − продано − списано. Для списания укажите количество и причину и нажмите «Списать». Жёлтая метка — скоро истекает или остатков больше спроса, красная — срок истёк.'],
['inp','Ввод дня','Каждый вечер впишите, сколько продано за день и сколько испечено, чтобы создалась новая партия. Если изделие закончилось раньше закрытия, поставьте галочку: так система поймёт, что продажи были ограничены нехваткой товара, а не спросом.'],
['fin','Финансы','Потери = списано × себестоимость, это реальные затраты. «Выручка» = продано × цена. «Валовая прибыль» = выручка минус себестоимость проданного. «Упущенная выручка» — только оценка по дням, когда товар закончился. Ниже потери по причинам, изделиям и дням.'],
['res','Результаты теста','«Средняя ошибка» — на сколько процентов прогноз в среднем отличался от факта, меньше — лучше. «Смещение» — завышает или занижает прогноз спрос. Таблица ниже сравнивает рекомендацию, ваш план и фактическое производство. «Оценка эффекта» — грубая оценка того, как изменилась доля потерь.'],
['data','Данные','Здесь добавляются изделия (цена, себестоимость, срок годности в днях), импортируются продажи из CSV, скачиваются отчёты и резервная копия. Перед началом работы нажмите «Очистить всё и начать с чистой базы» и внесите свои изделия. Раздел «Праздники и особые дни» подсказывает прогнозу, когда спрос необычный. Тур можно открыть снова кнопкой «Как пользоваться» в меню.']];
function tour(i){if(i<0)return;if(i>=TOUR.length){endTour();return}const t=TOUR[i];page=t[0];render();scrollTo(0,0);const e=$('#tour');e.hidden=false;document.body.classList.add('tr');
 e.innerHTML='<div class="mut">Шаг '+(i+1)+' из '+TOUR.length+'</div><h2>'+t[1]+'</h2><p>'+t[2]+'</p><div class="row"><button class="btn s" onclick="tour('+(i-1)+')" '+(i?'':'disabled')+'>Назад</button><button class="btn" onclick="tour('+(i+1)+')">'+(i==TOUR.length-1?'Готово':'Далее')+'</button><button class="btn s" onclick="endTour()">Закрыть</button></div>'}
function endTour(){$('#tour').hidden=true;document.body.classList.remove('tr');try{localStorage.setItem('sl_tour','1')}catch(e){}}
function render(){S.so=S.so||{};S.sp=S.sp||{};SOLD=alloc();$('#nav').innerHTML=Object.keys(PG).map(k=>`<button class="${k==page?'on':''}" onclick="page='${k}';render();scrollTo(0,0)">${PG[k][0]}</button>`).join('')+'<button onclick="tour(0)">❓ Как пользоваться</button>';$('#main').innerHTML=PG[page][1]();if(page=='inv'&&S.products.length)bdef()}
init();
</script></body></html>
