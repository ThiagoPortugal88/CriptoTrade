<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Mesa de Sinais · Cripto Swing</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Mesa Sinais">
<meta name="theme-color" content="#0b0e11">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Crect width='180' height='180' rx='40' fill='%230b0e11'/%3E%3Cpath d='M30 120 L70 80 L100 100 L150 50' stroke='%23f0b90b' stroke-width='10' fill='none' stroke-linecap='round' stroke-linejoin='round'/%3E%3Ccircle cx='150' cy='50' r='9' fill='%2316c784'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://unpkg.com/lightweight-charts@4.1.3/dist/lightweight-charts.standalone.production.js"></script>
<style>
  :root{
    --bg:#0b0e11;--panel:#12161c;--panel-2:#161b22;--line:#222a33;
    --txt:#e6edf3;--txt-dim:#7d8a99;--bull:#16c784;--bear:#ea3943;
    --neutral:#8a93a0;--amber:#f0b90b;--amber-soft:rgba(240,185,11,.12);
    --blue:#4d8dff;--purple:#b57bff;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:
      radial-gradient(1200px 600px at 80% -10%, rgba(240,185,11,.06), transparent 60%),
      radial-gradient(900px 500px at -10% 110%, rgba(77,141,255,.06), transparent 55%),
      var(--bg);color:var(--txt);font-family:'JetBrains Mono',monospace;min-height:100vh;padding:22px}
  ::selection{background:var(--amber);color:#000}
  .head{display:flex;align-items:flex-end;justify-content:space-between;flex-wrap:wrap;gap:16px;margin-bottom:18px;border-bottom:1px solid var(--line);padding-bottom:16px}
  .brand{display:flex;align-items:baseline;gap:14px}
  .brand h1{font-family:'Bricolage Grotesque';font-weight:800;font-size:30px;letter-spacing:-.02em;line-height:1}
  .brand .tag{font-size:11px;color:var(--amber);text-transform:uppercase;letter-spacing:.28em}
  .brand .dot{width:9px;height:9px;border-radius:50%;background:var(--bull);box-shadow:0 0 10px var(--bull);display:inline-block;animation:pulse 2s infinite}
  @keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
  button{font-family:'JetBrains Mono',monospace;cursor:pointer;transition:all .15s}
  button.go{background:var(--amber);color:#000;border:1px solid var(--amber);border-radius:8px;padding:10px 16px;font-weight:700;font-size:13px;letter-spacing:.04em}
  button.go:hover{filter:brightness(1.08)} button.go:active{transform:translateY(1px)}
  button.go:disabled{opacity:.5;cursor:wait}
  input,select{font-family:'JetBrains Mono',monospace;background:var(--panel-2);color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:9px 12px;font-size:13px;outline:none}
  input{width:130px;text-transform:uppercase}input:focus{border-color:var(--amber)}

  .scanbar{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
  .scanbar .loading{display:none;align-items:center;gap:9px;font-size:12px;color:var(--amber)}
  .spin{width:14px;height:14px;border:2px solid var(--amber);border-top-color:transparent;border-radius:50%;animation:rot .7s linear infinite}
  @keyframes rot{to{transform:rotate(360deg)}}
  .updated{font-size:11px;color:var(--txt-dim)}

  /* watchlist de sinais */
  .watch{display:grid;grid-template-columns:repeat(auto-fill,minmax(205px,1fr));gap:13px;margin:16px 0}
  @media(max-width:620px){.watch{grid-template-columns:1fr}}
  .scard{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:15px;cursor:pointer;position:relative;overflow:hidden;transition:transform .15s,border-color .15s}
  .scard:hover{transform:translateY(-3px);border-color:var(--amber)}
  .scard.active{border-color:var(--amber);box-shadow:0 0 0 1px var(--amber)}
  .scard .glow{position:absolute;inset:0;opacity:.07;pointer-events:none}
  .scard.buy .glow{background:radial-gradient(circle at 50% 0,var(--bull),transparent 70%)}
  .scard.sell .glow{background:radial-gradient(circle at 50% 0,var(--bear),transparent 70%)}
  .scard .top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:10px}
  .scard .coin{font-family:'Bricolage Grotesque';font-weight:800;font-size:19px;letter-spacing:-.01em}
  .scard .pinned{font-size:8px;color:var(--amber);letter-spacing:.16em;text-transform:uppercase}
  .scard .userpin{font-size:8px;color:var(--bull);letter-spacing:.16em;text-transform:uppercase}
  .scard .rot{font-size:8px;color:var(--blue);letter-spacing:.16em;text-transform:uppercase}
  .scard.user{border-color:rgba(22,199,132,.35)}
  .scard.user .glow{background:radial-gradient(circle at 50% 0,var(--bull),transparent 70%);opacity:.05}
  .pinbtn{margin-top:11px;width:100%;background:var(--panel-2);color:var(--txt-dim);border:1px solid var(--line);border-radius:8px;padding:7px;font-size:11px;letter-spacing:.04em}
  .pinbtn:hover{border-color:var(--bull);color:var(--bull)}
  .pinbtn.unpin:hover{border-color:var(--bear);color:var(--bear)}
  .scard .price{font-size:15px;font-weight:500;margin-bottom:3px}
  .scard .chg{font-size:11px;margin-bottom:11px}
  .sigbadge{display:inline-flex;align-items:center;gap:6px;padding:6px 11px;border-radius:8px;font-weight:700;font-size:13px;letter-spacing:.04em;width:100%;justify-content:center}
  .sigbadge.buy{background:rgba(22,199,132,.16);color:var(--bull)}
  .sigbadge.sell{background:rgba(234,57,67,.16);color:var(--bear)}
  .sigbadge.wait{background:rgba(138,147,160,.14);color:var(--neutral)}
  .scard .conf{font-size:10px;color:var(--txt-dim);text-align:center;margin-top:7px}
  .scard .lvls{margin-top:11px;border-top:1px solid var(--line);padding-top:10px;font-size:11px;display:flex;flex-direction:column;gap:5px}
  .scard .lvls .l{display:flex;justify-content:space-between}
  .scard .lvls .l .k{color:var(--txt-dim)}
  .up{color:var(--bull)}.down{color:var(--bear)}.flat{color:var(--neutral)}

  .detail-head{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;margin:22px 0 12px}
  .detail-head h2{font-family:'Bricolage Grotesque';font-weight:600;font-size:16px}
  .tf-group{display:flex;gap:4px;background:var(--panel-2);border:1px solid var(--line);border-radius:8px;padding:3px}
  .tf-group button{background:transparent;border:none;padding:6px 11px;font-size:12px;color:var(--txt-dim);border-radius:6px}
  .tf-group button.active{background:var(--amber-soft);color:var(--amber)}

  .grid{display:grid;grid-template-columns:1fr 340px;gap:16px}
  @media(max-width:1080px){.grid{grid-template-columns:1fr}}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:14px;overflow:hidden}
  .card .ct{padding:13px 18px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between}
  .card .ct h2{font-family:'Bricolage Grotesque';font-weight:600;font-size:14px}
  .card .ct .hint{font-size:10px;color:var(--txt-dim)}
  #priceChart{height:360px}#rsiChart{height:120px}#macdChart{height:140px}
  .chartwrap{position:relative}
  .pane-label{position:absolute;top:8px;left:12px;z-index:3;font-size:10px;color:var(--txt-dim);letter-spacing:.14em;text-transform:uppercase;pointer-events:none}

  .verdict{padding:18px}
  .plan{background:var(--panel-2);border:1px solid var(--line);border-radius:12px;padding:15px;margin-bottom:15px}
  .plan .sigbadge{margin-bottom:12px}
  .plan .grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
  .plan .cell{background:var(--bg);border:1px solid var(--line);border-radius:9px;padding:10px}
  .plan .cell .k{font-size:9px;color:var(--txt-dim);letter-spacing:.14em;text-transform:uppercase}
  .plan .cell .v{font-size:15px;font-weight:700;margin-top:3px}
  .plan .rr{text-align:center;margin-top:11px;font-size:11px;color:var(--txt-dim)}
  .plan .rr b{color:var(--amber);font-size:14px}

  .signals{display:flex;flex-direction:column;gap:8px}
  .sig{display:flex;align-items:center;gap:11px;padding:10px 12px;background:var(--panel-2);border:1px solid var(--line);border-radius:10px;border-left:3px solid var(--neutral)}
  .sig.bull{border-left-color:var(--bull)}.sig.bear{border-left-color:var(--bear)}.sig.neutral{border-left-color:var(--neutral)}
  .sig .pill{font-size:9px;font-weight:700;padding:3px 7px;border-radius:5px;letter-spacing:.06em;white-space:nowrap}
  .sig.bull .pill{background:rgba(22,199,132,.15);color:var(--bull)}
  .sig.bear .pill{background:rgba(234,57,67,.15);color:var(--bear)}
  .sig.neutral .pill{background:rgba(138,147,160,.15);color:var(--neutral)}
  .sig .body{flex:1;min-width:0}.sig .name{font-size:12px;font-weight:600}.sig .detail{font-size:10.5px;color:var(--txt-dim);margin-top:2px;line-height:1.4}

  .footer{margin-top:18px;padding:15px 18px;background:var(--panel);border:1px solid var(--line);border-radius:12px;font-size:11px;color:var(--txt-dim);line-height:1.65}
  .footer b{color:var(--amber)}
  .disc{background:rgba(234,57,67,.08);border:1px solid rgba(234,57,67,.35);border-radius:12px;padding:13px 16px;font-size:11.5px;color:#ffb3b8;line-height:1.6;margin-bottom:16px}
  .disc b{color:#ff6b73}
  .err{display:none;background:rgba(234,57,67,.1);border:1px solid var(--bear);color:#ff9aa2;padding:11px 14px;border-radius:10px;font-size:12px;margin:10px 0}
</style>
</head>
<body>
  <div class="head">
    <div class="brand">
      <span class="dot"></span>
      <h1>Mesa de Sinais</h1>
      <span class="tag">Swing · BTC · ETH · +3 rotativas</span>
    </div>
    <div class="scanbar">
      <span class="updated" id="updated"></span>
      <div class="loading" id="scanLoad"><span class="spin"></span> escaneando mercado…</div>
      <button class="go" id="scanBtn">↻ Re-escanear</button>
    </div>
  </div>

  <div class="disc">
    <b>Aviso:</b> isto é um gerador de <b>sinais técnicos por regras</b>, para estudo — <b>não é recomendação de compra/venda nem consultoria financeira</b>. Sinais técnicos erram, especialmente em cripto. Os níveis de stop/alvo são apenas referências calculadas, sem garantia. Nunca opere mais do que pode perder e use sempre stop e gestão de risco. As 3 moedas rotativas mudam conforme os melhores setups de compra do momento.
  </div>

  <div class="err" id="err"></div>

  <div class="watch" id="watch"></div>

  <div class="detail-head">
    <h2 id="detailTitle">Selecione um card acima para o detalhamento</h2>
    <div class="tf-group" id="tfGroup">
      <button data-tf="4h">4H</button>
      <button data-tf="1d" class="active">1D</button>
      <button data-tf="3d">3D</button>
      <button data-tf="1w">1W</button>
    </div>
  </div>

  <div class="grid">
    <div style="display:flex;flex-direction:column;gap:16px">
      <div class="card"><div class="ct"><h2>Preço · Médias · Bollinger · Volume</h2><span class="hint">SMA 20/50/200</span></div>
        <div class="chartwrap"><div class="pane-label">PREÇO</div><div id="priceChart"></div></div></div>
      <div class="card"><div class="ct"><h2>RSI (14)</h2><span class="hint">70 / 30</span></div>
        <div class="chartwrap"><div class="pane-label">RSI</div><div id="rsiChart"></div></div></div>
      <div class="card"><div class="ct"><h2>MACD (12, 26, 9)</h2><span class="hint">linha · sinal · histograma</span></div>
        <div class="chartwrap"><div class="pane-label">MACD</div><div id="macdChart"></div></div></div>
    </div>

    <div class="card">
      <div class="ct"><h2>Plano de Operação</h2><span class="hint">níveis de referência</span></div>
      <div class="verdict">
        <div class="plan" id="plan">
          <div style="text-align:center;color:var(--txt-dim);font-size:12px;padding:20px 0">Escolha uma moeda no topo.</div>
        </div>
        <div class="signals" id="signals"></div>
      </div>
    </div>
  </div>

  <div class="footer">
    <b>Como o sinal é montado:</b> cada moeda recebe votos de 6 indicadores (tendência, cruzamento de médias 50×200, RSI, MACD, Bollinger e volume). A soma vira um placar; <b>COMPRA</b> exige maioria altista sem estar sobrecomprado, <b>VENDA</b> exige maioria baixista ou reversão de momentum, senão fica <b>AGUARDAR</b>. <b>Stop</b> = suporte mais próximo ou entrada − 2×ATR (o mais protetor). <b>Alvo (liquidação)</b> = resistência mais próxima ou 2× o risco. <b>R:R</b> é a razão risco×retorno — quanto maior, melhor o setup.<br>
    <b>Swing:</b> o placar usa o gráfico diário (1D) para a tendência. Use o 4H no detalhamento para afinar o timing de entrada.<br>
    <b>Fixar:</b> clique em <b>📌 Fixar</b> numa rotativa quando você comprar/quiser acompanhá-la — ela passa a ficar sempre visível e o sistema repõe uma nova rotativa pra manter sempre 3. Use <b>✕ Soltar</b> pra devolvê-la à rotação. Suas fixadas ficam salvas pro próximo acesso.<br>
    <b>Prazo p/ alvo:</b> estimativa de quanto a moeda levaria para atingir o alvo, projetando a <b>velocidade recente do preço</b> (inclinação das últimas 20 candles) com um piso pela volatilidade (ATR). É uma extrapolação do ritmo atual — se o mercado acelerar ou travar, o prazo muda. Quando a tendência está fraca/contrária ao alvo, ele é marcado como <b>incerto</b>. Trate sempre como referência, nunca como previsão.
  </div>

<script>
const API='https://api.binance.com';
const FALLBACK='https://data-api.binance.vision';
const PINNED=['BTCUSDT','ETHUSDT'];
const POOL=['SOLUSDT','BNBUSDT','XRPUSDT','ADAUSDT','AVAXUSDT','LINKUSDT','DOTUSDT','DOGEUSDT','NEARUSDT','ATOMUSDT','APTUSDT','ARBUSDT','OPUSDT','INJUSDT','SUIUSDT','SEIUSDT','LTCUSDT','UNIUSDT','AAVEUSDT','FILUSDT','RNDRUSDT','FETUSDT','TIAUSDT','TRXUSDT','ICPUSDT'];

let TF='1d', activeSym=null, cache={};
const TF_HOURS={'4h':4,'1d':24,'3d':72,'1w':168};
const ROT_SLOTS=3;
let lastPoolResults=[];               // sinais de todo o POOL no último scan
let userPinned=loadPinned();          // moedas fixadas pelo usuário (Set)

function loadPinned(){try{const v=JSON.parse(localStorage.getItem('cripto_pinned')||'[]');return new Set(Array.isArray(v)?v:[]);}catch(e){return new Set();}}
function savePinned(){try{localStorage.setItem('cripto_pinned',JSON.stringify([...userPinned]));}catch(e){}}

/* ---------- fetch ---------- */
async function fetchJSON(path){
  for(const base of [API,FALLBACK]){try{const r=await fetch(base+path);if(r.ok)return r.json();}catch(e){}}
  throw new Error('Falha ao acessar a API da Binance. Verifique sua conexão / acesso à Binance na sua rede.');
}
async function getKlines(sym,tf,limit){const k=await fetchJSON(`/api/v3/klines?symbol=${sym}&interval=${tf}&limit=${limit}`);
  if(!Array.isArray(k)||!k.length)throw new Error(`Par ${sym} indisponível.`);
  return k.map(c=>({time:Math.floor(c[0]/1000),open:+c[1],high:+c[2],low:+c[3],close:+c[4],volume:+c[5]}));}

/* ---------- indicadores ---------- */
const sma=(v,p)=>v.map((_,i)=>i<p-1?null:v.slice(i-p+1,i+1).reduce((a,b)=>a+b,0)/p);
function ema(v,p){const k=2/(p+1),o=Array(v.length).fill(null);let prev=null,s=0;
  for(let i=0;i<v.length;i++){if(i<p-1)s+=v[i];else if(i===p-1){s+=v[i];prev=s/p;o[i]=prev;}else{prev=v[i]*k+prev*(1-k);o[i]=prev;}}return o;}
function rsi(c,p=14){const o=Array(c.length).fill(null);if(c.length<=p)return o;let g=0,l=0;
  for(let i=1;i<=p;i++){const d=c[i]-c[i-1];d>=0?g+=d:l-=d;}g/=p;l/=p;o[p]=l===0?100:100-100/(1+g/l);
  for(let i=p+1;i<c.length;i++){const d=c[i]-c[i-1];g=(g*(p-1)+(d>0?d:0))/p;l=(l*(p-1)+(d<0?-d:0))/p;o[i]=l===0?100:100-100/(1+g/l);}return o;}
function macd(c){const f=ema(c,12),s=ema(c,26);const line=c.map((_,i)=>f[i]!=null&&s[i]!=null?f[i]-s[i]:null);
  const sigRaw=ema(line.map(x=>x==null?0:x),9);const sig=line.map((x,i)=>x==null?null:sigRaw[i]);
  const hist=line.map((x,i)=>x!=null&&sig[i]!=null?x-sig[i]:null);return{line,sig,hist};}
function stddev(v,p){return v.map((_,i)=>{if(i<p-1)return null;const w=v.slice(i-p+1,i+1),m=w.reduce((a,b)=>a+b,0)/p;return Math.sqrt(w.reduce((a,b)=>a+(b-m)**2,0)/p);});}
function atr(h,l,c,p=14){const tr=h.map((_,i)=>i===0?h[i]-l[i]:Math.max(h[i]-l[i],Math.abs(h[i]-c[i-1]),Math.abs(l[i]-c[i-1])));
  const o=Array(c.length).fill(null);let prev=null;for(let i=0;i<tr.length;i++){if(i<p)continue;if(i===p){prev=tr.slice(1,p+1).reduce((a,b)=>a+b,0)/p;o[i]=prev;}else{prev=(prev*(p-1)+tr[i])/p;o[i]=prev;}}return o;}
function pivots(h,l,k=5){const res=[],sup=[];for(let i=k;i<h.length-k;i++){let ph=true,pl=true;for(let j=i-k;j<=i+k;j++){if(h[j]>h[i])ph=false;if(l[j]<l[i])pl=false;}if(ph)res.push({i,v:h[i]});if(pl)sup.push({i,v:l[i]});}return{res,sup};}

const fmt=n=>{if(n==null||isNaN(n))return '—';const a=Math.abs(n);if(a>=1000)return n.toLocaleString('pt-BR',{maximumFractionDigits:2});if(a>=1)return n.toFixed(3);if(a>=.01)return n.toFixed(5);return n.toPrecision(4);};

function fmtHorizon(periods,tfHours){
  if(periods==null||!isFinite(periods)||periods<=0||periods>500)return null;
  const h=periods*tfHours;
  if(h<36)return `~${Math.max(1,Math.round(h))}h`;
  const d=h/24; if(d<10)return `~${Math.round(d)} dias`;
  const w=d/7; if(w<9)return `~${Math.round(w)} sem`;
  const mo=d/30; return `~${Math.round(mo)} ${Math.round(mo)===1?'mês':'meses'}`;
}

/* ---------- motor de sinal ---------- */
function computeSignal(data, tfHours=24){
  const C=data.map(d=>d.close),H=data.map(d=>d.high),L=data.map(d=>d.low),V=data.map(d=>d.volume);
  const i=C.length-1,price=C[i];
  const s20=sma(C,20),s50=sma(C,50),s200=sma(C,200);
  const sd=stddev(C,20);
  const bbU=s20.map((m,k)=>m==null||sd[k]==null?null:m+2*sd[k]);
  const bbL=s20.map((m,k)=>m==null||sd[k]==null?null:m-2*sd[k]);
  const r=rsi(C,14),m=macd(C),at=atr(H,L,C,14);
  const sigs=[];

  // tendência
  const ab200=s200[i]!=null&&price>s200[i], ab50=s50[i]!=null&&price>s50[i];
  const slope=s50[i]!=null&&s50[i-5]!=null?s50[i]-s50[i-5]:0;
  let t='neutral',td='Tendência indefinida / lateral.';
  if(ab200&&ab50&&slope>0){t='bull';td='Acima das SMAs 50 e 200, 50 subindo → alta.';}
  else if(!ab200&&!ab50&&slope<0){t='bear';td='Abaixo das SMAs 50 e 200, 50 caindo → baixa.';}
  sigs.push({name:'Tendência',state:t,detail:td});

  // cruzamento
  let cx='neutral',cd='Histórico insuficiente p/ SMA200.';
  if(s50[i]!=null&&s200[i]!=null){const dn=s50[i]-s200[i],dp=s50[i-3]-s200[i-3];
    if(dn>0&&dp<0){cx='bull';cd='Golden cross recente (50 cruzou acima da 200).';}
    else if(dn<0&&dp>0){cx='bear';cd='Death cross recente (50 cruzou abaixo da 200).';}
    else if(dn>0){cx='bull';cd='SMA50 acima da 200 → estrutura altista.';}
    else{cx='bear';cd='SMA50 abaixo da 200 → estrutura baixista.';}}
  sigs.push({name:'Médias (50×200)',state:cx,detail:cd});

  // RSI
  const rv=r[i];let rs='neutral',rd='—';
  if(rv!=null){if(rv>=70){rs='bear';rd=`RSI ${rv.toFixed(1)} → sobrecomprado.`;}
    else if(rv<=30){rs='bull';rd=`RSI ${rv.toFixed(1)} → sobrevendido.`;}
    else if(rv>55){rs='bull';rd=`RSI ${rv.toFixed(1)} → momentum comprador.`;}
    else if(rv<45){rs='bear';rd=`RSI ${rv.toFixed(1)} → momentum vendedor.`;}
    else rd=`RSI ${rv.toFixed(1)} → neutro.`;}
  sigs.push({name:'RSI (14)',state:rs,detail:rd});

  // MACD
  let ms='neutral',md='—';
  if(m.line[i]!=null&&m.sig[i]!=null){const h=m.hist[i],hp=m.hist[i-1];
    if(m.line[i]>m.sig[i]){ms='bull';md=(hp<0&&h>0)?'Cruzamento de alta recente do MACD.':'MACD acima do sinal → momentum positivo.';}
    else{ms='bear';md=(hp>0&&h<0)?'Cruzamento de baixa recente do MACD.':'MACD abaixo do sinal → momentum negativo.';}}
  sigs.push({name:'MACD',state:ms,detail:md});

  // Bollinger
  let bs='neutral',bd='—';
  if(bbU[i]!=null){const pos=(price-bbL[i])/(bbU[i]-bbL[i]);
    if(price>bbU[i]){bs='bear';bd='Acima da banda superior → esticado.';}
    else if(price<bbL[i]){bs='bull';bd='Abaixo da banda inferior → esticado p/ baixo.';}
    else if(pos>.75){bs='bull';bd='Metade superior das bandas → força.';}
    else if(pos<.25){bs='bear';bd='Metade inferior das bandas → pressão.';}
    else bd='Meio das bandas → equilíbrio.';}
  sigs.push({name:'Bollinger',state:bs,detail:bd});

  // volume
  const vAvg=V.slice(-21,-1).reduce((a,b)=>a+b,0)/20,vNow=V[i],bullC=C[i]>=C[i-1];
  let vs='neutral',vd='Volume na média.';
  if(vNow>vAvg*1.5){vs=bullC?'bull':'bear';vd=`Volume ${(vNow/vAvg).toFixed(1)}× a média → ${bullC?'força na alta':'pressão na queda'}.`;}
  else if(vNow<vAvg*.6)vd='Volume fraco → sem convicção.';
  sigs.push({name:'Volume',state:vs,detail:vd});

  const score=sigs.reduce((a,s)=>a+(s.state==='bull'?1:s.state==='bear'?-1:0),0);
  const bulls=sigs.filter(s=>s.state==='bull').length, bears=sigs.filter(s=>s.state==='bear').length;

  // decisão
  let signal='wait';
  if(score>=2 && (rv==null||rv<78)) signal='buy';
  else if(score<=-2 || (rv!=null&&rv>=72&&ms==='bear')) signal='sell';

  // níveis
  const {res,sup}=pivots(H,L,5);
  const atrv=at[i]||price*0.03;
  const supBelow=sup.filter(p=>p.v<price).sort((a,b)=>b.v-a.v)[0];
  const resAbove=res.filter(p=>p.v>price).sort((a,b)=>a.v-b.v)[0];
  const stop = Math.min(supBelow?supBelow.v:price-2*atrv, price-2*atrv);
  const risk = price-stop;
  const target = resAbove? resAbove.v : price + 2*risk;
  const rr = risk>0? (target-price)/risk : null;

  // projeção de prazo até o alvo: velocidade recente (regressão linear das últimas 20 candles)
  // com piso pela volatilidade (ATR). Faixa otimista→conservadora.
  const N=Math.min(20,C.length-1);
  let sx=0,sy=0,sxy=0,sxx=0;
  for(let k=0;k<N;k++){const x=k,y=C[C.length-N+k];sx+=x;sy+=y;sxy+=x*y;sxx+=x*x;}
  const denom=(N*sxx-sx*sx), regSlope=denom?(N*sxy-sx*sy)/denom:0; // preço por candle
  const distUp=target-price, vAtr=at[i]||price*0.03;
  let horizon={valid:false,tfHours,weak:true};
  if(distUp>0){
    const vBase=Math.max(regSlope, vAtr*0.18);
    const vFast=Math.max(vAtr*0.5, Math.abs(regSlope));
    const vSlow=Math.max(vAtr*0.12, regSlope*0.5);
    horizon={valid:true, weak:regSlope<=0, base:distUp/vBase, fast:distUp/vFast, slow:distUp/vSlow, tfHours};
  }

  return {price,score,bulls,bears,signal,sigs,stop,target,rr,rsiVal:rv,
          atrPct:at[i]?at[i]/price*100:null, resAbove,supBelow, horizon,
          series:{data,s20,s50,s200,bbU,bbL,r,m}};
}

/* ---------- watchlist / scan ---------- */
async function scan(){
  const btn=document.getElementById('scanBtn');btn.disabled=true;
  document.getElementById('scanLoad').style.display='flex';
  document.getElementById('err').style.display='none';
  try{
    const results={};
    // base fixa BTC/ETH
    for(const sym of PINNED){const d=await getKlines(sym,'1d',300);results[sym]=computeSignal(d);}
    // todo o pool em lotes (inclui as moedas que o usuário fixou)
    const poolRes=[];
    for(let k=0;k<POOL.length;k+=6){
      const batch=POOL.slice(k,k+6);
      const r=await Promise.all(batch.map(async sym=>{try{const d=await getKlines(sym,'1d',300);return{sym,sig:computeSignal(d)};}catch(e){return null;}}));
      poolRes.push(...r.filter(Boolean));
    }
    poolRes.forEach(p=>{const s=p.sig;p.buyScore = s.score*10 + (s.rr&&s.rr>1.5?8:0) + (s.signal==='buy'?12:0) + (s.rsiVal&&s.rsiVal<65?4:0) - (s.rsiVal&&s.rsiVal>75?10:0);});
    poolRes.sort((a,b)=>b.buyScore-a.buyScore);
    poolRes.forEach(p=>results[p.sym]=p.sig); // cacheia o pool inteiro p/ fixar sem re-buscar
    lastPoolResults=poolRes;
    cache=results;
    buildAndRender();
    document.getElementById('updated').textContent='Atualizado '+new Date().toLocaleTimeString('pt-BR');
  }catch(e){document.getElementById('err').textContent=e.message;document.getElementById('err').style.display='block';}
  finally{btn.disabled=false;document.getElementById('scanLoad').style.display='none';}
}

// monta a ordem dos cards: base fixa + fixadas pelo usuário + 3 rotativas (sempre 3)
function buildOrder(){
  const pinnedPool=[...userPinned].filter(s=>cache[s]); // fixadas que temos sinal
  const rotativas=lastPoolResults
    .map(p=>p.sym)
    .filter(s=>!userPinned.has(s))
    .slice(0,ROT_SLOTS);
  return {order:[...PINNED, ...pinnedPool, ...rotativas], rotativas, pinnedPool};
}

function buildAndRender(){
  const {order}=buildOrder();
  renderWatch(order);
  if(!activeSym || !order.includes(activeSym)) selectCoin(order[0]);
  else selectCoin(activeSym);
}

function pinCoin(sym){ if(PINNED.includes(sym))return; userPinned.add(sym); savePinned(); buildAndRender(); }
function unpinCoin(sym){ userPinned.delete(sym); savePinned(); buildAndRender(); }

function renderWatch(order){
  const w=document.getElementById('watch');
  w.innerHTML=order.map(sym=>{
    const s=cache[sym];const base=sym.replace('USDT','');
    const isBase=PINNED.includes(sym);
    const isUserPinned=userPinned.has(sym)&&!isBase;
    const cat = isBase?'base':(isUserPinned?'user':'rot');
    const tagHtml = isBase?'<span class="pinned">★ fixo</span>'
                  : isUserPinned?'<span class="userpin">📌 fixada</span>'
                  : '<span class="rot">⟳ rotativa</span>';
    const chg=((s.price-s.series.data[s.series.data.length-2].close)/s.series.data[s.series.data.length-2].close*100);
    const txt={buy:'COMPRA',sell:'VENDA',wait:'AGUARDAR'}[s.signal];
    const prazo=s.horizon&&s.horizon.valid?fmtHorizon(s.horizon.base,s.horizon.tfHours):null;
    let actionBtn='';
    if(isUserPinned) actionBtn=`<button class="pinbtn unpin" data-act="unpin" data-sym="${sym}">✕ Soltar</button>`;
    else if(!isBase) actionBtn=`<button class="pinbtn" data-act="pin" data-sym="${sym}">📌 Fixar</button>`;
    return `<div class="scard ${s.signal} ${cat} ${sym===activeSym?'active':''}" data-sym="${sym}">
      <div class="glow"></div>
      <div class="top"><span class="coin">${base}</span>${tagHtml}</div>
      <div class="price">$${fmt(s.price)}</div>
      <div class="chg ${chg>=0?'up':'down'}">${chg>=0?'+':''}${chg.toFixed(2)}% (1d)</div>
      <div class="sigbadge ${s.signal}">${txt}</div>
      <div class="conf">${s.bulls} altistas · ${s.bears} baixistas</div>
      <div class="lvls">
        <div class="l"><span class="k">Stop</span><span class="down">$${fmt(s.stop)}</span></div>
        <div class="l"><span class="k">Alvo</span><span class="up">$${fmt(s.target)}</span></div>
        <div class="l"><span class="k">R:R</span><span>${s.rr?s.rr.toFixed(2):'—'}</span></div>
        <div class="l"><span class="k">Prazo p/ alvo</span><span class="${s.horizon&&s.horizon.weak?'flat':''}">${prazo||'—'}</span></div>
      </div>
      ${actionBtn}
    </div>`;
  }).join('');
  // clique no card = abrir detalhamento
  w.querySelectorAll('.scard').forEach(c=>c.onclick=()=>selectCoin(c.dataset.sym));
  // botões fixar/soltar (não disparam o clique do card)
  w.querySelectorAll('.pinbtn').forEach(b=>b.onclick=ev=>{
    ev.stopPropagation();
    if(b.dataset.act==='pin') pinCoin(b.dataset.sym); else unpinCoin(b.dataset.sym);
  });
}

/* ---------- detalhamento ---------- */
let charts=null;
function initCharts(){
  const opt={layout:{background:{type:'solid',color:'transparent'},textColor:'#7d8a99',fontFamily:'JetBrains Mono'},
    grid:{vertLines:{color:'rgba(34,42,51,.6)'},horzLines:{color:'rgba(34,42,51,.6)'}},
    rightPriceScale:{borderColor:'#222a33'},timeScale:{borderColor:'#222a33',timeVisible:TF==='4h'},
    crosshair:{mode:LightweightCharts.CrosshairMode.Normal}};
  const pc=LightweightCharts.createChart(document.getElementById('priceChart'),opt);
  const rc=LightweightCharts.createChart(document.getElementById('rsiChart'),{...opt});
  const mc=LightweightCharts.createChart(document.getElementById('macdChart'),{...opt});
  const candle=pc.addCandlestickSeries({upColor:'#16c784',downColor:'#ea3943',borderUpColor:'#16c784',borderDownColor:'#ea3943',wickUpColor:'#16c784',wickDownColor:'#ea3943'});
  const c20=pc.addLineSeries({color:'#4d8dff',lineWidth:1.5,priceLineVisible:false,lastValueVisible:false});
  const c50=pc.addLineSeries({color:'#f0b90b',lineWidth:1.5,priceLineVisible:false,lastValueVisible:false});
  const c200=pc.addLineSeries({color:'#b57bff',lineWidth:1.5,priceLineVisible:false,lastValueVisible:false});
  const bu=pc.addLineSeries({color:'rgba(125,138,153,.5)',lineWidth:1,lineStyle:2,priceLineVisible:false,lastValueVisible:false});
  const bl=pc.addLineSeries({color:'rgba(125,138,153,.5)',lineWidth:1,lineStyle:2,priceLineVisible:false,lastValueVisible:false});
  const vol=pc.addHistogramSeries({priceScaleId:'vol',priceFormat:{type:'volume'},lastValueVisible:false});
  pc.priceScale('vol').applyOptions({scaleMargins:{top:0.82,bottom:0}});
  const rl=rc.addLineSeries({color:'#f0b90b',lineWidth:1.5,priceLineVisible:false});
  const r70=rc.addLineSeries({color:'rgba(234,57,67,.4)',lineWidth:1,lineStyle:2,lastValueVisible:false,priceLineVisible:false});
  const r30=rc.addLineSeries({color:'rgba(22,199,132,.4)',lineWidth:1,lineStyle:2,lastValueVisible:false,priceLineVisible:false});
  const mh=mc.addHistogramSeries({priceLineVisible:false});
  const ml=mc.addLineSeries({color:'#4d8dff',lineWidth:1.5,priceLineVisible:false,lastValueVisible:false});
  const msg=mc.addLineSeries({color:'#f0b90b',lineWidth:1.5,priceLineVisible:false,lastValueVisible:false});
  let sync=false;
  [pc,rc,mc].forEach(src=>src.timeScale().subscribeVisibleLogicalRangeChange(rg=>{if(sync||!rg)return;sync=true;[pc,rc,mc].forEach(t=>{if(t!==src)t.timeScale().setVisibleLogicalRange(rg);});sync=false;}));
  charts={pc,rc,mc,candle,c20,c50,c200,bu,bl,vol,rl,r70,r30,mh,ml,msg,priceLines:[]};
}

async function selectCoin(sym){
  activeSym=sym;
  document.querySelectorAll('.scard').forEach(c=>c.classList.toggle('active',c.dataset.sym===sym));
  document.getElementById('detailTitle').textContent=sym.replace('USDT','')+' · detalhamento ('+TF.toUpperCase()+')';
  if(!charts)initCharts();
  // se TF != 1d, busca série específica; senão usa cache
  let sig;
  if(TF==='1d'&&cache[sym]) sig=cache[sym];
  else { try{const d=await getKlines(sym,TF,TF==='4h'?500:400);sig=computeSignal(d,TF_HOURS[TF]);}catch(e){document.getElementById('err').textContent=e.message;document.getElementById('err').style.display='block';return;} }
  drawDetail(sig);
}

function drawDetail(sig){
  const {data,s20,s50,s200,bbU,bbL,r,m}=sig.series;
  const T=data.map(d=>d.time);
  const line=arr=>data.map((d,i)=>arr[i]==null?null:{time:d.time,value:arr[i]}).filter(Boolean);
  charts.candle.setData(data);
  charts.c20.setData(line(s20));charts.c50.setData(line(s50));charts.c200.setData(line(s200));
  charts.bu.setData(line(bbU));charts.bl.setData(line(bbL));
  charts.vol.setData(data.map(d=>({time:d.time,value:d.volume,color:d.close>=d.open?'rgba(22,199,132,.4)':'rgba(234,57,67,.4)'})));
  charts.rl.setData(line(r));
  charts.r70.setData([{time:T[0],value:70},{time:T[T.length-1],value:70}]);
  charts.r30.setData([{time:T[0],value:30},{time:T[T.length-1],value:30}]);
  charts.ml.setData(line(m.line));charts.msg.setData(line(m.sig));
  charts.mh.setData(data.map((d,i)=>m.hist[i]==null?null:{time:d.time,value:m.hist[i],color:m.hist[i]>=0?'rgba(22,199,132,.55)':'rgba(234,57,67,.55)'}).filter(Boolean));
  // price lines stop/alvo
  charts.priceLines.forEach(pl=>charts.candle.removePriceLine(pl));charts.priceLines=[];
  charts.priceLines.push(charts.candle.createPriceLine({price:sig.target,color:'rgba(22,199,132,.7)',lineWidth:1,lineStyle:2,axisLabelVisible:true,title:'ALVO'}));
  charts.priceLines.push(charts.candle.createPriceLine({price:sig.stop,color:'rgba(234,57,67,.7)',lineWidth:1,lineStyle:2,axisLabelVisible:true,title:'STOP'}));
  if(sig.supBelow)charts.priceLines.push(charts.candle.createPriceLine({price:sig.supBelow.v,color:'rgba(22,199,132,.35)',lineWidth:1,lineStyle:3,axisLabelVisible:false,title:'S'}));
  if(sig.resAbove)charts.priceLines.push(charts.candle.createPriceLine({price:sig.resAbove.v,color:'rgba(234,57,67,.35)',lineWidth:1,lineStyle:3,axisLabelVisible:false,title:'R'}));
  charts.pc.timeScale().fitContent();charts.rc.timeScale().fitContent();charts.mc.timeScale().fitContent();

  // plano
  const txt={buy:'SINAL DE COMPRA',sell:'SINAL DE VENDA',wait:'AGUARDAR'}[sig.signal];
  const h=sig.horizon||{};
  const horizonBase = h.valid?fmtHorizon(h.base,h.tfHours):null;
  const hFast=h.valid?fmtHorizon(h.fast,h.tfHours):null, hSlow=h.valid?fmtHorizon(h.slow,h.tfHours):null;
  const horizonRange = (hFast&&hSlow&&hFast!==hSlow)?`${hFast} a ${hSlow}`:null;
  document.getElementById('plan').innerHTML=`
    <div class="sigbadge ${sig.signal}">${txt}</div>
    <div class="grid2">
      <div class="cell"><div class="k">Preço atual</div><div class="v">$${fmt(sig.price)}</div></div>
      <div class="cell"><div class="k">Placar</div><div class="v ${sig.score>0?'up':sig.score<0?'down':'flat'}">${sig.score>0?'+':''}${sig.score}</div></div>
      <div class="cell"><div class="k">Stop (risco)</div><div class="v down">$${fmt(sig.stop)}</div></div>
      <div class="cell"><div class="k">Alvo (liquidação)</div><div class="v up">$${fmt(sig.target)}</div></div>
    </div>
    <div class="rr">Risco × Retorno: <b>${sig.rr?sig.rr.toFixed(2)+' : 1':'—'}</b> · ATR ${sig.atrPct?sig.atrPct.toFixed(2)+'%':'—'} por candle</div>
    <div class="rr">Prazo estimado até o alvo: <b>${horizonBase||'indefinido'}</b>${horizonRange?` · faixa ${horizonRange}`:''}${sig.horizon&&sig.horizon.weak?' · tendência fraca p/ o alvo, prazo incerto':''}</div>`;
  document.getElementById('signals').innerHTML=sig.sigs.map(s=>`
    <div class="sig ${s.state}"><span class="pill">${s.state==='bull'?'ALTA':s.state==='bear'?'BAIXA':'NEUTRO'}</span>
    <div class="body"><div class="name">${s.name}</div><div class="detail">${s.detail}</div></div></div>`).join('');
}

document.querySelectorAll('#tfGroup button').forEach(b=>b.onclick=()=>{
  document.querySelectorAll('#tfGroup button').forEach(x=>x.classList.remove('active'));b.classList.add('active');TF=b.dataset.tf;
  if(charts){charts.pc.applyOptions({timeScale:{timeVisible:TF==='4h'}});}
  if(activeSym)selectCoin(activeSym);
});
document.getElementById('scanBtn').onclick=scan;
window.addEventListener('load',scan);
window.addEventListener('resize',()=>{if(charts){charts.pc.timeScale().fitContent();charts.rc.timeScale().fitContent();charts.mc.timeScale().fitContent();}});
</script>
</body>
</html>
