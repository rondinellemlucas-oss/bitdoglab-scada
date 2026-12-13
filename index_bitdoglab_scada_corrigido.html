<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>BitDogLab SCADA | MQTT</title>
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
:root{--bg:#0b1220;--panel:#121d30;--panel2:#18263d;--line:#263852;--txt:#e8eef8;--muted:#8ea1bb;--green:#25c685;--red:#f36b76;--amber:#f3b84b;--blue:#62a7ff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--txt);font:15px system-ui,-apple-system,Segoe UI,sans-serif}header{display:flex;align-items:center;justify-content:space-between;padding:18px 24px;border-bottom:1px solid var(--line);background:#0e1728;position:sticky;top:0;z-index:3}.brand{font-weight:800;letter-spacing:.08em}.brand span{color:var(--green)}.status{font-size:12px;padding:7px 11px;border-radius:30px;background:#263247;color:var(--muted)}.status.on{background:#123d32;color:#7ce4b9}.wrap{max-width:1250px;margin:auto;padding:22px}.toolbar{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:18px}.toolbar button,.btn{border:1px solid var(--line);border-radius:9px;background:var(--panel2);color:var(--txt);padding:10px 14px;cursor:pointer}.primary{background:#126b50!important;border-color:#198b68!important}.danger{background:#572630!important;border-color:#8a3947!important}.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}.card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:17px;min-width:0}.k{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.08em}.v{font-size:30px;font-weight:750;margin:7px 0}.unit{font-size:13px;color:var(--muted)}.section{margin:22px 0 12px;font-size:14px;color:#b8c8dc;text-transform:uppercase;letter-spacing:.1em}.two{display:grid;grid-template-columns:1.5fr 1fr;gap:14px}.chartbox{height:260px}.rows{display:grid;grid-template-columns:1fr 1fr;gap:10px}.rowitem{display:flex;justify-content:space-between;align-items:center;padding:12px;background:var(--panel2);border-radius:9px}.muted{color:var(--muted);font-size:12px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.log{height:170px;overflow:auto;font:12px ui-monospace,monospace;color:#a9bdd5;background:#09101c;padding:12px;border-radius:9px;white-space:pre-wrap}.modal{position:fixed;inset:0;background:#000a;display:none;place-items:center;padding:18px;z-index:5}.modal.show{display:grid}.dialog{max-width:560px;width:100%;background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:22px}.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{display:flex;flex-direction:column;gap:6px;margin:9px 0}.field label{font-size:12px;color:var(--muted)}input{background:#0a1423;border:1px solid var(--line);border-radius:8px;padding:11px;color:var(--txt);width:100%}.note{font-size:12px;color:var(--muted);line-height:1.5;margin-top:12px}.remember{display:flex;align-items:center;gap:9px;font-size:13px;color:var(--txt);margin-top:14px}.alarm{color:var(--amber)}
.table-wrap{width:100%;overflow-x:auto}
.consumption-table{width:100%;border-collapse:collapse;min-width:650px}
.consumption-table th,.consumption-table td{text-align:left;padding:13px 12px;border-bottom:1px solid var(--line)}
.consumption-table th{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.05em}
.consumption-table td{font-size:14px}
.progress-track{height:9px;min-width:90px;background:#263852;border-radius:20px;overflow:hidden;margin-bottom:5px}
.progress-fill{height:100%;width:0;background:var(--green);border-radius:20px;transition:width .3s ease}
@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.two{grid-template-columns:1fr}}@media(max-width:480px){header{padding:14px}.wrap{padding:14px}.v{font-size:25px}.formgrid{grid-template-columns:1fr}.rows{grid-template-columns:1fr}}
</style></head>
<body>
<header><div><div class="brand">BITDOGLAB <span>SCADA</span></div><div class="muted" id="clock">--/--/---- --:--:--</div></div><div id="conn" class="status">DESCONECTADO</div></header>
<main class="wrap">
<div class="toolbar"><div><b id="deviceTitle">Dispositivo: bitdoglab-v6-01</b><div class="muted" id="lastUpdate">Aguardando telemetria</div></div><div style="flex:1"></div><button onclick="openConfig()">⚙ Configurar conexão</button><button class="primary" onclick="connectBroker()">Conectar MQTT</button><button onclick="disconnectBroker()">Desconectar</button></div>
<div class="section">Visão geral do processo</div>
<div class="grid">
<div class="card"><div class="k">Peso medido</div><div class="v" id="weight">—</div><div class="unit">gramas</div></div>
<div class="card"><div class="k">Animal identificado</div><div class="v" id="animal" style="font-size:24px">—</div><div class="unit">Última identificação RFID</div></div>
<div class="card"><div class="k">Consumo</div><div class="v" id="consumption">—</div><div class="unit">ml</div></div>
<div class="card"><div class="k">Consumo total diário</div><div class="v" id="totalConsumption">0,0</div><div class="unit">ml ingeridos pelos três animais</div></div>
</div>

<div class="section">Acompanhamento diário por animal</div>
<div class="card">
  <div class="table-wrap">
    <table class="consumption-table">
      <thead>
        <tr>
          <th>Animal</th>
          <th>Meta diária</th>
          <th>Consumo ingerido</th>
          <th>Falta ingerir</th>
          <th>Última ingestão – data</th>
          <th>Última ingestão – hora</th>
          <th>Progresso</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>BELA</strong></td>
          <td>140 ml</td>
          <td id="belaConsumed">0,0 ml</td>
          <td id="belaRemaining">140,0 ml</td>
          <td id="belaDate">—</td><td id="belaTime">—</td>
          <td><div class="progress-track"><div id="belaProgress" class="progress-fill"></div></div><small id="belaPercent">0%</small></td>
        </tr>
        <tr>
          <td><strong>PANDORA</strong></td>
          <td>160 ml</td>
          <td id="pandoraConsumed">0,0 ml</td>
          <td id="pandoraRemaining">160,0 ml</td>
          <td id="pandoraDate">—</td><td id="pandoraTime">—</td>
          <td><div class="progress-track"><div id="pandoraProgress" class="progress-fill"></div></div><small id="pandoraPercent">0%</small></td>
        </tr>
        <tr>
          <td><strong>THOR</strong></td>
          <td>270 ml</td>
          <td id="thorConsumed">0,0 ml</td>
          <td id="thorRemaining">270,0 ml</td>
          <td id="thorDate">—</td><td id="thorTime">—</td>
          <td><div class="progress-track"><div id="thorProgress" class="progress-fill"></div></div><small id="thorPercent">0%</small></td>
        </tr>
      </tbody>
    </table>
  </div>
  <p class="note">As metas são individuais e diárias. O consumo e o saldo restante são atualizados conforme os campos de telemetria recebidos do dispositivo.</p>
</div>

<div class="section">Histórico de ingestões</div>
<div class="card">
  <div class="table-wrap">
    <table class="consumption-table" style="min-width:560px">
      <thead><tr><th>Animal</th><th>Data</th><th>Horário</th><th>Consumo nesta ingestão</th><th>Total diário após ingestão</th></tr></thead>
      <tbody id="drinkHistory"><tr><td colspan="5" class="muted">Aguardando registro de ingestão.</td></tr></tbody>
    </table>
  </div>
  <p class="note">Cada linha representa um evento MQTT de consumo recebido pelo painel.</p>
</div>

<div class="two"><div><div class="section">Tendência de peso</div><div class="card chartbox"><canvas id="trend"></canvas></div></div><div><div class="section">Comunicação e estado</div><div class="card"><div class="rows"><div class="rowitem"><span>Broker MQTT</span><b id="brokerState">OFFLINE</b></div><div class="rowitem"><span>Dispositivo</span><b id="deviceState">—</b></div><div class="rowitem"><span>Uptime</span><b id="uptime">—</b></div><div class="rowitem"><span>Último pacote</span><b id="age">—</b></div></div></div></div></div>

<p class="note">SCADA demonstrativo para prototipagem. Não é sistema de segurança funcional nem deve comandar máquinas ou processos críticos sem projeto, análise de risco, intertravamentos independentes e validação.</p>
</main>
<div class="modal" id="modal"><div class="dialog"><h2>Conexão MQTT segura</h2><div class="formgrid"><div class="field"><label>Endpoint WSS (host)</label><input id="host" placeholder="xxxxxxxx.emqxsl.com"></div><div class="field"><label>Porta WSS</label><input id="port" value="8084"></div><div class="field"><label>Path WebSocket</label><input id="path" value="/mqtt"></div><div class="field"><label>Device ID</label><input id="device" value="bitdoglab-v6-01"></div><div class="field"><label>Usuário MQTT</label><input id="user" autocomplete="username"></div><div class="field"><label>Senha MQTT</label><input id="pass" type="password" autocomplete="current-password"></div></div><label class="remember"><input id="remember" type="checkbox" style="width:auto"> Lembrar endpoint, usuário e senha neste dispositivo e conectar automaticamente</label><p class="note">Ao marcar esta opção, os dados serão salvos no armazenamento local deste navegador. A senha ficará acessível a quem tiver acesso ao navegador/dispositivo. Use somente em aparelho pessoal protegido por senha. Sem marcar, os dados ficam apenas nesta sessão.</p><div class="actions"><button class="primary" onclick="saveConfig()">Salvar e conectar</button><button onclick="closeConfig()">Fechar</button><button onclick="forgetConfig()">Esquecer dados salvos</button></div></div></div>
<script>
let client=null, cfg={host:'',port:'8084',path:'/mqtt',device:'bitdoglab-v6-01',user:'',pass:''}, lastPacket=0, chart;
const STORAGE_KEY='bitdoglab_scada_mqtt_config_v1';
const $=id=>document.getElementById(id); const base=()=>`bitdoglab/${cfg.device}`;
function log(s){const el=$('log');if(el){el.textContent=`[${new Date().toLocaleTimeString()}] ${s}\\n`+el.textContent;}else{console.info('[SCADA]',s);}}
function openConfig(){for(const k of Object.keys(cfg))$(k).value=cfg[k];$('remember').checked=false;$('modal').classList.add('show')}
function closeConfig(){$('modal').classList.remove('show')}
function loadSavedConfig(){
  try{
    const saved=localStorage.getItem(STORAGE_KEY);
    if(!saved)return false;
    const data=JSON.parse(saved);
    if(!data.remember||!data.host||!data.user||!data.pass)return false;
    cfg={...cfg,...data};
    $('deviceTitle').textContent='Dispositivo: '+cfg.device;
    log('Configuração recuperada deste dispositivo. Conectando automaticamente…');
    return true;
  }catch(e){log('Não foi possível recuperar a configuração salva.');return false;}
}
function saveConfig(){
  for(const k of Object.keys(cfg))cfg[k]=$(k).value.trim();
  $('deviceTitle').textContent='Dispositivo: '+cfg.device;
  if($('remember').checked){
    try{
      localStorage.setItem(STORAGE_KEY,JSON.stringify({...cfg,remember:true}));
      log('Configuração salva neste dispositivo para as próximas visitas.');
    }catch(e){log('Não foi possível salvar neste navegador.');}
  }else{
    localStorage.removeItem(STORAGE_KEY);
    log('Configuração mantida somente nesta sessão.');
  }
  closeConfig();
  connectBroker();
}
function forgetConfig(){
  localStorage.removeItem(STORAGE_KEY);
  cfg={host:'',port:'8084',path:'/mqtt',device:'bitdoglab-v6-01',user:'',pass:''};
  for(const k of Object.keys(cfg))$(k).value=cfg[k];
  $('remember').checked=false;
  if(client){client.end(true);client=null;}
  setConn(false);
  log('Dados salvos removidos deste dispositivo.');
}
function setConn(on){$('conn').textContent=on?'CONECTADO':'DESCONECTADO';$('conn').className='status'+(on?' on':'');$('brokerState').textContent=on?'ONLINE':'OFFLINE';}
function connectBroker(){if(client){client.end(true)} if(!cfg.host){openConfig();return} const url=`wss://${cfg.host}:${cfg.port}${cfg.path.startsWith('/')?cfg.path:'/'} ` .trim();log('Conectando em '+url);client=mqtt.connect(url,{username:cfg.user,password:cfg.pass,clientId:'web-'+Math.random().toString(16).slice(2),clean:true,connectTimeout:10000,reconnectPeriod:3000,keepalive:30});client.on('connect',()=>{setConn(true);log('Sessão MQTT estabelecida.');client.subscribe([base()+'/status',base()+'/telemetry',base()+'/event'],{qos:0});});client.on('reconnect',()=>log('Tentando reconectar…'));client.on('close',()=>setConn(false));client.on('error',e=>{log('Erro MQTT: '+e.message);setConn(false)});client.on('message',(topic,payload)=>handleMessage(topic,payload.toString()));}
function disconnectBroker(){if(client)client.end(true);client=null;setConn(false);log('Desconectado pelo operador.');}
function sendCommand(suffix,value){if(!client||!client.connected){log('Comando não enviado: broker desconectado.');return}const topic=base()+'/'+suffix;client.publish(topic,value,{qos:1,retain:false},err=>log(err?'Falha no comando: '+err.message:'Comando enviado: '+topic+' = '+value));}
function fmt(v,d=1){return v===null||v===undefined?'—':Number(v).toFixed(d).replace('.',',')}
const DAILY_GOALS = { bela:140, pandora:160, thor:270 };
const animalConsumption = { bela:0, pandora:0, thor:0 };

function formatMl(value){
  const n=Number(value);
  return Number.isFinite(n) ? n.toFixed(1).replace('.',',') : '0,0';
}

function renderAnimalConsumption(){
  let total=0;
  for(const animal of Object.keys(DAILY_GOALS)){
    const consumed=Math.max(0,Number(animalConsumption[animal])||0);
    const goal=DAILY_GOALS[animal];
    const remaining=Math.max(0,goal-consumed);
    const percent=goal>0 ? Math.min(100,(consumed/goal)*100) : 0;
    total+=consumed;
    $(animal+'Consumed').textContent=formatMl(consumed)+' ml';
    $(animal+'Remaining').textContent=formatMl(remaining)+' ml';
    $(animal+'Progress').style.width=percent.toFixed(1)+'%';
    $(animal+'Percent').textContent=percent.toFixed(0)+'%';
  }
  $('totalConsumption').textContent=formatMl(total);
  $('consumption').textContent=formatMl(total);
}

function updateAnimalConsumption(data){
  let changed=false;
  for(const animal of Object.keys(DAILY_GOALS)){
    const key='consumo_'+animal+'_ml';
    if(data[key]!==undefined && data[key]!==null && Number.isFinite(Number(data[key]))){
      animalConsumption[animal]=Math.max(0,Number(data[key]));
      changed=true;
    }
  }
  if(changed)renderAnimalConsumption();
}

const lastDrink = { bela:{date:'—',time:'—'}, pandora:{date:'—',time:'—'}, thor:{date:'—',time:'—'} };
function addDrinkHistory(animal,date,time,amount,dailyTotal){
  const body=$('drinkHistory');
  if(!body)return;
  if(body.children.length===1 && body.textContent.includes('Aguardando'))body.innerHTML='';
  const tr=document.createElement('tr');
  const values=[String(animal).toUpperCase(),date,time,
    amount===null?'Não informado':formatMl(amount)+' ml',
    dailyTotal===null?'—':formatMl(dailyTotal)+' ml'];
  values.forEach(value=>{const td=document.createElement('td');td.textContent=value;tr.appendChild(td);});
  body.prepend(tr);
  while(body.children.length>100)body.removeChild(body.lastElementChild);
}
const lastEventDaily={bela:null,pandora:null,thor:null};
function getEventAmount(data,previousDaily,currentDaily){
  for(const field of ['consumo_ml','volume_ml','quantidade_ml','ml','consumo_evento_ml']){
    if(data[field]!==undefined && data[field]!==null && Number.isFinite(Number(data[field])))return Math.max(0,Number(data[field]));
  }
  if(currentDaily!==null && previousDaily!==null)return Math.max(0,currentDaily-previousDaily);
  return null;
}
function updateClock(){
  $('clock').textContent=new Date().toLocaleString('pt-BR');
}
function updateLastDrink(animal,data){
  const key=String(animal||'').toLowerCase();
  if(!Object.prototype.hasOwnProperty.call(lastDrink,key))return;
  const date=data.data||new Date().toLocaleDateString('pt-BR');
  const time=data.hora||new Date().toLocaleTimeString('pt-BR');
  lastDrink[key]={date,time};
  $(key+'Date').textContent=date;
  $(key+'Time').textContent=time;
}

function handleMessage(topic,msg){
  lastPacket=Date.now();
  $('lastUpdate').textContent='Última atualização: '+new Date().toLocaleString('pt-BR');
  $('age').textContent='agora';

  let data;
  try{data=JSON.parse(msg)}catch(e){
    if(topic.endsWith('/status')){
      $('deviceState').textContent=msg.toUpperCase();
      return;
    }
    log('Payload não JSON em '+topic+': '+msg);
    return;
  }

  if(topic.endsWith('/status')){
    $('deviceState').textContent=(data.status||'ONLINE').toString().toUpperCase();
    log('Status do dispositivo: '+(data.status||'online'));
    return;
  }

  if(topic.endsWith('/telemetry')){
    const peso = data.peso_g ?? data.weight_g;
    const animalAtivo = data.animal_ativo ?? data.animal;
    if(peso!==undefined && peso!==null){
      $('weight').textContent=fmt(peso);
      addPoint(Number(peso));
    }
    if(animalAtivo){
      $('animal').textContent=animalAtivo;
    }

    // O firmware envia o consumo diário em ml em campos individuais por animal.
    let consumo = null;
    if(animalAtivo){
      const chave = 'consumo_'+String(animalAtivo).toLowerCase()+'_ml';
      if(data[chave]!==undefined) consumo=data[chave];
    }
    if(consumo===null){
      const candidatos=['consumo_bela_ml','consumo_pandora_ml','consumo_thor_ml'];
      const valores=candidatos.filter(k=>data[k]!==undefined).map(k=>Number(data[k])||0);
      if(valores.length) consumo=valores.reduce((a,b)=>a+b,0);
    }
    if(consumo!==null) $('consumption').textContent=fmt(consumo);

    updateAnimalConsumption(data);
    $('uptime').textContent=data.uptime_s===undefined?'—':Math.floor(data.uptime_s/60)+' min';
    $('deviceState').textContent='ONLINE';
    log('Telemetria recebida: '+msg);
  }else if(topic.endsWith('/event')){
    if(data.animal)$('animal').textContent=data.animal;
    if(data.tipo==='consumo_registrado' && data.animal){
      const animalKey=String(data.animal).toLowerCase();
      if(Object.prototype.hasOwnProperty.call(DAILY_GOALS,animalKey)){
        const previousDaily=lastEventDaily[animalKey];
        const hasDaily=data.consumo_diario_ml!==undefined && data.consumo_diario_ml!==null && Number.isFinite(Number(data.consumo_diario_ml));
        const currentDaily=hasDaily?Math.max(0,Number(data.consumo_diario_ml)):null;
        const amount=getEventAmount(data,hasDaily?previousDaily:null,currentDaily);
        if(hasDaily){animalConsumption[animalKey]=currentDaily;renderAnimalConsumption();lastEventDaily[animalKey]=currentDaily;}
        updateLastDrink(data.animal,data);
        addDrinkHistory(data.animal,data.data||new Date().toLocaleDateString('pt-BR'),
          data.hora||new Date().toLocaleTimeString('pt-BR'),amount,currentDaily);
      }
    }
    $('deviceState').textContent='ONLINE';
  }
}
function addPoint(v){
  if(!chart || !Number.isFinite(v))return;
  const t=new Date().toLocaleTimeString();
  chart.data.labels.push(t);
  chart.data.datasets[0].data.push(v);
  if(chart.data.labels.length>30){chart.data.labels.shift();chart.data.datasets[0].data.shift();}
  chart.update('none');
}

function initChart(){
  if(typeof Chart==='undefined'){
    log('Biblioteca do gráfico indisponível. O restante do painel continuará funcionando.');
    return;
  }
  try{
    chart=new Chart($('trend'),{
      type:'line',
      data:{labels:[],datasets:[{label:'Peso (g)',data:[],borderColor:'#25c685',backgroundColor:'#25c68522',fill:true,tension:.25,pointRadius:2}]},
      options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:'#b8c8dc'}}},scales:{x:{ticks:{color:'#8ea1bb',maxTicksLimit:6},grid:{color:'#263852'}},y:{ticks:{color:'#8ea1bb'},grid:{color:'#263852'}}}}
    });
  }catch(e){chart=null;log('Falha ao iniciar gráfico: '+e.message);}
}

renderAnimalConsumption();
updateClock();
setInterval(updateClock,1000);
initChart();
if(loadSavedConfig()){connectBroker();}else{openConfig();}
setInterval(()=>{if(lastPacket){$('age').textContent=Math.floor((Date.now()-lastPacket)/1000)+' s';if(Date.now()-lastPacket>20000)$('deviceState').textContent='SEM DADOS';}},2000);
</script></body></html>
