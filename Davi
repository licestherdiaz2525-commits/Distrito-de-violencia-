-- Script Hub | Eclipse Edition | Violence District V8.2 | Eclipse UI; isolated startup; no HTTP startup
-- Owner: CEN | Script Hub Development Team
-- Rebuild of V5.2.4. Use only in an experience you own or are authorized to test.
-- Client-side observations and tests; server acceptance is not established.
-- UI: native Roblox instances; no third-party runtime download.
-- No anti-cheat bypass, hidden remote discovery, or automatic external messages.
-- Optional local features default OFF. The speed monitor is read-only.

local VERSION = '8.2.0'
local INVITE = 'https://discord.gg/qJPGNJdze'
local function clamp(x,a,b) return math.max(a,math.min(b,x)) end
local function finite(x) return type(x)=='number' and x==x and x>-math.huge and x<math.huge end
local function wrap(x) return (x+180)%360-180 end
local function count(t) local n=0; for _ in pairs(t) do n=n+1 end; return n end
local function norm(s) return tostring(s or ''):lower():gsub('[^%w]','') end
local function copy(t) local n={}; for k,v in pairs(t) do n[k]=v end; return n end
local function arrayKeys(t) local a={}; for k in pairs(t) do a[#a+1]=k end; return a end
local function parseTimer(s)
    local m,v=tostring(s):match('^%s*(%d%d?):(%d%d)%s*$')
    if m and tonumber(v)<60 then return tonumber(m)*60+tonumber(v) end
end
local function roleName(s)
    s=norm(s)
    if s:find('killer',1,true) or s=='asesino' or s=='asesinos' then return 'Killer' end
    if s:find('survivor',1,true) or s=='superviviente' or s=='supervivientes' or s=='sobreviviente' or s=='sobrevivientes' then return 'Survivor' end
end
-- Explicit role values only. Never guess from health, equipment or proximity.
local function explicitRole(v)
    local n=norm(v)
    if n=='killer' or n=='killers' or n=='asesino' or n=='asesinos' then return 'Killer' end
    if n=='survivor' or n=='survivors' or n=='superviviente' or n=='supervivientes' or n=='sobreviviente' or n=='sobrevivientes' then return 'Survivor' end
end
local function resolveEvidence(list)
    local found,source
    for _,e in ipairs(list) do
        local r=explicitRole(e.value)
        if r then
            if found and found~=r then return nil,'Conflicting explicit roles' end
            found=r; source=source or e.source
        end
    end
    return found,source or 'No explicit role data'
end
local function phaseText(t)
    t=tostring(t):lower()
    for _,p in ipairs({'waiting for the next round','waiting for next round','intermission','round starts in','next round starts','esperando la siguiente ronda','la ronda comienza','intermedio'}) do
        if t:find(p,1,true) then return 'lobby' end
    end
    for _,p in ipairs({'round started','ronda iniciada','la ronda ha comenzado'}) do
        if t:find(p,1,true) then return 'active' end
    end
end
-- Preferences are data, not runtime state. They survive a UI reconstruction.
local DEFAULT={fill=.7,outline=0,text=14,hitSize=12,hitAlpha=.65,offset=109,width=14,
    uiScale=1,espRange=300,espLimit=26,espInterval=.25,skillRetry=.5,skillCooldown=.18,
    leverInterval=1.25,leverRange=15,privacy=false,killerNotify=true,skill=false,
    noclip=false,idle=false,hitKiller=false,hitAll=false,lever=false,Survivor=false,
    Killer=false,Generator=false,Hook=false,Gate=false,Window=false,Pallet=false,
    names=false,dist=false,items=false,health=false,repair=true,hitVisual=true,
    autoRecover=true,diagnosticNotice=true,parry=false,parryRange=10,parryCooldown=60,
    touchCompatibility=false,touchHoldMs=75,touchUseInset=true,touchSmallIds=false}
local LIMITS={fill={0,1},outline={0,1},text={10,28},hitSize={2,25},hitAlpha={0,1},offset={70,145},width={4,30},
    uiScale={.6,1.4},espRange={25,600},espLimit={1,30},espInterval={.12,1},skillRetry={.2,2},skillCooldown={.12,.6},
    leverInterval={.5,3},leverRange={3,25},parryRange={4,18},parryCooldown={50,70},touchHoldMs={35,150}}
local function validSetting(key,v)
    local d=DEFAULT[key]; if d==nil then return nil end
    if type(d)=='boolean' then if type(v)=='boolean' then return v end; return nil end
    if finite(v) and LIMITS[key] then return clamp(v,LIMITS[key][1],LIMITS[key][2]) end
end
local function normalizePrefs(src)
    local out=copy(DEFAULT)
    if type(src)=='table' then for k,v in pairs(src) do local x=validSetting(k,v); if x~=nil then out[k]=x end end end
    return out
end
-- Detect angle crossings without treating a wrap at +/-180 as a hit.
local function crossedZone(previous,current,width)
    if math.abs(current)<=width/2 then return true end
    if previous==nil then return false end
    local delta=wrap(current-previous)
    if math.abs(delta)>80 or delta==0 then return false end
    local endAngle=previous+delta
    return (previous<0 and endAngle>=0) or (previous>0 and endAngle<=0)
end
local function decidePhase(lobby,active,timer,last,now,lastEvidence)
    if lobby then return 'lobby',now end
    if active or (timer and timer>=90) then return 'active',now end
    if timer and last=='active' then return 'active',now end
    if now-lastEvidence>8 then return 'unknown',lastEvidence end
    return last,lastEvidence
end
-- Fail closed if the live menu is lost. A temporary input mask or ordinary
-- minimization is not a disappearance. No gameplay module runs before Ready.
local ACTIVE_FEATURES={'parry','skill','lever','noclip','idle','hitAll','hitKiller',
    'Survivor','Killer','Generator','Hook','Gate','Window','Pallet',
    'names','dist','items','health','repair','privacy','killerNotify'}
local function clearActivePrefs(prefs)
    for _,key in ipairs(ACTIVE_FEATURES) do prefs[key]=false end
end
local function lostMenu(ready,attached,guiEnabled,mainVisible,minimized,masked)
    if not ready then return nil end
    if not attached then return 'Menu removed' end
    if not guiEnabled then return 'Menu disabled' end
    if not mainVisible and not minimized and not masked then return 'Menu hidden without restore control' end
end
-- Input ownership must not be affected by another module's reset.
local function ownsInput(pending,owner)
    return pending~=nil and (owner==nil or pending.owner==owner)
end
local function touchParameters(platform,compatibility,holdMs,smallIds,owner)
    local compat=norm(platform):find('android',1,true)~=nil or compatibility
    local duration=compat and clamp(holdMs,35,150)/1000 or .035
    local base=smallIds and 7 or 8822
    return duration,base+(owner=='parry' and 1 or 0)
end
-- A call that returns nil can be normal; an explicit false is a refusal.
local function inputAccepted(ok,result)
    return ok and result~=false
end
local function mobileRoute(platform,touch,force)
    return touch==true or force==true or norm(platform):find('android',1,true)~=nil or norm(platform):find('ios',1,true)~=nil
end
local function runTests()
    local total=0
    local function check(v,m) total=total+1; assert(v,m or ('Test '..total)) end
    check(wrap(181)==-179); check(wrap(-181)==179); check(wrap(360)==0)
    check(crossedZone(-12,12,8)); check(crossedZone(12,-12,8)); check(not crossedZone(179,-179,8))
    check(not crossedZone(-100,100,8)); check(crossedZone(nil,0,14)); check(not crossedZone(nil,20,14))
    check(parseTimer('13:09')==789); check(parseTimer('00:05')==5); check(parseTimer('0:60')==nil); check(parseTimer('hello')==nil)
    check(roleName('Killers')=='Killer'); check(roleName('Survivor')=='Survivor'); check(roleName('Lobby')==nil)
    check(roleName('Asesino')=='Killer'); check(roleName('Supervivientes')=='Survivor')
    check(explicitRole('Survivors')=='Survivor'); check(explicitRole('KILLER')=='Killer')
    check(explicitRole('KillerAbility')==nil); check(explicitRole('Lobby')==nil)
    local r,src=resolveEvidence({{value='Survivor',source='Player.Role'}}); check(r=='Survivor'); check(src=='Player.Role')
    check(resolveEvidence({{value='Survivor',source='Player'},{value='Killer',source='Character'}})==nil)
    check(resolveEvidence({{value='Unknown',source='Player'}})==nil)
    check(phaseText('Waiting for the next round')=='lobby'); check(phaseText('Ronda iniciada')=='active')
    local p=normalizePrefs({skill=true,fill=3,width=-1,hitAll='yes',unknown=true,privacy=false})
    check(p.skill==true); check(p.fill==1); check(p.width==4); check(p.hitAll==false); check(p.unknown==nil); check(p.privacy==false)
    check(validSetting('fill',0/0)==nil); check(validSetting('fill',math.huge)==nil)
    check(decidePhase(true,true,500,'active',10,0)=='lobby'); check(decidePhase(false,false,500,'unknown',10,0)=='active')
    check(decidePhase(false,false,10,'active',10,5)=='active'); check(decidePhase(false,false,nil,'active',20,5)=='unknown')
    for key,d in pairs(DEFAULT) do check(validSetting(key,d)==d,key) end
    for key,r in pairs(LIMITS) do check(validSetting(key,r[1]-10)==r[1],key); check(validSetting(key,r[2]+10)==r[2],key) end
    check(lostMenu(false,false,false,false,false,false)==nil)
    check(lostMenu(true,false,true,true,false,false)=='Menu removed')
    check(lostMenu(true,true,false,true,false,false)=='Menu disabled')
    check(lostMenu(true,true,true,false,false,false)=='Menu hidden without restore control')
    check(lostMenu(true,true,true,false,true,false)==nil)
    check(lostMenu(true,true,true,false,false,true)==nil)
    check(lostMenu(true,true,true,true,false,false)==nil)
    local active=copy(DEFAULT); for _,key in ipairs(ACTIVE_FEATURES) do active[key]=true end
    clearActivePrefs(active)
    for _,key in ipairs(ACTIVE_FEATURES) do check(active[key]==false,key) end
    check(active.hitVisual==DEFAULT.hitVisual); check(active.hitSize==DEFAULT.hitSize)
    check(not ownsInput(nil,'skill'))
    check(ownsInput({owner='skill'},'skill'))
    check(not ownsInput({owner='parry'},'skill'))
    check(not ownsInput({owner='skill'},'parry'))
    check(ownsInput({owner='parry'},nil))
    local duration,id=touchParameters('IOS',false,75,false,'skill')
    check(duration==.035 and id==8822)
    duration,id=touchParameters('Android',false,75,false,'parry')
    check(duration==.075 and id==8823)
    duration,id=touchParameters('Unknown',true,100,true,'skill')
    check(duration==.1 and id==7)
    duration,id=touchParameters('Unknown',true,500,true,'parry')
    check(duration==.15 and id==8)
    check(inputAccepted(true,nil)); check(inputAccepted(true,true)); check(not inputAccepted(true,false)); check(not inputAccepted(false,'error'))
    check(mobileRoute('Android',false,false)); check(mobileRoute('Enum.Platform.Android',false,false)); check(mobileRoute('IOS',false,false)); check(mobileRoute('Unknown',true,false)); check(mobileRoute('Unknown',false,true)); check(not mobileRoute('Windows',false,false))
    return total
end
if ...=='__TEST_ONLY__' then return runTests() end

-- Startup status is independent of LucidUI. It is removed when the menu opens.
local boot={stage='Initializing',cleanup=nil}
local function bootMessage(message,failed)
    if failed then warn('[Script Hub startup] '..tostring(message)) else print('[Script Hub startup] '..tostring(message)) end
    pcall(function()
        local player=game:GetService('Players').LocalPlayer
        local pg=player and player:FindFirstChildOfClass('PlayerGui')
        if not pg then
            game:GetService('StarterGui'):SetCore('SendNotification',{Title='Script Hub',Text=tostring(message):sub(1,170),Duration=8})
            return
        end
        local old=pg:FindFirstChild('SH_VD_Startup')
        if old then old:Destroy() end
        local gui=Instance.new('ScreenGui'); gui.Name='SH_VD_Startup'; gui.ResetOnSpawn=false; gui.DisplayOrder=190; gui.Parent=pg
        local label=Instance.new('TextButton'); label.AnchorPoint=Vector2.new(.5,.5); label.Position=UDim2.fromScale(.5,.5); label.Size=UDim2.new(.85,0,0,132)
        label.BackgroundColor3=Color3.fromRGB(40,25,59); label.TextColor3=Color3.new(1,1,1); label.TextWrapped=true; label.TextSize=16
        label.Text='SCRIPT HUB | '..(failed and 'STARTUP ERROR' or 'LOADING')..'\n'..tostring(message):sub(1,450)..(failed and '\nTap to dismiss' or '')
        label.Parent=gui
        if failed then label.Activated:Connect(function() gui:Destroy() end) end
    end)
end
local function clearBoot()
    pcall(function()
        local p=game:GetService('Players').LocalPlayer; local pg=p and p:FindFirstChildOfClass('PlayerGui')
        local g=pg and pg:FindFirstChild('SH_VD_Startup'); if g then g:Destroy() end
    end)
end
local function start()
boot.stage='Waiting for local game'
bootMessage('Starting Eclipse UI...',false)
local P=game:GetService('Players')
local R=game:GetService('RunService')
local I=game:GetService('UserInputService')
local GS=game:GetService('GuiService')
local C=Color3.fromRGB
boot.stage='Wait for game and player'
local deadline=os.clock()+20
while not game:IsLoaded() and os.clock()<deadline do task.wait(.1) end
assert(game:IsLoaded(),'Game did not finish loading')
local me=P.LocalPlayer
deadline=os.clock()+20
while not me and os.clock()<deadline do task.wait(.1); me=P.LocalPlayer end
assert(me,'LocalPlayer unavailable')
-- Shared preferences are optional; do not assume an environment accessor exists.
local env=_G
if type(getgenv)=='function' then
    local ok,value=pcall(getgenv)
    if ok and type(value)=='table' then env=value end
end
local initialGui=me:WaitForChild('PlayerGui',20)
assert(initialGui,'PlayerGui unavailable after 20 seconds')
local previous=env.ScriptHubVDStop or env.PhantomStop
if type(previous)=='function' then pcall(previous) end
boot.stage='Initialize menu'; bootMessage('Opening local menu...',false)
local saved=env.ScriptHubVDPrefs
local S=normalizePrefs(saved)
-- Do not automatically start gameplay tests after a fresh injection. Rebuilding
-- the menu within this session does preserve the user's explicit preferences.
clearActivePrefs(S)
local colors={Survivor=C(0,235,95),Killer=C(255,65,85),Generator=C(95,190,255),Hook=C(255,75,85),Gate=C(255,220,0),Window=C(255,255,255),Pallet=C(255,145,25)}
local accent=C(123,197,255)
local worldKinds={'Generator','Hook','Gate','Window','Pallet'}
local A={alive=true,pg=initialGui,started=os.clock(),frame=0,fps=0,ping=nil,logs={},workers={},
    uiGeneration=0,rebuilding=false,nextBuild=0,desiredVisible=true,builds=0,failures=0,revision=0,
    charGeneration=0,mapGeneration=0,controls={},display={},phase='unknown',phaseEvidence=-math.huge,
    skillStatus='Off',skillAttempts=0,skillSent=0,skillFailures=0,skillDisappeared=0,leverAttempts=0,
    menuState='Starting',lastNotice={},auditAt=0,scope=nil,window=nil,lib=nil,dock=nil,uiScope=nil,dockScope=nil}
local unload
A.uiReady=false; A.hiddenSince=nil
local function now() return os.clock() end
local function destroy(o) if o then pcall(function() o:Destroy() end) end end
local function disconnect(c) if c then pcall(function() c:Disconnect() end) end end
local Scope={}; Scope.__index=Scope
function Scope.new() return setmetatable({closed=false,items={}},Scope) end
function Scope:add(fn)
    if self.closed then pcall(fn) else self.items[#self.items+1]=fn end
end
function Scope:connect(signal,fn)
    if self.closed then return end
    local c=signal:Connect(fn); self:add(function() disconnect(c) end); return c
end
function Scope:instance(o) self:add(function() destroy(o) end); return o end
function Scope:close()
    if self.closed then return end; self.closed=true
    for i=#self.items,1,-1 do pcall(self.items[i]) end; self.items={}
end
A.scope=Scope.new()
local function log(level,tag,message)
    local entry={at=now(),level=level,tag=tag,text=tostring(message):sub(1,320)}
    A.logs[#A.logs+1]=entry; if #A.logs>80 then table.remove(A.logs,1) end
    if level=='ERROR' then warn(('[Script Hub/%s] %s'):format(tag,entry.text)) end
end
local function notice(tag,message,force)
    if not force and now()-(A.lastNotice[tag] or -math.huge)<8 then return end
    A.lastNotice[tag]=now(); log('INFO',tag,message)
    if A.lib and S.diagnosticNotice then pcall(function() A.lib:Notify({Title='SCRIPT HUB | '..tag,Message=tostring(message),Duration=4}) end) end
end
local function guarded(tag,fn)
    local ok,e=xpcall(fn,function(err) return tostring(err) end)
    if not ok then log('ERROR',tag,e) end
    return ok,e
end
local function persist() env.ScriptHubVDPrefs=copy(S) end
local function root(pl) local ch=pl.Character; return ch and ch:FindFirstChild('HumanoidRootPart') end
local function hum(pl) local ch=pl.Character; return ch and ch:FindFirstChildOfClass('Humanoid') end
-- Read public replicated role metadata, if provided by the experience.
-- These are candidate field names, not verified game-specific contracts.
local ROLE_KEYS={'Role','PlayerRole','RoundRole','TeamRole','role','playerRole','roundRole','Rol','rol','Team','team'}
local RoleState={cache=setmetatable({}, {__mode='k'}),ttl=.20,source='Waiting',unknown=0,known=0}
local function collectRole(obj,label,evidence)
    if not obj then return end
    for _,key in ipairs(ROLE_KEYS) do
        local ok,v=pcall(function() return obj:GetAttribute(key) end)
        if ok and type(v)=='string' then evidence[#evidence+1]={value=v,source=label..'.@'..key} end
        local child=obj:FindFirstChild(key)
        if child and child:IsA('StringValue') then evidence[#evidence+1]={value=child.Value,source=label..'.'..key} end
        if child and child:IsA('ObjectValue') and child.Value and child.Value:IsA('Team') then evidence[#evidence+1]={value=child.Value.Name,source=label..'.'..key} end
    end
end
local function role(pl)
    local t=now(); local ch=pl.Character; local team=pl.Team
    local cached=RoleState.cache[pl]
    if cached and cached.ch==ch and cached.team==team and t-cached.at<RoleState.ttl then return cached.role,cached.source end
    local found,source
    if team then
        found=roleName(team.Name)
        if found then source='Player.Team: '..team.Name end
    end
    if not found then
        local evidence={}
        collectRole(pl,'Player',evidence); collectRole(ch,'Character',evidence)
        if ch then collectRole(ch:FindFirstChildOfClass('Humanoid'),'Humanoid',evidence) end
        found,source=resolveEvidence(evidence)
        if not found and team then source=source..' | Team: '..team.Name end
    end
    RoleState.cache[pl]={at=t,ch=ch,team=team,role=found,source=source}
    return found,source
end
local function invalidateRoles() RoleState.cache=setmetatable({}, {__mode='k'}) end
local function healthy(pl) local h=hum(pl); return h and h.Health>0 end
local function dist(part)
    local r=root(me); if not r or not part or not part:IsA('BasePart') then return math.huge end
    return (r.Position-part.Position).Magnitude
end
local function isVisible(o)
    local p=o
    while p and p~=A.pg do
        if p:IsA('GuiObject') and not p.Visible then return false end
        if p:IsA('ScreenGui') and not p.Enabled then return false end
        p=p.Parent
    end
    return p==A.pg
end
local function selfUI(o)
    return (A.dock and o:IsDescendantOf(A.dock)) or (A.window and A.window.Gui and o:IsDescendantOf(A.window.Gui))
end
local function setDisplay(name,text)
    local obj=A.display[name]; if not obj then return end
    if obj.last==text then return end
    local ok,e=pcall(function() obj.control:Set(text) end)
    if ok then obj.last=text else log('ERROR','Display '..name,e) end
end

-- Scheduler: one Heartbeat; independent failure counters and bounded retry.
local function addWorker(name,interval,fn)
    A.workers[name]={name=name,interval=interval,fn=fn,due=0,runs=0,errors=0,streak=0,lastMs=0,maxMs=0,status='Waiting'}
end
local function runWorker(w,t)
    if not A.alive or t<w.due or w.busy then return end
    w.busy=true
    local start=now(); local ok,e=pcall(w.fn,t)
    w.busy=false
    w.runs=w.runs+1; w.lastMs=(now()-start)*1000; w.maxMs=math.max(w.maxMs,w.lastMs)
    local gap=type(w.interval)=='function' and w.interval() or w.interval
    if ok then w.streak=0; w.status=type(e)=='string' and e or 'Ran (result unverified)'; w.due=t+gap
    else
        w.errors=w.errors+1; w.streak=w.streak+1; w.status=tostring(e):sub(1,150)
        w.due=t+math.max(gap,math.min(8,.25*2^math.min(w.streak,5)))
        if w.streak==1 or w.streak%5==0 then log('ERROR',w.name,e) end
    end
end
local function resetWorkers()
    for _,w in pairs(A.workers) do w.streak=0; w.due=0; w.status='Retry requested' end
end

-- Map cache: event-driven dirty queue and bounded batches; no full scan every frame.
local Map={instance=nil,scope=nil,objects={},queue={},head=1,lastAudit=0,queued={},scanCount=0,processed=0}
local function classify(o)
    if not o or not o:IsA('Model') then return end
    if o:GetAttribute('RepairProgress')~=nil then return 'Generator' end
    local n=norm(o.Name)
    if n=='hook' then return 'Hook' end
    if n:find('gate',1,true) or n:find('exitlever',1,true) then return 'Gate' end
    if n:find('pallet',1,true) then return 'Pallet' end
    if n:find('window',1,true) then return 'Window' end
end
local function partOf(o)
    if not o or not o.Parent then return end
    return o.PrimaryPart or o:FindFirstChildWhichIsA('BasePart',true)
end
local function queueModel(o)
    if o and o:IsA('Model') and not Map.queued[o] then Map.queued[o]=true; Map.queue[#Map.queue+1]=o end
end
local function queueAncestors(o)
    local p=o
    while p and p~=Map.instance do queueModel(p); p=p.Parent end
end
local function mapBind(m)
    if Map.scope then Map.scope:close() end
    Map.scope=Scope.new(); Map.instance=m; Map.objects={}; Map.queue={}; Map.queued={}; Map.head=1
    A.mapGeneration=A.mapGeneration+1; Map.lastAudit=now()
    if m then
        Map.scope:connect(m.DescendantAdded,queueAncestors)
        Map.scope:connect(m.DescendantRemoving,function(o)
            Map.objects[o]=nil; queueAncestors(o.Parent)
        end)
        for _,o in ipairs(m:GetDescendants()) do queueModel(o) end
        Map.scanCount=Map.scanCount+1
    end
    log('INFO','Map',m and 'Map connected' or 'Waiting for Map')
end
local function mapTick(t)
    local m=workspace:FindFirstChild('Map')
    if m~=Map.instance then mapBind(m) end
    if not m then return end
    if t-Map.lastAudit>=12 and Map.head>#Map.queue then
        Map.lastAudit=t; Map.scanCount=Map.scanCount+1
        for _,o in ipairs(m:GetDescendants()) do queueModel(o) end
    end
    for _=1,100 do
        local o=Map.queue[Map.head]; if not o then break end
        Map.head=Map.head+1; Map.queued[o]=nil; Map.processed=Map.processed+1
        if o.Parent and o:IsDescendantOf(m) then Map.objects[o]=classify(o) else Map.objects[o]=nil end
    end
    if Map.head>#Map.queue then Map.queue={}; Map.head=1 end
end
addWorker('Map cache',.2,function(t) mapTick(t); return Map.instance and ('%d indexed'):format(count(Map.objects)) or 'Waiting for Map' end)

-- ESP: scoped overlays, range and budget, updated only when values change.
local Overlay={entries={},visible=0}
local function removeOverlay(o)
    local x=Overlay.entries[o]; if not x then return end
    destroy(x.h); destroy(x.b); Overlay.entries[o]=nil
end
local function clearOverlays() for _,o in ipairs(arrayKeys(Overlay.entries)) do removeOverlay(o) end; Overlay.visible=0 end
-- The marker belongs to its target, not to the replaceable CurrentCamera.
local function overlayFor(o,part,kind,text)
    if not o.Parent or not part.Parent then removeOverlay(o); return end
    local x=Overlay.entries[o]
    if x and (x.h.Parent~=o or x.b.Parent~=part or x.part~=part) then removeOverlay(o); x=nil end
    if not x then
        -- Register each allocation before setting properties so a partial creation
        -- can be cleaned up even if a graphics property fails.
        x={part=part}; Overlay.entries[o]=x
        local h=Instance.new('Highlight'); x.h=h; h.Name='SH_VD_Highlight'; h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop; h.Adornee=o; h.Parent=o
        local b=Instance.new('BillboardGui'); x.b=b; b.Name='SH_VD_Label'; b.AlwaysOnTop=true; b.Size=UDim2.fromOffset(210,68); b.StudsOffset=Vector3.new(0,3,0); b.Adornee=part; b.Parent=part
        local l=Instance.new('TextLabel'); x.l=l; l.BackgroundTransparency=1; l.Size=UDim2.fromScale(1,1); l.Font=Enum.Font.GothamMedium; l.TextStrokeTransparency=.25; l.TextWrapped=true; l.Parent=b
    end
    local c=colors[kind]
    if x.color~=c then x.h.FillColor=c; x.h.OutlineColor=c; x.l.TextColor3=c; x.color=c end
    if x.fill~=S.fill then x.h.FillTransparency=S.fill; x.fill=S.fill end
    if x.outline~=S.outline then x.h.OutlineTransparency=S.outline; x.outline=S.outline end
    if x.size~=S.text then x.l.TextSize=S.text; x.size=S.text end
    if x.text~=text then x.l.Text=text; x.b.Enabled=text~=''; x.text=text end
    x.h.Enabled=true
end
local function espOrigin()
    local r=root(me)
    if r and r.Parent then return r.Position end
    local cam=workspace.CurrentCamera
    if cam then return cam.CFrame.Position end
    return nil
end
local function itemList(pl)
    local names={}; local ch=pl.Character
    if ch then for _,o in ipairs(ch:GetChildren()) do if o:IsA('Tool') then names[#names+1]=o.Name end end end
    table.sort(names); return table.concat(names,', ')
end
local function repairText(o)
    local n=tonumber(o:GetAttribute('RepairProgress'))
    if not finite(n) then return '' end
    -- Preserve the original script's percent convention, avoid guessing whether
    -- the game represents progress as 0..1 or 0..100.
    return (' %.1f raw'):format(n)
end
local function espTick()
    local origin=espOrigin()
    if not origin then clearOverlays(); return 'Waiting for reference position' end
    local function markerDistance(p) return (origin-p.Position).Magnitude end
    local list={}; local seen={}; local known,unknown=0,0
    local function candidate(o,p,k,t,d,priority)
        if d<=S.espRange then list[#list+1]={o=o,p=p,k=k,t=t,d=d,priority=priority} end
    end
    for _,pl in ipairs(P:GetPlayers()) do
        local k=role(pl); local ch=pl.Character; local p=root(pl)
        if pl~=me and ch and p then if k then known=known+1 else unknown=unknown+1 end end
        if pl~=me and ch and p and k and S[k] then
            local d=markerDistance(p); local lines={}
            if S.names then lines[#lines+1]=pl.DisplayName end
            if S.dist then lines[#lines+1]=('%d studs'):format(math.floor(d)) end
            if S.items and k=='Survivor' then local v=itemList(pl); if v~='' then lines[#lines+1]=v end end
            if S.health then local h=hum(pl); if h then lines[#lines+1]=('HP %.0f / %.0f'):format(h.Health,h.MaxHealth) end end
            candidate(ch,p,k,table.concat(lines,'\n'),d,1)
        end
    end
    for o,k in pairs(Map.objects) do
        if S[k] and o.Parent then
            local p=partOf(o)
            if p then
                local d=markerDistance(p); local text=k
                if k=='Generator' and S.repair then text=text..repairText(o) end
                if S.dist then text=text..(' | %d studs'):format(math.floor(d)) end
                candidate(o,p,k,text,d,2)
            end
        end
    end
    table.sort(list,function(a,b) if a.priority~=b.priority then return a.priority<b.priority end; return a.d<b.d end)
    for i=1,math.min(#list,math.floor(S.espLimit)) do seen[list[i].o]=true end
    -- Free obsolete markers before allocating new highlights.
    for _,o in ipairs(arrayKeys(Overlay.entries)) do if not seen[o] then removeOverlay(o) end end
    for i=1,math.min(#list,math.floor(S.espLimit)) do
        local v=list[i]
        local ok,e=pcall(overlayFor,v.o,v.p,v.k,v.t)
        if not ok then removeOverlay(v.o); seen[v.o]=nil; log('ERROR','ESP marker',e) end
    end
    Overlay.visible=count(Overlay.entries); RoleState.known=known; RoleState.unknown=unknown
    return ('%d overlays | %d known / %d unknown roles'):format(Overlay.visible,known,unknown)
end
addWorker('ESP',function() return S.espInterval end,espTick)

-- Reversible local property tests. Restore only values that are still ours.
local Move={original={},writes=0}
local Hit={original={},visual={},writes=0}
local function restoreProps(records,part)
    local record=records[part]; if not record then return end
    for k,data in pairs(record) do
        pcall(function() if part.Parent and part[k]==data.last then part[k]=data.original end end)
    end
    records[part]=nil
end
local function restoreAll(records)
    for _,p in ipairs(arrayKeys(records)) do restoreProps(records,p) end
end
local function writeProp(records,p,key,v)
    if not p or not p.Parent then return false end
    local r=records[p]
    if not r then r={}; records[p]=r end
    local old=p[key]
    local data=r[key]
    if not data then data={original=old}; r[key]=data
    elseif old~=data.last then data.original=old end
    if old~=v then p[key]=v end
    data.last=v; return old~=v
end
local function movementTick()
    local ch=me.Character; local wanted={}
    if S.noclip and ch and healthy(me) then
        for _,p in ipairs(ch:GetDescendants()) do
            if p:IsA('BasePart') then wanted[p]=true; if writeProp(Move.original,p,'CanCollide',false) then Move.writes=Move.writes+1 end end
        end
    end
    for _,p in ipairs(arrayKeys(Move.original)) do if not wanted[p] then restoreProps(Move.original,p) end end
end
local function removeHitVisual(p) destroy(Hit.visual[p]); Hit.visual[p]=nil end
local function clearHits()
    restoreAll(Hit.original); for _,p in ipairs(arrayKeys(Hit.visual)) do removeHitVisual(p) end
end
local function hitTick()
    local wanted={}
    if S.hitKiller or S.hitAll then
        for _,pl in ipairs(P:GetPlayers()) do
            local p=root(pl)
            if pl~=me and p and healthy(pl) and (S.hitAll or role(pl)=='Killer') then
                wanted[p]=true
                if S.hitVisual then
                    restoreProps(Hit.original,p)
                    local box=Hit.visual[p]
                    if not box or not box.Parent then
                        box=Instance.new('BoxHandleAdornment'); box.Name='SH_VD_Hitbox'; box.Adornee=p; box.AlwaysOnTop=true; box.ZIndex=2; box.Color3=C(245,94,143); box.Parent=p; Hit.visual[p]=box
                    end
                    box.Size=Vector3.new(S.hitSize,S.hitSize,S.hitSize); box.Transparency=S.hitAlpha
                else
                    removeHitVisual(p)
                    if writeProp(Hit.original,p,'CanCollide',false) then Hit.writes=Hit.writes+1 end
                    if writeProp(Hit.original,p,'Size',Vector3.new(S.hitSize,S.hitSize,S.hitSize)) then Hit.writes=Hit.writes+1 end
                    if writeProp(Hit.original,p,'Transparency',S.hitAlpha) then Hit.writes=Hit.writes+1 end
                end
            end
        end
    end
    for _,p in ipairs(arrayKeys(Hit.original)) do if not wanted[p] then restoreProps(Hit.original,p) end end
    for _,p in ipairs(arrayKeys(Hit.visual)) do if not wanted[p] then removeHitVisual(p) end end
end
addWorker('Local movement',.12,function() movementTick(); return S.noclip and ('%d local collision records'):format(count(Move.original)) or 'Off' end)
addWorker('Hitbox',.2,function() hitTick(); return (S.hitKiller or S.hitAll) and ('%d visual / %d local records'):format(count(Hit.visual),count(Hit.original)) or 'Off' end)

-- Skill check and mobile input are separate from the window lifecycle.
-- A successful call means only that the input API did not throw.
local vim; pcall(function() vim=game:GetService('VirtualInputManager') end)
local Skill={check=nil,needle=nil,goal=nil,prev=nil,lastAt=0,lastHit=-math.huge,latched=false,cycle=0,
    pending=nil,nextTry=0,blocked='',lastError='',lastAngle=0,lastSpeed=0,completed=0,unverified=0,attemptedCycle=-1,lastOutcome='No input yet'}
local platform='Unknown'
pcall(function() platform=I:GetPlatform().Name end)
local Input={pending=nil,serial=0,lastRoute='None',lastError='',releaseError='',down=0,up=0,releaseFault=nil}
local function inputPosition(target)
    local pt=target.AbsolutePosition+target.AbsoluteSize/2
    local screen=target:FindFirstAncestorWhichIsA('ScreenGui')
    if S.touchUseInset and screen and not screen.IgnoreGuiInset then pt=pt+GS:GetGuiInset() end
    return pt
end
local function dispatchInput(p,down)
    if not vim then return false,'VirtualInputManager unavailable' end
    local ok,result=pcall(function()
        if p.kind=='touch' then return vim:SendTouchEvent(p.id,down and 0 or 2,p.pos.X,p.pos.Y)
        elseif p.kind=='key' then return vim:SendKeyEvent(down,Enum.KeyCode.Space,false,game) end
        return false
    end)
    if not inputAccepted(ok,result) then return false,ok and 'Input API returned false' or tostring(result) end
    return true
end
local function releaseInput(owner)
    local p=Input.pending; if not ownsInput(p,owner) then return end
    Input.pending=nil
    if vim and p.dispatched then
        local ok,err=dispatchInput(p,false)
        if ok then Input.up=Input.up+1; Input.releaseError=''
        else
            Input.releaseFault=p; Input.releaseError=tostring(err); log('ERROR','Input release',err)
            if p.owner=='skill' and Skill.pending then Skill.pending.releaseFailed=true end
        end
    end
    if p.mask and p.generation==A.uiGeneration and p.revision==A.revision and A.desiredVisible and A.window and A.window.Main==p.mask and p.mask.Parent then
        pcall(function() p.mask.Visible=true end)
    end
end
-- Stop new automatic inputs after an uncertain release; explicit recovery only.
local function recoverInput()
    if Input.pending then return false,'Input currently in progress' end
    local p=Input.releaseFault
    if not p then return true,'No pending release fault' end
    local ok,err=dispatchInput(p,false)
    if ok then Input.releaseFault=nil; Input.releaseError=''; Input.up=Input.up+1; return true,'Release accepted by API' end
    Input.releaseError=tostring(err); return false,Input.releaseError
end
local function resetSkill(reason)
    Skill.check=nil; Skill.needle=nil; Skill.goal=nil; Skill.prev=nil; Skill.latched=false; Skill.pending=nil
    Skill.lastAt=0; Skill.lastSpeed=0; Skill.blocked=reason or ''; Skill.nextTry=0; Skill.attemptedCycle=-1
    A.skillStatus=reason or 'Waiting'; releaseInput('skill')
end
local function childPath(rootNode,path)
    local v=rootNode; for _,n in ipairs(path) do v=v and v:FindFirstChild(n) end; return v
end
local function inputCheck()
    if not vim then return false,'VirtualInputManager unavailable' end
    if Input.releaseFault then return false,'Previous release failed; recover input in Settings' end
    if Input.pending then return false,'Input busy' end
    Input.serial=Input.serial+1
    local p={owner='skill',generation=A.uiGeneration,revision=A.revision,serial=Input.serial}
    if mobileRoute(platform,I.TouchEnabled,S.touchCompatibility) then
        local target=childPath(A.pg,{'Survivor-mob','Controls','action','check'})
        if not target or not target:IsA('GuiObject') or not isVisible(target) or target.AbsoluteSize.X<=0 or target.AbsoluteSize.Y<=0 then return false,'Mobile check button not visible' end
        local pt=inputPosition(target)
        local hold,id=touchParameters(platform,S.touchCompatibility,S.touchHoldMs,S.touchSmallIds,'skill')
        p.kind='touch'; p.id=id; p.pos=pt; p.hold=hold
        local main=A.window and A.window.Main
        if main and main.Parent and main.Visible and A.desiredVisible then
            local mp=main.AbsolutePosition; local ms=main.AbsoluteSize
            if S.touchUseInset and A.window.Gui and not A.window.Gui.IgnoreGuiInset then mp=mp+GS:GetGuiInset() end
            if pt.X>=mp.X and pt.X<=mp.X+ms.X and pt.Y>=mp.Y and pt.Y<=mp.Y+ms.Y then p.mask=main; main.Visible=false end
        end
    else p.kind='key' end
    Input.pending=p
    local ok,e=dispatchInput(p,true)
    if not ok then Input.lastError=tostring(e); releaseInput('skill'); return false,tostring(e) end
    p.dispatched=true; Input.down=Input.down+1; Input.lastError=''; Input.lastRoute='skill '..p.kind
    task.delay(p.hold or .035,function() if Input.pending==p then releaseInput('skill') end end)
    return true,p.kind
end
local function skillTick(t)
    if not S.skill then if Skill.check or ownsInput(Input.pending,'skill') then resetSkill('Off') else A.skillStatus='Off' end; return end
    if role(me)~='Survivor' or not healthy(me) then if Skill.check then resetSkill('Waiting for Survivor') end; A.skillStatus='Waiting for Survivor'; return end
    local ui=A.pg and A.pg:FindFirstChild('SkillCheckPromptGui')
    local check=ui and ui:FindFirstChild('Check')
    if not check or not check:IsA('GuiObject') or not isVisible(check) then
        if Skill.check then
            if Skill.pending then A.skillDisappeared=A.skillDisappeared+1; Skill.lastOutcome='Prompt closed after input; result unknown' end -- disappearance alone is not proof of success
            resetSkill('Waiting for visible prompt')
        end
        A.skillStatus='Waiting for visible prompt'; return
    end
    local needle=check:FindFirstChild('Line'); local goal=check:FindFirstChild('Goal')
    if not needle or not goal or not needle:IsA('GuiObject') or not goal:IsA('GuiObject') then A.skillStatus='Unrecognized prompt'; return end
    if check~=Skill.check or needle~=Skill.needle or goal~=Skill.goal then
        if Skill.pending then Skill.unverified=Skill.unverified+1; Skill.lastOutcome='Prompt replaced before result' end
        Skill.check=check; Skill.needle=needle; Skill.goal=goal; Skill.prev=nil; Skill.lastAt=0; Skill.cycle=Skill.cycle+1; Skill.latched=false; Skill.pending=nil
    end
    local angle=wrap(needle.Rotation-goal.Rotation-S.offset)
    if Skill.prev and t>Skill.lastAt then Skill.lastSpeed=wrap(angle-Skill.prev)/(t-Skill.lastAt) end
    Skill.lastAngle=angle
    local crossed=crossedZone(Skill.prev,angle,S.width)
    -- A dispatched input is limited to one per observed prompt instance/visibility cycle.
    -- Never rearm the same visible prompt merely because the needle moved away.
    -- If the same prompt stays on screen after a sent input, do not send repeated
    -- touches into it blindly. Wait for the next observed cycle.
    if Skill.pending and (Skill.pending.releaseFailed or t-Skill.pending.at>2) then
        Skill.unverified=Skill.unverified+1; Skill.pending=nil; Skill.latched=true; A.skillStatus=Input.releaseFault and 'Release failed; automatic inputs paused' or 'Input sent; result unverified'; Skill.lastOutcome=A.skillStatus
    end
    if not Skill.latched and Skill.attemptedCycle~=Skill.cycle and not Skill.pending and not Input.pending and not Input.releaseFault and crossed and t>=Skill.nextTry and t-Skill.lastHit>=S.skillCooldown then
        A.skillAttempts=A.skillAttempts+1; Skill.lastHit=t
        local ok,e=inputCheck()
        if ok then
            A.skillSent=A.skillSent+1; Skill.lastOutcome='Input dispatched; awaiting visible response'; Skill.latched=true; Skill.attemptedCycle=Skill.cycle; Skill.pending={at=t,cycle=Skill.cycle}; A.skillStatus='Input sent (not a verified hit)'
        else
            A.skillFailures=A.skillFailures+1; Skill.lastError=tostring(e); Skill.lastOutcome='Input rejected: '..tostring(e); Skill.nextTry=t+S.skillRetry; A.skillStatus='Retry: '..tostring(e)
            if e~='Mobile check button not visible' and e~='Input busy' then notice('Skill check',e) end
        end
    elseif Input.releaseFault then A.skillStatus='Release failed; automatic inputs paused'
    elseif not Skill.pending and not Skill.latched and t>=Skill.nextTry then A.skillStatus='Tracking visible needle' end
    Skill.prev=angle; Skill.lastAt=t
end
addWorker('Skill check',0,function(t) skillTick(t); return A.skillStatus end)

-- Parrying Dagger: optional, conservative local input prototype for authorized tests.
-- Animation names and IDs are not assumed to be stable across game updates.
do
    local M={status='Off',seen=setmetatable({}, {__mode='k'}),recent={},ids={},last=-math.huge,
        nextTry=0,attempts=0,sent=0,failed=0,armedUntil=0,path=nil,button=nil,lastAttack='None'}
    A.parry=M
    local function token(s) return tostring(s or ''):match('%d+') end
    local function buttonPath(o)
        local names={}
        while o and o~=A.pg do table.insert(names,1,o.Name); o=o.Parent end
        return o==A.pg and names or nil
    end
    local function buttonValid(o)
        if not o or not o:IsA('GuiButton') or not o.Parent or not isVisible(o) or selfUI(o) then return false end
        if not o.Active or o.AbsoluteSize.X<12 or o.AbsoluteSize.Y<12 then return false end
        local ok,enabled=pcall(function() return o.Interactable end)
        return not ok or enabled~=false
    end
    local function parryName(s)
        local n=norm(s)
        return n=='parry' or n=='parryingdagger' or n=='parrydagger' or n=='daggerparry' or n=='parrybutton'
    end
    local function resolveButton()
        if M.path then
            local o=childPath(A.pg,M.path)
            if buttonValid(o) then return o end
        end
        if buttonValid(M.button) then return M.button end
        local mobile=A.pg:FindFirstChild('Survivor-mob')
        if not mobile then return nil end
        local found={}
        for _,o in ipairs(mobile:GetDescendants()) do
            if buttonValid(o) and (parryName(o.Name) or (o:IsA('TextButton') and parryName(o.Text))) then found[#found+1]=o end
        end
        if #found==1 then M.button=found[1]; return found[1] end
    end
    function M:arm()
        self.armedUntil=now()+15; self.status='Minimize menu and tap the dagger button within 15s (manual use)'
        notice('Parry calibration',self.status,true)
    end
    A.scope:connect(I.InputBegan,function(input)
        if not A.alive or now()>M.armedUntil or input.UserInputType~=Enum.UserInputType.Touch then return end
        if not A.pg then return end
        local p=input.Position
        local ok,objects=pcall(function() return A.pg:GetGuiObjectsAtPosition(p.X,p.Y) end)
        if not ok then return end
        -- Only capture a real touch on an existing survivor HUD button.
        local mobile=A.pg:FindFirstChild('Survivor-mob')
        if not mobile then return end
        for _,o in ipairs(objects) do
            if selfUI(o) then return end
            local b=o
            while b and b~=mobile and not b:IsA('GuiButton') do b=b.Parent end
            if b and b~=mobile and b:IsDescendantOf(mobile) and buttonValid(b) then
                local n=norm(b.Name)
                if n:find('jump',1,true) or n:find('run',1,true) or n:find('check',1,true) or n:find('joystick',1,true) then return end
                M.path=buttonPath(b); M.button=b; M.armedUntil=0
                M.status='Captured: '..table.concat(M.path or {},'/')
                notice('Parry calibration',M.status,true); return
            end
        end
    end)
    function M:setIds(s)
        local fresh={}; local n=0
        for id in tostring(s):gmatch('%d+') do if #id>=5 and not fresh[id] and n<40 then fresh[id]=true; n=n+1 end end
        self.ids=fresh; self.status=('Manual attack IDs: %d'):format(n)
    end
    local function attackTrack(track)
        local a=track.Animation
        local id=a and token(a.AnimationId)
        local name=norm(track.Name)..' '..norm(a and a.Name or '')
        if id and M.ids[id] then return true,id end
        for _,bad in ipairs({'idle','walk','run','equip','reload','stun','miss','recover'}) do if name:find(bad,1,true) then return false,id end end
        for _,good in ipairs({'basicattack','lightattack','meleeattack','attackwindup','slash','swing','lunge','m1attack'}) do if name:find(good,1,true) then return true,id end end
        return false,id
    end
    local function send(t)
        if not vim then return false,'Virtual input unavailable' end
        if Input.releaseFault then return false,'Previous release failed; recover input in Settings' end
        if Input.pending or I:GetFocusedTextBox() then return false,'Input busy' end
        if not mobileRoute(platform,I.TouchEnabled,S.touchCompatibility) then return false,'Touch calibration required; desktop parry binding unverified' end
        local b=resolveButton()
        if not b then return false,'Dagger button not identified; calibrate' end
        local pt=inputPosition(b)
        local main=A.window and A.window.Main
        if main and main.Parent and main.Visible then
            local mp=main.AbsolutePosition; local ms=main.AbsoluteSize
            if S.touchUseInset and A.window.Gui and not A.window.Gui.IgnoreGuiInset then mp=mp+GS:GetGuiInset() end
            if pt.X>=mp.X and pt.X<=mp.X+ms.X and pt.Y>=mp.Y and pt.Y<=mp.Y+ms.Y then return false,'Minimize menu: dagger button covered' end
        end
        Input.serial=Input.serial+1
        local hold,id=touchParameters(platform,S.touchCompatibility,S.touchHoldMs,S.touchSmallIds,'parry')
        local p={owner='parry',kind='touch',id=id,pos=pt,generation=A.uiGeneration,revision=A.revision,serial=Input.serial,hold=hold}
        Input.pending=p
        local ok,e=dispatchInput(p,true)
        if not ok then Input.lastError=tostring(e); releaseInput('parry'); return false,tostring(e) end
        p.dispatched=true; Input.down=Input.down+1; Input.lastError=''; Input.lastRoute='parry touch'
        task.delay(p.hold,function() if Input.pending==p then releaseInput('parry') end end)
        return true,'Dagger input sent; game acceptance unverified'
    end
    function M:reset()
        releaseInput('parry')
        self.seen=setmetatable({}, {__mode='k'}); self.armedUntil=0; self.button=nil; self.status='Waiting'; self.nextTry=0
    end
    function M:tick(t)
        if self.armedUntil>t then return self.status end
        if self.armedUntil>0 then self.armedUntil=0; self.status='Calibration expired' end
        if not S.parry then self.seen=setmetatable({}, {__mode='k'}); self.status='Off'; return self.status end
        local r=root(me)
        if role(me)~='Survivor' or not healthy(me) or not r or A.phase=='lobby' then self.status='Waiting for active Survivor'; return self.status end
        local candidate=nil
        for _,pl in ipairs(P:GetPlayers()) do
            if pl~=me and role(pl)=='Killer' and healthy(pl) then
                local k=root(pl); local h=hum(pl)
                if k and h and (k.Position-r.Position).Magnitude<=S.parryRange+6 then
                    local animator=h:FindFirstChildOfClass('Animator')
                    if animator then
                        for _,track in ipairs(animator:GetPlayingAnimationTracks()) do
                            if not self.seen[track] then
                                self.seen[track]=t
                                local yes,id=attackTrack(track)
                                local a=track.Animation
                                table.insert(self.recent,1,('%s | %s | %s'):format(track.Name,a and a.Name or '',id or '?'))
                                if #self.recent>12 then table.remove(self.recent) end
                                local delta=r.Position-k.Position
                                local distance=delta.Magnitude
                                if yes and track.TimePosition<=.35 and distance<=S.parryRange and distance>.05 and k.CFrame.LookVector:Dot(delta.Unit)>.15 and (not candidate or distance<candidate.distance) then
                                    candidate={distance=distance,id=id or track.Name}
                                end
                            end
                        end
                    end
                end
            end
        end
        -- AnimationTrack objects may be reused after an animation stops.
        for track in pairs(self.seen) do if not track.IsPlaying then self.seen[track]=nil end end
        if t-self.last<S.parryCooldown then self.status=('Recovery: %.1fs'):format(S.parryCooldown-(t-self.last)); return self.status end
        if not resolveButton() then self.status='Dagger button not identified; calibrate'; return self.status end
        if not candidate or t<self.nextTry then self.status='Waiting for recognized nearby attack'; return self.status end
        self.attempts=self.attempts+1; self.lastAttack=candidate.id
        local ok,msg=send(t); self.status=msg
        if ok then self.last=t; self.sent=self.sent+1; log('INFO','Parry',msg)
        else self.failed=self.failed+1; self.nextTry=t+.5; log('INFO','Parry',msg) end
        return self.status
    end
    function M:report()
        return ('%s\nAttempts %d | Sent %d | Failed %d\nLast attack: %s\nButton: %s'):format(self.status,self.attempts,self.sent,self.failed,tostring(self.lastAttack),self.path and table.concat(self.path,'/') or 'Not calibrated')
    end
    function M:animations() return #self.recent>0 and table.concat(self.recent,'\n') or 'No nearby killer animations observed yet' end
    addWorker('Parry',.035,function(t) return M:tick(t) end)
end


-- Gate prompts: existing game prompts only, nearby and enabled. No remote discovery.
local Lever={last=nil,lastAt=0,status='Off',failures=0}
local function leverTick(t)
    if not S.lever then Lever.status='Off'; return end
    if role(me)~='Survivor' or not healthy(me) then Lever.status='Waiting for Survivor'; return end
    if type(fireproximityprompt)~='function' then Lever.status='Prompt API unavailable on this client; use the game button manually'; return end
    local nearest,nearestDist
    for o,k in pairs(Map.objects) do
        if k=='Gate' and o.Parent then
            for _,p in ipairs(o:GetDescendants()) do
                if p:IsA('ProximityPrompt') and p.Enabled then
                    local a=p.Parent; if a and a:IsA('Attachment') then a=a.Parent end
                    if a and a:IsA('BasePart') then
                        local d=dist(a)
                        if d<=math.min(p.MaxActivationDistance,S.leverRange) and (not nearestDist or d<nearestDist) then nearest=p; nearestDist=d end
                    end
                end
            end
        end
    end
    if not nearest then Lever.status='No nearby enabled prompt'; return end
    if Lever.last==nearest and t-Lever.lastAt<math.max(S.leverInterval,nearest.HoldDuration+.25) then return end
    Lever.last=nearest; Lever.lastAt=t; A.leverAttempts=A.leverAttempts+1
    local ok,e=pcall(fireproximityprompt,nearest)
    if ok then Lever.status='Prompt request sent; server result unknown' else Lever.failures=Lever.failures+1; Lever.status=tostring(e) end
end
addWorker('Gate prompts',function() return S.leverInterval end,function(t) leverTick(t); return Lever.status end)
local idleConn=nil
local function configureIdle()
    disconnect(idleConn); idleConn=nil
    if not S.idle then return end
    local ok,vu=pcall(function() return game:GetService('VirtualUser') end)
    if not ok then notice('Anti AFK','VirtualUser unavailable'); return end
    idleConn=me.Idled:Connect(function()
        if A.alive and S.idle then guarded('Idle input',function() vu:CaptureController(); vu:ClickButton2(Vector2.new(0,0)) end) end
    end)
end

-- HUD cache, privacy restoration and phase recognition independent of menu.
local HUD={labels={},scope=nil,privacy=setmetatable({},{__mode='k'}),timer=nil,priorKiller='',announced='',roleReset=false}
local function trackLabel(o) if o:IsA('TextLabel') or o:IsA('TextButton') then HUD.labels[o]=true end end
local function restorePrivacy(o)
    local record=HUD.privacy[o]; if not record then return end
    pcall(function() if o.Parent and o.Text==record.masked then o.Text=record.original end end)
    HUD.privacy[o]=nil
end
local function restorePrivacyAll() for _,o in ipairs(arrayKeys(HUD.privacy)) do restorePrivacy(o) end end
local function bindHud(pg)
    restorePrivacyAll(); if HUD.scope then HUD.scope:close() end
    HUD.scope=Scope.new(); HUD.labels={}; A.pg=pg
    for _,o in ipairs(pg:GetDescendants()) do trackLabel(o) end
    HUD.scope:connect(pg.DescendantAdded,trackLabel)
    HUD.scope:connect(pg.DescendantRemoving,function(o) HUD.labels[o]=nil; restorePrivacy(o) end)
end
local function maskName(v)
    v=tostring(v or '')
    local n=#v; local last=math.max(1,#v-1)
    if type(utf8)=='table' then
        if type(utf8.len)=='function' then local ok,x=pcall(utf8.len,v); if ok and x then n=x end end
        if n>2 and type(utf8.offset)=='function' then local ok,x=pcall(utf8.offset,v,-2); if ok and x then last=x end end
    end
    if n<=2 then return v end
    return string.rep('*',n-2)..v:sub(last)
end
local function redact(text)
    local names={me.Name,me.DisplayName}; table.sort(names,function(a,b) return #a>#b end)
    for _,n in ipairs(names) do
        local masked=maskName(n)
        if n~='' and n~=masked then
            if n:match('^[%w_]+$') then text=text:gsub('%f[%w_]'..n:gsub('(%W)','%%%1')..'%f[^%w_]',function() return masked end)
            elseif text==n then text=masked elseif text=='@'..n then text='@'..masked end
        end
    end
    return text
end
local function privacyTick()
    if not S.privacy then restorePrivacyAll(); return end
    local cam=workspace.CurrentCamera; if not cam then return end
    local vs=cam.ViewportSize
    for o in pairs(HUD.labels) do
        if o.Parent and not selfUI(o) then
            local p=o.AbsolutePosition+o.AbsoluteSize/2; local rec=HUD.privacy[o]
            if p.X>=vs.X*.72 and p.Y<=vs.Y*.20 and p.Y>=0 and isVisible(o) then
                local original=o.Text
                if not rec or original~=rec.masked then
                    local masked=redact(original)
                    if masked~=original then HUD.privacy[o]={original=original,masked=masked}; o.Text=masked else HUD.privacy[o]=nil end
                end
            elseif rec then restorePrivacy(o) end
        end
    end
end
local function phaseTick(t)
    local cam=workspace.CurrentCamera; if not cam then return end
    local vs=cam.ViewportSize; local lobby,active=false,false; local timer,best=nil,math.huge
    for o in pairs(HUD.labels) do
        if o.Parent and not selfUI(o) and isVisible(o) then
            local text=o.Text; local phase=phaseText(text); local p=o.AbsolutePosition+o.AbsoluteSize/2
            if phase=='lobby' then lobby=true elseif phase=='active' then active=true end
            local seconds=parseTimer(text)
            if seconds and p.Y<vs.Y*.16 and math.abs(p.X-vs.X*.5)<vs.X*.19 then
                local score=math.abs(p.X-vs.X*.5)+p.Y
                if score<best then timer=seconds; best=score end
            end
        end
    end
    HUD.timer=timer
    local phase,evidence=decidePhase(lobby,active,timer,A.phase,t,A.phaseEvidence)
    if phase~=A.phase then log('INFO','Round',A.phase..' -> '..phase); A.phase=phase; invalidateRoles() end
    A.phaseEvidence=evidence
end
local function killerTick()
    local players={}
    for _,pl in ipairs(P:GetPlayers()) do if role(pl)=='Killer' then players[#players+1]=pl end end
    table.sort(players,function(a,b) return a.UserId<b.UserId end)
    local names={}; for _,pl in ipairs(players) do names[#names+1]='@'..pl.Name end
    local key=table.concat(names,', ')
    local banner=A.banner
    if A.phase=='active' then
        if key~='' then HUD.priorKiller=key end
        HUD.announced=''; HUD.roleReset=false; if banner then banner.Visible=false end; return
    end
    if key=='' then HUD.roleReset=true; HUD.announced=''; if banner then banner.Visible=false end; return end
    if not S.killerNotify or A.phase~='lobby' or (key==HUD.priorKiller and not HUD.roleReset and HUD.announced=='') then if banner then banner.Visible=false end; return end
    if banner and A.bannerName and A.bannerSub then
        A.bannerName.Text=key
        A.bannerSub.Text=HUD.timer and ('Round starts / %02d:%02d'):format(math.floor(HUD.timer/60),HUD.timer%60) or 'Waiting for the next round'
        if A.bannerFace and players[1] then A.bannerFace.Image='rbxthumb://type=AvatarHeadShot&id='..players[1].UserId..'&w=150&h=150' end
        banner.Visible=true
    end
    HUD.announced=key
end
addWorker('Name privacy',.3,privacyTick)
addWorker('Round state',.35,phaseTick)
addWorker('Killer banner',.5,killerTick)

-- Central preference callback. Temporary failures do not clear toggles.
local function setPreference(k,v)
    if A.runtimeUnavailable and v==true then
        for _,active in ipairs(ACTIVE_FEATURES) do if k==active then
            local control=A.controls[k]; if control and control.Set then pcall(function() control:Set(false) end) end
            return
        end end
    end
    local valid=validSetting(k,v); if valid==nil then return end
    if S[k]==valid then return end
    S[k]=valid; persist(); log('INFO','Preference',k..' = '..tostring(valid))
    if colors[k] or k=='names' or k=='dist' or k=='items' or k=='health' or k=='repair' or k=='espRange' or k=='espLimit' or k=='fill' or k=='outline' or k=='text' then
        local worker=A.workers['ESP']; if worker then worker.due=0; worker.streak=0 end
    end
    if k=='skill' then resetSkill(valid and 'Waiting for prompt' or 'Off') end
    if k=='parry' and not valid then A.parry:reset() end
    if k=='idle' then configureIdle() end
    if k=='noclip' and not valid then restoreAll(Move.original) end
    if k=='hitKiller' or k=='hitAll' or k=='hitVisual' then clearHits() end
    if k=='privacy' and not valid then restorePrivacyAll() end
    if k=='uiScale' and A.lib then guarded('UI scale',function() A.lib:SetUIScale(valid) end) end
    if k=='killerNotify' and not valid and A.banner then A.banner.Visible=false end
end
local function windowAvailable()
    local w=A.window
    return w and w.Gui and w.Gui.Parent==A.pg and w.Main and w.Main.Parent==w.Gui
end
local function menuLossReason(t)
    if not A.uiReady then return nil end
    local w=A.window
    local attached=windowAvailable() and me:FindFirstChildOfClass('PlayerGui')==A.pg
    if not attached then return 'Menu or PlayerGui removed' end
    local masked=Input.pending and Input.pending.mask==w.Main
    local reason=lostMenu(true,true,w.Gui.Enabled,w.Main.Visible,not not w.Floating,not not masked)
    if reason=='Menu hidden without restore control' then
        A.hiddenSince=A.hiddenSince or t
        if t-A.hiddenSince<0.5 then return nil end
    else A.hiddenSince=nil end
    return reason
end
local function showWindow()
    A.revision=A.revision+1; A.desiredVisible=true
    if not windowAvailable() then A.nextBuild=0; return end
    local w=A.window
    if w.Floating and type(w.RestoreFromPill)=='function' then pcall(function() w:RestoreFromPill() end) end
    if type(w.SetVisible)=='function' then pcall(function() w:SetVisible(true) end) end
    w.Gui.Enabled=true; w.Main.Visible=true
end
local function stopFeatures()
    for _,k in ipairs(ACTIVE_FEATURES) do setPreference(k,false) end
    clearOverlays(); clearHits(); restoreAll(Move.original); releaseInput()
    for k,obj in pairs(A.controls) do if obj.Set then pcall(function() obj:Set(S[k]) end) end end
end
local OPTIONAL_UI_PROPERTIES={AutomaticSize=true,AutomaticCanvasSize=true,ScrollBarImageColor3=true,ApplyStrokeMode=true,TextTruncate=true}
local function make(class,props,parent)
    local o=Instance.new(class)
    local ok,err=pcall(function()
        for k,v in pairs(props or {}) do
            if OPTIONAL_UI_PROPERTIES[k] then pcall(function() o[k]=v end) else o[k]=v end
        end
        o.Parent=parent
    end)
    if not ok then destroy(o); error(class..': '..tostring(err),0) end
    return o
end
local function rounded(parent,r) return make('UICorner',{CornerRadius=UDim.new(0,r)},parent) end
-- Notification layer only: no external SH, RE or STOP controls.
local function dockAvailable()
    return A.dock and A.dock.Parent==A.pg and A.banner and A.banner.Parent==A.dock
end
local function buildDock()
    if A.dockScope then A.dockScope:close() end
    A.dockScope=Scope.new(); local scope=A.dockScope
    destroy(A.pg:FindFirstChild('SH_VD_Dock'))
    destroy(A.pg:FindFirstChild('SH_VD_Notifications'))
    local gui=scope:instance(make('ScreenGui',{Name='SH_VD_Notifications',ResetOnSpawn=false,IgnoreGuiInset=false,DisplayOrder=120,ZIndexBehavior=Enum.ZIndexBehavior.Sibling},A.pg)); A.dock=gui
    local banner=make('Frame',{Name='KillerBanner',AnchorPoint=Vector2.new(.5,0),Position=UDim2.new(.5,0,0,52),Size=UDim2.new(.82,0,0,94),BackgroundColor3=C(38,23,42),Visible=false},gui); rounded(banner,14); A.banner=banner
    make('UISizeConstraint',{MaxSize=Vector2.new(440,94)},banner); make('UIStroke',{Color=C(190,67,109),Thickness=1.4},banner)
    local face=make('ImageLabel',{BackgroundColor3=C(69,37,62),Size=UDim2.fromOffset(58,58),Position=UDim2.fromOffset(14,18),Image=''},banner); rounded(face,10); A.bannerFace=face
    local function line(text,y,h,size,color,bold)
        return make('TextLabel',{BackgroundTransparency=1,Size=UDim2.new(1,-90,0,h),Position=UDim2.fromOffset(82,y),Text=text,Font=bold and Enum.Font.GothamBold or Enum.Font.Gotham,TextSize=size,TextColor3=color,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd},banner)
    end
    line('SCRIPT HUB / NEXT ROUND',8,15,10,C(190,159,193),true)
    line('KILLER SELECTED',25,20,16,C(255,112,150),true)
    A.bannerName=line('',46,20,15,C(255,242,250),true)
    A.bannerSub=line('',68,16,11,C(195,172,198),false)
end

-- Eclipse UI 1.0: self-contained component library using Roblox GUI instances.
local function loadLibrary()
    if A.lib then return A.lib end
    boot.stage='Initialize Eclipse UI'
    local lib={}
    local T; pcall(function() T=game:GetService('TweenService') end)
    local palette={bg=C(13,17,29),panel=C(23,30,47),control=C(33,43,62),ink=C(242,247,255),muted=C(171,187,211),border=C(61,75,103),green=C(75,232,179)}
    local function frame(parent,props) props.BorderSizePixel=0; return make('Frame',props,parent) end
    local function label(parent,text,height,bold)
        return make('TextLabel',{BackgroundTransparency=1,Size=UDim2.new(1,0,0,height),Text=tostring(text),TextColor3=palette.ink,Font=bold and Enum.Font.GothamBold or Enum.Font.Gotham,TextSize=13,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left},parent)
    end
    local function stroke(o,color)
        local edge=make('UIStroke',{Color=color or palette.border,Thickness=1,Transparency=.35},o); pcall(function() edge.ApplyStrokeMode=Enum.ApplyStrokeMode.Border end); return edge
    end
    local function button(parent,text,size)
        local b=make('TextButton',{Size=size or UDim2.new(1,0,0,44),BorderSizePixel=0,BackgroundColor3=palette.control,TextColor3=palette.ink,Text=tostring(text),TextSize=13,Font=Enum.Font.GothamMedium,TextWrapped=true,AutoButtonColor=true},parent); rounded(b,9); return b
    end
    local function list(parent,pad)
        return make('UIListLayout',{SortOrder=Enum.SortOrder.LayoutOrder,Padding=UDim.new(0,pad or 6)},parent)
    end
    local function pad(parent,x,y)
        make('UIPadding',{PaddingTop=UDim.new(0,y),PaddingBottom=UDim.new(0,y),PaddingLeft=UDim.new(0,x),PaddingRight=UDim.new(0,x)},parent)
    end
    local function animate(o,props)
        local ok=pcall(function() T:Create(o,TweenInfo.new(.18,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),props):Play() end)
        if not ok then for k,v in pairs(props) do o[k]=v end end
    end
    function lib:Notify(o)
        pcall(function() game:GetService('StarterGui'):SetCore('SendNotification',{Title=o.Title,Text=o.Message,Duration=o.Duration or 4}) end)
    end
    function lib:SetUIScale(value)
        self.requested=clamp(value,.6,1.4)
        if self.resize then self.resize() end
    end
    function lib:CreateWindow(opts)
        local w={Floating=false}
        local gui=make('ScreenGui',{Name='SH_VD_Native',ResetOnSpawn=false,IgnoreGuiInset=false,DisplayOrder=180,ZIndexBehavior=Enum.ZIndexBehavior.Sibling},nil)
        w.Gui=gui
        local scope=Scope.new()
        local ok,err=pcall(function()
            local main=frame(gui,{Name='Main',AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromScale(.5,.5),Size=UDim2.fromOffset(740,520),BackgroundColor3=palette.bg,ClipsDescendants=true}); w.Main=main; rounded(main,19); stroke(main,C(112,135,180))
            self.scale=make('UIScale',{Scale=1},main)
            local title,sub,badge
            local function resize()
                if not gui.Parent then return end
                local size=gui.AbsoluteSize
                if size.X<=0 or size.Y<=0 then return end
                local fit=math.min(1.4,size.X*.96/330,size.Y*.94/290)
                local scale=math.max(.1,math.min(fit,self.requested or 1))
                local width=math.min(740,math.floor(size.X*.96/scale))
                local height=math.min(520,math.floor(size.Y*.94/scale))
                main.Size=UDim2.fromOffset(width,height); self.scale.Scale=scale
                if title then
                    local narrow=width<490
                    badge.Visible=not narrow
                    title.Text=narrow and 'SCRIPT HUB' or 'SCRIPT HUB  /  ECLIPSE'
                    title.Size=UDim2.new(1,narrow and -125 or -230,0,27)
                    sub.Size=UDim2.new(1,narrow and -125 or -230,0,20)
                    title.TextSize=narrow and 17 or 21
                    sub.TextSize=narrow and 10 or 12
                end
            end
            self.resize=resize
            pcall(function() scope:connect(gui:GetPropertyChangedSignal('AbsoluteSize'),function() pcall(resize) end) end)
            local header=frame(main,{Size=UDim2.new(1,0,0,76),BackgroundColor3=palette.panel})
            pcall(function() make('UIGradient',{Color=ColorSequence.new(C(39,47,78),C(22,30,48)),Rotation=15},header) end)
            local mark=frame(header,{Position=UDim2.fromOffset(15,16),Size=UDim2.fromOffset(44,44),BackgroundColor3=accent}); rounded(mark,12)
            local logo=label(mark,'SH',44,true); logo.TextXAlignment=Enum.TextXAlignment.Center; logo.TextSize=19; logo.TextColor3=C(15,19,31)
            title=label(header,'SCRIPT HUB  /  ECLIPSE',27,true); title.Position=UDim2.fromOffset(70,12); title.Size=UDim2.new(1,-230,0,27); title.TextSize=21
            sub=label(header,'VIOLENCE DISTRICT  •  V'..VERSION,20,false); sub.Position=UDim2.fromOffset(71,39); sub.Size=UDim2.new(1,-230,0,20); sub.TextColor3=palette.muted; sub.TextSize=12
            badge=label(header,'LOCAL UI',22,true); badge.Position=UDim2.new(1,-148,0,27); badge.Size=UDim2.fromOffset(82,22); badge.TextColor3=palette.green; badge.TextSize=11; badge.TextXAlignment=Enum.TextXAlignment.Center
            local close=button(header,'×',UDim2.fromOffset(40,40)); close.Position=UDim2.new(1,-51,0,18); close.TextSize=25; scope:connect(close.Activated,function() if A.uiReady then unload('Closed by user') else gui:Destroy() end end)
            local accentLine=frame(main,{Position=UDim2.fromOffset(0,76),Size=UDim2.new(1,0,0,2),BackgroundColor3=accent})
            local tabs=make('ScrollingFrame',{Position=UDim2.fromOffset(12,88),Size=UDim2.new(1,-24,0,49),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageColor3=accent,ScrollingDirection=Enum.ScrollingDirection.X,AutomaticCanvasSize=Enum.AutomaticSize.X,CanvasSize=UDim2.fromOffset(0,0)},main)
            local tl=list(tabs,7); tl.FillDirection=Enum.FillDirection.Horizontal
            local pages=frame(main,{BackgroundTransparency=1,Position=UDim2.fromOffset(14,150),Size=UDim2.new(1,-28,1,-180)})
            local footer=label(main,'ECLIPSE UI  /  LOCAL COMPONENTS',18,false); footer.Position=UDim2.new(0,15,1,-24); footer.Size=UDim2.new(1,-30,0,18); footer.TextColor3=palette.muted; footer.TextSize=10
            local entries={}; local selected; local accents={}
            local function paintAccent(o,property) accents[#accents+1]={o,property} end
            paintAccent(mark,'BackgroundColor3'); paintAccent(accentLine,'BackgroundColor3'); paintAccent(tabs,'ScrollBarImageColor3')
            local function select(tab,animated)
                selected=tab
                for _,entry in ipairs(entries) do
                    entry.page.Visible=entry==tab
                    entry.button.BackgroundColor3=entry==tab and accent or palette.control
                    entry.button.TextColor3=entry==tab and C(13,17,29) or palette.ink
                end
                if animated then tab.page.Position=UDim2.fromOffset(7,0); animate(tab.page,{Position=UDim2.fromOffset(0,0)}) end
            end
            function w:SetAccent(v)
                accent=v; for _,p in ipairs(accents) do if p[1].Parent then p[1][p[2]]=v end end
                if selected then select(selected,false) end
            end
            function w:Center() main.Position=UDim2.fromScale(.5,.5) end
            function w:SetVisible(v) gui.Enabled=v; main.Visible=v end
            function w:Destroy() scope:close(); lib.resize=nil; lib.scale=nil; gui:Destroy() end
            function w:CreateTab(t)
                local page=make('ScrollingFrame',{Name=t.Name,Size=UDim2.fromScale(1,1),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=accent,ScrollingDirection=Enum.ScrollingDirection.Y,CanvasSize=UDim2.fromOffset(0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y,Visible=false},pages)
                paintAccent(page,'ScrollBarImageColor3'); list(page,10); make('UIPadding',{PaddingRight=UDim.new(0,9),PaddingBottom=UDim.new(0,10)},page)
                local b=button(tabs,t.Name,UDim2.fromOffset(88,42)); local entry={page=page,button=b}; entries[#entries+1]=entry; b.LayoutOrder=#entries
                scope:connect(b.Activated,function() select(entry,true) end); if not selected then select(entry,false) end
                local tab={}
                function tab:CreateSection(s)
                    local panel=frame(page,{BackgroundColor3=palette.panel,Size=UDim2.new(1,0,0,0),AutomaticSize=Enum.AutomaticSize.Y}); rounded(panel,12); stroke(panel); list(panel,8); pad(panel,12,12); panel.LayoutOrder=#page:GetChildren()
                    local h=label(panel,s.Name,26,true); h.TextColor3=accent; h.TextSize=16; paintAccent(h,'TextColor3'); h.LayoutOrder=0
                    local order=0
                    local function ordered(o) order=order+1; o.LayoutOrder=order; return o end
                    local sec={}
                    function sec:CreateTextDisplay(o)
                        local card=ordered(frame(panel,{BackgroundColor3=palette.bg,Size=UDim2.new(1,0,0,0),AutomaticSize=Enum.AutomaticSize.Y})); rounded(card,9); list(card,4); pad(card,10,8)
                        local a=label(card,o.Title,20,true); a.LayoutOrder=1
                        local body=label(card,o.Content,0,false); body.AutomaticSize=Enum.AutomaticSize.Y; body.TextColor3=palette.muted; body.LayoutOrder=2
                        return {Set=function(_,v) body.Text=tostring(v) end}
                    end
                    function sec:CreateButton(o)
                        local b=ordered(button(panel,o.Name..'  ›')); stroke(b); scope:connect(b.Activated,function() o.Callback() end); return b
                    end
                    function sec:CreateToggle(o)
                        local value=not not o.CurrentValue; local b=ordered(button(panel,'')); b.AutoButtonColor=false
                        local text=label(b,o.Name,44,true); text.Position=UDim2.fromOffset(12,0); text.Size=UDim2.new(1,-105,0,44)
                        local state=label(b,'',44,true); state.Position=UDim2.new(1,-86,0,0); state.Size=UDim2.fromOffset(30,44); state.TextSize=10
                        local track=frame(b,{Position=UDim2.new(1,-48,.5,-11),Size=UDim2.fromOffset(38,22),BackgroundColor3=palette.border}); rounded(track,11)
                        local knob=frame(track,{Position=UDim2.fromOffset(3,3),Size=UDim2.fromOffset(16,16),BackgroundColor3=palette.ink}); rounded(knob,8)
                        local function set(v,smooth)
                            value=not not v; state.Text=value and 'ON' or 'OFF'; state.TextColor3=value and palette.green or palette.muted
                            local p={Position=UDim2.fromOffset(value and 19 or 3,3)}; local c={BackgroundColor3=value and C(35,155,115) or palette.border}
                            if smooth then animate(knob,p); animate(track,c) else knob.Position=p.Position; track.BackgroundColor3=c.BackgroundColor3 end
                        end
                        set(value,false); scope:connect(b.Activated,function() set(not value,true); o.Callback(value) end); return {Set=function(_,v) set(v,false) end}
                    end
                    function sec:CreateSlider(o)
                        local low,high=o.Range[1],o.Range[2]; local step=o.Increment or 1; local value=clamp(o.CurrentValue,low,high)
                        local row=ordered(frame(panel,{Size=UDim2.new(1,0,0,84),BackgroundColor3=palette.control})); rounded(row,9)
                        local text=label(row,o.Name,24,true); text.Position=UDim2.fromOffset(10,4); text.Size=UDim2.new(1,-100,0,24)
                        local box=make('TextBox',{Position=UDim2.new(1,-76,0,5),Size=UDim2.fromOffset(66,24),BackgroundColor3=palette.bg,BorderSizePixel=0,TextColor3=palette.ink,TextSize=13,Font=Enum.Font.Gotham,ClearTextOnFocus=false},row); rounded(box,6)
                        local minus=button(row,'−',UDim2.fromOffset(44,42)); minus.Position=UDim2.fromOffset(7,35); minus.TextSize=21; minus.BackgroundColor3=palette.bg
                        local plus=button(row,'+',UDim2.fromOffset(44,42)); plus.Position=UDim2.new(1,-51,0,35); plus.TextSize=21; plus.BackgroundColor3=palette.bg
                        local rail=button(row,'',UDim2.new(1,-118,0,42)); rail.Position=UDim2.fromOffset(59,35); rail.BackgroundTransparency=1; rail.AutoButtonColor=false
                        local line=frame(rail,{Position=UDim2.new(0,0,.5,-3),Size=UDim2.new(1,0,0,6),BackgroundColor3=palette.bg}); rounded(line,3)
                        local fill=frame(line,{Size=UDim2.fromScale(0,1),BackgroundColor3=accent}); rounded(fill,3); paintAccent(fill,'BackgroundColor3')
                        local dot=frame(line,{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromScale(0,.5),Size=UDim2.fromOffset(16,16),BackgroundColor3=palette.ink}); rounded(dot,8)
                        local function set(v)
                            local n=tonumber(v); if not finite(n) then n=value end
                            value=clamp(n,low,high); box.Text=('%g'):format(value); local p=(value-low)/(high-low); fill.Size=UDim2.fromScale(p,1); dot.Position=UDim2.fromScale(p,.5)
                        end
                        local function change(v) set(v); o.Callback(value) end
                        set(value); scope:connect(minus.Activated,function() change(value-step) end); scope:connect(plus.Activated,function() change(value+step) end); scope:connect(box.FocusLost,function() change(box.Text) end)
                        scope:connect(rail.InputBegan,function(input)
                            if input.UserInputType~=Enum.UserInputType.Touch and input.UserInputType~=Enum.UserInputType.MouseButton1 then return end
                            if rail.AbsoluteSize.X<=0 then return end
                            local p=clamp((input.Position.X-rail.AbsolutePosition.X)/rail.AbsoluteSize.X,0,1)
                            change(low+math.floor((p*(high-low))/step+.5)*step)
                        end)
                        return {Set=function(_,v) set(v) end}
                    end
                    function sec:CreateInput(o)
                        ordered(label(panel,o.Name,24,true))
                        local b=ordered(make('TextBox',{Size=UDim2.new(1,0,0,44),BorderSizePixel=0,BackgroundColor3=palette.control,TextColor3=palette.ink,PlaceholderText=o.Placeholder or '',Text=o.CurrentValue or '',TextSize=13,Font=Enum.Font.Gotham,ClearTextOnFocus=false},panel)); rounded(b,8); stroke(b)
                        scope:connect(b.FocusLost,function() o.Callback(b.Text) end); return b
                    end
                    function sec:CreateColorPicker(o)
                        local card=ordered(frame(panel,{Size=UDim2.new(1,0,0,72),BackgroundColor3=palette.control})); rounded(card,9)
                        local l=label(card,o.Name,24,true); l.Position=UDim2.fromOffset(10,3); l.Size=UDim2.new(1,-20,0,24)
                        local swatches=make('ScrollingFrame',{Position=UDim2.fromOffset(10,31),Size=UDim2.new(1,-20,0,38),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=2,ScrollingDirection=Enum.ScrollingDirection.X,AutomaticCanvasSize=Enum.AutomaticSize.X,CanvasSize=UDim2.fromOffset(0,0)},card); local layout=list(swatches,8); layout.FillDirection=Enum.FillDirection.Horizontal
                        local choices={o.Default,C(157,111,255),C(70,200,255),C(62,230,130),C(255,80,110),C(255,200,70),C(255,255,255)}; local outlines={}
                        for i,col in ipairs(choices) do
                            local b=button(swatches,'',UDim2.fromOffset(34,34)); b.BackgroundColor3=col; b.LayoutOrder=i; local edge=stroke(b,palette.ink); edge.Transparency=i==1 and 0 or .8; edge.Thickness=2; outlines[i]=edge
                            scope:connect(b.Activated,function() for j,e in ipairs(outlines) do e.Transparency=j==i and 0 or .8 end; o.Callback(col) end)
                        end
                        return card
                    end
                    return sec
                end
                return tab
            end
            gui.Parent=A.pg; gui.Enabled=true; main.Visible=true; pcall(resize)
        end)
        if not ok then scope:close(); destroy(gui); self.resize=nil; self.scale=nil; error(err) end
        return w
    end
    A.lib=lib; return lib
end
local function closeWindow()
    A.uiGeneration=A.uiGeneration+1; releaseInput()
    if A.uiScope then A.uiScope:close(); A.uiScope=nil end
    local w=A.window; A.window=nil; A.controls={}; A.display={}
    if w then pcall(function() w:Destroy() end) end
end
local function buildWindow()
    closeWindow(); local generation=A.uiGeneration; local lib=loadLibrary()
    assert(A.alive and A.uiGeneration==generation,'Menu build cancelled by lifecycle change')
    boot.stage='Create native window'
    local w=lib:CreateWindow({Name='SCRIPT HUB | ECLIPSE',Theme='Nebula',Width=690,Height=480,IntroEnabled=false,IntroTitle='SCRIPT HUB',IntroSubtitle='VIOLENCE DISTRICT V8.2'})
    assert(w,'Native menu returned no window')
    if not A.alive or A.uiGeneration~=generation then pcall(function() w:Destroy() end); error('Menu build cancelled by lifecycle change') end
    A.window=w
    -- Some UI versions attach their instances on a later scheduler tick.
    local untilReady=now()+5
    while A.alive and A.uiGeneration==generation and not windowAvailable() and now()<untilReady do task.wait(.05) end
    assert(A.alive and A.uiGeneration==generation,'Menu build cancelled by lifecycle change')
    assert(windowAvailable(),'Native window incomplete after initialization')
    w.Gui.ResetOnSpawn=false
    boot.stage='Create menu controls'
    A.uiScope=Scope.new()
    local function isCurrent() return A.alive and A.uiGeneration==generation and A.window==w end
    local missing={}
    local function tryControl(label,fn)
        local ok,obj=pcall(fn)
        if not ok then missing[#missing+1]=label; log('ERROR','Control '..label,obj); return nil end
        return obj
    end
    local emptyControl={Set=function() end}
    local emptySection=setmetatable({}, {__index=function() return function() return emptyControl end end})
    local emptyTab={CreateSection=function() return emptySection end}
    local function section(tab,name) return tryControl(name,function() return tab:CreateSection({Name=name}) end) or emptySection end
    local function tab(name,icon) return tryControl(name,function() return w:CreateTab({Name=name,Icon=icon}) end) or emptyTab end
    local function info(sec,title,body,id)
        local o=tryControl(title,function() return sec:CreateTextDisplay({Title=title,Content=body}) end) or emptyControl
        if id then A.display[id]={control=o,last=body} end; return o
    end
    local function toggle(sec,label,key)
        A.controls[key]=tryControl(label,function() return sec:CreateToggle({Name=label,CurrentValue=S[key],Callback=function(v) if isCurrent() then guarded(label,function() setPreference(key,v) end) end end}) end)
    end
    local function slider(sec,label,key,increment)
        local limits=LIMITS[key]
        A.controls[key]=tryControl(label,function() return sec:CreateSlider({Name=label,Range=limits,Increment=increment or 1,CurrentValue=S[key],Callback=function(v) if isCurrent() then guarded(label,function() setPreference(key,v) end) end end}) end)
    end
    local function action(sec,label,fn)
        tryControl(label,function() return sec:CreateButton({Name=label,Callback=function() if isCurrent() then guarded(label,fn) end end}) end)
    end
    local function picker(sec,k)
        guarded('Color picker '..k,function()
            sec:CreateColorPicker({Name=k..' Color',Default=colors[k],Callback=function(v) if isCurrent() and typeof(v)=='Color3' then colors[k]=v end end})
        end)
    end
    local home=tab('Home','home'); local player=tab('Player','person'); local esp=tab('ESP','eye'); local survivor=tab('Survivor','shield'); local killer=tab('Killer','sword'); local world=tab('World','target'); local misc=tab('Misc','sparkles'); local settings=tab('Settings','settings')
    local s=section(home,'Profile')
    info(s,'Local profile',maskName(me.DisplayName)..' | @'..maskName(me.Name))
    info(s,'Script Hub','Eclipse Edition V'..VERSION..' | Owner: CEN | Violence District')
    s=section(home,'Performance'); info(s,'LIVE / FPS & PING','Collecting local metrics...','performance'); info(s,'Session','Starting...','session')
    s=section(home,'Discord'); info(s,'Script Hub Community',INVITE); action(s,'Discord invite',function() notice('Discord',INVITE,true) end)
    s=section(player,'Movement'); info(s,'Speed Boost','Unavailable. Speed monitor does not modify WalkSpeed.'); info(s,'Speed Monitor','Waiting...','speed'); toggle(s,'Noclip (local test)','noclip'); info(s,'God Mode','Unavailable: no server-authorized damage API verified.')
    s=section(player,'Utilities'); toggle(s,'Anti AFK','idle'); toggle(s,'Mask own name in HUD','privacy')
    s=section(esp,'ESP settings'); slider(s,'Fill transparency','fill',.05); slider(s,'Outline transparency','outline',.05); slider(s,'Text size','text'); slider(s,'Maximum distance','espRange',5); slider(s,'Overlay budget','espLimit'); slider(s,'Refresh interval','espInterval',.02)
    s=section(esp,'Players'); toggle(s,'Survivor ESP','Survivor'); toggle(s,'Killer ESP','Killer'); toggle(s,'Nametags','names'); toggle(s,'Distance ESP','dist'); toggle(s,'Survivor items','items'); toggle(s,'Health display','health'); picker(s,'Survivor'); picker(s,'Killer')
    s=section(survivor,'Survivor Main'); toggle(s,'Auto Lever (nearby prompts)','lever'); toggle(s,'Auto Skill Check (experimental)','skill'); info(s,'Skill status','Waiting...','skill'); info(s,'Lever status','Waiting...','lever')
    s=section(survivor,'Calibration'); slider(s,'Target angle offset','offset'); slider(s,'Target zone width','width'); slider(s,'Input retry','skillRetry',.05); slider(s,'Input cooldown','skillCooldown',.01); slider(s,'Lever range','leverRange'); slider(s,'Lever interval','leverInterval',.1); action(s,'Reset skill check tracking',function() resetSkill('Manual reset') end)
    s=section(survivor,'Auto Parry | Experimental'); toggle(s,'Auto Parry (dagger / touch)','parry'); info(s,'Parry status','Off','parry'); slider(s,'Parry distance','parryRange'); slider(s,'Parry cooldown (s)','parryCooldown'); action(s,'Calibrate dagger button',function() A.parry:arm() end)
    tryControl('Known attack animation IDs',function() return s:CreateInput({Name='Known attack animation IDs',Placeholder='Optional: comma-separated IDs',CurrentValue='',Callback=function(v) if isCurrent() then A.parry:setIds(v) end end}) end)
    local parryAnimations=info(s,'Recent animations','No scan yet'); action(s,'Refresh nearby animations',function() parryAnimations:Set(A.parry:animations()) end)
    info(s,'Requirements','Equip Parrying Dagger; calibrate the actual button if needed. Unknown animation IDs are not automatically treated as attacks. A sent input does not confirm a block.')
    s=section(survivor,'Mobile input settings'); toggle(s,'Force mobile input / extended touch','touchCompatibility'); slider(s,'Extended touch duration (ms)','touchHoldMs',5); toggle(s,'Apply GUI inset','touchUseInset'); toggle(s,'Use small touch IDs (experimental)','touchSmallIds'); info(s,'Compatibility','Android uses extended touch automatically. If platform is unknown, Force mobile input enables the touch route. A dispatched input is not proof of a game action. A failed release blocks new inputs until recovery in Settings.')
    s=section(survivor,'Unavailable'); info(s,'No Skillcheck / Healing','Only the known visible generator prompt is supported.')
    s=section(killer,'Killer Main'); for _,n in ipairs({'Kill All','Auto Attack','No Flashlight'}) do info(s,n,'Unavailable: game implementation not verified.') end
    s=section(world,'World ESP'); for _,k in ipairs(worldKinds) do toggle(s,k..'s',k) end; toggle(s,'Generator raw progress','repair')
    s=section(world,'World colors'); for _,k in ipairs(worldKinds) do picker(s,k) end
    s=section(world,'Unavailable'); info(s,'Bypass Gate','Server validation is not implemented.')
    s=section(misc,'Notifications'); toggle(s,'Lobby killer announcement','killerNotify'); info(s,'Killer ability notify','Unavailable: no verified ability signal.')
    s=section(misc,'Hitbox'); toggle(s,'Hitbox (Killer Only)','hitKiller'); toggle(s,'Hitbox (All Players)','hitAll'); toggle(s,'Visual-only mode (recommended)','hitVisual'); slider(s,'Hitbox size','hitSize'); slider(s,'Hitbox transparency','hitAlpha',.05); info(s,'Hitbox status','Waiting...','hitbox'); info(s,'Local test','Visual mode does not change the actual hitbox. Nonvisual mode changes only local properties, which may be ignored by the server.')
    s=section(misc,'Unavailable'); for _,n in ipairs({'Select Player to Fling','Fling Selected Player','Auto Fling Killer','Stop All Fling'}) do info(s,n,'Unavailable: not implemented.') end
    s=section(settings,'Menu'); slider(s,'Menu scale','uiScale',.05); info(s,'Safe shutdown','If the menu is removed, all features stop and the script unloads.'); action(s,'Center menu',function() showWindow(); if w.Center then w:Center() end end); action(s,'Recover menu',function() showWindow(); if w.Center then w:Center() end; resetWorkers() end); action(s,'Stop all active features',stopFeatures); action(s,'Recover failed input release',function() local ok,msg=recoverInput(); notice('Input recovery',msg,true) end)
    guarded('Menu accent picker',function() s:CreateColorPicker({Name='Menu accent',Default=accent,Callback=function(v) if isCurrent() and typeof(v)=='Color3' then accent=v; guarded('Accent',function() w:SetAccent(v) end) end end}) end)
    action(s,'Stop and unload',function() if env.ScriptHubVDStop then env.ScriptHubVDStop() end end)
    if w.SetAccent then pcall(function() w:SetAccent(accent) end) end
    if lib.SetUIScale then pcall(function() lib:SetUIScale(S.uiScale) end) end
    showWindow()
    assert(windowAvailable() and w.Gui.Enabled and w.Main.Visible,'Window not visible after initialization')
    -- Watch only this generation. Explicit unloading disconnects these first.
    local function menuRemoved(reason)
        if isCurrent() and A.uiReady then unload(reason) end
    end
    for _,obj in ipairs({w.Gui,w.Main,A.pg}) do
        pcall(function() A.uiScope:connect(obj.Destroying,function() menuRemoved('Menu or PlayerGui destroyed') end) end)
        pcall(function() A.uiScope:connect(obj.AncestryChanged,function()
            if isCurrent() and A.uiReady and not windowAvailable() then menuRemoved('Menu detached') end
        end) end)
    end
    if #missing>0 then info(section(home,'UI compatibility'),'Some controls unavailable',table.concat(missing,', ')) end
    A.builds=A.builds+1; A.failures=0; A.menuState='Ready'; boot.stage='Ready'; A.uiReady=true; clearBoot()
    guarded('HUD initialization',function() bindHud(A.pg) end)
    guarded('Notifications',buildDock)
    log('INFO','Menu','Window built; safe shutdown armed')
end
local function requestBuild(t)
    if A.uiReady or A.rebuilding or t<A.nextBuild or not A.alive or A.failures>=1 then return end
    A.rebuilding=true; A.menuState='Rebuilding'; A.forceRebuild=false
    local function construct()
        local ok,e=xpcall(buildWindow,function(err) return tostring(err) end)
        A.rebuilding=false
        if not A.alive then closeWindow(); A.lib=nil; return end
        if not ok then
            closeWindow(); A.failures=A.failures+1; A.menuState='Build error: '..tostring(e):sub(1,160); A.nextBuild=now()+math.min(30,2^math.min(A.failures,5)); log('ERROR','Menu',e)
            local message=boot.stage..': '..tostring(e)
            A.lib=nil
            unload('Menu startup failed')
            bootMessage(message,true)
        else A.nextBuild=now()+1 end
    end
    construct()
end
local function lifecycleTick(t)
    if A.uiReady then
        local reason=menuLossReason(t)
        if reason then unload(reason) end
        return
    end
    local current=me:FindFirstChildOfClass('PlayerGui')
    if not current then A.menuState='Waiting for PlayerGui'; return end
    if current~=A.pg then
        A.pg=current; closeWindow(); A.nextBuild=0; log('INFO','Lifecycle','PlayerGui replaced before initial menu')
    end
    requestBuild(t)
end
addWorker('UI lifecycle',.5,lifecycleTick)
local function statusTick()
    local h=hum(me); local ping=A.ping and ('%.0f ms'):format(A.ping) or 'N/A'
    setDisplay('performance',('%d FPS | %s'):format(A.fps,ping))
    setDisplay('session',('Role: %s | Round: %s | Uptime: %.0fs'):format(role(me) or 'Unknown',A.phase,now()-A.started))
    setDisplay('speed',h and ('WalkSpeed: %.1f | HP: %.0f / %.0f'):format(h.WalkSpeed,h.Health,h.MaxHealth) or 'Waiting for character')
    setDisplay('skill',('%s\nAngle %.1f | Attempts %d | Sent %d | Errors %d\nLast outcome: %s'):format(A.skillStatus,Skill.lastAngle,A.skillAttempts,A.skillSent,A.skillFailures,Skill.lastOutcome))
    setDisplay('parry',A.parry:report())
    setDisplay('lever',('%s | Attempts %d'):format(Lever.status,A.leverAttempts))
    setDisplay('hitbox',('Visual: %s | Local records: %d | Boxes: %d | Writes: %d'):format(tostring(S.hitVisual),count(Hit.original),count(Hit.visual),Hit.writes))

end
addWorker('Menu status',.75,statusTick)

-- Global lifecycle. A single unload function exists before UI initialization.
unload=function(reason)
    if not A.alive then return end
    -- Latch off before touching UI or restoring properties. Re-entry is harmless.
    A.alive=false; A.uiReady=false; A.menuState='Unloaded'; A.desiredVisible=false
    clearActivePrefs(S)
    -- Disconnect the scheduler and UI callbacks before destroying any instances.
    local function step(name,fn)
        local ok,e=pcall(fn); if not ok then warn('[Script Hub cleanup / '..name..'] '..tostring(e)) end
    end
    step('runtime',function() A.scope:close() end)
    step('window signals',function() if A.uiScope then A.uiScope:close(); A.uiScope=nil end end)
    step('idle',function() disconnect(idleConn); idleConn=nil end)
    step('input',function() releaseInput(); if Input.releaseFault then recoverInput() end end)
    step('skill',function() resetSkill('Unloaded') end)
    step('parry',function() A.parry:reset() end)
    step('collision',function() restoreAll(Move.original) end)
    step('hitbox',clearHits)
    step('ESP',clearOverlays)
    step('privacy',restorePrivacyAll)
    step('HUD',function() if HUD.scope then HUD.scope:close() end end)
    step('map',function() if Map.scope then Map.scope:close() end end)
    step('window',closeWindow)
    step('notifications',function() if A.dockScope then A.dockScope:close() end end)
    step('startup',clearBoot)
    step('preferences',persist)
    if env.ScriptHubVDStop==unload then env.ScriptHubVDStop=nil end
    if env.PhantomStop==unload then env.PhantomStop=nil end
    print('[Script Hub] Unloaded | '..tostring(reason or 'Manual unload'))
end
env.ScriptHubVDStop=unload; env.PhantomStop=unload; boot.cleanup=unload
boot.stage='Remove old windows'
for _,name in ipairs({'PhantomFloating','PhantomBootError','EclipseUIWarning','SH_VD_Dock','SH_VD_Notifications','SH_VD_Native'}) do destroy(initialGui:FindFirstChild(name)) end
requestBuild(now())
if not A.alive or not A.uiReady then return end
boot.stage='Connect runtime'
-- Keep the already-mounted menu alive if an optional event is unavailable.
local function connectLifecycle(label,signalGetter,fn)
    local ok=guarded(label,function() A.scope:connect(signalGetter(),fn) end)
    if not ok then notice('Startup',label..' unavailable; menu remains open',true) end
end
connectLifecycle('CharacterAdded',function() return me.CharacterAdded end,function()
    A.charGeneration=A.charGeneration+1; releaseInput(); invalidateRoles(); A.parry:reset(); resetSkill('Character respawned'); restoreAll(Move.original); clearHits(); clearOverlays(); log('INFO','Lifecycle','Character respawned; preferences retained')
end)
connectLifecycle('CharacterRemoving',function() return me.CharacterRemoving end,function() releaseInput(); invalidateRoles(); A.parry:reset(); resetSkill('Character removing'); restoreAll(Move.original); clearHits(); clearOverlays() end)
connectLifecycle('Team changed',function() return me:GetPropertyChangedSignal('Team') end,function() releaseInput(); invalidateRoles(); A.parry:reset(); resetSkill('Team changed'); log('INFO','Lifecycle','Team changed: '..(role(me) or 'Unknown')) end)
local perfTime,perfFrames=0,0
local schedulerOK=guarded('Heartbeat startup',function() A.scope:connect(R.Heartbeat,function(dt)
    if not A.alive then return end
    A.frame=A.frame+1; perfTime=perfTime+dt; perfFrames=perfFrames+1
    if perfTime>=1 then
        A.fps=math.floor(perfFrames/perfTime+.5); perfFrames=0; perfTime=0
        local ok,v=pcall(function() return me:GetNetworkPing()*1000 end); A.ping=ok and v or nil
    end
    local t=now()
    -- Check before any feature can execute, not just on the slower lifecycle tick.
    if not A.uiReady then
        local lifecycle=A.workers['UI lifecycle']; if lifecycle then runWorker(lifecycle,t) end
        return
    end
    local checked,reason=pcall(menuLossReason,t)
    if not checked or reason then unload(checked and reason or 'Menu health check failed'); return end
    for _,w in pairs(A.workers) do
        if not A.alive then break end
        runWorker(w,t)
    end
end) end)
if not schedulerOK then
    stopFeatures(); A.runtimeUnavailable=true
    setDisplay('session','Runtime unavailable; menu only. Rejoin before trying again.')
    notice('Startup','Menu opened; runtime unavailable.',true)
else
    log('INFO','Startup','Script Hub V'..VERSION..' started; UI ready')
end

end
local ok,err=xpcall(start,function(e) return tostring(e) end)
if not ok then
    if boot.cleanup then pcall(boot.cleanup) end
    bootMessage(boot.stage..': '..tostring(err),true)
end
