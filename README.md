# Reservas-
para ${r.n} ${r.n>1?"personas":"persona"}.</p>
  ${r.disc?`<p class="ok"><b>${r.disc}% de descuento</b> aplicado. Muestra este código al llegar.</p>`:""}
  <p>Código: <b style="font-size:22px;letter-spacing:2px">${r.code}</b></p><button class="btn" onclick="v.done=null;v.time=null;R()">Nueva reserva</button></div>`}
  const d=disc(v.date);
  let h=`<h2>1. Elige el día</h2><div class="strip">`+days.map(x=>{const p=parse(x),q=disc(x);return `<button class="day ${x===v.date?"sel":""}" onclick="v.date='${x}';v.time=null;slotsUsed={};watchSlots();R()"><small>${DS[p.getDay()]}</small><b>${p.getDate()}</b><i>${q?"−"+q+"%":""}</i></button>`}).join("")+`</div>`;
  h+=`<h2>2. Personas</h2><div class="step"><button onclick="v.n=Math.max(1,v.n-1);v.time=null;R()">−</button><b style="font-size:20px">${v.n}</b><button onclick="v.n=Math.min(12,v.n+1);v.time=null;R()">+</button></div>`;
  h+=`<h2>3. Hora ${d?`<span class="ok">· ${d}% de descuento este día</span>`:""}</h2><div class="grid">`+cfg.slots.map(t=>{const off=slotPast(v.date,t)||cfg.cap-(slotsUsed[sid(v.date,t)]||0)<v.n;return `<button class="slot ${v.time===t?"sel":""}" ${off?"disabled":""} onclick="v.time='${t}';R()">${t}<small>${off?"completo":d?"−"+d+"%":" "}</small></button>`}).join("")+`</div>`;
  if(v.time)h+=`<h2>4. Tus datos</h2><div class="card"><label class="mu">Nombre</label><input value="${esc(v.name)}" oninput="v.name=this.value"><label class="mu">Teléfono</label><input type="tel" value="${esc(v.phone)}" oninput="v.phone=this.value"><div class="bad mu" style="min-height:18px">${esc(v.err)}</div><button class="btn" ${v.busy?"disabled":""} onclick="book()">Confirmar reserva</button></div>`;
  return h;
}
async function book(){
  const name=v.name.trim().slice(0,80),phone=v.phone.trim().slice(0,30);
  if(!name||phone.length<6){v.err="Completa nombre y teléfono.";R();return}
  v.busy=true;v.err="";R();
  const date=v.date,time=v.time,n=v.n,dsc=disc(date),code=Math.random().toString(36).slice(2,6).toUpperCase();
  const sref=db.collection("slots").doc(sid(date,time)),rref=db.collection("reservations").doc();
  try{
    await db.runTransaction(async tx=>{
      const s=await tx.get(sref),used=s.exists?s.data().used:0;
      if(used+n>cfg.cap)throw new Error("full");
      tx.set(sref,{date,time,used:used+n});
      tx.set(rref,{date,time,n,name,phone,code,disc:dsc,status:"pendiente",createdAt:firebase.firestore.FieldValue.serverTimestamp()});
    });
    v.done={date,time,n,name,code,disc:dsc};
  }catch(e){v.err=e.message==="full"?"Ese turno se acaba de llenar. Elige otro.":"No se pudo reservar. Inténtalo de nuevo.";v.time=null}
  v.busy=false;R();
}
function admin(){
  const list=v.res.filter(r=>v.fd==="all"||r.date===v.fd).sort((a,b)=>(a.date+a.time).localeCompare(b.date+b.time));
  const cov=list.filter(r=>r.status!=="cancelada").reduce((a,r)=>a+r.n,0);
  let h=`<h2>Reservas</h2><select onchange="v.fd=this.value;R()"><option value="all" ${v.fd==="all"?"selected":""}>Todas las fechas</option>`+days.map(x=>`<option value="${x}" ${v.fd===x?"selected":""}>${DN[parse(x).getDay()]} ${parse(x).getDate()}${x===days[0]?" (hoy)":""}</option>`).join("")+`</select><div class="mu">${list.length} reservas · ${cov} comensales</div>`;
  h+=list.length?list.map(r=>`<div class="card"><div class="row"><b>${esc(r.time)} · ${esc(r.name)} · ${r.n}p</b><span class="tag ${r.status==="cancelada"?"bad":r.status==="llegó"?"ok":""}">${esc(r.status)}</span></div>
  <div class="mu">${esc(r.date)} · <a href="tel:${esc(r.phone)}" style="color:inherit">${esc(r.phone)}</a> · ${esc(r.code)}${r.disc?" · −"+r.disc+"%":""}</div>
  <button class="sm" onclick="st('${r.id}','confirmada')">Confirmar</button><button class="sm" onclick="st('${r.id}','llegó')">Llegó</button><button class="sm" onclick="cancelR('${r.id}')">Cancelar</button></div>`).join(""):`<div class="card mu">Sin reservas.</div>`;
  h+=`<h2>Descuentos por día de la semana (%)</h2><div class="card">`+[1,2,3,4,5,6,0].map(i=>`<div class="dis"><span>${DN[i]}</span><input type="number" min="0" max="70" value="${cfg.disc[i]}" onchange="setDisc(${i},this.value)"></div>`).join("<div style='height:8px'></div>")+`</div>
  <h2>Ajustes</h2><div class="card"><label class="mu">Nombre del local</label><input value="${esc(cfg.name)}" onchange="setCfg({name:this.value||'Mi Restaurante'})">
  <label class="mu">Comensales máximos por turno</label><input type="number" min="1" value="${cfg.cap}" onchange="setCfg({cap:Math.max(1,+this.value||1)})">
  <label class="mu">Turnos (separados por coma)</label><input value="${cfg.slots.join(", ")}" onchange="setCfg({slots:this.value.split(',').map(s=>s.trim()).filter(s=>/^\\d{1,2}:\\d{2}$/.test(s))})"></div>
  <button class="sm" onclick="auth.signOut().then(()=>{v.admin=false;R()})">Cerrar sesión</button>`;
  return h;
}
const st=(id,s)=>db.collection("reservations").doc(id).update({status:s});
async function cancelR(id){
  const rref=db.collection("reservations").doc(id);
  await db.runTransaction(async tx=>{
    const r=await tx.get(rref);if(!r.exists||r.data().status==="cancelada")return;
    const sref=db.collection("slots").doc(sid(r.data().date,r.data().time)),s=await tx.get(sref);
    if(s.exists)tx.update(sref,{used:Math.max(0,(s.data().used||0)-r.data().n)});
    tx.update(rref,{status:"cancelada"});
  });
}
const setCfg=o=>db.doc("config/main").set({...cfg,...o});
function setDisc(i,val){const d=[...cfg.disc];d[i]=Math.max(0,Math.min(70,+val||0));setCfg({disc:d})}
</script></body></html>
