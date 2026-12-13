[index_bitdoglab_scada_corrigido (1).html](https://github.com/user-attachments/files/36294677/index_bitdoglab_scada_corrigido.1.html)
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>BitDogLab SCADA | MQTT</title>
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
:root{--bg:#0b1220;--panel:#121d30;--panel2:#18263d;--line:#263852;--txt:#e8eef8;--muted:#8ea1bb;--green:#25c685;--red:#f36b76;--amber:#f3b84b;--blue:#62a7ff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--txt);font:15px system-ui,-apple-system,Segoe UI,sans-serif}header{display:flex;align-items:center;justify-content:space-between;padding:18px 24px;border-bottom:1px solid var(--line);background:#0e1728;position:sticky;top:0;z-index:3}.brand{font-weight:800;letter-spacing:.08em}.brand span{color:var(--green)}.status{font-size:12px;padding:7px 11px;border-radius:30px;background:#263247;color:var(--muted)}.status.on{background:#123d32;color:#7ce4b9}.wrap{max-width:1250px;margin:auto;padding:22px}.toolbar{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:18px}.toolbar button,.btn{border:1px solid var(--line);border-radius:9px;background:var(--panel2);color:var(--txt);padding:10px 14px;cursor:pointer}.primary{background:#126b50!important;border-color:#198b68!important}.danger{background:#572630!important;border-color:#8a3947!important}.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}.card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:17px;min-width:0}.k{font-size:12px;color:var(--muted);text-transform:uppercase;letter-spacing:.08em}.v{font-size:30px;font-weight:750;margin:7px 0}.unit{font-size:13px;color:var(--muted)}.section{margin:22px 0 12px;font-size:14px;color:#b8c8dc;text-transform:uppercase;letter-spacing:.1em}.two{display:grid;grid-template-columns:1.5fr 1fr;gap:14px}.chartbox{height:260px}.rows{display:grid;grid-template-columns:1fr 1fr;gap:10px}.rowitem{display:flex;justify-content:space-between;align-items:center;padding:12px;background:var(--panel2);border-radius:9px}.muted{color:var(--muted);font-size:12px}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.log{height:170px;overflow:auto;font:12px ui-monospace,monospace;color:#a9bdd5;background:#09101c;padding:12px;border-radius:9px;white-space:pre-wrap}.modal{position:fixed;inset:0;background:#000a;display:none;place-items:center;padding:18px;z-index:5}.modal.show{display:grid}.dialog{max-width:560px;width:100%;background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:22px}.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{display:flex;flex-direction:column;gap:6px;margin:9px 0}.field label{font-size:12px;color:var(--muted)}input{background:#0a1423;border:1px solid var(--line);border-radius:8px;padding:11px;color:var(--txt);width:100%}.note{font-size:12px;color:var(--muted);line-height:1.5;margin-top:12px}.remember{display:flex;align-items:center;gap:9px;font-size:13px;color:var(--txt);margin-top:14px}.alarm{color:var(--amber)}@media(max-width:850px){.grid{grid-template-columns:repeat(2,1fr)}.two{grid-template-columns:1fr}}@media(max-width:480px){header{padding:14px}.wrap{padding:14px}.v{font-size:25px}.formgrid{grid-template-columns:1fr}.rows{grid-template-columns:1fr}}
</style></head>
<body>
<header><div class="brand">BITDOGLAB <span>SCADA</span></div><div id="conn" class="status">DESCONECTADO</div></header>
<main class="wrap">
<div class="toolbar"><div><b id="deviceTitle">Dispositivo: bitdoglab-v6-01</b><div class="muted" id="lastUpdate">Aguardando telemetria</div></div><div style="flex:1"></div><button onclick="openConfig()">⚙ Configurar conexão</button><button class="primary" onclick="connectBroker()">Conectar MQTT</button><button onclick="disconnectBroker()">Desconectar</button></div>
<div class="section">Visão geral do processo</div>
<div class="grid">
<div class="card"><div class="k">Peso medido</div><div class="v" id="weight">—</div><div class="unit">gramas</div></div>
<div class="card"><div class="k">Animal identificado</div><div class="v" id="animal" style="font-size:24px">—</div><div class="unit">Última identificação RFID</div></div>
<div class="card"><div class="k">Consumo</div><div class="v" id="consumption">—</div><div class="unit">ml</div></div>
<div class="card"><div class="k">Sinal Wi-Fi</div><div class="v" id="rssi">—</div><div class="unit">dBm</div></div>
</div>
<div class="two"><div><div class="section">Tendência de peso</div><div class="card chartbox"><canvas id="trend"></canvas></div></div><div><div class="section">Comunicação e estado</div><div class="card"><div class="rows"><div class="rowitem"><span>Broker MQTT</span><b id="brokerState">OFFLINE</b></div><div class="rowitem"><span>Dispositivo</span><b id="deviceState">—</b></div><div class="rowitem"><span>Uptime</span><b id="uptime">—</b></div><div class="rowitem"><span>Último pacote</span><b id="age">—</b></div></div><div class="section">Comandos remotos</div><div class="actions"><button class="primary" onclick="sendCommand('cmd/led','on')">LED LIGAR</button><button onclick="sendCommand('cmd/led','off')">LED DESLIGAR</button><button class="primary" onclick="sendCommand('cmd/buzzer','on')">BUZZER LIGAR</button><button onclick="sendCommand('cmd/buzzer','off')">BUZZER DESLIGAR</button><button onclick="sendCommand('cmd/request','telemetry')">Solicitar leitura</button></div><p class="note alarm">Comandos são enviados pela internet. Use somente em bancada durante os testes.</p></div></div></div>
<div class="section">Eventos e diagnóstico</div><div class="card"><div class="log" id="log">Dashboard iniciado. Configure o broker EMQX Cloud para conectar.</div></div>
<p class="note">SCADA demonstrativo para prototipagem. Não é sistema de segurança funcional nem deve comandar máquinas ou processos críticos sem projeto, análise de risco, intertravamentos independentes e validação.</p>
</main>
<div class="modal" id="modal"><div class="dialog"><h2>Conexão MQTT segura</h2><div class="formgrid"><div class="field"><label>Endpoint WSS (host)</label><input id="host" placeholder="xxxxxxxx.emqxsl.com"></div><div class="field"><label>Porta WSS</label><input id="port" value="8084"></div><div class="field"><label>Path WebSocket</label><input id="path" value="/mqtt"></div><div class="field"><label>Device ID</label><input id="device" value="bitdoglab-v6-01"></div><div class="field"><label>Usuário MQTT</label><input id="user" autocomplete="username"></div><div class="field"><label>Senha MQTT</label><input id="pass" type="password" autocomplete="current-password"></div></div><label class="remember"><input id="remember" type="checkbox" style="width:auto"> Lembrar endpoint, usuário e senha neste dispositivo e conectar automaticamente</label><p class="note">Ao marcar esta opção, os dados serão salvos no armazenamento local deste navegador. A senha ficará acessível a quem tiver acesso ao navegador/dispositivo. Use somente em aparelho pessoal protegido por senha. Sem marcar, os dados ficam apenas nesta sessão.</p><div class="actions"><button class="primary" onclick="saveConfig()">Salvar e conectar</button><button onclick="closeConfig()">Fechar</button><button onclick="forgetConfig()">Esquecer dados salvos</button></div></div></div>
<script>
let client=null, cfg={host:'',port:'8084',path:'/mqtt',device:'bitdoglab-v6-01',user:'',pass:''}, lastPacket=0, chart;
const STORAGE_KEY='bitdoglab_scada_mqtt_config_v1';
const $=id=>document.getElementById(id); const base=()=>`bitdoglab/${cfg.device}`;
function log(s){$('log').textContent=`[${new Date().toLocaleTimeString()}] ${s}\\n`+$('log').textContent;}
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
function handleMessage(topic,msg){
  lastPacket=Date.now();
  $('lastUpdate').textContent='Última atualização: '+new Date().toLocaleTimeString();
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

    $('rssi').textContent=data.rssi_dbm!==undefined?data.rssi_dbm:'N/D';
    $('uptime').textContent=data.uptime_s===undefined?'—':Math.floor(data.uptime_s/60)+' min';
    $('deviceState').textContent='ONLINE';
    log('Telemetria recebida: '+msg);
  }else if(topic.endsWith('/event')){
    if(data.animal){
      $('animal').textContent=data.animal;
    }
    if(data.tipo==='consumo_registrado' && data.consumo_diario_ml!==undefined){
      $('consumption').textContent=fmt(data.consumo_diario_ml);
    }
    if(data.tipo==='animal_identificado' && data.animal){
      log('Animal identificado: '+data.animal);
    }else{
      log('EVENTO: '+msg);
    }
    $('deviceState').textContent='ONLINE';
  }
}
function addPoint(v){const t=new Date().toLocaleTimeString();chart.data.labels.push(t);chart.data.datasets[0].data.push(v);if(chart.data.labels.length>30){chart.data.labels.shift();chart.data.datasets[0].data.shift()}chart.update('none')}
chart=new Chart($('trend'),{type:'line',data:{labels:[],datasets:[{label:'Peso (g)',data:[],borderColor:'#25c685',backgroundColor:'#25c68522',fill:true,tension:.25,pointRadius:2}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:'#b8c8dc'}}},scales:{x:{ticks:{color:'#8ea1bb',maxTicksLimit:6},grid:{color:'#263852'}},y:{ticks:{color:'#8ea1bb'},grid:{color:'#263852'}}}}});
if(loadSavedConfig()){connectBroker();}else{openConfig();}setInterval(()=>{if(lastPacket){$('age').textContent=Math.floor((Date.now()-lastPacket)/1000)+' s';if(Date.now()-lastPacket>20000)$('deviceState').textContent='SEM DADOS'}},2000);
</script></body></html>
