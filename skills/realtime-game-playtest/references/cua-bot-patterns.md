# cua 像素 bot 参考代码（2026-12-22 实测于 UrhoX《御剑渡劫》经典试炼）

以下代码都在 `cua_run_code` 的 TypeScript REPL 里直接运行。`fs` 和 `decodePNG` 是之前同一 REPL 里 `await import('node:fs')` / 函数声明留下的；新会话里按下面重新声明一次即可。

## 0. 前置：找窗口 + 截图

```ts
const fs = await import('node:fs');
const app = await cua.getApp('<exe 绝对路径>');
const wins = await app.getWindows();
const gwin = await app.getWindow(wins[0].windowId);   // 多个窗口时先看 bounds/title 选对
const shot = await gwin.getScreenshot();               // {path,width,height}
```

- TapTap Maker 本地预览：`maker_local_preview start`，`target_dir` 指向带 `.maker-preview` 的检出；启动后窗口 exe 在返回的 `executable` 字段里。
- 一个 UrhoX 窗口约 1924×1127；`getScreenshot()` ≈ 200ms，`decodePNG` ≈ 50ms。

## 1. 纯 JS 解码 PNG（无第三方库）

```ts
const zlib = await import('node:zlib');
function decodePNG(buf:any){
  let pos = 8, width=0, height=0, colorType=6; const idat:any[]=[];
  while(pos < buf.length){
    const len = buf.readUInt32BE(pos); const type = buf.toString('ascii', pos+4, pos+8);
    const data = buf.subarray(pos+8, pos+8+len);
    if(type==='IHDR'){ width=data.readUInt32BE(0); height=data.readUInt32BE(4); colorType=data[9]; }
    else if(type==='IDAT'){ idat.push(data); }
    else if(type==='IEND') break;
    pos += 12 + len;
  }
  const raw = zlib.inflateSync(Buffer.concat(idat));
  const bpp = colorType===6?4: colorType===2?3: colorType===0?1: colorType===4?2: 0;
  const stride = width*bpp; const out = Buffer.alloc(height*stride); let p=0;
  for(let y=0;y<height;y++){
    const f = raw[p++]; const line = raw.subarray(p, p+stride); p+=stride;
    const prev = y>0? out.subarray((y-1)*stride, y*stride) : null;
    const cur = out.subarray(y*stride, (y+1)*stride);
    for(let x=0;x<stride;x++){
      const a = x>=bpp ? cur[x-bpp] : 0; const b = prev ? prev[x] : 0; const c = (prev && x>=bpp) ? prev[x-bpp] : 0;
      let v = line[x];
      if(f===1) v=(v+a)&255; else if(f===2) v=(v+b)&255; else if(f===3) v=(v+((a+b)>>1))&255;
      else if(f===4){ const pa=Math.abs(b-c), pb=Math.abs(a-c), pc=Math.abs(a+b-2*c); const pr=(pa<=pb&&pa<=pc)?a:(pb<=pc?b:c); v=(v+pr)&255; }
      cur[x]=v;
    }
  }
  return {width,height,bpp,out};
}
```

取像素：`const px=(x,y)=>{const i=(y*im.width+x)*im.bpp;return [im.out[i],im.out[i+1],im.out[i+2]];};`

## 2. 暂停校准（先冻结再采样）

```ts
await gwin.pressKey('p');           // 该游戏 P / Esc 切换暂停；先确认暂停卡片出现
await sleep(300);
const shot = await gwin.getScreenshot();
const im = decodePNG(fs.readFileSync(shot.path));
```

- 校准玩家色：`b>140 && r<70 && 70<g<150`（蓝色星形）；最大连通域质心即玩家 x。
- 校准世界映射：按住 `a` 600ms 到左边界 → 截图质心（757），回中（960）→ `screen_x = 960 + (world_x-240)*1.37`。
- 敌弹：暖粉色 `r>170 && r-g>35 && g>100 && b>90 && b<200`，面积 `n>=50`。
- 敌人：暗红 `r>=g+8 && r<130 && g<90 && b<130 && (r+g+b)<170`，面积 `n>=250`；HUD 下方 y≥250 起扫，避免 HUD 假阳性。
- **一定从暂停帧采样**，不要背色值；不同渲染/光晕下色值会偏。

## 3. 分析函数（玩家 / 敌弹 / 敌人）

```ts
function botAnalyze(im:any){
  const W=im.width,H=im.height,out=im.out,bpp=im.bpp;
  const isB=(x:number,y:number)=>{const i=(y*W+x)*bpp;const r=out[i],g=out[i+1],b=out[i+2];return b>140&&r<70&&g>70&&g<150;};
  // 玩家：底部区域最大蓝色连通域
  let player:any=null; const seen=new Uint8Array(W*H);
  for(let y=760;y<900;y++)for(let x=560;x<1320;x++){ if(seen[y*W+x]||!isB(x,y))continue; let st=[[x,y]]; seen[y*W+x]=1; let n=0,sx=0;
    while(st.length){const p=st.pop()!; const cx=p[0],cy=p[1]; n++;sx+=cx; for(const d of [[1,0],[-1,0],[0,1],[0,-1]]){const nx=cx+d[0],ny=cy+d[1]; if(nx<560||nx>=1320||ny<760||ny>=900||seen[ny*W+nx]||!isB(nx,ny))continue; seen[ny*W+nx]=1; st.push([nx,ny]);}}
    if(!player||n>player.n) player={n,x:Math.round(sx/n)}; }
  // 敌弹：暖粉连通域 n>=50
  const seenO=new Uint8Array(W*H); const orbs:any[]=[];
  const isO=(x:number,y:number)=>{const i=(y*W+x)*bpp;const r=out[i],g=out[i+1],b=out[i+2];return r>170&&r-g>35&&g>100&&b>90&&b<200;};
  for(let y=240;y<870;y++)for(let x=650;x<1280;x++){ if(seenO[y*W+x]||!isO(x,y))continue; let st=[[x,y]]; seenO[y*W+x]=1; let n=0,sx=0,sy=0;
    while(st.length){const p=st.pop()!; const cx=p[0],cy=p[1]; n++;sx+=cx;sy+=cy; for(const d of [[1,0],[-1,0],[0,1],[0,-1]]){const nx=cx+d[0],ny=cy+d[1]; if(nx<650||nx>=1280||ny<240||ny>=870||seenO[ny*W+nx]||!isO(nx,ny))continue; seenO[ny*W+nx]=1; st.push([nx,ny]);}}
    if(n>=50) orbs.push({x:Math.round(sx/n),y:Math.round(sy/n),n}); }
  // 敌人：暗红连通域 n>=250
  const seenE=new Uint8Array(W*H); const enemies:any[]=[];
  const isE=(x:number,y:number)=>{const i=(y*W+x)*bpp;const r=out[i],g=out[i+1],b=out[i+2];return r>=g+8&&r<130&&g<90&&b<130&&(r+g+b)<170;};
  for(let y=250;y<860;y++)for(let x=735;x<1190;x++){ if(seenE[y*W+x]||!isE(x,y))continue; let st=[[x,y]]; seenE[y*W+x]=1; let n=0,sx=0,sy=0;
    while(st.length){const p=st.pop()!; const cx=p[0],cy=p[1]; n++;sx+=cx;sy+=cy; for(const d of [[1,0],[-1,0],[0,1],[0,-1]]){const nx=cx+d[0],ny=cy+d[1]; if(nx<735||nx>=1190||ny<250||ny>=860||seenE[ny*W+nx]||!isE(nx,ny))continue; seenE[ny*W+nx]=1; st.push([nx,ny]);}}
    if(n>=250) enemies.push({n,x:Math.round(sx/n),y:Math.round(sy/n)}); }
  return {player,orbs,enemies};
}
```

## 4. 按键管理 + 有界主循环

```ts
const sleepF=(ms:number)=>new Promise(r=>setTimeout(r,ms));
const BOT:any={dir:null};
async function botSetDir(d:string|null){
  if(BOT.dir===d) return;
  if(BOT.dir==='a') await gwin.sendKeyEvent('a','up');
  if(BOT.dir==='d') await gwin.sendKeyEvent('d','up');
  BOT.dir=d;
  if(d==='a') await gwin.sendKeyEvent('a','down');
  if(d==='d') await gwin.sendKeyEvent('d','down');
}
function botSig(im:any){ let h=0; const a=im.out; for(let i=0;i<a.length;i+=997) h=(h*31+a[i])|0; return h; }

async function botRun(msBudget:number, opts:any={}){
  const t0=Date.now(); const log:any[]=[]; let lastSig:any=null, same=0; let finalShot:any=null;
  if(opts.pressP!==false){ await gwin.pressKey('p'); await sleepF(120); }   // 从暂停恢复
  let it=0;
  while(Date.now()-t0 < msBudget){
    it++;
    const shot=await gwin.getScreenshot(); const im=decodePNG(fs.readFileSync(shot.path));
    const sig=botSig(im);
    if(sig===lastSig) same++; else { same=0; lastSig=sig; }
    finalShot=shot;
    if(same>=2 && it>3){ log.push({it,frozen:true,t:Date.now()-t0}); break; }   // 选卡/结算/暂停
    const a=botAnalyze(im); const px=a.player?a.player.x:null;
    let dir:string|null=null, why='';
    if(px!==null){
      let threat:any=null;
      for(const o of a.orbs){ if(o.y>560 && o.y<880 && Math.abs(o.x-px)<70){ threat=o; break; } }
      let nearE:any=null;
      for(const e of a.enemies){ if(e.y>745 && Math.abs(e.x-px)<58){ nearE=e; break; } }
      if(threat){ dir=(px>=threat.x)?'d':'a'; why='dodge-orb';
        if(dir==='d'&&px>1140) dir='a'; if(dir==='a'&&px<790) dir='d'; }
      else if(nearE){ dir=(px>=nearE.x)?'d':'a'; why='dodge-enemy';
        if(dir==='d'&&px>1140) dir='a'; if(dir==='a'&&px<790) dir='d'; }
      else { let target:any=null; for(const e of a.enemies){ if(!target||e.y>target.y) target=e; }
        if(target){ const tx=Math.max(780,Math.min(1145,target.x)); if(px<tx-16) dir='d'; else if(px>tx+16) dir='a'; why='aim'; } }
    }
    await botSetDir(dir);
    log.push({it,px,orbs:a.orbs.length,enemies:a.enemies.length,dir,why});
    await sleepF(opts.step||25);
  }
  await botSetDir(null);            // 退出前一定松开所有键
  return {log,finalShot,iters:it};
}
```

调用：`const r = await botRun(15000, {pressP:false}); inspect(r.log.slice(-8)); inspect(r.finalShot);`
`cua_run_code` 记得设 `timeoutMs`（默认 120s，按预算加）。

## 5. 回合切换（冻结后由模型接管）

```ts
// 画面冻结 = 选卡 / 结算 / 暂停。看 finalShot 决定：
await gwin.pressKey('3');          // 选第 3 张卡
await sleepF(900);
const r2 = await botRun(15000, {pressP:false});
```

## 6. 已知局限（写进报告）

- 循环约 3–4 次/秒，弹幕速度 200–400 px/s 时一帧位移 60–130px → 只能做"接近阈值"规避，做不了精细走位。
- 未接 OCR：预警文字（"右侧将扫 · 0.6 秒 · 往左躲"）抓不到；接入 `vision_toolkit_*` / `modlens_read_image` / `toolbox_*` 后可在冻结帧读 HUD/卡牌文字。
- 没有弹速跟踪：需要预测落点时要记录上一帧 orb 位置估 `vx,vy`。
- 音频、触屏、第 4 波之后内容未验证。
