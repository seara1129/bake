import { useState, useEffect, useRef } from "react";

// ─── Utilities ──────────────────────────────────────────────────────────────
const genId = () => `r${Date.now()}${Math.random().toString(36).slice(2,6)}`;
const todayStr = () => new Date().toISOString().split("T")[0];
const fmtDate = d => d ? new Date(d+"T12:00:00").toLocaleDateString("en-AU",{day:"numeric",month:"short",year:"numeric"}) : "—";
const fmtMins = m => { if(!m||m<=0) return "—"; const h=Math.floor(m/60),n=m%60; return h?`${h}h${n?` ${n}m`:""}`.trim():`${n}m`; };
const isRedNote = url => /xiaohongshu\.com|xhslink\.com|xhs\.cn/i.test(url);

// ─── Storage ────────────────────────────────────────────────────────────────
const store = {
  async idx(){try{const r=await window.storage.get("bb2-idx");return r?JSON.parse(r.value):[]}catch{return[]}},
  async save(recipe){
    try{
      await window.storage.set("bb2:"+recipe.id, JSON.stringify(recipe));
      let idx=await this.idx();
      const i=idx.findIndex(x=>x.id===recipe.id);
      const m={id:recipe.id,title:recipe.title,date:recipe.date,bakingTime:recipe.bakingTime,calories:recipe.calories,imageCount:(recipe.images||[]).length};
      if(i>=0)idx[i]=m;else idx.push(m);
      await window.storage.set("bb2-idx",JSON.stringify(idx));
    }catch(e){console.error(e)}
  },
  async load(id){try{const r=await window.storage.get("bb2:"+id);return r?JSON.parse(r.value):null}catch{return null}},
  async del(id){try{await window.storage.delete("bb2:"+id);let idx=await this.idx();await window.storage.set("bb2-idx",JSON.stringify(idx.filter(x=>x.id!==id)))}catch{}}
};

// ─── Image compression ──────────────────────────────────────────────────────
const compress = (file,quality=0.82) => new Promise((res,rej)=>{
  const img=new Image(),c=document.createElement("canvas");
  img.onload=()=>{
    const M=1000;let[w,h]=[img.width,img.height];
    if(w>M){h=Math.round(h*M/w);w=M;}if(h>M*1.5){w=Math.round(w*M*1.5/h);h=M*1.5;}
    c.width=w;c.height=h;c.getContext("2d").drawImage(img,0,0,w,h);
    res(c.toDataURL("image/jpeg",quality));URL.revokeObjectURL(img.src);
  };
  img.onerror=rej;img.src=URL.createObjectURL(file);
});

// ─── Claude API call (with optional web_search tool loop) ──────────────────
const callClaude = async ({messages, useSearch=false, maxTokens=2000}) => {
  const body = {model:"claude-sonnet-4-6",max_tokens:maxTokens,messages};
  if(useSearch) body.tools=[{type:"web_search_20250305",name:"web_search"}];
  
  const call = async (msgs) => {
    const r = await fetch("https://api.anthropic.com/v1/messages",{
      method:"POST",headers:{"Content-Type":"application/json"},
      body:JSON.stringify({...body,messages:msgs})
    });
    if(!r.ok) throw new Error("API error "+r.status);
    return r.json();
  };
  
  let resp = await call(messages);
  let iter=0;
  // Handle tool_use loops (web_search may need 1-3 rounds)
  while(resp.stop_reason==="tool_use" && iter++<8){
    const toolResults = resp.content
      .filter(b=>b.type==="tool_use")
      .map(b=>({type:"tool_result",tool_use_id:b.id,content:"Search executed"}));
    if(!toolResults.length) break;
    messages=[...messages,{role:"assistant",content:resp.content},{role:"user",content:toolResults}];
    resp = await call(messages);
  }
  return (resp.content||[]).filter(b=>b.type==="text").map(b=>b.text).join("\n");
};

// ─── Extract recipe JSON from Claude text output ────────────────────────────
const parseRecipeJSON = (text) => {
  const m = text.match(/\{[\s\S]*\}/);
  if(!m) throw new Error("No JSON found");
  return JSON.parse(m[0]);
};

// ─── Recipe extraction from IMAGE ───────────────────────────────────────────
const RECIPE_SCHEMA = `{"title":"","description":"","source":"","servings":4,"bakingTime":45,"calories":200,"ingredients":[{"name":"flour","amount":"200","unit":"g"}],"steps":[{"order":1,"description":"Preheat oven to 180°C","duration":10,"tip":""}],"notes":"","tags":["bread"]}`;

const extractFromImages = async (base64Images) => {
  const imageContent = base64Images.map(b64=>({
    type:"image",source:{type:"base64",media_type:"image/jpeg",data:b64}
  }));
  const text = await callClaude({
    messages:[{role:"user",content:[
      ...imageContent,
      {type:"text",text:`You are a baking recipe expert. Extract the complete recipe from these ${base64Images.length} image(s).
If text is Chinese (小红书/RedNote style post) or any other language, translate EVERYTHING to English.
Look carefully at all images — they may be carousel slides showing different steps or ingredients.
Extract every ingredient, every step, all temperatures, timings, and tips visible across all images.
Return ONLY raw JSON (no markdown, no explanation): ${RECIPE_SCHEMA}
step "tip" field = any tip/note shown for that step. bakingTime & duration in minutes. calories per serving.`}
    ]}]
  });
  return parseRecipeJSON(text);
};

// ─── Recipe extraction from URL (with web search) ───────────────────────────
const fetchFromUrl = async (url, onProgress) => {
  onProgress("Searching the post…");
  const hint = isRedNote(url)
    ? "This is a 小红书 (RedNote/Xiaohongshu) post. Search for it and extract the baking recipe. Translate everything to English."
    : "Search for this URL and extract the baking recipe. Translate to English if needed.";
  
  const text = await callClaude({
    useSearch: true,
    maxTokens: 2000,
    messages:[{role:"user",content:`${hint}
URL: ${url}

Find all ingredients, steps, tips, temperatures, and timing info.
Return ONLY a raw JSON object (no markdown): ${RECIPE_SCHEMA.replace('"source":""',`"source":"${url}"`)}
Step "tip" is any extra tip for that step. bakingTime and duration in minutes. calories per serving.`}]
  });
  onProgress("Parsing recipe…");
  return parseRecipeJSON(text);
};

// ─── Empty recipe ───────────────────────────────────────────────────────────
const blank = () => ({id:genId(),title:"",description:"",source:"",date:todayStr(),bakingTime:30,servings:4,calories:0,images:[],tags:[],ingredients:[{id:genId(),name:"",amount:"",unit:"g"}],steps:[{id:genId(),order:1,description:"",duration:15,tip:""}],notes:""});

// ─── Shared styles ──────────────────────────────────────────────────────────
const inp = {background:"var(--color-background-primary)",border:"0.5px solid var(--color-border-secondary)",borderRadius:"var(--border-radius-md)",padding:"10px 12px",fontSize:14,color:"var(--color-text-primary)",fontFamily:"var(--font-sans)",outline:"none",width:"100%",boxSizing:"border-box"};
const btnWarn = {background:"var(--color-background-warning)",border:"0.5px solid var(--color-border-warning)",color:"var(--color-text-warning)",borderRadius:"var(--border-radius-md)",cursor:"pointer",fontFamily:"var(--font-sans)"};
const btnGhost = {background:"var(--color-background-secondary)",border:"0.5px solid var(--color-border-secondary)",color:"var(--color-text-primary)",borderRadius:"var(--border-radius-md)",cursor:"pointer",fontFamily:"var(--font-sans)"};

// ═══════════════════════════════════════════════════════════════════════════
// APP
// ═══════════════════════════════════════════════════════════════════════════
export default function BakeBook() {
  const [view,setView] = useState("cookbook");
  const [idx,setIdx] = useState([]);
  const [cur,setCur] = useState(null);
  const [ready,setReady] = useState(false);
  const refresh = async () => { const i=await store.idx(); setIdx([...i].sort((a,b)=>new Date(b.date)-new Date(a.date))); };
  useEffect(()=>{ refresh().finally(()=>setReady(true)); },[]);
  const open = async id => { const r=await store.load(id); if(r){ setCur(r); setView("detail"); } };
  const save = async r => { await store.save(r); await refresh(); setCur(r); setView("detail"); };
  const del  = async id => { await store.del(id); await refresh(); setCur(null); setView("cookbook"); };
  if(!ready) return <div style={{display:"flex",alignItems:"center",justifyContent:"center",height:"100vh",color:"var(--color-text-secondary)",fontFamily:"var(--font-sans)"}}>Opening your cookbook…</div>;
  return (
    <div style={{minHeight:"100vh",background:"var(--color-background-tertiary)",fontFamily:"var(--font-sans)",color:"var(--color-text-primary)"}}>
      {view==="cookbook" && <Cookbook idx={idx} onOpen={open} onAdd={()=>{ setCur(blank()); setView("add"); }}/>}
      {view==="detail" && cur && <Detail recipe={cur} onEdit={()=>setView("edit")} onDelete={del} onBack={()=>setView("cookbook")}/>}
      {view==="add"    && cur && <Form recipe={cur} onSave={save} onCancel={()=>setView("cookbook")}/>}
      {view==="edit"   && cur && <Form recipe={cur} onSave={save} onCancel={()=>setView("detail")}/>}
    </div>
  );
}

// ═══════════════════════════════════════════════════════════════════════════
// COOKBOOK
// ═══════════════════════════════════════════════════════════════════════════
function Cookbook({ idx, onOpen, onAdd }) {
  return (
    <div style={{maxWidth:860,margin:"0 auto",padding:"0 20px 60px"}}>
      <div style={{display:"flex",alignItems:"flex-end",justifyContent:"space-between",padding:"28px 0 22px"}}>
        <div>
          <div style={{fontSize:22,fontWeight:500,letterSpacing:-0.3,display:"flex",alignItems:"center",gap:8}}>
            🍞 Bakebook
          </div>
          <div style={{fontSize:13,color:"var(--color-text-secondary)",marginTop:3}}>{idx.length} recipe{idx.length!==1?"s":""} saved</div>
        </div>
        <button onClick={onAdd} style={{...btnWarn,display:"flex",alignItems:"center",gap:6,padding:"9px 18px",fontSize:14,fontWeight:500}}>
          + New recipe
        </button>
      </div>
      {idx.length>0 && <TLStrip idx={idx} onOpen={onOpen}/>}
      {idx.length===0
        ? <div style={{textAlign:"center",padding:"80px 20px",color:"var(--color-text-secondary)"}}>
            <div style={{fontSize:52,marginBottom:16}}>🧁</div>
            <div style={{fontSize:18,fontWeight:500,color:"var(--color-text-primary)",marginBottom:8}}>Your cookbook is empty</div>
            <div style={{fontSize:14,marginBottom:24}}>Paste a 小红书 link, upload screenshots, or write a recipe manually.</div>
            <button onClick={onAdd} style={{...btnWarn,padding:"10px 22px",fontSize:14,fontWeight:500}}>Add first recipe</button>
          </div>
        : <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(230px,1fr))",gap:14}}>
            {idx.map(r=><RecipeCard key={r.id} meta={r} onOpen={onOpen}/>)}
          </div>
      }
    </div>
  );
}

function TLStrip({ idx, onOpen }) {
  const sorted = [...idx].sort((a,b)=>new Date(a.date)-new Date(b.date));
  return (
    <div style={{marginBottom:26}}>
      <div style={{fontSize:11,fontWeight:500,color:"var(--color-text-tertiary)",textTransform:"uppercase",letterSpacing:0.8,marginBottom:10}}>Baking history</div>
      <div style={{overflowX:"auto",paddingBottom:8}}>
        <div style={{display:"flex",alignItems:"flex-start",minWidth:"max-content"}}>
          {sorted.map((r,i)=>(
            <div key={r.id} style={{display:"flex",alignItems:"flex-start"}}>
              {i>0&&<div style={{width:36,height:1,background:"var(--color-border-secondary)",flexShrink:0,marginTop:21}}/>}
              <button onClick={()=>onOpen(r.id)} style={{display:"flex",flexDirection:"column",alignItems:"center",gap:3,background:"none",border:"none",cursor:"pointer",padding:"4px 6px"}}>
                <div style={{width:12,height:12,borderRadius:"50%",background:"var(--color-text-warning)",flexShrink:0,marginTop:6}}/>
                <div style={{fontSize:10,color:"var(--color-text-tertiary)",whiteSpace:"nowrap",marginTop:3}}>
                  {(()=>{try{return new Date(r.date+"T12:00:00").toLocaleDateString("en-AU",{day:"numeric",month:"short"})}catch{return r.date}})()}
                </div>
                <div style={{fontSize:12,fontWeight:500,color:"var(--color-text-primary)",maxWidth:88,textAlign:"center",overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{r.title||"Untitled"}</div>
              </button>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

function RecipeCard({ meta, onOpen }) {
  const [img,setImg] = useState(null);
  useEffect(()=>{ if(meta.imageCount>0) store.load(meta.id).then(r=>r&&r.images&&setImg(r.images[0])); },[meta.id,meta.imageCount]);
  return (
    <div onClick={()=>onOpen(meta.id)} style={{background:"var(--color-background-primary)",borderRadius:"var(--border-radius-lg)",border:"0.5px solid var(--color-border-tertiary)",cursor:"pointer",overflow:"hidden",transition:"opacity 0.15s"}}
      onMouseEnter={e=>e.currentTarget.style.opacity=0.85} onMouseLeave={e=>e.currentTarget.style.opacity=1}>
      <div style={{height:148,background:"var(--color-background-warning)",display:"flex",alignItems:"center",justifyContent:"center",overflow:"hidden",position:"relative"}}>
        {img
          ? <img src={img} alt={meta.title} style={{width:"100%",height:"100%",objectFit:"cover"}}/>
          : <span style={{fontSize:42}}>🍰</span>
        }
        {meta.imageCount>1&&<div style={{position:"absolute",bottom:8,right:8,background:"rgba(0,0,0,0.55)",color:"#fff",borderRadius:12,padding:"2px 8px",fontSize:11}}>+{meta.imageCount-1} photos</div>}
      </div>
      <div style={{padding:"11px 14px 14px"}}>
        <div style={{fontSize:15,fontWeight:500,color:"var(--color-text-primary)",marginBottom:7,lineHeight:1.3}}>{meta.title||"Untitled"}</div>
        <div style={{display:"flex",gap:10,fontSize:12,color:"var(--color-text-secondary)",flexWrap:"wrap"}}>
          <span>📅 {fmtDate(meta.date)}</span>
          {meta.bakingTime>0&&<span>⏱ {fmtMins(meta.bakingTime)}</span>}
          {meta.calories>0&&<span>🔥 {meta.calories} cal</span>}
        </div>
      </div>
    </div>
  );
}

// ═══════════════════════════════════════════════════════════════════════════
// IMAGE GALLERY
// ═══════════════════════════════════════════════════════════════════════════
function ImageGallery({ images }) {
  const [sel,setSel] = useState(0);
  if(!images||images.length===0) return (
    <div style={{borderRadius:"var(--border-radius-lg)",height:140,marginBottom:20,background:"var(--color-background-warning)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:52}}>🍞</div>
  );
  return (
    <div style={{marginBottom:20}}>
      <div style={{borderRadius:"var(--border-radius-lg)",overflow:"hidden",height:280,position:"relative"}}>
        <img src={images[sel]} alt="Recipe" style={{width:"100%",height:"100%",objectFit:"cover"}}/>
        {images.length>1&&(
          <>
            <button onClick={()=>setSel(s=>(s-1+images.length)%images.length)} style={{position:"absolute",left:10,top:"50%",transform:"translateY(-50%)",background:"rgba(0,0,0,0.45)",color:"#fff",border:"none",borderRadius:"50%",width:32,height:32,cursor:"pointer",fontSize:16,display:"flex",alignItems:"center",justifyContent:"center"}}>‹</button>
            <button onClick={()=>setSel(s=>(s+1)%images.length)} style={{position:"absolute",right:10,top:"50%",transform:"translateY(-50%)",background:"rgba(0,0,0,0.45)",color:"#fff",border:"none",borderRadius:"50%",width:32,height:32,cursor:"pointer",fontSize:16,display:"flex",alignItems:"center",justifyContent:"center"}}>›</button>
            <div style={{position:"absolute",bottom:10,right:12,background:"rgba(0,0,0,0.5)",color:"#fff",borderRadius:10,padding:"2px 8px",fontSize:12}}>{sel+1} / {images.length}</div>
          </>
        )}
      </div>
      {images.length>1&&(
        <div style={{display:"flex",gap:6,marginTop:8,overflowX:"auto",paddingBottom:4}}>
          {images.map((img,i)=>(
            <div key={i} onClick={()=>setSel(i)} style={{width:58,height:58,flexShrink:0,borderRadius:"var(--border-radius-md)",overflow:"hidden",cursor:"pointer",border:i===sel?"2px solid var(--color-text-warning)":"0.5px solid var(--color-border-tertiary)"}}>
              <img src={img} alt={`Photo ${i+1}`} style={{width:"100%",height:"100%",objectFit:"cover"}}/>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// ═══════════════════════════════════════════════════════════════════════════
// DETAIL VIEW
// ═══════════════════════════════════════════════════════════════════════════
function Detail({ recipe, onEdit, onDelete, onBack }) {
  const [confirmDel,setConfirmDel] = useState(false);
  const steps = [...(recipe.steps||[])].sort((a,b)=>a.order-b.order);
  let elapsed = 0;
  return (
    <div style={{maxWidth:700,margin:"0 auto",padding:"0 20px 80px"}}>
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",padding:"20px 0"}}>
        <button onClick={onBack} style={{display:"flex",alignItems:"center",gap:4,background:"none",border:"none",cursor:"pointer",color:"var(--color-text-secondary)",fontSize:14,padding:0,fontFamily:"var(--font-sans)"}}>← Cookbook</button>
        <div style={{display:"flex",gap:8}}>
          <button onClick={onEdit} style={{...btnGhost,display:"flex",alignItems:"center",gap:5,padding:"7px 14px",fontSize:13}}>✏️ Edit</button>
          {confirmDel
            ?<button onClick={()=>onDelete(recipe.id)} style={{background:"var(--color-background-danger)",border:"0.5px solid var(--color-border-danger)",color:"var(--color-text-danger)",borderRadius:"var(--border-radius-md)",padding:"7px 14px",fontSize:13,cursor:"pointer",fontFamily:"var(--font-sans)"}}>Confirm delete</button>
            :<button onClick={()=>setConfirmDel(true)} style={{...btnGhost,padding:"7px 12px",fontSize:13,color:"var(--color-text-secondary)"}}>🗑</button>
          }
        </div>
      </div>

      <ImageGallery images={recipe.images||[]}/>

      <h1 style={{fontSize:24,fontWeight:500,margin:"0 0 6px",lineHeight:1.2}}>{recipe.title||"Untitled recipe"}</h1>
      {recipe.description&&<p style={{fontSize:15,color:"var(--color-text-secondary)",lineHeight:1.6,margin:"0 0 12px"}}>{recipe.description}</p>}
      {recipe.source&&(
        <div style={{marginBottom:14,fontSize:13}}>
          {recipe.source.startsWith("http")
            ?<a href={recipe.source} target="_blank" rel="noopener noreferrer" style={{color:"var(--color-text-info)",display:"inline-flex",alignItems:"center",gap:4,textDecoration:"none"}}>
               🔗 {isRedNote(recipe.source)?"View on 小红书":"View original post"} ↗
             </a>
            :<span style={{color:"var(--color-text-secondary)"}}>📎 {recipe.source}</span>
          }
        </div>
      )}

      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr 1fr",gap:8,marginBottom:28}}>
        {[{icon:"📅",label:"Date",val:fmtDate(recipe.date)},{icon:"⏱",label:"Time",val:fmtMins(recipe.bakingTime)},{icon:"👥",label:"Serves",val:recipe.servings||"—"},{icon:"🔥",label:"Cal/serving",val:recipe.calories||"—"}]
          .map(s=><div key={s.label} style={{background:"var(--color-background-secondary)",borderRadius:"var(--border-radius-md)",padding:"12px 8px",textAlign:"center"}}>
            <div style={{fontSize:18,marginBottom:4}}>{s.icon}</div>
            <div style={{fontSize:14,fontWeight:500}}>{s.val}</div>
            <div style={{fontSize:11,color:"var(--color-text-tertiary)",marginTop:1}}>{s.label}</div>
          </div>)
        }
      </div>

      {recipe.ingredients?.length>0&&(
        <section style={{marginBottom:28}}>
          <h2 style={{fontSize:18,fontWeight:500,margin:"0 0 12px"}}>Ingredients</h2>
          <div style={{background:"var(--color-background-primary)",borderRadius:"var(--border-radius-lg)",border:"0.5px solid var(--color-border-tertiary)",overflow:"hidden"}}>
            {recipe.ingredients.map((ing,i)=>(
              <div key={ing.id||i} style={{display:"flex",alignItems:"center",padding:"11px 16px",borderBottom:i<recipe.ingredients.length-1?"0.5px solid var(--color-border-tertiary)":"none"}}>
                <div style={{width:6,height:6,borderRadius:"50%",background:"var(--color-text-warning)",marginRight:12,flexShrink:0}}/>
                <span style={{fontFamily:"var(--font-mono)",fontSize:13,color:"var(--color-text-warning)",minWidth:64,marginRight:10}}>{ing.amount}{ing.unit?` ${ing.unit}`:""}</span>
                <span style={{fontSize:14}}>{ing.name}</span>
              </div>
            ))}
          </div>
        </section>
      )}

      {steps.length>0&&(
        <section style={{marginBottom:28}}>
          <h2 style={{fontSize:18,fontWeight:500,margin:"0 0 16px"}}>Baking timeline</h2>
          <div style={{position:"relative"}}>
            <div style={{position:"absolute",left:20,top:18,bottom:18,width:1,background:"var(--color-border-secondary)"}}/>
            {steps.map((step,i)=>{
              const start=elapsed; elapsed+=(parseInt(step.duration)||0);
              return (
                <div key={step.id||i} style={{display:"flex",gap:14,marginBottom:i<steps.length-1?14:0}}>
                  <div style={{display:"flex",flexDirection:"column",alignItems:"center",width:42,flexShrink:0}}>
                    <div style={{width:14,height:14,borderRadius:"50%",background:"var(--color-background-warning)",border:"2px solid var(--color-text-warning)",zIndex:1,marginTop:12,flexShrink:0}}/>
                    <div style={{fontSize:10,color:"var(--color-text-tertiary)",fontFamily:"var(--font-mono)",marginTop:4,whiteSpace:"nowrap"}}>{start}m</div>
                  </div>
                  <div style={{flex:1,background:"var(--color-background-primary)",borderRadius:"var(--border-radius-md)",border:"0.5px solid var(--color-border-tertiary)",padding:"11px 14px"}}>
                    <div style={{display:"flex",alignItems:"flex-start",justifyContent:"space-between",gap:8}}>
                      <div style={{flex:1}}>
                        <div style={{fontSize:11,color:"var(--color-text-tertiary)",fontWeight:500,textTransform:"uppercase",letterSpacing:0.5,marginBottom:4}}>Step {step.order}</div>
                        <div style={{fontSize:14,lineHeight:1.55,color:"var(--color-text-primary)"}}>{step.description}</div>
                        {step.tip&&<div style={{fontSize:12,color:"var(--color-text-secondary)",marginTop:6,padding:"5px 8px",background:"var(--color-background-secondary)",borderRadius:"var(--border-radius-md)"}}>💡 {step.tip}</div>}
                      </div>
                      {step.duration>0&&<div style={{background:"var(--color-background-warning)",borderRadius:"var(--border-radius-md)",padding:"4px 8px",flexShrink:0,textAlign:"center",whiteSpace:"nowrap"}}>
                        <div style={{fontFamily:"var(--font-mono)",fontSize:12,fontWeight:500,color:"var(--color-text-warning)"}}>{fmtMins(step.duration)}</div>
                      </div>}
                    </div>
                  </div>
                </div>
              );
            })}
          </div>
        </section>
      )}

      {recipe.notes&&(
        <section style={{marginBottom:24}}>
          <h2 style={{fontSize:18,fontWeight:500,margin:"0 0 10px"}}>Notes</h2>
          <div style={{background:"var(--color-background-secondary)",borderRadius:"var(--border-radius-md)",padding:"14px 18px",fontSize:14,lineHeight:1.7}}>{recipe.notes}</div>
        </section>
      )}
      {recipe.tags?.length>0&&(
        <div style={{display:"flex",gap:8,flexWrap:"wrap",marginTop:8}}>
          {recipe.tags.map((t,i)=><span key={i} style={{background:"var(--color-background-secondary)",color:"var(--color-text-secondary)",borderRadius:20,padding:"4px 10px",fontSize:12,border:"0.5px solid var(--color-border-tertiary)"}}>#{t}</span>)}
        </div>
      )}
    </div>
  );
}

// ═══════════════════════════════════════════════════════════════════════════
// FORM VIEW
// ═══════════════════════════════════════════════════════════════════════════
function Form({ recipe:init, onSave, onCancel }) {
  const [r,setR] = useState(init);
  const [status,setStatus] = useState(""); // loading status message
  const [err,setErr] = useState("");
  const [saving,setSaving] = useState(false);
  const [urlInput,setUrlInput] = useState(init.source||"");
  const imgRef = useRef();
  const up = (k,v) => setR(p=>({...p,[k]:v}));

  const mergeExtracted = (ex, keepImages) => {
    setR(p=>({
      ...p,
      title:ex.title||p.title,
      description:ex.description||p.description,
      source:ex.source||p.source,
      bakingTime:ex.bakingTime||p.bakingTime,
      servings:ex.servings||p.servings,
      calories:ex.calories||p.calories,
      ingredients:(ex.ingredients||[]).length>0?(ex.ingredients||[]).map(i=>({...i,id:genId()})):p.ingredients,
      steps:(ex.steps||[]).length>0?(ex.steps||[]).map(s=>({...s,id:genId(),tip:s.tip||""})):p.steps,
      notes:ex.notes||p.notes,
      tags:ex.tags||p.tags,
      ...(keepImages&&keepImages.length>0?{images:keepImages}:{}),
    }));
  };

  // ── URL fetch (with web search) ──────────────────────────────────────────
  const handleUrlFetch = async () => {
    const url = urlInput.trim();
    if(!url) { setErr("Paste a URL first."); return; }
    setStatus("Searching…"); setErr("");
    try {
      const ex = await fetchFromUrl(url, setStatus);
      mergeExtracted({...ex, source:url}, r.images);
      setStatus("");
    } catch(e) {
      console.error(e);
      setErr("Could not access that post. Try uploading screenshots below.");
      setStatus("");
    }
  };

  // ── Multi-image scan ─────────────────────────────────────────────────────
  const handleImgFiles = async (files) => {
    if(!files||files.length===0) return;
    setStatus(`Compressing ${files.length} image${files.length>1?"s":""}…`); setErr("");
    try {
      const compressed = await Promise.all([...files].map(f=>compress(f)));
      setStatus("Extracting recipe from images…");
      const b64s = compressed.map(c=>c.split(",")[1]);
      const ex = await extractFromImages(b64s);
      mergeExtracted(ex, compressed);
      setStatus("");
    } catch(e) {
      console.error(e);
      setErr("Extraction failed. Fill in details manually or try clearer images.");
      setStatus("");
    }
  };

  // ── Ingredient helpers ───────────────────────────────────────────────────
  const addIng = () => up("ingredients",[...(r.ingredients||[]),{id:genId(),name:"",amount:"",unit:"g"}]);
  const upIng  = (id,k,v) => up("ingredients",r.ingredients.map(i=>i.id===id?{...i,[k]:v}:i));
  const delIng = id => up("ingredients",r.ingredients.filter(i=>i.id!==id));

  // ── Step helpers ─────────────────────────────────────────────────────────
  const addStep = () => up("steps",[...(r.steps||[]),{id:genId(),order:(r.steps?.length||0)+1,description:"",duration:10,tip:""}]);
  const upStep  = (id,k,v) => up("steps",r.steps.map(s=>s.id===id?{...s,[k]:v}:s));
  const delStep = id => up("steps",r.steps.filter(s=>s.id!==id).map((s,i)=>({...s,order:i+1})));

  const doSave = async () => {
    if(!r.title.trim()){ setErr("Please add a recipe title."); return; }
    setSaving(true); await onSave(r); setSaving(false);
  };

  const isLoading = !!status;

  return (
    <div style={{maxWidth:700,margin:"0 auto",padding:"0 20px 100px"}}>
      {/* Top bar */}
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",padding:"20px 0 22px"}}>
        <button onClick={onCancel} style={{display:"flex",alignItems:"center",gap:4,background:"none",border:"none",cursor:"pointer",color:"var(--color-text-secondary)",fontSize:14,padding:0,fontFamily:"var(--font-sans)"}}>← Cancel</button>
        <button onClick={doSave} disabled={saving||isLoading} style={{...btnWarn,padding:"9px 20px",fontSize:14,fontWeight:500,opacity:(saving||isLoading)?0.7:1}}>
          {saving?"Saving…":"Save recipe"}
        </button>
      </div>

      <h2 style={{fontSize:22,fontWeight:500,margin:"0 0 22px"}}>{init.title?"Edit recipe":"New recipe"}</h2>

      {/* ── PANEL 1: URL fetch ─────────────────────────────────────────── */}
      <div style={{background:"var(--color-background-secondary)",border:"0.5px solid var(--color-border-secondary)",borderRadius:"var(--border-radius-lg)",padding:18,marginBottom:16}}>
        <div style={{fontSize:15,fontWeight:500,marginBottom:5,display:"flex",alignItems:"center",gap:6}}>🔗 Fetch from 小红书 / any URL</div>
        <div style={{fontSize:13,color:"var(--color-text-secondary)",marginBottom:12,lineHeight:1.5}}>
          Paste a RedNote post link — Claude will search for the post and extract the full recipe, translated to English.
          {isRedNote(urlInput)&&<span style={{color:"var(--color-text-info)",marginLeft:6}}>小红书 post detected ✓</span>}
        </div>
        <div style={{display:"flex",gap:8}}>
          <input
            value={urlInput}
            onChange={e=>setUrlInput(e.target.value)}
            onKeyDown={e=>e.key==="Enter"&&handleUrlFetch()}
            placeholder="https://www.xiaohongshu.com/explore/…"
            style={{...inp,flex:1}}
            disabled={isLoading}
          />
          <button onClick={handleUrlFetch} disabled={isLoading||!urlInput.trim()} style={{...btnWarn,padding:"10px 16px",fontSize:13,fontWeight:500,flexShrink:0,opacity:isLoading||!urlInput.trim()?0.6:1}}>
            {isLoading?"…":"Fetch ↗"}
          </button>
        </div>
        {status&&<div style={{fontSize:13,color:"var(--color-text-secondary)",marginTop:10,display:"flex",alignItems:"center",gap:6}}>⏳ {status}</div>}
        {err&&<div style={{color:"var(--color-text-danger)",fontSize:13,marginTop:10}}>{err}</div>}
      </div>

      {/* ── PANEL 2: Multi-image upload ────────────────────────────────── */}
      <div style={{background:"var(--color-background-secondary)",border:"0.5px solid var(--color-border-secondary)",borderRadius:"var(--border-radius-lg)",padding:18,marginBottom:24}}>
        <div style={{fontSize:15,fontWeight:500,marginBottom:5,display:"flex",alignItems:"center",gap:6}}>📸 Upload screenshots or photos</div>
        <div style={{fontSize:13,color:"var(--color-text-secondary)",marginBottom:12,lineHeight:1.5}}>
          Upload multiple screenshots from a post carousel — Claude reads all images together to extract ingredients, steps, and tips. Also works as recipe photos.
        </div>
        <input type="file" ref={imgRef} accept="image/*" multiple style={{display:"none"}} onChange={e=>handleImgFiles(e.target.files)}/>
        <button onClick={()=>imgRef.current?.click()} disabled={isLoading} style={{...btnWarn,display:"inline-flex",alignItems:"center",gap:6,padding:"8px 16px",fontSize:13,fontWeight:500,opacity:isLoading?0.7:1}}>
          ⬆ Upload images {r.images?.length>0?`(${r.images.length} loaded)`:""}
        </button>

        {/* Image strip preview */}
        {r.images?.length>0&&(
          <div style={{marginTop:12}}>
            <div style={{display:"flex",gap:8,overflowX:"auto",paddingBottom:4}}>
              {r.images.map((img,i)=>(
                <div key={i} style={{position:"relative",flexShrink:0}}>
                  <img src={img} alt={`Photo ${i+1}`} style={{width:72,height:72,objectFit:"cover",borderRadius:"var(--border-radius-md)",border:"0.5px solid var(--color-border-tertiary)"}}/>
                  <button onClick={()=>up("images",r.images.filter((_,j)=>j!==i))}
                    style={{position:"absolute",top:-4,right:-4,width:18,height:18,borderRadius:"50%",background:"var(--color-background-danger)",color:"var(--color-text-danger)",border:"none",cursor:"pointer",fontSize:12,display:"flex",alignItems:"center",justifyContent:"center",lineHeight:1}}>×</button>
                </div>
              ))}
              <button onClick={()=>imgRef.current?.click()} style={{width:72,height:72,flexShrink:0,borderRadius:"var(--border-radius-md)",border:"0.5px dashed var(--color-border-secondary)",background:"none",cursor:"pointer",color:"var(--color-text-tertiary)",fontSize:20,display:"flex",alignItems:"center",justifyContent:"center"}}>+</button>
            </div>
          </div>
        )}
      </div>

      {/* ── Basic fields ────────────────────────────────────────────────── */}
      <div style={{display:"flex",flexDirection:"column",gap:14,marginBottom:20}}>
        <Fld label="Title *"><input value={r.title} onChange={e=>up("title",e.target.value)} placeholder="e.g. Matcha chiffon cake" style={inp}/></Fld>
        <Fld label="Description"><textarea value={r.description} onChange={e=>up("description",e.target.value)} placeholder="Short description…" rows={2} style={{...inp,resize:"vertical"}}/></Fld>
        <Fld label="Source (auto-filled from URL)"><input value={r.source} onChange={e=>up("source",e.target.value)} placeholder="Source URL or name" style={inp}/></Fld>
      </div>

      {/* ── Numbers ─────────────────────────────────────────────────────── */}
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr 1fr",gap:10,marginBottom:20}}>
        <Fld label="Date"><input type="date" value={r.date} onChange={e=>up("date",e.target.value)} style={{...inp,padding:"9px 8px"}}/></Fld>
        <Fld label="Time (min)"><input type="number" value={r.bakingTime} min={0} onChange={e=>up("bakingTime",parseInt(e.target.value)||0)} style={{...inp,padding:"9px 8px"}}/></Fld>
        <Fld label="Servings"><input type="number" value={r.servings} min={1} onChange={e=>up("servings",parseInt(e.target.value)||1)} style={{...inp,padding:"9px 8px"}}/></Fld>
        <Fld label="Cal/serving"><input type="number" value={r.calories} min={0} onChange={e=>up("calories",parseInt(e.target.value)||0)} style={{...inp,padding:"9px 8px"}}/></Fld>
      </div>

      {/* ── Ingredients ─────────────────────────────────────────────────── */}
      <div style={{marginBottom:24}}>
        <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:12}}>
          <h3 style={{fontSize:16,fontWeight:500,margin:0}}>Ingredients</h3>
          <button onClick={addIng} style={{...btnGhost,padding:"5px 12px",fontSize:13,color:"var(--color-text-secondary)"}}>+ Add</button>
        </div>
        {(r.ingredients||[]).map(ing=>(
          <div key={ing.id} style={{display:"flex",gap:7,marginBottom:8,alignItems:"center"}}>
            <input value={ing.amount} onChange={e=>upIng(ing.id,"amount",e.target.value)} placeholder="Amt" style={{...inp,width:58,flexShrink:0}}/>
            <select value={ing.unit} onChange={e=>upIng(ing.id,"unit",e.target.value)} style={{...inp,width:68,flexShrink:0}}>
              {["g","kg","ml","L","cup","tbsp","tsp","oz","lb","pc","clove","pinch","handful",""].map(u=><option key={u} value={u}>{u||"—"}</option>)}
            </select>
            <input value={ing.name} onChange={e=>upIng(ing.id,"name",e.target.value)} placeholder="Ingredient" style={{...inp,flex:1}}/>
            <button onClick={()=>delIng(ing.id)} style={{background:"none",border:"none",color:"var(--color-text-danger)",cursor:"pointer",fontSize:18,padding:"0 3px",flexShrink:0,lineHeight:1,fontFamily:"var(--font-sans)"}}>×</button>
          </div>
        ))}
      </div>

      {/* ── Steps ───────────────────────────────────────────────────────── */}
      <div style={{marginBottom:24}}>
        <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:12}}>
          <h3 style={{fontSize:16,fontWeight:500,margin:0}}>Baking steps</h3>
          <button onClick={addStep} style={{...btnGhost,padding:"5px 12px",fontSize:13,color:"var(--color-text-secondary)"}}>+ Add</button>
        </div>
        {(r.steps||[]).map(step=>(
          <div key={step.id} style={{marginBottom:12,background:"var(--color-background-primary)",border:"0.5px solid var(--color-border-tertiary)",borderRadius:"var(--border-radius-md)",padding:"12px 14px"}}>
            <div style={{display:"flex",gap:10,alignItems:"flex-start",marginBottom:step.tip!==undefined?8:0}}>
              <div style={{width:24,height:24,borderRadius:"50%",background:"var(--color-background-warning)",color:"var(--color-text-warning)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:12,fontWeight:500,flexShrink:0,marginTop:2}}>{step.order}</div>
              <textarea value={step.description} onChange={e=>upStep(step.id,"description",e.target.value)} placeholder={`Step ${step.order} — describe what to do, temperature, technique…`} rows={2} style={{...inp,flex:1,resize:"vertical"}}/>
              <div style={{display:"flex",flexDirection:"column",gap:2,flexShrink:0,width:66}}>
                <div style={{fontSize:10,color:"var(--color-text-tertiary)",textAlign:"center"}}>min</div>
                <input type="number" value={step.duration} min={0} onChange={e=>upStep(step.id,"duration",parseInt(e.target.value)||0)} style={{...inp,textAlign:"center",padding:"8px 4px"}}/>
              </div>
              <button onClick={()=>delStep(step.id)} style={{background:"none",border:"none",color:"var(--color-text-danger)",cursor:"pointer",fontSize:18,padding:"2px",flexShrink:0,lineHeight:1,fontFamily:"var(--font-sans)"}}>×</button>
            </div>
            <div style={{paddingLeft:34}}>
              <input value={step.tip||""} onChange={e=>upStep(step.id,"tip",e.target.value)} placeholder="💡 Optional tip for this step…" style={{...inp,fontSize:12,padding:"7px 10px",background:"var(--color-background-secondary)"}}/>
            </div>
          </div>
        ))}
      </div>

      {/* ── Notes & Tags ─────────────────────────────────────────────────── */}
      <Fld label="Notes & tips" style={{marginBottom:14}}>
        <textarea value={r.notes} onChange={e=>up("notes",e.target.value)} placeholder="General tips, storage info, notes from the original post…" rows={3} style={{...inp,resize:"vertical"}}/>
      </Fld>
      <Fld label="Tags (comma-separated)">
        <input value={(r.tags||[]).join(", ")} onChange={e=>up("tags",e.target.value.split(",").map(t=>t.trim()).filter(Boolean))} placeholder="bread, matcha, beginner…" style={inp}/>
      </Fld>
    </div>
  );
}

// ─── Field label wrapper ─────────────────────────────────────────────────────
function Fld({ label, children, style }) {
  return (
    <div style={{display:"flex",flexDirection:"column",gap:5,...style}}>
      <label style={{fontSize:11,fontWeight:500,color:"var(--color-text-tertiary)",textTransform:"uppercase",letterSpacing:0.5}}>{label}</label>
      {children}
    </div>
  );
}
