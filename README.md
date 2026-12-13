-- NEX Hub (Blox Fruits) - protegido
local __K = 173
local __B64 = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
local __INV = {}
for i = 1, #__B64 do __INV[__B64:sub(i, i)] = i - 1 end
local function __D(s)
    local out, bits, nbits = {}, 0, 0
    for i = 1, #s do
        local v = __INV[s:sub(i, i)]
        if v then
            bits = bit32.bor(bit32.lshift(bits, 6), v)
            nbits = nbits + 6
            if nbits >= 8 then
                nbits = nbits - 8
                local byte = bit32.band(bit32.rshift(bits, nbits), 0xFF)
                out[#out + 1] = string.char(bit32.bxor(byte, __K))
                bits = bit32.band(bits, bit32.lshift(1, nbits) - 1)
            end
        end
    end
    return table.concat(out)
end
-- NEX Hub (Blox Fruits)
local genv = (getgenv and getgenv()) or _G
if genv.NexusHubUnload then pcall(genv.NexusHubUnload) end
local SESSION = {}
genv.NexusHubSession = SESSION
local function running() return genv.NexusHubSession == SESSION end
local conns = {}
local function track(c) conns[#conns + 1] = c return c end
local cref = cloneref or function(o) return o end
local function svc(n) return cref(game:GetService(n)) end
local Players, RS, VU, TweenSvc = svc(__D("/cHM1Mjf3g")), svc(__D("/8jdwcTOzNnIyf7Zwt/Mysg")), svc(__D("+8Tf2djMwfjeyN8")), svc(__D("+drIyMP+yN/bxM7I"))
local Http, TeleSvc, Lighting, UIS, RunS = svc(__D("5dnZ3f7I39vEzsg")), svc(__D("+cjByN3C39n+yN/bxM7I")), svc(__D("4cTKxdnEw8o")), svc(__D("+N7I3+TD3djZ/sjf28TOyA")), svc(__D("/9jD/sjf28TOyA"))
local lp = Players.LocalPlayer
local unpack = unpack or table.unpack
local reqFn = (syn and syn.request) or (http and http.request) or http_request or request or (fluxus and fluxus.request)
local qot = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport)
local canFS = (writefile and readfile and isfile) and true or false
local EXECUTOR = (function()
local ok, n = pcall(function() return identifyexecutor and identifyexecutor() end)
return ok and n or __D("ycjezsLDxcjOxMnC")
end)()
local function detectSea()
local byId = ({ [2753915549] = 1, [4442272183] = 2, [7449423635] = 3 })[game.PlaceId]
if byId then return byId end
local ok, found = pcall(function()
local pg = lp:FindFirstChildOfClass(__D("/cHM1Mjf6tjE")) or lp:WaitForChild(__D("/cHM1Mjf6tjE"), 5)
for _ = 1, 10 do
if pg then
for _, d in ipairs(pg:GetDescendants()) do
if d:IsA(__D("+cjV2eHMz8jB")) and #d.Text < 40 then
local n = d.Text:match(__D("iID+yMyFiMmE"))
if n then return tonumber(n) end
end
end
end
task.wait(1)
end
local wo = workspace:FindFirstChild(__D("8vrC38HJ4t/EysTD"))
local loc = wo and wo:FindFirstChild(__D("4cLOzNnEwsPe"))
if loc then
local marks = {
[3] = { __D("/cLf2Y35wtrD"), __D("5dTJ38yN5N7BzMPJ"), __D("5czYw9nIyY3uzN7Zwcg"), __D("6t/IzNmN+d/IyA"), __D("68HCzNnEw8qN+djf2cHI"), __D("+cTGxI3i2Nndwt7Z") },
[2] = { __D("5sTDysnCwI3Cy43/wt7I"), __D("6t/IyMON98LDyA"), __D("6t/M28jUzN/J"), __D("+N7CzN3d") },
[1] = { __D("4MTJycHIjfnC2sM"), __D("/cTfzNnIjfvEwcHMysg"), __D("4MzfxMPIjf7ZzN/ZyN8"), __D("59jDysHI") },
}
for sea = 3, 1, -1 do
for _, nm in ipairs(marks[sea]) do
if loc:FindFirstChild(nm) then return sea end
end
end
end
return nil
end)
return ok and found or nil
end
local SEA = detectSea()
local IS_BF = SEA ~= nil
SEA = SEA or 1
local Remotes = RS:FindFirstChild(__D("/8jAwtnI3g")) or RS:WaitForChild(__D("/8jAwtnI3g"), 10)
local CommF = Remotes and (Remotes:FindFirstChild(__D("7sLAwOvy")) or Remotes:WaitForChild(__D("7sLAwOvy"), 10))
local State = { fleeing = false, paused = false, manualTp = false, guiHover = false, joinT = os.clock() }
local Session = { t0 = os.time(), fruits = 0, bosses = 0 }
local Status = { text = __D("/czfzMnC"), err = false }
local Hooks = { notify = function() end }
local function say(t, err) Status.text, Status.err = t, err == true end
local Flags = {}
local AutoTemp = {}
local CFG = {
Weapon = __D("4MjByMg"), AttackMode = __D("7NjZwg"), Hover = 7, AttackRange = 55, AttackDelay = 0.08, TweenSpeed = 280,
TargetLevel = 2800, NearRange = 350, Boss = "", Material = __D("4t7ewt4"), MasteryWeapon = __D("78HC1Y3r39jE2Q"),
SkillDelay = 0.6, FleePct = 25, FleeResume = 80, FleeAction = __D("/tjPxN8"),
SailDir = __D("48Lf2cg"), SailSpeed = 130, SailMax = 60000, IslandGap = 150, Boat = __D("78jM3tmN5djD2cjf"), HopMode = __D("/cLYzsLejcfCyszJwt/I3g"), HopGrace = 15,
WalkSpeed = 60, JumpPower = 90, FlySpeed = 80, FOV = 70,
ShopFruit = __D("/NjMwdzYyN8"), Codes = "", Webhook = "", Theme = __D("7sLfzME"),
KeyMenu = __D("/8TKxdn+xcTL2Q"), KeyStop = __D("65o"), KeyFarm = __D("65s"),
TargetPlayer = "", NearAlert = 120, PvpAction = __D("7NvE3szf"), RaidChip = __D("68HMwMg"),
ProfileSel = __D("68zfwI3JyI3DQNvIwQ"), Profiles = {},
Points = { Melee = 0, Defense = 0, Sword = 0, Gun = 0, [__D("6cjAwsON69/YxNk")] = 0 },
}
local CFG_FILE, VISITED_FILE = __D("48jV2N7l2M/yzsvKg8fewsM"), __D("48jV2N7l2M/y28TexNnIyYPH3sLD")
local function save()
if not canFS then return end
pcall(function()
local flags = {}
for k, v in pairs(Flags) do if v == true then flags[k] = true end end
for k, o in pairs(AutoTemp) do flags[k] = (o == __D("wsM")) or nil end
writefile(CFG_FILE, Http:JSONEncode({ flags = flags, cfg = CFG }))
end)
end
local UIHook = {}
local function setFlag(k, v)
Flags[k] = v and true or false
save()
if UIHook.fn then pcall(UIHook.fn) end
end
do
if canFS and isfile(CFG_FILE) then
pcall(function()
local d = Http:JSONDecode(readfile(CFG_FILE))
if type(d.flags) == __D("2czPwcg") then
for k, v in pairs(d.flags) do if v == true then Flags[k] = true end end
end
if type(d.cfg) == __D("2czPwcg") then
for k, v in pairs(d.cfg) do
if CFG[k] ~= nil and type(CFG[k]) == type(v) then
if type(v) == __D("2czPwcg") then
if k == __D("/cLEw9ne") then
for pk, pv in pairs(v) do if CFG.Points[pk] ~= nil and tonumber(pv) then CFG.Points[pk] = tonumber(pv) end end
else
CFG[k] = v
end
else
CFG[k] = v
end
end
end
end
end)
end
end
local function alert(text)
Hooks.notify(text)
if CFG.Webhook ~= "" and reqFn then
task.spawn(function()
pcall(reqFn, {
Url = CFG.Webhook, Method = __D("/eL++Q"), Headers = { [__D("7sLD2cjD2YD51N3I")] = __D("zN3dwcTOzNnEwsOCx97Cww") },
Body = Http:JSONEncode({ content = (__D("h4fj6PWN5djPh4eN0Y2I3o3RjYje")):format(lp.DisplayName, text) }),
})
end)
end
end
local KEYSYS = {
CheckURL = __D("xdnZ3d6XgoLGyNTeg9TY38TOwt/fyMTMmJyVg9rC38bI396Dycjbgs7FyM7G"),
Panel = __D("w8jV2N7F2M8"),
Recheck = 30 * 60,
}
local KEY_FILE = __D("48jV2N7l2M/yxsjUg8fewsM")
local K = { data = nil, unlocked = false, onLost = nil }
local KEY_MSG = {
invalid = __D("5sjUjcTD20zBxMnMjcLYjcnIjcLY2d/Cjd3MxMPIwQ"), expired = __D("6N7ezI3GyNSNyNXdxN/C2A"), revoked = __D("6N7ezI3GyNSNy8LEjd/I28LKzMnM"),
hwid = __D("6N7ezI3GyNSNx0yNyN7ZTI3d38jezI3MjcLY2d/CjcnE3t3C3sTZxNvC"), off = __D("6N7eyI3dzMTDyMGNyN7ZTI3JyN7BxMrMycKNw8KNwMLAyMPZwg"),
bad = __D("6czJwt6NxMPbTMHEycLe"), server = __D("6N/fwo3Dwo3eyN/bxMnC34GN2cjD2ciNyciNw8Lbwg"),
}
local function hwid()
local ok, id = pcall(function() return gethwid and gethwid() end)
if ok and id then return tostring(id) end
local ok2, id2 = pcall(function() return svc(__D("/8/V7MPMwdTZxM7e/sjf28TOyA")):GetClientId() end)
return ok2 and tostring(id2) or tostring(lp.UserId)
end
local function validateKey(k)
k = (tostring(k or ""):gsub(__D("iN6G"), "")):upper()
if k == "" then return false, nil, __D("6cTKxNnIjcyN3tjMjcbI1A") end
if not reqFn then return false, nil, __D("/sjYjcjVyM7Y2cLfjcNOwo3ZyMCN38jc2Mje2Q") end
local sent, res = pcall(reqFn, {
Url = KEYSYS.CheckURL, Method = __D("/eL++Q"),
Headers = {
[__D("7sLD2cjD2YD51N3I")] = __D("zN3dwcTOzNnEwsOCx97Cww"), [__D("7M7OyN3Z")] = __D("zN3dwcTOzNnEwsOCx97Cww"),
[__D("+N7I34DsysjD2Q")] = __D("4MLXxMHBzIKYg52NheHEw9jVlo3sw8nfwsTJjZyehI3s3d3ByPrIz+bE2YKYnpqDnpuNhebl+eDhgY3BxMbIjerIzsbChI3uxd/CwMiCnJ+dg52N4MLPxMHIjf7My8zfxIKYnpqDnps"),
},
Body = Http:JSONEncode({ panel = KEYSYS.Panel, key = k, hwid = hwid() }),
})
if not sent or not res then return false, nil, __D("/sjAjd/I3t3C3tnMjcnCjd7I39vEycLf") end
local body = res.Body or res.body
local okJ, data = pcall(function() return Http:JSONDecode(body) end)
if not okJ or type(data) ~= __D("2czPwcg") then return false, nil, __D("4o3eyN/bxMnC343PwcLc2MjC2I3Mjd/I3NjE3sRKTsI") end
if not data.ok then return false, nil, KEY_MSG[data.err] or tostring(data.err or __D("5sjUjcTD20zBxMnM")) end
local left = tonumber(data.left)
return true, left and (os.time() + left) or nil, __D("5sjUjdtMwcTJzA")
end
local function tryKey(k)
k = (tostring(k or ""):gsub(__D("iN6G"), "")):upper()
local ok, exp, msg = validateKey(k)
if ok then
K.data, K.unlocked = { key = k, expires = exp }, true
if canFS then pcall(function() writefile(KEY_FILE, Http:JSONEncode({ key = k })) end) end
end
return ok, msg
end
local function clearKey()
K.data, K.unlocked = nil, false
if canFS then pcall(function() if delfile and isfile(KEY_FILE) then delfile(KEY_FILE) else writefile(KEY_FILE, __D("1tA")) end end) end
end
local function keyLeft() return (K.data and K.data.expires) and (K.data.expires - os.time()) or nil end
local function keyOk()
if not K.unlocked then return false end
local l = keyLeft()
return l == nil or l > 0
end
if canFS and isfile(KEY_FILE) then
pcall(function()
local d = Http:JSONDecode(readfile(KEY_FILE))
if type(d) == __D("2czPwcg") and type(d.key) == __D("3tnfxMPK") and d.key ~= "" then tryKey(d.key) end
end)
end
local G = {}
local Lock
local lastCall = {}
local curTween
function G.root() local c = lp.Character return c and c:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q")) end
function G.hum() local c = lp.Character return c and c:FindFirstChildOfClass(__D("5djAzMPCxMk")) end
function G.alive()
local h, r = G.hum(), G.root()
return h ~= nil and r ~= nil and h.Health > 0
end
local function dataValue(name)
local ok, v = pcall(function() return lp.Data[name].Value end)
return ok and tonumber(v) or nil
end
function G.level() return dataValue(__D("4cjbyME")) or 1 end
function G.beli() return dataValue(__D("78jBxA")) end
function G.frags() return dataValue(__D("69/MysDIw9ne")) end
function G.invoke(args)
if not CommF then return false end
return pcall(function() return CommF:InvokeServer(unpack(args)) end)
end
function G.invokeCD(key, args, cd)
local now = os.clock()
if now - (lastCall[key] or -1e9) < (cd or 20) then return false end
lastCall[key] = now
return G.invoke(args)
end
function G.isDead(m)
if not m or not m.Parent then return true end
local h = m:FindFirstChildOfClass(__D("5djAzMPCxMk"))
return h ~= nil and h.Health <= 0
end
function G.cancelTween()
if curTween then pcall(function() curTween:Cancel() end) curTween = nil end
end
function G.waterY(pos)
local p = RaycastParams.new()
p.FilterType = Enum.RaycastFilterType.Exclude
local ex = {}
if lp.Character then ex[#ex + 1] = lp.Character end
local boats = workspace:FindFirstChild(__D("78LM2d4"))
if boats then ex[#ex + 1] = boats end
p.FilterDescendantsInstances = ex
p.IgnoreWater = false
local res = workspace:Raycast(Vector3.new(pos.X, pos.Y + 400, pos.Z), Vector3.new(0, -1500, 0), p)
if res and res.Material == Enum.Material.Water then return res.Position.Y end
return nil
end
function G.tweenLeg(r, goal, speed, maxT)
local d = (r.Position - goal.Position).Magnitude
if d < 3 then return true end
local dur = d / speed
G.cancelTween()
local tw = TweenSvc:Create(r, TweenInfo.new(dur, Enum.EasingStyle.Linear), { CFrame = goal })
curTween = tw
tw:Play()
local t0 = os.clock()
while running() and tw.PlaybackState == Enum.PlaybackState.Playing do
if not G.alive() or G.root() ~= r or os.clock() - t0 > (maxT or dur + 5) then tw:Cancel() break end
task.wait(0.1)
end
if curTween == tw then curTween = nil end
return G.alive() and G.root() == r
end
function G.tpTo(cf, maxT)
local r = G.root()
if not r then return false end
local speed = math.clamp(CFG.TweenSpeed, 80, 200)
local target = cf.Position
local wy = G.waterY(target)
if wy and target.Y < wy + 3 then target = Vector3.new(target.X, wy + 4, target.Z) end
local goal = CFrame.new(target) * (cf - cf.Position)
local far = (r.Position - target).Magnitude > 150
for attempt = 1, 4 do
local start = r.Position
if (start - target).Magnitude < 6 then return true end
local rot = r.CFrame - r.CFrame.Position
local legs
local flat = (Vector3.new(start.X, 0, start.Z) - Vector3.new(target.X, 0, target.Z)).Magnitude
if flat > 120 then
local sw = G.waterY(start)
local cruise = math.max(start.Y, target.Y, sw or -1e9) + 60
legs = { CFrame.new(start.X, cruise, start.Z) * rot, CFrame.new(target.X, cruise, target.Z) * rot, goal }
else
legs = { goal }
end
for _, leg in ipairs(legs) do
if not G.tweenLeg(r, leg, speed, maxT) then break end
end
local r2 = G.root()
if not r2 or not G.alive() then return false end
if (r2.Position - target).Magnitude < 15 then
if not far then return true end
local rolled = false
local ts = os.clock()
while os.clock() - ts < 1 do
task.wait(0.1)
local r3 = G.root()
if not r3 or not G.alive() then return false end
if (r3.Position - target).Magnitude > 25 then rolled = true break end
end
if not rolled then return true end
r = G.root()
if attempt >= 2 then speed = math.max(speed * 0.7, 60) end
else
speed = math.max(speed * 0.6, 60)
r = r2
task.wait(0.2)
end
end
local r4 = G.root()
return r4 ~= nil and (r4.Position - target).Magnitude < 15
end
function G.hold(on)
local r = G.root()
if not r then return end
local bv = r:FindFirstChild(__D("48jV2N7lwsHJ"))
if on and not bv then
bv = Instance.new(__D("78LJ1PvIwcLOxNnU"))
bv.Name, bv.Velocity, bv.MaxForce = __D("48jV2N7lwsHJ"), Vector3.zero, Vector3.new(1e9, 1e9, 1e9)
bv.Parent = r
elseif not on and bv then
bv:Destroy()
end
end
function G.manualTp(cf, maxT)
if State.manualTp then return false end
State.manualTp = true
G.cancelTween()
local t0 = os.clock()
while Lock ~= nil and os.clock() - t0 < 3 do task.wait(0.1) end
Lock = __D("wMzD2MzB2d0")
local oldSpeed = CFG.TweenSpeed
CFG.TweenSpeed = math.min(oldSpeed, 200)
local h0 = G.hum()
local ok, res = pcall(function()
local r = G.root()
if not r then return false end
G.hold(true)
if h0 then h0.PlatformStand = true end
local noclipConn = RunS.Stepped:Connect(function()
local c = lp.Character
if not c then return end
for _, p in ipairs(c:GetDescendants()) do
if p:IsA(__D("78zeyP3M39k")) then p.CanCollide = false end
end
end)
local arrived = G.tpTo(cf, maxT)
if not arrived and G.alive() then arrived = G.tpTo(cf, maxT) end
noclipConn:Disconnect()
local r2 = G.root()
if r2 then r2.AssemblyLinearVelocity = Vector3.zero end
return arrived
end)
CFG.TweenSpeed = oldSpeed
G.hold(false)
local h = G.hum()
if h then
h.PlatformStand = false
local cam = workspace.CurrentCamera
if cam then cam.CameraSubject = h end
end
if Lock == __D("wMzD2MzB2d0") then Lock = nil end
State.manualTp = false
return ok and res or false
end
function G.callRemote(args)
if not CommF then return nil end
local ok, res = pcall(function() return CommF:InvokeServer(unpack(args)) end)
if ok then return res end
return nil
end
function G.noclipConn()
return RunS.Stepped:Connect(function()
local c = lp.Character
if not c then return end
for _, p in ipairs(c:GetDescendants()) do
if p:IsA(__D("78zeyP3M39k")) then p.CanCollide = false end
end
end)
end
function G.withLock(name, fn)
if Lock ~= nil and Lock ~= name then return false end
Lock = name
local ok, err = pcall(fn)
if Lock == name then Lock = nil end
if not ok then error(err, 0) end
return true
end
function G.enemies() return workspace:FindFirstChild(__D("6MPIwMTI3g")) end
function G.named(n)
n = n:lower()
return function(m) return m.Name:lower():find(n, 1, true) ~= nil end
end
function G.findIn(folder, pred)
if not folder then return nil end
for _, m in ipairs(folder:GetChildren()) do
if not G.isDead(m) and pred(m) then return m end
end
end
function G.enemy(pred) return G.findIn(G.enemies(), pred) end
function G.nearestEnemy(range, pred)
local r, f = G.root(), G.enemies()
if not r or not f then return nil end
local best, bd
for _, m in ipairs(f:GetChildren()) do
local hrp = m:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
if hrp and not G.isDead(m) and (not pred or pred(m)) then
local d = (hrp.Position - r.Position).Magnitude
if d <= range and (not bd or d < bd) then best, bd = m, d end
end
end
return best
end
function G.nearbyTargets(center, radius)
local out, f = {}, G.enemies()
if not f then return out end
for _, m in ipairs(f:GetChildren()) do
local hrp = m:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
if hrp and not G.isDead(m) and (hrp.Position - center).Magnitude <= radius then
out[#out + 1] = { m, hrp }
end
end
return out
end
function G.equip(name, wtype)
local h, c = G.hum(), lp.Character
if not h or not c then return end
local bp = lp:FindFirstChildOfClass(__D("78zOxt3MzsY"))
local cur = c:FindFirstChildOfClass(__D("+cLCwQ"))
wtype = wtype or CFG.Weapon
if name then
if cur and cur.Name == name then return end
local t = bp and bp:FindFirstChild(name)
if t then h:EquipTool(t) return end
end
if cur and cur.ToolTip == wtype then return end
if bp then
for _, t in ipairs(bp:GetChildren()) do
if t:IsA(__D("+cLCwQ")) and t.ToolTip == wtype then h:EquipTool(t) return end
end
if not cur then
for _, t in ipairs(bp:GetChildren()) do
if t:IsA(__D("+cLCwQ")) then h:EquipTool(t) return end
end
end
end
end
local VIM = (function() local ok, s = pcall(function() return svc(__D("+8Tf2djMweTD3djZ4MzDzMrI3w")) end) return ok and s or nil end)()
local Net = (function() local m = RS:FindFirstChild(__D("4MLJ2MHI3g")) return m and m:FindFirstChild(__D("48jZ")) end)()
local RegAttack = Net and Net:FindFirstChild(__D("/+iC/8jKxN7ZyN/s2dnMzsY"))
local RegHit = Net and Net:FindFirstChild(__D("/+iC/8jKxN7ZyN/lxNk"))
G.hasRemoteAttack = RegAttack ~= nil and RegHit ~= nil
function G.guiBusy() return State.guiHover or UIS:GetFocusedTextBox() ~= nil end
function G.attackOnce()
local c, r = lp.Character, G.root()
local tool = c and c:FindFirstChildOfClass(__D("+cLCwQ"))
if not tool or not r then return end
local mode = CFG.AttackMode
if (mode == __D("7NjZwg") or mode == __D("/8jAwtnI")) and RegAttack and RegHit then
local hits = G.nearbyTargets(r.Position, CFG.AttackRange)
if #hits > 0 then
pcall(function() RegAttack:FireServer(0) end)
pcall(function() RegHit:FireServer(hits[1][2], hits) end)
end
end
if mode == __D("7NjZwg") or mode == __D("+cLCwQ") then pcall(function() tool:Activate() end) end
if mode == __D("7sHE3NjI") and not G.guiBusy() then
local cam = workspace.CurrentCamera
local p = cam and (cam.ViewportSize / 2) or Vector2.new(400, 300)
local ok = VIM and pcall(function()
VIM:SendMouseButtonEvent(p.X, p.Y, 0, true, game, 0)
VIM:SendMouseButtonEvent(p.X, p.Y, 0, false, game, 0)
end)
if not ok then pcall(function() VU:Button1Down(p) VU:Button1Up(p) end) end
end
end
function G.attack(m, o)
o = o or {}
local t0 = os.clock()
G.hold(true)
while running() and not State.fleeing and not State.paused and not State.manualTp and not G.isDead(m) and os.clock() - t0 < (o.maxT or 60)
and (not o.keep or o.keep()) do
local c, r = lp.Character, G.root()
local mr = m:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q")) or m.PrimaryPart
if not c or not r or not mr or not G.alive() then break end
if (r.Position - mr.Position).Magnitude > 60 then
if not G.tpTo(mr.CFrame * CFrame.new(0, CFG.Hover + 8, 0), 60) then break end
else
r.CFrame = mr.CFrame * CFrame.new(0, CFG.Hover, 0) * CFrame.Angles(math.rad(-90), 0, 0)
G.equip(o.pick, o.wt)
G.attackOnce()
task.wait(CFG.AttackDelay)
end
end
G.hold(false)
end
local SKEYS = { z = Enum.KeyCode.Z, x = Enum.KeyCode.X, c = Enum.KeyCode.C, v = Enum.KeyCode.V, f = Enum.KeyCode.F }
function G.pressSkills()
local r = G.root()
if not r or not VIM or not G.alive() or G.guiBusy() then return end
local c = lp.Character
if not (c and c:FindFirstChildOfClass(__D("+cLCwQ"))) then return end
if #G.nearbyTargets(r.Position, CFG.AttackRange + 20) == 0 then return end
for _, k in ipairs({ __D("1w"), __D("1Q"), __D("zg"), __D("2w"), __D("yw") }) do
if Flags[__D("3sbEwcHy") .. k] then
pcall(function()
VIM:SendKeyEvent(true, SKEYS[k], false, game)
task.wait(0.06)
VIM:SendKeyEvent(false, SKEYS[k], false, game)
end)
task.wait(CFG.SkillDelay)
end
end
end
local visited = {}
if canFS and isfile(VISITED_FILE) then
pcall(function() visited = Http:JSONDecode(readfile(VISITED_FILE)) or {} end)
end
visited[game.JobId] = true
local hopping = false
track(TeleSvc.TeleportInitFailed:Connect(function(p, _, msg)
if p == lp then hopping = false say(__D("5cLdjcvMwcXC2JeN") .. tostring(msg):sub(1, 50), true) end
end))
local function httpGet(url)
local ok, res = pcall(function() return game:HttpGet(url) end)
if ok and type(res) == __D("3tnfxMPK") and res ~= "" then return res end
if reqFn then
local ok2, r = pcall(reqFn, { Url = url, Method = __D("6uj5") })
if ok2 and r and r.Body then return r.Body end
end
error(__D("5dnZ3erI2Y3Ew8nE3t3Cw0DbyMGNw8je2ciNyNXIztjZwt8"))
end
function G.hop()
if hopping then return false end
hopping = true
say(__D("+d/CzszDycKNyciN3sjf28jfg4OD"))
local order = CFG.HopMode == __D("4NjE2cLejcfCyszJwt/I3g") and __D("6cjezg") or __D("7N7O")
local cursor = ""
for _ = 1, 6 do
local url = (__D("xdnZ3d6XgoLKzMDI3oPfws/BwtWDzsLAgtucgsrMwMjegojJgt7I39vI396C/djPwcTOkt7C39ni38nI35CI3ovBxMDE2ZCcnZ2I3g"))
:format(game.PlaceId, order, cursor ~= "" and (__D("i87Y397C35A") .. cursor) or "")
local ok, body = pcall(httpGet, url)
if not ok then break end
local ok2, data = pcall(function() return Http:JSONDecode(body) end)
if not ok2 or type(data) ~= __D("2czPwcg") or type(data.data) ~= __D("2czPwcg") then break end
for _, s in ipairs(data.data) do
if s.id and s.id ~= game.JobId and not visited[s.id] and tonumber(s.playing) and tonumber(s.maxPlayers)
and s.playing < s.maxPlayers - 1 then
visited[s.id] = true
if canFS then pcall(function() writefile(VISITED_FILE, Http:JSONEncode(visited)) end) end
save()
pcall(function() TeleSvc:TeleportToPlaceInstance(game.PlaceId, s.id, lp) end)
task.wait(10)
hopping = false
return true
end
end
cursor = data.nextPageCursor or ""
if cursor == "" then break end
end
visited = { [game.JobId] = true }
hopping = false
say(__D("48jDxdjAjd7I39vI343BxNvfyI3Iw87Cw9nfzMnC"), true)
return false
end
function G.rejoin() pcall(function() TeleSvc:TeleportToPlaceInstance(game.PlaceId, game.JobId, lp) end) end
local QUESTS = {}
do
local ok, Q = pcall(function() return require(RS:WaitForChild(__D("/NjI3tne"), 10)) end)
if ok and type(Q) == __D("2czPwcg") then
for qn, qd in pairs(Q) do
if qn ~= __D("7sTZxNfIw/zYyN7Z") and type(qd) == __D("2czPwcg") then
for idx, q in pairs(qd) do
if type(q) == __D("2czPwcg") and q.LevelReq and type(q.Task) == __D("2czPwcg") then
for tn, c in pairs(q.Task) do
if type(c) == __D("w9jAz8jf") and c > 1 then
QUESTS[#QUESTS + 1] = { lvl = q.LevelReq, quest = qn, idx = idx, mob = (tn:gsub(__D("iN6HiPbh24iDiN6HiMmGiPA"), "")) }
end
end
end
end
end
end
table.sort(QUESTS, function(a, b) return a.lvl < b.lvl end)
end
end
local spawnFolder = (function()
local w = workspace:FindFirstChild(__D("8vrC38HJ4t/EysTD"))
return w and w:FindFirstChild(__D("6MPIwNT+3czaw94"))
end)()
local spawnCache = {}
function G.spawnFor(mob)
if spawnCache[mob] ~= nil then return spawnCache[mob] or nil end
local found = false
if spawnFolder then
for _, p in ipairs(spawnFolder:GetChildren()) do
if p:IsA(__D("78zeyP3M39k")) and p.Name:find(mob, 1, true) then found = p break end
end
end
spawnCache[mob] = found
return found or nil
end
local function pickQuest()
local lv, best = G.level(), nil
for _, e in ipairs(QUESTS) do
if e.lvl <= lv and (not spawnFolder or G.spawnFor(e.mob)) then best = e end
end
return best
end
local function questActive()
local ok, v = pcall(function() return lp.PlayerGui.Main.Quest.Visible end)
return ok and v == true
end
local function questTitle()
local ok, v = pcall(function() return lp.PlayerGui.Main.Quest.Container.QuestTitle.Title.Text end)
return ok and tostring(v) or ""
end
local Tasks = {}
local function loop(name, cond, delay, fn)
Tasks[name] = fn
task.spawn(function()
while running() do
task.wait(delay)
if cond() and keyOk() and not State.fleeing and not State.paused and not State.manualTp then
local ok, err = pcall(fn)
if not ok then say(__D("6N/fwo3IwI0") .. name .. __D("l40") .. tostring(err):sub(1, 60), true) end
end
end
end)
end
local STYLE_ORDER = { __D("78HMzsaN4cjK"), __D("6MHIztnfwg"), __D("68TexcDMw43mzN/M2cg"), __D("6d/MysLDje7BzNo"), __D("/tjdyN/F2MDMww"), __D("6cjM2cWN/tnI3Q"),
__D("/sXM38bAzMON5szfzNnI"), __D("6MHIztnfxM6N7sHM2g"), __D("6d/MysLDjfnMwcLD"), __D("/szDytjEw8iN7N/Z"), __D("6sLJxdjAzMM") }
loop(__D("y8zfwA"), function() return Flags.farm end, 0.1, function()
local lv = G.level()
if lv >= CFG.TargetLevel then say(__D("40DbyMGNzMHbwo3M2cTDysTJwo2F") .. lv .. __D("hA")) return end
if Flags.autosea then
if SEA == 1 and lv >= 700 then G.invokeCD(__D("3sjMnw"), { __D("+d/M28jB6d/I3t7fwt7M") }, 30)
elseif SEA == 2 and lv >= 1500 then G.invokeCD(__D("3sjMng"), { __D("+d/M28jB98LY") }, 30) end
end
local e = pickQuest()
if not e then say(__D("/sjAjdzYyN7Zjd3M38yNyN7ZyI3+yMyCw0DbyME")) return end
G.withLock(__D("y8zfwA"), function()
if questActive() and not questTitle():find(e.mob, 1, true) then G.invoke({ __D("7M/Mw8nCw/zYyN7Z") }) task.wait(0.4) end
if not questActive() then G.invoke({ __D("/tnM39n82Mje2Q"), e.quest, e.idx }) task.wait(0.6) end
local mob = G.enemy(function(m) return m.Name == e.mob end)
if not mob then
local sp = G.spawnFor(e.mob)
say(__D("5MPJwo3M2USN") .. e.mob)
if sp then G.hold(true) G.tpTo(sp.CFrame + Vector3.new(0, CFG.Hover + 8, 0)) end
task.wait(0.5)
return
end
say((__D("4duNiMmN0Y2I3g")):format(lv, e.mob))
G.equip()
G.attack(mob, { maxT = 40, keep = function() return Flags.farm end })
end)
end)
loop(__D("y8zfwMPIzN8"), function() return Flags.farm_near end, 0.2, function()
local m = G.nearestEnemy(CFG.NearRange)
if not m then say(__D("48jDxdjAjcTDxMDEysKN3cLfjd3I39nC")) return end
G.withLock(__D("w8jM3w"), function()
say(__D("7NnMzszDycKN") .. m.Name)
G.equip()
G.attack(m, { maxT = 40, keep = function() return Flags.farm_near end })
end)
end)
loop(__D("wMze2cjf1A"), function() return Flags.mastery end, 0.2, function()
local m = G.nearestEnemy(CFG.NearRange)
if not m then say(__D("4MzI3tnfxMyXjcPIw8XYwI3Ew8TAxMrCjd3C343dyN/Zwg")) return end
G.withLock(__D("wMze2cjf1A"), function()
say(__D("4MzI3tnfxMyNhQ") .. CFG.MasteryWeapon .. __D("hJeN") .. m.Name)
G.equip(nil, CFG.MasteryWeapon)
G.attack(m, { wt = CFG.MasteryWeapon, maxT = 40, keep = function() return Flags.mastery end })
end)
end)
local BOSSES = {
[1] = { __D("6sLfxMHBzI3mxMPK"), __D("78LPz9Q"), __D("9MjZxA"), __D("4MLPjeHIzMnI3w"), __D("+8TOyI3sycDE38zB"), __D("+szfycjD"), __D("7sXEyMuN+szfycjD"), __D("/trMww"),
__D("4MzKwMyN7MnAxN/MwQ"), __D("68TexcDMw43hwt/J"), __D("+tTe3cjf"), __D("+cXYw8nI343qwsk"), __D("7tTPwt/K"), __D("/szPyN+N6NXdyN/Z"), __D("6t/I1M/IzN/J") },
[2] = { __D("6cTMwMLDyQ"), __D("58jfyMDU"), __D("68zHxNnM"), __D("6cLDjf7azMM"), __D("/sDCxsiN7MnAxN/MwQ"), __D("7tjf3sjJje7M3dnMxMM"), __D("6czfxs/IzN/J"), __D("4t/JyN8"),
__D("7NrMxsjDyMmN5M7IjezJwMTfzME"), __D("+cTJyI3myMjdyN8") },
[3] = { __D("/tnCw8g"), __D("5N7BzMPJjejA3d/I3t4"), __D("5sTBwo3sycDE38zB"), __D("7szd2czEw43owcjdxczD2Q"), __D("78jM2NnEy9jBjf3E38zZyA"), __D("4cLDysDM"),
__D("7szGyI382MjIww"), __D("/sLYwY3/yMzdyN8"), __D("7szGyI3938TDzsg"), __D("6cLYysWN5sTDyg"), __D("38Td8sTDyd/M") },
}
G.BOSSES = BOSSES
local function bossModel(name)
local pred = G.named(name)
local m = G.enemy(pred)
if m then return m, true end
for _, c in ipairs(RS:GetChildren()) do
if c:IsA(__D("4MLJyME")) and pred(c) and c:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q")) then return c, false end
end
end
loop(__D("z8Le3g"), function() return Flags.farm_boss end, 0.5, function()
local bname = G.autoBoss or CFG.Boss
if bname == "" then say(__D("6N7OwsHFzI3YwI3Pwt7ejcPMjczPzI3vwt7e"), true) return end
local m, spawned = bossModel(bname)
if not m then say(bname .. __D("jcNOwo3I3tlMjcPI3tnIjd7I39vI3w")) return end
G.withLock(__D("z8Le3g"), function()
if not spawned then
say(__D("5MPJwo3M2USN") .. bname)
G.hold(true)
G.tpTo(m.HumanoidRootPart.CFrame + Vector3.new(0, 30, 0), 60)
return
end
say(__D("7NnMzszDycKN") .. m.Name)
G.equip()
G.attack(m, { maxT = 120, keep = function() return Flags.farm_boss end })
if G.isDead(m) then
Session.bosses += 1
alert(__D("78Le3o3JyN/fwtnMycKXjQ") .. bname)
end
end)
end)
local HUNT = {
{ flag = __D("xcLd8sTDyd/M"), label = __D("38Td8sTDyd/M"), find = function() return G.enemy(G.named(__D("38Td8sTDyd/M"))) end },
{ flag = __D("xcLd8sbM2duf"), label = __D("6cLYysWN5sTDyg"), find = function() return G.enemy(G.named(__D("6cLYysWN5sTDyg"))) end },
{ flag = __D("xcLd8sbM2duc"), label = __D("7szGyI3938TDzsg"), find = function() return G.enemy(G.named(__D("7szGyI3938TDzsg"))) end },
{ flag = __D("xcLd8snM38bPyMzfyQ"), label = __D("6czfxs/IzN/J"), find = function() return G.enemy(G.named(__D("6czfxs/IzN/J"))) end },
{ flag = __D("xcLd8t7C2MHfyMzdyN8"), label = __D("/sLYwY3/yMzdyN8"), find = function() return G.enemy(G.named(__D("/sLYwY3/yMzdyN8"))) end },
}
local function moonId()
local sky = Lighting:FindFirstChildOfClass(__D("/sbU"))
return sky and tostring(sky.MoonTextureId):match(__D("iMmG")) or __D("kg")
end
local FULLMOON_IDS = { __D("lJqdlJyZlJmenA") }
local function isFullMoon()
local id = moonId()
for _, f in ipairs(FULLMOON_IDS) do if id == f then return true end end
return false
end
loop(__D("xdjD2Q"), function()
return Flags.hop_indra or Flags.hop_katv2 or Flags.hop_katv1 or Flags.hop_darkbeard or Flags.hop_soulreaper
or Flags.hop_swords or Flags.hop_fullmoon
end, 3, function()
if os.clock() - State.joinT < CFG.HopGrace then say(__D("7szf38jKzMPJwo3eyN/byN+Dg4M")) return end
for _, h in ipairs(HUNT) do
if Flags[h.flag] then
local m = h.find()
if m then
G.withLock(__D("xdjD2Q"), function()
say(__D("7sxKzMPJwo0") .. h.label)
G.equip()
G.attack(m, { maxT = 120, keep = function() return Flags[h.flag] end })
if G.isDead(m) then
setFlag(h.flag, false)
Session.bosses += 1
alert(h.label .. __D("jcnI39/C2czJwg"))
end
end)
return
end
end
end
if Flags.hop_swords then
local d = G.findIn(workspace:FindFirstChild(__D("4/3u3g")), G.named(__D("/trC38mN6cjMwcjf")))
local dp = d and (d:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q")) or d.PrimaryPart)
if dp then
G.withLock(__D("xdjD2Q"), function()
say(__D("6cjMwcjfjcnIjcje3czJzN6NyMPOwsPZ38zJwg"))
if G.tpTo(dp.CFrame + Vector3.new(0, 3, 0), 60) then
for i = 1, 3 do G.invoke({ __D("4cjKyMPJzN/U/trC38npyMzByN8"), tostring(i) }) task.wait(0.5) end
setFlag(__D("xcLd8t7awt/J3g"), false)
alert(__D("6cjMwcjfjcnIjcje3czJzN6NwcjDyUzfxMzejdvE3sTZzMnC"))
end
end)
return
end
end
if Flags.hop_fullmoon and isFullMoon() then
say(__D("4fjsje7l6OTsjcPI3tnIjd7I39vI34w"))
setFlag(__D("xcLd8svYwcHAwsLD"), false)
alert(__D("4djMjc7FyMTMjcjDzsLD2d/MycyM"))
return
end
if not Lock then G.hop() end
end)
local MATERIALS = {
[__D("4t7ewt4")] = { __D("/8jPwt/Djf7GyMHI2cLD"), __D("4cTbxMPKjffCwM/EyA"), __D("6cjAwsPEzo3+wtjB"), __D("/cLeyN7eyMmN4NjAwNQ") },
[__D("6M7Zwt3BzN7AzA")] = { __D("/sXE3Y3pyM7GxczDyQ"), __D("/sXE3Y3ow8rEw8jI3w"), __D("/sXE3Y3+2cjazN/J"), __D("/sXE3Y3iy8vEzsjf") },
[__D("7szOzNg")] = { __D("7sXCzsLBzNnIje/M343vzNnZwcjf"), __D("7sLOwsyN+szf38TC3w"), __D("/trIyNmN+cXEyMs"), __D("7szDydSN/8jPyME") },
}
G.MATERIALS = MATERIALS
loop(__D("wMzZyN/EzME"), function() return Flags.material end, 0.3, function()
local names = MATERIALS[CFG.Material]
if not names then return end
local function match(m)
for _, n in ipairs(names) do if m.Name == n then return true end end
return false
end
local m = G.nearestEnemy(5000, match)
G.withLock(__D("wMzZyN/EzME"), function()
if m then
say(__D("68zfwMzDycKN") .. CFG.Material .. __D("l40") .. m.Name)
G.equip()
G.attack(m, { maxT = 40, keep = function() return Flags.material end })
return
end
for _, n in ipairs(names) do
local sp = G.spawnFor(n)
if sp then
say(__D("5MPJwo3M2USN") .. n)
G.hold(true)
G.tpTo(sp.CFrame + Vector3.new(0, CFG.Hover + 8, 0), 60)
return
end
end
say(CFG.Material .. __D("l43DTsKNzM7FyMSNwt6NxMPEwMTKwt6Nw8je2ciN/sjM"), true)
end)
end)
loop(__D("yMHE2cg"), function() return Flags.elite end, 1, function()
local function isElite(m)
for _, n in ipairs({ __D("6cTMz8HC"), __D("6cjMw8nfyA"), __D("+N/PzMM") }) do if m.Name:find(n, 1, true) then return true end end
return false
end
local m = G.enemy(isElite)
if m then
G.withLock(__D("yMHE2cg"), function()
say(__D("6MHE2ciXjQ") .. m.Name)
G.equip()
G.attack(m, { maxT = 120, keep = function() return Flags.elite end })
if G.isDead(m) then Session.bosses += 1 alert(__D("6MHE2ciNycjf38LZzMnCl40") .. m.Name) end
end)
return
end
G.invokeCD(__D("yMHE2cjc2Mje2Q"), { __D("6MHE2cjl2MPZyN8") }, 30)
say(__D("6MHE2ciN5djD2cjfl43d38LO2N/Mw8nC"))
if Flags.elite_hop and not Lock and os.clock() - State.joinT > CFG.HopGrace then G.hop() end
end)
local CollectionSvc = svc(__D("7sLBwcjO2cTCw/7I39vEzsg"))
local chests, chestScan, chestTaken = {}, -1e9, {}
local function chestPos(c)
if c:IsA(__D("78zeyP3M39k")) then return c.Position end
local ok, cf = pcall(function() return c:GetPivot() end)
return ok and cf.Position or nil
end
function G.scanChests()
local list, seen = {}, {}
local function add(d)
if seen[d] or not d.Parent then return end
if d:IsA(__D("78zeyP3M39k")) or d:IsA(__D("4MLJyME")) then seen[d] = true list[#list + 1] = d end
end
pcall(function() for _, d in ipairs(CollectionSvc:GetTagged(__D("8u7FyN7Z+czKysjJ"))) do add(d) end end)
local f = workspace:FindFirstChild(__D("7sXI3tngwsnIwd4"))
if f then for _, d in ipairs(f:GetChildren()) do add(d) end end
for _, d in ipairs(workspace:GetDescendants()) do
if (d:IsA(__D("78zeyP3M39k")) or d:IsA(__D("4MLJyME"))) and d.Name:match(__D("8+7FyN7ZiMmHiQ")) then add(d) end
end
chests, chestScan = list, os.clock()
end
function G.chestList()
if os.clock() - chestScan > (#chests == 0 and 4 or 15) then G.scanChests() end
return chests
end
function G.pickChest()
local r = G.root()
if not r then return nil end
local best, bd
for _, c in ipairs(G.chestList()) do
local pos = c.Parent and chestPos(c)
local recent = chestTaken[c] and os.clock() - chestTaken[c] < 25
local hidden = c:IsA(__D("78zeyP3M39k")) and c.Transparency >= 1
if pos and not recent and not hidden then
local d = (pos - r.Position).Magnitude
if not bd or d < bd then best, bd = c, d end
end
end
return best
end
loop(__D("zsXI3tk"), function() return Flags.chest end, 0.3, function()
local best = G.pickChest()
if not best then say(__D("48jDxdjAjc/MV43OzN/fyMrMycKN3cLfjd3I39nCjYXCjcfCysKN3l6Nzszf38jKzI3PzFfejd3fXtXEwMLehA")) return end
G.withLock(__D("zsXI3tk"), function()
say(__D("/cjKzMPJwo3PzFc"))
chestTaken[best] = os.clock()
local pos = chestPos(best)
local nc = G.noclipConn()
G.hold(true)
G.tpTo(CFrame.new(pos + Vector3.new(0, 3, 0)), 90)
local part = best:IsA(__D("78zeyP3M39k")) and best or best.PrimaryPart or best:FindFirstChildWhichIsA(__D("78zeyP3M39k"), true)
for _ = 1, 3 do
local rr = G.root()
if not rr or not part or not part.Parent then break end
rr.CFrame = CFrame.new(part.Position + Vector3.new(0, 2, 0))
pcall(function() firetouchinterest(rr, part, 0) firetouchinterest(rr, part, 1) end)
task.wait(0.25)
end
G.hold(false)
nc:Disconnect()
end)
end)
local function fruitOnGround()
for _, o in ipairs(workspace:GetChildren()) do
if o:IsA(__D("+cLCwQ")) and o.Name:find(__D("69/YxNk")) and o:FindFirstChild(__D("5czDycHI")) then return o end
end
end
G.fruitOnGround = fruitOnGround
loop(__D("y9/YxNne"), function() return Flags.fruits or Flags.fruit_hunt end, 2, function()
local fruit = fruitOnGround()
if not fruit then return end
G.withLock(__D("y9/YxNk"), function()
say(__D("/cjKzMPJwo0") .. fruit.Name)
G.hold(false)
if not G.tpTo(fruit.Handle.CFrame, 40) then return end
pcall(function() firetouchinterest(G.root(), fruit.Handle, 0) firetouchinterest(G.root(), fruit.Handle, 1) end)
task.wait(0.6)
local bp = lp:FindFirstChildOfClass(__D("78zOxt3MzsY"))
local t = (bp and bp:FindFirstChild(fruit.Name)) or (lp.Character and lp.Character:FindFirstChild(fruit.Name))
if t then
G.invoke({ __D("/tnC38jr39jE2Q"), t:GetAttribute(__D("4t/EysTDzMHjzMDI")) or fruit.Name, t })
Session.fruits += 1
alert(__D("69/Y2cyNytjM38nMycyXjQ") .. fruit.Name)
end
end)
end)
loop(__D("y9/YxNnF2MPZ"), function() return Flags.fruit_hunt end, 4, function()
if os.clock() - State.joinT < CFG.HopGrace then return end
if fruitOnGround() then say(__D("69/Y2cyNw8KNwMzdzIw")) return end
if not Lock then say(__D("/sjAjcvf2NnMjczc2MSXjdnfws7Mw8nCjcnIjd7I39vI3w")) G.hop() end
end)
local FRUIT_NAMES = { __D("/NjMwdzYyN8"), __D("/8LOxsjZ"), __D("/t3Eww"), __D("78HMycg"), __D("/t3fxMPK"), __D("78LAzw"), __D("/sDCxsg"), __D("/t3Exsg"), __D("68HMwMg"), __D("5M7I"), __D("/szDyQ"), __D("6czfxg"),
__D("6MzKwcg"), __D("6cTMwMLDyQ"), __D("4cTKxdk"), __D("/9jPz8jf"), __D("6sXC3tk"), __D("4MzKwMw") }
G.FRUIT_NAMES = FRUIT_NAMES
local function readFruitStock()
local list, seen = {}, {}
local function take(r)
if type(r) ~= __D("2czPwcg") then return end
for _, f in pairs(r) do
if type(f) == __D("2czPwcg") and f.Name and not seen[f.Name] then
seen[f.Name] = true
list[#list + 1] = f
end
end
end
take(G.callRemote({ __D("6sjZ69/YxNne"), false }))
take(G.callRemote({ __D("6sjZ69/YxNne"), true }))
if #list == 0 then take(G.callRemote({ __D("6sjZ69/YxNne") })) end
return list
end
local shopFail = {}
function G.shopPass(ignoreFail)
local list = readFruitStock()
if #list == 0 then say(__D("4cLHzJeNwo3HwsrCjcNOwo3JyNvCwdvI2I3Cjcje2cLc2MiNhdnIw9nIjcnIjcPC28KNyMCNzMHK2MPejd7IytjDycLehA"), true) return end
local anyWanted = false
for _, f in ipairs(list) do
if f.OnSale and (ignoreFail or os.clock() > (shopFail[f.Name] or 0)) then
local want = CFG.ShopFruit == __D("/NjMwdzYyN8") or tostring(f.Name):lower():find(CFG.ShopFruit:lower(), 1, true)
if want then
anyWanted = true
local price = tonumber(f.Price) or 0
local before = G.beli() or 0
if price > 0 and before < price then
say((__D("4cLHzJeN3sjAje/IwcSN3czfzI2I3o2FiMmE")):format(tostring(f.Name), price))
else
G.callRemote({ __D("/djfzsXM3sj/zNrr39jE2Q"), f.Name })
task.wait(0.6)
local after = G.beli() or before
if after < before then
alert(__D("69/Y2cyNycyNwcLHzI3OwsDd38zJzJeN") .. tostring(f.Name))
say(__D("7sLA3d/C2I0") .. tostring(f.Name))
else
shopFail[f.Name] = os.clock() + 600
say(__D("4cLHzJeN") .. tostring(f.Name) .. __D("jcNOwo3LwsSNzsLA3d/MycyNhd3CyciN3sjfjcyNwcLHzI3JzI3gxN/MysjAhA"), true)
end
end
end
end
end
if not anyWanted then say(__D("4cLHzJeNzI3L39jZzI3JyN7Ix8zJzI3DTsKNyN7ZTI1NjdvIw8nMjczKwt/M")) end
end
loop(__D("3sXC3cvf2MTZ"), function() return Flags.shopfruit end, 15, function() G.shopPass() end)
loop(__D("38zDycvf2MTZ"), function() return Flags.randfruit end, 30, function() G.invokeCD(__D("zsLY3sTD"), { __D("7sLY3sTD"), __D("79jU") }, 60) end)
loop(__D("z9jewg"), function() return Flags.autobuso end, 3, function()
local c = lp.Character
if c and not c:FindFirstChild(__D("5cze79jewg")) then G.invokeCD(__D("z9jewvLCww"), { __D("79jewg") }, 8) end
end)
loop(__D("3sbEwcHe"), function() return Flags.skill_z or Flags.skill_x or Flags.skill_c or Flags.skill_v or Flags.skill_f end, 0.4, function()
G.pressSkills()
end)
loop(__D("zNjZwszZ2czOxg"), function() return Flags.autoattack end, 0.1, function()
if Lock then return end
local r = G.root()
if not r or not G.alive() then return end
if #G.nearbyTargets(r.Position, CFG.AttackRange) == 0 then return end
G.equip()
G.attackOnce()
end)
G.STATS = {
{ key = __D("4MjByMg"), label = __D("/sLOwo2F4MjByMiE") }, { key = __D("6cjLyMPeyA"), label = __D("6cjLyN7M") }, { key = __D("/trC38k"), label = __D("6N7dzMnM") },
{ key = __D("6cjAwsON69/YxNk"), label = __D("69/Y2cw") }, { key = __D("6tjD"), label = __D("7N/AzI2F6tjDhA") },
}
function G.freePoints() return dataValue(__D("/cLEw9ne")) or 0 end
function G.statLevel(key)
local ok, v = pcall(function() return lp.Data.Stats[key].Level.Value end)
return ok and tonumber(v) or nil
end
function G.addPoints(key, n)
n = math.floor(n)
if n <= 0 then return false end
return (G.invoke({ __D("7MnJ/cLEw9k"), key, n }))
end
local STAT_CAP = 2600
local AUTO_STATS = { __D("4MjByMg"), __D("6cjLyMPeyA"), __D("/trC38k"), __D("6cjAwsON69/YxNk") }
function G.applyPoints()
local free = G.freePoints()
if free <= 0 then return 0 end
local used, refused = 0, false
local function give(key, n)
n = math.min(math.floor(n), free)
if n <= 0 then return end
local before = G.freePoints()
G.addPoints(key, n)
task.wait(0.4)
local got = before - G.freePoints()
if got > 0 then
used += got
free -= got
else
refused = true
end
end
local anyGoal = false
for _, st in ipairs(G.STATS) do if (CFG.Points[st.key] or 0) > 0 then anyGoal = true end end
if anyGoal then
for _, st in ipairs(G.STATS) do
local goal = math.min(CFG.Points[st.key] or 0, STAT_CAP)
if goal > 0 and free > 0 then
local cur = G.statLevel(st.key)
give(st.key, cur and (goal - cur) or goal)
end
end
else
local open = {}
for _, key in ipairs(AUTO_STATS) do
local cur = G.statLevel(key)
if not cur or cur < STAT_CAP then open[#open + 1] = key end
end
local each = #open > 0 and math.floor(free / #open) or 0
if each < 1 and #open > 0 then each = free end
for i, key in ipairs(open) do
if free > 0 then give(key, i == 1 and (each + free % #open) or each) end
end
end
if refused and used == 0 then say(__D("/cLD2cLel43CjcfCysKNw07CjczOyMTZwtiNzI3JxN7Z38TP2MRKTsI"), true) end
return used
end
loop(__D("3cLEw9ne"), function() return Flags.autopoints end, 5, function()
local used = G.applyPoints()
if used > 0 then say((__D("/cLD2cLel42GiMmNycTe2d/Ez9hAycLe")):format(used)) end
end)
loop(__D("38zOyA"), function() return Flags.race_upg or Flags.race_v4 end, 6, function()
if Flags.race_upg then
G.invokeCD(__D("38zOyM7FyM7G"), { __D("+N3K38zJyP/Mzsg"), __D("7sXIzsY") }, 30)
G.invokeCD(__D("38zOyM/Y1A"), { __D("+N3K38zJyP/Mzsg"), __D("79jU") }, 30)
end
if Flags.race_v4 then
if isFullMoon() then
say(__D("4djMjc7FyMTMl43M28zDSszDycKN+5k"))
G.invokeCD(__D("25k"), { __D("/8zOyPuZ/d/Cyt/I3t4"), __D("7sXIzsY") }, 10)
G.invokeCD(__D("25nZ"), { __D("/8zOyPuZ/d/Cyt/I3t4"), __D("+cjByN3C39k") }, 10)
G.invokeCD(__D("25nP"), { __D("/8zOyPuZ/d/Cyt/I3t4"), __D("78jKxMM") }, 10)
G.invokeCD(__D("25nO"), { __D("/8zOyPuZ/d/Cyt/I3t4"), __D("7sLD2cTD2Mg") }, 10)
elseif not Lock and os.clock() - State.joinT > CFG.HopGrace then
say(__D("+5mXjd3fws7Y38zDycKNwdjMjc7FyMTM"))
G.hop()
end
end
end)
G.ITEM_SEA = { ttk = 2, cdk_good = 3, cdk_evil = 3, skull = 3, sanguine = 3 }
local SEA_REMOTE = { [1] = __D("+d/M28jB4MzEww"), [2] = __D("+d/M28jB6d/I3t7fwt7M"), [3] = __D("+d/M28jB98LY") }
local SEA_LEVEL = { [1] = 1, [2] = 700, [3] = 1500 }
local TRAVEL_FILE = __D("48jV2N7l2M/y2d/M28jBg8fewsM")
local function travelAge()
if not canFS or not isfile(TRAVEL_FILE) then return 1e9 end
local ok, d = pcall(function() return Http:JSONDecode(readfile(TRAVEL_FILE)) end)
if ok and type(d) == __D("2czPwcg") and tonumber(d.t) then return os.time() - d.t end
return 1e9
end
function G.goSea(n)
if SEA == n then return true end
if G.level() < SEA_LEVEL[n] then
say((__D("/NjI3tmNyciNxNnIwJeN3d/IzsTezI3JyI3DQNvIwY2IyY3dzN/MjcKN/sjMjYjJ")):format(SEA_LEVEL[n], n), true)
return false
end
if travelAge() < 300 then
say(__D("/NjI3tmNyciNxNnIwJeNyN7dyN/Mw8nCjczD2cjejcnIjdnfws7M343JyI3+yMyNyciNw8Lbwg"))
return false
end
say((__D("/NjI3tmNyciNxNnIwJeNxMPJwo3dzN/MjcKN/sjMjYjJ")):format(n))
save()
if canFS then pcall(function() writefile(TRAVEL_FILE, Http:JSONEncode({ t = os.time(), to = n })) end) end
G.callRemote({ SEA_REMOTE[n] })
return false
end
function G.findNPC(name)
local root = workspace:FindFirstChild(__D("4/3u3g"))
return root and root:FindFirstChild(name) or nil
end
local RECIPES = {
skull = {
{ item = __D("78LDyN4"), n = 500, sea = 3, mobs = MATERIALS[__D("4t7ewt4")] },
{ item = __D("6M7Zwt3BzN7A"), n = 250, sea = 2, mobs = MATERIALS[__D("6M7Zwt3BzN7AzA")] },
{ item = __D("6czfxo3r38zKwMjD2Q"), n = 1, manual = __D("z8Le3o3pzN/Gz8jM38mBjf7IzI2f") },
{ item = __D("69/MysDIw9ne"), n = 5000, cur = __D("y9/Myg"), manual = __D("y8xKzI3/zMTJ3g") },
},
sanguine = {
{ item = __D("+8zA3cTfyI3rzMPK"), n = 20, sea = 2, mobs = { __D("+8zA3cTfyA") } },
{ item = __D("6cjAwsPEzo36xN7d"), n = 20, sea = 3, mobs = { __D("6cjAwsPEzo3+wtjB") } },
{ item = __D("4cjbxMzZxczDjeXIzN/Z"), n = 1, sea = 3, hunt = __D("z8jM3tnywcjbxA") },
{ item = __D("6czfxo3r38zKwMjD2Q"), n = 2, manual = __D("z8Le3o3pzN/Gz8jM38mBjf7IzI2f") },
{ item = __D("69/MysDIw9ne"), n = 5000, cur = __D("y9/Myg"), manual = __D("y8xKzI3/zMTJ3g") },
{ item = __D("78jBxA"), n = 5000000, cur = __D("z8jBxA"), manual = __D("x9jD2ciN78jBxA") },
},
}
local ITEMS = {
{ flag = __D("2dnG"), label = __D("+fnm"), args = { __D("4NTe2cjfxMLY3uDMww"), __D("7t/My9k") }, npc = __D("4NTe2cjfxMLY3o3gzMM") },
{ flag = __D("zsnG8srCwsk"), label = __D("7unmjerCwsk"), args = { __D("7unm/NjI3tk"), __D("/d/Cyt/I3t4"), __D("6sLCyQ") } },
{ flag = __D("zsnG8sjbxME"), label = __D("7unmjejbxME"), args = { __D("7unm/NjI3tk"), __D("/d/Cyt/I3t4"), __D("6NvEwQ") } },
{ flag = __D("3sbYwcE"), label = __D("/sbYwcGN6tjE2czf"), args = { __D("yt/M28je2cLDyOjbyMPZ"), 2 }, recipe = RECIPES.skull },
{ flag = __D("3szDytjEw8g"), label = __D("/szDytjEw8iN7N/Z"), args = { __D("79jU/szDytjEw8js39k") }, recipe = RECIPES.sanguine },
}
local invCache, invAt = nil, -1e9
function G.invCount(name)
if name == __D("78LDyN4") then
local r = G.callRemote({ __D("78LDyN4"), __D("7sXIzsY") })
if type(r) == __D("w9jAz8jf") then return r end
end
if os.clock() - invAt > 15 then
local inv = G.callRemote({ __D("ysjZ5MPbyMPZwt/U") })
if type(inv) == __D("2czPwcg") then invCache, invAt = inv, os.clock() end
end
if not invCache then return nil end
local want = name:lower()
for _, e in pairs(invCache) do
if type(e) == __D("2czPwcg") and tostring(e.Name or ""):lower() == want then
return tonumber(e.Count or e.Amount or e.count) or 1
end
end
return 0
end
function G.farmMobs(names, keep)
local function match(m)
for _, n in ipairs(names) do if m.Name == n then return true end end
return false
end
local m = G.nearestEnemy(5000, match)
G.withLock(__D("xNnIwMvM38A"), function()
if m then
G.equip()
G.attack(m, { maxT = 40, keep = keep })
return
end
for _, n in ipairs(names) do
local sp = G.spawnFor(n)
if sp then
G.hold(true)
G.tpTo(sp.CFrame + Vector3.new(0, CFG.Hover + 8, 0), 60)
return
end
end
say(__D("407CjczOxcjEjcLejcTDxMDEysLejcnCjcDM2cjfxMzBjcPI3tnIjf7IzA"), true)
end)
end
local matStart = {}
local function materialsReady(it)
for _, req in ipairs(it.recipe) do
local key = it.flag .. req.item
matStart[key] = matStart[key] or os.clock()
local have
if req.cur == __D("y9/Myg") then have = G.frags()
elseif req.cur == __D("z8jBxA") then have = G.beli()
else have = G.invCount(req.item) end
if have == nil and not req.manual and os.clock() - matStart[key] > 600 then have = req.n end
have = have or 0
if have < req.n then
local falta = req.n - have
if req.manual then
say((__D("iN6XjcvMwdnMwI2IyY2I3o2FiN6E")):format(it.label, falta, req.item, req.manual), true)
elseif Flags.auto_all then
say((__D("iN6XjcvMwdnMwI2IyY2I3o2FycjewcTK2MiNwo3AwsnCjczY2cLATNnEzsKN3czfzI3LzN/AzN+E")):format(it.label, falta, req.item))
elseif req.sea and req.sea ~= SEA then
G.goSea(req.sea)
elseif req.hunt then
say((__D("iN6XjcvMwdnMjYjegY3OzErMw8nC")):format(it.label, req.item))
if not Flags[req.hunt] then setFlag(req.hunt, true) end
elseif req.mobs then
say((__D("iN6XjcvMwdnMwI2IyY2I3oGNy8zfwMzDycI")):format(it.label, falta, req.item))
G.farmMobs(req.mobs, function() return Flags[it.flag] end)
end
return false
end
end
return true
end
function G.fmt(v, depth)
depth = depth or 0
if type(v) == __D("2czPwcg") then
if depth >= 3 then return __D("1oODg9A") end
local parts, n = {}, 0
for k, x in pairs(v) do
n += 1
if n > 12 then parts[#parts + 1] = __D("g4OD") break end
parts[#parts + 1] = tostring(k) .. __D("kA") .. G.fmt(x, depth + 1)
end
return __D("1g") .. table.concat(parts, __D("gY0")) .. __D("0A")
end
return tostring(v)
end
local itemLogged = {}
local function itemSay(it, res)
local txt = G.fmt(res)
if not itemLogged[it.flag] and type(res) == __D("2czPwcg") and setclipboard then
itemLogged[it.flag] = true
pcall(setclipboard, it.label .. __D("jZCTjQ") .. txt)
end
say(it.label .. __D("l43fyN7dwt7ZzI0") .. txt:sub(1, 110))
end
local itemCD = {}
loop(__D("xNnIwN4"), function() return Flags.cdk_good or Flags.cdk_evil or Flags.skull or Flags.sanguine or Flags.ttk end, 1, function()
local otherSea
local didAny = false
for _, it in ipairs(ITEMS) do
if Flags[it.flag] then
local need = G.ITEM_SEA[it.flag]
if it.recipe and not Flags.auto_all then didAny = true end
if need ~= SEA and not it.recipe then
otherSea = otherSea or need
elseif it.recipe and not materialsReady(it) then
didAny = true
elseif need ~= SEA then
otherSea = otherSea or need
elseif os.clock() - (itemCD[it.flag] or -1e9) >= 20 then
itemCD[it.flag] = os.clock()
didAny = true
if it.npc then
local npc = G.findNPC(it.npc)
if not npc then
say(it.label .. __D("l40") .. it.npc .. __D("jcNOwo3I3tlMjcPI3tnIjd7I39vI3w"), true)
else
local cf, r = G.pivotOf(npc), G.root()
if cf and r and (r.Position - cf.Position).Magnitude > 25 then
say(it.label .. __D("l43Ew8nCjczZRI0") .. it.npc)
G.withLock(__D("xNnIwNzYyN7Z"), function()
G.hold(true)
G.tpTo(cf * CFrame.new(0, 0, 5), 90)
G.hold(false)
end)
end
local res = G.callRemote(it.args)
itemSay(it, res)
end
else
local res = G.callRemote(it.args)
itemSay(it, res)
end
end
end
end
if otherSea and not didAny and not Flags.auto_all then
local here = false
for _, it in ipairs(ITEMS) do if Flags[it.flag] and G.ITEM_SEA[it.flag] == SEA then here = true end end
if not here then G.goSea(otherSea) end
end
end)
function G.redeem(code)
code = (tostring(code or ""):gsub(__D("iN6G"), ""))
if code == "" then return false, __D("6cTKxNnIjcKNzl7JxMrC") end
local rem = Remotes and Remotes:FindFirstChild(__D("/8jJyMjA"))
if not rem then return false, __D("/8jAwtnIjcnIjc5eycTKwt6Nw07CjcjDzsLD2d/MycI") end
local ok, res = pcall(function() return rem:InvokeServer(code) end)
return ok, ok and tostring(res) or __D("6N/fwo3Mwo3Iw9vEzN8")
end
function G.redeemAll()
local n = 0
for code in tostring(CFG.Codes):gmatch(__D("9vOBiN7whg")) do
G.redeem(code)
n += 1
task.wait(1)
end
return n
end
loop(__D("38zEyQ"), function() return Flags.raid end, 1, function()
local inRaid = false
pcall(function() inRaid = lp.PlayerGui.Main.Timer.Visible == true end)
if inRaid then
local m = G.nearestEnemy(2500)
if not m then say(__D("/8zEyZeNzMrYzN/JzMPJwo3Ew8TAxMrC3g")) return end
G.withLock(__D("38zEyQ"), function()
say(__D("/8zEyZeN") .. m.Name)
G.equip()
G.attack(m, { maxT = 30, keep = function() return Flags.raid end })
end)
return
end
if G.invokeCD(__D("38zEyc7FxN0"), { __D("/8zEyd7j3c4"), __D("/sjByM7Z"), CFG.RaidChip }, 25) then say(__D("/8zEyZeNzsXE3Y0") .. CFG.RaidChip .. __D("jd7IwcjOxMLDzMnC")) end
say(__D("/8zEyZeNxMPEzsTIjd3IwcKNz8LZTsKNycKNwMzdzJaNyNiNzNnMzsKN2djJwo3c2MzDycKNzsLAyErM3w"))
end)
local ISLANDS = {
{ key = __D("xsTZ3tjDyA"), label = __D("5MHFzI3mxNne2MPI"), match = { __D("xsTZ3tjDyA") } },
{ key = __D("3d/IxcTe2cLfxM4"), label = __D("5MHFzI3930SA5cTe2V7fxM7M"), match = { __D("3d/IxcTe2cLfxM4") } },
{ key = __D("wMTfzMrI"), label = __D("5MHFzI3JzI3gxN/MysjA"), match = { __D("wMTfzMrI"), __D("wNTe2cTO") } },
{ key = __D("y9/C18jD"), label = __D("6cTAyMPeTsKN7sLDysjBzMnM"), match = { __D("y9/C18jDjcnEwMjD3sTCww"), __D("y9/C18jDycTAyMPexMLD") } },
}
G.ISLANDS = ISLANDS
function G.findIsland(def)
local wo = workspace:FindFirstChild(__D("8vrC38HJ4t/EysTD"))
for _, pool in ipairs({ workspace:FindFirstChild(__D("4Mzd")), wo and wo:FindFirstChild(__D("4cLOzNnEwsPe")) }) do
if pool then
for _, c in ipairs(pool:GetChildren()) do
local n = c.Name:lower()
for _, m in ipairs(def.match) do
if n:find(m, 1, true) then return c end
end
end
end
end
end
function G.pivotOf(o)
if o:IsA(__D("78zeyP3M39k")) then return o.CFrame end
local ok, cf = pcall(function() return o:GetPivot() end)
return ok and cf or nil
end
local DIRS = { Norte = Vector3.new(0, 0, -1), Sul = Vector3.new(0, 0, 1), Leste = Vector3.new(1, 0, 0), Oeste = Vector3.new(-1, 0, 0) }
local function normBoat(n) return (tostring(n):gsub(__D("iN6G"), "")) end
local function myBoat()
local b = workspace:FindFirstChild(__D("78LM2d4"))
if not b then return nil end
for _, m in ipairs(b:GetChildren()) do
local o = m:FindFirstChild(__D("4trDyN8"))
if o and (o.Value == lp or o.Value == lp.Name) then return m end
end
end
local function boatNearMe(range)
local b, r = workspace:FindFirstChild(__D("78LM2d4")), G.root()
if not b or not r then return nil end
for _, m in ipairs(b:GetChildren()) do
local ok, cf = pcall(function() return m:GetPivot() end)
if ok and (cf.Position - r.Position).Magnitude <= range then return m end
end
end
local function findBoatDealer()
for _, root in ipairs({ workspace:FindFirstChild(__D("4/3u3g")), RS:FindFirstChild(__D("4/3u3g")) }) do
if root then
for _, n in ipairs(root:GetChildren()) do
local nm = n.Name:lower()
if nm:find(__D("z8LM2Y3JyMzByN8"), 1, true) or nm:find(__D("wdjV2N/Ujc/CzNk"), 1, true) then return n end
end
end
end
end
local function landParams()
local p = RaycastParams.new()
p.FilterType = Enum.RaycastFilterType.Exclude
local ex = {}
if lp.Character then ex[#ex + 1] = lp.Character end
local boats = workspace:FindFirstChild(__D("78LM2d4"))
if boats then ex[#ex + 1] = boats end
p.FilterDescendantsInstances = ex
p.IgnoreWater = false
return p
end
function G.islandLanding(isl)
local cf, size
if isl:IsA(__D("4MLJyME")) then
local ok, c, sz = pcall(function() return isl:GetBoundingBox() end)
if ok then cf, size = c, sz end
end
if not cf then
cf = G.pivotOf(isl)
size = isl:IsA(__D("78zeyP3M39k")) and isl.Size or Vector3.new(60, 60, 60)
end
if not cf then return nil end
local top = cf.Position.Y + size.Y / 2
local origin = Vector3.new(cf.Position.X, top + 150, cf.Position.Z)
local res = workspace:Raycast(origin, Vector3.new(0, -(size.Y + 1000), 0), landParams())
if res then return CFrame.new(res.Position + Vector3.new(0, 6, 0)) end
return CFrame.new(cf.Position.X, top + 10, cf.Position.Z)
end
function G.goIsland(isl)
local cf = G.islandLanding(isl)
if not cf then return false end
return G.manualTp(cf, 120)
end
function G.findMirageGear(isl)
local map = workspace:FindFirstChild(__D("4Mzd"))
local pools = { isl, map and map:FindFirstChild(__D("4NTe2cTO5N7BzMPJ")) }
for _, root in ipairs(pools) do
if root then
for _, d in ipairs(root:GetDescendants()) do
if d:IsA(__D("78zeyP3M39k")) and d.Name:lower():find(__D("ysjM3w"), 1, true) then return d end
end
for _, d in ipairs(root:GetChildren()) do
if d:IsA(__D("4Mjexf3M39k")) and d.Material == Enum.Material.Neon then return d end
end
end
end
end
function G.findMirageDealer(isl, deep)
local function isDealer(n)
if not (n:IsA(__D("4MLJyME")) or n:IsA(__D("78zeyP3M39k"))) then return false end
local nm = n.Name:lower()
local hum = n:IsA(__D("4MLJyME")) and n:FindFirstChildOfClass(__D("5djAzMPCxMk"))
if hum and hum.DisplayName ~= "" then nm = nm .. __D("0Q") .. hum.DisplayName:lower() end
if nm:find(__D("zMnbzMPOyMk"), 1, true) and (nm:find(__D("ycjMwcjf"), 1, true) or nm:find(__D("y9/YxNk"), 1, true)) then return true end
if nm:find(__D("wMTfzMrI"), 1, true) and (nm:find(__D("ycjMwcjf"), 1, true) or nm:find(__D("y9/YxNk"), 1, true) or nm:find(__D("3sXC3Q"), 1, true)) then return true end
return false
end
local map = workspace:FindFirstChild(__D("4Mzd"))
local roots = { workspace:FindFirstChild(__D("4/3u3g")), isl, map and map:FindFirstChild(__D("4NTe2cTO5N7BzMPJ")) }
if deep then roots[#roots + 1] = workspace end
for _, root in ipairs(roots) do
if root then
for _, n in ipairs(root:GetDescendants()) do
if isDealer(n) and n:IsDescendantOf(workspace) then return n end
end
end
end
end
function G.waitMirageDealer(isl, timeout)
local t0, tries = os.clock(), 0
while running() and os.clock() - t0 < timeout do
tries = tries + 1
local npc = G.findMirageDealer(isl, tries % 5 == 0)
if npc then
local cf = G.pivotOf(npc)
if cf and cf.Position.Magnitude > 50 then return npc, cf end
end
if not (isl and isl.Parent) then return nil end
local cf, size = G.pivotOf(isl), Vector3.new(400, 100, 400)
if isl:IsA(__D("4MLJyME")) then
local ok, c, sz = pcall(function() return isl:GetBoundingBox() end)
if ok then cf, size = c, sz end
end
if cf then
local c = cf.Position
for _, off in ipairs({ Vector3.new(0, 0, 0), Vector3.new(size.X / 3, 0, 0), Vector3.new(-size.X / 3, 0, 0), Vector3.new(0, 0, size.Z / 3), Vector3.new(0, 0, -size.Z / 3) }) do
pcall(function() lp:RequestStreamAroundAsync(c + off, 1) end)
end
end
task.wait(1)
end
end
function G.dumpMirageNpcs(isl)
local found, seen = {}, {}
local map = workspace:FindFirstChild(__D("4Mzd"))
local roots = { workspace:FindFirstChild(__D("4/3u3g")), isl, map and map:FindFirstChild(__D("4NTe2cTO5N7BzMPJ")) }
for _, root in ipairs(roots) do
if root then
for _, n in ipairs(root:GetDescendants()) do
if n:IsA(__D("4MLJyME")) and not seen[n.Name] then
local nm = n.Name:lower()
if nm:find(__D("ycjMwcjf"), 1, true) or nm:find(__D("y9/YxNk"), 1, true) or nm:find(__D("wMjfzsXMw9k"), 1, true) or nm:find(__D("3sXC3Q"), 1, true) or nm:find(__D("zMnbzMPOyMk"), 1, true) then
seen[n.Name] = true
found[#found + 1] = n:GetFullName()
end
end
end
end
end
warn(__D("9uPo9Y3l2M/wjc7Mw8nEyczZwt6NzI3byMPJyMnC342F") .. #found .. __D("hJc"))
for i = 1, math.min(#found, 20) do warn(__D("jY0") .. found[i]) end
if #found > 0 then say(__D("4MTfzMrIwJeNzszDycTJzNnC3o3Dwo3OwsPewsHIjYXrlISXjQ") .. tostring(found[1]):sub(-40), true) end
end
function G.mirageRoutine(isl)
if G.mirageBusy then return end
G.mirageBusy = true
local ok, err = pcall(function()
if Flags.mirage_gear then
local gear = G.findMirageGear(isl)
if gear then
say(__D("4MTfzMrIwJeNxMPJwo3M2USNzI3Iw8rfyMPMysjA"))
G.manualTp(CFrame.new(gear.Position + Vector3.new(0, 4, 0)), 90)
local r = G.root()
if r and gear.Parent then
pcall(function() firetouchinterest(r, gear, 0) firetouchinterest(r, gear, 1) end)
end
alert(__D("4MTfzMrIwJeNzsXIytjIxI3DzI3Iw8rfyMPMysjA"))
else
say(__D("4MTfzMrIwJeNyMPK38jDzMrIwI3DTsKNyMPOwsPZ38zJzI2FyMHMjd5ejczdzN/IzsiN3czfzI3c2MjAjczEw8nMjcNOwo3dyMrC2IQ"), true)
end
end
if Flags.mirage_shop then
say(__D("4MTfzMrIwJeN3d/CztjfzMPJwo3CjdvIw8nIycLfjcnIjcvf2NnM3g"))
local npc, cf = G.waitMirageDealer(isl, 30)
if npc and cf then
say(__D("4MTfzMrIwJeN28jDycjJwt+NzM7FzMnCgY3Ew8nCjczZRI3Iwcg"))
local arrived = G.manualTp(cf * CFrame.new(0, 2, 5), 90)
task.wait(1)
local r = G.root()
local np = G.pivotOf(npc)
if r and np and (r.Position - np.Position).Magnitude > 40 then
say(__D("4MTfzMrIwJeNzMTDycyNwcLDysiBjdnIw9nMw8nCjcnIjcPC28I"))
arrived = G.manualTp(np * CFrame.new(0, 2, 5), 90)
task.wait(1)
end
if not arrived then say(__D("4MTfzMrIwJeNwo3ZyMHI3cLf2ciNw07Cjc7Cw8vE38DC2I3OxcjKzMnMgY3ZyMPZzMPJwo3OwsDd38zfjcDI3sDCjcze3sTA"), true) end
G.shopPass(true)
else
say(__D("4MTfzMrIwJeN28jDycjJwt+Nw07CjcjDzsLD2d/MycKBjdnIw9nMw8nCjc7CwN3fzN+NycTfyNnC"), true)
G.dumpMirageNpcs(isl)
G.shopPass(true)
end
end
end)
if not ok then
warn(__D("9uPo9Y3l2M/wjcjf38KNw8yN38LZxMPMjcnMjeDE38zKyMCXjQ") .. tostring(err))
say(__D("4MTfzMrIwJeNyN/fwpeN") .. tostring(err):sub(1, 60), true)
end
G.mirageBusy = false
end
local sailed, lastBuy, lastSailT = 0, -1e9, os.clock()
local sailVec, sailName
local announced = {}
loop(__D("xN7BzMPJ2szZzsU"), function() return true end, 4, function()
for _, def in ipairs(ISLANDS) do
local isl = G.findIsland(def)
if isl and not announced[def.key] then
announced[def.key] = true
if Flags[__D("2szZzsXy") .. def.key] or Flags[__D("xdjD2fI") .. def.key] then alert(def.label .. __D("jczdzN/IzsjYjcPI3tnIjd7I39vI34w")) end
if Flags.isl_tp and Flags[__D("2szZzsXy") .. def.key] and not Flags[__D("xdjD2fI") .. def.key] then
task.spawn(function() G.goIsland(isl) G.islandArrival(def.key, isl, false) end)
end
elseif not isl then
announced[def.key] = nil
end
end
end)
local mirageDone = false
loop(__D("wMTfzMrIzNjZwg"), function() return Flags.mirage_shop or Flags.mirage_gear end, 3, function()
if SEA ~= 3 then say(__D("4MTfzMrIwJeN3l6NyNXE3tnIjcPCjf7IzI2e"), true) return end
local isl = G.findIsland(ISLANDS[3])
if not isl then
mirageDone = false
say(__D("4MTfzMrIwJeNzMrYzN/JzMPJwo3MjcTBxcyNzN3M38jOyN+Nw8je2ciN3sjf28jf"))
return
end
if mirageDone or G.mirageBusy then return end
mirageDone = true
say(__D("4MTfzMrIwJeNxMHFzI3Iw87Cw9nfzMnMgY3Ew8nCjczZRI3Iwcw"))
alert(__D("5MHFzI3JzI3gxN/MysjAjcjDzsLD2d/MycyM"))
G.goIsland(isl)
G.mirageRoutine(isl)
end)
local KIT_WORDS = { __D("3t3E38TZ"), __D("2sTe3Q"), __D("yMDPyN8"), __D("zNfY38g"), __D("xsTZ3tjDyA"), __D("y8LV") }
local KIT_SKIP = { __D("xN7BzMPJ"), __D("3sXfxMPI"), __D("3tnM2djI"), __D("yszZyA"), __D("z9/EycrI"), __D("2d/IyA"), __D("wczD2cjfww"), __D("wMzexg"), __D("2cLfxMQ"), __D("2cjA3cHI"), __D("wMLYw9nMxMM") }
local kitTried = setmetatable({}, { __mode = __D("xg") })
local kitCaught = 0
local function kitMatch(n)
local nm = n.Name:lower()
local hit = false
for _, w in ipairs(KIT_WORDS) do if nm:find(w, 1, true) then hit = true break end end
if not hit then return false end
for _, w in ipairs(KIT_SKIP) do if nm:find(w, 1, true) then return false end end
return true
end
function G.kitCreatures(isl)
local out, r = {}, G.root()
local function consider(n)
if not (n:IsA(__D("4MLJyME")) or n:IsA(__D("78zeyP3M39k"))) then return end
if not kitMatch(n) or not n:IsDescendantOf(workspace) then return end
if n:IsA(__D("78zeyP3M39k")) and n.Parent and n.Parent:IsA(__D("4MLJyME")) and kitMatch(n.Parent) then return end
if lp.Character and n:IsDescendantOf(lp.Character) then return end
if n:IsA(__D("4MLJyME")) and Players:GetPlayerFromCharacter(n) then return end
local rec = kitTried[n]
if rec and rec.skipUntil > os.clock() then return end
local cf = G.pivotOf(n)
if not cf or cf.Position.Magnitude < 50 then return end
out[#out + 1] = { obj = n, cf = cf, d = r and (cf.Position - r.Position).Magnitude or 0 }
end
if isl then for _, d in ipairs(isl:GetDescendants()) do consider(d) end end
for _, folder in ipairs({ workspace:FindFirstChild(__D("4/3u3g")), workspace:FindFirstChild(__D("6MPIwMTI3g")), workspace:FindFirstChild(__D("6MvLyM7Z3g")), workspace }) do
if folder then for _, d in ipairs(folder:GetChildren()) do consider(d) end end
end
table.sort(out, function(a, b) return a.d < b.d end)
return out
end
local function kitInteract(obj)
local r = G.root()
if not r then return end
local part = obj:IsA(__D("78zeyP3M39k")) and obj or obj:FindFirstChildWhichIsA(__D("78zeyP3M39k"), true)
local list = { obj }
for _, d in ipairs(obj:GetDescendants()) do list[#list + 1] = d end
for _, d in ipairs(list) do
if d:IsA(__D("/d/C1cTAxNnU/d/CwN3Z")) and fireproximityprompt then
pcall(fireproximityprompt, d)
elseif d:IsA(__D("7sHEzsbpyNnIztnC3w")) and fireclickdetector then
pcall(fireclickdetector, d)
end
end
if part then pcall(function() firetouchinterest(r, part, 0) firetouchinterest(r, part, 1) end) end
end
function G.kitCatchOnce(isl)
local list = G.kitCreatures(isl)
if #list == 0 then return false end
local t = list[1]
local obj = t.obj
local rec = kitTried[obj] or { n = 0, skipUntil = 0 }
kitTried[obj] = rec
rec.n += 1
say((__D("5sTZ3tjDyJeNxMPJwo3M2d9M3o3JyI2I3o2FiMmE")):format(obj.Name, rec.n))
G.withLock(__D("xsTZ3tjDyA"), function()
G.hold(false)
local cf = G.pivotOf(obj) or t.cf
if not G.tpTo(cf * CFrame.new(0, 3, 0), 40) then return end
kitInteract(obj)
task.wait(0.5)
end)
if not obj.Parent then
kitCaught += 1
say(__D("5sTZ3tjDyJeN3cjKwtiN") .. obj.Name .. __D("jYXZwtnMwY0") .. kitCaught .. __D("hA"))
alert(__D("5sTZ3tjDyJeN3cjKwtiN") .. obj.Name)
elseif rec.n >= 3 then
rec.skipUntil = os.clock() + 30
rec.n = 0
end
return true
end
function G.kitDump(isl)
local found = {}
if isl then
for _, d in ipairs(isl:GetDescendants()) do
if d:IsA(__D("/d/C1cTAxNnU/d/CwN3Z")) or d:IsA(__D("7sHEzsbpyNnIztnC3w")) or (d:IsA(__D("4MLJyME")) and d:FindFirstChildOfClass(__D("5djAzMPCxMk"))) then
found[#found + 1] = d.ClassName .. __D("jYCTjQ") .. d:GetFullName()
end
end
end
warn(__D("9uPo9Y3l2M/wjcLPx8jZwt6NxMPZyN/M2cTbwt6Nw8yN5sTZ3tjDyI2F") .. #found .. __D("hJc"))
for i = 1, math.min(#found, 40) do warn(__D("jY0") .. found[i]) end
return #found
end
function G.kitsuneRoutine(isl, force)
if G.kitBusy or not (force or Flags.kit_catch) then return end
G.kitBusy = true
local ok, err = pcall(function()
local idle, t0, dumped = 0, os.clock(), false
say(__D("5sTZ3tjDyJeN3d/CztjfzMPJwo3C3o3PxM7Fwt4"))
while running() and isl and isl.Parent and os.clock() - t0 < 900 do
if G.kitCatchOnce(isl) then
idle = 0
else
idle += 1
say(__D("5sTZ3tjDyJeNw8jDxdjAjc/EzsXCjdvE3kDbyMGNzMrC38yNhQ") .. idle .. __D("hA"))
pcall(function()
local pv = G.pivotOf(isl)
if pv then lp:RequestStreamAroundAsync(pv.Position, 1) end
end)
if idle >= 5 and not dumped then dumped = true G.kitDump(isl) end
if idle >= 40 then break end
end
task.wait(0.4)
end
say(__D("5sTZ3tjDyJeN2cjfwMTDyMSNhQ") .. kitCaught .. __D("jd3IysLehA"))
end)
if not ok then
warn(__D("9uPo9Y3l2M/wjcjf38KNw8yN38LZxMPMjcnMjebE2d7Yw8iXjQ") .. tostring(err))
say(__D("5sTZ3tjDyJeNyN/fwpeN") .. tostring(err):sub(1, 60), true)
end
G.kitBusy = false
end
function G.islandArrival(key, isl, force)
if key == __D("wMTfzMrI") then G.mirageRoutine(isl)
elseif key == __D("xsTZ3tjDyA") then G.kitsuneRoutine(isl, force) end
end
loop(__D("xsTZzNjZwg"), function() return Flags.kit_catch end, 3, function()
if SEA ~= 3 then say(__D("5sTZ3tjDyJeN3l6NyNXE3tnIjcPCjf7IzI2e"), true) return end
local isl = G.findIsland(ISLANDS[1])
if not isl then say(__D("5sTZ3tjDyJeNzMrYzN/JzMPJwo3MjcTBxcyNzN3M38jOyN+Nw8je2ciN3sjf28jf")) return end
if G.kitBusy then return end
local r, pv = G.root(), G.pivotOf(isl)
if r and pv and (r.Position - pv.Position).Magnitude > 700 then
say(__D("5sTZ3tjDyJeNxMPJwo3M2USNzI3EwcXM"))
G.goIsland(isl)
end
G.kitsuneRoutine(isl)
end)
local function beastFlags() return Flags.beast_hunt or Flags.beast_shark or Flags.beast_levi end
local function huntFlags()
for _, def in ipairs(ISLANDS) do if Flags[__D("xdjD2fI") .. def.key] then return true end end
return false
end
local function sailWanted() return Flags.hunt_sail or huntFlags() or beastFlags() end
function G.steer(boat, base)
local size = boat:GetExtentsSize()
local half = math.max(size.X, size.Z) / 2
local pos = boat:GetPivot().Position
local look = math.max(260, CFG.SailSpeed * 2.5)
local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude
local ex = { boat }
for _, obj in ipairs({ lp.Character, workspace:FindFirstChild(__D("7sXM38zO2cjf3g")), workspace:FindFirstChild(__D("6MPIwMTI3g")), workspace:FindFirstChild(__D("/sjM78jM3tne")) }) do
ex[#ex + 1] = obj
end
rp.FilterDescendantsInstances = ex
rp.IgnoreWater = true
rp.RespectCanCollide = true
local box = Vector3.new(math.min(half * 2 + 24, 180), 40, 4)
local function turn(deg) return CFrame.Angles(0, math.rad(deg), 0):VectorToWorldSpace(base) end
local function reach(deg, dist)
local dir = turn(deg)
local from = pos + Vector3.new(0, 14, 0) - dir * half
local hit = workspace:Blockcast(CFrame.lookAt(from, from + dir), box, dir * math.min(dist + half, 1000), rp)
return hit and hit.Distance or math.huge
end
local function free(deg, dist) return reach(deg, dist) == math.huge end
local ang = G.avoidAng or 0
local side = G.avoidSide or 1
if free(0, ang == 0 and look or look * 1.3) then
ang = 0
elseif ang == 0 or not free(ang, look) then
local found, bestAng, bestDist = nil, 180, -1
for _, mag in ipairs({ 25, 45, 65, 90, 115, 140, 165 }) do
for _, sg in ipairs({ side, -side }) do
local d = reach(sg * mag, look)
if d == math.huge then found = sg * mag break end
if d > bestDist then bestAng, bestDist = sg * mag, d end
end
if found then break end
end
ang = found or bestAng
side = ang >= 0 and 1 or -1
end
G.avoidAng, G.avoidSide = ang, side
local dir = turn(ang)
local gap = CFG.IslandGap or 150
local push = Vector3.new(0, 0, 0)
if gap > 0 then
local range = gap + half
local gapEx = { table.unpack(ex) }
for _, def in ipairs(ISLANDS) do
local isl = G.findIsland(def)
if isl then gapEx[#gapEx + 1] = isl end
end
local gp = RaycastParams.new()
gp.FilterType = Enum.RaycastFilterType.Exclude
gp.FilterDescendantsInstances = gapEx
gp.IgnoreWater = true
gp.RespectCanCollide = true
local from = pos + Vector3.new(0, 14, 0)
for _, a in ipairs({ -135, -90, -45, 45, 90, 135 }) do
local d = CFrame.Angles(0, math.rad(a), 0):VectorToWorldSpace(dir)
local hit = workspace:Blockcast(CFrame.lookAt(from, from + d), Vector3.new(24, 40, 4), d * math.min(range, 1000), gp)
if hit then push = push - d * (1 - hit.Distance / range) end
end
end
G.push = (G.push or push):Lerp(push, 0.2)
local away = dir + G.push * 1.5
if G.push.Magnitude > 0.05 and away.Magnitude > 0.1 then
away = away.Unit
local from = pos + Vector3.new(0, 14, 0) - away * half
if not workspace:Blockcast(CFrame.lookAt(from, from + away), box, away * math.min(look * 0.4 + half, 1000), rp) then
dir = away
end
end
return dir
end
function G.sailStep()
local h, r = G.hum(), G.root()
if not h or not r or h.Health <= 0 then return end
local boat = myBoat()
if not boat then
if os.clock() - lastBuy < 12 then return end
lastBuy = os.clock()
say(__D("7sLA3d/Mw8nCjc/M387Cl40") .. normBoat(CFG.Boat))
G.callRemote({ __D("79jU78LM2Q"), normBoat(CFG.Boat) })
task.wait(2.5)
boat = myBoat() or boatNearMe(250)
if not boat then
local dealer = findBoatDealer()
local dcf = dealer and G.pivotOf(dealer)
if dcf then
say(__D("5MPJwo3M2USNwo3byMPJyMnC343JyI3PzN/Owt4"))
G.hold(true)
G.tpTo(dcf + Vector3.new(0, 4, 6), 120)
G.hold(false)
G.callRemote({ __D("79jU78LM2Q"), normBoat(CFG.Boat) })
task.wait(3)
boat = myBoat() or boatNearMe(250)
end
end
if not boat then say(__D("/sjAjc/M387Cl43byMfMjcKN78jBxI3IjcKNw8LAyI3Jwo3PzN/Owg"), true) return end
end
local seat = boat:FindFirstChildWhichIsA(__D("+8jFxM7ByP7IzNk"), true)
if not seat then say(__D("78zfzsKN3sjAjcze3sjD2cI"), true) return end
if h.SeatPart ~= seat then
say(__D("/tjPxMPJwo3Dwo3PzN/Owg"))
local rr = G.root()
if rr and (rr.Position - seat.Position).Magnitude > 20 then
G.hold(true)
G.tpTo(seat.CFrame + Vector3.new(0, 4, 0), 60)
G.hold(false)
end
for _ = 1, 6 do
if h.SeatPart == seat then break end
local r2 = G.root()
if r2 then r2.CFrame = seat.CFrame * CFrame.new(0, 2, 0) end
task.wait(0.3)
end
if h.SeatPart ~= seat then return end
end
if sailName ~= CFG.SailDir then sailName = CFG.SailDir sailVec = DIRS[CFG.SailDir] or DIRS.Norte G.avoidAng = 0 end
local v = sailVec or DIRS.Norte
local now = os.clock()
local dt = math.clamp(now - lastSailT, 0.01, 0.2)
lastSailT = now
v = G.steer(boat, v)
local step = CFG.SailSpeed * dt
boat:PivotTo(boat:GetPivot() + v * step)
sailed += step
if sailed >= CFG.SailMax then sailed = 0 sailVec = -sailVec G.avoidAng = 0 end
say(((huntFlags() and __D("/d/CztjfzMPJwo3EwcXMl43DzNvIyszDycKNiMmCiMk") or __D("48zbyMrMw8nCjYjJgojJ"))):format(math.floor(sailed), CFG.SailMax))
end
loop(__D("3szEwQ"), sailWanted, 0.03, function()
if huntFlags() and SEA ~= 3 then
say(__D("7sxKzN+NxMHFzN6N3l6Ny9jDzsTCw8yNw8KN/sjMjZ4"), true)
for _, def in ipairs(ISLANDS) do setFlag(__D("xdjD2fI") .. def.key, false) end
return
end
for _, def in ipairs(ISLANDS) do
if Flags[__D("xdjD2fI") .. def.key] then
local isl = G.findIsland(def)
if isl then
say(__D("7M7FyMSXjQ") .. def.label .. __D("jYU") .. isl:GetFullName():sub(1, 40) .. __D("hIGNxMPJwo3M2USNyMHM"))
alert(def.label .. __D("jcjDzsLD2d/MycyM"))
setFlag(__D("xdjD2fI") .. def.key, false)
setFlag(__D("xdjD2fLezMTB"), false)
G.goIsland(isl)
G.islandArrival(def.key, isl, true)
return
end
end
end
if beastFlags() then
local folder = workspace:FindFirstChild(__D("/sjM78jM3tne"))
if folder and #folder:GetChildren() > 0 then return end
end
G.withLock(__D("3szEwQ"), G.sailStep)
end)
loop(__D("z8jM3tne"), function() return Flags.beast_hunt or Flags.beast_shark or Flags.beast_levi end, 1, function()
local folder = workspace:FindFirstChild(__D("/sjM78jM3tne"))
local pred = function() return true end
if Flags.beast_shark then pred = G.named(__D("2cjf38Lf3sXM38Y")) elseif Flags.beast_levi then pred = G.named(__D("wcjbxMzZxczD")) end
local m = folder and G.findIn(folder, pred)
if not m then say(__D("/d/CztjfzMPJwo3+yMyN78jM3tmDg4M")) return end
G.withLock(__D("z8jM3tne"), function()
say(__D("7NnMzszDycKN") .. m.Name)
G.equip()
G.attack(m, { maxT = 90, keep = function() return Flags.beast_hunt or Flags.beast_shark or Flags.beast_levi end })
end)
end)
local AUTO = { on = false, phase = nil, t0 = 0, saved = {}, fruitBlock = -1e9 }
local AUTO_MAINS = { __D("y8zfwA"), __D("y8zfwPLDyMzf"), __D("wMze2cjf1A"), __D("zsXI3tk"), __D("yMHE2cg"), __D("y8zfwPLPwt7e") }
local AUTO_HELPERS = { __D("zNjZws/Y3sI"), __D("zNjZwt3CxMPZ3g"), __D("y9/YxNne"), __D("3sXC3cvf2MTZ"), __D("y8HIyA"), __D("zNjZwt7IzA"),
__D("3sbEwcHy1w"), __D("3sbEwcHy1Q"), __D("3sbEwcHyzg"), __D("3sbEwcHy2w"), __D("3sbEwcHyyw"),
__D("38zOyPLY3co"), __D("3sbYwcE"), __D("3szDytjEw8g"), __D("2dnG"), __D("zsnG8srCwsk") }
local AUTO_SLICE = 420
function G.eliteAlive()
return G.enemy(function(m)
for _, n in ipairs({ __D("6cTMz8HC"), __D("6cjMw8nfyA"), __D("+N/PzMM") }) do if m.Name:find(n, 1, true) then return true end end
return false
end) ~= nil
end
function G.nextBoss()
for _, n in ipairs(BOSSES[SEA] or {}) do
if n ~= __D("38Td8sTDyd/M") and G.enemy(G.named(n)) then return n end
end
end
local WEAPON_SHOP = { __D("7tjZwcze3g"), __D("5szZzMPM"), __D("5N/Cw43gzM7I"), __D("6djIwY3mzNnMw8w"), __D("+d/E3cHIjebM2czDzA"), __D("/cTdyA"), __D("6djMwYDlyMzJyMmN78HMycg"),
__D("/sLYwY3uzMPI"), __D("78TeyMPZwg"), __D("/sHEw8rexcLZ"), __D("4NjexsjZ"), __D("68HEw9nBws7G"), __D("/8jLxMPIyY3+wcTDyt7Fwtk"), __D("6djMwY3rwcTD2cHCzsY"), __D("7szDw8LD") }
local weaponFail = {}
local function hasTool(name)
local bp, c = lp:FindFirstChildOfClass(__D("78zOxt3MzsY")), lp.Character
return (bp and bp:FindFirstChild(name) ~= nil) or (c and c:FindFirstChild(name) ~= nil) or false
end
function G.buyWeapons()
for _, name in ipairs(WEAPON_SHOP) do
if not hasTool(name) and os.clock() > (weaponFail[name] or 0) then
local before = G.beli() or 0
G.callRemote({ __D("79jU5NnIwA"), name })
task.wait(0.6)
local after = G.beli() or before
if after < before or hasTool(name) then
alert(__D("7N/AzI3OwsDd38zJzJeN") .. name)
else
weaponFail[name] = os.clock() + 900
end
end
end
end
local function autoRefreshUI() if G.uiRefresh then pcall(G.uiRefresh) end end
local function autoSetMain(name)
local changed = false
for _, k in ipairs(AUTO_MAINS) do
local v = (k == name)
if Flags[k] ~= v then Flags[k] = v changed = true end
end
if changed then autoRefreshUI() end
end
local function autoBase()
if G.level() >= CFG.TargetLevel then return __D("wMze2cjf1A") end
return __D("y8zfwA")
end
local function autoEnter(p, label)
AUTO.phase, AUTO.t0 = p, os.clock()
autoSetMain((p ~= __D("y9/YxNk") and p ~= __D("z8Le3g")) and p or (p == __D("z8Le3g") and __D("y8zfwPLPwt7e") or nil))
say(__D("7NjZwpeN") .. label)
end
local function autoTick()
if State.fleeing or State.paused or State.manualTp then return end
local now = os.clock()
if AUTO.phase ~= __D("y9/YxNk") and now > AUTO.fruitBlock and G.fruitOnGround() then
autoEnter(__D("y9/YxNk"), __D("3cjKzMPJwo3L39jZzI3Jwo3OxU7C"))
return
end
if AUTO.phase == __D("y9/YxNk") then
local timeout = now - AUTO.t0 > 120
if timeout then AUTO.fruitBlock = now + 180 end
if timeout or not G.fruitOnGround() then autoEnter(autoBase(), __D("28LB2czDycKNzMKNy8zfwA")) end
return
end
if not AUTO.phase then autoEnter(autoBase(), __D("y8zfwI3IjcDE3t5YyN4")) return end
local age = now - AUTO.t0
if now > (AUTO.lastWeapons or 0) then
AUTO.lastWeapons = now + 120
task.spawn(function() pcall(G.buyWeapons) end)
end
if AUTO.phase == __D("z8Le3g") then
local gone = not G.autoBoss or not G.enemy(G.named(G.autoBoss))
if age > 180 or gone then
AUTO.bossBlock = now + (age > 180 and 300 or 20)
G.autoBoss = nil
autoEnter(autoBase(), __D("28LB2czDycKNzMKNy8zfwA"))
end
return
end
if now > (AUTO.bossBlock or 0) and age > 15 then
local nb = G.nextBoss()
if nb then
G.autoBoss = nb
autoEnter(__D("z8Le3g"), __D("z8Le3peN") .. nb)
return
end
end
if AUTO.phase == __D("zsXI3tk") then
if age > 150 or not G.pickChest() then autoEnter(autoBase(), __D("28LB2czDycKNzMKNy8zfwA")) end
return
end
if AUTO.phase == __D("yMHE2cg") then
if age > 180 or (age > 20 and not G.eliteAlive()) then autoEnter(autoBase(), __D("28LB2czDycKNzMKNy8zfwA")) end
return
end
if AUTO.phase == __D("y8zfwA") and age > 10 and Status.text:find(__D("/sjAjdzYyN7Z"), 1, true) then
autoEnter(__D("y8zfwPLDyMzf"), __D("3sjAjdzYyN7Zl43LzN/AzMPJwo3CjcDMxN6N3d9e1cTAwg"))
return
end
if age > AUTO_SLICE then
if G.pickChest() then autoEnter(__D("zsXI3tk"), __D("3cjKzMPJwo3PzFfe"))
elseif SEA == 3 and G.level() >= 1500 and G.eliteAlive() then autoEnter(__D("yMHE2cg"), __D("yMHE2ciNxdjD2cjf"))
else autoEnter(autoBase(), __D("y8zfwI3IjcDE3t5YyN4")) end
end
end
task.spawn(function()
while running() do
task.wait(1)
local want = Flags.auto_all == true and keyOk()
if want and not AUTO.on then
AUTO.on, AUTO.phase, AUTO.saved = true, nil, {}
for _, list in ipairs({ AUTO_MAINS, AUTO_HELPERS }) do
for _, k in ipairs(list) do
AUTO.saved[k] = Flags[k]
AutoTemp[k] = Flags[k] == true and __D("wsM") or __D("wsvL")
end
end
for _, k in ipairs(AUTO_HELPERS) do Flags[k] = true end
autoRefreshUI()
elseif not want and AUTO.on then
AUTO.on = false
for k, v in pairs(AUTO.saved) do Flags[k] = v AutoTemp[k] = nil end
AUTO.saved = {}
G.autoBoss = nil
autoRefreshUI()
say(__D("7NjZwpeNycjewcTKzMnC"))
end
if AUTO.on then
local ok, err = pcall(autoTick)
if not ok then say(__D("6N/fwo3Dwo3AwsnCjczY2cLATNnEzsKXjQ") .. tostring(err):sub(1, 60), true) end
end
end
end)
function G.escapeUp(cond, maxT)
local r = G.root()
if not r or State.fleeing then return end
State.fleeing = true
local back = r.CFrame
G.cancelTween()
G.hold(true)
r.CFrame = r.CFrame + Vector3.new(0, 600, 0)
local t0 = os.clock()
while running() and os.clock() - t0 < (maxT or 60) do
task.wait(0.5)
local r2, h = G.root(), G.hum()
if not r2 or not h or h.Health <= 0 then break end
r2.AssemblyLinearVelocity = Vector3.zero
if cond() then break end
end
local r3 = G.root()
if r3 then r3.CFrame = back end
G.hold(false)
State.fleeing = false
end
task.spawn(function()
while running() do
task.wait(0.25)
if Flags.flee and keyOk() and not State.fleeing then
local h = G.hum()
if h and h.Health > 0 and h.MaxHealth > 0 and (h.Health / h.MaxHealth * 100) < CFG.FleePct then
alert((__D("+8TJzI3PzMTVzI2FiMmIiISXjcvYysTDycI")):format(math.floor(h.Health / h.MaxHealth * 100)))
if CFG.FleeAction == __D("+d/CzszfjcnIjd7I39vI3w") then
G.hop()
else
say(__D("69jKxMPJwpeN28TJzI3PzMTVzA"), true)
G.escapeUp(function()
local h2 = G.hum()
return h2 ~= nil and h2.MaxHealth > 0 and (h2.Health / h2.MaxHealth * 100) >= CFG.FleeResume
end, 90)
end
end
end
end
end)
local lastAlertAt = {}
task.spawn(function()
while running() do
task.wait(1)
if (Flags.pvp_guard or Flags.pvp_pause) and keyOk() then
local r = G.root()
local who
if r then
for _, p in ipairs(Players:GetPlayers()) do
local hrp = p ~= lp and p.Character and p.Character:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
if hrp and (hrp.Position - r.Position).Magnitude <= CFG.NearAlert then who = p break end
end
end
State.paused = (Flags.pvp_pause and who ~= nil) or false
if who and Flags.pvp_guard and os.clock() - (lastAlertAt[who.UserId] or -1e9) > 60 then
lastAlertAt[who.UserId] = os.clock()
alert(__D("58LKzMnC343dyN/ZwpeN") .. who.DisplayName)
if CFG.PvpAction == __D("/tjPxN8") then
G.escapeUp(function() return false end, 10)
elseif CFG.PvpAction == __D("+d/CzszfjcnIjd7I39vI3w") then
G.hop()
end
end
else
State.paused = false
end
end
end)
function G.playerInfo(p)
local lv, bounty
pcall(function() lv = p.Data.Level.Value end)
pcall(function()
local ls = p:FindFirstChild(__D("wcjMycjf3tnM2d4"))
local b = ls and (ls:FindFirstChild(__D("78LYw9nUguXCw8Lf")) or ls:FindFirstChild(__D("78LYw9nU")) or ls:FindFirstChild(__D("5cLDwt8")))
bounty = b and b.Value
end)
return lv, bounty
end
function G.playerNames()
local out = {}
for _, p in ipairs(Players:GetPlayers()) do
if p ~= lp then out[#out + 1] = p.Name end
end
table.sort(out)
return out
end
function G.targetPlayer() return CFG.TargetPlayer ~= "" and Players:FindFirstChild(CFG.TargetPlayer) or nil end
function G.tpToPlayer(p)
local hrp = p and p.Character and p.Character:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
local r = G.root()
if not hrp or not r then return false end
r.CFrame = hrp.CFrame * CFrame.new(0, 0, 4)
return true
end
function G.spectate(p)
local cam = workspace.CurrentCamera
local h = p and p.Character and p.Character:FindFirstChildOfClass(__D("5djAzMPCxMk"))
if cam and h then cam.CameraSubject = h return true end
return false
end
function G.stopSpectate()
local cam, h = workspace.CurrentCamera, G.hum()
if cam and h then cam.CameraSubject = h end
end
local espFolder = Instance.new(__D("68LBycjf"))
espFolder.Name = __D("48jV2N7l2M/o/v0")
G.espFolder = espFolder
local tags = {}
local function tag(adornee, text, color)
local bb = tags[adornee]
if not bb then
bb = Instance.new(__D("78TBwc/CzN/J6tjE"))
bb.AlwaysOnTop, bb.Size, bb.StudsOffset = true, UDim2.fromOffset(180, 26), Vector3.new(0, 2.5, 0)
local l = Instance.new(__D("+cjV2eHMz8jB"))
l.Name, l.Size, l.BackgroundTransparency = __D("2Q"), UDim2.fromScale(1, 1), 1
l.Font, l.TextSize, l.TextStrokeTransparency = Enum.Font.GothamBold, 13, 0.4
l.Parent = bb
bb.Adornee, bb.Parent = adornee, espFolder
tags[adornee] = bb
end
local lbl = bb:FindFirstChild(__D("2Q"))
if lbl then lbl.Text, lbl.TextColor3 = text, color end
end
local function espStep()
local seen, r = {}, G.root()
local function dist(pos) return r and (math.floor((pos - r.Position).Magnitude / 3) .. __D("wA")) or "" end
if Flags.esp_fruit then
for _, o in ipairs(workspace:GetChildren()) do
local h = o:IsA(__D("+cLCwQ")) and o:FindFirstChild(__D("5czDycHI"))
if h and o.Name:find(__D("69/YxNk")) then tag(h, o.Name .. __D("jY0") .. dist(h.Position), Color3.fromRGB(255, 170, 60)) seen[h] = true end
end
end
if Flags.esp_chest then
for _, c in ipairs(G.chestList()) do
if c.Parent then tag(c, __D("78xXjY0") .. dist(c.Position), Color3.fromRGB(255, 220, 80)) seen[c] = true end
end
end
if Flags.esp_player then
for _, p in ipairs(Players:GetPlayers()) do
local hrp = p ~= lp and p.Character and p.Character:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
if hrp then
local h = p.Character:FindFirstChildOfClass(__D("5djAzMPCxMk"))
local lv = G.playerInfo(p)
tag(hrp, (__D("iN6I3o2NiN6I3g")):format(p.DisplayName, lv and (__D("jfbh240") .. lv .. __D("8A")) or "", dist(hrp.Position),
h and (__D("jY0") .. math.floor(h.Health) .. __D("jeX9")) or ""), Color3.fromRGB(120, 190, 255))
seen[hrp] = true
end
end
end
if Flags.esp_island then
for _, def in ipairs(G.ISLANDS) do
local isl = G.findIsland(def)
local part = isl and (isl:IsA(__D("78zeyP3M39k")) and isl or isl:FindFirstChildWhichIsA(__D("78zeyP3M39k"), true))
if part then tag(part, def.label .. __D("jY0") .. dist(part.Position), Color3.fromRGB(130, 255, 190)) seen[part] = true end
end
end
for a, bb in pairs(tags) do
if not seen[a] or not a.Parent then bb:Destroy() tags[a] = nil end
end
end
task.spawn(function()
while running() do
task.wait(0.5)
if keyOk() then pcall(espStep) end
end
end)
local function applyStats()
local h = G.hum()
if not h then return end
if Flags.speed then h.WalkSpeed = CFG.WalkSpeed end
if Flags.jump then h.UseJumpPower = true h.JumpPower = CFG.JumpPower end
end
track(RunS.Stepped:Connect(function()
if keyOk() then applyStats() end
end))
track(RunS.Heartbeat:Connect(function(dt)
if not keyOk() then return end
applyStats()
if Flags.speed and not Lock and not State.fleeing and not State.manualTp then
local h, r = G.hum(), G.root()
if h and r and h.Health > 0 and not h.SeatPart and not h.PlatformStand then
local md = h.MoveDirection
if md.Magnitude > 0.1 then
local v = r.AssemblyLinearVelocity
local actual = Vector3.new(v.X, 0, v.Z).Magnitude
local extra = CFG.WalkSpeed - actual
if extra > 2 then
r.CFrame = r.CFrame + md.Unit * (extra * dt)
end
end
end
end
end))
track(UIS.JumpRequest:Connect(function()
if Flags.infjump and keyOk() then
local h = G.hum()
if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
end
end))
track(RunS.Stepped:Connect(function()
if not (Flags.noclip and keyOk()) then return end
local c = lp.Character
if not c then return end
for _, p in ipairs(c:GetDescendants()) do
if p:IsA(__D("78zeyP3M39k")) then p.CanCollide = false end
end
end))
local free = { on = false, pos = Vector3.zero, yaw = 0, pitch = 0 }
track(RunS.RenderStepped:Connect(function(dt)
local r = G.root()
if r then
local bv = r:FindFirstChild(__D("48jV2N7rwdQ"))
if Flags.fly and keyOk() and not Lock and not State.fleeing and not State.manualTp then
if not bv then
bv = Instance.new(__D("78LJ1PvIwcLOxNnU"))
bv.Name, bv.MaxForce = __D("48jV2N7rwdQ"), Vector3.new(1e9, 1e9, 1e9)
bv.Parent = r
end
local cam, h = workspace.CurrentCamera, G.hum()
local dir = h and h.MoveDirection or Vector3.zero
local up = (UIS:IsKeyDown(Enum.KeyCode.Space) and 1 or 0) - (UIS:IsKeyDown(Enum.KeyCode.LeftControl) and 1 or 0)
local v = Vector3.new(0, up * CFG.FlySpeed, 0)
if dir.Magnitude > 0 and cam then
local look = cam.CFrame.LookVector
local flat = Vector3.new(look.X, 0, look.Z)
local fwd = flat.Magnitude > 0 and dir:Dot(flat.Unit) or 0
v += dir * CFG.FlySpeed + Vector3.new(0, look.Y * fwd * CFG.FlySpeed, 0)
end
bv.Velocity = v
elseif bv then
bv:Destroy()
end
end
local cam = workspace.CurrentCamera
if not cam then return end
if Flags.freecam and keyOk() then
if not free.on then
free.on = true
local cf = cam.CFrame
free.pos = cf.Position
local lv = cf.LookVector
free.yaw = math.atan2(-lv.X, -lv.Z)
free.pitch = math.asin(math.clamp(lv.Y, -1, 1))
cam.CameraType = Enum.CameraType.Scriptable
end
if UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
local d = UIS:GetMouseDelta()
free.yaw -= d.X * 0.003
free.pitch = math.clamp(free.pitch - d.Y * 0.003, -1.5, 1.5)
end
local rot = CFrame.fromEulerAnglesYXZ(free.pitch, free.yaw, 0)
local mv = Vector3.zero
if UIS:IsKeyDown(Enum.KeyCode.W) then mv += Vector3.new(0, 0, -1) end
if UIS:IsKeyDown(Enum.KeyCode.S) then mv += Vector3.new(0, 0, 1) end
if UIS:IsKeyDown(Enum.KeyCode.A) then mv += Vector3.new(-1, 0, 0) end
if UIS:IsKeyDown(Enum.KeyCode.D) then mv += Vector3.new(1, 0, 0) end
if UIS:IsKeyDown(Enum.KeyCode.Space) then mv += Vector3.new(0, 1, 0) end
if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then mv += Vector3.new(0, -1, 0) end
if mv.Magnitude > 0 then free.pos += rot:VectorToWorldSpace(mv.Unit) * 70 * dt end
cam.CFrame = CFrame.new(free.pos) * rot
elseif free.on then
free.on = false
cam.CameraType = Enum.CameraType.Custom
end
if Flags.fovon and keyOk() then cam.FieldOfView = CFG.FOV end
end))
function G.setWhite(on) pcall(function() RunS:Set3dRenderingEnabled(not on) end) end
function G.fpsBoost()
task.spawn(function()
local n = 0
pcall(function() Lighting.GlobalShadows = false Lighting.FogEnd = 9e9 end)
for _, d in ipairs(workspace:GetDescendants()) do
if d:IsA(__D("/czf2cTOwcjowMTZ2cjf")) or d:IsA(__D("+d/MxME")) or d:IsA(__D("/sDCxsg")) or d:IsA(__D("68TfyA")) then
pcall(function() d.Enabled = false end)
elseif d:IsA(__D("6cjOzME")) or d:IsA(__D("+cjV2djfyA")) then
pcall(function() d.Transparency = 1 end)
elseif d:IsA(__D("78zeyP3M39k")) then
pcall(function() d.Material = Enum.Material.SmoothPlastic d.CastShadow = false end)
end
n += 1
if n % 2000 == 0 then task.wait() end
end
end)
end
track(lp.Idled:Connect(function()
pcall(function() VU:CaptureController() VU:ClickButton2(Vector2.new()) end)
end))
pcall(function()
local pg = svc(__D("7sLfyOrYxA")):FindFirstChild(__D("/8LPwcLV/d/CwN3Z6tjE"))
local ov = pg and pg:FindFirstChild(__D("3d/CwN3Z4tvI38HM1A"))
if ov then
track(ov.ChildAdded:Connect(function(c)
if c.Name == __D("6N/fwt/938LA3dk") and Flags.autorejoin then
task.wait(3)
pcall(function() TeleSvc:Teleport(game.PlaceId, lp) end)
end
end))
end
end)
local seenAlert = {}
task.spawn(function()
while running() do
task.wait(5)
if keyOk() then
pcall(function()
if Flags.alert_moon then
local full = isFullMoon()
if full and not seenAlert.moon then alert(__D("4djMjc7FyMTMjcPI3tnIjd7I39vI34w")) end
seenAlert.moon = full or nil
end
if Flags.alert_boss then
for _, b in ipairs(BOSSES[SEA] or {}) do
local up = G.enemy(G.named(b)) ~= nil
if up and not seenAlert[b] then alert(__D("78Le3o3M3czfyM7I2JeN") .. b) end
seenAlert[b] = up or nil
end
end
if Flags.alert_key then
local l = keyLeft()
if l and l < 3600 and not seenAlert.key then alert(__D("/tjMjcbI1I3I1d3E38yNyMCNwMjDwt6NyciNnI3Fwt/M")) seenAlert.key = true end
end
if Flags.autoredeem and not seenAlert.redeem then
seenAlert.redeem = true
task.spawn(G.redeemAll)
end
end)
end
end
end)
local function buildUI()
local T = {
bg = Color3.fromRGB(11, 11, 16), panel = Color3.fromRGB(18, 18, 26), card = Color3.fromRGB(25, 25, 36),
card2 = Color3.fromRGB(36, 36, 52), line = Color3.fromRGB(54, 54, 74), tx = Color3.fromRGB(240, 240, 248),
mut = Color3.fromRGB(140, 140, 164), off = Color3.fromRGB(58, 58, 80),
a1 = Color3.fromRGB(255, 106, 80), a2 = Color3.fromRGB(255, 184, 70),
good = Color3.fromRGB(95, 220, 150), bad = Color3.fromRGB(245, 100, 95), warn = Color3.fromRGB(240, 180, 70),
}
local THEMES = {
[__D("7sLfzME")] = { Color3.fromRGB(255, 106, 80), Color3.fromRGB(255, 184, 70) },
[__D("7sTMw8I")] = { Color3.fromRGB(60, 210, 235), Color3.fromRGB(90, 140, 255) },
[__D("+8jfycg")] = { Color3.fromRGB(80, 225, 130), Color3.fromRGB(40, 175, 165) },
[__D("/8LVwg")] = { Color3.fromRGB(150, 100, 255), Color3.fromRGB(235, 100, 220) },
[__D("/8LezA")] = { Color3.fromRGB(255, 100, 175), Color3.fromRGB(255, 160, 110) },
[__D("6cLY38zJwg")] = { Color3.fromRGB(255, 200, 70), Color3.fromRGB(255, 130, 60) },
}
local THEME_NAMES = { __D("7sLfzME"), __D("7sTMw8I"), __D("+8jfycg"), __D("/8LVwg"), __D("/8LezA"), __D("6cLY38zJwg") }
local WHITE = Color3.new(1, 1, 1)
local ORD = 0
local GL, AL = {}, {}
local function mk(class, props, parent)
local o = Instance.new(class)
if o:IsA(__D("6tjE4s/HyM7Z")) then
o.BorderSizePixel = 0
ORD += 1
o.LayoutOrder = ORD
end
for k, v in pairs(props) do o[k] = v end
if parent then o.Parent = parent end
return o
end
local function round(o, r) mk(__D("+OTuwt/DyN8"), { CornerRadius = r and UDim.new(0, r) or UDim.new(1, 0) }, o) end
local function grad(o, rot)
local g = mk(__D("+OTq38zJxMjD2Q"), { Rotation = rot or 0, Color = ColorSequence.new(T.a1, T.a2) }, o)
GL[#GL + 1] = g
return g
end
local function accent(inst, prop, which) AL[#AL + 1] = { inst, prop, which or __D("zJw") } inst[prop] = T[which or __D("zJw")] end
local function tw(o, t, props, style, dir)
local ok, a = pcall(function()
local x = TweenSvc:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), props)
x:Play()
return x
end)
return ok and a or nil
end
local function lbl(parent, p)
local o = mk(__D("+cjV2eHMz8jB"), {
BackgroundTransparency = 1, Font = Enum.Font.GothamMedium, TextSize = 13, TextColor3 = T.tx,
TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
})
for k, v in pairs(p) do o[k] = v end
o.Parent = parent
return o
end
local parent = (function()
local ok, h = pcall(function() return gethui and gethui() end)
if ok and h then return h end
if pcall(function() return svc(__D("7sLfyOrYxA")):GetChildren() end) then return svc(__D("7sLfyOrYxA")) end
return lp:WaitForChild(__D("/cHM1Mjf6tjE"))
end)()
for _, p in ipairs({ parent, lp:FindFirstChild(__D("/cHM1Mjf6tjE")) }) do
for _, n in ipairs({ __D("48jV2N7l2M8"), __D("48jV2N7l2M/o/v0") }) do
local o = p and p:FindFirstChild(n)
if o then o:Destroy() end
end
end
local gui = Instance.new(__D("/s7fyMjD6tjE"))
gui.Name, gui.ResetOnSpawn, gui.IgnoreGuiInset, gui.DisplayOrder = __D("48jV2N7l2M8"), false, true, 50
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
pcall(function() if syn and syn.protect_gui then syn.protect_gui(gui) end end)
gui.Parent = parent
G.espFolder.Parent = parent
local cam0 = workspace.CurrentCamera
local vp = cam0 and cam0.ViewportSize or Vector2.new(1280, 720)
local fitScale = math.clamp(math.min(vp.X / 780, vp.Y / 480), 0.5, 1)
local toast = mk(__D("69/MwMg"), {
Size = UDim2.fromOffset(310, 40), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, -60),
BackgroundColor3 = T.card, ZIndex = 70,
}, gui)
round(toast, 10)
mk(__D("+OT+2d/Cxsg"), { Color = T.line }, toast)
local tbar = mk(__D("69/MwMg"), { Size = UDim2.new(0, 4, 1, -14), Position = UDim2.fromOffset(9, 7), BackgroundColor3 = WHITE, ZIndex = 71 }, toast)
round(tbar, 2) grad(tbar, 90)
local ttxt = lbl(toast, { Size = UDim2.new(1, -30, 1, 0), Position = UDim2.fromOffset(22, 0), ZIndex = 71 })
local tok = 0
local function notify(text)
if Flags.notoast then return end
tok += 1
local my = tok
ttxt.Text = tostring(text)
tw(toast, 0.4, { Position = UDim2.new(0.5, 0, 0, 14) }, Enum.EasingStyle.Back)
task.delay(2.2, function()
if tok == my then tw(toast, 0.3, { Position = UDim2.new(0.5, 0, 0, -60) }) end
end)
end
Hooks.notify = notify
local holder = mk(__D("69/MwMg"), {
Size = UDim2.fromOffset(740, 440), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
BackgroundTransparency = 1, Visible = false,
}, gui)
mk(__D("+OT+zszByA"), { Scale = fitScale }, holder)
local anim = mk(__D("69/MwMg"), { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1 }, holder)
local animScale = mk(__D("+OT+zszByA"), { Scale = 1 }, anim)
local shadow = mk(__D("69/MwMg"), {
Size = UDim2.new(1, 28, 1, 28), Position = UDim2.fromOffset(-14, -6), BackgroundColor3 = Color3.new(0, 0, 0),
BackgroundTransparency = 0.5, ZIndex = 0,
}, anim)
round(shadow, 24)
local win = mk(__D("69/MwMg"), { Size = UDim2.fromScale(1, 1), BackgroundColor3 = T.bg, ClipsDescendants = true, Active = true }, anim)
round(win, 16)
local wStroke = mk(__D("+OT+2d/Cxsg"), { Color = WHITE, Thickness = 1.6, Transparency = 0.1 }, win)
local wGrad = mk(__D("+OTq38zJxMjD2Q"), {}, wStroke)
local function paintWinStroke()
wGrad.Color = ColorSequence.new({ ColorSequenceKeypoint.new(0, T.a1), ColorSequenceKeypoint.new(0.5, T.line), ColorSequenceKeypoint.new(1, T.a2) })
end
paintWinStroke()
win.MouseEnter:Connect(function() State.guiHover = true end)
win.MouseLeave:Connect(function() State.guiHover = false end)
local head = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, 48), BackgroundTransparency = 1, Active = true }, win)
local logo = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(32, 32), Position = UDim2.fromOffset(14, 8), BackgroundColor3 = WHITE }, head)
round(logo, 9)
local logoGrad = grad(logo, 45)
local logoScale = mk(__D("+OT+zszByA"), { Scale = 1 }, logo)
lbl(logo, { Text = __D("4+U"), Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center })
lbl(head, { Text = __D("4+j1jeX47w"), Size = UDim2.fromOffset(160, 18), Position = UDim2.fromOffset(54, 8), Font = Enum.Font.GothamBlack, TextSize = 15 })
lbl(head, { Text = __D("78HC1Y3r39jE2d6NjW8ajY3j6PWN5fjv"), Size = UDim2.fromOffset(200, 14), Position = UDim2.fromOffset(54, 27), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })
local pageTitle = lbl(head, { Text = "", Size = UDim2.new(1, -400, 1, 0), Position = UDim2.fromOffset(250, 0), Font = Enum.Font.GothamBold, TextSize = 15, TextColor3 = T.mut, TextXAlignment = Enum.TextXAlignment.Center })
accent(pageTitle, __D("+cjV2e7CwcLfng"))
local winTok, showWin = 0, nil
showWin = function(v)
winTok += 1
local my = winTok
if v then
holder.Visible = true
animScale.Scale = 0.88
anim.Position = UDim2.fromOffset(0, 24)
tw(animScale, 0.55, { Scale = 1 }, Enum.EasingStyle.Back)
tw(anim, 0.55, { Position = UDim2.fromOffset(0, 0) })
else
tw(animScale, 0.2, { Scale = 0.9 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
task.delay(0.2, function() if winTok == my then holder.Visible = false end end)
end
end
local function headBtn(txt, x, fn)
local b = mk(__D("+cjV2e/Y2dnCww"), {
Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, x, 0, 10), BackgroundColor3 = T.card, Text = txt,
Font = Enum.Font.GothamBold, TextSize = 14, TextColor3 = T.mut, AutoButtonColor = false,
}, head)
round(b, 8)
b.MouseEnter:Connect(function() tw(b, 0.15, { BackgroundColor3 = T.card2, TextColor3 = T.tx }) end)
b.MouseLeave:Connect(function() tw(b, 0.15, { BackgroundColor3 = T.card, TextColor3 = T.mut }) end)
b.MouseButton1Click:Connect(fn)
end
headBtn(__D("gA"), -68, function() showWin(false) end)
headBtn(__D("1Q"), -36, function() showWin(false) end)
local tabBar = mk(__D("/s7fwsHBxMPK69/MwMg"), {
Size = UDim2.new(1, -24, 0, 34), Position = UDim2.fromOffset(12, 48), BackgroundTransparency = 1,
ScrollBarThickness = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.X,
ScrollingDirection = Enum.ScrollingDirection.X,
}, win)
mk(__D("+OThxN7Z4czUwtjZ"), { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, tabBar)
mk(__D("69/MwMg"), { Size = UDim2.new(1, -24, 0, 1), Position = UDim2.fromOffset(12, 82), BackgroundColor3 = T.line }, win)
local body = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 1, -90), Position = UDim2.fromOffset(0, 90), BackgroundTransparency = 1 }, win)
local content = mk(__D("69/MwMg"), { Size = UDim2.new(1, -214, 1, 0), BackgroundTransparency = 1, ClipsDescendants = true }, body)
local dock = mk(__D("69/MwMg"), { Size = UDim2.new(0, 202, 1, -12), Position = UDim2.new(1, -208, 0, 0), BackgroundColor3 = T.panel }, body)
round(dock, 12)
local function makeDrag(handle)
local dragging, s0, o0 = false, nil, nil
handle.InputBegan:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
dragging, s0, o0 = true, i.Position, holder.Position
end
end)
track(UIS.InputChanged:Connect(function(i)
if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
local d = i.Position - s0
holder.Position = UDim2.new(o0.X.Scale, o0.X.Offset + d.X, o0.Y.Scale, o0.Y.Offset + d.Y)
end
end))
track(UIS.InputEnded:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
end))
end
makeDrag(head)
local fab = mk(__D("+cjV2e/Y2dnCww"), {
Size = UDim2.fromOffset(48, 48), Position = UDim2.new(1, -66, 0, 74), BackgroundColor3 = T.bg, Text = "",
AutoButtonColor = false, Visible = false, ZIndex = 40,
}, gui)
round(fab, 14)
local fabStroke = mk(__D("+OT+2d/Cxsg"), { Thickness = 2.2, Color = WHITE }, fab)
local fabGrad = grad(fabStroke)
lbl(fab, { Text = __D("4+U"), Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 15, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 41 })
do
local down, moved, i0, p0 = false, false, nil, nil
fab.InputBegan:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
down, moved, i0, p0 = true, false, i.Position, fab.Position
end
end)
track(UIS.InputChanged:Connect(function(i)
if down and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
local d = i.Position - i0
if d.Magnitude > 6 then moved = true end
if moved then fab.Position = UDim2.new(p0.X.Scale, p0.X.Offset + d.X, p0.Y.Scale, p0.Y.Offset + d.Y) end
end
end))
track(UIS.InputEnded:Connect(function(i)
if down and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
down = false
if not moved then showWin(not holder.Visible) end
end
end))
end
local pages, tabs, cur, curName = {}, {}, nil, nil
local refresh = {}
G.uiRefresh = function() for _, f in ipairs(refresh) do pcall(f) end end
UIHook.fn = G.uiRefresh
local function selectTab(name)
if curName == name then return end
curName = name
for n, t in pairs(tabs) do
local on = n == name
tw(t.bg, 0.25, { BackgroundTransparency = on and 0 or 1 })
tw(t.bar, 0.35, { Size = UDim2.new(on and 0.6 or 0, 0, 0, 3) })
tw(t.txt, 0.25, { TextColor3 = on and T.tx or T.mut })
local pg = pages[n]
if on then
pg.Visible = true
pg.GroupTransparency = 1
pg.Position = UDim2.fromOffset(0, 18)
tw(pg, 0.4, { GroupTransparency = 0, Position = UDim2.fromOffset(0, 0) })
else
pg.Visible = false
end
end
pageTitle.Text = name:upper()
end
local function page(name)
local cg = mk(__D("7szD28ze6t/C2N0"), { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Visible = false }, content)
local sf = mk(__D("/s7fwsHBxMPK69/MwMg"), {
Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ScrollBarThickness = 3,
CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
}, cg)
accent(sf, __D("/s7fwsHB78zf5MDMysjuwsHC354"), __D("zJ8"))
mk(__D("+OThxN7Z4czUwtjZ"), { Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder }, sf)
mk(__D("+OT9zMnJxMPK"), { PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 8), PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 16) }, sf)
pages[name] = cg
local b = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.fromOffset(string.len(name) * 8 + 26, 34), BackgroundTransparency = 1, Text = "", AutoButtonColor = false }, tabBar)
local bg = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 1, -4), BackgroundColor3 = T.card, BackgroundTransparency = 1 }, b)
round(bg, 9)
local bar = mk(__D("69/MwMg"), { Size = UDim2.new(0, 0, 0, 3), AnchorPoint = Vector2.new(0.5, 1), Position = UDim2.new(0.5, 0, 1, 0), BackgroundColor3 = WHITE }, b)
round(bar, 2) grad(bar)
local txt = lbl(b, { Text = name, Size = UDim2.new(1, 0, 1, -4), Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = T.mut, TextXAlignment = Enum.TextXAlignment.Center })
tabs[name] = { bg = bg, bar = bar, txt = txt }
b.MouseButton1Click:Connect(function() selectTab(name) end)
b.MouseEnter:Connect(function() if curName ~= name then tw(txt, 0.15, { TextColor3 = T.tx }) end end)
b.MouseLeave:Connect(function() if curName ~= name then tw(txt, 0.15, { TextColor3 = T.mut }) end end)
cur = sf
return sf
end
local function card(h)
local c = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, h), BackgroundColor3 = T.card }, cur)
round(c, 10)
local st = mk(__D("+OT+2d/Cxsg"), { Color = T.line, Transparency = 0.65 }, c)
local edge = mk(__D("69/MwMg"), { Size = UDim2.new(0, 3, 1, -16), Position = UDim2.fromOffset(0, 8), BackgroundColor3 = WHITE, BackgroundTransparency = 0.35 }, c)
round(edge, 2) grad(edge, 90)
c.MouseEnter:Connect(function() tw(c, 0.2, { BackgroundColor3 = T.card2 }) tw(st, 0.2, { Transparency = 0.2 }) tw(edge, 0.2, { BackgroundTransparency = 0 }) end)
c.MouseLeave:Connect(function() tw(c, 0.2, { BackgroundColor3 = T.card }) tw(st, 0.2, { Transparency = 0.65 }) tw(edge, 0.2, { BackgroundTransparency = 0.35 }) end)
return c
end
local function section(t)
local f = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1 }, cur)
lbl(f, { Text = t:upper(), Size = UDim2.new(1, -4, 0, 16), Position = UDim2.fromOffset(2, 8), Font = Enum.Font.GothamBlack, TextSize = 11, TextColor3 = T.mut })
local ln = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, 1), Position = UDim2.new(0, 0, 1, -2), BackgroundColor3 = WHITE, BackgroundTransparency = 0.7 }, f)
grad(ln)
end
local function toggle(t, flag, desc, onSet)
local c = card(desc and 54 or 42)
lbl(c, { Text = t, Size = UDim2.new(1, -78, 0, 18), Position = UDim2.fromOffset(16, desc and 9 or 12) })
if desc then
lbl(c, { Text = desc, Size = UDim2.new(1, -78, 0, 14), Position = UDim2.fromOffset(16, 29), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })
end
local trk = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(44, 24), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0), BackgroundColor3 = T.off }, c)
round(trk)
local glow = mk(__D("+OT+2d/Cxsg"), { Color = WHITE, Thickness = 2, Transparency = 1 }, trk)
local gg = mk(__D("+OTq38zJxMjD2Q"), {}, glow)
GL[#GL + 1] = gg
gg.Color = ColorSequence.new(T.a1, T.a2)
local fill = mk(__D("69/MwMg"), { Size = UDim2.fromScale(1, 1), BackgroundColor3 = WHITE, BackgroundTransparency = 1 }, trk)
round(fill) grad(fill)
local knob = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(18, 18), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0), BackgroundColor3 = WHITE, ZIndex = 3 }, trk)
round(knob)
local function paint(instant)
local on = Flags[flag] == true
local d = instant == true and 0 or 0.3
tw(fill, d, { BackgroundTransparency = on and 0 or 1 })
tw(glow, d, { Transparency = on and 0.35 or 1 })
tw(knob, d, { Position = on and UDim2.new(1, -21, 0.5, 0) or UDim2.new(0, 3, 0.5, 0) }, Enum.EasingStyle.Back)
end
paint(true)
refresh[#refresh + 1] = paint
local hit = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
hit.MouseButton1Click:Connect(function()
setFlag(flag, not Flags[flag])
paint()
notify(t .. (Flags[flag] and __D("l43BxMrMycI") or __D("l43JyN7BxMrMycI")))
if onSet then task.spawn(onSet, Flags[flag]) end
end)
end
local function slider(t, key, lo, hi, step, suffix, onChange)
step = step or 1
local pg = cur
local c = card(58)
lbl(c, { Text = t, Size = UDim2.new(1, -104, 0, 18), Position = UDim2.fromOffset(16, 9) })
local val = lbl(c, { Size = UDim2.fromOffset(84, 18), Position = UDim2.new(1, -98, 0, 9), TextXAlignment = Enum.TextXAlignment.Right, Font = Enum.Font.GothamBold })
accent(val, __D("+cjV2e7CwcLfng"))
local bar = mk(__D("69/MwMg"), { Size = UDim2.new(1, -32, 0, 6), Position = UDim2.fromOffset(16, 38), BackgroundColor3 = T.off }, c)
round(bar)
local fill = mk(__D("69/MwMg"), { Size = UDim2.fromScale(0, 1), BackgroundColor3 = WHITE }, bar)
round(fill) grad(fill)
local knob = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(14, 14), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), BackgroundColor3 = WHITE, ZIndex = 3 }, bar)
round(knob)
local function show()
local v = CFG[key]
local rel = math.clamp((v - lo) / (hi - lo), 0, 1)
fill.Size = UDim2.fromScale(rel, 1)
knob.Position = UDim2.fromScale(rel, 0.5)
val.Text = string.format(__D("iMo"), v) .. (suffix or "")
end
show()
refresh[#refresh + 1] = show
local dragging = false
local function setX(x)
local rel = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
CFG[key] = math.clamp(lo + math.floor((hi - lo) * rel / step + 0.5) * step, lo, hi)
show()
if onChange then onChange(CFG[key]) end
end
local hit = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.new(1, -16, 0, 28), Position = UDim2.fromOffset(8, 27), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
hit.InputBegan:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
dragging = true
pg.ScrollingEnabled = false
tw(knob, 0.15, { Size = UDim2.fromOffset(19, 19) })
setX(i.Position.X)
end
end)
track(UIS.InputChanged:Connect(function(i)
if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then setX(i.Position.X) end
end))
track(UIS.InputEnded:Connect(function(i)
if dragging and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
dragging = false
pg.ScrollingEnabled = true
tw(knob, 0.2, { Size = UDim2.fromOffset(14, 14) })
save()
end
end))
end
local function button(t, fn, primary, opt)
opt = opt or {}
local c = mk(__D("+cjV2e/Y2dnCww"), {
Size = opt.size or UDim2.new(1, 0, 0, 40), Position = opt.pos or UDim2.new(),
BackgroundColor3 = primary and WHITE or T.card, Text = "", AutoButtonColor = false,
}, opt.parent or cur)
round(c, 10)
if primary then grad(c, 15) else mk(__D("+OT+2d/Cxsg"), { Color = T.line, Transparency = 0.65 }, c) end
lbl(c, { Text = t, Size = UDim2.new(1, -36, 1, 0), Position = UDim2.fromOffset(16, 0), Font = Enum.Font.GothamBold, TextColor3 = primary and Color3.fromRGB(20, 14, 12) or T.tx, ZIndex = 3 })
local sc = mk(__D("+OT+zszByA"), { Scale = 1 }, c)
c.MouseEnter:Connect(function()
if not primary then tw(c, 0.2, { BackgroundColor3 = T.card2 }) else tw(sc, 0.2, { Scale = 1.015 }) end
end)
c.MouseLeave:Connect(function()
if not primary then tw(c, 0.2, { BackgroundColor3 = T.card }) end
tw(sc, 0.15, { Scale = 1 })
end)
c.MouseButton1Down:Connect(function() tw(sc, 0.1, { Scale = 0.97 }) end)
c.MouseButton1Up:Connect(function() tw(sc, 0.25, { Scale = 1 }, Enum.EasingStyle.Back) end)
c.MouseButton1Click:Connect(function()
task.spawn(function()
local ok, e = pcall(fn)
if not ok then notify(__D("6N/fwpeN") .. tostring(e):sub(1, 50)) end
end)
end)
return c
end
local function pair(ta, fa, tb, fb)
local r = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, 40), BackgroundTransparency = 1 }, cur)
button(ta, fa, false, { parent = r, size = UDim2.new(0.5, -3, 1, 0), pos = UDim2.new(0, 0, 0, 0) })
button(tb, fb, false, { parent = r, size = UDim2.new(0.5, -3, 1, 0), pos = UDim2.new(0.5, 3, 0, 0) })
end
local function dropdown(t, getOptions, key, onSet)
local c = card(42)
c.ClipsDescendants = true
lbl(c, { Text = t, Size = UDim2.new(0.5, -16, 0, 42), Position = UDim2.fromOffset(16, 0) })
local curL = lbl(c, { Text = tostring(CFG[key]), Size = UDim2.new(0.5, -44, 0, 42), Position = UDim2.fromScale(0.5, 0), TextXAlignment = Enum.TextXAlignment.Right, Font = Enum.Font.GothamBold })
accent(curL, __D("+cjV2e7CwcLfng"))
local arrow = lbl(c, { Text = __D("2w"), Size = UDim2.fromOffset(20, 42), Position = UDim2.new(1, -30, 0, 0), Font = Enum.Font.GothamBold, TextColor3 = T.mut, TextXAlignment = Enum.TextXAlignment.Center })
local list = mk(__D("/s7fwsHBxMPK69/MwMg"), {
Size = UDim2.new(1, -20, 0, 0), Position = UDim2.fromOffset(10, 46), BackgroundTransparency = 1,
ScrollBarThickness = 2, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
}, c)
mk(__D("+OThxN7Z4czUwtjZ"), { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, list)
local open = false
local function close()
open = false
tw(c, 0.25, { Size = UDim2.new(1, 0, 0, 42) })
tw(arrow, 0.25, { Rotation = 0 })
end
local function build()
for _, ch in ipairs(list:GetChildren()) do if ch:IsA(__D("+cjV2e/Y2dnCww")) then ch:Destroy() end end
local opts = type(getOptions) == __D("y9jDztnEwsM") and getOptions() or getOptions
for _, o in ipairs(opts) do
local sel = o == CFG[key]
local b = mk(__D("+cjV2e/Y2dnCww"), {
Size = UDim2.new(1, -4, 0, 26), BackgroundColor3 = sel and T.card2 or T.bg, Text = __D("jY0") .. o,
Font = Enum.Font.GothamMedium, TextSize = 12, TextColor3 = sel and T.a1 or T.tx,
TextXAlignment = Enum.TextXAlignment.Left, AutoButtonColor = false,
}, list)
round(b, 6)
b.MouseButton1Click:Connect(function()
CFG[key] = o
save()
curL.Text = o
close()
notify(t .. __D("l40") .. o)
if onSet then task.spawn(onSet, o) end
end)
end
return #opts
end
local hit = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.new(1, 0, 0, 42), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
hit.MouseButton1Click:Connect(function()
if open then close() return end
open = true
local n = build()
local h = math.min(math.max(n, 1), 6) * 29
list.Size = UDim2.new(1, -20, 0, h)
tw(c, 0.3, { Size = UDim2.new(1, 0, 0, 52 + h) })
tw(arrow, 0.3, { Rotation = 180 })
end)
refresh[#refresh + 1] = function() curL.Text = tostring(CFG[key]) end
end
local function input(t, placeholder, get, set)
local c = card(42)
lbl(c, { Text = t, Size = UDim2.new(1, -160, 1, 0), Position = UDim2.fromOffset(16, 0) })
local b = mk(__D("+cjV2e/C1Q"), {
Size = UDim2.fromOffset(130, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
BackgroundColor3 = T.bg, Text = tostring(get()), PlaceholderText = placeholder, PlaceholderColor3 = T.mut,
TextColor3 = T.tx, Font = Enum.Font.GothamMedium, TextSize = 12, ClearTextOnFocus = false, ZIndex = 6,
}, c)
round(b, 7)
local st = mk(__D("+OT+2d/Cxsg"), { Color = T.line }, b)
b.Focused:Connect(function() tw(st, 0.2, { Color = T.a1 }) end)
b.FocusLost:Connect(function()
tw(st, 0.2, { Color = T.line })
set(b.Text)
b.Text = tostring(get())
end)
refresh[#refresh + 1] = function() if not b:IsFocused() then b.Text = tostring(get()) end end
return b
end
local function infoCard(h)
local c = card(h)
return lbl(c, {
Size = UDim2.new(1, -32, 1, -16), Position = UDim2.fromOffset(16, 8), TextWrapped = true,
TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None, Font = Enum.Font.Gotham, TextSize = 12,
})
end
local function listBox()
local f = mk(__D("69/MwMg"), { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, cur)
mk(__D("+OThxN7Z4czUwtjZ"), { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, f)
return f
end
local function fill(box, fn)
for _, ch in ipairs(box:GetChildren()) do if ch:IsA(__D("6tjE4s/HyM7Z")) then ch:Destroy() end end
local prev = cur
cur = box
fn()
cur = prev
end
local stopAll, unload, applyFlagSet
applyFlagSet = function(set)
for k, v in pairs(Flags) do if v == true then Flags[k] = false end end
for k, v in pairs(set) do if v == true then Flags[k] = true end end
save()
local h = G.hum()
if h and not Flags.speed then h.WalkSpeed = 16 end
if h and not Flags.jump then h.JumpPower = 50 end
G.setWhite(Flags.whitescreen == true)
for _, f in ipairs(refresh) do pcall(f) end
end
stopAll = function()
applyFlagSet({})
G.cancelTween() G.hold(false)
State.fleeing, State.paused = false, false
say(__D("+djJwo3dzN/MycI"))
notify(__D("+djJwo3dzN/MycI"))
end
unload = function()
if genv.NexusHubSession == SESSION then genv.NexusHubSession = nil end
for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
table.clear(conns)
G.cancelTween()
pcall(G.hold, false)
pcall(function() local r = G.root() local f = r and r:FindFirstChild(__D("48jV2N7rwdQ")) if f then f:Destroy() end end)
G.setWhite(false)
pcall(G.stopSpectate)
pcall(function() G.espFolder:Destroy() end)
pcall(function() gui:Destroy() end)
pcall(function() local bl = Lighting:FindFirstChild(__D("48jV2N7l2M/vwdjf")) if bl then bl:Destroy() end end)
end
genv.NexusHubUnload = unload
local PRESETS = {
[__D("68zfwI3JyI3DQNvIwQ")] = { __D("y8zfwA"), __D("zNjZwszZ2czOxg"), __D("zNjZws/Y3sI"), __D("3sbEwcHy1w"), __D("3sbEwcHy1Q"), __D("y8HIyA") },
[__D("7Ovm")] = { __D("y8zfwA"), __D("zNjZwszZ2czOxg"), __D("zNjZws/Y3sI"), __D("y8HIyA"), __D("3dvd8srYzN/J"), __D("2sXE2cjezt/IyMM"), __D("zNjZwt/Ix8LEww") },
[__D("78Le3g")] = { __D("y8zfwPLPwt7e"), __D("zNjZwszZ2czOxg"), __D("zNjZws/Y3sI"), __D("3sbEwcHy1w"), __D("3sbEwcHy1Q"), __D("y8HIyA") },
[__D("7sxKzN+NxMHFzN4")] = { __D("xdjD2fLezMTB"), __D("xdjD2fLGxNne2MPI"), __D("xdjD2fLd38jFxN7Zwt/Ezg"), __D("xdjD2fLAxN/Mysg"), __D("wMTfzMrI8srIzN8"), __D("wMTfzMrI8t7Fwt0"), __D("xsTZ8s7M2c7F"), __D("xN7B8tnd"), __D("yN7d8sTewczDyQ") },
[__D("7sxKzN+Ny9/Y2cze")] = { __D("y9/YxNnyxdjD2Q"), __D("y9/YxNne"), __D("yN7d8svf2MTZ"), __D("zMHI39nyz8Le3g") },
}
local PROFILE_NAMES = { __D("68zfwI3JyI3DQNvIwQ"), __D("7Ovm"), __D("78Le3g"), __D("7sxKzN+NxMHFzN4"), __D("7sxKzN+Ny9/Y2cze"), __D("/sHC2Y2c"), __D("/sHC2Y2f"), __D("/sHC2Y2e") }
local function loadProfile(name)
local set = {}
if PRESETS[name] then
for _, k in ipairs(PRESETS[name]) do set[k] = true end
else
set = CFG.Profiles[name]
if type(set) ~= __D("2czPwcg") then notify(name .. __D("jcje2UyN28zXxMI")) return end
end
applyFlagSet(set)
notify(__D("/cjfy8TBjc7M39/IyszJwpeN") .. name)
end
local function saveProfile(name)
if PRESETS[name] then notify(__D("6N7OwsHFzI3YwI3+wcLZjd3M38yN3szB28zf")) return end
local set = {}
for k, v in pairs(Flags) do if v == true then set[k] = true end end
CFG.Profiles[name] = set
save()
notify(__D("/szB28KNyMCN") .. name)
end
local playersInfo, ptInfo, srvInfo, ptLabels, islandBox, locBox
page(__D("68zfwA"))
section(__D("4MLJwo3M2NnCwEzZxM7C"))
toggle(__D("68zXyN+N2djJwo3ewtfEw8XC"), __D("zNjZwvLMwcE"), __D("4MTe3ljI3oGNy8zfwIGNz8Le3sjegY3PzFfegY3L39jZzN6BjczfwMzegY3BwsfMjciNxNnIw94"))
section(__D("40DbyME"))
toggle(__D("7NjZwo3rzN/AjeHI28jB"), __D("y8zfwA"), __D("/cjKzI3MjdzYyN7ZjcnCjd7I2I3DQNvIwY3IjcvM38DM"))
input(__D("40DbyMGNzMHbwg"), __D("n5WdnQ"), function() return CFG.TargetLevel end, function(v)
local n = tonumber(v)
if n and n > 0 then CFG.TargetLevel = math.floor(n) save() end
end)
toggle(__D("+d/CzszfjcnIjf7IzI3ewtfEw8XC"), __D("zNjZwt7IzA"), __D("/sjMjZ+Nw8KNw0DbyMGNmp2djciN/sjMjZ6Nw8KNnJidnQ"))
section(__D("/sjAjdzYyN7Z"))
toggle(__D("68zfwI3Jwo3AzMTejd3fXtXEwMI"), __D("y8zfwPLDyMzf"), __D("7NnMzsyN3NjMwdzYyN+NxMPEwMTKwo3dyN/Zwo3JyI3bws5H"))
slider(__D("7MHOzMPOyI3JzI3P2N7OzA"), __D("48jM3//Mw8rI"), 50, 1500, 50, __D("jd7Z"))
section(__D("4MzI3tnfxMw"))
toggle(__D("68zfwMzfjcDMyN7Z38TM"), __D("wMze2cjf1A"), __D("7NnMzsyNzsLAjcKN2cTdwo3JyI3M38DMjcjezsLBxcTJwg"))
dropdown(__D("7N/AzI3JzI3AzMje2d/EzA"), { __D("4MjByMg"), __D("/trC38k"), __D("78HC1Y3r39jE2Q"), __D("6tjD") }, __D("4Mze2cjf1PrIzN3Cww"))
section(__D("4MzZyN/EzME"))
toggle(__D("68zfwI3JyI3AzNnI38TMwQ"), __D("wMzZyN/EzME"), __D("+8zEjczZRI3C3o3Aws/ejcnCjcDM2cjfxMzBjcjezsLBxcTJwg"))
dropdown(__D("4MzZyN/EzME"), { __D("4t7ewt4"), __D("6M7Zwt3BzN7AzA"), __D("7szOzNg") }, __D("4MzZyN/EzME"))
section(__D("4tjZ38Le"))
toggle(__D("7NjZwo3vzFfe"), __D("zsXI3tk"), __D("+8zEjcnIjc/MV43IwI3PzFc"))
toggle(__D("6MHE2ciN5djD2cjf"), __D("yMHE2cg"), __D("/cjKzI3MjdzYyN7ZjciNwMzZzI3pxMzPwcKBjenIzMPJ38iNyI3438/Mww"))
toggle(__D("6MHE2ciXjdnfws7M343JyI3eyN/byN+N3siNw07CjczOxczf"), __D("yMHE2cjyxcLd"))
page(__D("7sLAz8zZyA"))
section(__D("7NnM3NjI"))
toggle(__D("7NjZwo3s2dnMzsaNheP97t6N3cjf2cKE"), __D("zNjZwszZ2czOxg"), __D("78zZyI3eyMCNwMLbyN+N28LORw"))
toggle(__D("5czGxI3v2N7CjczY2cLATNnEzsI"), __D("zNjZws/Y3sI"), __D("4cTKzI3Cje/Y3sKN3sjA3d/IjdzYyI3OzMTf"))
dropdown(__D("7N/AzA"), { __D("4MjByMg"), __D("/trC38k"), __D("78HC1Y3r39jE2Q"), __D("6tjD") }, __D("+sjM3cLD"), function() G.equip() end)
dropdown(__D("4MLJwo3JyI3M2czc2Mg"), { __D("7NjZwg"), __D("/8jAwtnI"), __D("+cLCwQ"), __D("7sHE3NjI") }, __D("7NnZzM7G4MLJyA"))
slider(__D("6cTe2U/DzsTMjczOxMDMjcnCjeP97g"), __D("5cLbyN8"), 0, 30, 1, __D("jd7Z"))
slider(__D("7MHOzMPOyI3Jwo3M2czc2Mg"), __D("7NnZzM7G/8zDysg"), 10, 120, 5, __D("jd7Z"))
slider(__D("+8jBws7EyczJyI3Jwo3JyN7Bws7MwMjD2cI"), __D("+drIyMP+3cjIyQ"), 100, 400, 10, "")
section(__D("/sbEwcHejczY2cLATNnEzsze"))
toggle(__D("/sbEwcGN9w"), __D("3sbEwcHy1w"))
toggle(__D("/sbEwcGN9Q"), __D("3sbEwcHy1Q"))
toggle(__D("/sbEwcGN7g"), __D("3sbEwcHyzg"))
toggle(__D("/sbEwcGN+w"), __D("3sbEwcHy2w"))
toggle(__D("/sbEwcGN6w"), __D("3sbEwcHyyw"))
slider(__D("5MPZyN/bzMHCjcjD2d/Ijd7GxMHB3g"), __D("/sbEwcHpyMHM1A"), 0.2, 3, 0.1, __D("jd4"))
section(__D("/sLP38jbxNtHw87EzA"))
toggle(__D("69jKxN+NzsLAjdvEycyNz8zE1cw"), __D("y8HIyA"), __D("/sLPyI3d38KNzMHZwo3IjdvCwdnMjdzYzMPJwo3MjdvEycyN38jO2N3I38zf"))
slider(__D("69jKxN+NzM/MxNXCjcnI"), __D("68HIyP3O2Q"), 5, 60, 1, __D("iA"))
slider(__D("+8LB2czfjczOxMDMjcnI"), __D("68HIyP/I3tjAyA"), 50, 100, 1, __D("iA"))
dropdown(__D("7MKNy9jKxN8"), { __D("/tjPxN8"), __D("+d/CzszfjcnIjd7I39vI3w") }, __D("68HIyOzO2cTCww"))
page(__D("78Le3g"))
section(__D("7NjZwo3vwt7e"))
dropdown(__D("78Le3g"), function() return BOSSES[SEA] or {} end, __D("78Le3g"))
toggle(__D("7NjZwo3rzN/Aje/C3t4"), __D("y8zfwPLPwt7e"), __D("+8zEjczZRI3Cjc/C3t6NyN7OwsHFxMnCjciNzNnMzsw"))
section(__D("7sxKzN+N2d/CzszDycKNyciN3sjf28jf"))
toggle(__D("38Td8sTDyd/M"), __D("xcLd8sTDyd/M"))
toggle(__D("6cLYysWN5sTDyg"), __D("xcLd8sbM2duf"))
toggle(__D("7szGyI3938TDzsg"), __D("xcLd8sbM2duc"))
toggle(__D("6czfxs/IzN/J"), __D("xcLd8snM38bPyMzfyQ"))
toggle(__D("/sLYwY3/yMzdyN8"), __D("xcLd8t7C2MHfyMzdyN8"))
toggle(__D("no3o3t3MyczejeHIw8lM38TM3g"), __D("xcLd8t7awt/J3g"))
toggle(__D("4djMjc7FyMTM"), __D("xcLd8svYwcHAwsLD"))
button(__D("+d/CzszfjcnIjd7I39vI343MysLfzA"), function() G.hop() end)
section(__D("/8zEyY2FzN7exN7ZyMPZyIQ"))
toggle(__D("7NjZwo3/zMTJ"), __D("38zEyQ"), __D("/sjByM7EwsPMjcKNzsXE3Y3IjczZzM7MjdnYycKN3NjMw8nCjcyN38zEyY3OwsDISsw"))
dropdown(__D("7sXE3Y3JzI3fzMTJ"), { __D("68HMwMg"), __D("5M7I"), __D("/NjMxsg"), __D("4cTKxdk"), __D("6czfxg"), __D("/t3Eycjf"), __D("/9jAz8HI"), __D("4MzKwMw"), __D("79jJycXM"), __D("/szDyQ") }, __D("/8zEye7FxN0"))
page(__D("5MHFzN4"))
section(__D("6cjZyM7Zwt8"))
for _, def in ipairs(G.ISLANDS) do toggle(__D("7NvE3szfl40") .. def.label, __D("2szZzsXy") .. def.key, __D("48LZxMvEzsyN3NjMw8nCjczdzN/IzsjfjcPI3tnIjd7I39vI3w")) end
toggle(__D("6P79jcnM3o3EwcXM3g"), __D("yN7d8sTewczDyQ"), __D("4MLe2d/MjcPCwMiNyI3JxN7ZT8POxMw"))
section(__D("7sxKzN+NxMHFzI3DzNvIyszDycKNhf7IzI2ehA"))
for _, def in ipairs(G.ISLANDS) do toggle(__D("7sxKzN+N") .. def.label, __D("xdjD2fI") .. def.key, __D("7sLA3d/MjcKNz8zfzsKBjcPM28jKzI3IjdvMxI3M2USNzI3EwcXM")) end
toggle(__D("4MTfzMrIwJeN3cjKzN+NyMPK38jDzMrIwA"), __D("wMTfzMrI8srIzN8"), __D("7MKNzM7FzN+NzI3gxN/MysjAgY3bzMSNzNlEjcyNyMPK38jDzMrIwI3M19jB"))
toggle(__D("4MTfzMrIwJeNxN+NTY3BwsfM"), __D("wMTfzMrI8t7Fwt0"), __D("7MKNzM7FzN+NzI3gxN/MysjAgY3bzMSNzMKN28jDycjJwt+NyI3OwsDd38yNy9/Y2cw"))
toggle(__D("48zbyMrM343M2NnCwMzZxM7MwMjD2cg"), __D("xdjD2fLezMTB"), __D("7sLA3d/MjcKNz8zfzsKNyI3DzNvIysyNzNlEjczOxczfjcyNxMHFzA"))
toggle(__D("+cjByN3C39nM343Mwo3MzsXM3w"), __D("xN7B8tnd"), __D("+8zEjczZRI3MjcTBxcyNzN7exMCN3NjIjcjBzI3M3czfyM7I3w"))
dropdown(__D("6cTfyEpOwg"), { __D("48Lf2cg"), __D("/tjB"), __D("4cje2cg"), __D("4sje2cg") }, __D("/szEwenE3w"))
slider(__D("+8jBws7EyczJyI3Jwo3PzN/Owg"), __D("/szEwf7dyMjJ"), 60, 260, 10, "")
slider(__D("6cTe2U/DzsTMjcnM3o3EwcXM3g"), __D("5N7BzMPJ6szd"), 0, 400, 25, __D("jd7Z"))
slider(__D("6cTe2U/DzsTMjcBM1cTAzA"), __D("/szEweDM1Q"), 10000, 200000, 5000, __D("jd7Z"))
input(__D("78zfzsI"), __D("78jM3tmN5djD2cjf"), function() return CFG.Boat end, function(v) if v ~= "" then CFG.Boat = v save() end end)
section(__D("5MHFzN6NyMPOwsPZ38zJzN6NzMrC38w"))
islandBox = listBox()
section(__D("/sjMje/IzN7Z3g"))
toggle(__D("7sxKzN+N/sjMje/IzN7Z3g"), __D("z8jM3tnyxdjD2Q"), __D("7sLA3d/MjcKNz8zfzsKNyI3DzNvIysyN3d/CztjfzMPJwg"))
toggle(__D("7sxKzN+N+cjf38Lf3sXM38Y"), __D("z8jM3tny3sXM38Y"), __D("7sLA3d/MjcKNz8zfzsKNyI3DzNvIysyN3d/CztjfzMPJwg"))
toggle(__D("7sxKzN+N4cjbxMzZxczD"), __D("z8jM3tnywcjbxA"), __D("7sLA3d/MjcKNz8zfzsKNyI3DzNvIysyN3d/CztjfzMPJwg"))
page(__D("5sTZ3tjDyA"))
section(__D("78TOxcLejcnMjcTBxcw"))
toggle(__D("/cjKzN+Nwt6Nz8TOxcLejcnMjebE2d7Yw8g"), __D("xsTZ8s7M2c7F"), __D("+8zEjczZRI3MjcTBxcyNyI3dyN/eyMrYyI3Ijd3IysyNwt6Nz8TOxcLejd7C18TDxcI"))
button(__D("4cTe2czfjcLPx8jZwt6NycyNxMHFzI3Dwo3OwsPewsHIjYXrlIQ"), function()
local isl = G.findIsland(G.ISLANDS[1])
if not isl then notify(__D("5MHFzI3mxNne2MPIjcNOwo3I3tlMjcPI3tnIjd7I39vI3w")) return end
notify(G.kitDump(isl) .. __D("jcLPx8jZwt6NwcTe2czJwt6Nw8KNzsLD3sLByA"))
end)
page(__D("69/Y2cze"))
section(__D("7sLByNnM"))
toggle(__D("/cjKzN+Ny9/Y2czejcPCjc7FTsI"), __D("y9/YxNne"), __D("/cjKzI3IjcrYzN/JzI3ewtfEw8XC"))
toggle(__D("7sxKzMnC343JyI3L39jZzA"), __D("y9/YxNnyxdjD2Q"), __D("+d/CzsyNyciN3sjf28jfjczZRI3MzsXM343YwMyNy9/Y2cw"))
toggle(__D("6P79jcnIjcvf2NnM3g"), __D("yN7d8svf2MTZ"))
section(__D("4cLHzA"))
toggle(__D("7sLA3d/M343L39jZzI3JzI3BwsfM"), __D("3sXC3cvf2MTZ"), __D("7sLDy8jfyI3MjcHCx8yNzI3OzMnMjZ6djd7IytjDycLe"))
dropdown(__D("69/Y2cyNycjeyMfMycw"), G.FRUIT_NAMES, __D("/sXC3evf2MTZ"))
toggle(__D("69/Y2cyNzMHIzNle38TM"), __D("38zDycvf2MTZ"), __D("7sLA3d/MjZyN3cLfjcDEw9jZwg"))
section(__D("7l7JxMrC3g"))
input(__D("7l7JxMrC3o2F3sjdzN/Ijc7CwI3bQN/K2MHMhA"), __D("7uLpnIHu4umf"), function() return CFG.Codes end, function(v) CFG.Codes = v save() end)
button(__D("/8jeyszZzN+Nzl7JxMrC3o3MysLfzA"), function()
local n = G.redeemAll()
notify(n > 0 and (n .. __D("jc5eycTKwoXehI3Iw9vEzMnC3g")) or __D("48jDxdjAjc5eycTKwo3DzI3BxN7ZzA"))
end, true)
toggle(__D("/8jeyszZzN+NzMKNyMPZ38zf"), __D("zNjZwt/IycjIwA"))
page(__D("/dv9"))
section(__D("58LKzMnC38jejcPCjd7I39vI3w"))
playersInfo = infoCard(150)
dropdown(__D("58LKzMnC3w"), G.playerNames, __D("+czfysjZ/cHM1Mjf"))
pair(__D("+cjByN3C39nM343M2USNyMHI"), function()
local p = G.targetPlayer()
notify(p and (G.tpToPlayer(p) and __D("+cjByN3C39nMycI") or __D("6MHIjcNOwo3I3tlMjcnE3t3Cw0DbyME")) or __D("6N7OwsHFzI3YwI3HwsrMycLf"))
end, __D("6N7dyM7ZzN8"), function()
local p = G.targetPlayer()
notify(p and (G.spectate(p) and __D("6N7dyM7ZzMPJwo0") .. p.DisplayName or __D("6MHIjcNOwo3I3tlMjcnE3t3Cw0DbyME")) or __D("6N7OwsHFzI3YwI3HwsrMycLf"))
end)
button(__D("/czfzN+NyciNyN7dyM7ZzN8"), function() G.stopSpectate() notify(__D("7k/AyN/MjcPC38DMwQ")) end)
section(__D("/d/C2chKTsKNzsLD2d/MjcfCyszJwt/I3g"))
toggle(__D("7MHI39nMjcnIjcfCyszJwt+N3cjf2cI"), __D("3dvd8srYzN/J"), __D("7NvE3syNyI3fyMzKyI3c2MzDycKNzMHK2ETAjc7FyMrMjd3I39nC"))
toggle(__D("/czY3szfjcKNy8zfwI3OwsCNx8LKzMnC343dyN/Zwg"), __D("3dvd8t3M2N7I"), __D("/8jZwsDMjdzYzMPJwo3IwciN3siNzMvM3tnM3w"))
slider(__D("6cTe2U/DzsTMjcnIjczByN/ZzA"), __D("48jM3+zByN/Z"), 30, 400, 10, __D("jd7Z"))
dropdown(__D("7MKNzMHI39nM3w"), { __D("7NvE3szf"), __D("/tjPxN8"), __D("+d/CzszfjcnIjd7I39vI3w") }, __D("/dvd7M7ZxMLD"))
section(__D("+8Te2MzB"))
toggle(__D("6P79jcnIjcfCyszJwt/I3g"), __D("yN7d8t3BzNTI3w"), __D("48LAyIGNw0DbyMGBjcnE3tlPw87EzI3IjdvEycw"))
page(__D("/cLD2cLe"))
ptInfo = infoCard(40)
ptLabels = {}
for _, st in ipairs(G.STATS) do
local c = card(46)
ptLabels[st.key] = lbl(c, { Text = st.label, Size = UDim2.new(1, -220, 1, 0), Position = UDim2.fromOffset(16, 0) })
local tb = mk(__D("+cjV2e/C1Q"), {
Size = UDim2.fromOffset(70, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -96, 0.5, 0),
BackgroundColor3 = T.bg, Text = tostring(CFG.Points[st.key] or 0), PlaceholderText = __D("nYCenZ2d"), PlaceholderColor3 = T.mut,
TextColor3 = T.tx, Font = Enum.Font.GothamMedium, TextSize = 12, ClearTextOnFocus = false, ZIndex = 6,
}, c)
round(tb, 7)
local sk = mk(__D("+OT+2d/Cxsg"), { Color = T.line }, tb)
tb.Focused:Connect(function() tw(sk, 0.2, { Color = T.a1 }) end)
tb.FocusLost:Connect(function()
tw(sk, 0.2, { Color = T.line })
local n = tonumber(tb.Text)
if n then CFG.Points[st.key] = math.clamp(math.floor(n), 0, 3000) save() end
tb.Text = tostring(CFG.Points[st.key])
end)
refresh[#refresh + 1] = function() if not tb:IsFocused() then tb.Text = tostring(CFG.Points[st.key]) end end
local add = mk(__D("+cjV2e/Y2dnCww"), {
Size = UDim2.fromOffset(76, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
BackgroundColor3 = WHITE, Text = __D("7sLBws7M3w"), Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = Color3.fromRGB(20, 14, 12),
AutoButtonColor = false, ZIndex = 6,
}, c)
round(add, 7) grad(add, 15)
add.MouseButton1Click:Connect(function()
task.spawn(function()
local goal = CFG.Points[st.key] or 0
local lv = G.statLevel(st.key)
local n = math.min(lv and (goal - lv) or goal, G.freePoints())
if n > 0 and G.addPoints(st.key, n) then notify((__D("iN6XjYaIyY3dwsPZwt4")):format(st.label, n))
else notify(st.label .. __D("l43DzMnMjcyNzsLBws7M3w")) end
end)
end)
end
button(__D("7sLBws7M343IwI3ZwsnC3o2FzNlEjcyNwMjZzIQ"), function()
local used = G.applyPoints()
notify(used > 0 and (__D("hojJjd3Cw9nC3o3JxN7Z38TP2EDJwt4")):format(used) or __D("/sjAjd3Cw9nC3o3BxNvfyN6NwtiNwMjZzN6NzNnEw8rEycze"))
end, true)
toggle(__D("7NjZwo3dwsPZwt6NzMKN2N3M3w"), __D("zNjZwt3CxMPZ3g"), __D("6cTe2d/Ez9jEjcLejd3Cw9nC3o3DwtvC3o3M2USNzI3AyNnM"))
page(__D("6NXZ38w"))
section(__D("/8xKzA"))
toggle(__D("7sLA3d/M343/zErMjfufgvue"), __D("38zOyPLY3co"))
toggle(__D("/8xKzI37mQ"), __D("38zOyPLbmQ"), __D("+d/CzsyNyciN3sjf28jfjczZRI3MjcHYzI3OxcjEzI3IjczbzMNKzA"))
section(__D("5czGxA"))
button(__D("5czGxI37nI2F79jewo2GjerI3d3ChA"), function() G.invoke({ __D("79jU5czGxA"), __D("79jewg") }) G.invoke({ __D("79jU5czGxA"), __D("6sjd3cI") }) end)
button(__D("5czGxI37n42F4s/eyN/bzNnEwsOE"), function() G.invoke({ __D("5sjD+czBxg"), __D("/tnM39k") }) G.invoke({ __D("5sjD+czBxg"), __D("79jU") }) end)
section(__D("/NjI3tnejcnIjcTZyMA"))
toggle(__D("7unml43OzMDEw8XCjerCwsk"), __D("zsnG8srCwsk"), __D("+8zEjd3M38yNwo3+yMyNno3IjcvM143MjdzYyN7Z"))
toggle(__D("7unml43OzMDEw8XCjejbxME"), __D("zsnG8sjbxME"), __D("+8zEjd3M38yNwo3+yMyNno3IjcvM143MjdzYyN7Z"))
toggle(__D("/sbYwcGN6tjE2czf"), __D("3sbYwcE"), __D("+8zEjd3M38yNwo3+yMyNno3IjcvM143MjdzYyN7Z"))
toggle(__D("/szDytjEw8iN7N/Z"), __D("3szDytjEw8g"), __D("+8zEjd3M38yNwo3+yMyNno3Ijc7CwN3fzA"))
toggle(__D("+fnmjYXO38zL2YQ"), __D("2dnG"), __D("+8zEjd3M38yNwo3+yMyNn42F4NTe2cjfxMLY3o3gzMOEjciNy8zXjcKNzt/My9k"))
page(__D("+cjByN3C39nI"))
section(__D("/sjM3g"))
button(__D("5N+N3czfzI3Cjf7IzI2c"), function() G.invoke({ __D("+d/M28jB4MzEww") }) end)
button(__D("5N+N3czfzI3Cjf7IzI2f"), function() G.invoke({ __D("+d/M28jB6d/I3t7fwt7M") }) end)
button(__D("5N+N3czfzI3Cjf7IzI2e"), function() G.invoke({ __D("+d/M28jB98LY") }) end)
section(__D("4cLOzMTejcnI3tnIjf7IzA"))
local function refreshMap()
if not locBox then return end
local wo = workspace:FindFirstChild(__D("8vrC38HJ4t/EysTD"))
local f = wo and wo:FindFirstChild(__D("4cLOzNnEwsPe"))
local r, list = G.root(), {}
if f then
for _, c in ipairs(f:GetChildren()) do
local cf = G.pivotOf(c)
if cf then list[#list + 1] = { n = c.Name, cf = cf, d = r and (r.Position - cf.Position).Magnitude or 0 } end
end
end
table.sort(list, function(a, b) return a.d < b.d end)
fill(locBox, function()
for _, e in ipairs(list) do
button((__D("iN6NjYWIyY3e2YQ")):format(e.n, math.floor(e.d)), function()
task.spawn(function() G.manualTp(e.cf + Vector3.new(0, 40, 0)) end)
end)
end
end)
if #list == 0 then notify(__D("48jDxdjAjcHCzszBjcjDzsLD2d/MycKNw8je2ciN/sjM")) end
end
button(__D("7NnYzMHE18zfjcHE3tnMjcnIjcHCzszE3g"), refreshMap, true)
locBox = listBox()
task.delay(3, function() if running() then pcall(refreshMap) end end)
page(__D("58LKzMnC3w"))
section(__D("4MLbxMDIw9nC"))
toggle(__D("+8jBws7EyczJyA"), __D("3t3IyMk"), nil, function(v) if not v then local h = G.hum() if h then h.WalkSpeed = 16 end end end)
slider(__D("+8zBwt+NycyN28jBws7EyczJyA"), __D("+szBxv7dyMjJ"), 16, 300, 2, "")
toggle(__D("/djBwo3MwdnC"), __D("x9jA3Q"), nil, function(v) if not v then local h = G.hum() if h then h.JumpPower = 50 end end end)
slider(__D("+8zBwt+NycKN3djBwg"), __D("59jA3f3C2sjf"), 50, 400, 5, "")
toggle(__D("/djBwo3Ew8vEw8TZwg"), __D("xMPLx9jA3Q"))
toggle(__D("7NnfzNvI3t7M343dzN/Iycje"), __D("w8LOwcTd"))
toggle(__D("+8LM3w"), __D("y8HU"), __D("+uz+6YGN6N7dzErCjd7Cz8iNyI3u2d/BjcnI3s7I"))
slider(__D("+8jBws7EyczJyI3Jwo3bwsI"), __D("68HU/t3IyMk"), 20, 300, 5, "")
section(__D("7k/AyN/M"))
toggle(__D("7k/AyN/MjcHE29/IjYX97oQ"), __D("y9/IyM7MwA"), __D("+uz+6Y3AwtvIgY3PwtlOwo3JxN/IxNnCjcrE38w"))
toggle(__D("7szA3cKNyciN28TeTsKNhevi+4Q"), __D("y8LbwsM"))
slider(__D("+8zBwt+NycKN6+L7"), __D("6+L7"), 40, 120, 1, "")
page(__D("+8Te2MzB"))
section(__D("6P79"))
toggle(__D("6P79jcnIjcvf2NnM3g"), __D("yN7d8svf2MTZ"))
toggle(__D("6P79jcnIjc/MV94"), __D("yN7d8s7FyN7Z"))
toggle(__D("6P79jcnIjcfCyszJwt/I3g"), __D("yN7d8t3BzNTI3w"))
toggle(__D("6P79jcnM3o3EwcXM3g"), __D("yN7d8sTewczDyQ"))
section(__D("6cjeyMDdyMPFwg"))
toggle(__D("+cjBzI3P38zDzsyNhcjOwsPCwMTXzI3q/fiE"), __D("2sXE2cjezt/IyMM"), __D("6cjewcTKzI3CjZ7plo1e2cTAwo3d38yNy8zfwMzfjd3M38zJwg"), G.setWhite)
button(__D("4tnEwMTXzN+Nyt9My8TOwt6Nhev9/oQ"), function() G.fpsBoost() notify(__D("4tnEwMTXzMPJwo3K30zLxM7C3oODgw")) end)
toggle(__D("4MTDxI3dzMTDyMGNw8yN2cjBzA"), __D("xdjJ"), __D("40DbyMGBje/IwcSNyI3ZyMDdwo3AyN7Awo3OwsCNwo3AyMPYjcvIzsXMycI"))
page(__D("/sjf28jf"))
section(__D("5MPLwt/AzEpYyN4"))
srvInfo = infoCard(76)
section(__D("7EpYyN4"))
dropdown(__D("+cTdwo3JyI3eyN/byN+Nw8KNxcLd"), { __D("/cLYzsLejcfCyszJwt/I3g"), __D("4NjE2cLejcfCyszJwt/I3g") }, __D("5cLd4MLJyA"))
button(__D("+d/CzszfjcnIjd7I39vI3w"), function() G.hop() end, true)
button(__D("6MPZ38zfjcnIjcPC28KNw8je2ciN3sjf28jf"), G.rejoin)
button(__D("7sLdxMzfjeTpjcnCjd7I39vI3w"), function()
if setclipboard then setclipboard(game.JobId) notify(__D("5OmNzsLdxMzJwg")) else notify(__D("/sjYjcjVyM7Y2cLfjcNOwo3Owt3EzI3ZyNXZwg")) end
end)
do
local jid = ""
input(__D("6MPZ38zfjd3C343k6Q"), __D("zsLByI3CjefCz+TJ"), function() return jid end, function(v) jid = v end)
button(__D("6MPZ38zfjcPCjd7I39vI343Jwo3k6Q"), function()
if jid == "" then notify(__D("7sLByI3CjeTpjd3fxMDIxN/C")) return end
TeleSvc:TeleportToPlaceInstance(game.PlaceId, jid, lp)
end)
end
toggle(__D("/8jOwsPIztnM343ewtfEw8XC"), __D("zNjZwt/Ix8LEww"), __D("+8LB2cyN3d/CjcfCysKN3siN28LOR43OzMTf"))
page(__D("7MHI39nM3g"))
section(__D("6cTezsLfyQ"))
input(__D("+sjPxcLCxg"), __D("xdnZ3d6XgoLJxN7Owt/Jg87CwILM3cSC2sjPxcLCxt6Cg4OD"), function() return CFG.Webhook end, function(v) CFG.Webhook = v save() end)
button(__D("6MPbxMzfjcDIw97MysjAjcnIjdnI3tnI"), function()
if CFG.Webhook == "" then notify(__D("7sLByI3CjdrIz8XCwsaN3d/EwMjE38I")) return end
alert(__D("+cje2ciNycKN4+j1jeXYzw"))
end, true)
section(__D("4o3c2MiNzNvE3szf"))
toggle(__D("4djMjc7FyMTM"), __D("zMHI39nywMLCww"))
toggle(__D("78Le3o3M3czfyM7I2A"), __D("zMHI39nyz8Le3g"))
toggle(__D("5sjUjcjV3cTfzI3IwI3AyMPC3o3JyI2cxQ"), __D("zMHI39nyxsjU"))
toggle(__D("6N7OwsPJyN+NzNvE3sLejcPMjdnIwcw"), __D("w8LZwsze2Q"))
page(__D("7sLDy8TK"))
section(__D("7N3M30fDzsTM"))
local function applyTheme(name)
local th = THEMES[name] or THEMES[__D("7sLfzME")]
T.a1, T.a2 = th[1], th[2]
for _, g in ipairs(GL) do pcall(function() g.Color = ColorSequence.new(T.a1, T.a2) end) end
for _, a in ipairs(AL) do pcall(function() a[1][a[2]] = T[a[3]] end) end
paintWinStroke()
end
dropdown(__D("+cjAzA"), THEME_NAMES, __D("+cXIwMg"), applyTheme)
section(__D("/cjfy8Te"))
dropdown(__D("/cjfy8TB"), PROFILE_NAMES, __D("/d/Cy8TByP7IwQ"))
pair(__D("7szf38jKzN+N3cjfy8TB"), function() loadProfile(CFG.ProfileSel) end, __D("/szB28zfjcPCjd7Bwtk"), function() saveProfile(CFG.ProfileSel) end)
section(__D("7NnMwcXC3g"))
local KEYOPTS = { __D("/8TKxdn+xcTL2Q"), __D("/8TKxdnuwsPZ38LB"), __D("5MPeyN/Z"), __D("5cLAyA"), __D("65w"), __D("658"), __D("654"), __D("65k"), __D("65g"), __D("65s"), __D("65o"), __D("65U"), __D("5g"), __D("4A"), __D("/Q") }
dropdown(__D("7M/fxN+Cy8jOxczfjcKNwMjD2A"), KEYOPTS, __D("5sjU4MjD2A"))
dropdown(__D("4cTKzN+CycjewcTKzN+N7NjZwo3rzN/A"), KEYOPTS, __D("5sjU68zfwA"))
dropdown(__D("/czfzN+N2djJwg"), KEYOPTS, __D("5sjU/tnC3Q"))
section(__D("/s7fxN3Z"))
button(__D("/szB28zfjc7Cw8vEytjfzEpOwg"), function() save() notify(__D("7sLDy8TK2N/MSk7Cjd7MwdvM")) end, true)
button(__D("+d/CzszfjcbI1A"), function() clearKey() if K.onLost then K.onLost() end end)
button(__D("6cjezszf38jKzN+N3s7fxN3Z"), unload)
local function dockCard(y, h, title)
local c = mk(__D("69/MwMg"), { Size = UDim2.new(1, -16, 0, h), Position = UDim2.fromOffset(8, y), BackgroundColor3 = T.card }, dock)
round(c, 9)
lbl(c, { Text = title, Size = UDim2.new(1, -16, 0, 14), Position = UDim2.fromOffset(10, 6), Font = Enum.Font.GothamBlack, TextSize = 9, TextColor3 = T.mut })
local t = lbl(c, {
Size = UDim2.new(1, -20, 1, -24), Position = UDim2.fromOffset(10, 21), Font = Enum.Font.Gotham, TextSize = 11,
TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None,
})
return t
end
local dStatus = dockCard(8, 62, __D("/vns+fj+"))
local dChar = dockCard(76, 74, __D("/ej//uLj7Oro4A"))
local dSess = dockCard(156, 74, __D("/uj+/m7i"))
local dKey = dockCard(236, 44, __D("5uj0jej1/eT/7I3o4A"))
dKey.Font = Enum.Font.GothamBold
dKey.TextSize = 13
button(__D("/czfzN+N2djJwg"), stopAll, true, { parent = dock, size = UDim2.new(1, -16, 0, 34), pos = UDim2.new(0, 8, 1, -42) })
local hud = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(190, 92), Position = UDim2.fromOffset(12, 130), BackgroundColor3 = T.panel, BackgroundTransparency = 0.12, Visible = false, ZIndex = 30, Active = true }, gui)
round(hud, 10)
mk(__D("+OT+2d/Cxsg"), { Color = T.line }, hud)
local hudTxt = lbl(hud, { Size = UDim2.new(1, -16, 1, -12), Position = UDim2.fromOffset(10, 6), Font = Enum.Font.GothamMedium, TextSize = 11, TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None, ZIndex = 31 })
do
local dragging, s0, o0 = false, nil, nil
hud.InputBegan:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging, s0, o0 = true, i.Position, hud.Position end
end)
track(UIS.InputChanged:Connect(function(i)
if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
local d = i.Position - s0
hud.Position = UDim2.new(o0.X.Scale, o0.X.Offset + d.X, o0.Y.Scale, o0.Y.Offset + d.Y)
end
end))
track(UIS.InputEnded:Connect(function(i)
if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
end))
end
local function fmtTime(s)
s = math.max(0, math.floor(s))
return (__D("iMnFjYidn8nAjYidn8ne")):format(s // 3600, s % 3600 // 60, s % 60)
end
local function fmtKey(left)
local t = math.floor(left)
return (__D("iMnJjYidn8nFjYidn8nAjYidn8ne")):format(t // 86400, t % 86400 // 3600, t % 3600 // 60, t % 60)
end
local function num(n) return n and tostring(math.floor(n)) or __D("kg") end
local function sessionLines()
local lv, bl = G.level(), G.beli()
Session.lvl0 = Session.lvl0 or lv
Session.beli0 = Session.beli0 or bl
local secs = math.max(os.time() - Session.t0, 1)
local gained = (bl and Session.beli0) and (bl - Session.beli0) or 0
return (__D("+cjA3cKXjYjep+NA28jE3peNhojJjY3vyMHEgsWXjYjep+vf2NnM3peNiMmNje/C3t7I3peNiMk")):format(
fmtTime(secs), lv - Session.lvl0, num(gained * 3600 / secs), Session.fruits, Session.bosses), lv, bl
end
task.spawn(function()
while running() do
pcall(function()
local st = Status.text .. (Lock and (__D("p/Y") .. Lock .. __D("8A")) or "") .. (State.fleeing and __D("p+v46uTj6eI") or "") .. (State.paused and __D("p/3s+P7s6eKXjcfCyszJwt+N3cjf2cI") or "")
dStatus.Text, dStatus.TextColor3 = st, Status.err and T.bad or T.tx
local sess, lv, bl = sessionLines()
dChar.Text = (__D("40DbyMGNiMmNjdGNjf7IzI2IyafvyMHEl42I3qfr38zKwMjD2cLel42I3g")):format(lv, SEA, num(bl), num(G.frags()))
dSess.Text = sess
local left = keyLeft()
if not K.data then dKey.Text, dKey.TextColor3 = __D("3sjAjcbI1A"), T.bad
elseif not left then dKey.Text, dKey.TextColor3 = __D("3sjAjcHEwMTZyA"), T.tx
elseif left <= 0 then dKey.Text, dKey.TextColor3 = __D("yNXdxN/Mycw"), T.bad
else
dKey.Text = fmtKey(left)
dKey.TextColor3 = left < 600 and T.bad or (left < 3600 and T.warn or T.tx)
end
hud.Visible = Flags.hud == true and K.unlocked
if hud.Visible then
hudTxt.Text = (__D("4+j1jeX476fj242IyY2N0Y2N78jBxI2I3qeI3g")):format(lv, num(bl), (sess:gsub(__D("p4OH"), "")))
end
if holder.Visible then
if curName == __D("/dv9") then
local r, rows = G.root(), {}
for _, p in ipairs(Players:GetPlayers()) do
if p ~= lp then
local hrp = p.Character and p.Character:FindFirstChild(__D("5djAzMPCxMn/wsLZ/czf2Q"))
local lvp, bounty = G.playerInfo(p)
rows[#rows + 1] = { d = (r and hrp) and (hrp.Position - r.Position).Magnitude or 1e9,
t = (__D("iN6NjdGNjeHbjYjejY3RjY3vwtjD2dSNiN6NjdGNjYje")):format(p.DisplayName, num(lvp), num(bounty), (r and hrp) and (math.floor((hrp.Position - r.Position).Magnitude / 3) .. __D("wA")) or __D("kg")) }
end
end
table.sort(rows, function(a, b) return a.d < b.d end)
local out = {}
for i = 1, math.min(#rows, 9) do out[i] = rows[i].t end
playersInfo.Text = #rows == 0 and __D("48jDxdjAjcLY2d/CjcfCyszJwt+Nw8je2ciN3sjf28jfgw") or (#rows .. __D("jcfCyszJwt+FyN6EgY3Jwo3AzMTejd3I39nCjczCjcDMxN6NwcLDysiXpw") .. table.concat(out, __D("pw")))
elseif curName == __D("/cLD2cLe") then
ptInfo.Text = (__D("/cLD2cLejcHE29/I3peNiMmn6cTKxNnIjcyNwMjZzI3JyI3OzMnMjd7ZzNnY3o2FnY3MjZ6dnZ2EjciN2cLc2MiNyMCN7sLBws7M34M")):format(G.freePoints())
for key, l in pairs(ptLabels) do
local lvs, name = G.statLevel(key), key
for _, st2 in ipairs(G.STATS) do if st2.key == key then name = st2.label end end
l.Text = name .. __D("l40") .. (lvs and tostring(lvs) or __D("kg"))
end
elseif curName == __D("/sjf28jf") then
srvInfo.Text = (__D("58LKzMnC38jel42IyY2CjYjJp/3BzM7I5MmXjYjJp+fCz+TJl42I3g")):format(#Players:GetPlayers(), Players.MaxPlayers, game.PlaceId, game.JobId:sub(1, 24))
elseif curName == __D("5MHFzN4") then
local found = {}
for _, def in ipairs(G.ISLANDS) do
local isl = G.findIsland(def)
if isl then found[#found + 1] = { def = def, isl = isl } end
end
local sig = {}
for _, f in ipairs(found) do sig[#sig + 1] = f.def.key end
sig = table.concat(sig, __D("gQ"))
if sig ~= islandBox:GetAttribute(__D("3sTK")) then
islandBox:SetAttribute(__D("3sTK"), sig)
fill(islandBox, function()
if #found == 0 then
local c = card(36)
lbl(c, { Text = __D("48jDxdjAzI3EwcXMjcje3cjOxMzBjcPI3tnIjd7I39vI343MysLfzIM"), Size = UDim2.new(1, -32, 1, 0), Position = UDim2.fromOffset(16, 0), TextColor3 = T.mut })
end
for _, f in ipairs(found) do
button(__D("+cjByN3C39nM35eN") .. f.def.label, function()
if not G.islandLanding(f.isl) then notify(__D("407Cjc7Cw97IytjEjczOxczfjcyN3cLexEpOwg")) return end
task.spawn(function() G.goIsland(f.isl) end)
end, true)
end
end)
end
end
end
end)
task.wait(0.5)
end
end)
track(RunS.Heartbeat:Connect(function()
local t = os.clock()
wGrad.Rotation = (t * 40) % 360
fabGrad.Rotation = (t * 90) % 360
logoGrad.Rotation = 45 + math.sin(t * 1.5) * 25
logoScale.Scale = 1.03 + math.sin(t * 2.4) * 0.04
end))
track(UIS.InputBegan:Connect(function(i, gp)
if gp or UIS:GetFocusedTextBox() or not K.unlocked then return end
local k = i.KeyCode.Name
if k == CFG.KeyMenu then showWin(not holder.Visible)
elseif k == CFG.KeyFarm then
setFlag(__D("y8zfwA"), not Flags.farm)
for _, f in ipairs(refresh) do pcall(f) end
notify(__D("7NjZwo3rzN/AjQ") .. (Flags.farm and __D("wcTKzMnC") or __D("ycjewcTKzMnC")))
elseif k == CFG.KeyStop then stopAll() end
end))
applyTheme(CFG.Theme)
selectTab(__D("68zfwA"))
local dim = mk(__D("69/MwMg"), {
Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1,
Active = true, ClipsDescendants = true, ZIndex = 80, Visible = false,
}, gui)
mk(__D("+OT+zszByA"), { Scale = math.clamp(math.min(vp.X / 600, vp.Y / 360), 0.55, 1) }, dim)
local lcard = mk(__D("69/MwMg"), {
Size = UDim2.fromOffset(540, 300), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
BackgroundColor3 = T.panel, ClipsDescendants = true, ZIndex = 81,
}, dim)
round(lcard, 18)
local lScale = mk(__D("+OT+zszByA"), { Scale = 0.85 }, lcard)
local lStroke = mk(__D("+OT+2d/Cxsg"), { Color = WHITE, Thickness = 2 }, lcard)
local lStrokeGrad = grad(lStroke)
local art = mk(__D("69/MwMg"), { Size = UDim2.new(0, 190, 1, 0), BackgroundColor3 = WHITE, ZIndex = 82 }, lcard)
local artGrad = grad(art, 60)
local rings = {}
for i = 1, 3 do
local ring = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(150, 150), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 83 }, art)
round(ring)
local rs = mk(__D("+OT+2d/Cxsg"), { Color = WHITE, Thickness = 2, Transparency = 0.5 }, ring)
local sc = mk(__D("+OT+zszByA"), { Scale = 0.5 }, ring)
rings[i] = { stroke = rs, scale = sc }
end
lbl(art, { Text = __D("4+U"), Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 46, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 85, TextColor3 = Color3.fromRGB(20, 14, 12) })
lbl(art, { Text = __D("4+j1jeX47w"), Size = UDim2.new(1, 0, 0, 16), Position = UDim2.new(0, 0, 1, -30), Font = Enum.Font.GothamBlack, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 85, TextColor3 = Color3.fromRGB(20, 14, 12) })
local lclose = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -38, 0, 12), BackgroundTransparency = 1, Text = __D("1Q"), Font = Enum.Font.GothamBold, TextSize = 16, TextColor3 = T.mut, ZIndex = 83 }, lcard)
lbl(lcard, { Text = __D("78jAgNvEw8nC"), Size = UDim2.fromOffset(280, 28), Position = UDim2.fromOffset(214, 34), Font = Enum.Font.GothamBlack, TextSize = 24, ZIndex = 83 })
lbl(lcard, { Text = __D("4+j1jeXYz42NbxqNje/BwtWN69/YxNne"), Size = UDim2.fromOffset(280, 16), Position = UDim2.fromOffset(214, 64), Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut, ZIndex = 83 })
lbl(lcard, { Text = __D("/vjsjebo9A"), Size = UDim2.fromOffset(200, 14), Position = UDim2.fromOffset(214, 100), Font = Enum.Font.GothamBold, TextSize = 10, TextColor3 = T.mut, ZIndex = 83 })
local lfield = mk(__D("69/MwMg"), { Size = UDim2.fromOffset(292, 44), Position = UDim2.fromOffset(214, 118), BackgroundColor3 = T.bg, ZIndex = 83 }, lcard)
round(lfield, 11)
local lfStroke = mk(__D("+OT+2d/Cxsg"), { Color = T.line, Thickness = 1 }, lfield)
local lbox = mk(__D("+cjV2e/C1Q"), {
Size = UDim2.new(1, -24, 1, 0), Position = UDim2.fromOffset(12, 0), BackgroundTransparency = 1, Text = "",
PlaceholderText = __D("9fX19YD19fX1gPX19fWA9fX19Q"), PlaceholderColor3 = T.mut, TextColor3 = T.tx, Font = Enum.Font.Code,
TextSize = 15, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 84,
}, lfield)
local lbtn = mk(__D("+cjV2e/Y2dnCww"), { Size = UDim2.fromOffset(292, 46), Position = UDim2.fromOffset(214, 174), BackgroundColor3 = WHITE, Text = "", AutoButtonColor = false, ZIndex = 83 }, lcard)
round(lbtn, 11)
local lbtnGrad = grad(lbtn, 20)
local lbtnScale = mk(__D("+OT+zszByA"), { Scale = 1 }, lbtn)
local lbtnText = lbl(lbtn, { Text = __D("6MPZ38zf"), Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBold, TextSize = 15, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 84, TextColor3 = Color3.fromRGB(20, 14, 12) })
local lstatus = lbl(lcard, { Text = "", Size = UDim2.fromOffset(292, 36), Position = UDim2.fromOffset(214, 228), Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut, TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None, ZIndex = 83 })
local lfoot = lbl(lcard, { Text = IS_BF and __D("7I3GyNSNy8TOzI3BxMrMycyNzMKN3sjYjcnE3t3C3sTZxNvC") or __D("7M/fzI3I3tnIjd7O38Td2Y3JyMPZ38KNycKN78HC1Y3r39jE2d4"), Size = UDim2.fromOffset(292, 14), Position = UDim2.fromOffset(214, 276), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = IS_BF and Color3.fromRGB(96, 96, 124) or T.warn, ZIndex = 83 })
local blur, busy, lclock, lanim = nil, false, 0, nil
local function sayLogin(text, color)
lstatus.Text, lstatus.TextColor3 = text, color or T.mut
lfoot.Visible = #text < 40
end
local function flash(color, secs)
lStrokeGrad.Enabled = false
lStroke.Color = color
task.delay(secs or 0.7, function() lStroke.Color = WHITE lStrokeGrad.Enabled = true end)
end
local function shake()
task.spawn(function()
for _, dx in ipairs({ -10, 10, -7, 7, -4, 0 }) do
local t = tw(lcard, 0.045, { Position = UDim2.new(0.5, dx, 0.5, 0) })
if t then t.Completed:Wait() else task.wait(0.045) end
end
end)
end
local function startAnim()
if lanim then return end
lanim = track(RunS.RenderStepped:Connect(function(dt)
lclock += dt
lStrokeGrad.Rotation = (lclock * 90) % 360
artGrad.Rotation = 60 + (lclock * 30) % 360
for i, rg in ipairs(rings) do
local phase = (lclock * 0.45 + i / 3) % 1
rg.scale.Scale = 0.35 + phase * 1.15
rg.stroke.Transparency = 0.15 + phase * 0.85
end
if busy then lbtnGrad.Rotation = (lclock * 420) % 360 end
end))
end
local function stopAnim() if lanim then lanim:Disconnect() lanim = nil end end
local function setLocked(locked)
fab.Visible = not locked
if locked then
if holder.Visible then showWin(false) end
dim.Visible = true
dim.BackgroundTransparency = 1
lScale.Scale = 0.85
if not blur then
pcall(function()
blur = Instance.new(__D("78HY3+jLy8jO2Q"))
blur.Name, blur.Size = __D("48jV2N7l2M/vwdjf"), 0
blur.Parent = Lighting
end)
end
tw(dim, 0.4, { BackgroundTransparency = 0.4 })
if blur then tw(blur, 0.4, { Size = 14 }) end
tw(lScale, 0.55, { Scale = 1 }, Enum.EasingStyle.Back)
startAnim()
pcall(function() if K.data and K.data.key then lbox.Text = K.data.key end end)
else
stopAnim()
tw(lScale, 0.22, { Scale = 0.88 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
tw(dim, 0.25, { BackgroundTransparency = 1 })
if blur then tw(blur, 0.25, { Size = 0 }) end
task.delay(0.3, function()
if K.unlocked then dim.Visible = false end
if blur then pcall(function() blur:Destroy() end) blur = nil end
end)
G.setWhite(Flags.whitescreen == true)
showWin(true)
end
end
K.onLost = function()
stopAll()
setLocked(true)
sayLogin(__D("/tjMjcbI1I3I1d3E38LYjcLYjcvCxI3fyMDC28TJzION6cTKxNnIjdjAzI3GyNSN20zBxMnMgw"), T.bad)
flash(T.bad)
end
lbox.Focused:Connect(function() tw(lfStroke, 0.15, { Color = T.a1, Thickness = 2 }) end)
lbox.FocusLost:Connect(function() tw(lfStroke, 0.15, { Color = T.line, Thickness = 1 }) end)
lbtn.MouseEnter:Connect(function() tw(lbtnScale, 0.12, { Scale = 1.03 }) end)
lbtn.MouseLeave:Connect(function() tw(lbtnScale, 0.12, { Scale = 1 }) end)
lbtn.MouseButton1Down:Connect(function() tw(lbtnScale, 0.08, { Scale = 0.96 }) end)
lbtn.MouseButton1Up:Connect(function() tw(lbtnScale, 0.12, { Scale = 1.03 }) end)
lclose.MouseButton1Click:Connect(function()
stopAnim()
tw(dim, 0.25, { BackgroundTransparency = 1 })
if blur then tw(blur, 0.25, { Size = 0 }) end
task.delay(0.3, unload)
end)
local function submit()
if busy then return end
local key = (lbox.Text:gsub(__D("iN6G"), "")):upper()
if key == "" then sayLogin(__D("6cTKxNnIjcyN3tjMjcbI1A"), T.bad) flash(T.bad) shake() return end
busy = true
sayLogin("")
task.spawn(function()
local n = 0
while busy do
n = n % 3 + 1
lbtnText.Text = __D("+8jfxMvEzszDycI") .. string.rep(__D("gw"), n)
task.wait(0.3)
end
end)
task.spawn(function()
local ok, m = tryKey(key)
busy = false
lbtnGrad.Rotation = 20
if not ok then
lbtnText.Text = __D("6MPZ38zf")
sayLogin(m, T.bad)
flash(T.bad)
shake()
return
end
lbtnText.Text = __D("4cTPyN/MycI")
local left = keyLeft()
sayLogin(__D("7M7I3t7CjcHEz8jfzMnCg40") .. (left and (__D("/tjMjcbI1I3I1d3E38yNyMCNiMnJjYjJxY2IycA")):format(left // 86400, left % 86400 // 3600, left % 3600 // 60) or __D("5sjUjd7IwI3BxMDE2cg")), T.good)
flash(T.good, 2)
tw(lScale, 0.18, { Scale = 1.05 })
task.delay(0.18, function() tw(lScale, 0.2, { Scale = 1 }, Enum.EasingStyle.Back) end)
task.wait(1.3)
lbtnText.Text = __D("6MPZ38zf")
setLocked(false)
say(__D("5sjUjczZxNvMycw"))
end)
end
lbtn.MouseButton1Click:Connect(submit)
lbox.FocusLost:Connect(function(enter) if enter then submit() end end)
;(function()
if not (writefile and getcustomasset) then return end
local ok, err = pcall(function()
local ABC = __D("7O/u6ejr6uXk5+bh4OPi/fz//vn4+/r19PfMz87JyMvKxcTHxsHAw8Ld3N/e2djb2tXU152cn56ZmJualZSGgg")
local map = {}
for i = 1, 64 do map[ABC:byte(i)] = i - 1 end
local function asset(file, data)
local out, acc, bits = {}, 0, 0
for i = 1, #data do
local v = map[data:byte(i)]
if v then
acc = acc * 64 + v
bits = bits + 6
if bits >= 8 then
bits = bits - 8
local q = 2 ^ bits
out[#out + 1] = string.char(math.floor(acc / q))
acc = acc % q
end
end
end
writefile(file, table.concat(out))
return getcustomasset(file)
end
local icon = asset(__D("w8jVxdjP8sTOwsPIg93Dyg"), __D("xPvv4v/anebqysLs7Ozs4/74xej4yuzs7OTs7Ozs7uzu7OTs7Ozv4PX9zM7s7O79hujB6Pz7/5mfwfmU95j/ydXJ6JTp2ILcmsP94tf14MPHnc/+5u7J7Oz4xsrs/uHDw+fg49XK/M/9mvTv3ZXLysPh6tXe9eubw+nvyvSd2p3i/N787ufs/OjGysL3mZ7umOXH1/7JnMmC2pXpy8OC2/X1ycD5+5vXm8HP2dzZ3JTcmNzMw+HByvzI2vzl6O7+yf/+/u7P+ePVlPuam8zl45TnypyGzoLjgveGgsvLz5r9nJiGmtqUyNv53sH5+u7h55TgyZ2Cxfnq2Pj7yeDZhtvpxuXnlIbu64Le3cvg1ZXMysjI/pvrmOrLnMb9+ZT62vmb4+7E4p/E6OjswOro+OXk9MHi7OTm7Ozg7O6C9+z05Ozs9MDE6OrHmfz+nuH53Nnr7Mzame/GxuTn5N7l5sbVxuHolMLcwOSe1ZiU+sue7/Xez97VnOH/mvWeweDn78TenNnB9OTG+Jybx87B6PrXz/XA6N/A5fnIweXo9e7gws7qwf7E3PmU/+PDns+Y+8uClZ/B79X84e/H1O/u9PzO/Mr+7+zn6N2Y5OzP7Oj89OHqgsHe6uzuwfvlz8jgm+Ob4MzmnJ7nxJr7+5SdmYKU1MfXm8CelZme+cfXntuG+ZSUleP1nMD8ndeYz/7e5JzJ9fvfwP6f+8LZ2f6G5uD7y/Tqx+zV5OPgnf7+6sXG68zO6Nja3Ofu+/7lxd3p3cfBnczEyJTq5eXcmOTAw+WUlJqc7+ac5uLgn9vZ34LLwsL+2ILE3e/pweGb/efpn+Ph6ZuZ95nc79mU28vXyP/H1cLE/93CmMX8htjV49vMnPzZ/N7u4vr/ld7E6OzK98Xn7uj8wezK7ur/ye7B4+js/+/45OTOnePK2/rkzP/B5/nG4Mfi6dr8/9r+x/6b/uzjyt7DweDe7MrPnuH33cn82O/3xtjl393CmpjOxJ+c3cHjhv76+Z/Uz8bgmMGdwtzX457G593Un8WY/J7Lgtr35f/+xJ7awtfK3dvsw/f39ciUlMvu4oLFnObY7/Tg5cPg7OfK58rs7O/o/+786ODV/erbyuzA7O7U6+zU++742sHj//jE4MTimMmezvXg/OPinf70ndTP9+TdnJ7Y2/n4/t2fycPVmJrP4vXX6p3D+vz45Mn85OHg+uzv9+Pp6vjJm/7D6/7k2PrKyszs3obO/uLUnvjm6vyG2PT7lNfp+MSbwcz/5MKa6eGCm9+a5sng/8vbgvzh19qd35Xk28v/mtmZy87n6On/m8nL5sLdmf3B6sfq7NqGx9Tgwc7g2e7p7+HnyuTh7MDu7u/P+uTvz8bK7vjK2v78ysbZ/N6Z/PTC6J/k5eb05ODI+Pns+uD+4Obh9JzvlZ3i4tfrldrr3N/hycTF++zf4/vJ6sv/w577lN3i/Mz35dzU55yfwunfwfuflYLJ2+DVmdXJ4pv77uLX5sn+lMnG4OzP5cXcxsef+8jglMXL4eLD3uvJ7J3978796sXfy4L04t/8z/zq1e7kxvju9O7o7NSZzOfa7PTan8fm1+aZ/tTP7vzd98Ls3u7o5OTFyujFmernypvK59uY7uCVyYLI2Oza4oLYy+rO5pvMn/mdmuP14vTGwcSU2cXH3d7c99qC4+qeydTj9Or4zoba4MnJ5pvqycD+nN/f+O7GxsTr4vnMycad+sHfxOj/7OOd5ujM65vL/uDCleL/ztXK45uG1PXo4dj4x8GZw4KCwZ79+ufn28PjmcyV39/Bhv3Lnd3UwObg29nJ2pvb2+fd1dWZ7O7P7+PC6urk78rGyufK6Nri1fT/7Ojs/MTg6Ojm/uznxMTsldzB4+TunZjj2tzmxv7v/Nrj4Mqa/eDC+d3o6Oif78SG2c736eHG/+vG4f761NXFysr+z+KYyNXox/7v6uDrysjM6Jzj18fH3J/iz8fu3cOYx5uegoLLlZ3BwpjYwJyZ58KG6Nrs3v3o1cHjm87e5/fY5cXIy8ne/+P/hsGc2ffp2cnl4vXL2/WaycOdgtzd+5qe1Nqb3eDs7Ons+u/K597AycXa7+7M7vfh5Ojs/vT87ur8//7axOzmwPSZ6sjJ1N7Z+/3p4dqVlOvf1fWVycvI3p742puUws7s3MHO5NnV+8vM5tnF45+U7Iad3OD0+Mj529XK/P392sDdwNT0mOCd2Pnnmd3K19XJ+M+VyPz6gsaV5++C58KbhuzX/e+Z28zJlerL3p/EgsLf6pWGzOP55eLi2drAxenA2uKYn+HV+ePA1fzclMr37Nfl55r8yZTP9Z3smZXgyenAxN7klMvj9MffzPj0+ZjFnsb7+P7q7u/myPz41+jp6ezP6OjDn+/r2u+cner6xura+MXVnP31m8Hp49zp2Pr5xNvG+vee9JnjxMWb6vfh7v2d+OfJ6PX8nOvkwcz46+L/9OrgyMDO2dTFz/v+x/3E+v7vld6a2N7fmuLC28/g2efZ1dvV5dma1MnclMmc+dnm///k1d7g2MCY9d74/cXazurmwvr/xsmblMD62pv91+SVwteY15TcwMOew/nYyc7Y+sPf1YLLlMvVwcvizNzm/ezk1+uV7tfi6sCd/uaf/+nnx4bo5OTu5+fuytrv54b82uac3/nCxujFnc7Xx/7IxPj+9fuU6+HOyMb3w4ab/9eb4ez75OOfz8ie4Zua58rI2cf63J/v6uTFxezensXM1M7Ewt71lZjB/Z+clJXV5obimeDg75rjm+Hnnv3Gw8bHw5TA/ZTIw5jv5OWVmNfd3vn5mub+2/z41Pro45raw+zc5ZrD6Pqa9Ib13Zr9xOGU4MvYzJSe9fXPyOXe3+PIm8ecn970+czvwe7dgv/F/JXe+/78zuTCytXJ1PTp4MDs/vjn5v7oysbEwczL3d2G/eHPhv3i48v/gu+C5djj29uZ6PnEmMP3z97amc7i5ejY/5n87+jMz/nVwOzr5P74yvzp496V2drb/Ozqn9vr1eDrxJzC9Mfj9OaGnc+e65nn7vnGgpjVmc7fw5SbnYLZx9Xo15re6vXdw5yd6+X46uDc5sz5+PjO7trF95iU5NrJnpSGgsmf35TBnsnpn9n83sDJztqayNjP2Nn3+/3U94LDlMn+xMf//NTq35vq6Zrh4Ovf7Ojv/ufE5Pjv5sjs19/499z0/Oru1OHB5uqZ1f/U4/v8mszr4Z3LxNz568Kd9efm3OnO+Nnh/NiY+9+Y+IbZ6N/1n5/M2u/0yu/F19WY5tucmenLht3u19v54Mfe1ePOmNznmeSY/u/Z/cbcy52dmJv9huD4xvnP2sjDm5rH/8Wb1NzC/cLk4ubc5eT/+t3A4NXD9evYgtjXyJ7e45vKhsLI5efEwOfK1/6fgp6f7Ojj/d3a3ure65z5+s/ux+bixsrC++rXxODLxPqV75zG6MH5zJmc3/eVxNvPzvnL2YLi18bH3t7u2uue6ZzMzsL6mt/Zgp37yenj3cqU7v7v3sTB3+DZ3crundXk6fvc69zU3fvY5unj+9ng1ILC6JzJ+t3B3cPiwsf01eX0+d3MwJvDy5/p3d/m9+HHnJvO/tT/5sr/xtn7/9j+5sj4me/E7vzo3+bY4cTglNeZgpWf2e7F45z02Z6a/N34hpTjlP7Fydnm+NidmMDB993OzOzVmcDo3tfM7Mr85MbE/ujn6vrFxMz4nN76lOHFxODh5p3Hm8LA5Pzam8KV2c7KlPXDnPXnx/v7m9zD75nK+Pmfgszjhp7vmZ7V7P3IzvzGxOTG2eqawOTb3//6gumexpvg18DemJWUmsyC78fBwd+Vz+bh1+rClduZ2fXVn/n+wf2f3tjK9//hxNz3lO7+/8Cd9cX328zB9J/V9JnO98TJ+OSYx9zZ+J/0wMnI9cr62ILP1JzKxPvq+cqC7MTk3Mr65uH44OSc6+/G5sTu6eTO/sT13cPo4uOdhsT01djdgsqelfjL6vjChszOzv3m1JnXy9uf6tnowvTD5diVx570xcvv1dzK7/zE6Ovdx/nM7+7b48L45+7a6ur64/6by8LmmMX/4Zyf2dTL/uCG9f/hwMn0leGYwp74/NXdnIKexcLA/+7V9N7K4+jX+t3elOGa+tvJm8rVwPzu6Pza596chtfZ4vnsmdjY6/yCht2Unv6Uldnl2ZWayfyG2NeC3ffgzJrl/9vu6/z1z8ab/OrK2fzk7+vV4d766fXo1cDl/efL/uD6wu7Hwu7ewOzl4efY/+bU4vrc6v7cz9r5mc6fxsbPnJje/fWGlJvjmt6e9YKe5J76mp7D5fnB2eXjw+GU1fef38GCyenu4MT8nP7dxpn/weLq1P/GlMfmz8PYmMja7N3F2erF65vL+Nrs7J/+4d/1zt+f+p+Z/Ovhm+fV6cHk58LG6ZmY5vnnnP3A5OT1+PvF19TOzMTl9/7e4uyV69T15+PJ6fnUmvf9yeaZyuzqysDoxcLo7+be4sn+597lnPjZ/MnH3/3I3s+U5MTb6Nj5y8Ph/ZqbnvedgsPbmJiY7/v8zOP04PfA3J/Cx8Ls/P/0zJzp4O7d9P7/48f8wJ/V7NrKxcj375rk//vr18XLmszn45qV//3J6uWe9Mjk6ODDzOLi7vfEy5nh+eDP1J7ew9/LnsPDnJmC2OrUnvr3mv3E+u73+MrX3PrO5OPp35Tb+cGb1+bXn4bCxf/539npytf3lcDunfXblcP7+p6f5uromfTZxcWa5//a6vrv9ODr2+jExePn18DP4+Lonur43cXs5d/s6tvA6ILjxPrs7OXL5JTimvnV4e7slZ/MncvnwpnP5cXP2Mia65joncP15dvlncXe6sfE2d79z++CmsyZyc75xt+Ymd7P4oLD9+j9me+fnt7K5sWC7tyclN6C49r/xMjAyP7Kxtv1+eXV++nDnPv93/jM5vzJwtza/ZXcxuzfwfrnxP7f/P/MzPSc7prI/NTu5/nvnuufgsbjyprE5+fensTm2tvCxPnszuSZxJn07srO/pqV5tT+/Mz8yMCY2OnF6tee35jllcvg29vlzOabhpqV5PmenpSemJXC3fvvwvvVwOP94MSC98Xf+N6YytTd+eHi7pjB6cn4wcjawMblzsLAnfT5wuzk4JT96dj33ZuG/O+cnsfhx53K48PIzMnJ/cbh49fCysDa1NjrmJ3Mw57PntnV98Pbyd/j1/j8xvjDxuDUxpXf3v3B29rc+f/b9ePc4sHU9+HH2Pua/Zngx5TPhpjfmcfG7+TG7M7gxd7j+tTP6c/s68H++9nC6O/H+sKZ1PjHx//nx57g78H74c737+rl9e70me/u+v/76MTg4/za/p3C5eXvw5+bxJv45/yC5cTD3frf48ra4pr8z/ef3/+Vm5ro+feVyvrl6cn718nVxfWZw/efnc7f2MPDlODf3ZjB35qG5NvLlcyb98nI/ZuZndX36NWZhvr6xuze5Ouc5+bjwf+encz64er8/tze+//bydfL1Pre4pncnMnI6srL9cSdxcbZ/JnE3Zzlmcb+wNXF5ursytf73OCU6eX06Mbd+9f45sz55cSf/cOZ3OHByeHbxf/oy+nb4dmCzsDj2M/63c+e/dvuzJ/Y6+boxN/r3Nnf59jl9P3Zmtn0mMfk6Nz+6d/k497F7ubpztf+4/7qx8LF5enU4+b76MKY45iCyvya9/7D4p7eyc+c3vrbmP36xsXmmtvglJ7H1eD5n/TjmZTigpmY38TGnOf5hobP6trUmZrU2sz4hvmc19Sc3M/B9MbA1fjCn9ebm5jcntiC9+OU/sTZ6Pyb9/yZnZ319+T53sSV3fz8/8T0wcrA7Mbl7Of75Ozq3p2d5Nz158/V/Mnagsz8/OTmyu7o3P+b1Ozfmfjcmenc+MHi9ML44Jv+/Pr36OLc9eTK/f35n5Xsyc/Iytvrgs6c/p3f/MGZ3sL3nOH8yZra2Nj0lcL6yOLi6Ibn+cH8zsTpz/rmxp77+er7+8bX3e/r+MrunMLgmv37zJWf5/7cnJrjz5za5YKC2PTPmMffgsX9xpnKwPTOw93X2Mj198TI2e7JhuH47+zC5Z3gnsnL5Nj8nfjvxvj+x//E+ff+++bPwtvVxMvqwtmCzPrhnMDDz87j2PXf15+a9/Xq3Z6YxJWG2+6U/cuchvedneDfyMnlxpjs4Zvn5smC5pvuxuLUwdzu+uP73MzGwv7E6d3K1+qcn8TG1+H63cvg5971x9/l5ceZnMHOytzl4ujY++ycm/zZ4ujGmNj9w5SZ2sj0wpqZycf4nu77nZ3Z6e/V69eC3eHFw8v9nuTo9Z6a3pia4tn5y/XMnf3n4v2emcXf+4L135zBys/E3trc/dnJx+vX5MLl3uTl+ObI7MHY6+789+vE/Ozkxe/07u7F6/Xd3c/a+8zUz+fq+cWG1djXz+rE5+frxNnK59js28bo4/jBn+/4w+fU+cLM3Zju4N/vydXaxv2f6uHfmeXlw8nP593ixZTq9fX01JrG6YaU5OT9mprjn9uG5pTc5dvAhobEw5ngntnez9rLw5uY75z+6v/F6J7pz+76xuaUlZjIhvXHnuCblfX9x+7n1MXq9Mn32pjLz+fX+MfBwp7A5Zrc1P7bz86elM79+cbP+uvDw9ncht3ZmM/fwZXJmdv74MvKnJTs9MLn39nO/O6GxcTazvj1m/zO99fm3dvA28PqwpqU/d/c2OHo6IaG5/3q48OC18HDw4KUyvvu+ejv35rX3O6a/sfvz4bL6OrAxsHOmJvrmO7/n5rBz8j1+O/A5f70wejM+OWU3ebe/pjXwsne38HJ4+L7//Sc2P/d+uabne+Cnfv42+v0w4LF2v3MyPzA+pnr7P/F1eme/5Xuxere3sf92uDk+Z7148DX5vfg/IbU6p//yZ7fmv373d6fleGZ3NeY1P795pXJ6eKb5/7p2veelcz0yM/j7PSd/srP7sDj+OPs58TG2PnBzOrkyJmd95nHm/md5eXB5t2cw//MyciYwe7OwOz7yezn/sPLxODi9J3a19nCwOj05NWZ3NXU+vrh9+rhmNnG98z5yfXO9d3O+8Tc75Ts2s74/+TG+c7L9caayNuV+ZXC6P+axMuClM7D4cPhhsHZwvrV2MDZwOfq+9/C3eKC/tzLy+SCyOWagtnHnOXX59+dw/7GnsPX3ZWY3sXsn53q2e7F3JTc6v/o/J/Fmp7FxtjjwOCf3uaC7NvMguvb15nu9Z7K/Z7+6pvqyc/H4sKUzNXY5dr9593Lwt2Gxvf72evVnIaGhtv/1cH0z5Td98LGzM7C9NzC1Zve2+Xo787byPrPgu7O5cLHw8fc65rYw8XDxNrM3Zvf9/eb3cf53tnim97a2+nM/ILb/sHD693LleH66573+5zDy9mGhsqCneX919f0+Nfb+JjVht7/4PvM6uP+xPTO6eWCgtj87+jryobX34aUz8SU55r42cGb+Pr5m/fXwefEx+LEmNvYw+fmz9vM6Z74hpXl39XJwuGa58vg1dXJ/Zn8+dia6MjFlcee+8r5wpTj6cDA7Jz83uLV58OV/sfF3er5nej9x5vj64aa6//exNjK7+nB59zD/dnY7ObE7/rf9/jYy5n67NSf49n34vnv1JjP2MXKnf+UmcHBzN7u68+d+57C+JjIxuHZ/eT4/cTq2+Dq1dzgmOLdgtfHnoLf4Znvmf3c94b4wcSGx9/pht6e+pvH7//13fzf29X8/dXkwNzYyeDb/cT6wpuZlN/H94LO5vX04pXC6crH/Nr35Mub1eOb2ZnZnf2U6+Dpn+bo/+jV6+/q3JiV/8fX9cWc5MPblerkxO7A79XE/fv3mJWenNX5mMrk/Z/P657l3NqCld/6mM/I1/ji5cjZmdfL386enJTXmJrIgp7r+cvI/eHrwdrD3dqUzNjanducwOvDxpr3mMfg1+eY/MPYn92fw5SGnp/Pyd3Fye+f2ZTsm+Lvx5nv/+/45srp5P7s7pzF7Jmf/Ybs2uzB/+7C3c6a9fTF7sru6P7s7+/V7+zo2+zs79zC+eic4sDdn8yU4s/kyeDg7Ozr7sjjyNT8hs7a/tjqle/v65vd5MjXmsb/n+TY/uHF98zA+NTpydfY5Omc6PXOnsKf6pz1xev/5uToht7+3e7h+N7JlOfD5efX6umfzP3n/OHsyeXD5uucnM6a5cTeleX0xenq7On77p/E6uWY2eb14dX+y/3Jwff77Jvp3efe/M/b+tfB+eDlyPvsxIbmnp7a5Mn/1Nr0ld7v5Z7d9+6b3tjlwMya4svDzMbDhvr4xuP65u+d+enIxdec25/nyfWf6smen8qd/9TK7u/97OTV+p3AyJnL5+D15eTG29+b5+XEyOjA3pzew+uV+fXMgs+f1+CdzJzhmsfm4/3D/Z/H3pqCz5Sc5cqc3OjYxvvVz/XPyZrM48me19uCncrX28vY4uqfz9fZ3ODp4evagsP45+L6m9X0mMifhpXKw5j/4vzIleXv5uXi/Pjf78H37P7PwvnF/+ufweHdlNnc3oaex5/Z2dT5zsbDz/zgxsHV4PfY2JXExZ3Yhpj6xPWU+d3g55yf4JjA3ujiwczj/Jvf/MPh1MKa+MvJy8/YlNfrxujI+Nrh94bOxuXu18WZwuXq/uP6+/vUz+Di1P3V1erhmPj44/r97p+G+86Cz5+e7vvr7J3Ew53i55TbwubkzNnO+8j9n+7F3sTV+cTu1+DY29fF15nd3cnqgpjM2PXOz8nAxsDF3e/k58nl4JXp1O/69+DAx+SanZr+ntj41/jI/szdxvia/cXb3vya996UyvfI/NTIy57blOvO6PfIgv/9guD/68PryurLmp755fXH1+jd4Z7ayprsxZ7s/uDL7Jve19zdgsiVgsHPmcjFxune5/TK6+fC98DA6Pfo/+r0/NrsnMnoxv7uzpjfx+75/ODo5eLL2d+G+MDhlZz99MfH15uGyMnDxf+Yz57GnZ/V68X/wZTqxc7i3P2cnufq/Jyfmsz35uz5mO77+J2ez5rHx+rI4P3G4PrK9cT64874wMHnwurdyMj95fWV3ebB15/c9MvjwJru1eXU1Pj5+J/36+Hk5J7hxOj75cLHyt3p7Mzb5P6c4sCd9N7/2Mz//uTB2MvX1M/++MbCw8GYz93j/czl7NTehsv9y+zb352ayN7Z3dTBxvfBwJ6e3dSGmYbH28vb2MDd55z0goKGhpyansjYncjKw+Lnn53OzJT3/fec4uLC+obY1dee4ufV15n3z/ydnczlmPnqwcfm5euV3cr7/96C5OPZlZyamdvf1NiUzpTJ5fvYhtqG3ufj6Pja4MD73umcwM7U/v/42+L63/nGxOPG+fXD28eC+5WUycPO3MOb/N+b4MHf6IbLxsXP4sSc2+Cd/Z7s7OWc2tvbgpmbgp7k19+f7Prdm8/9/fmbm9ydy/XV/MTM4uXemfXr5Jr7ld719ZXk4cWV5O/K7Pro/pnq6+D8xOTl/OX9+MDV/Of4+ejg7MfMm8/FwYbq+MPb1cDH4N374pXcw4L7y+ucm+rBy9viwtf/1df3ycL8lfnB+9T+6t3l3PTC3sfF9ObGmf3dlMzL5cGentXB3p2a2ZrExszE1P7+4ciZmYbL4MDH9Jv145r+lJ3o7pXCz9/hx4LFx+T7+d2a+p/j4/zp6+v34JqZmtT068jB+srb4cXP7/6V+ODP4N/539TB/J/k/u/4mOPMweDGwpv4zMT33/j9xuLm3+jagpT3gsnH18/XlM/jzOLszuLqm8HkwfzHycf93fr02duCgu/YyOLDnPXhxeablJWV4d6C/ffqwPn9guyZ6O7Zz5n5+tfY+cf5xenLn87jz+Xjysj1x5Xl55rL/Jjr6MjD5Pfd7p/3yp3b+czX15qVhvng6dfU2fvngvWZ+8DJlZ+Z/86cn+mc4JjIyciG5cXnlZ3Ow+n/zOqCw++Yx96agvea1+vdn5jm5erg4tnelOHeyOfbnP7Ly//7guTO/5zA4d/qz93G3eHZ1+7P1enV587A4dnC/4bE9fjh4/f/3df5guuC+tuY2frC9OydnNnc/MDDw8PDzuPJyMvJyc7by9vb+pvfzs6b/8DHwNfl4ff5++7v1N2V2ubk5trG/s7jlcTl5+jG5en7wMyV6ZqC78r3nNzb5cbomZjY/s/3mdrXw8vcnerv9en99PiVnpiU9MGf2M/7noL0mJSGnOPC3OCVn/Xl19XAzs7OyZTE7sX/nv7Uwoafmuqe3Ybk2siY3v3D+eyf35XI6YaV3Myc9cziwdzFhurLxe/s1fvs/OL+/tfG5uj6+N3s2vrZzuTg7sbV/t/63tTF6v/klfXgwpjZy8jL2+P1goLH4YLZmuPG2eT51PrenPfcx8T93tf13uLd1ZiczNzO+8jggvXY3Pya3pT4lZSb3cTrlJWY/OXC1+XDmoLEgtf0yd/imf7m1M/Xxtzj2pXV7OLIwMTL4cTIn8Dm98bI2eaY94b7nvfXyc6V2//16cX6nufcw+mb3ffh+dea28bG2eKe4fqfyJrkms7J39rGyevLlef+npTA9cPc/uLPx9+YxdXC9fuc+5rD4dzK4N2GmebLmob6nt7V1f3Gztng996GnsHv28ee5//lnu/Z68yGmebDy+LDnfTLgvjKhtmVyIbdnZ3v+OjL4v3I6/n7nNWUnMLAw8eVlJ3A/ZydnczA5Z7BwNf9xP357/Xi5Ojgnuifz9uYy/jZ7/36y9fL6OT33fzh+tnA5urEndrLmobcw5SbnuPhmMKe95XAzuL7n8/amN3L/JzC4crFlOX5zsbO+pvCmsfrlJnLw8aYmt7Y4c71gpqG1Z7l5Z7j6PWfyJje6c7C6cH0w9me/uTsx/nd6fqUnurByp7++dzF/c7J7sCb/PzBwfjO6u+e3/rq3vn/mO/+xufu4sfu5+n56NTA6+D9x/nl2c/en8LkyYL+2ObVzuXGn5j6zNeC+v3G7Mqeyeb86tXH3YLb+fvBnpqbnYbL28vMmMTgxeXB1+HPnP38nNnUy9Wd4ZvilfWC19XYxN7Ymvn0lZXnz4aa+9XV18b8mveZ4eD5+fWYnMH3nJnYn93bn5Samu/e/Z7in+/GmMfJw92an9yYlJWbzsr3lZSYlMLb29rsmcuYhtXmmsKU7ILL4JXF5d/VnZjj28Wf2dTMzt7H2sH+6ffPyNnqnemd6dWa3+THn+n94OXP9fjn2sPhlIL934LZ+P3//vr9wsXL+p+ehuPA/p7Yn8SCmeDa38vbxNmalJqGxcnbw+f0gtnLlOCa2OblztjXhsz94dnB4u/dzsjY/v7J+96G9O/B+5/phurH297EgvTv2vvuyJ+UhujJ7M6a/4bv1eOfmcj1xZX76pjdzOHXx9eemODi9cnYn93AwP/s38D33eSb3uvF4t7nmsXHlILBnJ7v+viC3eblmO6f98bE1f2fz/+f4OLJ9Nzm3cjf2c/s+szrhsb65dz65czj/u/mwOnc4Mze+vfdzJvjzu6e2pSU68TMn/T/1+XVxd/d4Ozg5/mVwfic68v33vrfw/6YhoKC/Nvb38Oe6cfayJzm+9if+MfE6uaG4s/n35qelNne6oLllILYgoL+1fvL256c1J3V48HqzPf445nfytTMwNuUyNvc+OPB9cPb/cPY597E2uHh2ILg/Zyd4pn86+DV3OLY48GGmvT7msvb5eCC9cDd/N3ggsyUwZjHgprZ4p2fyZ2Uy5Xi6/mUlM/f3NTq+fjbxu7oxfjV2NXV6uv1wfXHnefr7u7iwP7G78v+x9fc2uTo/9Xh1J/b9O///P3Gz9fj5sjn58XX6MzX6/nDhsHfzJjH1dX72diG2+r1y9vc952flMKY+8DPgsXDnuX+3OXixfyYyp7//MGd1/316e6G38z12Zj/9dv61eLileCa9/rl5pTIgurh2+Wb6IbX/uP74+vPxZ/G+c7j1OXY4+Ls6uLfm9zUmObr/sz4z+jl+/r+x+H35NSc+tnYwMHZ19zsn4KVhpXDmvjBmcCd4vX8356a3NzG2OHCn/XU4ef/++7698X668Hk2pXn9ML8n+WY+93/zp/UxfTV3tfj5PycxOjr+sCUysTZxfzr2cr5wemU9Z/hwYLXmOKayN/I+sLi5cvImc7O2OLb5fiZnZWUmcnHx8Ke4fzjyezfxf/b6p3M+MP19c+c5snL2OXJ19WY3tz71dSVhs/Myp3h6Z7B5+7H/t77huHm9MDCxZmGgs7izMzJgsuelNqCnp/k/dfdnZqbmuPkx9yC4pvfnp7G75uU3vXZnt6cxsnV1JudnsvL38P9msXYmtr93MKegvvH7Miewfn92cTknfSb/vfJzuWfx/747v/v6ODnwOTFweCYz97Vz9vflciV78/h+Pjs1NTs7MPO2+jBgsj/zpX37+PBxoL34P2CguLgmOP16eaC/c/B3c7hmPnm3+rmmfvI+Jzd+fTAmeLrwpTP4prG5NX34sjI4ff7gt3q4pjgxNj0wJ7h5er94vvP4MucnNvO/+zPwuvD4O7X6p3D/5v/492G292VlMnL5eP46N7K6/jk9Ojqn+D348qa4NjqwJj115qdgs/X5MyCz+HZ9OvLgtjUw8zJ4/7m5/ro1dTanO6f4+T6m+r34+zZx+L69J/rwszF6f/Zx8/61cTo3fTo753ryvrr2+je/MP3n8D83Ob+xpjOydedxfXi4uKfz8jUyM7IyJXG586VmMLM+tWG9JWe1OnXyYKb7MiG6+qbxsXa95vmx/3cx8eG3vSC6p/bx/uGmOiGyOLhxv7B/u70n/vExdn5+Jyen/zC2Mvulf70lYKU55nl2fX32suC4PiU1N7bnuHj1/TlhsnU68PJlOHby56e3+nFzMiCyPXe2t7HgubXnOnn68TA+5To4sfpzOn0/+7s+unsxe/KxNX1m+Hu69/F1eqYn5uVmMDi5MTvxN7G7N/F15vp1+Hr+56d3f36yOfIyMuUweP3nJ+ehsaGx/v/nPScmsX369zA9MbH6/7Ax9TZxfSZ3cfonvifwenb75XqwM/728fU78X4lNnEyM+U75zYmsHDxub46ZrX787Z5PWG9dj47uT1y8749Nvi+sPnxeb+x+HB6uv098Di48f6n87UxP7cm/ea5cOCnp7qzMjLlcnfz+Gd1Pfg2MDi357X39rgmIbY5PfB1+PnzMznzMzU+9zfwPn86Pqf2J3jxP/v7+ad4+ja3u/bhvTPzO/m2pzB3fSYz8fgwsHm3v7E2Jzu9Pfhy8zb+t+Cx5TCmoKZn/eUgtjq9eWYwd386PTm45TMyf3A68jm/9/h9/Xom53X98afyZ3bnpvez5uYwfzE6PT07+jJ1Pj36vfU4OX+ytnDx9X354Lu2ZTMhs+e5drE/5z9hpzr68LMm4bP2cKC5d+anMXvw9f729TC+sTB7/fq1MD+/Mr9y8Dv4NXm/vT8ztTG6+nG4sWc9dmb3vng9Ib1+tzOhsLoyNrB6OjrxJrh2sv/xOSY6f7I2ZjYldX8nOGGxcXY257b2OqZ+dzPz93unOTv7/fEnfngxtjq9MDq/cX63sjVwfrf2dqY+OXXnJib+sbj15vA28uGm8Hl9MLZyc7P25nVxfXi4cnZ6cvV5sDXnv2cxILohvfH6t3OyOb795yawcWa6+OcztT078b8/OaV/9Xi6sHA1Z3j2/3D5ev/+8nYns/Py5/97tecnJrfx57u6MDczs7m1NT04f/e79nA1e/V6tTn9OPB3MyZyvzq1Z7r/P6e2trX7t6c+t3+/v7n6PzI1/XCwfzU3vqa1+LX2Z6ay/7o45z53OaU9ObbxYbg7vib6Mbg9PT3xP3kmv+e2Njb5sL5n4L0lPqYmv6dzp/c69ifleH5ye+az+LDz9T85eHm5Nnh+t7n4Mng+vrL9Z+d4p7L2Jv+95yUhs/DycPPnp3E4NXfndeYwpuVhsHlgtfJmN7inpzInczO48TI//fi+P/3mdri4e745+ve1P7n7//P+tX7//j5+8DGgprgmvXLn4KCzOPZlJj89IbCwsrE/MLF+P/gy8fYy+rc5fj5yIb++f+fmsn96pXEy/3IgsPJ75z46Jr8zM/r2sf4+prm+ufB9JzEzNfKwMz4ysT43fraxtuanZj/zoKUhuSa35uchtT3/cSegurb153Ezsjc5JXewuvG5uHP68Ps6OaZlN353pvP4Or+nfrm/+jP98To7Ob0+MTczMbM65nPm8XemZqUm9XLgsvPnsrp49uf3Oba6+Ho2s7u/8/Xztr8z+PK7vno5Oz35NTnyer/3uvoyMD63N6Yx8f/6puUyp3jx/+d5dnc1/fI2+r8wMDG+O7a4un9yP3r5M+GgtrKxdz/xd7H+fX6yufK9//mx5vZ+snLy4Lhn/mCgpmZ4MfiwMvD9+7q++H8n9vb9OXL5d3smMfH6vvH2fz79+PUwermhvXA39na/ZqCx8T7+cmCz8f8wsPl15Xmy8uUmfvInOPPxv2e2Nj14f/m4pX75Pre/NrE/u/L+uT4mf7M9ezg2ob5m/76mczL+duelNfIntua7t/Y1JTjx8r8zsrB/9rv6dTl+N75yO7L/oLihsT/y8Da7NjXgpWZy4af+8qC25/B2eTj/MT3nMPunZXm1erm65zZ3fn0zvz6xsLsm8DZneWZ/OOU+JyY+dyV3ZiYlNfd68bP9dTk6Z6ZnIb5lNnXz8Oa1JXe5Zrlz+TU3vXDw+nJ2Znd1OzElOfF3fjF+fns3+rAxvzEzvrFmdeY+Z/m+dufz+WC1dnLlcLB+9+agt/fxfregtXn1ZzL5vv755Xdxe6ZwOD57sDMn87/2uHk+eb3x+f/4uvoyMfdzOuU7573htj96pScnMyG2erf2Z+c2Z/P4t/c/fnKneLYyuXj/ujo7Pj87srKxcrM15X6w9Xu5NWb/5n/xef72p7n9cuUzvXfgtfU/ur4mZzd6/j5xOHZ/sbJ5PuZ6ezX7u/01JTk/8X05ILY+sP+79WU3uL95eDFy4KZgv+V/dvO75rjxczO/enrz5jP5vn03evG4dqCxZ/73O/d/P7V7srb3ubhzpn0y/3MmN+VmunJ++7D1cLe6fvc4uvu7Ozo6cbiyNrl5dWb+eLD6uXfw8ray+fU/8DX18eVx+b9/Z/9xP2Z+vzXxuTE2eiY/fjVwcKe+fT0xMqYxMnA5//F98rb4enlz+CC3prImZj03urjgvid+cv45vv12OyCnvr/mcH1m4bh9+Kb4snk/PT618ffxN3m/eLf6PjBxt30xunp48qf6+T01fiazOrIyvf69c/OncGCy5SG3tXI48f52cj14ZWflNTd9N3jm+7B9e7k3Jzvwsro2s7k9MKY+cLqhsfZ/eH/w5WUzOPI192eyYLOyNzB/N+CnvvX5MboxtXK1dmazsv+/eLm1cmd+eD/4u7VytX07Pnk9Mf/1Mye5ZTf2t2Zy4KG4vjPz9nAhsucztjA9f7+z8Xp9eTv4OLYzPzK5c/m/9nFwvz96fybht/Ymprd2p30lNeb1ZnM393+x/ff2OTayd3n7v7d5Mj+9MHM2vzMx87j/e7B4MPo1OH15tXfzMrd9OPM+MDLlJjchv3f456e5d3qn+XuxO7G/ez4+MSZ1OrYmZya3/vbnPeZnevg7tzqn4Kb++HKgvjU2uLdlN74/ebj2enp5+jB3/r77vfsndfk98X++8rsz+acnf/9lOSCn9XD2vrAw+HL28PCntnJ6MXf3NvZ5svl9ceU+uec5pzlnteUwd6U7/mG3O7OwP+d+uDY7urK4fjanebHy8D6293r6ZvXmM7h9P7mmYLmncz5/eLiy+Luz/+C2Pv0mvz/wdifxcSf79T83Nn5//zl3tqGz4bLyuGCgtee9IKCht+U6OvEz+v+yt3G7+6Y7Mrs2ejD18Db78OVxNiC29nq7OTg5Onv68/1mcPGy5zPlZWUxMHEhs/g+snsnp7n2crXnuvB6uTL/sbV78bC4MD7+eP33NTU1f/++tWY3NfLn8nl5s7F4fT4+sTh58b0n5zu5Z3/hpXhnPfq1/fqysXan53598PexpWGhuXslJiChsjOw97J1MP85e/k55n+6vX/6ZjnlPnl3PndxZuU2dThztSC6oKZ4ePZ1//j4tuC6O6eyNvqndz9653P6v/Gz+6dhvnozu7nn/TAnOn+lPTm9JXG5sWdxffu4fTa4Mn6m+LCztjY2Nrgysf5+srj2v3CnsvI45+V/8H/zsvj+p7/xsPA+97u7M7F3+zG7OrkwMycxen6x5Xk3ZWfzIb9z8zrzszo1N3o7PWez93n/OTcxOXVx/nM/+nP+fz/4JXo2uDU7uvE3OPKnPfd+//u/sHB6+Tm5vjsyuz85Oz0yvTX6p/Y4+DJ98zMm9TK4Pid+8eZwdv9npnUgtzbmO/gysTkx+eegsv49dXo9+bc+pzex+v75t756cbgytvp9+7o99/C+t/KmsTm++LH+9717tnF//jY4vzA7tqV9/TMmcXk3uzrxNr33c+fxeec1NvbhuCegpvUw5TY3MnBycfcxcLHyv6Y6s/85u/UxuXi/8mc/OKY4Zic15z43oLX/8iZ6dzdhpqZ+f333Ob4zvvoxNXG1/fi1N3nw/rvxsL8ldz89NTunc7Y7MHn/v/E6Nfj3f6d9MGd48GYmeDH6ZiVm8ji/uDU28Xv4O/sw+fH5Nvi25/ExtuV1cb++ezo/v76wejE/+z06OXgz+Gd+PXDx8HI/O/q1ZXBxpXY5OHh2JrOzpXF1eX62Pf86OTkzNXH4PzB7PyG/J6c6fqGlZTL34bsgtnJ1drl7Nfj9/TMm5761cHH4c/r/d2Y4/7d+Jj0zsnL/Jj3mJzXldqdnoKCmvXbmJ3V9Nr07OjC5ILE9OTVxP7o5PTvmeHvwNjZ5OPGgsv97P2Ugp+Gwpudx8TA4MXd4uDd7p/3xPjA7NT57M/++urqxvfU6uPZ3+XFwOvax+X/9P7U/Nrd+ZXs/srJyuT1yPj37obd+86G9erIn4KanJr0mv376tr16fjO7tfK59fc95jGw+TCwZ3m39799eXjlZjb6dXngsjL+8XE+M/14Jzq59jameLn9ebm2+TKydfOwtz3+sbg79X56d781d+fzuzU7uDd/5zA3d/66MX45p/155vd5+H5goL315SVxf7K6Nrn3tfDm5mUz87D157C+Zvd7+z86Pr+wMb3/uTfn+jm5dr0/ufh9d7imtnElcnP4/7H2c/V3MzIzp3Z9J30y4af6czBneDZ9NXs6ezh/v7s9Oqby/71xuPXmsGG/YLK4+zq5ZyVm8fmhsvJ15mV/+DA+ZiZlfSU3+DB3PT6/5rFxsPp6fzu+c73+Ib6wfuYlZrO4u7s5Orh14KGxM79lZro7OSfwezFwt/P9Pr835rXlM/l2c/M1Ob5/cie6J2Z+MbP/trg/tTq6+jG1+D7yuL+9P/G+NXd3Nn+4crnzOHmzO//6OfrxuTo29n4nMiG/93h/9v6z4KazMvJgt/ehoaa7Mfl5enunsX65u7umc/izp+c/v76mP/axZ7Hmd/qxuH1np6e3fjoztTpxOOcz++C3uXm2t/Hw/XLm8Xl5+ri4cDswOrj+MPH5uns99SY3OfF/v/f1/vEn/jU/OOf69/f3dj1yP38y+L9y9jg9YKa3OHcnOnczPn6nfnr4cGGzNf59Z+VnJ3emZ/Bx+Xo95jUytfs1OPFm+mY/MPHn4abmJSGy+zA7pnJwZycm8j1gp7e7+/K3uf5/urg3sr8yenqysTK5MzHhpmVlNmU/Jqf1/fenM7Z6sf/2sTg9cn418LM4Mqf7szF/t7J38+d187U/evk3sfe9JvXwP7++p73lJTj3+b71NvBlduG2+nbnPTk3pTo1+nXn5nOye/g//T79OHkzv3L9dzC1Z7H98bX2MDp1ZqYxtfd5u+c3f7v3fndysrF7sn3wvruzMXk5Mre+p3l4NXr3c/cn/jO6ujuzs7Bw5qCzIKVhoLbnoLe/ubKxv3848D/9P70msD0xeTj9Z2VhsDi6MfB6ILp6/TYlZ+emNzb/e7B9N2U7ODf4fv57vfV2pj4nsmfnd3U/Pzh78jB5M/458DsgsL0m5udnOTg7+7+7+7V48bU6Mnp9P/v5uv44+n8ndnq14baxPvh69+GmszE9e/snun/7//J9f6d6NSY+cfm+8735P/X4fTM7OLax9jk5+iU29uCy8iU15qemcPr5NzH2/re+vng9dec2JuazOKUz97k68rUn8br4NfgnMbd7/Tu3Pr/lZuChuHay4LbyuXY+v/YyeHp9J7XlZ396cWbzuDI4ubkmd7A1+zgx/nPmMXHwuTq2YLMyNnV58TXy9uf48X33Nfq19n1z+CfgpXLyILi9J/9zILf2ujK6ufM5O7c9f/g49yYz5yUw/6f48/8nP3izv/7z+Di1+XowJT0m//o9/zv7J3o9+KcwdnEzPrn/OqZntfq4oLc4JzHlZWU4O795dvA7+TX9ff66OLp+ujv3eHG1MfY94b56Z+d15+chuDbm+zgy+T91cOVmsnA6N/n74L46e743/v5/cjBmJyeyMPdwJz/9cjq497KwP3+6frl5+jGz8/++8XK/ujkwODj4JjrwejY/5jUwevm4snn3PSZ/uPkwZ3J6f6GmpTj5577mp/Z+fn/1drC//n5x5vByIaG/JnX3OL438Ho3cHU3erH2eqZlMXoncH43cvb6dWG1JzP7Pzl2vv3ycvP/uH+z+f++/jG7Nz0zJ3B5MXP6MHY4NrAx93F/8DZmsyChsWC25/7gtnlxZ3+7uD168vB6obc3tn49M/0m9fb75rl//7+yPfUwP+GlJ6Ggp+a2Z7XnpTjguuC1+iZ6vfK4ej8huqU+Mvu1OT3x+z5+8vX7v3VgpqG1+vl4Z73yff8nf/6/sb47Orb5e/Hz/Tg78Hh/Mrv3tn66OLmzMf07vniz9WdlOD124LJz9eGgpn/htjk3ODH/tTo79Xg5srI7NXJy+fDmdqU4pmUlJ7CnsrV/u7Y+frOydj1wd2em8DlmJmVhu767/3k9cPL5vffnJSCn4aZ44L+/sHA1fnu3vTq4sDmnd/d+vvpxN7I/uv73uTs/urBm5rH5uj86cT65+DKnJ77xPSCz9ua19/fx+HgzOqU3OX/mt/9/cvLzsfn3sfp5sv+5vzk3//a6eDryu/d3/7J48Pfx5We/8ma2MPezpjO/JvX2cv7w/X96tjL257J18Di3srVxfr01MXowuvs1cXcxczlxZ336v+dnOXo+8bMx+GYlNrK4Oj06d7s1cD8/v7GwtXF+Nzk2obI4IbL457UncPCxN7Zy5X97+Pr9PXX+/rv9Z7EhoKU692a6tTB6Mr82emex8Pn/cPh3drXneng5vr939vclcng/MXs58LUnOfk9P7V7930wcDm9/3l4pT13MHJlJjP29/px9TL+OTFncf4xvnv4eLV3OeZxNuelZ3b2/+Cguad6Zjb+JWc/M7C5veC2f/OmdXp+MiY6YLXwcj45d3Yws/ez56amNvMm5zI2cjYnvqayNjExsbk3pTh1Oj//v7/ycXd68DpxOH5+vjKxsD7xt333JTGm+fm7uP53Mj51+fX2sPu7ODq2+Pj1Jj02cjLzJjd1JuUleHhyJrE5cHi7u7imZjFxcHo4uKZntzi3MH/6Nj5z5vAntvY6P755cbY4OvrnNT8zuHmx8LayNSf/tXsn8Dd2eTn/Oza1cL6yt/+65ua3+Dl5Pv/z+zVlM/o+PTMnv7e2tTswvva2+uVxseCnervnpqampTvgvTn/PeU9MD979X9ldng7/3v9OXFxenCy5Xiy5melMLn6f6b/cT64ZSe1MKGgpSU4Z2enJTJ3MvfmYbnmfzsxOaf6+Tp6eXVysrd/uDp6JzH5ujOx9Tl9cOaxcP5lZWClZWG3/3kxv+a3cDo/Nn669+ZypTa4cOd/8yahueCwMSf+97X++Hi5O7n9OP3mfWew9fG6/7bx+mezsifwPT/9fXh55vL9d3Bwp2U2JXJ/d/XzvjV69+a48mG/ZmZ9+ji3cHmyMnm3YbM6Pjk3cHm4OTa1fvA2Nnd4+Sb2d/p5vj8w/3E1OfZz+7Ewe7u2////8nJhuPf1JjLwd6dlOnsxO+C+t3l/vjG7p/Zhv7E4Mf56sXl18DY+NXa2cfO2f2b2J7f4Nfc+vjB1ZWCxPXP49ifn5zAwsnqn97O3fT+/JzZxf317JXo9PSd45nX7uLk3/TsyvT82p/A3Mfa1+nem/next34xZnAz+P99cHC5+/H357JmZvi68LHwsad3YLf4p6U2Ozgz9qCm/2V15rqyNji1f7d+uDEz4KCnv+UlZrJzNvbz4LUwpTH6Ojrz9+f/eCV/Pzn7szq4vfqyfTMzNrE7v7sx+vO+uzd2pmUnoLcxv3A19Xd5Jzg6cfu/8HY59zEnN7b+OCV9MDD1/Se6pnVm/7k+87vwMPs3Nnj2pzf1evY/9nIy+vUx5+e4pSbm5uazP3L6uz6+cf54PTh6f7ex8f97sHmmeDCmebm+srC1/rF38WazuKCxd6GyP3p5/f+zM/I2OHcn9nf+/WV/+Dm4dn4nJnf3eH+6ZXnzN31z+7exeLA+efBmJvq79vhweL13ev8ztX4wubjxOH6wcL52vjdm9XI2ZqV2tXb5ZzL45/p+umG2/3B99mb+tfJnt7cmdXm/5iawdXd6MH09ODV+drO1f7U/sTi3+H3zOqbn9nB6v7g7sziwvrcm+7g4ZjZzsTM+9fA/vnclMiGgs7LmsuC3uecwob3w8eb3fz9w8fexeDghsPH1OnU7Oru1efm4vvo+J7bw/nDnoKU5oKGmpnY+/v73dmdncfiyP6d+czq4Ob0/Of+4Pf05uvk4/Tg9NjA5Nrgz4be/cvsz4KUmZ7f+PWUgvXb59rrwPT77sn+4MjJ3ciZgszpyNngnpT43eDIzM+d+8j/7OvvxOvY4v3bzsfegsDrlM6V7ILb6+HrlMvl6J7J25ram+D1gvrfn93F7Jyb/NTe/Jr06t+CwO+d6OT/wNTuxdWagt2c6frOzPvU++rU4+PO9NT6n5/n6OfemcP19M/q3+fM1drD5diG/sTEmMLP6tXg55ycwuLamOzGwc7c+8zf+9z569Tc++Ph3ZTjz9mflJj0hvTc+OnC6efl++Dqhsr3xJzh/NXi2fTu2sfkz/Sa/J/01fSe1cXdx+rv1+ve+vXf4uaYwcLM/sfd5fz+4MfP++XL2/r9gpru7J7LlZTu2YLb/Yae/+756ufCwoaUw5Xq4IKf9crbysbCx5qfy5/03evp4sTm/dTL4Z7X3cHbhpiUz/XD+9XhytjkmMHU5JX/npn/xdzq49nf/M/e6uXn98yZ2pz54/fjxMHdzv7OyeOemt/Z5pT3+sH97PSZ+NXOycT0lNnGn4KUmeqY+Z3o9Mzs4On3xcnn1cyb7Pvj5d3D/8uUmNnc7MSd/93blcLL39nd9ebP/cTU7tzdxOjF9OjD7M7VnMrjysf0zsXi5e7/9eL0z8iUypSV/sDc9/vc1f/K+/+a6viY7MnF593J5uf5n5+c2+POzJ/V+Mf+lYaUm+ba697L+tjmme7G2d/o+Mj/39/4nuvl1Znc+d3G1JXM6MP11//q5ob4/J3529vb3ePi9/6VmZSU5sWe3Of45sLV7oLhyezr7u/E1NXV+Mqa6OibxMTb+MSf48fs1Z3l2ceenff0/cjayZr/xsnlgt3Z3sX/6fr625nGwvWb4OL87v2d9emVlcjO6ODv4P/mhsHC6JTL9ePJ1Z+bnMiChv3Dgp/P98Xdht7c5sz71MPp7OT1ycjjmdfEn8Hdxvf7xd7a6IL95cuZyujh6eDnwJvD18nAmt7Y2Nfg5piYmZnIwJ6enp3pndz/3puY7Mn95O776sn/+87gysTv2cX8mu7hweTvn8Xf5ZqZn+CV6oLIn8jX5PSfw8f32dzE4/nqxuLYztzX+8761eTqzMz9zNfg/uvo98Xj3dnm3eP+yMvP28v628Pqz/eUy5zj9fng15rJ58XjyN3I55ru/svF2MKb+OHs9ezBw8CZ24Ls1cubwNng+/fPwpX99Mzr29fL+tvn+Pzc2MjImuuYlcve2sbX6cXI68fHx5ri++L4w/iUnMrilPTY/OXExsHi4Jje38CY7s/vz9mfnIbJgviaw/ucmobazJuG2s7qgt3elN337Mv7n8D6/dTAyfzvlPXH+v353fz56vrvzJzDn//L3cnamcfY9MngyJTL6YKc35je+ffYmsvb+cjL/t3u/9/AlZ/G/8bM4d7J9+7u9N/qm+zcn8HKwO7v497V/d317OvG5v/klcTbmcnpwNTHnJ6CyN/44NSZ2e/Jnc+bzIb5hsvX59nq2oLbhtX/48L81c/q4Obl9JnO/t7MwtTOm//hweyVzPvhz4b6yMvIhuaVlZ+e3u/MzMb95uvZ3Oid3sH8xZz599v86Z3n35T6xNXg6tvAnOHLy/WC5d6VlZX4/pvj9fXlmpjC9OKU/P//9M/M4MLJxdX7npjsnvvG3sHv9+ri+fqCy9rvxc7F5ujY+5vZ5v7FytzBzt7g+puc+veV1MzL4e/bnpSC2ILM2Pidwd3pxe+UhpSdydfd3p3L5cXA//jA3cefydzV/J3L4e/e+ev4xOif2fyfz5zX152G6ZXIy4Lc1fnJ3p+U7IKd+8zZ++Td5+7L7Nee9Ozn6e7u6uTE58rZ6uTn5P7pwerXgp+C6dTnxNrl9c7i5Jvi9Z7PldTUhpTD5f3XyJ73ne7E5+/k3cPa7OLH9Pvq3pzm+Pj0/9/63OGb+J2cxebj4P/Bx8P/ndfi5Jmc+tXk3sbdmPX97/zZ4vr0n93LwOPZlJn8/Mqa15TY/cHjmcv/6p7m5+b8797F5tzv+cHu+tTu3MGd3+rYy/3c5puVmM/O2cOaz4LI/OHgy+qGwOX75Ofu/t/n7sWU9cPgwpzFwsLV2M+b25qUm+Dj6Nnqy9vbwoafz+rF3MzigtmbnvrPw+van57J4czm7vrvxeH6zv7hx5rimtuV5OjUxsbB6srC18XYz+bFw9TXnZSC/+78/NjD9Nnp/J6ey9v9/drs3sXn7/6e28D54pmVgobf+ePAms7DxpiZn8XE48D33t78/N3M393LzJuYw8vIyIae7/+CmtX+/9nh/+vk/JruyeThwvjs3tfM6obPlNea2+yV4Zjb5+nCleD6+p/o3ePPwJzb35uGwdqf45rBx5Xex+TU597fntX/7v/D652d+Pj1ntvI9YaC3uLH7Ned6e/BwPfZ2/zG7Mj/3vj355j+3+Xe5JjH6fTn1ObkmfTo4PvU3P6bz+X628bd7+/a/+nM/9nm6/jF2+HHxsriyeScgpiVwp/9gobI99fJ3p/p5MqchoLA9/SV+ZjhmMPJxMHgzMr0/ubc+N/OmO7uweTF/fuY19jY4svDm8eUzODpxc7c6fie5vn83OnE6MXqn8qU4Pfq1cbf7vjF3Jr11Mfiw/mcw4ady9796pT45ML0huT19cOaxZ+cgoL4/+mZ2PX5+pSV/e7M5sH05uHAyMCVmcb+m/XcmeXuxeHd2/nCyejA+dz4/vrd2MjD3ZjE3PfV5938gp/J2MjXycuclMv+hpSGwsL85sKax+qbm4KC2OfX35zHhp3e3d7hxZ7lhsXjwJ6dwv7/5vzO957Vmvqb6J3awOn1+fre+cru6OjK/v/d9JTA9PnX7MLA+Nyf4+nI/czV3p73y+H4lNv31fj//MDb6P7Z69/+n8fF28v93uj/xPXUm/Xd5fTJ+unh7NqVgtro7Pj/nMnJycn6yf2C3+v6ldv1+8Tf+/fu59nZ+pvLn+LCmf7Kwsb4nJj87p/gyfub2Ybc+9fVgv7u98zj2JrLn9jd6sScycnq1Nn73/X659/V6OHd4MXBwfTX/uXs+8XD+5771MH/wZqamt/Fhs7Lzur7wuPVzIab3pjJ6MLJ4t7C5O/g3P7b5+/h+//f58LBxvflx9eCxeTe1/jI2Njs1dn55sj75cL8/N/8yd/q1cL03sfq+M+bmMTF2tTF5t2U4Z799dqC4NrZxO6e3cfV+tnL2/3l4ciCzs6V39fIlcj9z+Hk1cHDztvBxsLD6Jnj7sLclNqZ4N7j6cKZwPibgtnvz5SU7OvgyNjC2szl78rc653+4OLAgp7cm9SG/cfsmd+Y+eHP/tSGm8/jyJ/L9JrH6uqdhu/AmO/G3sj+7P/f1Ib43MHe6uHBwJ3cmM/un97exdXPzNrv493r3c/VlZ/I/frb2Oj4yODPmN6Z9PvV5eDd6OLM3OvB/Jnm4+fFyvzulIb9zJXj/+LGnN/Z39eemOzY/Zrj1JrOhtrrhobd2fWCw/rjmoLXm8f928fv/+XVmvqe4u/m79n0mcef793HxujKm9vM4und++f7/vvG3PvZ3+XZm/jUlOTJmsvX2ceZ3evh69WU4e/u6uv0+uL3wp/d5OHn+Mrh1OrmwfXFnZzi18vey/3o5tXPy87i4/uUgpqUx9r798jZ9c7g2prDwd/p9fz459fU+OrU1cL4ndn+3Oz9w/3v+8/bm9jK1e7j3Jmc59zA/tn74fvuyp7lzMXe1fr/7/XM2fv41MXe3embnpj06fjsz/TU/M7AxcKG/Z39+8f4n8nP1ILPwZzp+JyY5O7c/eTG9MHF4cXO4ff0zN2G9Zn4//WayuCcxez+5ufm2Pvk3MGa5vfJ4cH4yOLq+5ja5fri3dWe1eHU4pTcwdvbmuXq/p7H4PjF3sf++MrEz/vKmJ3clevG1Mniy+WamPiG++ab9+PqnPed1MzO3f//1JTOyeL+xPr548OY1+Tjx8bU+O7d+v/G++fd2OXv2sno7pj5xMz5xvjk6Pz7xNn73tjB/sTc/8PH1dme6+Db/cvfzv6VlPTMm/j41Pr53NXY2dji2N/k3c7Zy8vm2fTcxM/OxeSZ4OL558vB2tjp2OvC5+DZwfjX/sjH+f/X6sKa9f7X4sP53+bfzsnj2OOG2prewNflwZXqwPmflMnbn8bM+szZ3Z7B5+Ph95nizPfe3szFxdfh2t78xPrblNycnM6GlJX7w8Oe2cTM6sSZ+NfV1+XrlefD4ezp15ze+sHCxMrmx/7C+cHFmZ3f/9WV1ZiGzsKdxujB7tXG9ZnZ4MD/9PjA/+7K6fXlxdz95OnX4efV4t7f9cXC2cfsyv7B3sjq1YLl+N6dgpSZyJuC2+HhlZj84OXpwM/+n8/dzuHYwevd+N2YzOXv9OLO4df97Pf13Jr41cHc18D7n96c25za3eXXzNjPy5zl6prP2Z/E3MHj4PfOztvoweSd/cHg5JjkxMb8xOT0xsTf9/r4+Mrcx8n64+nb997+35uYmcnJms7Yz+PD18GYm9fp6uHrxJjczJ/D9cL/ncncxZmbnePinJid6cr7neva5fTO5NjPwuDg1cb53pj64sKG39+VlZ3j+c/6yobkncvLw8HK9Oju/Pvj5Pv43pv04sPby9vDnN3nlIb45dSVxujKwNv7yp/U6sjowpyCzsf0n9SY/e7F7MbJ9+/q4fqe2d+fgoLcnZqagsH33fvd1cPJ/t/P156CmN7C4ZiVmZjI2eKfz/Sax4bH+IKbzPTkxOX/3urk9f/k5tX35uv44+bCnp/e4oLOy97J2fWClNTm/Zyehv/Iy9r62dfO9cLCxNmflc/53tuelYLb1MiUgpTGmILY6uX5nN+emNjf/sP43Oji3+n5/uvJ9MzU1+r5lM7i5sfD+JvA/8LI5eXFn4b34+/65uP9hsbK/JTLz57I9Jv519z3zOrZ25+a2Nn4x93j4t2V5MLu5OLk5OafnM7/2uv0+8re697g2sfl9d7vnej07/fgw8nb18Ofy4Kd6e/a6MbgnMDbgvqCnpSfnM/1lfTVxtzcxsnrxeX62/WV98f3+/rc3t6Y3pXOgtqYmJjVnIL1+svYgtTu1NTInNeZxdzJ2YLiypTenpqGwpuc7sjknd3AxvjE3Pv5xMbBxfvu+vr63tnd/+Drzszr/OrFwsye49iYz/WC29vB4v3i15/L3Mnb+9jO2P+b/sTY48f5+vWe9ef3htz+1/WayvfX5PfK5OTK3NnM7uLk3fn+9JTkx+za9djf25vg3MGd38flnN2egpWYxIKegtfA5tn3+eb6yp7qxZjb+suGm5vXmMzfy9/BzsTG4PnF/szC/8nP7PrB3t3vyv/r+evrxsyG9dqY5+L12/3979jYmtjfwOqY35/038j33f/azu/g1/2c+Nqd9fXlnurVguCZ9ZrB35yexuie9Pnh5/nmwfj0n8/h68Dux/TU68Hq4/rc/Pv15djf6sXMzv36yfvbns/v7sbA4pz0lMXJ6Jzdx9iaxZjl4srbw+HU3PvU3fvM5/zK7uPE4cXI+P7E+tzB+tzF+ILu4OTa5+vp49+Y+N/d+9qb3Z39mpr94eXA5NSclNn++fnBn5+G4f6czNf0xv3khufMlPrM9/Xnyd33/Mbk2MPkztz7/urcm+v79ePaz5SC5P7mw5r46obV+O78wcX37u7m5+Pn2N2Zz//J3f/H2ejA7uzk4e/AxMrPm+6Cz5/Fnd3o1fr5+tzLycnczu6YzIKGldzPmpqV+sybnOPPzsH//p+blJXL99zk/sL47pma35vrxeXC/J7E/OHD7szun8Hp4OLC256C5MzB/u7G/4LLgsufnOWb1P/gyvrUz+6d1+ab+ubd+OH735iYnNTBw5qUnsndz/fGmOnq4Pne2+jd7urn7+Tg6tXHxvTl1Nv694L91+vF14KG1+/g4ujKyNr43OuU6ZuCmsrvmsnX3N7H3dTV/cDbn5jL9M7i48f34cfH44b66/XG+vz//v7A2Jn6757849/m+tn0ncn7xIbeguSVy5zezOj16uCdhsXK/Z/Jx/TI4PnFlZ7Zm4aG39/6n9yc+tzBztz799/s687cmMnrxN7Iz/WZx8f64sSY9eab+9Ti/Nfp/sjiw5rJ1JrOlf36nPfmxvf128/X+4LZmtTc4uvG9M77mffv6OjJzP7e697d7uLn/+LF5f7e3dTc+efM5urP3/jewcbaw+v44N3q4NrGx+XO+eb7yub42sfm2pzZ+sL0/5Td/+bCwsTb1dzU7PTH3Jvd3NTEyPSYmtjmw8HZgoLU69uexcXo1/+chpmCytjL/dvb4eWen5nd1cL63fvs4MyZ1N379Z79lP/myO7e4trg68LI5cXc/9rD6+fb/dfUzpzZnprE+v/g5tfvmNjg6cuf9MWc5vTZ6obe1MnMwejLzOv0x+r92eLc3f7p4uL8+uDgzNqd5ted6Oj0lMXazNvI1NT42pngmsGfgsj0nfzk3uqY9IbE+uzI2vSdzP3bx9+Zx93U/NjC6tXbn8Cf2cHC19Tf5uv04sH03d+GwvXm2ev8z+7jx8/r4tjdyMnKlIbC2d/Uw93g+f3v6pTZwdX67MXM9f+d2eb6mOPL+en14d/nlJ/ZzJvUyubs//jo4/rj4+ro9+/o78Tfwp3E5fz/6eqVyOv569TVgpiZ+oba9OL6z/XZz4aYyNiChsLl5Z/U6ODj99SZ7Mvg9ILD7urA2+rJyuD09Jn4/N/Yydzf/97Pm8r658ze+v3alMXM6p37/93I5uX8+vzZ1ZzfmsHM7/7fy8HF6OrY+ZTY3dSc6Ob73e/X6vSfgoaenODP5cr//8ye/eH1npSGnp/q2eeahtWZyuDA2tfpzMzuweT/nN3n1cjv3Nn/3evO/9TM+Nz6nfTi4f/GlObXnoLfysHLnenYmvzJ5J397MTgyZXHncX03ILbm8idlPTI4Jj8zvruyt/Xlebk1OiG18XBxevk+JvE6NXe9Pzf697cmufcm5WClJjow+Wb2fjcxvrV99fcyfnOx5rJ7uzd3enVn5zA+teYwtrbycTOx/X4n9/H7vjH/vz67+WY3eb36OHv/sTCnOT5gpyb//j96cHLm93978rd+Pnmwunc+/nZ6OT8nPnq+cLPzJ+Vz/X3yN7cnP7u5NrExOCZlMXo+P/Hm/z//uv8//7r9P/55Z/Khu7P7ufPxZrMw/vHm8b5/OnKwtvg2Pnf3N3L/MmfmJrj48KV+8X/18H+7t7Z3t/8w+744MjM7+Ta1dTd6Ozf5PfB6p3IwNuelNrM6vzGx+H5+uPCmp3M6uud2env/tzd/uGc++bZ5e7+7vXp7+DY18/Z9d/JmNX+2d/lntmfgs+Cn8fI2uj36OKblPuVgsjqzJ3igp6Vm5+Vw8aV5PT01erux+KU5Z/Fx/2Uzt/7zNzB9NnkzOXmleL5lcfgwJXC2pqa35TBnM/0nu7mmMHp+MrrnPjp+ezcmJXe3/vg6f/O6tjM3eL6w9fq2d6Y497u5ODs1e/pwuLh9cLHxOb8ypzf4cnA75rB59fLztjgyP/jy8jY+Ovmn9rLz5zF7OufnsT/np3Y1Ovi/eLP4Nn99eLa2Yb0xuTMnc/Vw5n4nJn03MXU1fec3vn6zM7Hw8yV9ebghoLJ4Zn15fnv5OfG6fjk38X828XEx5yVx8LE+sv14cfL9ZzE9P71zuXn6fyd4OiG5OXbhpr4yunknZ/4/9Xl9Pr+4+74nZnk+dnZ2O7Zmc+Cydfl1JSUxsvm1feClJSdz8D16dv+44bq5eP49JjB7NTM2cfJ9+rqm+PHxpXBwP777PjVz+z06u/K3OvewsrOxdTD+NzG4uudzOruneLBztn66PjG+/fdmMLInumC1NXb3tvb3+HY1Mv45fvV2vSewcbi3Jub+eDX98794tvo256ansPX2J/rwcjY+pzZy8PU+/Tc9Pz6y8XU5c7//ObG3Ori5pj63PXa2ercxv356obL/fnE15WGw571z+nc2v7CwcDalPWb/+zP2uSc3sHXwd/o6emdwOjn9+6a4t/I4+WC3MLCzOrBx53llJv8/pv33cv0+feG6+LKmeTE5N3F+fj4nMfv/ubomYLP6NzV49//35iC9+zp6IbHwoLjxNXAmIb7yZjalPifx+KG2+nY6+bhzMbB5tWc/NfE58XZ4f7Enpjjwt74neLc9M71mtfVmfSf3OjCz8nAm8HsxtX95JziwMLo3+DB/oLly5TF2dnPyvTghsXO3OjU25/j95qdxILk7sjm5N/36OTq/ezqx8Kf4t/3zJucw5z+lILMlOjn/fT5zuf8+PyU28mf5df31Z6G2er1z+PcnPj35uCZwsr33sn04OvE/vfi9N3H7OWZ/Ibo6/Thwcjh1fvm2fvC2Zz17t31ytTCw8Lb/OjPgs/glOfVyuLj3J+UzOCc5ZucmciVy+GeyPrJ4PTJ/ufs+MH1yPvrlc7K+/ecnpTZ1YKG9Ib6z/X32Z+a6N3D9cydx+zB3p/Chvj/x8T4/+Cb1cuV1OPL+5vh/+bIxsfnhsrH29v15OPL2OrJ38TU4M/Pwcac3/3Y+Zqa1OX/1/ffn8fZ3svb6ObA/emU9cKZ19SZgs7p6tydgpmd2ZrYgvTu7//M+/rp3/jL7+Dl9JSbn8Dk4fnqlNTfwZXc55iVlPfZ9fud2MHP3NWZ/NeYmvT99N3D4e+e65/p74bj6ML7/N3jyM/M9NX76cTP/9zp5v3s+Jibn8be2fSegsb6/PvCn+jKxuH338/l1MHen5/i+tfM45jF4urO+f3UnsX6yPSU9fnZ6unB/M/b+MPpnPqY7Prs586G3cf85Pv62MHj59j53cnCzpTI3OD+wMfo5Nzk+d3FmN3Fx+L7y9Tc5Oz79N/5+uTlyPjc6//j/+Ldw5/mn+j0xd/17NnX7+bu3sDn/8SV1/SV5s7Vw//5z4LL7+OUyN764cuams6bxZ7O+8qY6uCGwe/k4Nne1ebUx+zIgs7V+8OCgt3py8uVmsvJ3++dyOHE9/nHhtT43dj/yvjq+OjY+siU18H3wdzZ/unUwpnC2OGfypT9wcnYgob338GY9cTKxODMn//C/Mub39jgm+Dl98qb64b1w8ibzp7nhvyCmPXV4vjk+eTs4P/Z79zDhpmUgprlgp75/sLG3p/p35v3yfng6pzKwvmGwuj+5sKZxO78lZv6/5rVwfrCnt3D+dXm+8uClPfrmubAz9r9y5qUhsvkmpXD6Z7qx8vF6cHMm+Cc/vWUx+T79ffr7vvI48Tb+sLZ/+ud+caZydme/cPq75nLyMnuwcefz9z46fXAne73/cOd25SV1OSV65roguuVydvV5+fg+Ofvw8zfgsPl+eHXyvzl6tv8ncDu9Ojb6s7Y6eX4+vnhy8D75sjGmNWd64LLlJvkxsWf6vf6/seb1MPGgsvDy8/A3Ovc2dXm4uXc4IbAyOf0m9TH+vvGydX75pn75p6b68fMxdfAwobJydvm/sD82+T7m4bZyNvD/deCmtzf1IKGy9uehsmC3eaezOji7/nB6Mbe9+jn9+/+yMHd9c+aw5jLmpTX2pycgtjq/fmZ4MTawNT/39r7z+X/xcjfnvTYwOXr4uf+m/va5uybnMf7/NXl68H8y5/0n8z92+vqlMj1mZvn6cf/4ffE5Z314czZ5Z7G2Mz77+DJnNz14eie6f7l4Ibex5zO/pzvyufU4e/+4tve6uPX+sLB3sPH6dmVntnu4N3GnOSYhvj/6ers+ODEwODJ/5Tc/t/0mvSUwprA19zq4+jCw8jKz5jIntnU78X+5MLcwMKY3ubr3df42tTu5vmcgujp9Z/15ZqUwJ33mu+U3sb/nd/Jx53j6Obv7Ofi7NqC6cPEm8SayPf56fTKmvj+ndfbxsD47OjnwuXox9jlnu/a9OXn3PXA1dXq+Nf33ez/+/vF5J3O5cTp+/35lZWC4uHn3dfolOf+5PfJ4Or71efZ6trb9cjh9O6V4PSb/efMwt3p9fyf3JjM7Mz/hv7Mz+udlcvf1PfZ1/+aycLe95SU2s/pnIKewtTY29jI2JWGnJqalPSY6era++fm+dXv6cLo3uPg4Nrh5+jEzt/82J6C6vualJib1PiUhoKU+snKhvr++OHn9Or0w+7k7vXc7oKbyOScwvrHxczpntzqhuLu4cHjmZX45trb/veU+PvA2JiVmsnd1Ovlwp3h3uvjysPu9NmZ18rpw+me/tvlx+Lcy8LayJ7+1f71mdfH1cPh3uDD7uTs7Mz+neeZz5udm/uCnJz19OLGwvvE1cyCmeLc7sr73Nn73J7rxvTF3s/onPXHnfrFgpmG1J/vy97imsH41OH375Wd9dX13efV3un5nsfe1Z7r/tz1wu+f+oKY3eSe4snD1ILh9IL32Oafyc/Z9ZTn/Jr9yeXk6Ozm5+7u+uv/7uLL2+efy+/P/OyU+uH5z+GbyMDO6NjC5MTOnJ70lOPZ+vfllf2Z4sDu2erF5Pnl/s73m8Tv6+nI/c6Ux57BlPTvw8D8+MbK4+PD9d/VmJiUmcrp7+yby8b69dTd9cWVwezOzp3LxJXnw9idyJjazNvbwM/I2/Xf+4bVm93B2/2ez8nZ1ZqU1+7924Lb9eyd7pjv+N7A6OTgydT36cfAx9fB3fTE9+z6/NnH/pqGmJWcyfXX/deG39ebnMf03cTAx+Ka+NvP3/nm2fnG6pTY2J7IxPr578zV48yGx5vp+Mjiy9rbxuHD6erOyPvL6vmc+8v6yeLv/8qV4Nnr9cXDlcqenpjVhsjD19z72uX73c+c1Nfp6u73ysqV7pTV4Zj1+Mbs3f3FmZn8/OfI4Znd25rPnN7M+OP32v7Hnu7pzMXC4u/C79zYnsub6uWc/tn3/5zP/5vA2Yae9+DdyeL15fX7+M/k3f7n7Nrn+8vM5eqbzuSflNn42crI+cPkmJTOyM/F1ZSb15XZzNTq9f/rgsL62cva4crOwZ/s+PzO3eWUndfVzPjVzteC+vfJ6ML+9fXV3Mbb3dSC293F55yZ+5vo78Hp1fz6yeCc3uLi4Jje2ZvUmeDjzODAwM/MztjB79THnubqxfzDyfXc++P+2tzvwN/on5nc9Puc59ef1JT5wfT6y+zf/sLF58D6w/ngytnP6JWdy8nElIL3zoaC6dX/nurJz+yf4cb77vXm59Tg5/TclMDi6Mz07srq++Pn4OjGxezkmcGdms7O3uL94Nj4+d+Cgp/lmd3E95zszv3g1c/O6N/f2frY5YKawcSV4c6e+cvZyeTZ9f7M+fTY/vfV3svlmNuZ5MHgn+fF1ODby97Y6caf1Nz6lfzE3en4n4Li9dv3mMnJwMrl5Mec+P/hz/nF2p791drI1dXK/uTq59Xk75nB6Mrn7sbp7Pzv6e/P/8/Bnticmvfgz9fv6t2f+t2Yys73mJzq6d78mvqYmYKClcrbxf/+1/vE+cfJnM/Y2NvPxOKU99n1yZ719Zz++Mbf4sPX59z0+sf5zt2Y493jnerd2cPV1MLh4cDhm9mCwPvpnPrJ+pXf2JTd75jG6Nn4/MLKn+v8+vjEnpSf4vn/3/jn4J7knfnE7vfF28TelYbGnpr94NXf5O/Kmd7lzOzs9ef7+53b3/+Ym5rYn9jdnvTgy/rp7p7k9cffwdWGm+Gayd38lcHn9Mf0zsPHzJTl4sPj75qUmuaZw+mV3tv94c/dlOr19+CY2+PY5J/lnsOa2sKYhoLLyOn3nfrs7Mbk5Mbk5vr87OTo48qCw8eczuHg3uDU+vT5nNze4e/u4urvxeL33/7b5fme197/lOHXmdfK2Znmmv7YzJT3ntXcxJiC1NrIwdXXlZ6GzoLlmNyV5vnO6t3E+P2Un5yVlIbgye7c+cqCzoLdy5SU2szq1P3k+czvmP3nldf71Zua4uX1+P+c/5ne29eG3cPElMnly8vj4v3fgs/em/jA1ZTE7MHa+4L9ntjDxJ7/+tqZ3ura3tXVzIb/zsrO+4bj/vn0gt7l48L8wZz6nOvf9JjFn53L+uj9zMCUzNre7/74/c6b+tTX+sPjw5r32Mni+tuCn9TnmN/CwZyUleTr3dedwOn45/vanffD5Mea2Nj934LZ6fue64L8nt3++sD4/evPy/id/tTlldX13O7H6vyY/MPDne7gz5X87NXdm8r/wuzMyP37muDYnOHiguf1lNrF28DA9Pnk4N/o1d3p6p+Z1evswufp/p3j4NfOncjE19nrwujg/v7C6p7dzILjgtjM18Hc3pv/gvyf3YLkz+6bn5XOyMDdz/T+ncfsxO/rm9jjwZ3/lYLX/sjE3M/q+fXKxZ/96t3mwpvg58adzNr01enP4ejY5cbD9eKC5+Xk2enOn/We35X69cP5y+XK2prYmZz9nNXP9crB6OOZmJrI6pjA1PSazMDdnvvjlJXf/cX32uvJ7tfOndufwfXJ6OXs28T/xdrVxMyU5PSfwvvC1OLC4OLk5uLKy9Wd2drd18+C4tvh98fe2sLr6c/szMOG3Zr0ydqczv+e+9iG/czgxp7Z3d+c38+a6+bd+df11Zr12p7Ows+fgpzj5+v86fn/zNjanMyb+eOe//+YhsyUy+PO29+czunY386Yw8qZzpTq486ClNua/8nIyNjG48jY1JuC3/Xbx+fHxv7ix9/Cm8/7gobX6dyCyOKa75vH4pjA48rd2MP6/8/u1Zvp/fXIy+bDnZrp6/qG9NvV6cTp5J/P/MTJwf/P9M/m18jPgtrX/s/A9MP34ODC7JvAn8vlmObOlcv+wcT948r9y8PLy4bswfno9e/3yuTrx+Xv+sqbwN3iycnjyOrAlJnPy8jDgp3JyYbg7OSZys+f2uzMyNfs9ezd3d/v6sbq7/Ta9J3c/N75xuHrnvjI45/7wsvsm/f19cfrztnu9M/X15rU4JWVlNjM7/6VlZWGyfTr+4L6gpye79rJlcfp1P/mlJXM25mbyuyd1PfDz92eyfr57Oz47PjL7+f35NXU3eT+xsHa7OrJ28X4x8L+3fj8wMaVm8rf2ZvJ4OGbx9/+wZrKw8vIhujL/eH9xO/p1dzUwe/Uw+raldfA3+HB7MP+6MzK6tTE5N3M2NeYm/TBgp3a+5vX3/ra3Mrq3pnvyuTsxN3k6vz7zJ+e4eWd9ZnihsfA3drF5/37x/zY29yUnpnYnv3C/4bg5crB/9Xj78XJ4Orl7vzLnvTDyNiGm8LF4M/k4tXByM7n4+7Mme/47OvD/uma25/h4/+e9/3K9MvD1Obg3/3h5v/lhtzE45vd+Oj+99vo/P3ix+Sa1dTUz/391Oea9NznndjmnOOU3enahsTf2+v/mpnAgpXX2vjh7uv+1ZXqxObg68nrn8/mzv7kzOLo95/o2cXa/8Dq6OzkycqfmebJxpmY/c7u+MLs9Ove/v7r6On66sre4+Dk/v7D6tXd/smY19f3goaCydSG9f796fmC15X6mNnY+dXazJT62ML79+vixJj6gtrZ+NXImc/hyuzrxNrn4+TqwMXs7NTqyuz8y+Ts9ffi99v02cSamdr9w8n0+d/4nZvH9+XYm+bqncSZ+MjUneHMmMHlxP3C3tzH7/uf7+zAxPj86uScnJmU+J6V9//Z+uzawtrs5OP4+8T13+ibwdSa5JXq5/7r/pzG9+WYxIaGy8vl257Y386Y7MX96+vgw+HHmMSamf7l++vp+8bP+Jjh15SC3dvf3caClcrOypzf2uSY3eLK5Pjj5er6n9f73MWG4JX399jD6Ob73ZX895uZx56GztTv6t3qxuif2N7X4czIyNjix+Dq/svD5trY6uPf+Mme6PTlxZ7ay8b09/3G7s7Gz9+c7uXDwp2C3Z/E7vzk5+z85MbsmOSV/vnGxODZz+r7yuLG1OHg2srn79rj5N/1+YKCm+PIwNueyZ6Ymsn1+8GZwp/B6NTq9JWcwcru6MLmz/36xNnp6O/Z6vf4n5v32dj6ldrJnP3119eC3OOYgvTA7p3GwfTc9NXCw9TO3/2a6JXu6trn+tj1+uHn1ZyGyNvg98+GnJSU95/F2YLnyNSV15vEyP3c1cTJ4+/d/p3H2cf+2Z+Cz5nhzMvb24b5n5T8lOjU2eXBxezD6Pzj+srK/Of3wu7o7pjgw+/f6+nmwOHi3Pvr49ydy+DIm+DA7O7IxtXj1Oedm8zdwp/3+vmf2+Xp4JTd6YL12u7U457h2obIyfj/hvyG6t33nsn92PWa+oKbms7b14b/zIaeyOj32tSbnN/B7szc4Njrztmbgsf9mN2UnPv19N3GyezOyuzu+uno3uD+mvjMx/zp4ujf3dXEwMrL2une/cD/gpyf2Z3nw97En8Kb69ja3fr1w/XP3Znb/e7Hm8zYy5jh+uWb3Pv47+fK7/fe+vfs6vWc5unJ25Tb3uf57tfoy+zO38KV2ubexPn83vfq4J/c7J6G5p377Jz1z/if5O/o6/TAmtyfmtj3x8KU3sie596C4Nvl4cCY3YKC3MeGm//j6cuVxJmGyOPM18Hc9OLMz8jX6N/qxpj8+duc55uZ4J7F6dWUzJXax8P3lPn4gsP4mp6cyv7l2ePq+O/049TMm4LAydvL44be5NfB5fmYnpzX1MKGw+vdyZvI1eD195+Y9/2G6pzI3dz6x+7OwtfK9Pvv4Nfn6+XB2dX0nsfD28OGx9yGlOqalIbBw8jGyoLC6t/02sHn9P7V+e7/xN3Cw8bvyuTBmPyCz57M29ncgtndnZzbxcTF78na3Niagv3K4eGYwdTDyeKY9+PZ5cDLmMSe5uPf5Mjb1dnix/jV6J/bncHi6tn+4tTH1deZ18zXlej3lYKYwt3D/djF18XZ45r1wsH79dnunffY5c/Xy4aehsyG5v3q9OnZyv712uD82ufs/t/o657HzOLozveGwOmY2NnbwM+GmOTGycDd2Nv7nvXp++/JzsnIn/Xc2tTBz9vehprv3N7F3Ojqwu/q1Pfoz+rg3+XMyt3CxZ3/yJXM3vid7ujU15jFxODh697k69yVxfjenJrcxeXqw+XY6sjgwNvGguWaw8qdyOHblJrFlNXE2uffztn9wOf1+5/b4MKe2ZT4mdzM95v7/djE7JrJ6prX45/q4urinPXL+frgxdzr2pvg+fjexf3+4ZSc/9jb5e/awpXr9MaU5frJ+JX5+IL31eaUlevl2pnM6M7BmPTDxOXX9ZXc9Z7Z6M+e6+zsxfvbmNzM4uaVzM7sndXaz87s/JjIyu7gxtfVnIL14uH9mJWc24aYgvno95/++MecnYLEzPzj+v/s7Mb4nvrlwsPYnsD8n8ni2Mj89fn15v336ef3+pmG39Xf/cf1mt3b/p/01/SGwp704vvK4ODH1/vn5Pz4mPvJ1MD12vTfxuHr+uad34bO4uLZ6vjrwd/Gm9n9nd7ix+bI2/nh38PA6sHX5dicm5vYwcnHmt/G1dja1//35tfE3vmYld2b+5TByOnb5vr395jaxs/bxPzB2ILH6ZTjn8vsnufOnZmClcv34d+YhpuZgunJgtf36cqf6ODr/N3P9OSZmeT46NXrzt78+vf748L1ycGC4tWb3+/Z69mdleXh+PTs/uvmxcfM/J2cldSV9NzqlNj7xs6CxurLm8WZ45vd/cTm4cub2ILhw+PZw+OVhsDg6Jjg9Z+G6fTa4PTV6P/uwZzqxMj6xt3/yMXKweuG/+zs6tTK/JTv/sD12Mz9msj+9Z7m/+71xvjq6PXuwP76/Zrmwvr02sLH5cebnpnI5JqVzunC/u78wdrkm+rf+8DJ687Gnfz57uj848H0+cnc7ubdzMzehuXjgtj4/uDH4f/BnZqbncTGz+HVyvTu+8TK+P7+n+fd98v6z8bs7+fs38/g3O7HnJ/UmuHZ9cvA9Z/f2P2egvzImsXEwseZ59zk7J2Z6JXswNTKmObjztudx5jfzt+a5ebExOrl6sHclcP/y+PDn8CVm/7hnsvi/drlm9vA78vVldrEmJrdyMHU/8yd6OjJ3e79+OvV6PWfxJ3d1dfl4fyYncf19NnZnsv13eXl2d3r/p+C3Jma28PF/4bZ5sjYlfX6/czo5czd7+LX+9/9yMqfysDc1d6ZnM7cnOPZ6P+a1d/7m5vV4dqbx8Daxcfr1Z385s7u6NnHzN+Z9MfP956c4endn5TOxpTOmN3d7+H8w/eY/MjIw5/A+PjXnPjHw/39/e7dnobkm8zk3+nh++Tg98T34P+U6P/vmZvansXv5/nhwOT85s7l78Ti6Oac98Xf38Hjnvf92+f+1cL15dz7/cD1y8LA44LryZTa9YKY9crjzNz6x+//wejD5976/MDO3ejuy86e7pSf+/3H/MWa3cjJmNXkxtTu3+7OmevMyMPix+LLlcuC/p/H69f+zv3+1NzFnMHJ4fr82OyGgtTr7ufEnNTjzOPJnILb+t/7hpXey5nhxfmVw5SG1OLh6e//5+/+4drn3f/ez8jJ4OvqwZzZ3ZrL1fmC2ML07vz/5Mbg5vfdwev415XA6fXK1+XP7IKZ78n+6cKf2dicw87u6sf+//3G6uLv793cnOrpyduY2MvcyMnC2s/1huXLn8TBzJ3X4d743vqCy8zhyZT+guLq/emZmpnl/sbd3d/onc/j2uve/86U5pXL7+aVnMXvx96bxP752+Ce+/rg6N3k4ufs4uzGyP/c7tr9mtf+2dvYzMeV2fv635ua9PjUysPEyMLD/OfK/frPyfyb/Pv3yNnB3veCw+nXgtzPxpvPxoabmO7c4MfVxuLGytSU+p/X39XXnZzDmNWC5sjq6dXVnJ39ytXC2vrjzM/r1eHXme7C3N76w57iz5SU2IbD/MeancjY4t/F4t/a+MHqz87c7uPfncjV7O/V/t7K6Zrem8uGz8nZx4L3+ObP55/O4+rE3cvL/uCb+pzv6ur7xvfa95/7z5jE5+mZ1+Hm4eqeyJ/J5eDC5P/fyv3cw8v16pjL/pXdztX7/8DX55qUwZuCycvJx8//hoaU+trZ6OL4+8bD9N/r6OOYhur1lcL4+87l+ZyZ+9/VmsXszu/7we7u5MDo2ez4xuT3xeTn+On5nOjO3tvKxOHmwu7+6t7H/MXKzOTB6NXg+tfV45Tl2Mjv1cv0wJ/b9Pia9ePr3vnin+bunYaahpj/y8n9ndrbz53X1Mbf9eDd4PvHyP/e64Kegpnb28vawOD7mt3++M7AnJ/9z/T/3vTY3sX5z/zv7sHn1fn34sjan4KClObJ/9X02Mj9zOfe6uHplfjm4/rd28TJ5OGbn531zNTvnp6b94Le3sne3vjC2M/nnM+f5+Hh2ujV7JjI7MvG1cTL3vWey/TD2cbJ6IaYzM7AnsTDzvjH58DCwMTHwPvrwuOC2u/J6pr47pTjhs7XmZqYm5vuwcn/3e7F++GC2ZqU/5Tv6pTc1YL+3+fZ2tqG59zr5+qdmZmU5OHI6vzZnsbU58TJz/jrxYaUlOTr14Kc9Zj5/53n5fvZxsH13JXJ2YbY9OvZx5WG+eHp24Kdne/i+u7g3dTGyJ/5gubK+OfH6e/G/NvAgtjYm++Y2oLJhtfO6O7++/7d6d/qz9fn5YKf4cvf2PrDlP38/vfbyMTgnej51OHn6+vGwtSG4eCa6vXfzNXe6vnPlOn+9Nj05O/F6sbB6eDgz+DA+N7/7t7v4sXLm+qV3vTlw8/Y+J79ztyV2teU1//rnMaa+s7Y2Mj09cSem56CwN7V+efF+v7F2Z/69//8hsr9gpr15ZXv+crs9+zvwfj94//s1P7X9Nzo5OjH7u7B4eifwZ/blZja9Z75wYaClOefntrD6ujozubC+fX8/JTY5tXZguXsyeeanvfb1OjHnMrF/c+c2Z/e4Z3cz9vm4sbB5uDEzt2G356YgvWaw9rqnOX1y/XBlMDe/dvY3smb2eDu3cWf58Xux5Xu6c7O2uqb7vr53Yb8ztiG/vma7tnv/sj3+PjVxs7ewsuG38bUlJ7ZlPv62Mj37+fY/dv/lZ352vvs4cfM3PeZhsbD4cvfy975hvuan97jxPfgyp3UyPzimpqdgu/fleuU78bD4Zjb+OL148Pl5cbm3vvr2/SC2eLeyff0w9+c2pnA4/WCztuC/MvZ5ObL/87m+uTMmduay5nvztuZyobs7PvV7IbB2uzE7+ru5+ju7tX4gtzLnuvhgtz35cicyYLDmoLO1ZTb7OT87ufl4ODc/93/6siVysXGmcbV4ufA4v2Ym4LZycCGxuDlmeycyv/0we/az8HV4Z2bn+OegprC/4b8z5nawMPdwJ/mnObKzIboy8CGmcvUwJWC5uXn+tfdm/WVx+vj5ubEnd/178DkyJ7LzOHL2+n5xOnBxPTUn8r3y9Tl357Z29j39cfDmIL1/p/b9erj3sXB1MDK98uYm5+Cx/7O9ZjLy9Tv78TJ68POgvvOn8zO5eyUweP85OOc6+vE6JiY2cOU/YKf2vWeye/UztiGmufm4ubc5PX7xv3F9czX2djmw5Sc4pvXnZ3/4Pn1w8OY65Xv2uHO4+Hm78bLhtr51fvgxuOcwMj018CVlc7I5//Jxt731PrZ5tfI5sHK4pXD1dvD4er5+5Tdhpzl9d+c2vnVytXY6+DG7/eVzp7KlYb14fT/neGYmJjL25WC/Ojp48LK4dXl257lmJSd+ZXH/djbyNXbgt2Cz/+d3MX45uT67tTlmdjJ/unO2dTvn57hy/7khsCY6Mrq+8LX3NrC6d6GlcWCzJzIlfjU6eH37MjEnt34lJn6yp2U19viy5ib5MuYyvXP/vjg2971guzu2JzB4Zj4xZT39Yb52+ie3+XEnMr1mYLpz5rswe+c1MjbwPv+7t3i/d/j4PXIwZ7Amdv/5Zj+yOmZ19qC3d7A5+Se3JiVnNidn87/4frowuTC2sXp6uzF/N6Zx8mdz+qYmobMhoLL4pnO5cHn2JmaguSCmN2ZmsjbnurC6JuYxvn0mJv6nsbp9YLA4YL/ysCa4ZzBxOTA5PTl/Ibcmt/l95WVmcnsyJna7Oj/zuTIyMj5nZmU4YKbw9zBy9jJwsDvyM7d4vnu2ePKwfXb2f6b+tuU2eOGwffqxOWYlZj32ePEyJ/jn9/1/uv53+Hcydr79e/cmfnc3sb6w8fJ3obJ+4bC9czD9M7G+f/alevL58aU3oKGw//b18efneD7mvWa/uDA5O7n/vqG5frbhpjUx/WUm+fl3tf3wZ/V4ujlx5Tbz+v13O7M2NeZ4+HE6sPU9+rG3eHV2prAyMqc6+DP7J6Yx+TH2ZXIz9+YmMzrlfvowsL77Ons1Z/oweD749TLmsHc+YLI9c+a4fzL/dvc2Yb91eX85f+GhuHZ3ZnG29nI5pzD3P/+59udyd/B+uHM5Nvp4+HY78vMm/r5yp7VlOCGmeDOyeDEmcPayPj42P7g3sHgx4bL/cPJ2Z/6yZX0wdfYwub+xefn2vTZ4efi68bJ1MqZ48X/z+rs7+XK7NTo4Mra7N3IwcLA/+uChs6UnvfD1ZmUmtj01/3Hyd+b18Df45TP3N37/f7ZwcGZzILH48iCysDlm+Di4MLP7t7LwZnkwOqZztv5mcjPw+/agsvqzs+f/N7r/uzHz/TJ/cHX+cXq3MzowJ/8zMjL7M+Z4IKewYKG59Xs3efnxuTc552alJ3/hv2fnf/g9+/42ev42OWa+ZrKzvzrxZiUz8j49NWC58XBw/XuntTjy8D53ZyYzpXe25XAlJzP75nixeH/9/7GmJ+b6fWcn+nI3PXUwNTDmOn32v3/yeDb+uCV2N/g7OP47Mb+9dXg3ZrcmdrgyJzIlciCyOnbnPuUhsaCm5XDnsbo2crEy+HL3d/V2fTg7Pnrxu/rzNrrxfnp2uiGy/j9yPnC+vmc5ZT1muXm3ZrK9ZSG68uGlMXZ59yGmejK+djf+MbL/pzEnfvi79z8xMHqz8XKx+fq49jp/+bbwvvi9OaZ+87V3uv/4p+Z+PXE2MWblM/6ydmYn/XcndXq1N719ebE7ubg9f7ZxuHsweXu6PriysrJ1Jrgy9/1m/7B2OH9wMCU69WV1Mid5cTP/Z7f5NjA98nincjKn8H5xML725zsy9fd6vr359/o5JXj99ri/Ofun+XjnZuV5/XDyp/q5srr+vzg+J/0+PSGnefn4ur7zvrK44LDzPWGyMyamMP75/jF7NXj6eKV3+Hfx5vp2OX1xZTD+uHg++n6w5vL9dfDy9mdmPSC3536m/eVyILv48eZ/8HBwfXAzsfcnOLhx8ia3NeaneOU/vj9muDJ6t6G+MvE2YLZmp7clJXh9P/4mN70ntebz8Lb2cuY2oL4zuPk++/F9MXo29WYlJve5+DsxuPdxP3E1crO4cz0+PT9x+TnzsHZmcDO+9j6n/7fycniz+r/7Mza4Zn47PzZ75Sa4snIlerXlN3q7PjO7NnX58nlwtvjwMLc1cLK7vfh5vTc4fzZwZvE1Oj0yPTozP3Cwtr51MaYypjV653D1O7enp3L4pqU7Nz1wMPP1N3Z2MTunYb62Yb/6J/V2prhneDd78rm2P7q6+T/7+r1x+jv+++b6cDq5cDpn+ns1NrYnsXqwvTY9cP65PjV+fvh6fv++N7E2f2Zn9ic2srG5ezelNncnOj8xdz01Onn7Ib06JjL+Pja2Oz0z/zvxfTBmf6cz+TKmp3E4ILfgp3E3tnmwcng2v/a6+Tmz87f5eXlwZWb2e6Vyfvqyt3qxsbplMfU28HD/cTgmZSb3/no1d33ws/u7u7m/vfr3cvlz4bk48ma3dzdmNzHx8Pnxs+G98Ga7seCydf33vuY/p3E2unplefPwfna3Z/575ufy+T6w+TA1Oziydjfnuz6+sXuztT4y+T5gobf+ZTVnP6YmeXUm9Xf48TA7Ib7zM/F6N3HgszLhtfomYb3+9ua64LV7sTsxu7E1Muf3JWU792Y1JX9wN/a6uH1y/nqyOfV+9qd7P6b+dqb59ni+PXD2eT7+er4mefaxOebzObX1OLM2t3Ewcec4eTinsjMnPuV/pSCmezn1f+Znejlycjb29jIwZrB3vnC5tWZm8PO/OPO5dz8xcOV3v/Ale7o/IbKmN/6w+fXyJvLyYL0n+jr3uv6+uDP/OPJleDh6urh4ebImILHy8fPldrK5ZnlzPji/+To6vzeyfjq3ff/wvTv+sufntSf+NfZ3OOUzpWZxP7O58fA3Nj1mvjqypXO3v3MxMXPht+GhuL17piGnMPm4/3h3M7o1f7L+/XPxcXBydjlxt/6xMPYxN2bxOD74pj54pjgmczLhurv3Z+c5PzH687cyczd3ZyG4ILEmcHL1feeyOv5lPXD6d3igtr65Ouf3JyZxPTf/vvvmOn06PjamPrkyOjgzp7u9PnvgsT7zuOV/u7rx9Tr3NjK+9Tn++jp7+Pb/cjj3Nro6P7E75/sy8Wf2MP15d3imsvolYLmmO79zuzpxZj4mob5guqe9d//3+CYx8LCnPfr3PfggtzA5trVxuPrlObIxf/cwfWc+sTs4urMxuP8ycf72snc/+mZ3Mj43dmYmPv3xpqf+fvb1ODh2JrAnvTf+dfuzOjI/8jbx/ro6tTs+P7g6ZnG29/HytXG25zp1/fZ19XC4uXl5+ad6Pifyt3H5Ojcx+6V+eaemfz7lc6b48mbnOrh6/vc1OqU3vzc6fnDn5WU2dvAzNTIm/7c597PmvealMvExfj3w4b7ncHJmcCC3/ya38HV6tvX3+zLyvfcyYb5/ev3gpvIwJrf4ZnZnub5/Nr/ydzMht/fwPr8yeL1197+/sLh6cPElOr13vrf/OXplcLF49TY2oLL6v3F5v7A5cbv4cufxt+d38WZmPmbz+bDlP2G2d7gle7fxt6Y78HZwvTe6tr06ubm54Lumdrq95TB58fOzvTD/svLm8fK7ufE/9/H7P3Pz/2U/fnP/NXk2NTn4sKdm9rZwdqb38OC4uPm+ZTC5d+a1MPL+8HC4Pz89/fK4dvL/uGC45/lmvTg98nrxcbK+uzOw5zv5eXJ29Xc4urm/ODcxPvi+8X3/+jr++7swMeY5IbF6Ove5uPszu/r+eHk38vv29jD/Jj7hvmCgsCehsn0+svHncDmmMrk+vTm/pjk/J/v6N3l+fuc2oaZ5MvZyNqb95T6+uTk5tvU5sDU4P751ObFx/jG7vzZz+Sb1Pf7mp7hgp/K55zCxOrX/fXk4NednNjA9eOcnIbM2Nzc+envxdfX7OrF2df79P6C75307u/56+XF68v9xOPBm/XBy/zdgtj76uqb9efPytXc/pSfy/Xd+c+CxtfdzPyC4+/E4+HO+92bgpna5szFwerB3+/j38jc5/+dxML0mePXlJqb/+br6OfVysXm7tnd/Mfewf6Uy9ublZ3pxsLD697I2cTr69Tl/ubowdTAzJ3DyOfVycjoyuX929qfnc/c68PBmN+c1MXG6ejO5snv3NjL3ZWGm+Dj6eTvx+Hvwv3jm8vf/cfbgtzuyN/6+fXb15rVz573+MDgzufuwJTm9efV3Mvj5fWG5oLY3f/0mdXUxe/m1cDo+/Wa2M79/f78+5vY3MLkncyY/tmc5sKVzOTg1cflxufnzsXb6vzryPnr5evJ/9ze4ujG/dTnyNiY+8n92cnZ5cD4yN3F5/7Fxs/f9cHG9NuemeGVmpSU3+rn19WczsH7gv/1nv/k+uf36eXh9/n8mv3M3tXMz+/nnMH4yeDG4tnFlOLPm8PFw5ja9f7P2eHn2ZuZxcGc+9Ta3MPHns6cz/7V++rV5MXd+9qU6Z+by5/D3N3ZnIbXw+ac7MzG2IaC3eLelerFnMLLmJyV1+mcmcaCz5/kw/zf7tj74dyGmtvJmsbdnM+C4Z/u++rj2Z/B98nJ3sDj+uHO5uHc6NfZ3uCYnPn3hp+Vw8nB+crK49/p+cXjyvjbmtfP28qG3PuY/P7U7OHe5N7r/Pv7/8zgy+vEmJXkw9f+4unb6uL6w+KU68WY+/zp5ujD+t/Y3djC6Pz+muT6+OP52vT9/+ju5/3qhuTv39j0/4LVzPzP+cbBgsLJ7Neb15SUytXfmvjU+Zvi58rB1cSc+5X+gun5mpzA9dvl/Mzm6Ofg2OGGxfX819rV2+zvxcnd65/BwPqd7vXFm9XU4u/j+dn4zOniz/6Yw+vn2tXZ6+7BlOLHm+qbwcKVy/nKwsHihvmYlJuc25+G98rfwcDg9Z/OxOD3xeHdm9T3gobJ1OqfnfSa3ZqU1NzuytWa5+v59JT57P7V4OPh3/eU/5yU18XLx/fk4dr8+/zlxeSe7JXIn9+b1ej1x/nBndSb+Nf72JvH3+yaxpXc/fvFzOfMx5XF1YLX99Wc+sjPmc76z8TrxZv4+OXi6JTUm5TP3srkzOr13+Xe5ZTv/NfOmf3U1dXnwcTP4cj7lcGC5IKC3c+Vyfv7wp7e2uPk6uj35uPn1+/11MnL4MX455juxNfdmdTA9/jox+zFw+nM3J7An8jsn/vO4uXP3uPByMLuw/yUnPeU48Gcn/3A2t70gunbgunO+eGe4eLfy8T37sOZ253v6cPUzILewM6f3d7U+OXsw8bbht393/rc+f+c9MOe4fjL+8P7/d/D29/3393g95rOleTn4vz3w9fB5Mn7z9XX/p7X5fXZm/X85+Lv+PfX1M767Pr1+fz145ue6OGcn5ng+sL+38L++fz+2+nc79Tj4Zvrz/zC7uDUhsb4m9vkleL025/knunV7uqchsXPgv/lhp75mu/B/Pzc/sCYm8nD5vmcmoLj+fnqn5nOnvXbme7X2ZXF95md1PzFxMX9nOr+3Yb61OKa6dqUleOC38jqxvjMncn+4P7G6unP14KZ1JXLzvrKz+zD2fXG9dTf69vo6cPGw+7UzOrDx8vDleHbwd772p/dwJzbydT56/jB2cP8wdT35PuU6Jja1evp4uDd/dz1lcjhyNjqyP/i2OPalMjGxf3+ncj9+tT/9f30+v3X9efhwNfK2Mbg9M/i987/5dnI4M7e7+LenZTJx+/+5/j8/5/U9+bb3veCnpXdmuv55Prh68rn3e7I59z6y+b4nYaf65j/3vra5cju2+LCmMfkwprJypvand3s+dz7zsee1ZjYlJrF5P+e1Ozv18PawMPl9cndm9nM49f8zuj35t/M2Z/r6ZyU9Ojg/uju9d/rm+THx/Tc2975y8vO14bs1Nr+++DJ3uXM/9yb553b/cPencue4On9mJjqyp34653vm9Tv4vjF79ThwfjH4eWa/pn+5cDO+8jaw+aY+erYxPrMldT5gs7X3JXc+cbL4P7Z6+ea+NjizN2Yz8OfmMLf/trkxJzj+s/ulPqZlZnOyPzc5+T5zO7V7+Sc292am4LF18iGwueUxufu/+Do+tfbmOr95e7ry/zGxNTvnpzXneTL7MTs5JjawMHu5MKC3M/DmpvfntXD5Z7Ow+bpwfSa7579+f77+NeezNT6hsf/y/XMy8rAzpnl497+3dnu2sSazsvEyobe6MKUyfnPlNfOy5j3mdmYhuD5+cj3793K9Jj34evnm5/pmPnZ+Ovf+OWV/cPL1fz77OmG7tWdmsP8hvTImMr8/+Cf/u7Aw5nGmtfB4OHC3eDP3OD3nvTO6d2U7sbbz9rv3uz/z+7+7OTelJ7g9eKehvn5leDE3cfJxpXMyYLi9ZjZmvTjw5zh9935mvjFnvT9wZnbn8Lk59Xm78PvwMz0zMfY+pucy8/F9YLklNqbz/X8y570ysfe7svvwob/w9XV4dmG2srYhuLgydzo7v/AzP3C4e/73cKd9OXe+cHolcrcnOHk4p3F5+Lg19rm5/vqnvX8nIL/gp+GxJqG6OHP69Tg1ffg1c/J4tj96v/d39fJ2IbF1Nmbm8me3Onkz9jX6MnA3s7u4M+cn+nA+ODe1OeCxsjl38aUgtvoyuWc/vj3mu7vydSUhs7p++PJ6eyemeHk4dzOyubE7PnD6sLA4uf6yIKVlM/blPqVhuDm3u/A+P6Uz5rb+d3j5/yd2srq6p6Z+Z6dweTg+sHs7OPh1J/kn8rc9Ong/Miamv3Mm4b6y5ibw9vDzpXLxOPhlPfg45/myMaehunl29SUgsX95OKc1+D9/8f3z9v81eLs5Z7k4Z3VzOTOztTK58z8lYLlxv7L9MaUgvmY952V+O/g69fU99fh3cmd7/j0/9rdxp33/Obg2cv+n4b94+GYyp/nx+be/oKY/YLs+p/0lJWChsv6+PTk6u/o+ePfx8/p3sPOhpva5prLhuPl3crZ+53nmO/nwt7q7+/fxs/j/Muc55Tn4Ofi/eTjgsPG58jU9fju6/vP4O7L5eX/6t/v5eTYncbB2PjO/Mji6vf87t/G6ODH49Wa7Mubxv6blZqf5c6Z3Mzrnpzf2tf8m5qU4/uexZrO6u+dy5TU5uya6ff4wfrI69TP4eDZwemfyZ/G3J2awpqZwZvZmOf37/yc6sqZ7MTs3cn07p/fhubLy8XI/ZrV4+PnyfTindfF/PnpnenZ4sbbyP2b687lwOfU1ZvB6eH/6unm/uX39eji1M6en8qbhvSC15/k9crO2MTs1fXHm/jf15vO38uVycua+Mjbyu78xsv4/oLglJWZx++Y9/TbgsPp/d3+x5zHnMP9w8P+nsT7+uTvnP/c+p7A/p3u3Zz82sPuyJzjyd3Gn/zK1OzF5uDolfXdwpX0wt7En+jLwezJ9/vd6+fClZvk4ezO2/r8y4LCxpmU/prXnZTL2t7k+tT158fA4cTXneObnc6e/+LnwMD56JnszNj9mdSUyumazP7e2Z7A9JSf/8/e3vTClMzh79j89Mr87+ma+f6V+Mv/45nJmJ/X/Z/nysnmysf+3NrVytyV4sXGw+Pu6vr++OD3w8eV+s//+OjP3tjd/OzA+8adlc/39/TewueC4dfK48z+lNjb7tSayZTo2+LDyfv4/fns5cLawN/D7vSZ4/zenPf0+cX03cnJzJT3hvTVlOvZ7Mjj/8HC2p337Mf8n5jYlNfU4d+C18ya34br5erV2oadlNnb4MmC2OyU3++ayuTO2IbFn/7uncr0/8raxu7F5NzZ296Y/f3qmILZmIKf2JXK98zgxu7O4eCV3vjM9P/G3uqG7sbv1f7s9cPK+p+f2fqa3uHf98Hc2NyU6sWV4ZzoyN7swebBnZ3B/5jg5uDs95/k2eHf+Pz84NrO/OSfhvngwob198ri1MrY3Nrd+fXr18z19/7AwdTP7+rn7Ofv/8joy5SZ4MvU+f6e9ej09MjOler929eC3uHlzJ+V45nY58rqxOzPhvrq64adgvuG6pTa69zs5eHK5tfZx/zP3unp4vfdm8DfxeXk39jvgpuC6NjU/N3EnOns9/vH6frE5O7M5Nz04MDmw/Xiyt7h+uiYw/TEy+/7/MbK7u7iwsLbm9796+eCxZnX+fiU49jEmNWcmJjE38D36f/c1cXk1/fd5+bMx/XCwNjo2JzOx9X134b9n8zh+NjG5/T8xebU6uf39Pzc7uTc+crc/uj7neDkxsWZw/yY/O/5xOnH2srq3sr69/Tum+Pk4PfjwMOVyvvD7MXrn/T7ysfk6P3a7v6Z2fT0xODs1fjK/8Xo/OzVxuvP3urkzODU/JWa25jZm+zL9ObaxOLI3Nj/y8TCz5zV/vjqyN/n19ufz+KbmubKxt7H7Ped9cLow/fPxIbEwPT9lMDI6/zo4uL/wfrPgurLw974yejfwPj+6PTawN/67Jz618yY4cr6z93b5t2c2t7Xw/nF25Xj29/I+vXjhuzH1/7V/+Ob9+Dn//fg4tjM/v/lwtWCzoLFyeKchsvAlZrlyt2Y4+jkwf/C+uzv4vjByNflne/nwoLr1cjJxMzj3+Hr3/jK/9uc78zcyPrCwt7A5NTl2e7r29jLn+n/yMTsz8XMnsSG5+f7y/3vn+zpnsjp/53459yZztSehobp5IL6muyc78rexvXi/ODMztve5MDo//+c/9nCxMPDncif+pTpgpzJnNf+4sz87+zexp3Z1+7e6vvg1MrV/Pjo+O/62sDi4O7JlePE65/PlOvo6f3Z9MDuy+b+3tnhwtTC+eaYnP/p49zf4dXY487AnNnd9dzZ///45u+bw8zPz/Tsx/7syuTsgoKC3IbCmsLU1JTfxN+e29vO4Zqe2MX12frf5eHc38aa3c/fydT+98/I3sHA/M/U1+T09NXY+uz04NXM/Nrh7Ibj9/TnxcXsxNXKwOD67uT+1cr06dXA7urM2sf85cXp6PTi4Mb33N37z8LBx9zc9Ib63Puc+NvL2MPIyIbP5ZSb3cHM2fr9+t/73Pv19cvO4JuYhobU15SGntzc6snc5f7ayJjimZzI+t3vnMf/5sX77/3XmszL1ebI6t7ogsXU6PWGnPzozuqY6pjUmsSV1cz+4J7P6t7JnNX+6eGc9Jjq/5if/p3Z1JTB+cj959WUmujinMP9ncr35+qc/Mjr6dzm6OPYyMDHhuqahuDox8vlleHmnIb6x5/X4Yb37P+Z7P6Y/8ybxeH55P3LxcHpw8bXzprJgpz/xpqe6PWUy4Ld/cHEz5mexZzew5/63cXf9NiZ5IadhtnE7N7Cgufggu6V5/nHn8TL3/TA/tn5nPv3mpX/gtvd54Ll4+Pf2Pzc3sv+/P3u9enr7PrAxcfZ4tv0ldzjm4LvmZTe2IaY6YbD9dfI2+fHmsHInt7IzOHvn8LF/u/1/OeY/tfUwsbllf+f/NrF7u//x/XB2NiV5ZT758HdwcLL6d7bnMLl5deV4urnxsmewcvj1d+cnZ+eyt/EzM/k++/lwdfK+5ia6ub03sHu2tjv3Zvd+vjKyN+Z7OrUnJqUx+aG3sLY69v7leLLzvva35SU6OeU1O7g6fvowv7P4uHu6eSZ3Mjqnd6azsvjnZjVmOzLhsqd/PfX15vG3NWUguLHmtTk15raxvWC7Nrh4PzA2cLD7P+cwZ/348TjlOTqmcXiw8+G5uXpyOiC5pTGw56dyNvU3ezLweDX6cLumNX+wu/g5eLl6uj7gsfKndzf9+jLnPX0mJWGyYabwfmC1/Timteem8zi9Z392s+VmsbY+9Xe1P3U4OXf2O7P4PjYy9nllc7czsDm2e/3mIb31M76z8/1/ObZ9Omf+eid+OzOwcyU6+qZwcfZxNvOlJnHlYaCy8r8mun/457p7tWC3N+aw+DZ38LU3Z/3/t3H1en64JvkydTG/Nn/5p/c5pjg+cfOw//Gz+rq/Zvmx5/6797h78fi+sDA+Onn9fn/xMrH49zexsvL+c/E4IbHnpX7zMfFyunL2Mfhgv3Vx4Li+/j7xJ2f/Pz9mcbgxeXk5Oz/6IbAwuTP3vXn4cP3wJjX+cCdlMbnme/szOTf787C5fv42/jV4vScmt2G/8rV3J/Mx/3595+Y/pycguKU3sndwtTZxviezN/ezNzknsff2eXOz8Pr5/zZ/P7u5+Xs3sPv6+vkzJmGnZ6ZmtnDyMzawdSUhvienMPpxNXfxOTV5JvC/uvk5N3jzuTswuLK5M/D+PXe5N+ax9mC2MfGw9ScgpvbmvXXz5+elcrHgvvBgprF5d7Uxp7M6PTv15r/nPWY9ILH1efP2sz+xZ/a3Mza9cLn3tv09+vM+PTXwMrvzOf87veYmJ2emdvY45nI6+aVmIb43+GG7ufD4cH5zPvIm8TP4uyam+PI/MCfxuPf3Jrg9ZTKy8Ca/YLjxZX39fzE3NnPlN7ZlePX9OHc4ZvmgsrPyuOdmeD0z+nGnfT54uTlyP7n++fv98P72JTAzMLf7vfI9dfLwZz17tjH5cDkwMn75fnfy/n0wpj54pmd2ZT698f+wpqUy4bb4fmbye/4yOP1wJiCmPmUwtjm1cTo9eLshvvu3M/c3t/b7ub+n8Hv4t7iwPvp5d7F98eeyeiZ+P/rwP3s/uvh5vrq1Mbp7vv6w8/e2eHE/sL5xeDez57cmsni2OHY7NTH3cvY/u79397b4erG9Z3g2puf1ejc5Mzc6PvB+MfL5MHL+OXc5tz56//49JmCmoLDyOjpgoLs6PfBmILYz8uCz+vp2ZzXmc/elOX9wsCUwZ7qn9fInPTXwvfUmJ6U+MuCncOVwt71lfrU6vf66fTF1JjF4+jr9cbp3pnmnZ3Kne7V/ZnYmM+V5OD719yax9j4y8nFm4LEysHo1MXgw+T5/9zf5J3ayOrn3ILIy5rKmfmc18ify+X3xNjH2p/P9J6U+ffm2OHfm+6fm9X3muicxP7K1fjs7p7g5Obn+svKndTcyeLZneXGnMqem8z8/sHn+sPo38v9mOHJ/Z/9y8D/3Praz/jHxJ3F9YaU9OSV38b44Mid7p/H18vZyd/YyNWG4ZyC/er1lcXO68v+5sr46+jh3sXH3+vDwc/rxv34zoL+n87O9e/s/Mb848j5+urc9On76N3C7uScysjVz5rp2N2alIbelP3O4JzBm/7c2IbDzNzO3fWY48HDmOSU+s7J3eT/1+Dm6uvF5+n/5O/vzpnK7trZ3fSc7+nihvz4zMr36Ojgw97q5fSU/evhmMfM2IL32/X6z8ie1YKe19T4z5r9gpXHnpXjzobGy4Lf58abn/fu+u/YmOD9x8zpxfyY3Jmb6uKZyszGzOmelP7L2PvBguX44/Sc4pnmnfqexcn45+Xgw//13sz579zA+sXChpvFlczC456fncjY3s/3hoaV9/WansPc5cnd+cfmwIbFyPyagt2Z3ZrjmfzF3Nzk6s/F++fu2d7/3fz03+Dk6cjE4NvqnM7B7+TB/v/66NjH6MjPwOTF+pXK6cTM7JTY69TJ5d/0lero6NT/5sjb9P7b25XK2+rkwdvpmYKGwcfVm9fBnpT9y9jv98jD68/r5JX87P/FwPn96cDvw+rDxOjgzMjK4t/D2drV5cTkwv/fn+nq6tvE6Nv0z+7p1JnO9fTJ2MrpycXB9fXd+9fs+dTF+vfo9fjA2pjVxe/L5JT5+PvH5OH+18rd+MTn5N7g3eflm+vr9d3n/8Sa1P3X/+fq6sfV/MbXy5XA/YbYyJvcyeOf18mCgv3X5dfKlcvb3MPD19vrxOXbgvjlnsDI98jO1erimM/pw8z878LZ4eiU2pventSZ+ero5IL5z8nqyNXI95715tzH6/rpw8GC2MLM292Yx5/awOzEwujghobg5dXam4LP29ec6ZT0yNjunZTa35jY38/D2eH32febhuzum+zEht2Y/uTK4uTC7NXomeTvy/Xanenl3uz93cra/OvlxujrwezA/cTv/JXXhvif69nb3cLJw+r6xNzP+czU2ZnI3MDh4fqY2/Sb4/vPw8z/4+DFx+/5htzL+e6ZgszLgp/bm+jawv/85uv44svGxYL5hsCc55v84//c18X3++vf5sz+4d/c39ScxOiG7MD+/cH3x9ns1dT0+tz878zKm/rg7OHo7t3mmd/C2eHk5/ra/pSdyMD6ysuGlejJwe7i6ez81ef47tnUx+jh+JX92Oju48n6z8/k1Z7DmuXDw5qalZuVmYbIn8ub58zjz8n4msfU1YLH2Nv7lZvhmMvh+ZXfwcmb2Z/3lP+f1+/mnfTlzubJ2ueU3ePL3dmaysjcxsKU4frM28zIz8Ob4+mGhprGmef4xOPE5OGYy5/5ldfIm9WdgtT9/9iez8/KnevX5+HY5MyCnM7s/Oudx/7f1ILgxenG3OTZ/vTZyfvL6sf96e7n+cru792d6Ov9+93g4Nrix+7fm+6U2P3oz87/wNjUn8/qn93F+f/3+s71nv/1wYbUnNfd2N6V49jvhpzG2uOVyMT9lMfk75z379vkxeP5mMnu35r4hvj+xejqncHKmMr9m+eVmN3Zmp/vy8uY5oab++aGm8+bmuaZ1/SY5Nr+/eTa9+fu/O7Ky8LOyOTs3PuV/uvn6uv/7sef3+vGy8/87++b68f1wMrJ6Nri1ZvG4djbwezu3Znv/O/Gwf3jxuDixfnklcXmxtTF39nOlJ/1n8jlx8OclJ7Ly9TllJ/XlcuGyZzL24LM5cmaw+bhgtfq3sfL7obIy/uc1ZT+/dXh9P/F2PXI3+fFxuSUypqcmJiV7+mf5cH76cbi/Oj1w8XO28P07/WU2drrn+eZ9Onf9+rl3caV2dvLyIbslOCU2OXmxc7Mm/j79O7an/jE/urJyZTl95nj95zZnsfj4czX9M/HzMGUnZ7jnubr28DYgt7czJzo//ng48nnwd3Zm/7X1fSe38nA5ff1+9vo1Nzc3uPh/cDYwdn3wYL44p/f75Sd7OTi+NvKyOv64/2Yws/u4NrMwODg3en/zOzKnv7r+teC2cPDlcDL+MTKmP7/286U1OWYytrP6v3d14b77+L14t/KwJvqw5nDw8TmxvjFyvT85+jn7/jdyu7v187sm/fm6Ib84vvF/8jImtTp753jw9Tu6PzBycLe/875++7mxMLo7Nng6OTdnOXB193C5/rXxpjn6cHc+JSG6obp3vT9/9njgp3LguDqgpzH4ZrP/fXf+/XL2NjY+tjDxZzp2Nz124b4gsnO3N7K9MDYxMWax+nnncDXxfnVyfn5ldj1z9v9nOHZ28aemsCVnfvkx5iV/sqC2dvbysibzIKZmZ/ZyJnMn+renNv05uqCy9n6hp39zNvhy97hnIae3OP7wc7J3N7fzOHJycbH6IL635rf9fTIhpWe+prp3pjJwJ+Yy9fj95iG+/6ZzuOcz/rO1fXfn/n1wZrm6+fH3cnMzsv+1PfG4+nkmcr37tz+zMHF7PrI/vzb4cea7MjC79ze/fT9zt/d7urj/OCc9frF3Pyd1PWdnNuC3/+U5Z/Pndzhx4KUw5vM5Jr099Sc5cvvyYLY5sDu/df8y+jD/OPZ1/jU2u/i5MHJ1e/94vvdysn0ysbP2fjk7N3M5v7c5uTg2Pfs9OzCm57h7Mbfmt7I7obV5OPn5J373vzK/OLC5/Xu6fz6+O7O5ezJ+vqYxdjO18zPz9eCx+X/4ZrnguP1np7029jG68iG6/rB45SbyZ3exMjY7tjh3/TC28799NjUzNvGx/fp/Z3Iw8fM+OP1/cachobm9J7r++nczN+U4p/ZnuX/nIL51/vX/pWGnsuaw5zvmMnV99njz/X44tfEzp2dmvzu6+D3meXFxd3vw/rg/cXOydid39v9w/mCnIbIy4bI/PXjw8fk3caV1+v/xdfC/+vk2u+bnOnp4PTB4ujs4eHqyu+Yz+jI3u/Uyv3e9JT8mMrP1cbU6/jan/ff1O/m9/rj+evfz/TgzuaG3+XM//qcyZromYb99IaV+t+cnNX71ILMldWb39j1+cjC/Zrp6PWa28OV3Z7mwPz32JrAxuXoxejKm+/l15zihuv+6vSf75jv3/nV7v3l3e77nsT66M7cmePl/cn829Wc6P346uP3+OTl+Pjh6/zow+vC/MPn9NiV6urV/5zsz+fvxJvgmZmaycjG1cXVytvM/s/UnM/vztv0gujCwoLm2dzJ+ufZn9TJxZ/C+5304s791JTf2PTa49yU6/We58mUxcX7+8/e3/fhz8bUxYLex8fdgtzDy5Tem4Lj9ZjsxuXp+dzK6Z/g7ObZ7sf5gujqw8TXxNrpxPrHzJXBx56d3fnK6urf58n0nZuY6Nzv59zqwPjf3vrkzODm2tXf6OH74OPPw/rim974xMDF4/jd6cPm3drs3Obg5+nBzOr53PWe//3DleD4n5zHz8bD5uLH5OfIn/TB7vrU9f2Zn93kmMn4xIKa99eYwMbo6trGyp775uD9mcTiy86ClcHB+Jzr6sbG7O7v1OvE3t35w8Tcxv/r1dj1/pid28qZ+/7J7NXBmJzv+uTr4fX4gsrs6Pv0/OTB7Ouc397smuji+OTE7sjUmcrB5OHD1e/k5uzC5eGf+prnm8bGmILPnobKmtnl4cnfwcDY3frH+8jd5+HU2Zqe+JTP1Z3b5uPF6N3an9nH2Pvlw9rlyNrHzt6V6vzL4f/o+/T6/OHBm4LFlffP9/uV5ujF9NXa9ZyU+uzoy5na3f7s1Z/c75+eysKG2sqfzvnr5Z6V69z+xcbB7/uc7sj315rVwuLd+vSa4sGG9MOC/ejVweDOmePY2P3nwJ+UnvfO2JuUyM76hvXB7/XAmOHI2Ob55v6aysDIz9vn/+bcmZTA59/l/ebn9+Od7JjV1+Prnff0ntrsmP7n9e/jw5X8gpqV4tvllOSVguf1gt3n74LE1+XbnPXX18P925vmhoLe/Jz42pvl58rA5vic3N34xuTuxYbE9ePo/dv37/zf2sHg+J3HwcPu/sCbn++fxOXbxvzu9+Dp9f6CyZX59MTX2ujEwvjv3OD4w9nk5MD97vuG7smY4Zjb18+e5OrlmuLXxdTYn9nH9NvblZ70yeXPw86CwOHanPT6m5TXntzKnpTenoKGwoLI3v3U3ILYxsfv/smY/sGVwc+c2vWU2tvVncrr6sDg4N7X/M+VwN/Gn9+e6M+b7/zm7ODd/vef2tnryfuVhsPhwMPnwf6Y+v/v1OTvwILc1Mzd6uLu5uWU2OrF2/nVleqC9MuUxvfDwpXdnf3J/O/P7Jn9m+rOmZz6mJThw5nAydzM6P7C79r/zJic3uzAm+P719303J3Dm9rPlP3ZzN7A6ObF1Ojj5+z1nZ3IlObo/Onj2tTl58HE4eTDlcH118CUhsCC2djAm8f52djI/ZXFyf3A4NTLxtfa4/rfzvyG/cns7+vpx+va3+bF3OPayf7olJjEwN/l1OjJn8/s+97039nqzsLk6Oz6yt2Y2/nJ/OHK9cPF3Ojg2p3/yvf47vzv/OTZ9M/+mcTZmeXCzOTg6OuG18mUyOOV6t2U3cCenprhm5Wc9ZrIm8j9/YL35Zyam/TJ4ZyUm9jr58mC2/We6smC+f2G/sndxZ+c/J7Jn/7Y2/3U/9vYmcWCncv/leb4+9zX7unLxujY25zVlJj+gsD64fTj9eia4MSbzNmZ9cXU+J3U7t6Y6OTh+u6eyOD9992VztzC7tv9zvvJ2N7JmubCwMvB7uKc/unDm8TAwfiUn/nDmceGn/Th953GzP743MLm+/yU7+/i1Oad/Mbc5dmdxJrmzuCaz+Dr9fzpyNXX2cHB1OfY/vvaxMXC2uTn+Obf7vzMy97PwPeC7tfD28TogtT1nsb8+eHqx/jH/fuG++Pp+8rF/Jj4y+Cf3N3u75/a+8jI7Ojh5cr33s//7vni4sXPmNfA6NvP/d2V6sj/z/jmx8qG1MqY7uj4mOrs+ILBm5jv/MTE5Ov13OyUweX/7u7XmuHPw/6V74KY1Jr75fuC1PXLhsCU2cjX/8bLlfWU193CxP7f3+rYm+Gd6cDbw8PZnpTg4MDlmuvkzNTd3Nz95pXY3J3Ahp6e+MjZ1J3GwcPG4vXf/dTo2+LHyvvAm9zUlN7e9Zzh3cLPzsHA9PrGxsmd2tqU6v/H+MT/7MjL74LF5f3J4vTJzp/YlNvkndT+5IaVw5zZ4cD42fnZmJjV1f3Z4cbm/uze4Z+c197OyeDH4/jj48/JxJze7u/cwOzcwfviyOjF2Yb65/rr2Mb/5drq9crg+/7ryN/G/8Luneqen+qenN7im/Tm+P7u1+rJ58b45/nB4sqenuDg5Ojl/Ov54vTrysDhnP/87+vB98P02O/5/J6f4e/cx/7p6tz01Mns2N/+mZz+6PrOzunmxvjj6Ojd4Mrg+//84tzH5MGYnt2GxMbX74bGnsudxpqc/eXhxIKVhuqeweCZguKC3//Vy/iG2J3CxN/Un9no4OCUm8/JzprX/J/JlOLPxsPh4ZjY4tzOxdr9weLFycbYzunvx5qa3MjK5sLfgv2C1NXA3enrnf77mPjUwtXVz97AyZ3b/5TB5MbZ/PXqmv/86+ib7uqb5N6G2JnD1Oj0+O/Dnd/JmMDE4PvAwdWb/fqZmN3sxvnElNXp4OTbz87U+fXO+eb6wdz45/jumMXU5OKC1fzZ3/rhzp383Nvdhsvs59/Mwevu6cX8/OLZ7PSC2Oeb1ffh5vXs4tjMzu75yPrm1PrA/N7B4Oya+dfKyd7m59qd7sXl1PzXwJ/0n+zJ9crd1+ra4OXu2tzL/Pj82tzr+d7o2//r5+rI6tnh68fj3uje3eXV/uuezub+xODq6p7F38PJ2OKVlfnF3+/uxcz9+dXC9+n4ydzdy5/UlNfXz8r3+Z3h39SU1Jnb38jimMmG5sD19cjY3vXj3MHV1cLCyfvVyN35nu7by+KZxczK68Dq2eHgm/z6mN3Y1N7kgp712Mzn+4Lo48Wc1+/snJ/s4Njv993v9PfM7/r4x5rnx9ve6+GbntWc7pTOnpjL5MDf2M/exsTP6pjH9PWfwcqcm+D13szlwvnO3PnumfyfmJ7g69Trht7dn9rC+MDl+sibz+v35+iV69/89OX57J+dm8TA4pzGxMyfwJnAgv+dz+XBy5no2vTc5MrY1dra5MjrytTo/cr04sOaweP975zUxZiZ453HwM+f+/zK5ujcztr89PiZ6/iG1+z9x87G3vmYntXo7tnCxZ+ZntvIwumCgv/3lfnVwJqf38rc1+zY1+v89f38ncHC7M/7z5rFguWe9cmY+NTbwNX625jE/ILO6tn+2duC3+aCxMv+xfnh5sjK+Z7h2Ond6t3mnpncyNv+34L9lMzY1NvF3vnry8L/meTGydrbxcWe6dfqnvmanu7u3ZTh5oLFy+Df4uHFm9j0xOb1+u79/Obs+ML6zPTm9cKa9Nr1yt7My8rn2dqcxOeV9NTjwsXX58Gc3tnq/t3Hz/jY2cL54trP/tWe4O7Iyuj94c7cm+HB/8XP793Bx+vA4pTmm9ji78Tm7OiV3eKU7uzv1Jzawtj43v6f1N7Om8Pp6ejC4OjD6s/Km57u2pnZ1NWaycD/yPzgxuCa6PnchsDv5Of65Jjp9PnK9/3u4OrE2oLC4+bOgu6f4MPLxO+c2fSaw+CU/OWdzpSZmseG7triyP7Fy9rr/c/i5svFzJn0+Pn6xO+UxezAzOv41eWe4dublNf4xsff1Zv93OvjmMnllNnU157Dm8WC2cH6y+TeyJ3B45WV7t+CmPfsm8julYaV79Xi6czi/uDImen4mMTE4OT+9eTDy+zp4tua4vvI79vC1PXjlOnO2uf46N/+6vfl3urY7sbO5vzu7+vlnens3tzi4/fu/+zvz/z668P8+tXH6eOdz8j+6sD06sDM49XU6+Gd3MXUz5jXnNnh7sne+PnG7sDDm+rH3eXgnfzu2JXghvjs9drD7O/6nezv9/eawOb+4trlwdXYmfz85u7H/NnMx+Dl9PTv75vEneue4s/q9MHn2sHC9drL+p/J/sDXx8HrmPTf5pia+MOa2p/L6sjPwuybxdrexJ3h5PrdnJrsyfjE+uPH5f3i3crkxt+C4M7k9J/13vvI/uDixefF2OTY2eDEzsDO9f7MnPjFyYKa55qU2Z6e7+TO4ufE48PU3pXb4+GbguPm+M+b2ff7y9j7xYLo7OmU15nAx5+a2sPo6MzC39zrmsuC4fWcw8ecxJ+V1/T95vT/+pn7lYLOx8/I487DlcvMyurb4eLv5+/X2OLAlcL0lMHr1ejk4ODO58zn19TF7vX87v3bxvvYxvne9MSc2srB3vTU15Tu4Z3O3//flcWdyprZ5ubo6pXr4Z30n9ec3uru9PTF6sjh/MTEzuzn/Mzn6PfB5+CcycfqlPecwJSc9MT9wtz/5sXv3pXG29/049fZw87dypn6xeCU/v73zsnn5cj37OGZ4uXm1OmfmsbdxcnGn+bs4p35z/341fvcz/7V3cjF2Jmf15+exfvvgpjLx5qZ+8XaldXp3p3p3prHxvXb+5TV18Xi1MbH35Xd+e7fm+vD3siU3tXEguLa2oL3z5qd5cvJncfe1cbB++ebzJ3O2+HknsLH69j3zIKfxoLen8DAnMfvlcXd4t+G5d7swYKb2NvX5+zBlZXEzJTY4OGd6dXU4Zni9J7s78Tm5djLzobL9dXix9zM4PjdyuGG6PTn5J/i9PvM78Cd6s7X/5Tf7Mvsw5zs6vv7xO6b5/ri9MLFwNz8xJTKzt704Ovi4P7368HMm5/o3/TEmuX31fTc6Z30+ODr+v/K//iZ/PrE4/yV7MXBxu/d5+77+5XKwN3D55rFx9Tc4On7/t3olPz3z/yd58L195ub1+Do+pj1msL//NybleiV5uru39yc7szp5e7gnpre1OOem53K7uvF+cLC3YLB3ffs4JzH5Z2Z4ef6nuue7p3Y9cjMn+bC/93A6J3B7pz5xOSa1d/v1/XjlZ78xcDh5uTH/MjD/4Lr4sCfw5qe4Mj5w8KGwOXAguLB28aYwZXV5dvv14LKy4bF4Zjb/PmG4fj618rqn8rV+8X56crL3t7v1/nJxZiaxdj+yMaG3t+V/uf7zuzF+dnUwfXDhujVncWa5d6Cwe7o3N7pwOrOwsfa6sbJ/5T7xODg79ra+Nnk59vA/8v09PTlmOrV/pj52PfV2+rH396bx8b/6OnDxuyU+NTc7OH54PflxPvs7Mfm/OqGzprc+Jzo4/nbweLb7O7KwcjL/56Zw5vV+93mxsTJ+uHk3ZvD2und3pv+wuP5+sXByeb31PXM4tuU3feG4uT+5uzk+Omc7sacysrr3uTa+c/r3Jvuxsjl4siV2ob4+5Wa68OGnf77lZX81IbI5OrLy9r6y+vl+cva2IbL2sDF6ZzI3tzqy8jc2fvf38eclJSa3OjpmcmY5J3e3sfBz8jY3uCb9/mb2cPDhu7525/ogsPg2cDHyeKY5+zf5vSG+eji4vTimdzg1Mf+/dud2JWC4cCG5cXsmuLiwN7Fyc6e4PzE3oLm4sjDlZjI293iweHi4cPgwZ/e9OnB6OL47NzB6MHswZvl/safyOPA/5z015Tv19fv5p3gy/Te6Pjly+eG1djOm97H+ubehp3e4+754/TiyJ3s3+jpzNXK5eLr3Ybsm5jF9evaxeXg6fr+69XkwvzfxMPExeba7s78586UhuXh6erV4eT16tzJ4cma7MXL/pnKwpid+/7B/f/uxZ3O4ern7pv43OnA18fg6u/+xNTF6OXD/urbwOjg3vTu2M6Vlcj96cTm7NTD+vvD75/onp3f+fyUzObo/srn9e/gztvvnJXYlYbq/ZrC+e7Hmv7c1eDsleKUyNWUgsHXy4aV2eKC4OvamOD06s/Iw8L9z5zc/MSClOHLwejG5p7Fw+Ts18f54dzo+9vv5//36PiCyMvB3P/L1cnrnPvd3+Xl65WU9fvD3tyd6eng6Jvg/cj549vq55mazOya+JrJ/PTJysGU55TozMHF/NrX2MDm6sqY/8nM7sH0mOvl//fg3MHi6Orphv7a+f7U2Jnd+ODPz+706tvO+Mv+n+/C3ILKzJ7K7O7Jhunh3vSd6/XU5uzd+8D64vnGw/jV58rC6ubr6f//4u7D3dfq+Pra3OeZ3f7cn/jX/drZ+87g+MTe6Nj5+ObK+MzCme7GwtfJ7+nC5srrnN/vw8bIz/jo+t7X2OLGyILZ6cmC58b34v7P3sPg+8PX3sfD2YLE3O/F9cqb6PnK5P78lMTBguXL7+PP6srI9d6Gxe7b1fXrntvV3pjLxZTZgp7d1P/9y8vhwNTMy9iU7/j648TA9cv81fX8+8Dh7u6c6PXiwtv4xMKd2uzCxOnunOjP1dza7+/L3OTY28jJhubrmt7ggvzV6Jud98Xp5PvE4cHY2NrM7tTm2dnd2+TG/prmht3DmZ3G25iGyPrenZ37z8bshsXB3N/A493I2f6f/Z2GlMrg+PeC5ezVwP7l4Z/Aw+jAmJr37JrUzP+Z58X1lOn4wsXBwfrgy9fCm8TZ+53D28r6zMzlyMHU49XX6Pre2uTq5OLr/MrVxennxu/c9Zrb+efE1Mjs59js1eHixuTCxf6d6M7BzpvA7OfMwMfp28brwMbs4t7C6eXiwJ/J1dee5YKflffayJ/an+GV3OfVhvv5+4Lr+8b/msLmnPzC5OX55MXF54Kd7uvEm+jb9/yf+vTv2oLK1/rj1OPs/Z/0y93i156emuqb4tv15def2NX0gubrx/fcmfTn7+fChsL+6/777sbI/N7n19TvnP7Hn/vLzMLsmf7kxczr/+DF1JjGxsKG38rplcP9nv7Gnob37vSdwvjp9PfV59nJ/+Xi6cvG952f+/ee9MSVxt7H+v349fnEyfXXmszbw5nf/fWZwtv36MrZ4MLZ+Pvrmu/P65yf6/Xd2svMm8PewMD/+pXGzs7GzsPe7Nzmne79zt6cyOKazvXYzv+G9/z0yc7Jldn1yOXd69fAmuH8wpuG9PuC6O7e+f/o3NTK7MnsxOCdytnH5Mrf3uja9/vo1eb8+sGb/NjMn8zh6ffo3OPF+ezB5s/M2uvm5JTEyceC25/M2OLpycHPxPro/vqex8XF/dfbxILX5cff3u745uqbmZ30gv7p/O+bxOXcx9nP7+bL65Sc6f/m486Y++D/wMX49+fphp7r3urc+NSY6p7v1Oz7hpWdguCampXC653A6MqUle7m/cTszpXK+8v8xObgyeTsyfT47OTuyu/m3Zv4y+z8wenslNWa3OzO4pXM5ZqG5Mjo+fzBxJ/o58/85ezHxMPL5ubg4+zo1fra2Zz56e7I2ur6yOGZyebr3Jve9djZyeL3m8j13tWY/Mf79cvGncLYzvSb+sLszsz0yJjK6eLnzuDe6fnm6/vBycbCyYLumIaehp/O/cDqy4L+zIbYxMTD2Z7D49rFw53k+ffDnp3K7p3j69zI6ZnExJnk4vfs2cbK3Oef3MXcwejn+fSV5vif59vg5ZTk6OmC2ZvUnOmd193Z1cb4n5z6wuLPxsHKwMTh+cfhx8n92Mybgub0htmZzML7w+TvxvyG3NrdnfzP9/Tg1Prd6sT9xv7OwcX56ezG5OTlzMT4yNz14sbg+fTDzuPe9Jrfz8LHlcf43OHdnP/KmYLk4ODl2fnbxcuZwezg6enGxc7g7PTD++7d9Pzr9MaYmerK6sXuzPrK5Jna/sTb6ebl5t/k9+/AmtXX65rjmYLI1/rgnOv61eac3/v+7JnMnNzByZz+z+n3yZrl2+fv98Kbnevjx+z56en7+Mn/+cTvms7a2MPi3c71wd3bwYb9393P9cHO5evX3Ib9m/fO5N/C+ebg6Pj1z/Tq4OramtvOyOPY38Pn69fDnuuC2ZWZ19j72ub75u/r65jl5+TH68TH5v7u9erE2erk6Jne/8yYytrgztzs6f38ncbF4ebozP71nciUlILenoLY4pvk6MffxZjP4eL75OX8/9rV6c/++5TV9fXe58eYgunE3N3Vn/Xo48Xr3uzuy8Ps+N//6Pr96dnszPXchpzv/tzn7uvi5NTF19XGxM7e3fvm4N7M6dmbwZ7aycPXyObU6ZuV4Jnj7uGa4fvU99iGm/yGhpr4/NT86er/7OGe7JjEmPzs3Mjs3MX0hpnG4drd3Of/m8XLyf/unOz/4trVgu757PrH7t3q2+rD+J6VhprM2p+VyP3C5NnPlZ7G/p3D/uyeyN/O5pvE4trq1J/p5Nf62NmGzMTV3uL8yszOlNecyuyY5cn12vrU+/vk6Z/fztT/mufI39yax+P3+878wMHv2obkyuf5n9jG3cTmnMnamv/Azvrg4PvvmODF6M789+jC4sjKlJzF9eTY7pWY+MvCyOfh++vqnP7i3fvqzJTVz+fK+ZnVxd3U68Told7q3ZvY1fyf49/o2f6cztSdnfnMndiZneDh3O6Cx+XMnsSbxZnZ7MfC4ePu+5+dncL57vz/6tnj6drgm8Di28rYxv7dytvc3dTsnpvs6u/8n/vkx8mG6cWey9WaxMvG4ZyYn8OC+sr+1df+xOLf9PqV99r11/TDlc7s9JrE6P/r5Z/r/MnI+eOVysj6xsbn5Oru4dzU7+TszJ3/xcDK6Nzr3cbp3pjH4u75+ZnX1drr+JTP3Mmb2duG4JrUgs7J6YaC1fjjndrd3Z7Pn/7c3OvOht/85Nj4xZz6gpvP5M7mxv7I2Mnu1Jjv6uXn+dXkwsz89efJ7ODqxtz7yuqexvn6wMvOn8Dg2ebi/OT75/7A+//c++b6xZTh4Maale/01Z3V3uTuwsL3wub0mPiZnczh2p3Cn5/1w+PjmO7E4+TOwf7v9Pjk587c7+WU6N+U1IbD3PfP45/q+JTImd3j4/Xj2P7m2vTV9OnXmf3E5+Xg9+Tmw/TFmNf8xsnn6f7d5ujCyu7dmOrc7+7jldqdxerG9JvmyOTOz93/19+VzprHntue9Zjm48eU2Mv63ebDm93a39jhncjZ6PSY65qG7pX525nHwv3c993h79rrxJT869/G79ji6uvkleyZ/ODC9M78xf7P7N3e75nfwvTV3MjH28DV3MLE6Nf74uHi5sH/7+bjxvue9JSc6ZnBw8v65Z7D6YLon+/83c/m1MHfxJqU4cHvxNnp2MfM3N/o4sz63f3u4+D1/Nz75cGGnP/7mMXOwZvaxJ3v7J3qwpz83drH3c7568/K9MPChtrZn+7owcX+3srAz+TJnOjewsLe/5/Z59jB3v7ZnPrOn9TU9eH95dT15fT02cnMx8nIxd7U4t3B2PX+yZzUgsec5sLe1eLK5Pn+9M/C7/rVwcbD/8+e6trp3Mzk1M/hx/3rhsaf/uTi6NT8lcX+5PzI/Jmf1ePK2s/a2f/Pn+nLmsvfmfnPxZz428qZ/dvZ3ZSU2PfP6/n4xOfP5NrFxfThzPjs5JrI3+KGgunYhprBxs/Z6vz+5PTm7Pn56cjs3ob3zJ/F9MXq+v7q4PjslPjX+cbP9NTj69Sd4/SY9NT6+ODg4fr8n8b13ubC9PXn/9vc/OTk4Mfr3J/p2Onb9erJ2tSCgvWZzsCU1N7V79/3+OXknP7C4PfH5MuGx+7f9emV/deZ5/r8587HmujHzuPk1O/EnsP598XD4vqGzN3e2Zyc4t3O3+rBlezl+s/0xcv+3PTV4PTZm/rL7p/h4+zswP7a/fTF7JT36pzeycHuyNXb3+qc187B5J2f69n3mdj0/ZzbwNXGzO7bwO/o5t3m/crs6ezf78Gb1Jmb7sTY4trJ4vj+ytz0/srBwMTUxp6Y/+qZ5ujone7mn+Dv65+e9JvL4tzfyNnByercne/my+PflILB/dTJ1fjr6M7P/vjc1/ri+fjByJ+C7pX/gveGnczYx9ea+fr1/YbE9/2G99rFm+KG2tT7nezbwu/b9N/C4OjL/NqYwuTU6t3YyMff5uzjmd303urD+eHq5tnE+Nzgm9flxubVlP/O6JzJ/dialevq+NzjlOvm1crewp3p2ZvdmprD5duCwdnZ9Mjc99nL15rI2s+Uw/zPxJ79hobq1MHgx8n3wJnF5vSU+sXC9cKd4+bV7unOlcWf+P/b5fecwZ2Gm8/L3N2b3vnj4uPr/O7Mlez+++yYz+zG2ebgn+/Exuzbm87qnNXv2ZvM2e6CxPfv4t/hzNWdyOv64Z/e5Pf895jh4p/L9drHxPT8xZyY7P307+zA2P/pxdrexcmG7sL6wv/M5PzFxdfa59//3J3PxdXUxJ3Uyv6Y1PSYmt791J7e/dTImNWfyt2c1J+chvnfmtrp/ZWV7O7m996f1/3c99jimcSf5cj92ODAmpia7sXJ2prPyPWC2P7ghtzJ++L64MGYm+mc+Jrp4O7bxOHin/j/7/zky/zV3P/Fmu7o6sbE49rb1O7P+9Xj3vv7ncX11ej3+NX7n+7Fx9vk25zj9cP/5O74lOf3m8TU3ejv69jn5cDh3fmeguPalMie6dT+nMOV2PfnlIL8zN/H2/Tu5vjM1cDY3sfL2enp+53JwYLdnZ3nxPfcxpj45pzozpzI38Hc75v3yfr49cn3m8Xfz+7Vxfqd+NTAxOnAn92fhsLOmPje4MbGnZvl3JTZzvqeyOH5/pvemZ7n+cHf98Gd+eTZ5ejI65nGwPzkmM/v78LFwe7d6+7Yypz87srd+Ov96/+U++jD2f/ky8Xkx9n0z57gnvfglf3Elf3X5sfP3cfGnJrm/MT6/O/b/syeld3L1/3g+cab1Nvo5tjolNjulcbn+en47PmG7+bhnpn65YLZnYL9zvfBmens/Jv+xf7M3cSe9cjG1Mrb/vzj6uqcxpne3OnU+ObrmuTqwvjvzJ361Zjm/fja3fiG49/u+eP87Orf6/TVmJX/n97i/vT8+f/n/MTZmevq+v/6m/7s3N/v1cCa1cHpmZjYzsPi6dTVnJ3fycrgzv6a6uTghvzo55vlneT929rMgsLC7/f47JvJ28H64tef5tmUzJ7Yn/meyOPU99zO+d/lxf/l5MDmz8Ld2Medneie/P7V6Pf+xJqa3uDo9J2c5Jnk2OX9xO7q3Or52+bJxcT43vnp6MLv1fnO4uad/+bK98z+wvzqzOfs5vn+xcf4ntfa69uawuH9zPXK+uvE+/3k/J7v9MLc5+CZ5Jna/ZWdmMvb6+nK7Neb2sfZzNeG4djXhv3+38jmwtn6n//n5J7s1Jnj7v+c7+ye7OuV5eHnye/nlefp6fTv6+THyc7mxuz99/z7y+7F2vTg4tqb3ej4n+Hf7Nro7/7ZmevG9PzewMr+zOTC5+bHysz6yuHq5fTv+/fl6uji9+756cbMxJva7P/unpviy93uxOnK5fTU/vX899n15erHxezm4MrAyuDUxOTKmZjC+4Lu9c/m/+yC7+nJmOLg9Z7A7sXK4pze59zM6+T7+cbK1N7u+9rF6+H47/zm3MLo5J3r7OTf/vTMn//DweLLyd6dx9nJ2pXU+dvc6cDnxuSd/5mU7MHV+c//1M76w+ibyvzDyubK3uSe4sLd1Iaa3ZqZ78eGhuTElfr1/uf9y+zZz/Xh3s/1/N3JnOmCzvT39OLE78Xu5dX169rp6p7GytnU5vTXle7E/P+expqex5nnlcLswOHlzNr3+MPXmM+YxeDa3Z/AxO7fyMnv3Ybm4OCG/8bC9OzE6eTv98L455zA6sPG686f4OTg7OfU7uP4wv6U7+z6mtTV/uie/8Tp6+bF6/nKnsL96Pr1z+LE/PyGxeH379rsyuHDme/8nMXO+8XbnerX4cj/+/7/9+zDxf3DmeTH1PXfmsfo45meys/e5Jj07MXd7uPK/+/1/pz0+NWd9OLp5uzYguzFx/T3+cOU6NuC3erLw8/r+dr94PzsnNTK/dva+OvYyfz9yuXO4e7EzM/s3uzP2Jnmhv/b2/ni5OuaxeWfwcb3nuLmwcPF1Z7lz8jux9797uGb6seb78LH1fzAyunJmffk/erBweH85cbm487CxP/E4OLv/+7r3/vB1OLi6OCa2sz37/fF78/A79n/6Pzi693i6P7/x9303ujE4drU2Z3swuqZ5MLG5/Xi65ji9OmG74KC9fz838mG/s/7mefowerv/vXV9MXh+t7K5emC/fzn75rOx/TJn5mam8TlhsbhzMH/+5303+vJ9cjI/NmU78L3/MWan+fZ6PSVlMWZlMvVysHv6Zvk++zf2p/8guzZ5ZrV78v//Prj1eud4p7XmsLKzPz8+ermz5vlxduC9+ra4c781eTG79fr5pWY/ejM2vrg/NTBmceC6urD3O6Y4ODpxcrr1c715MrKmPvg65nE5cLV5MnU9en04ob39+THmPTuy8/K2c/u9MjexOT+4tXE5uvu5urG9OTX24Lkn8TclfrJyt7k+87m3Mrk5NT8yMPu9+z89cHm6Jng/vvv6tjlzuLPmJrGwNT32puY7+DMm87UlOjvm53l+Nrh69+GyuTg+djv/p3468vamOzb1N74+5jcws7fwuPiwuzv//TnnsbVwv3B28GZ2prU2vjkgseVlOvDnNuV5/mU5vzs7Ozs7+f/+Jjo38bnysrKkJA"))
local big = asset(__D("w8jVxdjP8sHCysKDx93K"), __D("gpTHgpns7Pz+xvfn/8rs7+z87Ozs/Ozv7Ozpgp/a7+ns7Pjp7+z86Oza+Ojv7Pzr7/z46u/a2uTv2s7l79qV4e7axuDo/JX+6MXo/ej/6Pnrxdr16NX8zOv/6P/q7uj06sWdyeXVlcvo1c7E5+7kyOfv2sjl1ZqCn9rv6ez8+Ovv/M7q79qZ5O7smcjr7+j45cWZyOXFmcjlxZnI5cWZyOXFmcjlxZnI5cWZyOXFmcjlxZnI5cWZyOXFmcjlxZnI5cWZyOXFmcjlxZnI5cWZyOXFmoLa7Oz/7uzq7Oz07Ons/uTs7MXo7+zV6O+Clfzs5fzs7OzK5Ons/Ojv7Ozs7Ozs7Ozs7Ozs7/z06O/a6O7s2srs7suC6Ozr6Pzs7OTv7Nrk6O/s4Ojv2vjr7/z45e/86O7s2vzr6Pzs6ujE6NX8/M75+ProxM706Pjg3erF6/7j7vjA5tXa/MrXzsLh/+vE/+n0mOf5wt/hxZXu9+jKmP3V69T4nePD452dx/v49+b97oKV/Ozq2ujs7Mrg7+z86Ozs7Ozs7Ozs7Ozs7Ozv7Pju7Nr07+zsy4LV7O/s6Pzs7+zK/Onv7Mbp7Nr87+za4Ovs7Ozv7Mrg7O/v6MXv+evv6MHrxc789Pnkwur/ws/l75Xv/NSd+OHFlf/4x/jA59TgmebU4+ji/u/V9Mba2eGCn8rs4Oza6Ozsxejp6Pzsguz96sDb2cvMhpzi/f+U35r1n9je6ODGndzV/+TX2JiZ+/jpwPnc/vjr/8Lkm+z+zO7j6PvA4uzgmer5mun66cfC48mb3evEztrc2s/FmODam+iUlcif2Oz4w/vcn5TKmuLeyOTCzP/H9Z/p3PX/+Pv/+9fu5sPEzP/Xn+yby/2dndef1/f4ncrowc/g+PnY5MXD5dnV5cHdwcWf7Nef5MuU7+/knpjp1eDo4P7H15ia7szaw87nnJTKm8/J2vr74cjb6fn61PvGgtrun8bB4feC2uzCm8v1/Jzh9eP46cT05+qelc/v/5Tj6/2U6pjZwZ3endzCz8rMyOfsguXq4tjUxJ+cmu/XyubcxpTZ/eLam/rcxtz09ObI5Mbj1Pf79ZnDzpXK/ZXs1JzHz4bXm9TYwcXHwp3r+/j+4OLr+OXo7P3PnJz0+/jB4ZnL+sadnfnE+pTb1MHB75j84P+UnMv7hsvglNjKmJWUzNvCmMr5n+Xb7vTL3sz73dqZleOCxcDM/J3anumc3fuc18HGxJXr2dr92cvM+9/dmdyGwMfY45/76ZjG/uL86/SC3tnH35rM3NvI2JTP38nd5d354N774+ri6/SZy8X/y/f84sPdm5uYnJz0nZvU/tfG1Pne6cqYmsPbwsvMmvf5/v7i95j/6MbOz/7gzs7/5OzU/OPl9N/j1+HV6eDY25re15rO4prJw+/onuP9+e+b2d6d75rb6uvbysbBxpjm1+iGypyewcL33MmG7sjnmZ7Vw8X09OSC5fjY39/i5vfb3tTZ+drGzv3s387U/c6U19/H+5z7//v+wPrI+5jl/fvA4v7Jy/3r3t7k387c/cHu5MLP+fqU+eXs3O+d4sn3+OjD+tTm+cLZ9Jr9+PXq+8fq7Mb49Nfn5p6e+4Kc/dnczt/m4vnpyvyf5sbV493Bz9zKwezc+ejmx8Th1+/OzOSC99jlxMbL7tzi3+iZ7J2dmvqf387fms7kms/03/X9+/nUzsHs5ePeyfr3x9T7/5znm+zM3tTF2fqd2+nU5P74neP928/I7Orp4vv4n9ic4P/UmfyZ5MDOzoLE5OLg9+zlyZrg3tmZ+tTi2djCnt3p5+jG2eTs3frmmJ/BmfrP257j/MCb2p3g+9/ensyYnvvX+dr9m+795JmY7suZ++SUlOXhyd7p9+PZyPr+mprK3+GflfeG6ubHxOPh7Pme7/SV+cPDm87iyfeey9j6mJrB3O7ZnNjZy/jU79jm+vTe/+XXm8LKz8PH3dfl9erK69XY4Ibv/p3G+dnGzobsxevH5ZTp3+/X2OfX4dTE6Oaf/9rKxeDY2pzJ19nl1JXv79TI3Z/3z+r6w9n61MLn3crOhsn4/4b0y8/D5tXXlOP3+oac4//k5/fM5sTd6/z07ufqxMbpnYbozPWb7u7j7Prg+O7Uw9jd4eDLwNWYm8D8/trYmMfrzuTD+JXaxMXXlMj/1d3mme7fmsT5mdXOwdqC3ezl5Oz8/8XY/Z/ChvXl98LK3JT1xvfF1emf7/XD3Pf++Z/c/4LendnD2fjKy+Hr9cKdz+LpysP96Zyc1N2Y/JX02oLq/Z7Y5erJzNrk/NXGxt3k9Jju7unkx5jn6sj8/eTlnp3q+MThndz738vYypjlzMvu1N/H5Nvrw92a/pja7/35+ePp2sOc5Pve7MiC6cf6lJyV7pvi293Cm8fMn5v6yOL8zvjMnMTf4+ramvTGx9rL1OLK3Pn51dfc+N3H4MP72t7K+9vdw/vaz+HY+PvU2ZXJ6p3o/t3qyvfomev/wer5x+bHwcPkhpXbmPec9Jzj+eDe/Pqe6ZmclcLZ/NrUgvjm/u/U2Zv/mNWe+5nImtmf2uf339/33erCneLp+vjFlYbpmMbHwMqC1ezM+5/d/eD8/uT81MPC++L8ycie6Nzcn578lcnv/tv64MLanfTA7tTry/TZ1PSG1+j3lMnm+pmC6eX34pT1wcbC5sTpzJSC/uDg2uvjmObZm+rMw9rs1JiYyPflyoKZ2c/P7t7I/pnsxM75z8j91e6G99rX3JrC4//YnILI/eHjwNn1n9jc6Pni+5iZ4uvX2sfY+dzly8Loxd/35ML64eTd5tzVmsechtjf+Z7/2ciYz/7Dxt6cmtmbncHJ4sXg6Mb4ysbK3MKVlZ7FzsvI5dzpxcWe6sGfyp/B6c6fz+zD6N3i/+rA7v3dnpyU5PvKz/ic5+fgwPzc2dTf4ZiYzsKZzuDh38z6n/zr6J7fms6Z++PB1fnHzsno9MHn5cPm6tWd2sjC/Z3X3/qCguzm4MzYwcie1OOY+vXa6vXq4OPU1ZuY6t/8wprv7/Tm7vvA++fmleba+ubgy571z8OC6MjA3MfYlOLMzNvc5M7KhvXk+/3X5fjLx8bM+5nf5Oba2Pz8nvf7/vnU3uDbyOL5ncSY5P7E6OLumOf94ebDx/ycmsLq1JTJztTjyfqYw/XU3dX3lNn0+/7Jwp/H4uj71MfH35r1/8bknNz8yfvr78Tr5J2cw/r+4/TV3OLX5cLV3+Lb3szXx/XZwP3/ypvV38/vnJX8ycif9JT+48nLzNfH9Z/Y+MfG9JyU35r1n8Kdx97LzIacw/Xa5f3B38LoyMfmx+Hs6fn3z+b4+tvP6JyZ9cXM3MPkysXnm//mn87Dguzv6OyC4eLBwMbF4N6b/8fi+s/s2uLI3+me5feY1fz6zJzn6Prgzv3A4NzpwdXY/Oz92urZ+Z3Lxvvf/JuGweP+xvjl7MP12Ov56cvp58n+xuLiyvvm/8/A+fzJhveawvyZ3O7M98aV3OOemZ+Z++zq/vndlJ/LmcmCzNz0+9mGwPrK3dj9xtfU7Ozc4tvYy93C2ZTB2YbXm+z9+Ofr4/rF4NjfztrAy5/5gvjJhobGyJWaxN/h3frq3t+Ynsb848Ti68eV4v357Jj0nZiC3c7HxeLU2Mya/tTmmuLKmcOYnurp+efU2OXG6vSa/oKV7OX8zoLV68L+15rjn9f8yMn5ndXf7531lPrr/8eC7uLdhved4MLb6OrE/t/+zN3ensDhxuv/5+Pa3MqC2tz91Jz7nPXJ5tzZwJXUwsD3x8fs5ff/n+zl/On4xJ/4wfX63+CV5t6b1ez35dz+yPzqx/iU5+v56cLMwejqwMqc2dTU6+Pv/uH7mZWV3frX4en36pns/8vB5dvpz5TL2v/74p/Py+ze3YbqyOf94+zXnpnI9Zjl+eCCxZz0zNjKmfrr4+XOy9vFwvjk+Jjl5ODdmJmG+uncwMnfnOeflP7//pzkxcHc+NTU7svAxv+a9OXL5fXD1NfCwMPE4cj0mp7l9cSb+f7X1d/aysPC64LJ1Z2Zy8/63MnM9d7k+MX1+8bE3e/jz5rZy8DG48bXm+Lf5fXAmJ3E153F3JTCn8zcwcHZnOPl+93E4sDGx93awOrLws7Kw8Ta7PnXlNnIy9mV9ebM3N/39ffU+MrL1J3izsGe4v7X5Z6cy9ialNed+8/en8DczNj0ws/A3N/l6unXxObDmZ/smpXVx8PcxeOan8Hc6urdmcTn75TC+8Ld65jcm+vL2+mYm/uZysGY+MqZ3MHr9d+C7OPCgv3D6+Lg6/7dz97JlOL728CG7JzDwPrewcTdw87h5tfO/f3b3d7c5v+b+czZ9JX4/tzn3evE4eDiy+/X14bn1dzYwubE+sXY6Pv56tvp5+jU2OzampTL2oKcnMzYn+Odms/bmufMz9Xr/f/h++fa7v/+6erHhsf32s7lnJSU5OLHhufU19/5x+Da3MfA/Jmc2YLg5pXl+tqZwczl+5rmm+ju2Nn/+eLm2sjkysblxvzO5fr7xNTIwN/92Iadm+/hxJ3798Dj+vXF+8Wc75vv3pSGyOL/ncTAwcju+5nD+N/kxeT06PTk5JrM78OGx5rext7P/+/+zsfslZzFz97cyJ6V3ejm4u/E/Ozd55Tj+suZ+5/Y+pnHlOXV2pX3wcnk5Jnbnpjl/eDGhtv8yNrqweqf+Nz9+ezV38DJxMjkgtjfgt/fneOZ/9/M/enX2pvLyNmYxszm3dzd5cTC5JmZ2pXX3533wtrI/PSZ5sXAmObs+ded1MbG59rdxtf3nvqalP3OlcLM9PzK/t/D9dzb/OXb392aw8Hqw8Tny8L96enP+J+c3+/++J3Jy/jm69jj2tz8yOfUy5/79f3n7OLE9OL/ysbO1cDB55vc28zv3cXn5+qd3+mZ3cfV/eealeSY6dzO7JTv3PvL4df7z8Hblez7nvrex8fd2+Dc6eeY/Mbg38LuzsX+1ZvI3ZrGmJib6fuc95jB+vz3le/i9e7u79f925Xs4Z2clZvV/ejl592d3ObcnIbL45/4+9fgnfvGwNnHld+V1MfcmuHp6crg18mVzp/J15uGmOLYzuH74cOUyJXO7JrC29+VlP/Ulf/Bld3DxuHlwP/o6cObxszmneP96Nz3/sHJ6cfD1ZT5guCb/uH7+eLv6Jz4z//b5evs2On9+8Xr5fTi6+WG2MTJ4ePM/ujF3Z7dn/387OfX54Lp+PT5/erU4ev/6vzD29Xm2P3cyevm45iG6cXB3d3k2PrOwdra/ZnM6cnihu761cie3eX85uvq6+zsnN7D15yUnM/nm/SbzJzn2p7h/JXo7NWflZSZw/jn7+Hky/v76emV4JiC4fmCmcz+neP7+ujZ7pThzvT4/ejvwe/kxZT4/ZXVx/vL+MT+2eLqx8DH7Jjs3NT31ZqY79fc1dndnOPawN3O9ebE+vrm6Oza+5zh55jH58rHmfnU6enl9e/lmZvEwvrKwPrc+//0weD/1Zja6dSU4tjCxt3Dxdjs4cKU2pnq6fzV19zc1Ob5nJXc+eX9wcPmlMifyc/43sr05tTg7t3q/P+e6tvclNza3+TL3p3r2t367O/dlc7o3MPY++fi6pTO5cXkmuX/ztjf/u7B7u7Ymd/L99+C7Ori+tXPx93k3d/q+5Wc3Mr+hvXj/9fsmfrM5MbL7trvm8qVlfTk5OLc3t/P4fia5Njr+fTf3p3/3ILmlZuenu7i/cX+mZ2C/NThm+LgyuLDz8b/1OLf+p+C5+ic6+6Zzpzg9+Xu+eD++pjOxOWZ2Mvo4PTk/f3izpvFmt/e6+fYmvT5z/nH6//59eqc3t6U2cDDz8fGwszKypXs4cuV7OjF9OXK4enk5sOc9eyf5f/X6sPn79f05+f8+c784sWUzsCG5frV+OWaxdvlmJ7I6Mjjz9fI4cTZ1cHB+vzV3vfgyvTU7vzI//3fm5v73MH1wcb3wOeaxsaV1Pnc2uGe/OTZ5+P4++vklP34xP/Cw8TOy+v51+bV+v7j28b8/93n3OSGnt+cnNmVy/f6mfze35/G3Ov/1ODkzvzPzp/K++bc6c7Jgtru9Ojew/3B3/f71dTq3en/mZibnO73ms6U9ILc7sbaw5/m6uL3+M7n55jMmJn8w8abw5ubwcDh5ujozsTiyNvP9cXJ/s/72J7K4ffZ15qfn5z35frA2cf++/iU/8+Zw/fCwv7UxPzG4dXowfjvlPnDnpzvmOrV/sLHxNX+/en/x+LZ+er/n5ya+d/L7p7aypX548b5nvX32eX++pSe6MSd2cv8wpXk/vfvlJ/+597sx+Lgx+zi6cbl+8jLn86C7/XM28Tnmcuc653bleOc3dzVz8Hh+f+c6+H7xfvG+ObF19rB/uL/9Mf9y/vmxMDA+PzZ6+zPzt7r157pzsfPmvns3pz85MDB5Mz/+Oz7yN3U1eyU7O+e5+yc7MDFyMPByOr36eXn6tX/nM/G+/Tl7++UlODn3Zjm/cuc///P+MDc+pXYmf74lO/kmuzU/erl5O/0yuzJ78bD6u/cldnBz+DAnunLn8be49nZlZSew8bM4t7YlPXs+t3CmPj7/tT859fh4uvk98T+4tvgmP3u6+iY4t/B5c7Kwuj66sKYlf3Bmf3B9+fg2sTC4+7py8n+wc/O//6GweGfxMCa9evZmMvuwJj5+8Hr6pyfyN6CnsjC4sjj++z47OnD1PXAn8j14Jv5xNv9n5ybxp7p3uXL6OCb1fvo2enOwOyY2vvr3vjVlZXHxdTd9MfCy/WenPr7mp+C2dzuwsDbx/rFm+rInNj9ncP3/J7l7vnGzuDc5dz0x9fU28/Z1O/s+5nPx8bY2f6b5czn48/q2ePs5ujsx53f6f7L2uOY2e7r+uzs19nX3/jox9ff/MzV+J7pw8DiyNvF6vr05uLd4uP16dmG2vXhztmfy8jB2p/pyJvAn/vM98LbnffP/f3K98Hn9cfO5P/Gysfl6cfDx8PCmu/Z19rVn570z/nYht7b4Nmd3N/Encfa1fnVwfX+/+rkzt7K19qV4enD1JjI2/n56vfV/+DY7MHP/sTCn+zs3/id5931xfni7+f97uj5/+vlxsr74vfd/On4mtyb+9nb5MTF38H/+Z3ryf3/++bO6J3oxcfOyMXv1dzjx//1zsHa45zbwffO5ffunP/g15n13df94erLz/zax/no5/vex8zXnJja3cDowv6bwuPA3MzAw+H+487MnvzOlMvm2/31yObk3tr4yfri75TJ9ePZ6//Z6/T5+uXl95TF1fj6ht/D7IL635jC5d3GmfWV3sOV4/X72PrKxdmcw8Se6fnc6sD+xMXHxPjKy+yf7uLkx4b129ec9dnd+uLc2Pjg6OyC+9re5snOyMTL6cOV2cnL6J7O+/jP3fva1ZzoxPic/erey8Hsmeno7Oz35dfUycvM9/r/zNqG+vzo6sT85tyZn+vL/uOa4eH32pv7+PiY+931yMz3hpXkyJWb2MjM9/vBzpWCxOSa3p79w5T9m5v65eL5wsHY7pnj9Zzgz+DD75j4/Pnl25znht3ixd7I7pnX35jLx52fwMzDwdz8zMTZwtXOnZicx93jzNWV6+SYm87j3/Xj4fnZ1N7cxcfX2+DV6v34xunqytn15c/vzNzn3P76ydydlcuf2fX87+uG4ZnI6JSG9fXiwsPq1cWG1/f97vqV2sf95MPq4/r0z+Df2tmZ2MLYwt3k5ezGyJ36/prE3ffIn8ae3c/b6M/+9ebYyPzYlPvmmuiY/ejOx5Xp3Pv33MDMwtjgzunY4Nfe6JnE/djGlOnC95j3/c/6lefM6vfn6PfB9+rp78Hi7u7pn5z/4fmV2p+VwdXMxPzp+J79y+vm+9yfyvv3//fYlMzU7uPPyfzu35mZm+bv9Mr51Ibgxt6f/dzV6svP+ubJ95vYn8DA3OTX2ub8m+vFwf7igtrp+f7r+/Xi3sjC99vg4MXJ2OTg/9fiyMjfx5XlmMf6nuLA2czm3srcmeyYxM7vytjpxcea9JiVlMv+zuPVxcDO+pv/9Ofq/5yentTH+f7o2sTMwPuc3u7k3/3V5tnmndnP/5zg4uLqyf3hz8Gd9/z9m+jLxcL32dzG95qc/p2d+OHX+fni5JnC2uDBns/GwtXc2pTancn9yZrB5/n75cPb5engmvzb68fB1eXD1P3kmOydhpr/n9fegs/GyevYxNfAmJz7nN38hun41P+G+N/e7sLa7Nv179ecmPTXm8z+mcGdy8nq5MD3z/n3/+/lwfXX3+X1zur6guLr1crJwMKCy9fE65nb4f+f2NnHxcbGxcHcmZzh6u7r3sXq7PXk55Ts/svO9Jz7+/jV3NzUwtzA+M741+vHlMn93PiVwZrf9//4/JX43//+3N3VlJnZ1/2Yx/6C/Pra3/vE5/7emt/U2sWZx8OY6dvf/Nf4xpvb9Mz43MLl1N7jlfzBnvX+xsea+ZvK98Dn5cWe98zcmM/C2cnB3ZmfzMyYnOjJ4OzvxsfH/ePbwuz5lOP664LM+p7k3uv/+c//3pz5/52c3Nne/cb/3+Wex/nG6sbBm976mf7I687hndT655jOycadlJ6fmpjAmubj99zM3MXExsXC+8fZxsH5+/7+4NjqzOvi5dSc2t3kldT8leSZ2MXV3N3Jnfr5yMiYmoLh+/vrw9z63NzA+PfglPnl5+b5x+zv9Mbs9Ozl5O/75cLj9Ondz+LnzPWU5sXL9/794JiGnsPuxM/43dzf5uGd1N319f2Y18Ts4Z7Pm/rs1dXilPie+Ib15drm/suC9dvC/YbB95z56Pv97Mfeztiay+jV/Zj05dnC2eXe6c7f75jl3Zv76PuG7/rM3/yV99fHmcjl/ejglNXc+/2Zzp6G7uPqxtzP98HVxubnn+fVm4LJnJWU+IbU6ZTaxfecz5vFyeeV5PrVyeHE7sjq38z9/fXK+On145vY2caGgvqc+cvi99ng6c/o2/7b2tn9/87bmcOCguzkm5yC2u/EmteYxP/ClOiY99jlweTa1ZrDwZ2c19/A2ZnHyvf13Mba2++emtT+2YLa6evPgvX41MPBw5jg59zZzsmcw8uV7Jyd1dmZyc/Hx8To1evf5pnUzpz17vzpnZvHw8Of15qZnOnc496ehsHBlduU5d344drF2OLDwfvay8/c6cOf1d/ay8z7xsL8/p3U6OrcnYb1mv/qxN/Px+j9nPuc35yGztXPhsjJ/sLhgsvk/v2UlMfD7Jr5/MqCwNjj/Jjc+tnd18TC2ZzJ64LEyvTHlf/D+PTX2sWG7NTm38vY2dT9meX1ycXu2ez04d3hw+SdmpvIleDe6pjb4sHlm/zenP3my4ad3ZjI74KGlMqCw9ydgunLycCc3OLc5sCGnOvunPzEyp2cnenm4uTJyOr8gu7Iy/nh5fvr9NTglMfcz8zF+MjM6MrOzuHJ+8/AxZTE4sDcnP7c68TA+OvU1+PryufX/e7bmZT0lMSdxsTZ6sbc4N/V2ODc1MPm3v30x8bJztzBzNj+3Mj6nJ7n68DF7ODZ4f2Vzvn3m/fVlf7ogtvpwYLuycjM49me6pj6yPz++p/e3Jr8hs7eweHn1fzey5nCwNTFhsDpmpve7p2amcTf5sTiz8nr2+796uDhyOHm6v7M5Mnb4MSY2dqG256clNnI/+fh+cnjgsCb6sfGwobF4p34nOqVyJnX5eqc4uD19/SbnN3cyd313en++d6Y4J3h9Of7hvzn1OL57MrsxcWc6v3BwsX33MD+yt/F+dfcncHn+Mrf/tTv/tXF9OnEzOfXhpvI9/iU4Jj1lJ7+mNnM2+va2fjJ+sHawprH7NXV6/r43eXv4Nv0xuyC7p7035uU4Mnv4ZWb3MLf1eX6hv6dwd7c/t77/J3Pzpnn4Jn6+8H95NzI/sbHwOL/5OSYxPn7ycLE7MHs6+PJ5Nz9hp3Z95nM/cua+5zimsDG28H9lNz3zs7b2c766Mb9hvfp6p/L+OOe19zG4cX+4Ofg9Ozi4p/b+8uUwpTr39vp2MfcmcLr9J/YlNrjmMXq6sTF3OvM48Wa3Prm6f3c/fjl9cOcm+7jm8LO/4bhwuL62979/5jKmcHFys/7wMqdmsfO/NmGweHC4cuG592e6pXk353O3c/s/IaC4d3fz5rq7+bq2vzK1Zyam9nHyJzBwpr5z+HM69yb+tzc3NTk+fvu/Mbl1Mue+/SC28nU4p//3e7d5u6CntTFxt/P+9nY29yb+uL7wsDI7uD92t7i1eyYypnknO7I2p/7xtrr5vv62PvH3ez65/7H4uXcwpvY65TcyP7d3OSb5sH1x8Pc5/vKx+ya3tXa/ZiblMPPwZ732eX3w8Wc/p/hzsns5+Hn5evrzILn7ur51/zcmZjfnuXa6MP1wcP3lejBxZ7VzOHZ2ObVnsDAwtzm9Nfb1fjpxpX0+JXl4cHUmd7lm8zZ1JuG5MPF98vC693PnPjanObknureycv81Mvun+D35dqVx8f6/8DUxc/F2OH8xPqbwczc3eP0yJTUmsXK5crB+9WG653r5c/mzPrKxsDdx+Xv2t+Y/+/g2+zi//r8x8SG596V1ZXE5NjX35zl3uWG1N+YyevilOPJws/j5/vCmv+Y7tf5w8TvhvTp3OLLzun7zJqblfjj3/mf6+Pcz/jD//n65tnozMX02+fd3OLv3ubV6vz9n/7/ndri99fc1c/F+Jrjnu/3mOHp58nh+/Wfn/frx5XY5pnk2Pj4x8Xq+/Toy8nlmczp4cz7+uqb5J/H15rZ2M/MwdnY+MHa3vic1dznwubm9NmU3Obo5M7m4uT07P394cvHx//Yz9XinvWZy9X67tef3sDmxMfC9NycwcD83JWd3t33n8Hpyfvn14b1/eLY5cTL99nfz/uez8+aydncx8b758z+/5rH2pz5+ZXgz+Xs18bD6uzuy8bJ6pTcntnmyMLd5uKY4sGa3czqxuDX6sLC+9zlxMvX6P/56+T/xtzI5/nH3O7u6cPG+cDnnO/0zpr8n5rPmobG/d3j987Pmu7Y3+Ti9NSdmZjLx8npmpnBhuDJ48/JxPr+zNnZ486Unt+Z/+De9er0/N3s6vr3xZrozsri3f35+/T5mtvClNrU+sjewdnE+OWf3MPf5v7d/P3V3J3L2sboxpWf1J/519fKlfrHyZzinJvI1Z7F4cf4/dj6yMzC4/Tr2O/a9Jj82sTO3Nra+One++yb6eyamZ3HmpnY5Pz/1Mj/z5v67sTdx/746Ovn1/iV/5nA4s7p5Nee1deYw+fU7vjq6vT35t7H9MzP5Ofn2873m+zlzvnYnd/pzPTD98Xu+fv0m9jK4tf0m8qc39XCycnM/87llMffzvvJ2cL+mvnbwf39+fjZmdzBwNnr/uvp5JWewcbZ6vrvmM7+3OrqyJnkmpvZz8+G2uPdyOWchp7/25/f3/Scx9zlwcPHzMKC2N/J+dvF3ej45f3jw+HO1Zzv+/zi2Mz/lemUwZz6nvTM+cjimJubzObf3cqdlOP5/uDsweTb78fX9dedy8XXgsXl9cOdzNvl+5vby8vF4eHnz9/H4fjV/+bB18r648Tr3PSc+MbKysnLxef07JTu29/fy+TPzp/m2Pjf6uL13svC3/nH6+uG4p7E/J7E6djI/vrE3eSb5tT4lcWG1drE6+jGy8HH1+Xmx+L5hprGxcjD9efjzujMmujsx+Sb5d3f+cWc9Pqb//r/6pvd3Pfl6vuZ9fXc3e+c3uTu2ODH393A3tnD3f/MwNjJn8bI7sfp9PnK6vXB5JvFy8+enN3g49rZ+dzU4NzI+OrUndzZmPrUw8Pa5ejA6fXFzNfOyffn453k4f+G1+jHxILh+MvL++/j4fX74eb5xMnV5tjIhuLCnO/ClJ+d697A7vjJx8b+5/7I99ze2M6GwtXHm8zi59jE1fXA6Pz56szBxpvc9+vl5ILg5fqUxpjY/Mv06MLd1N3d/JjH2t/+4+CclOqU5IL5653P9OPJ/Omexu7mn9ic6p3g1P2c/vvsm8bLysuYzMr+/97A7v+cmMf72fvBxt3MxMTu+NnPz8zBxuf36/fa7uCUyPn0nOvflML7nMvMy+b3+/uby+DEzubc7P/HwOL19ZvM15/klOn+wt/O9/X1+OnH3OHD2sX+2+zdxf/nz/75zNnfx9XE2ZnqmZ3smsff3Pvp6O7g3unGm8P8n+b65t2Cnsrj6tzb2t7a9eTV3PvJzO7C2eP49JjC/vX7xdTl4ODpneSU/P/d6pzF4Nqdx8/L+fzu7MCY99rn5sHu2sr94ervyun6xNrGxvTqyfno3dfG3uz51eX9/f/qn/qYmJjs+eqa6f3g5uLb2d/X+uXfy/rs78Poxv6bw+v47Mr16/7i9fjm4Njp1NXfneeZ/c/049mfmuHL4cXq5JzB3Z/dwvXLxuLolZjl4sif/9rKgv3+/97Pz+PilJzH3OHF7J2f4NjB4MbK/ODr1dX95+TLxcTE9eSZw/3c7Oz69On5xcvjnfzjzMzAzJSc6+vJy97X3+//nfTE4Mnp7OLlmpudgp7dyOiVyvfgmP39xerA1c7P2sHmne6b18Dj2teV+czYmc6ZztTG25Tm/tzDzJTvw86C6eXk6sXf5/f6n5jMmN/Z2tTO5Z/A/cXH3f6emsLG9MXuyPXg7N7I2+H/y87rncTcm+LqxuOdwszn5MzO/9Ta+sjs+eTb6cbemdznyu/X1PnG5J71352c+8CZgujEgvvB1+iU/dr8mcWVweyb5p7B1Zna+//s4uvs/8Pi78PAyebZ9fWcnMmV6/v72+Tb9+L+ysv8ztn32+jYxp/k+fvG3J/845/LldXMmsSb1Mzv/5rf6dXXlOTZ6uKCz+vCm/vn+envzpjrzsrU9erfyNz0x+Lg7ufi6+vq4t2Z/svOzMX8yOfu+tjG7s/IwpjfyJrc6MHr4Ojdwc/l4M6dmMrO19SCwMn7xt3gzJXkzoLh4vmG6sKdydTFlZ3cncX579WV9eSb1+nUnsPH2eLY6/Xg2tj1xO7cnOPsyYb3lfnp1cnjlZ7cyPjX+fnBguDi9cz+/v743unUmf7+/ODIn9jo+5rY+/Xsnfzc5JnKhu7p7+rc3v3c/snh6PvVwsfG1Nfdx9nGmILB3Of49ZjCmP+Y4dngwpvO+ejsy/n8/p/swpj/+NzJ5NjdzuLP9eqV/ere5Z+G3e7ameTL5tza2s6Z7+7J487bndn6nOHFzMTY3+fuxYbohs7az8b99On+2Mmd3vjs4+KC6uKb1M79lOP/zMPO6fnpw///6Jna/tfe/svDx+rC7vqCnMTu3ZjlhvvL6uqbztTX29Xj+5zD/dz9/fTpleLA2ffqwN2c+8HY687q79Td4/6e5ILKyeebz8rf+PXFx8fdnfXe7MOC7OebnOOC38TV/ZvC95uZ+MeG2N3L+cDm1+LZlJX9497YydTU+MTYwfT99938hu75w+SZwZTJ+YLs4+Se4uTsgs/v55vE/u/Iy5zq4/ue79jm2MfPmdrexIbF98XHmOXi3cn92Nz79df97NfKlMXngtzj//vmntTo+uTDnfjC++XXxZ7MlPX+48jm48zjnpTam4LU4t3GyJnk3fSc+pj6xvnhx5nE/saZ5Yb7xcbH/vvp2MSe2Mucxsn/5ZWc7+WY5fic4Z7MmPvX5fvnmtye2sOVlPvmwcXcwO7o+cz5xtjl2J+d/cXL2O7Cxf7d3f2d/eadgsHr6+Gdw5ve3P7n7PnB4MqUzpTJ6OHHmeL83+/r/dnLzpXJ2v/Amcjqwsf++ODO6ILulf/v18rlwcrDwdzZ1/jC1MWZ6+bm2oaU2sPllODLw9zPzJj1wt3v+/jgx52dwuTkxt2emerXm5j8x4b6wsn4m8ea68bO6cjuwPfB5P2fnp7EnpXaztjIncme+vjlms/05tzdxOnvy+LC+oadx8Od/e7g4uzLycn84cv7/8D7wcfL4cLLx/jo3JX3lNWc+IL9+eXP/ejXydnv4ufmwMLdmsPs4v/H3MLY9+Xd1d/KgsTp3cTdlJvP657/+f/LmvT6+uCczsj0ncDc6OHs5P7I/tfnxZzk6uD3msf/z+idlceanZyYy8Tj6eb0mdneyvvf197L6PqVwvnP+8jcm531+J7unPvP+Ov41dfm1N/V/Jzsgpid9eT9gsTq6uXf3Jzjxpqe6pnhlP78ndTVnevO1N7Mn5795PrE3OuY98Hdw4LMlP7d6sj14OyY9Nyc95nP2pyc4Nn/2eXO4OP6xp6b2vjB2sbpwejnmPTBx4bk9ILE+IL9/uHY+pz128zJz5TH2JTv+/jD7+TlxMHUyOnE18r+//nf1O/Xx+/U6dfa/5+dnszh4J3Om+bEzp+C4dvl3++f68j/leHJmdvb78ed75na+97J15Xh2Z74yefiw8P6m+7v3cLEn8jj/f3Ez+SU7t/fhvfXnOrb/ZzXyProwPTFysTbx8Ge4sPOz9TE2P3F/djcnJ6bwu6exPrHldTF38jo4ZTe1+fq3sb57MnnyOjGxsnu79Xp3dT+lJ2cxv//9OT9xOj/4emd14L19Z3bwvTu1+HbwuPcz/3b7sH07uviwf/C/OifmZ6G+5yY/OzczJvM+8r1ydv0952ey5/Lm9jI5c7BhsKVzvvr5+vl4tWZ2P7+99rvx5zk54Lp+8ue5tz6zM7X4ere/eHn7pTsy8/5lJn92+vPlNv+nJ3c2ZjZ2sDM+MbJ/MSC7sKClf+G2N/73/Xi19TqncDZ7vn1xf7D3P/q6Zv7+eb55uvv2P7P//SfmMvo6c/YnuHKwdvY2cv9+dTb6Of77v/ime7Gxun96Z2b5f6UycmYz86eycvj2Pr+x9zCmsf51PXp15vB6ez+zv/k1+TdmcGb6973mvTl/fjqlfjI18+C+8DY2Mnr5fv76uzH/Zia5p/v1OyG68WdncDI6/zZ9J7Xyd/f/52a/Pj7/dX/nc7L6PWZ/Nf05eCVlZXmw5XJ6dfH+JiU/sT1+OjB5pz619/89f3p4eLg+Nra2ur74sfM7sbHxf7d3uLg9eXJmune/+7H9f7Xz8jK6N3k/NTa1f/O/5rK5cGG+sHLy57F9dnE2J+C+Jz6npvrz8vOwvTX4euY+Mfq5vTs9+bB+ufVxsnu7uLI4tjFy8T99+Wewfj44uHZ6/+dnOTH6crI68P03tXq+dSYyezvwsHI4YLPlN3P5Ov96/vBn92b9Zr9/sKYhuL72OXsgtrv+Z/snOb02pzZ/8mblMbnz/7h5tn65Nni2+Tp98zO5/r5wcjG5/3F196CzuKZ496dlfvn4fyd6+/4+eKen96VmPz8/tji7OzomP3h5+LgzO/P+8Lf2frPxsCfnvz++Jz0lOXn5p3g3t/A4eXB2cfE+8XG3P7O9NeaztXcns/L9Z2GnMvp9+TGwMfonOnP/tXsz8D3yOXngpqazP/bmuLZ5MXY45zYnZ6ewpnGysf0lNTVmcCC5/+G4t6Zmp3IwZ394P6G15/BnvuZzM/Z9MjjmZ7jwdmcmsya5s/n6+H3hsjG99zh4dvq+oLa+sTc//fmhvrq+vrk++PX4NzF68/Ez/31lN6Y5dvXm8fixeOd2cHXn5rJ6ILa7934ldiZmev5z93M9N/m7pvZ1OzU7unKmdTY4sj/3NWa+fjEmIbg2Z3fn+r42ePv5f7Vztj8yYbPy/XAn8Gay5+Uz8HPguzv9MXH3t7J4efg2eHp/5nD/Njr956Z18fv6unX9cOazMLAzuzB6sD+mPv8msjU6cDPy9jp68bbx96bmZXo6OzH99z//srbhtXo/tmc+MvH79jPz8ub4d/M/pzd6eHa/v7E7vv03eXq4JXpmM/l9cD/m8f4y8yfldmYz+Ddm+n36/fZ4J7u3sT7w8rHxNzi5v/CwPTG7MXI5M7k/euU4+LbxOvb6Jr63u/Y7vz/nPjVwP7n+MnEws/izsPklMrJzsvpn9vE39/54dj+3P7jzIab2Pf34uiY5tXfleDO/Oea7OGG5+ednPXK+efA4t3M+t/P3fic28/a19+G9Oz/x/ifwdvfwd3r4MXXlc7C3cvO6tTZnZ3GwfvO/ZXs9/7b3eHInd/ixObawODm6Jjuw8WYmeX54u/d+uLpw5/i6ZrM2MTflfTcxMfG35vMmfrqyJz73vjP6sbvzt7+gv3Fmcr84M6V5eTU4/jamtT+4p3e18GY9+rh2NflwNfomOfixt6fnOHZ6Of09dnp+sLC/5vIxuKV4sDnwZnl353s+NTd35vaycTc5sj43eqV98vFmM7+w++d+Z7b++Pq4fvPwtvF3cLfzt7U4YLoguj++d3L2dzB3cHl2OPq44LK4c6b7/+f2ejllcff/urMzvvk3PXG/vzimsnq3c/O+Pf72pXFmILZ7tTVmJuc1MnL49/d/vz5+/v+wf3sw+vn5M7m/ZuC4fr77/qZ3uf5zsDr49TM7uP7wMb1xt7H6ZubwZ3Zmdj74cqdlMn4//SCycbknfjb2J7km+6fwN7F3Ofl5uv8m97vnpj35Zyd/dnrxt/hwe73mZ/HxMXp68jjlZWVyc7MzuHaguvd+vfo3Mblz+Tf/OX5y8P+7uzUhp2Z6N3f2c7k5NqanJ7sxMXnzMTu3/mUn8LK+5WC9cbJ4OSV/Jr9zs/76fzPxJ/F6+CV/Jn43Nzq3OD5ysuZ+u/v4tyG3OvH/sLJ5N3L4//62t+V4uLhntXfwMns5tXAyPz+ytjGlJT/mp/KyvTZ4ufq1PXu/9Wa9d/64e/d3Nf04/7LnMmc2MnYz97Zz//E//+CwMf9lOPgyd3Z2cXDxPyd45XZnM7U6Nva//v0/8CYy9jjypjV1Jz5yNvE68/cwv3X6sf39d354P6Y2MXnmtzL/e7umPXl4t37+/nm+ZnHnuSVwtvDydnn+pr8n9Thyef+6v7f2/vj+ZzZ9+Lohuvp1/T85v/Umejv7pmCyO/Pw8PB+p3CwMPGzMLLxMbJ2Pfhw+Hg+d333ZuG293Kwt2axfvV78jK+vfe6ZvJ4/mZydSexP3B4eH5nPyCmJ3k54Lo9OLFy5vF5v3sycnZ7/rY/9/V3/jqgub95ejA5fzs3MKVmpqbn5Tk59Tu48bm1P/m9dXUz8Ofm5mc6/rlwNeV6u7VmOibnMee6+7X99zP+u+V/enA6vWGx8ubm5rdyZr54MPs9+fmzujO4ufk19SGwtfcwfnowpqUx8qV1ZudxOKd2tvn9JT9+sb/+//4mcPJxIL95dnc5fX4zs6G5+rV6PWY7ILU5+yay4L1/8Df3fjIwZWf6vv+6ur0nviY9eyd6dj59f7A9PnYxMDklcbB++Dfldv0htWd7+DU/p/inN6c3ZvL4/TCwOjP7Jr83OTq+/vr+PjX9MbH5OrgypT8/5vKlNXc/ZXs/fX++sjI/ILf5+X94MbslO/D38rMnYLp/pye3NTc3Oz84uDm+8/jyNfq48vMhpzGx+yYm9zE4Mvs95j3hvre6Ojl75jl9Z/Zypr02sj05fni2J/HnfTs55yU3/3qn+D3nN/fncjHmvWf29n3nNT9/53dm8DC3Z+ZwueY5MeC7tXqxMnr2Obb3Z/UmcTA5cvE9e/khvSd5ZyU3Of+6cPoneLf/5TdxdrEnv3++f/H1+jI79Wc5fjlmOWC+MzD2vvo4/va1/zU7N/HweTd1ZTu4tjG6fqV4N7G4cWZw/fqlP/c5Mzs1MrZ6JXblez7yOHg2fvPyc/14p2U3tj7+//54ODj5/n+wODDn/TpmfqGwpz0+p+C6NSZ2+zZ3p7l/p2c1N3l1MH75OTi55j45NXa2+r52sbImZTv1Jz+yd+e6ZTAyvma/unmhs7pxfTH7JT+4obA7p2exeXswN3Bx8/939fs/ZWchsjAxt7V4efk4Nrf/cnA5Mn+zp+e+Mnf/eD/zsmVn+/Z6cmfnubE3Z/9yfThz/j+/8r9/vT3m8vH79Tb6MfL3+Tn79eYx+SCxZiYnPXqleHpyNnbnPjj/cvPyJTq95yC+PnF1efv+PSCmuL4zsD93N3a2prKzMX4wc/1/Jzo+/7+6Nzk9enV/sea2piV24Ls5s7ayfr32cfV5N3hxc/M3NTPmf7Dw8LnnezG58Xp2tj8y9v+4YbUy//FndXU5J2U2prqw+Di+PzU38/8zPvv19mG5sOV/Pre5MmGnPvp1dSYzuDXwczm4NiU/eGY/cbV5PrGw87//8rJ/tfl6uP92fnm2cXe+eGfwpvP7pXY3fj05ZnD5Zmb94Lo5drB3dyGxvqbmufGwcHC4u/d1//emODe/e7Y+uPi1ZjXwv+d+ILq4tXP+/n/msj+zt/EmtTX/Pnh1M/c6YbL39/49Pfi5sv6mZTn5J/Ewuz15O/5w8LOmsb3z8Xf6vjVz+yemNWc5NTsnYbl4cfu3MHjmN71w/7i1N6f+ufVhsjf4ZXizPma5dmf59Ts5dzA4NX9wunU9ZXFw5ub+OHX/ufoyt3B+OT7x+7lnNebw/j65pj1m+7v9OSa2/jh6NyV5t3V5ezq4PSC6f7c/5/g68PJ2czuwsr42dvZ2+SG6uzg+tqY1ZzszP/MwM79+p2U1ePOmsXOm8z6+OXUmMSd7Or9mtvi4Mv57P2cndnPht2fxJ7P+fvJ/NfZ/tfexeXo1eT17+z3/5vp28eene/Cw9yayf3l+J+G+P/X3N37xPzpw/3XnObYnJ3YlJ7F/u6Z4+zU5p7o6vrg78rO9JrMlOCZ3Pfb6YLdmMXn4crj/M7az5vA2+jH2Ojs5NrZ1cD3n5+C2eTC9N7Dyfvl+J7E1Zzj6/nU3eXn5Pz/1cPs4urv1cP6wJzhzuPb+uWa/f3gw+rqzMzI/OWZ/9SUy/zsycnkwd6e9cjfy+jZ4pXOyffqwOzFy/3o7OKf/5yG2MKUgp7ryd/X75jg2v7D3dXXldzh/dXL4JT53d6UncXamt/L3/jC+PXKw/fs5N7iguHbnsz87sPu3d/3m8qdn+ac3+nX3urI+sjH38/D1d7fnJT0lcDOmYbozsWC9f7d9NzFmsOZwILd6efLxdzlwO/9/cbK/emC7O719eadmtnc4cnMncLkmsnG5+Xa3ILA6OjomJiU/fiYnOyfw8nCz+X11/vr//n++euZhuzr7uz7mMrD35ybzPjYmd3m/e7+zOaG1Mqa/tf8mJia35zjy+rhndT51OLY9d6e5MLi9dTG48vEmM6YzMTqnp3gxt/918jOysP99Ob9m5vE+uaC9Z7M7MXZ2dTC9+eb4vzvmcHlnsGZ2Pfuw8LIy/vL9fz+lZ6czJrO+Oufx93p5+v5xeze+J7L6vmflNfD+cX+mpve3p3lwPnU+Z2dyoKZz//B2Mve/4La7vrfn5jc+sCV/MjA+Nf9++bc48bG+ub85urZzOyc3cGe1e/P4cfg2MXC2c/8nJ6cmsLkyOT+/JyGnN2Y3Z3sxt2d6N7h3uDgxdT9xZTemNr/3NzI2/355djbzpr13OT44+Xqlcnr1e/DydXF3e7iytWf6sGUxZvM7Jv818/omOOU9+Ge7Ozv4pWe25vu29np5e73ydXFxMfA3dTK1czC5czJ+/vOxsPl4f/l1ej1xdvB4MDgzuPcyuWY5fnF2YLM18L1w8fE4f/k/cT0/cb/hpjly/7BmcPh2s/fyP3iyO7FxPX9nZ2U1f3p1+f0zujc49TCyMXHydfi5eL+wOXm+pngnOzI/8X+/cv5w9niyv6f+pv+mvvY6PfChuTO9Zroy4bdgp2dw+SC7Jvb2tye7vzO4ODKgv34wJmeyJj7lffE3Nzdw8Tn75Xe5uv1wZ2bzNfA6PTF4fTOm9z0zv774eya7J3f2+OU4uvL/uj43JWf1MLf+ObD+ZSZzuHP+N/Y6tf7xOLCxJmeyODplNrOxN2GyMLIm9zc4pz63OadnfeZ+sb579Wc+v3blPr9lMnhlMfb6/nM9caVweSY6Mba9fuVlP+e7+X5+PqZ+8bZyfrUnPif4uL8mNriyuX06Zjp+cDPm/vkydqd7/2C3Ovp9/jcw5vMxp/95ZjG5OfOw53c9ILa79f0lcKe/p+cmp3O+8/l/9fb+df5wMPExvvu/JXK7Of89ILM2vzOyIbC3Zjl75jox+TX1Jz09cXZ2+Kc+v7qnZ+fm9XX4//8nJWc9/jg3PeV2Pzu4Nr+58fA/u7H5v+Gm5id+cbb6+vO5vnMwePvzprOlOn+1fjU+97r9/rFwp3u/OXXyObvxu/vhobs1ODI5JXi78bH6uWf/P/D7p3n75zE3N7M1O/dw57F/J+agsyemufMncTd3/jMyOOb5vvLxODe5/nm1OL+/4bez5Tf4uzq1OL64+/Fz/f55N7+1NqGzNrhyPqazunv/9XO18PG/djD29Sc5+Dcld7P/v/4+92ehtje/unmnO7C6/TKmZzGzMb++OP+xOr/9Pflx/jpxM7k/uz+7MjbnOX9npzVwMfI6vfC9/vm/uT+3+bIwuLc9erD6oLY7+j73Pzd4vTHzMDH6J2b/+Ph6+7q4uLi/Mbm29j+7Mj63Zz798yb7sPM3fidnP/swpnAxt2bxefswpT+7M7HlePpyfSY6Jja4IbYwt3m/On4yM7O7+vhxOnqn9zK3fjb/MbO+PjU3tTfm+Lvw+SG9JuC+f/s1PvM+cOa4tXV58X+yuXo5+LL/NzI/4b6ypzFxv7mlfz+/uLc5tzYzt7O6ZrYxNnLy9zIn+LXneHn4/ro6OSf4N3u+dSZ28neyeLam4afw97cmcOb5Ob62/ef/v/498r649mG94LE5eDAm8bg7/nE3Pj9y/nFlZXC7PWG+/n14+vl6f7d2svu1cXHmfz5nobI4sD/1J3j7NTO6fr198Dn98fX4t3u2uDZ5sfO55ndx5X9hujLm8P9mczXm9Tc9M7myuT44efJ+vv/65qV2ff0lZXIw+H6+ZXhzsfD5cv62MXXzJ37/5Xj99XU/ZnMhpvp9frm4Nn53obi/tnXgun1+OTmx/z/ne7ezsHqycvjm+nd3+eG6PSc3OP/1Nnl5IacxunknJXi9JzB4tjYyvXHncvm7Mn35uPH5OrJzMbo5cHf3+v44sWY3N/pneSc4+T++f/7wpvmzNXVmIbA3pWc1O7g5cLJ+erc3f7Dm9nkwsr/lJjomILHnJzo5OLIy8v4nurKx5r5+uLc7Or4zJub/Pn+/P7u/ur/xs7J7uP34M/u5N7a2uLC/d/f+er/xsnJ/Obuw+Li9ejglN6e7+vj5N77z4bClOX5msL91JrshsPgzPTm+vrHwefc5vfKmeno4Pji/N399ZvJgtedwfrq7sHc95/dm8T94N/swODB3un93cf59//a6sH/+Mfkx//vxcrIwOCU2/X79Pj4wJ3i5/+c1fzc3JmVmcmUxM+e2+Kdm9zjm/TX++PsxsrM/sbJ1crp/ePCxMvY2Z3kmuX5mMnZwJ/b1efdn57n2djI7srb6N7Hy8zkhuXKxd/l19Tp34Ls4OLPwO/V6caf/8OUmvvj/9fm65n+++XvyujK9OrpnZ3Vz8ye+c7h6eDfn4bJwN3X5N/5nYbLxcvF/eDL/cHU/fSbzpnJ49zMyenc6f/8lZnJ4OH83s/h2dXd2+XXyez+mvrq3cHf3eb63cXoyf7d4PXrnZn1+Jna2v3b1P3d3f/f5v+byP+Z3fvam978/9+c78ia6/nPxt3n2Yb4zNTF+v/33NzDxvnF4MSZ6uedlOLF6cjb5IL915jYz8rD3+rA6uDU4pjklO/V5eWYzIbG1/7q4PzB29zoxMTFwOSUxMDl2eT36dz5n8T5msvA693o78/q3cz42+jb4PTX3+adncXOzuybw/jX/ezK6enDntXd4NXm7oaf5PzkzOre7ubEwObl+PTCy9/Cx+DVyPzZw+SazNfl7Ora+ded7Jrm5/rexej43Pzuz/zj6PnIwNvAxPTp/93M+OjJ6cLIwe/4++/GzObC+/jp3tj9+cPc3Z/8+sTK7szG1ev55sXd6OPk1Mif3ePh7+r62p3M6JTOxszA4f7j6sL4mPTHwcaUlM/81c7gypnemZvO2J/f6pjp9/jjwv/n4fvu5tXs3OTI6JTg7JTj/5/H4sfj1cTi69rvx5yd/ebMxeP+wNrexMbOzs+f+/jE2s/32OObyN/65sDGy9T45+nOy9XO9JSU4fXEzMvinvfh5Nfo98KZ+uXp1Jvc/ZTJ/9/imsvM6Ozi7url/fXP1evlgtn7+Mic5+zvgp3h3ZTEnZncz9qZ4fj9nMjVx/z5+Jma4PTOwuHj/OvnlOvLxOv0wp73gtrs/9/56YbK4sTYnvj+/oad5v7k38Kd1MXB9Pfv5dSdyZ7n2fTK/fuf2eL1+5vOy9f1guzogun64s/anJv09PiVnMjF3fn64JvA9frZ7/rD/uiewOLcw/ri5MjY/cPfws70nJzf5szIxsCVwNzEzOr5xfuG69jb7trv74bC5J3d4/Tlx8rpw93f/fX1nuzbycn0mf/H5PSC/JvF+uL/2+vn5+vk5cTGzOPFnffpyseV48nB3+bd9Nvm6NXm9PT05O+Y4O7p15uU14biwp7u2pvg6ZXV35nB1YbU6ZXH3Mz1wcKGncb/5OH4w+Ta/uvU/Z/7+5XB+sD44sLL5+z46+v5wuLb58iG2dyGmef7+J3czuDa95iC4+z3yvzglMjLy5+Yztv12cL65ZT79Mv59Z7q3f2exZTJ6OXo9dTG3ebf5Ybk3uDamfz8+cPqht7Mhu/XnZyUwuLm9Oaa+sT6+ob/5pvc2uj4xdr76eyC6Zvl/9je2ZzAxvjUy8KG4P6Y2u/r5tTv3snI9f2V2fzjyv//1JrE7tTf5Pvr4+TLnPTv4sj19JTL1erD/sGfmM7Pxfmc+9Xd3Mj6+uLB7JXazu+Zxu/95N79/IbC15WUz8/vmODb9M/45++a/9fs4sqe1d3e4MHEmuaf/un4w+DsmtmV+57I3P7H3cf5/8DvzM75y+qax8TJnPnn7JvD6vnKw9mfnN/Omt35++jVxcLM/NXV4eWYzs/+xuvB//+d7OXk5cHX/f3/w9Xj+/qe5+X8nd7/5cadlf7r6+r+9ebp/eGc1crM75/uxZnJ2viU4/rpxfuY+8XG74L34crK953DwOqewN3C1Jr77O78xsDK5ZXMwJ3s+ebr5MD7/pvm+J/K7szMxJ6YyuPX5+f9nJzB65nY4Zyc5Njg4fz74N753PvJ9fTg/fmZxP2bzIbZlffI+OHHmob7guXd3e+c5+nCz/vD7sP04pzewOTX6eWZm8bV/uTm/vrg5eXr2pTJzNXalc/bw97OzJni4uvU3dfU4tzKwtnc3OLklMKV5t3b6p3c6/7uyMWb5frclMno3ZnLlNTXx5rF6eme75jlhsDC4d3a2dz/z97r7v3h/97A/cL9xcHX2sXK4sL9y/jAyMXL1NvZ4OTh2uXB1cmc/cLL/JvV/tXr28TuwcrL/MzLlNya+NzcwOXXw+b/5Nra2uHslfyU7u/f+fTnysTe/9yf/8/i2JqY2Mqf/8bl3dXL+9nn5/3u6O7uwMz77uLomJyUlMTB4NrH+uPA9MPs7OXgm9mbyp/3/52c+pjB+P6dmPXk2p7u/M6U7uP32Pv52Z/V1Mad2enl+PnfnZnHw8Wc3f+d4cz+yuuY1MHg1/mG5MnDwt6VnZycxtTe5OyemJSc4Jn838/ZzN7649336Puf7oLp65yYgtXolcrv3O/4mszYm9yVlZ3l6+rb+5z04P2Ym8P1gs7Z9fv5/v/KzuzU/Ozpguzom8z15dzm3Ovb5uCdxfXlnv7V2v+V2ebe+8na48bn9Pf+3fzrz8qd29Xc4Yb1w+73ldTE+d7C7+Tq2czI++mb1Z3DxcbM4cXGxvzB78X7+8rO7MnY9eH4//r74sSYhsjbyvr879r5x+LZ2+D7n9T47PSUzsnp3+fi2N363MLeyOOZ7Ofv2+WdzsXp7N3V78rOx+X45fnjzOaGmJz85v353+bEyuadxe/4x8PUlMTLz/ybnfjB+5jn3MLoytzs34b69PXn1OL85OTq/8P53/7a1NSd1cfEx/ru+f3a38r09Zvplcnu2OjqnOHa2sbA68ac3P/l5sLE5Mfv/8j17Pzahv/v5ZTJycz06+bJwPvswvvUzuzO153XlMuU4/7k2pXGmcTg4enBxsjUysvI9IbdlOPO1Nfq9JXh7P/G3NyZlP31mMaVxZrp/+jcncLc3OTO7+vp+uH9leGa3ePJ2cWems+a7v/c+5vq3MXJmcCG4uv19cT7ytvO5pnh5eX3+pjM3cD43+Pa1PeZ2OP8nuvH38bM2cvM+ZzA1+PGnuaC2f7vwd/k3eTm9JX17Pnilc/n5cfY/Pnk+dSa5Pnc3J7Hld7h6vnHyvjhxpXYytXfm+PF9Pr8wuj6wsDb4oLZ65/k+9zK5tef//XV4/3m4svB1Pz5yPrXlP/UnJzG3cTMzt3H6eOGnN/Glc/C1+ae4NzI1dfcz/7Bw/zm3drvn+LAx8zo3Of+/+zu7MbGysTvy5/u++ram5mU/cv4wMPC9+/Xmc6Gn8Dmx//i5ZTL5dXGztWbx/ib/uLrzP76wsTdwMPGx/XE6P7pmcP9wuP12Zn4ncbP+/Tmz9qU6+Pc3uTJmdjvwp/MwcXH58Pa4N7/1PX9lZTvm+bYw93q5PjFwfSY5sPb3PfL5sTM29yfw8DF6+DsyOXK4s7HlciGwv/Hxej3z5mVyN2C2u/j9MzIwPXB1+f6n9jUztnhztvX6svA5cT17vjA2tTFxtmay93uwJWY9Pr899rOx9uVlPnc/p7O+Nvj/vnH5OWUyenJwPudm/v4ydj35Ons1+vEncfO5/X93cPfldni49XBx8KZwObH4ezohtrV3/T09Zz4nuHdyPjPx+Kf3uKY49nZmMLi3OL6zuaUn92f+s/F1cH84vrF6MHg2uLu2OPlzJ/+zM7F2trk5Jjo6fWc29no2f6Yxsbnmf+bm93A5/z92J385MLO9Juc1MTv7MCd1eKdwu7H4vnf3ZnFgoLAn97s5YLsxfWCguzr393G3oae3MDmmuju45/F+M7+3u+cgobDy/6C2u7k1JXqlOHH6unDxf7k94LU4cLl6/f7+NnF1Pjf3snfne/Kn/fB5efL6cT7xMH7x9T+2Oubn5zh+OPaytyC4ZmC58792pjVw5ubw/XDzsnV2OTgy8Duw8r9guzswsfH/df9+Jvl7Pf94eLH49yfhpz1/P31+/v82ef57+7U4NT34crJ+tXU2tjI+vmc59rgm9XX+cbU3ef09+fCz8P51eD3nO7D7u7F79ns6u/V5ebGx//f5Ov04PjPwtrvm+Wf4sfbhp3++Yb35/X6huL+ztye7pX17sSV+ufs7tTG6PTlwMaV257/wufawv/X9eXh+t35nefqwcH+4MLlypjL4d3P4crGlZnK9Pv43oLAzvn85N2Y28be+viV1dqZ9cXVn5nY3eLdzsWfgsjm1NzczMTdhtTnmNr66/z4/9vhmdXGyu/779Td4uDKxs794Jv7huyC28vE4/SZ9eXCy9/fwJz5/v37ytv7+p/Kgv/X+/vj+tTA//TamMT3++SGmur+4uTl3P3g1Z2b3MjAxerey+ji3OWbzIaZxZ7U/cDjzufozsfi3vTX3+Tk/fzH+vzjyezfweXM/8L49ZSdy/n12vXl/8T939/f5+rU5enp5dnf+cOfnJz5//7M6P+Z3cL0z9vu58z32Zjn6/rg1NXU+Nfd1crLyef3zuib2PqCnejB3Z/D4+nj5dXd+Pvp5vvPwvzb5Mfl1+T9mczc39rn2fjBn56Z3u7KyPXr+er6+8T92MLl9f2Gw5ycm+Ge2febx87g7MzGx//nwc7Y9Mjk7+X8yun915jp4tvd9f/E9P6c5uT8wp/mxPmY+Meb4Z30+/7+5vnc+cvJ5cOG6saZmtf7nszMwMrGwcDA1dr578T94fjm79re7u7dmPfU/fXCyebYgtruw8TC4cfv5ezF/92Z9JvGguvG3Mjo78jLy8LL1ZzJ+5ifmZr16sHdwubIw93Lypn35JmY4uCV/NfXmMbDw5qb+8Cf2eH5msLryc7M+5jdyOv0m/jg3Znk2uKC/dvD/d7j5ZnDyt/gn9To/tns++qY59Tr1Pma+p6Ulfv52Oni38+b2eLc3oL41fvrmuGcyfX4+/fl6fjomNzk2Jvbhp3alPz515TegvX/69/r+53j/fyc4J38lcTY3cbc5Ofrm+jlxv+V2trix+qayd/7nPXL38H4n8jDxsH+x8Xowfz45f+Gw+7Y4t3mx8TVm+yb3sfIn5zc+seV4MnF9e7KxMno3+H8xprC6uf51+7clffs/fnn7+fVnOfnlMnL4pX+xuvZ/djd9cDmxuXL/J79mJmG6PfVzsrZ4ZrE9e/ImO+enePpmpyZ1fmU6c/A6/Xi9+SVxdfV4cbOx8Pfhsjd15rOxNz1+9fu++SCyZj3hsjHlOX+7Njs/8P/n8Pd/NzHwceYm9TX39WfxPnD5cCY/+fr6e71+8/JxsbCmPSZ25ra3Mjo5cbgm5mc2Jz33MDAmZnBmffK2P7gycn66ubJ4PfVw/XM6u/+4vrvx/vkwMHn1MSZ1OHM3pnc6p2d4/f/nsziwdyZ9cf+z+bc1eXawdie/fnfz5v63N3g7ufA+MfY7vz/hurD4Zrk5Zjg3f2dnNrc6N3mz+H519r83OLdxsbugtfiw5/rlOSYxP/7+96dxJv6wdXh9+rr4pqclPnr6PjAw9zd+pnB7/zrn5vG6d79y/zV3OLfwdzb4ePqnf7r/JnM+8joxvfay8Wbw8PH38ff3cDY6pjJ2fid4eKczubHxer85Ojgw/me5dqCw9zP98DB35rL5fv7++WUw8z8zvj04c7/5uXA7sv8mdXGzPf5nv6fzsDGnfrM7uLY4oL44Yab3ZXL6J7E2+fP6/3hy+flldvo4MzHmceez+X8yNjKyJjm65v6987c/9fknM7r//+Ym+n+/ZnHnfzdm+fM3cGZxPec+OyU4sXnguXqxuX165nGwOuVnubv4czB6cPu+/r/yPn/+NrPxpXC4MD9/8jKguXv4tjZ78zm2Njd3feb9+zaxOSZwdfKw+LIw9+dnNnl/5zZnf7d3+zU4PTo+8P42Ov96Z3s+MmV6eXkydnjgsXUxPn6n934+dr8xfr4/uPn5NyZm5XVxpvihsD6m8zC/s7fzsz6gs7a6eHU2svJ7v7p/MSe6sbp2cXj5N/73vnd59Xh2uzfysrKguuG6sDI6uf0zNzg5cXE7OrI7N75lPmf5dfn4tnfyfj62dyZ3+HI/ODlxef+w8b968fdlNXu+uX9mMz0lNWf3NqdyfXsncn9+PXJnsTX4+rnxezG+ZT82+ja9JTi2+7b4Zydyeb05+DX/v7Z7v752sWC5v7B6ubd5OLXlZ3f7Njm49zU+uri5P3k5+ra7MDg45vpnP3U5fX57+/3zObXhvX92Nz+3MrM+8TkzOLu4/Xc98XHwPjH1O7vm9if65r3msyYn8DB2/j73Prc3dybwN3i58TgnZTm3cP86Jns+vfe3uL1mvzsz8HD5J3Pn9/Zn8XZ2uvU2MnqweP/zv7c/tWZ+eHHw8XAhpX84t2alYLL+t3G4sfh3/+fnsfenZrUyPyC/cXp2PrG9fvo5t35xMzI/N+bw9jK+ZnB7sfG2/vfxsX+/P3+n5jo7v7g7vTUhvqYmezl68rK6MrJlcz1wcXKw8n/+53a/M795vndxsuG2IbA4c7P+JT36/3I3d2dwNybxN/axv3u/Or49+Hjw97vlebKzPvhmvj74eeU3MD73cOZwf/4+d7gme7fw52a6fqZ/sHY+/Sf/OLnmcP4lfTfw5TBwczHw/qCmsDnlcHGwp/v/eXK9JvH2d/F6fT6+cDq6ezlxvziwpzE18D7n+zGxcHE/9XK3+fH/Zjl/9yZnv7F3uvb/tzcwcaV2cCZ6/rj4MbD6s7Lwd/cxNTB5frc6+zim+b4xPX6w9/r6ffsxeLbwdrZlcmY3dz96/rVxfTV1MDv2OyV+fTs6vmcnZWd2en+nej9wPvom/za3P2a1P+C2u7dnPvqms/a2Z/b6NnJ7+qV6M7E3MLH9MrDxuD34v3G4+mbm93Y+9XO/pzZ/+P445/g3/fshvyay/n6+ILfgvji2Mbnn9zAnOH61JnDyYad5/iZ3sXF1dqa4pz4n53Zm5rCzMme9Zuf1ZrB3Pfc6dTPxe/n/4b8+cPmxcec5P3c4+fH+dnky+GZ++6V/enU6tnb5Ozi6s7GmdfUnNv51f/A/OHa95nFnpzA3djPy8CcxtzZ+JjOmf754J3ZlPf4yf75mdXq/ej+yPfiy/X5mvqc2efr2ffMxvnVnOnq6/TY6+fv1e/E2OnU/f3Bnp3BnPvjmM/39cTs/fniwsTc+eT/x8OdnNT5w57g4p+dxeP+wviYzvSa4df/wZTC7Pvc5N7fz9nGwtf/nZzL/tni3P7/xdvmzPnE+OjHwOPr99ra/NXm7MTHnercndnZ1d+a9+bq3feYzM6YmJni+8+Yx8LJ4uqeydrX9eLJzOrcyvuY+ung5/ji7M7p4u7Y2cXF+uP+38T43s/i2sKfmeiGnsX+5Z3BxODY3eTM7J/75drnx9nP45ic5ub09Pvs3Z6GldX91eD9/Iafwd/V7M/HnsHOn/3d64KZ653m3uv45Zn09eLu2+TIhsT6hoLa6ZWenvWC7O/k/Yab2MaVgsTm3Zrpxtjm48icgpXs3Nzi1+iGmuOZzsje+/rExoLa6cTY5OvKw93czJv/nOP7/ePuxuL15cHk6vfU/Z/iy+TsldXDnpznnv3I+9jH/MTA+5nk4uzrm8vex8fk1cOUwuz01Z3a4vzqytWc4tjJ3sDZnP3+2fvo5+P45vfv6Yad3MnEy/zDw9SU2ff84tvJ/N3Z5Jri94bL/ebU7OH13uvk1MTn/sDs++D/3PvJwuyZ4NzdnOaYmMrImOXh+e/6nurVnv7JmsX7//78nOXpwcLDmcPoxfvq+/vp5uzgy57L+OnG4tjB19nf9cOf5J3v+sb4/M7b6PvHwcbgnO/n5eWYwfrLnMz+xtzo4MfOyurq+/jn2ujg+Z7kms7dlZzE2cH6ncH5/Pvm3/nVyuXu6MH1guzrx+zHmcT6+JXk5eCY7/35xv/d+ZiGn97l6s6V4sLKx/r9+8rdyOH4z8n52v7b4OXM95/q7N3uyu/49PTn5dXLy5vHwdSd45zB3fXJ+/vDxvf46uvv5+T1mMjA3uzKlJTJ7NzP/9T9ysLP3umU4+WU2J/F3eLq38j95O/UytXD55T5wsnM3Pj76/zc4Nr7yPf3gp777NT5lOzpwpjZ1OXI4pr33ZrL3pvG3MPEwvTqw8zi7NzDwdrfnMj/18rLw5rp+sHa3ejZ55rg1eDd5tuV/ODU/4b9+sPq6ujCxdnv7p7s+djs2P7075zB6eLM3dfkyvnp5cT9/Mv99ef35v7Dz+fHlZnHw8be/OPo5Oaf2dzMm/7U9cbg2f752uHkm8ri38fC38jC/fmV4+7M3MD0/s79/fjdwen615yV3uae48nC7sLimceexOnC7sidysji9OKbxuua69vq2N6c+ePn/NqdlP2YxvXBgtyZyunH4sj3m5TZ/szb1eqe4efahvX67uHlmtyUy8OazOn4lMLJwsbc5/fk9OSf9cadncr5xJiU3pTJzsybnv351YLM6uzM55Xf6tri+/SUlejMmd2C65+f/djk6snf+p6Vwtv54pnKnZ7/5tTv2tnoxN2eycib3uDmn8LH3MD9/5j0xdXflcPq6uyG2NnM+cmfmOb/hubB2/vayuX3+9z15seb6MP8+8ba/9eGyNnj99mfyMDUzNz6/sjO7+rJwP7fzOHF39vczIbg4tnpmcLP2t3B9+fhxev75oL4+drmy9fs752c18jgzuvXn+nZmszJn975/8vC4sOG19r72eP91eva4Jnh/979/MrOwJrM3YLlz/XV75zv+ILg393Z3+bc+9fjzpWVmdmC3M6f/u7d9/v+2eae19fXxNea+9jM1dT57Nn7xOTD2ebF9eWcm8zDnML/3Z3Y2ev1nOn4y+uC29z4nP75lergyPTv14aax8Ds4vTX3MKd5OfanpmbmtXrmfXp1f7gx+nC++LphuSd75zqnd/M6MmG2/jd4tTCyOvC2Jvs+tj1yvvj1fv5zvTUwObV6cbLlOLJ6tzq1frU3fz+6tvY4NWbztyYyuCCmM7M3e6dz8fb2dz/+MLfx+TezJTozu+c1ZXH3Z3egsSczpnI6uKYn9zD3Pvl5Nnv5PSfguyY5ZXZ693+nNzGyOj7xPf4ztT03suC99/PwuTr9/n+/pib6szIzPn9nZnH38Hh6d6bw8Pr293jwtn1+ZmZmNXvz5/7wsL/nMbh4uvU4JXe7Jj9/Z2c6p+cmcfa9cH369nZw9zAyOXlwOHh+NXVxveb5dvGyIbHyc/J34LIzPT44OTCz/TGw+Tb6vrc59T9/OjF+PWV6pzrztTanMzC5cnv6c7Ym4bm3ev03+Kb+OCflcmZ4fmd2dn6np/d/t6dnfzV1ebKmOTf7M7B9973mf+ahsDfxNnq1+bYwsfpnP3p+efU2url1fSUxcLZ3uXM++vZhsbpxOHg18PH9Nie6NX0lPr0w9ye25+b6erAnd7+4On+7vfD/pWY+Pf/wt3q/OjYx9n159fF9PX32d3/6vvF5ILo2+nGw92agv37zMji6tXmx5Tu+vrK2e/r+ficlMiZx//bxefg+Ongnv3dx8Dj9cWfmJvf9Yad59iegvSfz/TZyObvzJ/058731eiVw+z9x5XY4/75ypTKn8DY6eLn4duV7Mn995yY++XZ6N78+J/FwMSa7MbsldyexMCUxJ/I+urK3P393d3k3MTq+NX5/9T/mff67+LI29fshsDE3PrI6sDDwd/myMPoz/7Ly+b37PSC4d3D+PqZhuDe2cv77snZ3vj+/dfv1/vizseV4/f11fnd3MHB/sjancbo5OL+5MSay9fi29+G6pTk4ODM98/338ni/+Td+dXK+vXA9+/m+MKfldnM/PnE3czA5sDdm9T9x+bX1Ov45NfDwZyCnZ3LnsnPxt3dm8nMzP3F/Nrc/tfowcPP6v75w93XmPSU2cnP65nBmunfwtzIxtj76pzkxubB9Ibu/9XH59TI9++am8jM/pXP49jj3sHfzM7V1+fum+admv7h5Pj3x8r3+ILK4On52eLjwvr82ePa5pjoyZ//x/7+3Jj3z//+wcnMnZzr2+Ls5cWcz/f3nv7q3d2e+uDe3emZlPnU7OXfnOLL+fXP1fjfw9jr+eDB4sPp/vjCx+aU78Hs4PfklMj8hsjA3/eYgpTCxtyYm9Xp7tze3NzpwcjMw+nL1JzUlfzmycvZ4Z+bwN3ox/rex+jGxtTHmcTiyOz9/On75Zz8+/3sxszI6oLUxcbb9+v625TP//jm+N7Gx8XI6MbM+JSC+9n3//v4ydjExPrn/9rX7viV1NXvmPSU7O7939ye5N/v4pzZwMXdzMTi6vf8nfjgxfXE7uDiw+j9z9jj+PvIwN/3mt/glNTcx/v51d701Jiby+7+4OmfnPnHxpXC4Jrp+8zD+M/C1cDj3Pjan+jd3/v629np296byP6V+sDM3Nzk68TIw/Tv3evPmfqY9+fVnOrA7pj65sTb2dj+wdza19WY6dz0npn+6cfG/P+VlPvl//vB/f7eguv71//vwp/p4e6Y5ejO5e7D2cfi4/37xpX/m8nkwszuwNnO4+Dc1fToxsXU/pn1xuzvm8b0htjc9/3r+p6fytSG/P7P9ZyY1fXk+Zr51/TPy+Tcz/Wcldv67PiG1Jj129nU2fvb3Pj73Obr59WYmZjU5trXx+Tlz/7D+53J+eXp7/ic7t7G+JuVzvnrxcXFw+WVlPnhw9j+lJyc1MPY6MH14ev4+eTk3ens/eHUwpvmzszv1ODVz8Di9JzG94b3wd7AncP1wcPMnuz8ysD1587Dhp/GmMOc2c/B5ff47vTnz8Tk7+rd6+b/lML8m8rZ4dXJ2MjYlOCY/533ys7sm/rZ/enM6+/s48zA7tf8yMvum+XGyNyVhobKlczr95Xo9P3r153+xcDDldXA7s7k+Mv9+tnXx/nln8Dk9Jjs3v2bm/T9493J/OvH4Mj0xJnn/t396uLO+vfdn/jpmezi29zJ+vne4tT6huLV1Z773Mn73MDhx9fgw/3pw+rgyeKf3ILZ3uHL99jjyuz+n//HnZz3lOflzuSUwfr+xt3m/vuY55js9/7Cm//BwPTDleDMzpnuneLYm9Xa+9n14eaZxcHF6fSbldz45p3lw/j//vvbmcXmw+nU5+TlmJv0lJTlguzj35rY/f77/4Ke/93I2cyV+//o7OCC6P2Ym/Tjlc6UmfXHguz9zsud6t6a4Zzoyt+Cxv2C6/jO94KV7PzhgpjngpXs687v3Mz3m8jJ55na3cjjytSV/sXFxsjVm5v0yZ+enMybwd2b5/jKwMD+4/n4nOTH5eOG3fvpn+z9+JSU79/7z5vEmJzLn8jA7pX17vrn9Jns7JTJ/puCz8HXwtzM+sLG/uvCwtvbwOL54v3dlMn448v7xcX0zP7JypiUn8uV2ubH3/yfycb64OnM4J2C2u/fxeP11YL32pngwvzL6PvX1+yU152G2MfH1/ru2N/635vKxOHE9P3n7J/41M7m7sKZ78fq/NXi4M7H3cmclc6b+/vd7J/465ubx9nE2evn+dfvypT+6+DM++7jwf7V1O/D5enayubs187Amd6bwPvqnvSYm8r/nc/Z6pr+wf7D7vr648jv/tvo/sjk4P6f7tv95fXnndmVhpnvhtjbxuf8mPzr+YLs7MPq2OzKm/+b3ujchp3Z/p2Y3Ojc5Jj4+P+V/O7e6vjYys/dx8LgmdfDw8LI79/O+fnA/dTAwMHgy+GZ7piZyPX5wcLB//jg/Z/nm9je3Ojdwv/U+N7u/piU6+yYw/nM/8b7+e+a49zPmuzJlfXj4+van8fDzOfs59fo15Xu/sKd+eOb78Hk14bI3cDVydX1w8zJ19zc5sb7mZjM2u7vhuvY69jI+5jl2N3p5ZiYnN/P3MjE3PfK2eX65+af7v7d+Nza5dT99ZvMntzmy+KCmsn+3J7k/vjc7MOe5oKbm53pxt6b1eHe1+br7tz7z+TkwsLJwvXqwtn51+Dl48nM1OjY2dzC/Mzsx8Tm6uf9xM/Z187i15SVxd+C+dX+xtTh4+n97JjM6sn75OXa2P+c7+ru7uDKx8Dj9MTK3ZrH4+X6/Oz9+d6e1ebb+8iY+IbFnJvvnpT33MyCz/jB3JvX4/v/+fud1Nfk4vn84vrnx8H8gt7G38bIxZnO5eLb45Sb2dmen8vJ+sbKxpmbyPXm1fnF/crB5cL/n/TIw5XVwt3k9cXcnOLb6d/qwdzcwp3Y68vb2NT93J7V+e7lzv349fvJ2d7AmJzv39+V25uCz/nZ6/3Y1JSc99jZnuvZxMTdw8H72+aV2t7/lNTj+9Tg6dnD2dzv/tXj/57Awt7CwOv/+dTinf/k5eTGy8nO7JTu4vWYm+LP/p+b+NnF25zUmcbr/Pnr//+Ymf6G+drZ5s7L3sfi75vD/ZrYyuqe5IbumtfCm5jA/ur1ytefzuyVgtrs4Jv+4P7UxZTgm9nn7p77wNzEzp2f3ObLmvv9/cb0+evf9M/M5sad+MLGnNzMxs7Y/dfi796ZmfXi2O+Ym8Gc/ujU5eyc6uTa4sjenuPkwt7a3PvD6vjl4Jicw+r5nZzA4OjHmJvnnePYzPrDzPfDx8XE+JnM+vvY6/zL+Z793uP6/t7AmODl9/zkwMXe3+Pv7MHGm5mcnN3X1dz7/fjJ4+jd38j93tf5nZWV4//q3eXqnfn3meCU4MqV1ZWU7sTp6+fDnpzU9Mac1Jjv+OHl2sfUn9TKnsfY3Zrl+prVxtXFxcPiycz+4cWG/Jr3nODd7uf7ldna7J/g6fXAmM7f+97M1Zjm5sDG5ePKnsDu1Jz79fuc4+/4++SZ6PnExJnOwuDGxsboguH72s/Int333Pzd+PvB68nm++rs5MbGwsP3zuXY6vnE7+Xb3MHf5fr8nfvXxsjI49vmmZzp6+/G38X84IaC1J2an/XO693ZldvD+obZ+v7Amd7Xn5TU9MSC3J3/5Nrfy9qY7M+f/f38xpjKmMn8+8Lj++ng9+idnsvE5fjKht3Cz+P/+ZiZ1cmU25X+2cb7/O7f2ObFx8abyPXkmP/egufK4+j1nsn0guGZmZve1MrHxvSd4eyC9f6Y9MyC9+OV3eLmw9ya/fXc5NrX1dfF7pX0/fecy8DdmuXi3fnP65//4ujDzNra+Jn0mOiU2MbMw8vl3Onq2u+C6fr17vjsnfv4y+Kb4+zBz93r+Mbl1eWYxPn7mpndld/pz5vi+sj718X+guT3muzsztfcytua+fqa6p7n24bqx/r64v7m1J3M+Or0wNTDwMrB3c7l28XA5pialerfm8OV4ePb1J2c+pzZlf/hgszlmfnqxcPdndzI+c7e3M7v1dSaxd7H+/6a3oLenM/Dwpvm/tmf38vP+djV+/jYzMjA4f/79+X4mcTLmtWUyv7L/OX53Pnu6p3G5+PX7vXrw+XD+M/q2szM1f/K9Jibm8b/3u7i2+DJyf7fx9mGlZ3o/MDcz8ni3vnJ5+zF5Ibbwsv0meSd4//E3Z3a+MHVwsrh7+vJlfeU/uvZwMTV/ufAyejPy873m8jA3/vox8b52sX66sjd+8rUgsXKmZ3hx8/E6t3o5NTH6ZyYzOf0y/qf3Nz56MCe6+Tj/+uUhu7IhsLmn//hycvm3fjBmO7m+9jHw56UgvWcm5TOmNvHyevgwf3ZwvX4+NXf+93C6sDsxNrX4NyY1Ov9y4LUnJn/3tfX/97/1/XvmOX94MyU74bpgsTL+p3o5vr+htfb+vqYxdqY5OHixMb059WGn9ji+ezOhpmU6d7g/cP718Tow5T+y+DLwOPLxfrm4cj8wdnI9Jye1fWU49j1zsHn487mxMrfzN3rzsD+9OOVy+/B2Nv94unGyveUlObj9efj/f3n5prL6JrrwPTD5+fn1PnfnOnnmcv6n8TfmN3KnOf7+uKanZ3G4Ov06obo75z97N3LnOnrzvfVw+X99cPqmp/an5uZnMnp+8KbnOvj5J3P5NTB+dXsmf3h2d3H4tnJyObZ3Nz96diYleTp1fXpw/qd5OKe2efjyJvrnJnGmcTOw/XM1/7/3c7kw8H1meSe6eXl9ezi2N//5f3ayuzDnOrJ///qlc7F2s7l3Z2cw8bd+tqZwfTq/8f95+7AnO/6m+nO2d76mZ7I++b+9+Lvn+HHxJjo7ILX6sqU1NnelOvk+MH15saZ6eyV2ejP9fnXnOvP6ubI/MKb5vqZ2J7h2ZTJ6t/D/ILM5t7a3pnanfri6M7U+ZzvnN3VxeHI5/6bw/ye3t/fzJTH9ZiV1MXDlObnwcLf7szq28nI6Pjk/IL5wdzP5eri6M78/ZnMyOHvmcie/t78nOWb49z3nfvK7Nz/w++C39/HyM//zJv6m8Tu2eDG+eHUxuj56crH2uLAy/X+mMfC2pXF5/rZ/OXu29/l78rO2sHs+pnjwNiGneaVzpzi7tXO4Pz/ypXZ/pme3Zjr5PvG4sj64Jvl1+/nzNnF6uzey+j+3Jib6eLYzsTi3sfp7+6C3sbH39362Z3ZxsTK5Ojmw+LUzOn+5+Pl4sz6yZv++Yaa1Mjvx5/X3Iaenvn33+Hr2dzX/t7Hy8zM7+rGwP/e3+jI6O/8y8D82v3dx/XDlf/i/unkw+jp1NfC3c/cwMzC3dfl5MLgnOL84MPc/fyYhvrA2OvbwNjVxsn91Zn3/J7a1M/h/+LU4cDDwcDk+prk3eP164LH9Yb0nc6e1M6a1Nvi/ZXshpvkneDeyePnlNjK++z6md3r2uz9zszkz539guzh9PXGgpXshvqfxszo5v/k9eWb2/TV+srr4MrfgsbDgtrs+//b3obIw8rf98DDwcz94PTsmffF6PqG487K6Mbp4uCUlOXfx/j32Zz7mMnJ4pngz/eG5v3q4uiCyJjZ1ejD7Jj0ncGd2eH9+9TA5sDFyPeG6NnawuDD7JubxvXi1/uc2O7Z+J3V7t7Ky8T49+6YmuiUx5rMx+HXx5r42PzB7+b/+oLa//yfldnhyezAnf/c4Pzq38Xr/tfh7OrvxubH55n/1+Tl2MjDnJ33+ubV+/vMzN2bxeSZwM7gneT9wej34Mvays6V7PfG/eTD7Oyd7P35+tvVyJ/GyJz+7Nza+uPp/MTCwp2Gnff6zMn4xuXA3J/r/Z7E7uLD6ZSe55uU/9Scnt3h5+n45+/h5frOzvnkxcnK2ODG2Pvk6svYmeriwpTJ7Omcm8yG6evIwP/f3Ovu2dXlyv/v5sLCn933xsT3ytfl4v7iw+SZmMie256c58Pr5+Pb7uqenur7mZrI6sfF98H07N/ryujG6JXFw+eYht3Xwsn+lfmV1P7I6MnXnerAyMSfm+Pa2vzE/NT4xtTm6/7dmeLn5fX95OD9z5zlz/rexuf/m8zBxMXF4/v7793b7Nzu4obbwdvd6eb49PqC2u/F3vvj/MzPm8zJlenZ15/U6srbncHL2cjA357ZnejY+Mna9/3m5OL83+DC1cPq4IL99Z+czMDImobk++/7nOTH+5/c68bO5uDs7+/D3ZXBnOef3ficwJ7Z2pzrwdzn+t3+lcPBwdrV+Ofm/djD/Zrfyf3G/Mifw8D+htT76cTu2f7lmv/llf3qlebu/MnE4v3l65vH393fxcjo7svkycz13uzh7/ie2OSez5rO79zkzP7O3J+b2eHd+97s4dz4+Nn45eHinNjl3evEz//Y+Mn7+fvJw9/39ev9+9rO7ujl5enm6dX/xoL15oLnx93g28nh7+DGlP3h6t7e4ejFxsbq+/TImYLfnOrCzpya3eH76OfM2NnE3dr/wcjkmPfbxsKYw/Xi2djBnNid/pzqnuPZ+9/4z+bu5puYmcXEzpTUwteV/NfDlMLD+tnA59z4xp7B49/j/t+U5Ov5mc70nt6cxPjC+obf+szf+4bG7t39zubAmZ6f2ezLycHMmPrv7v/V7Ozk3Mfs//vq6/jp3u+f6sbA2PfM+cv/wPjO4M7B/N7D2dr+7OiChuSb95rF95rf+/fA2MmZhuSVxe/81c7khvXozsvU4sGayePfwub+nPz7+/3n5tn6xtXEw8fBwJnA9/7g3Jnl+PTa/Mvd3+OU5+v54cf+98Hh5/zB2fzk3/zqn5nsw8rPndTUx5iCxPTJ+N35xevm6Oj719nU39vfw93o/pud/93cxZz0yerkmJTa6cf8yML54MWZyeP9wN/Jz+nv+JX15fj/4ZjJ/siG/5Scx5XVhvSd6uPg6ebo+Mnv15SU98Pr9+vh3f6Z1ZTEm+jJhsPJxsjg593Fxvvcw+Se6MyfwMXI3cb65++V+eXs153l293dn/nZ4pnI5NiG4cnZzNTe3sn91/XXmOL+/NXhlfjemoaf7PmG7J3q3Jjbnff/6sbE2ubcwvXow/2ZwsaU/fTDhvrb+OWUwPnMzM/3leL5y+bY/crYyJmcmcHn5dX/nebZlebHnZXV2vr9lebnm5ub3PX8ncr+3MvYgvua6djX/erK1+j6496a/sra4NfD1IbIyeSVm8/d3ujI1Nvr2Jia9Mrc9dybzMfY4MHs9+frmfnj5dXO4v7iw+D0/ded3Z7q78bOx+X/xOncmNua+Pqf3MTp1djfmN/uzMCY++vP+d/I98Xv6PXg/eXV4sjAzubcxf7+y9/c3/jc6tv74eLe3s7Ln9TsyMzl/+zbwN3Dmcr84vr/xuX9153indSfldr3+tvM2Pif3s/uwpif2cyC4ub8xub++tn8+fmYnvzg3YLE+O/YwODshsDYnc74ys7g2Pz/nurElMWfmPX15vz/+JXp/deG597L7tvX4sDMxZXjyZzi152Cm+Lg9PnE1eP41N3v5crL2c75xunl28Ldx++e2N/unuid6obu6vfu9PrK4e7p+cv+6+Kfn9Wawe6U//+c7MzcmcDM+ueG/M/AzvSGwMT72MrozNT/6uT/nMzmyObi+M7ayJ7X5djj4sCe2d367tfexpSZntvZ2MDBx+Xum9/7hszI9cLo79eVlP7j2tTI6+v/5sfUmp7c+sbF1drj//rU/5/Vx8Dg2crJyMDH/+bUxt6d5evf7PXc44Ll+sWVws/CxsD6+tnZ1cz83sz714Ls7PTuyOqUy/mazp7V687hyt702df4gp/ImeCdy+ri69r+5eSU7Nr1/d7Lz/uGncHvz9zI6dea4en5+NvlxP/7yv3p6ebp14ab29qV2sj57MjD+MzC6pnPxJXizP78/c+b187B9Jj1xcvE3eT0weLiguPH38vPy8Tf/8/Owt3m5p/449TD3e6C5evp+/nk/+mb3MXs1Ov99eX85d3f5vTZxc7D4OLJzNSV5sPg9ZrZ5NjBnt37w+PV4+GV1ZjL6dfHneX7nMLE/8KZmffmxMLl6cTv7uCVhsD5nfjOx9f9mJvrntTcnunP4fv49c77wcTCwcKZ6sDO1PzX/pX97uCVwOnhguzunPrqnv3rhtXUnp/f2PvV+sLC1fjV///j5drr2tvBlfrq5enD39XJgvn6hoLZlZ/Xycnn6ffP9cub4sPC3cDX++H475nAwezi+/nE5pnuxsr3mJv6wpv94fjd5PzZ5+/dy8zlmN+Y+8rV+Zr5x/fm68rD/M/8guP0/57b1OH/3/+e/sPA3Pz0+8z6+P6C6PXL4dj5w9vV4MiC9Mz/zN2cxsnK2uH34vv0x8OUyf3Imc/n/p/V6P6Unu7E3cydgt/q3dSYxvTO/JrF7PzvndXDmJv6m8TX/eTFw9335NzY48eUhuyV+v3A4sKG2NnB/dTo1JvG4+TCwufq/N346cTvyJ7a1cPdlMGVnfzf+f6c/OLk1+XL7oLqyOvVlZToxeXa2sHKzpn9/fj6wt3n5MPm3t3v5fjl+J+e4NXU2OLnx9Ts/c6U2fecxPj45e6f3vjg5vqd++LU9Mqc4MbG6/j+4sWG5Mzkn9fO4/v+/sKb4cfF4v+V9+X9+tnVypmazN7b7vvI54LE75TqgpXa4+nCxufk2uLY3Zrg1ebbycqd387//czO9/X7593f69qa5JXO4dn3/ZXsyffmy8TCnu/oxN3F3oLj+obox/3P5d/C1cvJmcjlw8Tr4+H9yMz635/XyPqC2JrH+f+GyfnX5YLs58b6yOf5msrD+/z61NT7+8nG+J352PuGlMXIwMfG+tff3fna4fie6ubin/jf5cX6zNnL1MrVlMGGlcvanN2Yz4bC4cLZ2vvf38H1mNXUxZvX4/TKhsDExpr8mMjdlNfB79TCn/3O5cD/z//OmvnInM/CnOn64dXHmNXb2tj92pzvwZ/FyevcwMrGwszE45zi6pnC19SC6d/f6+Tjw5+Gzu7Z29779eLpx8TF3Z7G/8vfx4Ls653X1M/Dn5zM3PTL9JrX/tf+4ODFxv+e7oKYzsnLw92C5uD+5+/h18TPzM/82dfi+ODd9end4/Tny/rG+IKe/svDx+jXz+LV29777sH7zt/Bz9/P6+Hnwdf718fH6PTvmJXumPTsw5ub5unLyNqU2fXvxtmc5efLm57dlNzI4P/Vx9na3Omd9ZWU++fLz4Ls6Nnaw/fcxNnfm93uzsX0mcXqypSV6MbDm5vq+OiU3cPf+MTc3ebYxsX33uPg/OWZ/5vG6cOU/9zYzNXJ3vj0zPrjw8n6nsGC2umc+cXr+cDhwvfk98Hs7OOY5ILKyODIxZnb6/7e2OPB3NyZnZzpz/Tk/PTB+uf5wP/XmpiY7Onfx5+UyfjL2OLeyMjYxsT3wp/96v7u2/zp+ILJ3tfk5Nziwfv0zO7D+O7r6M/E6eb/xv3DlMLZnNfd9cPA6MWY1YLf/Z7ayNjCmd/j3cGf1NrK+N/+2eP0wtXIyPjd/Z2YndfilZuC2erd+cXP/ejsy8PfwpXA+Pv+/8bIn9jg9JnemOLgyNjYyu/s1OvU75zi3sbs+cbk1/T/+ufB4P6e+86b5dvJn8Ka2eCU4PSY9NTs3dTpxd7M5/jU5enB75XL7MjpndefncLl5P394siG2/mVnZrm5M/h98LMxpyYy9fr3Jzm9/7G3dfF2977yeX51P/V5OSY+dXH6ejJ7vmf4sKfmNT52Miblf/Uy9n5zOn46Jr/4ur4meTi/8KC2OLrm9z5gszuwPjUnZz475TCmcj3xcHVxcqewumc75SU9erO++L+4tr9nerZ4uvu5pScwuDp3MOY/MLlm/7p+cX8ysPY3OSbz/nAysfc5tzjmOTMyPr+w8n0zMD/lcj+n+mdhsuU4+vh3erB58zcntfC7+np5+nq68r63JnEncD5htmblOLD2J/iyMaZ2+WGht3X3+HU2eT89cbhxuzs68DXyunZwv/cy5vdytnr486b98yamsvXxs/s/ObFgvf/3p3E/8/l3fjf+Mje/P787/rh5PnHxIbomeXX18fl29zMlOPM3cb64sPc++//4OuVlefG9M711eXEhpvp1Jj0m/SUlO7px5yc3PiG2MHr1czG7tWf2ODoyf3k3NXY18XB19Xl6uqU1cqU/cPXnOrq/snPxOSGw/X43J6fm9/fzNjiwd3mzPrIyPiZ/uLj7tfjlcXc+c/mnNze5JvB7sHqyujOm/fA+9ra6svPnJzMnMDA/p/P9f7IlZz16ebX9/zoyfuYgpyYzOv4wJzrn5XcnMGf4+H99ez3x93v5unl7sv6/8XU54LF6svL/prYyN7+yPjXnJTO2fnk+cXknOro9ZjpnYbI28LA6+TO2sT1+IaZz8Pk6J3l4Iba15X0nOjDnMDowuHcgtvk3unMw+iG2teencfqlZvY5oL/2cncyP3KwN3K5JjG5Zr49f/llNTixYb0nNn/nOuc29nowfzdxd37xO7a+fvP5cTI+9rggu7bmp7px+eG2MjIxfvZwPrd3PXd5+Xawf/oneaV3u/65Ibl3ZrKzJqa/cae6/315czBx8LF+/uU1NzCmcLCyOzggsPswf/a9+Lsy8Tk5/3h5dSdwvX95//gxPf6/uqcnO6UwJz+4ZScz8zKmJ7Xxfr32uHJ4d/d4+vLyfn4x+SC1dWZ2puaz92U2J/g4fWcxvjg3pvD59/mmcXU6YLu38vphv/i3cCY2+ibxN/G+uLGyt/f3fqYmejBwPTd6v+f7OXjn4b12pv0yd+G7Nnh5/rh/ZnEz9fHzPXK99ve68LG6JXY/OmV6fne/ebH/eTHwdXOlczY4ffB79nbzMvBx/fInJvundje9O/cmOTV+Jzdz5TChsvk7v+Cwe7Hn53+3+vnyp/Gn+ydw8jO19fngsvD6fvf6ufZ3d/cmPfsz+qGytzLw8vXx9Wc2MCGmsCGntf4ydXolN7Ax/3p5/nu6Nrgw+Hi6u+G4cL/nJ3Z2N+YmcDU/sjI+d+cw5mZyOvKnsv+9ZrLxunX+fXuxt7dyMKZ+tTX19rixenY4t/O++Ln78OUm+TI2Nvj2Jz0m+aY9erD2ePVxszi6v/Y6+X17NSe9Pea7IbY3p/Z3ZvLwOLfy87n+M/sxpzryILk/Mr6wZvMwOzF1cn76J3v54b4xOfZ556Gn5zoyPmYz52axdWflNvX1cLV+efr+cjJ9fnH4Pvi2+XHlJjbn/uG3dXc/cmb45rjzvfm/urp1Pv++enk6dXomZv3z9j91JibmM/Gw5nMzMDd6M+GlIL14v38yevvguCbnfjC/ZvJ59z8mMn5yfna3M/s6cjsz8PbxJ3s1Jv+wcjMy/WG9M7L757alcOenOfO4cf7wdvem/vo4+KV293n4NX3npSG7uri95XIwvzJlMjZ/PSfy+T75vrBx/v0mcLVlJ/u5+vuwsKUwfjsy/n+95non536z9rO3uPoxuTH3MyU9+HH4pmbgt/A2sL925j+/4Lk4Mv1+cf45P3hldne6ODu7unXmMjAwc7e3ebinPqYhvuamcHm6OPpzJzg5tiV3J/Hn56Z95qUnuLkxvrZ2JTvlMHJxODegsOZxd2ZzsOUweTK1879ydjkw9nH1ZTZhsTb4JSc+ZTvncH/+Jz31OjHxcXg3+jlwZSd7JiC6fuaguzj3/6G18Sen8vM4+7H6uLDx4L5653mx8bf/uXU3M7jm/T54fSCmMKc98OUwPqYnuLHlenf4p3r5+X31+f4++bE+uzv9+HF6uWY+djOzvX42eriyOmYy+Hqxev948Wb38nE6fScws/MnJja4JnC5sia79359Z6V9JWdnNidy+v+n5zO+def9c7g+/jolZX/5/ni9+ScmuKdzMfm6Z3h7Mie+fnfzP2a4sPEycv05M/H2P7Z2ZzCx8P8/uacmdj698jolODVx8T05Z/k75ybyP6Z9evr9/vY6/TozpjmxMmV6Ibb9fXsmefnzsaV9fiYmMObm5WC49/6yJ/c2+DGht3H3JvA1MHoxObq5ZTD6c/J7sTumobkx/n+5d/lzJr+ncOCyMbJ/4b62JmV64Lp7sX94M/Z2Mfp2+P72vjU5Zvn6tWC/fvZnPXs5fSG+tzcyMqU4+zMld7i95ns2/j06uPp69Xd99zC+5Xb/sb8wp7YxevKlebL6Zye+NTPy8bH/OXA25/UyPvHm86G4++G+t3VleqC6cDOwvfhz87b5tfDxd2b2OLlm/fm4p6C7OXZ4OXDwcCZ/u7Xycrg6ZXXyumbm8f7yZ7b6/376uac+uafnOn/2dTD39+C6fna3sjVmfjnzsf93Pji3c/O3OCdyOWa//Tr48zdxc+e+d7Phtec2eLBxoL5lcmf3dzF78b4lcmVldTcz5j/4evGy5jY6MiG3OiegvrP69zMm+DP5NnjlcLm+/z8mvX+2cfDzPme7sLElf2Z2dzXguua99vEydj7mNmcz5ie9dnm6sH8w9Ta4cDGzub3m+fq3NzI597LmcDi4vfi3MmfweX019vqnNqax8HBzNTLz8Kd38Pdw9rVypna5ebGx8HU1MjAysH95+/CxeP95Z7K+53E2cadxcqV6t/l9+OfhuTZ3p+Y2P7Y35vMwdjgxd2ZmNz/68j518Td6PzanvTZyuiC1OXg+uvb25Xs3oaa35+d3pSdn8f13djqxsT/wMHr5unr+trC79eZme7Ow+XOwvrl4fvbmuXZlf3F/8jfwdmG15z/2Oqcmtv4lcnc3+bE4/n4+p/c4vjg+eLv1Pr74O/n7P/GyubO69jPnZXbwNTE2Onewfjp1eDa4u76gsvlwsvB3cHm3Pjv+/vE4NmCmJWZ5/T37++fx/zVmcvblNue5dnAwsfC45+fzML/9+j6/+vcwsju/8bk1OXHy9jg5d/Gx/j0+tqG/p3Z4svjysvp1eLvnPWelO7ixeXf35/BmcPPzMWV+JTC1M/L393r65/42eHMzMT4gp77+YaY1cnCmPzi6MeUwd7oztj8lcHI5ZTg5vXOwfnZ4obenO/mncfa1YbLxf/p+MqZldmVgsnv5ObGlMfH+Z7pnsCew/ye48CfguDHycvgyob/mfvc/trK4cnp+d3X1P2amtv5wejqyt7j//v//Oab3oLD5uyYmpnn5IKdnObfydv6x/fd19ja2fv1/eXr6czmyYbr3uXCnZqU9Nr/15n/lf/vmszOlNqalNmGnczI+p2a58zq3Nvp5vTcxJWV5Pfk753m+Nr9y9736YLBlMn5ycqG6ZX4yf3l2NvV/MbcmZ3c1ZiU5cz7xuacwcnDw5jG3+XD6+rLnseV+cnb9fvY5OvFzJ3Z/sTmxvqfx8jb5MjJhvfZ7/ja6uji79z1+dnc6t3UlePIhp7u5pv+mZqd253glPX3zObMnp+bxtXV38/0x+vr6Z/7/pmYwcTI/O/n4eXC7snglMKV58+c9cLB99v9zvvh9JnI7NTq4t7BzMLcnPXf1ePo3f3Bx9uG3vfgyZT6nPX17tvc9MKb+u7B3c/lz9z8y5rB/53+6uLi7Ojo9//LntTi3sWG49iY1dSd3p7g1dra5+v5+JvC++TJxJiZ1NeUw9r/2pjlz8bOyf/XmJv99NrnmJn7yM7c38n62pTYmeyGlern2pjVm5XamfvlyfqemunK7+79yILum8fcwcXPzN7Z9M/O6Ybe28mUxsfC9OfbleyU7uXD5JuC1enE55rp+JudyOXi2tzs4YbAlJ2e+pri/5X4ydzC/+nlw52Vn86YhtvBm8HX1fvj+/uY58HDw8H07OjG3pre+dTl3PnC38jMm9Wa6NnG3J7Em5XqmPqY5//4/t/h+PjK1Yac5J/0mffpm8bim8fCwufU7vXe7MbO4s+bn/T6++bi/Ovv9ZyVzNWZmfXn1Nzum4bMleDbw8fo5pTahujq1+TBgv7Y1Nzc2cPJ4ubmxdzP1+ac/pnkhuvd/eHu4ejby8Du1eX8zpWb3fXOwdTE2/uY4JzY3sHrzJme/enr/vjm2PvlwuDY1+DVlNTJ/5rb+t/6+8be2vva9+Xh6Nvk9fTGw9z6/eDDnp3Umujd5+b+xMPYx/jfyMie2tr+45715dXO5JrL/ZXslZT3++jbleyc+s7o3tX/5s7U//id7JiG6sH5/ujc/MDOy5/o5+74lebA2pSC7ufB2t2Ym+LU+Ov9+M79wPz4mcfOxpj96P752sef7OLgm/Xd5NWUmpyd+d+bxP7cwefL/eHC6Z+cwsbq5uOY2OjgnvTozsr99fncy8z+ld7kz4ac5MLmmsrk4cD85cGUw+Tpnejp+ejuw+uem8yb/+L75e7IgvWenfvewd3I29/rxPTB++zh4M7OwfjMwfuUxd/B5+Pj/8fK153//tfL+MPfwvfb7vWc45TOwePb4uLjmciV3dvf+N3Z7NzCwZXYnvn+/MPoxML+4obp3f7095iby+je69fi5+fm5s/F18bC65jGhpmc6Nv6nZjmzJ7VnMTV6u+G/cXI7v/VwdrIx+T91OSd68TI6dfO2sri7+fCxvfIgtfJ6OfH6d3d1eKe3urE/9jg553//evUnfXZ65/f4c/9mNnn4pX56PT06cDq5cL8yP/qysLi6cbl6t2b/p3exu7A/OLB/t/l5+zl7NSZ6v3Gzpicwd3nlM/M3ML73sbJneaf5evk+9nn+/zE6uGU/er54fn6n53U6MPnmdzjyMuZzNflztzq+ILl9M/+zoLY1eDblcCd7vr+4eXj2v/dnp/5zNzm+t/82+jMxM/E+/va4OTF/f3bnP2Y6frV2t754uTixez46dvn7OD95+PVhs/J6fT44Zqb6uPLnfvM1/nn4fj6/u7g2df97+fk7O+aw+Lendie3/379+DJ2MD8yMLAz+rD+c7r5/6d4+nnyOHX45j75t+G++7F5dX+2P2f6OXL5c6U74b63Jrb+pvc3PTA4p703eTFnfTLyIbDmtvXm4aCz/rfw8ub/+TdgtjZ3fj84NnB4/mY/JzDwOf6+fX/m8XdwujE3YLo48nj2c/3wdnF4IaZ55vUwfzflej44JnMyZ+UxpnI/JSf1ZTJ6fWV/9/L99z+zJ7P+t7u+OP95OLrmJjMytv4+cecydrsy5Xs5tjrlNn7nvjXnOHY/pWa4tfJ/vrn4cubm9re7P/I4sLn15//yN2cxPff6snZ1N7Cneqbzt/L/eXJ7v+e6+nZnMHG7+vjzO7bx/mdxPvJ35j6nJ3FyP78ysPe3eLvhued4eXomsbGxsaG2NnH6NfjxsrhmszA+obFxsPA/ubm493n5+ru3NzH5/TDxuzj5MHq98P1zN/n55nawvrd1Zj7++rdxPf32sz+w8DY38fB7Nvp6PmeweTa/dqbm9jXhtTl2Zyb+8+Ymcb74MvVn4bgn5ud3tqbnMbUguXk/cji5MaC49Xc2cvohp/8+tiG+oL02d3G48/9/OTGyfrU7PTG35jgyPTEhsL4xuTpm8qblPWfwNqdn5/Jwp/lzOvbwMTA3Zr3/u/d55n51ef4++Db1df+mOX46Mbv+YabwpTJ4MT42OLZ3uma+O7dmcaYhtTI/N/vy/vK4sXb/+LL/fjInsnl7sfZmcj64vr5xOnm2O/Xm8eenfTK3ZzHx+nmzujD6uD0nMX06vXv1Z/l/JvB3MfrzuOG55zL4vnV+9/rmp3a+//b//vo2eDG3NXe+8fA9cXG+d6bgtjDnO+Ygsff1JqCzMWV4pvh9+OG2fuYn4Lo9N/jyObL4Obc4O7qwsXaxtzpmILsmYLVw52cm8rG9cXk19f9zpv7/eqCz5rP25Xq4Z78/9Xq/tvexeuYwt7pwPv8zuCb6ZjVw8SGzMz54cif39rumcnd4MjP3+79lezP+sHE3OefxPrZ3Zjv5fXo6cXlxpT/55Ts6u+GwMWGnc/ngtnHmcOdnNjHxPSd2f/4y9/9hvvu75z91Pj3hsDGn8rY+/fPx/jEx8Dgy5/A68Lnzsmd5+/kguH13N+G1NfZ4sPZ28XY452cne7Am/XU38nczP/Flf74xvr4mMuZmO6CnfzM9Nfq4urMwZ3g3+XM79jJlOad/eLD2+/OnP3EzM/87uKehsKam/rlwcPb59/r3Pid4Pjg6M774ejkwuTCnMfE/Mve/9zs3OGU7OzjycLCwvXcwsHc5+/l7vnA+9TO7+jl48D91OznhsDbx+qe6dSbyMDY4fjK35jH/Njax8fc65Xc/9TO7+TX18b0htr448Of193O98qcys/P4MjMgpr5nNX+69z66szh1M/b2P7J35TO+9WV+/355eD77/nLmOT74cbL2/7I2pyb6J/9ztnb9c/3lN7PzPjG3sHF2ZXmn5vGyP7rwtT56MTBhsKG5MHD4ejHwdXg/5+cmZuV+ZqY+Ibk28Sazt/Fz/TDwIL++8jmzJ/ax9+Y/OTEyvzpgu7oht2cmv7Zwcbd493Py9n6nZvswp3rwN3r3eXG9d3h49fMzPmC4+TXgvzp/On5w8zZ6+7pn8f+5/Xr3/r/huvOyf7In9j16NX94JWU5/3H99jE/cyexcXI5tnD5N/MlP2dy8+GyOro35WfxuXd2uTq4sjV5pvZ+tic+ejU3OnAmc/D+frU4cTfm9zAwpna4MD+wsH64Omb3v/c39nVyOaGnMzj9eaewMPcmMaY4ev+/9Ti3YbP9JnL15yYwd/m3Nzf55/D3+bEzMLBz9yV38HA/Zzi3ZzAn5jY6pTLgtrv5d7J19j9gpr6xsbBgpXk4sXEhsnk3ObX68Oe+dXZwZnn/Z3PzPvgxfjF6sP92tzL+NzuyOGY9+rB+9vr38vMmIbX9cjixs/Dlc7r5+jfgpXs+9qY5Z3i29zh2seegvj+5+Xn9Mf/3oLk4fr74Pjp6IbK+8Dp6IL5/prYgs+U/9nAlePM3NjZ2dn7+OTKzPyd4/rZ/+Xq1ZvC9fWZyOTJ2u7OzMr165qZmNnmxOPL4ZzI4Zj6wNnb+53fz8f4xvSVn9zDzPveyMD655jIn9j73N/qwuaG5t/65ur01dnG1dfn1dXY4pve4pnk1P3f1JzrnJTc7Pj8zNXq/fT1xeHO5u6GmuXExsTLmvfP4OrBlcDI+cfGxeriyePjhpTax+Xsgpr+zueY4N2c9MHD4N/ayPXj5J3F+cbGx8OZw/Xe+oLE5fzD28f9y/XHz9r5npmf1OOc75vXx8be2c7v6c70wZjG4cOZ9/vlmpvlwP349+XL9d7M1Pvr4/rrxt3m2MPc/+r/wP7r2tSV2urv6v37+u/ayNfp+ePo1dns6u7G2Pvr9OT+ypXL6M7Hw5yUlPjHguzq3JTF156f3tmflcnbnev/+/X62cH6xNj74fn8wZ/DwdXE4s7v/9fh6Zn65c7K5djJ9dz87sD/lP/f+ub+yMDL1+bMyP7r2u7i5+rmw5X/wtnhn5/AxcSdxuLnwvTc5drDlebfy5nJ//+ew8ng6+PJyZ/0mZnm4JnG3c/6nvfDmv7X6Z2Gm8WU+d3C2Mn9+PXI2OPa3/f33MDdydjm/57PwJjl24L5+evj7+6f/MTfmpXYwMLBzMf85Pr/3ub/n52UxuXa1Ozo95qCwPzKn/r46sX/6s7m2Znd3uDc4Ojv7NT83dTvmsv9/oL1nZrU5prV/8aV4e/u2vzZwced+/zC5/fHn/v8+v30zMyb3OXXmd3d6sHEyt3C6ODGlP/mgu/l7tua19mf5ZjDwuz51Jz5/cT/mZ3X/+SUwJ/j+P6d3ubm9JjhwtyG9ePk6dT9wenf6N2a2ZSU2Jjl+fnVnuvLwsDJ3sbP+sH0/fXi78XbzOfb3ezb1e+e98mU2PvGwdzZzP3M3Nfv+sj3n+Wfn+Dl3Njr54bXw4bl/cDI3fXi4/v/4Jrblezq1+vexpjn/fibn8Towfv47/7+19jLwP7Lm8P/3O7H3eHk3NeewOPnm9vl6+v8mNfaxpTqxv30y9qb1OHH3tfEzNSbm9vem9zi/IbM7PXixuTB3MjD6+vPxd7j+cb9wJn32veV49/hzObcmZ+cz9fo/pTJ4p347MbP7unBlen0msrezs6G+sDYhv+c4+n+4p3EleDcguzO35SdlOD0mvSc+vjZ2t/m2NiGn9f54Pf/ysXF1Jns4sD9/On71/Xc2cee59n6n/WY+Pz5++zg6/Tr5eT77unp6Iaa6enL+Jufw//Az/fu+/7X7N3M1dTn3dzIy+Kf+Mz578P6w+r16ujuxezc6dzOxcucmpv/+vfH9NvKypjnndSd49/BxsLp/uXl1fT3xMufyemb2MbmnO+Y5ZjMy8vpn57anuuZ3Pv/mM/hxcT6gsnvmIKV7N+enZ7G3f/p/874m+H4yt/u5+vhxtr44Znaxs/c287InJuf7p+fyuWa++7C4/SdxOzHxOTv7vT99ezi+ZrDn53b9dfL44bY4MH95uHH+PjXndrV6ZTA/cbF/cLA4IL1/8PV4N7gnMae1c6bzNjE+9ji3cz7+Zzp5p7V6cOVx9zb3N/H4cbGy+mf7Jrp+unV1MvD6Ov85tjU+fTp/Mz8x9Xiy8Cd4t/P7sTB48/n6vzdwYbMm8CV+tXe/dXM3MLG/sSe/JjY+O7D/evgysnE4oLV9JnKzsiYhvrd5cTr//r1zpXoydqf2fr+nOj47/3r7pnV5+rpn+SamZT/n5z55sbKysqb9JTG9ebMwdvJ/erGmMXM/MDj9ZvK4P/K78We+JXKy4Ls7pzX7s7L4drow+Pu3Pv6ns7clcj9xPTYxt7M+obK/s6cn8bm2fX14tXfwc/HmdrZ39T94PecnMjg6/zUysrl3snMwtj5397C/fn6+ff/+PXH493r9Jufwuma9+rq9cSYldn11Znh+uPhwNecwfr5/p3Z4eWY39T31Zz94Jiazsr5mszc/ffjw4L++5341N6d++Po/Pf1+87D5cL9zpvb5cjBnP7ayOmen8zK/Pjf9f/ExujkhpXG5P3p1eDImuDIgsL9+fWd9cKfnZrm1ObD3srcwu+ZzMPa78f7meza3cHu3dn6/sydmZ2C5d/rzMjmwJmCnZTLxef5/N/rzMzJ+enPmdfU5cHKlZ/VnJjG9+eam/ze+fv43ej32tvOmdrj/vfC99zA+ObX69jo9NfDxv3P+MLA6p7/zvjH9PTJ757nncPD/tzMzubBlMHsnMX+hpnYzM7hxNf0mNWcxcKZm/7s/u7s4prpxtfH5+LF+/f4leHB+sn+2pTiypza35rD/fjDxfvH5eWb7JTLw9zu79edw8Pg//zM49SZ3uTry8Do5d7ZxJ3+nMOZwIaaxoaG3+iV5d/OmNjr9djc3Ibunp/q4Zr74Jjl2tyCmuXX4sj05c7F/56dx5372cbM4sPL7PfcysPUne/U+cqZm8nYyN/hlfzdwuPBhuvZ5d7M6NXump7+wv7Y2Jvc2uHa1cLg1f/i4sLn4euV5d7rncvnws7BwMfg2Jv3zv7O2+aV6P7M/pz69Prh59ji5+L1mJj86pXnlMGcw8TlmcXcmvz7xPr+4tzj/8nc2uje9OTLxMnK14Ls4ZrF+vjI3eLb9ZXG1Jzj9eSCxt/r6OzCx/rj/OjH/Onu1crIxNzs75XZ59vF5feaydnL2svewcfUxsHJztTP3cnqx8vlm9WG+M7i/4aZxMfkgsjXwp+c4+nv2oL32OPg6dzq59TigvXc+Zub78/CwefO4veGyM7pwt7uwpjA6ej31PzI6Mboye7jyeCZ4v3UnOv63/yd2vzc4uPIy+vD2ZXZzprjzsLPx/qe3MXExMH+3d6U+e/p4uWY7MTM6P7V2P30guj9ldjK9eXmwOac5t/vzOrDmYbo3sjrzpWC9fXIn+DB786Z5sD+/dfk7NX6zOCZ5MjjxdrY3YbMxpufyev/7P3g4vqGleLlm8f/6J33w/v55crO6uLozuLs2v3L4tz+9JjlyoLa7PzL6cCZn/XV29yC6dSe1cD6zPqY3fmfmZXXmMb41+za44La7+nfw5jl9djixN7r58zc6sfeydvUnO/P5szixd3D1dTm/9/HxNeb3p7o1ZSfndiamZ/O+pXMlMXPlMKZ5J7A3ebm3t3mnJ7q7Onp6MvemoKZ25zb7umC7v35+e/r4ePl4sb9w97U3Ov92sfG/fjOlPvjxMXnxO7//NXf+t2Y5urg7JXA7OfVms7bm5vc5YadnNvI3Z/P3tzmnJ/UyfSa39jr58L64uDZ6/+Zmefq5cL19MHsy//11dyZm9zdxcGVncjM9Mb32OjoguvK95TLz/XG/Yaf/f3P3f3q5v7G3efcxP7d3czqw8Xfy+DG1N74w+nV7ufvhtTo/8bvlPqZx9/fxNznx9TH/P/kgt7ImvWC/uqG3MPI4/vrwMafmOjn9O7ahuvcn/nm2umC4cWY/ZXs5P319d2cy8Tv1NXnmsaUlPvLmeXh/5/P2t3e2e/P9+Td3eec453Y4f/i5efBwef76/Tp5/XFx/zm7M7O1Ibj+uTGguTomdebyMDb4+fCwP3n6+/o3PmZ/57ayeHZgp/h3p7J6JXJ99jY5pSe2ZnY4dTM4v7bhtedwf3D7P3sxsyV/9fK9+fP553MlZXl5ducnOzf95+Zhuv5nf354t3c/uv31Z3E75zp9Jrp9+qZz+nZz8/r3Zn92NTV+pzn98uC7OfenuqenO/q2Puaw9j7zML+wticyebD+dTF4J7vgp2U/dSc1Nvrmt3m6uXH3MzUx8rq/dv5193o4Mvjx93u28vE5d76wfef2OKZ+fXD5P2fyJ7Iz+GdmuzK3eWU/vqc5d7dx8HF6M/VyJ7v2czaz/zf4fvmnPXhyJvV4urAysKb19TH6O7u6sjO3OCV5fnoy+TeyNjs4svA2/+Cy+KZ5s/OyZnj9//66p/6/sH4zuD74///mZj3m9jVmNjVmsaC/On86fzUwc//3+v34/SGnJTfmvWfwtXU/cXclMua55Se25Xs+8/awN6c5f+c4/v5/f7O+Jz8xMbd+eHq7vvM+JTs3e+Z4JTL2Mr31cf7y8jpnsWcyNvo38md+8bZyObIw8flwJyUyeTd4Pvl7unXydv4lMH13NXa/fjHn9fZ38/InsnDmvf5z+qc5v/cyJ/c/Jz/4+T9nJTP5v2G4ebImJTrm+biypzMnen6wsT+7MzV/e6Y59XG95SUzNTk7tv8w+XCyc//xvib7uPU+cfBlfX19Z3V+MfBx4L5/8T7+OD1yp3Ky+Ti7+7a7+rK+pmaw8zf/8/n4dvY7pjV+tSf2t+V+dmV+Mbfy5TD6MP7nv3dneX4xun/hsLl6Mfo6efshvrb/YLa6czdn/fO9+H1/pqa3ebU3NzM/uOcwt/F/tjV9+bjxP2czsTplMHn4OjoycPllfydnffAyNz8+9XI5f7F4p3k35rVxZX7zJrI393Mmsn52czJ2J3XwZnm6/fi5931m8jP4J7hx8vl+d7b/MnUzJTZlOX4nu7c+sPdwtSaw8D5ne7HnOea6fX6nfqf/pnX4v3g/ubm4PfBxs+Uxsvh2MnrzNTfxd3c+J+Gnv/A6sOC7OLkmILb58eb3sv5n5yb9cac1/7L3N3CxuObz5zO75rc49j32evm+OvalPSbz8jb18vl/uLfwprs3cfZ2+/7+9Xq5+bVwZjnm8Tky4La6f+Ym/XmwcDI+93q98CZx8bGw+fXmpvG1OzG99fU4tjn9cb/nO+d/f357sP86p3H9/7gyuDFhv7J/s/V1Zic+cHomOz36fzL44bOyd/J5uvG6sjIyPrf6ZXjmt7m/vrC2ev6mOvY39jo2J/ghvnk2571guzG5Z+c+v7o1f6Vhp/HlN3cxOX7xsvFmJT/3cedy8PI3Mn52ffK2vfFxtT65cbc6vTEld+U3pvfxcLamejohu7q6MbPypXYntvH6sTLxdnP38f5z8bdwMXH+8fl5tz+wc7ryOjDwOmf1dSc2pXqz9f/z8r64tX1wceU39341/7Dx9rnmdWc+Z7kmsjV/d3cnd/1zM/n2ZvmyNvfw/f01dfh3p7hmM7bgv+clOnI1czf/sDU5tzknvecx5vK2oLm4uSbmOya/+vm+Ib1xeaC2eua6Mae4/zdyN/5/fnhzpnr1fj//tva7v/s4v/72Mrk5eHD1P3hnZz+2ceV5s/H9fjr++POmsX5+sTM6/ydzviG5eCfzs7Bme7I9NfX18f7lZrf2Mnj2NjOwJ351P7gyueG19zF9eTs6uDslMj818P7+5rG3OHZ//qf38bB/NX/1OzkytWf55vHm8mCy/6U3+/q9Z+U2Pfn3Mb3z8Xu1Mza/vnmy9z12v7M9ezU3uPL/P/46piU2JzJxNzo+smZ98Ld/p7B1NXg/t/0gsGcnOzd2pXO9Nz44urHxurpm+Xc6Yb6w+6UnOjBy/ef3efO49rpxPyGxeX5gvn818zr3+Od2Omd/e7O/s7iy8+ZysuY95zG99vvwJ352s/B+ff82fX8ndSV/5jVxeWY4+7dwuTBm537xuLimtXFzMfi6d3E2ePe3czc2pyUy+H75+Xh+d7E///D3JjP4sHZyNjdxuDHxf3m+8fa3s7G95jM+fT0lcXdyfXomvzCz87+4fzv4d/+ypz45p/93Zr8mM/uxtzd35zP3///zsHDwO7O4uDBnvT01PmCm9XH+9yG/evj7MH1/p3X1cHM6sr75PTB9d3k1OT9xe+Gz/fixtfa58LuwJWay/Xg3dfonuvlw93VyceC/ZXj/f3HmO/6+8md2dnh7OLg5+zu6OX7xNXi+Yb8nJTg2p3ixd3pzNX4+Ofsmfqdmtvg1d6V4szO6uXm5+vMmOnFz5j+5v/Y+/nr/9WUx+TVmObj4ZT82fn445TC3OnK49fqyPrLxuPgn5mb7ubU1+7mycKb2NvG6vf+/5Xo5JrmwprDnuLByMz/wPTH5/3P+ubVnP7Y2ebl6f7Dm/+amteb/8HdmObAnMHpwPSdns6G/d3oycHs4u/fyOfgw93c+f74mcbP7/vAz97C6t3O6On+2OjH+cD5yuzpwMnnmMj/+Jn838vszOr+3JXj28XL+vjBxdzd2Z/17sX63/qc1cGb4sPJzt/j+JmG5cTlmsSVwP2G+MmU+cvp+ffj1ZX4mt/Yz877mNj52vyd3MTC3NzV2PfIwsDB7O7HnJjI9J/vhpnvnp3mntX549mCz+vZ2eHUmd/hxeWU3cD8y5Xi6cSG6ZvY1MHblezuxMjY35if4c/02cLI68nHn9ro1cnhxu/Jz8DIw+6dwu/Ex/2G6uDm+ZWU4N3V5frYwsHFxsr1mJuCxOmYxevjwceC6Pv94ILZ/urmwMzGxZXc4sXd2+fd5MLF5e/lw5rE5uzc35Tr7NTImNTIht3Unuv4/OvE7M6U7sjKndj/+d7C9/vk19SYhsqaguzj487dm53c29X07P38yNjF3cLr48Lq9enF99zA5t7Y+ODgnZ3O4+DCzP7dwc/G5ML45eiaw5jm6dzCy+/X1fzBnueCzPzbx/vhyPn8z9vp+OPh6Pna3+6d9Nf/6ZjHyvv9leziyf/b68fJ2t7A1N/Hz/TU+9+a2+rk6OSb3+z65M6C+ObUgpjF39eUz8zU3dmc1d2bhsTAzOrd3d37wMXG9dzH3PzUxsvkyuX++5TLzMrJ/9vlm+X46Jz7+NX/7vri4u/A5+z3n9XGmJrHmMmCz/nB/v741Nrc3P7V6+j46eTk2uCbwv6cmp/d4dXO19jmnPnn+J3J98/MzJmczujOyvfc5sj/wP+Zn/Xi/8T/+tXUm/SU/92cwsnax5To1NT84Mfr1OiZyMXsmoLF3NTAnebE58ranJzjn8j6+s7V2JnF/9To7+XnxN3k55iGhs7l/MibnOH8/MWYmPzqz+XB1caV15XV3czc38LU2sXanu77+N/KzsXH3PmG4sHUmvXe68DA9cDXzsTVnOTuxsjF1MLP38/c7sjd2NmcwPvfy/ebyZub3uyYmPrjyOHKht/09ZublfT6+p2awZX6/ejYwsfd6/7Mm/XM3cDf5sD6+4bq4uv+/pXGx9mf///Ghtvk7OzD7JzMy8fd2NT+n8/ryp+U+dTO4//IgpSY3N7OxOT8hujvhvf7x8ed5J37gt7dn/T69ffrm57F+MX43M/X4YbE3Oje4vTKx+bb+OD99N70xobHzMLOmv7K5N/j1/7h5Z/D2cSez/+f1/nPyNnJ/pT56e6ewP776MTO79z3/uDq/N+G1ODp7t+f5dj+/vzM/5X05ZXZ9Mfcwp7055jClZ7q/tvZm5vGnZX9wNf/3dXf5ZjH7/vJ2Pzv59rghsqYm9vs7Ovkw/7oy9Xjlf7My/To49mGn5/i+pnbzvTn5/T4+t765ez/hunhgu7V2vnD6uLY6ZvMwtfI5cf/2NiC+eDm/+b61/iC4O7mxung+ZWfzsbGgsXcnv3r9dr9lfyUgsjknM/O95ia4fSa/f7vzOLFgv7ryMPA7sDH1OvO1f/Oz+zYyOeV5e+G4frB2YLens/g2fz7lNXP2NicmMabwOqdncT4ncvUldT43vmU6Jz8/t3/2ejp+Jj/mMbY48v19ebC4//1nPic+eGGlOTV9MeC7Oic1d2Z55vA9/TMyOb+zP/Y/sLEwcD91OyYm5TG+prampX93+L/hsfZxPqf+9T9xcHYzpXBzoLX5t77x4KawMfm/v6d/uHv/u7myt3Fgtrm4u/m++mVnMTumOXXnNrg3OLOyJ/p5cfbgvTHydzVyPfh2ZuZnZnmlf7EyOjV4JmU+/ve69vC6cLdzILuy9Xl2OD8wMqfycnCwsedxtzCy96b5Z6Z3f7C1d+c587h1+/85p6C7OOb5/zjx8Pa1Mj61/eYzoblmcCC/fv0yODIlcmc+vqcwpTd2fv//p3438Xr28HJ6vvG3OnH3fnV1Mrg6+WaguzsxpXY9e7i28Sc3sTd4MifzP/5n5XJxc/Kn8X+2tf1lfqbwMbD4uSbyOKZ2vn56Mvb6+Sf9MXLzpnl3cP53Znvhun7+9vU3fqG9YbdzJ3P/srBmffc3pnowfram9ra7ILIz5zPmtyUlcPB3ciV5snbw8mfmvXA2Mnl+57B9M7519XZ+Orm44bLnt2Yhvf+/ZyZ/PXPmtzH59T9+ub15v7dxcKZx+X/nZTj/Nrf7+/r/p2CxtXkyufa6MfUyOv/w+zq/sv4xsbD9ejjmv/Hyvn64e+fmILemszh9/mayJ/dzMLPy8zcyc7n7/nc4uiUztia5cPk1dXDxPSY5+LdydrKx8XdmMjq5uP8zvSZn9r9xund+t772sTm2+Pu2pWUxcXex8Li2+H6nJye5ev6/Nvq9+T0296f9+fqzPzk3Obvlfnrx9Ts5c7GmerJ9Zrj5Nnoyebc3f+b19SZmOiYzsXF3sHA/f/LguzmzMf42ffv+9rEyMDB+szrysjq+/rv+Jnn+MrL+OjL+fXDntX3lcnC5MzM3d6f1fX3m9T15vvrmtXahvrdmOvM98jC/c/X+deCyeyGlfmC7P33/Z77//XP98nP2eTm+Nvj3sz+3sfp/ujE3d3A1ZjF+OXC1OPX5OX44PnH5Oec2uHrzP/XzOvM/8nm2vnU5O7Egu7I//THxuPJzOKe+OP35/j62JX8//vr3Njo4MHn9Z2a5eTGxPTIwpvo6OzKlMTsyfyayc6Z+srI4sLOxcHn9//Xm8yZ9dzZ+dSZysr7wNfG6/nKx+XL/ZyC4fnq+pr7+MPk2vyd/8b0lcjI5urXm4La35X+zNTVnMjM3MSC2+bMy+rr3+b/gtji/cvl5IbH5v/C68vm4+bIy+D5zs753OfknoLI+JXaycjc2+vL98KV/4Lp4szF3deY2Jnf6vXc3/ru/cfBx/3i+sDXnun0mcGU5er9n9nI++Pb/fn73un61N7A4Ojc5eDoxZvoyZ39257lnJ2d2pTJ/tz8zpzYxsCclJ6CyZvHx+X6nZ7h55rb1Z7a4cSG5Nnq1ZjHwOP05uX9+fnl/pri2MnV3Ozh6J3j18GbxOLr2uX92cqbmp6ezOqZz+P/3/ieyNWclOzA/N3glenk4IbAyMDcw97hy/z+wdXj7uKGwpjEnf7gxpXv+/75152V9Pvd3MvX+NTKhuDp4v319eLHw+Dhw+Sbydn59/Sfxcba2ubGycefnNrcwsqZlZzvlcvO6duam/Xmz/if38/59MTv1Mbd4//A5PTf6cj3m+7fxcPEwffux8WdyfnK3MjV6tv8+8We+J+G2djZ//z5/9vIm+LnxObOw8WGnOb/gsjngurv1OaGhv+c1d/U3+/g+/Tl/fnBx5+dyd6UnN/hyfv8nNnr4J3OxvnO/uDi1Zzd4OPVwp3s9d3B2oLM5Z/omZ3Y+vjmmPyZnpuY9f7q3MHp1/n84t/O5//Owvj93ZubxMCG1NWf/t3dx/vb+Pn74ezg5fjDxfjImP3L+dX5+5+ey+jqntnjyefLncnJyOjmzJ3pxOXlx8be1Mea1MPZ5OLL9JjV3fTY2Nqa28/c3f/7/+Sc4tf0/sLF9P7//suZ+uXhm+XvnN/r29vb3J/Ax/XM69ufhvrF2pXEzubY3vf4++f44erdnIbM2tj8+Jr5+J2V1+jk5JnAxtT/1OLv153VyOvB2+Pbn5jI2Z776ujE3czJwcWZ25XsxP7g3fjsy+ToxoLhnpzf48/m1Nj4+ubFxODM1+XKxsvF18XsyM/lnOfVyun/+dX+x93Z2JrIyp/b/8b3/enl4uyfzpXnmcPq/5/X2seYmJz8muHL+d+bn9md5+OUm8eV3fXH6Pr35ZvLzMDBgtrp2cqUm9nv1OvflfTd3MTd5+bF55jr6vvKx5me/d3X7OWYw/XMysWZm8Ho7Ofn4uPOm+rdwcXExsXH4uvB2uWU2uKfw9/3wJ+c2MHfzNnklcLZ+Obght7MldfHnufVhure+cXq5d3D5ejnzNfr15mC1er62ob/9eLY79nG+/v8xoL97uWC2szC//3Y/Pvg7PeZ9Pra1+/I/OjMxuXl2dXl+eOZ2/XE6sPAycLB/Nf8nZmZ3f79xOznhuvvm+nn1MiYmMybyOvo5vyc+/fpyv/K/93q7Nv/++HJlPzL6urXnN/46/iV+PninZXUmPTpwdrfw8XlmMOV79+b+sKa4J75+O6e4J6UmYbExdn42Nr43YaY5OPiyMvf5cPEmerI3MPGydTX5efh4NWC5fjrwe6VweX94sPE25+U+v745ODo9Zuc29vdneeClez99efJxvXm4p7qwsPd1/nX68r8nP/mxszvyIL4mNff65nFyuienNXj7szE2cvV1cfv4drczPjc1O7JzJ3FzNno4J7DyPTHwODK6Pfl9Z6dmc/i2ZTllNnG2PvO7tnY2ZX33NzDxeLum9/H7sqG3+D79ZubnsLZ2PidyezG1J7YnODVzsKdzs7d99XH2Mj86v3f35rIncH99OPA1Z+b7vXX55rb5Ofn7s7OwvTX1ILrgpjl//n4wODixtfg4szOycnk4sGY5/jenfWe4MbE2MjYyprX/P/Hz+jogsT3mdz745XYm93lz9z0gs+aytzfweSbyODc3Pzm/ZnbysT4yIbI1ZzJwfX6nMn75pSc38jv3dyV2eTC9ZTB4uTH5JTs/uLo6ZSc/cv+6Zn6n9nPyfff49nEw8D+6pqaxs+U5Jyd2/Wa5f/C3+v35ZTsxvXA/srl3J3Ey9ibzJrbzu/69evrwvSC58r3ysbg/IKZ4O7pxf/+y/f8wtee4vnd58Xf6p3u3pjAmJqVxZrD2MX+xe/9zPvAz8PblezB9MHZ5+Xs3+uY69Ts7O/Kx+fiwu7Awt/cx9TkxOnk18X01MjD/duV2IbZzN3V4dXfnPTG787l25ub9ZSa9YbunM/pwNjZ6ebulPXonOf//sLLmtXD4eaVw5384P+CxPX455zcwf7OxfjV79XqyJvmwJX535vZgp7L+vn4ncXIxcrLmv3/xpSZnYbo45TOzvWcndj/nZ2dxuCdlczrwpngyPT/htfGmerZ+Ors/sja193e2fWfyMrZnOP/++boxN742/vH29rY4OeG7Jib+/T3xcLV75z8+snG+Off1ePGx9XXmeza4tqd5fvlzOPvld2VnvzUyO76mf3en8zplPXqnfnB9+fp1JnczPTcx8XHnu7+xOuC9Or8htjf/Mrbztnp+ob6ncfV6+rm1OHHwvzIy+GYx/XA+t3F3OHJ+tedmMnGycjm48Td1dXm/8eV7v2Ym9nYnPXc/ob65u6awPzb+MPo68zImcDshpXLlfTl68Ocmdnu3uDi78zAwe7ExpvO3pnKwefY4//rxfvImfng1c7XwdjL4MnFwvvn+v6c2c/v+dX+6Ib0mf/OlOz+zved3v37wOPi95jHnZzXx9jfnfve2JSf7Of6x8LA6Pf9guzq3sXozMuG58eU4/XdwZzr++noysDdxeaV+5rAz4KZxJzcnezJmeTd+8Kb/+KY++DkwobY74bi2/zG+/nMmsn3msn33+f1/JzJ3974/vre+drlxMfG3MrCwdzu38nq58bG5+fq/5Sd95yY4MHGyP7JmPX0wZ703tWU/vnD9cLK1efZ28/intnfwcjq3cKb6Pvr99eb+dfD1+rvlNrb7P3C75+d6NTG3/jd/MTu7Pn42pv42dTG/vfd6vTsw+L/x+rgm/2dlJ3638eZ+9XXms7iy9+azNzU7pviwuzUzuzJ78LZz9/X5N3M/uj+4+TCgvTX1Ib3mszYn/70wevemsvf9Mz33evAz8X7xcrjx9vGw+XUmJud35rb/v7UzuT/1MqY6eHOxP315d/c3piaxeXr6uffmsnP9/fc+Nzq/vre3Mrq5JvHxcf14dmU793Jnu+Z2M/nwvTA3ZvLlOHPw8D1mt/kwsLMz/3e+un+6Mni1JvA+pTHmpr/4ffkhpud+t31msXK6erg1PT3/8X83MPBmsz6z57Yhpz44PnjzubUw8LBmobP59rBgsb92+Wb6fvoz8WV+9na9efp7/ydnOnM9OCVxfnVwcPVmtiY5/2Z6f79+5z7+fqc78Pc3Zjn3fqb3pr34tzUm5/h7pX8+Nnk1NvrmPuexNXZyJzU4JTdyt/mm87p5sDq4PibxpTK18OZ1P3G4+H6ntnZnsvV/Nucydvlydn0z/v3/JmVm9/H3ZXA+9jE2vibxsrihu+c59rCmN75nsHI6/3Fx//U+tzlyJ+C7+Hv9O7+zO6e5J7v+PXJ1Z/12Mbs/Z7d4oL/zsPA5diGnobMldTV4Zj7/f7a2unUm/rH3fSG6urD+d7GzOndguCUlOCYzPzJwMbPzNX/5d/r3Ojm+sDc3sLB+p/Mn/rcx8fZ2J6azuHPz+SfmcHEmdjjmOrVx9fn9+L/ydTiguTp4uvs6sSc/cnryeLo2Pvu38bGw9/d4Pr6/9zi/sLGwJXc5OL7xOyY2ebamOPHnfj0mNmblcXDw8fD6fv519Th/vjExtTiyMri4IaC3uL19fvP3tn//O7v5cTKnMLv68T42YbB3OfV7/zr2+PG/cHcxsz355TZ+/uCzOuewczn3M7P9Nnr2tzM1MnO6pnA59rmy9f8yMXk1Pfu4PTVw8r4mP3V49f479vLy8f4zs6cwZ/V+8HDxvjVnMHaxOLugvTV1eXc65T6m9mfmMn46tXZ/vj7nsKb1Jv4+fvJ6MbCzP7l/e7n/OLC156YlMvanPz6xZTKmtfC/cDbwej5/tjV9cDJ7+yd5vX94erO6JTJ6Nnd9ZuYz/We5fyem53X2e/6+M7Cxsf3+cf99NzL9MrG5Z/nnZie6p+fm5T4zNfu6u7rmMbp2tfV1cXu4MqZmcrvyt/Dxsj6/8fGyeTr1d3n3O7bwMKbyuz+2tj4z+/U4MfY6Z7l28LD6s7vy9rX9PrCxf779e7FxsvAzv7A9+PO2//69J7Vm93Z6pXC38H35uqGnejCwMKbxsDDxvuC2//57PfM49v8lefp6Zzqzsnj68Hb28D/xPnHmcrd1crD7+Xd39f9mc7P2c/PnZz7z5va6v6d9ejVxNz8ztfq1NmV4NyC1ebuntfv5JzM15z3x9zd5vvdxdXCwv3qw+P6+8XB9eXc7uL0nePh3+f52enbx8Tr+tzk3tjF25Xs4f+clePa3f7rxsXO48fenvnGyfiYgszFn8//+prO4MiCyd7/hvX339fm5+bE68uC7OXm3vTO9/mC7IbqyfmbxP/I3MbM9/ThxpXmwOjU3NX4mf3uzsqC5IbDhtjE4+v4xIb6+tufmvudmpzG4/n53sSd1Mbv3cXDxODM6JXF5url5ejLhp3l6Z3Gz//h3//Lz9z92Oj5+u7ezvSVgtrvyf3r5/nanv7D+5nb4Ofp68uf5//X5NTi9Nec6sTJwpX5yZmf2v74mp7I/pid4MqZ9+bimOGU3cXJy/zFhvSGxerK3u/d38/Om9Sc+fv+nPvYwP3vmJvm/P375/zp1+/lyfnX6v7p153939zi+sDc5+Tnwdqb48qGxZTVmuXf3Pic4+LX6cz3xd6d4v7c+tuV7MX69JrV3eX+hpns5erX+cv5y5Xs24b/3enl+vvZytv/4Nnv+cDXnMWbnc/+65vJ14La7NnXlf6CmfXU/ZnYn8XU/8Hq4M7Exs6GxZvKm+7q5MfY78LBz9zEyZjBxdzq99r72sXk1MvPw9zc+sD74uHu9f/Ly4b0lcGa3+mfxcjg+9nl2tmYxsvg9Ibk9IL99Zzn1dnE4OzDmMzMz/v3zNiY5Mvnx9rEy8vGzpXm7MmVw/ji2NncwpnH2fTglcL945z4guua5v35mJTLz/nCmeCZx4aVxvriwILB78ze/c7+xuKd3sv9wdvHzNXU+8nr+u7IxvTKmZnO6PeZysjcxsnV3NXZx57IlcCY6p781OvM/Nna1O74xt/uy5751P3o4JTvysP8ntqbn5r66t7FwNvo58eYx9TG+OzU6Ibd9cLgyJiczsnE2ePfn5r3xcnb5sTG3MPG9+b648T94fzH3Jrlws7OldmblJTMm//34NzaxsDZlcbDmMzj28rA5f3e2d3J+MLd7/2fm4bI/OLb7Pue/PrM1/rHz8nCw9jVxMTG35381JX/9cr42Mj+xfua5u7I9c6VlPjh29id+97G1576392bxPXk1cPl6Ozi3dfHwv753M+Zx5qe2OCU+uTc4tzO3PfF4ef45Zn54tSCye7p3OScmsjd1Mnh6Ybk45/M9P/X+f7o9Ibk4J/sntjp38Td3PXM/t3Y9/Wfx9z/mfiY//X9mcHn3O7dyZj/mJ3Z9ZXp18XswsLElcDv3JjJwpzHnerU9PqV3fj3wczm45XJ65ve2pSGy5ib3NjV2sTMycz15dXU2NzhlPnHhtjf5Z7r2PnPlN7Cm8yf5Nf52/7fxcKZ2PTngsnnm8jAyebYxNz69//Z+NqVwuz39ZXLz9fF653O+MD7/pjg5vron93LyPmGneKexZzLm8if+Jz7+Jzg+Jrb4sLozszpw8rO2vnD+NSUhuHinpvm7v7m3sKbxP7O9+7alcueysue3sn915z8lJue38nMneriwMnM5unq4u7lxp/9ydjYwdmY3ffu+snE/sjd15ycmuvIxt7C3drBxe/438jMysjo+tfb/uPZ5O73zvv9hv/ZmemY1MTU35qZ3vXmyP+ZmvXP5v6f/+D+65XB6+GZgtXo953CnOPX3NyG/93c2Mz++vvHw+HY+oLDwvn//+CG+cfAyPzXwtnl+eTG5erX4cbJyeaf3dTJw+/Z4fvM6Nzdn8zAmtjf5+XB6ILP3P34nJ3J4PX0/9Ti4v3nmOzJ4JvlyOTjzJz52+be+52C+J3Gyt3CwtTO7P/Vlcr939f9nJ3Mn9/olZT+2sXE7+npmtXi4MyZmp3C252amcT8+sic/MWbhsj+6sbG98uV7MTXw+7Gxsif/OmVxMn19NrUwvT4ypr1m97ZlMfB7/mazNub9/jllPyamuramPeC7+mcmfXh+Pjind/f2J+Z2ZjB1J7o152d4dmcx8LC/urA9MjE3pvCyoLFxM7M9Nze2f7Z5e/i28b79ezl3O+d5uD87uTUy5n8/OmC6Pqc5cLhx8yaxdjVmv/3/ufZ25r6wpzomsOa2fjk7uvFxe+Cycbc6unjx5qe1ZTZ/8f1/PjZ4fXPxNvX6vrDwpyVlMHPxpz14pj97+r998DU/sjUxdnl9PraxejA+/ua5uHc4pT/2MuV7JnEypnG1ZzY+urV9Jzs1+LBzteZ/OqV+cmdnZTAn4L6n8zGxvff2fXI+sfU9+WbxO/BmZ746d7X7ML9leHoyNjcnJ7ryeXY6OPd2eDPyp3B2d37/O/Ixcb07Nie29fa/d3C/cncn93Y+9Xc5obeweDZ//jU2eHkmJre+cabmPz92uXvm+Xf3+nX4Ibc9MvinPfnlOac3Zv7xeqbhvvc4pvnwcLd/dnZ18XdxN3m69ji9eX3/9fixJ3Gztn1+tT76ePalc+VwdWd5fTLxcf418zj4+//n/7e2NnP+OH53fjl1PvOldT779Ta+Mn+/s7pm8zHy93q3d/M1ObEn4L/+cTM/4bu48H82/3m1Zvv++rOy+T34tnh597+lcPn5PqG3MTBw8yf/5TV6v7Lzpzn7Nvv9Mz81NTB/tfDyMDb6ZWUlcnZnPrC6tf4lJ3Gzv/7/uj81P/Y2un+3YbUm8fczsnp3OXe3ILh9JvY3frCxcHDwpvc5crBxMf05p7o4szg7v/H5P2Y6JvI5svawd/c+uD72ILhnuX35+qYgvT825/cmduV7OLk6O7hgpnH3MvP+MOU5Zr82cD72cif1/vg/dic45/D4JrDnpXZ4urgy+TF28DJ9eTayM7V+syG3MHA2crl+//ez/jn1Nv1+srg+ur6ycv65fjkn//59fXHwd/u1J+GzPjmlcyf7uDchv3HzN702OLL3uDLwd/B2MPOwdjc48PVn5+cwPf35tjelYbf/vzOmZzH9ejM95vg7vr0mJTF3dncmsXnzs/MnN7f9Nz5lOXFztnp6f7d6OzvnuXB5u7OyMP94uP75/3qxPv4nf7r1MTe/N3G9cX0x97+4tWU2fj0msXensXM/MWc/vvPyJn3yPzXguD71/n5x+7szMqa+97c6Mjl3+/X2t7ZyePJlIKfwMbfyMng59viwPnYm9XK2PjsmsHY5eWcnPfjlNz01fqc+52e+cjM/p75nOjf/tnu9eDehv7OmejM9+TVnZjGzN3+58PHxvr+45//nOL81MPv75TH3M//n8Sanu7m/t3d4cv7nOj+xcPI++TA5pnl4MbD29/i/t/a/J/479vM+Pn1me/Ly9/s1+7V3s/s/9nl/Znvy9fFntjDxO/Mm/7jmc/rz+fc2PiVxfv179vF5dTE+JmCm8TLwd3i2OqY35T1/s7J/87d14ab3OXK/8vGwtrvlO/C+Ovh5eydlYLa7tX77MHAx8fD3/fo2+mYycDv+9zM4PeY5Mjo6MbGzobkzsXG6e+Yw/ud3eTXhufc+OfJ48nG+9nPmcjJmZudn5TgnObv9MnagsDo+v7+/v7/3efl9570mOHgzsaC9fWd+PjG3dXqx+DL9Mzi/pr42+/bztncwpvO+53e9Onq/sPi9Ibox+T03s7v/5WVzOfn3uqY38r7653elOKYgvfj+vWYguPr9OmVyengmf/i/eLr5vrB5sLM6sriy8Xo+NTPm8T/3uqe1+Lr4sjvmef94cHl7pmb3571mIbAwN/amcL+49f/6vnM3p+Zm9TgxdzMn+DfwOb/gvr3+4bnxuXkwfz775rG6cb3wNSd2Z+cyZzIy9jYn8TM+/T6xsLqxuTB3ZzB1Mjq/8Hq/+TC5OLvw+rOzvr/1J2YmuSe6f7h3tzbwubq9ev3zuac3d/d+NT+7P755MLl7MWYgs6ZwPfXn+fmmIab4+Lg59rpm8GC987k+cjB7s/EwMn/z5/b2MrA+NqY+Nqb6pud45rl4PiZ/OCV/N/bmcH8+/maxZ7unfjOx9jkwMeZwumY/Nr83Mj43ef/7O/K6ezs6uDMmZ/6mP/11+vPyczcw9nJwPva6srj/9rb++Li3MaU/+WV2Peby+T329yUneDJ7JTb2ZT75fjX++zsweD/1MbMypjk153h5eybzsrjz5rLleDdm8DHyt/PmMnkmszGleTAxMrEx5Wbztza7/zG9+7c7unD78/E1Z+Ym875zMPv4oL+1MXh1Pzv+O7a7577gtWexMLqxdTd79Td+9r5/fj+lPXm7pnf9OXD2JnJ1Z7/4tv6hs/h+d6b+Oj42cvmwu7C2oL7/Mfl9M7eleTl3ceflMnhn5njn5zgnOXnz9/L48Hcw4La6er76PTmxPn9guzswtWc+uDJ/fvY3ZTj6+iV4ZjV++Dn2dqfmObP/dri3vjf1ODgyf7K5drDn+HMxuXa19nUwcHqmN3I4eXawd/02vjDmMXUzsv5/pzI6pnX4OiCn/7v1N2bnpTI68TMnObanuj7+4LZ+JX91+7f9JrP/ufj5eHJ6sbo6s7Yxvnm5eSG9/3h/57OlNrCmpqGxJTbn+LK/+vow8H4lfTO4NXGzsX84MfC/c/bxsab5p/uxuKcmsHpzN/X2ZrPnPTZ/t/9//Xvm/ic7MPkgvTqzt/DnO/46M7elMn64f6e1NjE3cvmwv//nfj5wv/Ex8L0zMvG/8rH5uTp3ZTFwOrb+ejc3cHB7vjL3fvZ6MH1xd7Hw+n96d7lwOfBwc/m7ujKn/v4ydyc6fnh25naw/XEntWdndSdweuV++H+/9/52sbp5erc6eXrlZ/i+obYwfXO2Nfjm/XElNT5ncicmtvj+cLc2tXXgvSe++Xux+r81ezv5fXDm/Sc9Nn45JzK95j1/uPvnPef7srL+Jv639vLz/vpx9fP2fn5w/2e6MCV2oLBw/rF1ZrpmPrMxp+Y+9WZ4+T//Jv1wubp+PzX1cvu6sbkn/7b9+rLxe7/+5rvnsv+1Ib74/SbxfXsmcTi5+nKyIbqmMyegp/Enuv35sDG3eaa1Jj//trq7+T37Mf0x+eY4dXh15jlwODDwZXY+sTH/PXfy+v/4/zP9N6c9+fr6vydncPqwsTE9ZSYnuTsx+XY18yfwJX9zOKe4Nye5c7g6/njhp7rz/TX5NzDnZXV2Ov5gsHp6Z6clZ7i6NzIy+H668X5yurM3sWVmMPYx+fhwfjB+tfmnPjjlM/I9Oj/zJrJyMzAw9jr5tTf/enUwcSV1+bX/5TB/djgw++UlP2V7MyaxsH5/p2U1dmVx4b75uLm49rO4O7iwv3C1MOGxZrH/unL496f6uad+Zzr5/36nZXe7sGVnOjE4ufL/+Ds4cqYm8nLwdzjmc6aw8feycyU787H5Jzd3NT94pnvwcLlm+7775vH2OKZmMjA38ralMXOmcHcyf7omvzfwOmen5WC6uSU+N3FnefJwuab2tfI4Nif1fv4nciGmsnqxN37+e7umtrV38r8nP/v5MHs5f/nyu7L95zOyZyc7J+Y9ObqlJ+bw9jZ9eHj5+/sxJ2V3s78hv3H+M7K1Zrsx+rpgt3cnZvq7p74nZz7z5ub38XY+9zY6+Tk5t6dgtrs/tvv5uzU1Ozl2N3syfmGlcPhw8P7z8/JzNyV/ZSG+8Cempn8zOb4xMPcwPXAxsb59Mzmwvmc6u7fyobF4sDf4MbXxZWZ6+H+6+DYyP/lmZTp/urh6N6e5tfm/obmwvXPxsvDwfrq2MHI1J/cncj7z8nC+J3Gnd/O58bI7/f36+r92+zZw++Yy8PC+e/M6f3i1OPr4+rf5cToztzs4eXDnZT9xund3MHe+53+2Mjn4uv4x/2V7MvBhurkx96e6Mj67uLIxJzjy5Xsz5+fm/nX3Njdgv7r+u/Uyd3u6PiG1f2U7MvA48/C3v7X7J/AxsrHzub4mtfYmNXZ1+fg3djY1P/U7IbI+PmUw8jl6//6ncDMwMua5/7iwPnklf/a2ted7JjMw5yfnN/v2cTMzp3B38zYzOP+1/3j5t7MmJv39/v96O/Dwtv4m9/PztvE28jP2tedwdvAlcHu4M78/ezC5fnn5+LO9JT5lOPszILJ3uvb2d2V2PuaxfXbgsj54O7c95TYmOrB3N3e6MHVmJ3v5J3lmOvu+dTZ6Oj02efC9fjc6tTGz9vk5eDDwczl7oLP293o3PfBhtfmx+Xp++Dc3N7M7IL9xuzCmubvn5qb9dmYhuf028LHwtzux+DJ3t3k+8rH+vyYldfq4tve+df9y9nUnPvBldiUy86bytT7zpri7M7cyurr9Zjsy9ebm8ra+52V7+Xun/uCyf35+vrDyMHMyNnu+sad/uDH35WG9/rH4Pnb/tmYnP/8nvfqwd+dhs6Gmfvo6OHB9fvGwcnn4/v+4JXHw/3oyJmCnZzH15ncwODkmdram+X66fid2ffl2v2G38/Zw97J/Pf0n//E7sjDzszXmp3U3ujf7tnd58fj2OLm3Pv73Onv5tTj+OfJ5Pn+yurL5+7ogt7GyoLrlOLbnZzp3/T83sX36vTFxM73m4L9+f/Z/sbX/57u3v/s9+SZ6v/uy5/+/9eG2OL6yvid/ev67/mbyf35n52dy9qc/vfn3tzb2ejGzuDFmsjG9eLe6+Hu7snMxsjD2Zv/6N3M5v733uTd/dzI2obL3dz62e/5xdrfnurE75rH1+CCwO/H+MTu5sDc4dfr/JyV3cXC9J3ox9zl7ur4mdeUmZjl2ZXF3cHd4deZyNXLmsKGn8z+9/7O6v/d3cqe1+mV9ZTgzPvmycH3+9rZ5vn4yp3n48vk6ZWUne7K2d3i1MvLn+juwt/OnfjM4ML7xvSC7pve6u+Gwpyd3Jvg/52Yw+7A/MqV5O+b9/2C3+LA6oLPz8Lh48zonsXZ4tzB3Jrh1d/lzs/L4trM/sCZ2MfvxdT37sj8z9zpyuXk4snozMDKytjj7/nb/5jMw/fv5sX4y8jv5eH6mNrK/tjn4Nzp/J/76fn92+/Zz8Dmyp/gzO78xtXj2dyb2+Dp4Z7l6Z3U4OHqn/fn5u7Cxtju39XEx8rIzsLIxZnvxumVzsz4z/vI3Jue9f7Mm/iVxevJ5MbE3/3DmcbM/OjgmZTq2vrs/c/iyNjD2MDIx9mUzPTc3NzCwZnKnc7G+Mabyt7d6u7pm87Z4ciVlN/n9JnmzNndzN+a9f/7//Tn5Ozu6OTVlef05e/i6ZyYzPnJ5Jjrntz45sz47sHY2f/4++/j4Z2G+MTAycH11eHv/uDG6MaV5p3s/dfm5ZudnOPZlf2V7Nrd2Z2UzMbOnNfbx8vd5Zrlw+n+/8fm+JnOx5re9OXqmJrZmMrsm/frzs/Ens/J4Z7PzMie+/nm3uj4ncH+mfz0lZ/319fOgufO5sLl5/zi9fib5dTbyeGUzsfkmMHcm8XK3MaUwfv87MKU6/js7One7OP+m8fPwf7lxfrB9+ec5pjAwJna5J3P/eD3lOzgzoaCz/7r5MOY2PXu6ujl3J2f3uDU+c6V+fX9zub82/qVhpWd6sDF/+zZ157GlILFm9rh+fz+9e7Y/sDEmOvYz+DIxObi3+WYzP311ObX/NXn5+f+2dXm28HawsbD7vXulcr6gtzJyZrJ6f6fhsPIw93d/ePJlcjJ/cfl64Luwprhgv38yNno6J+bgubYxp3Z4f7u+/jGxv79x8ji/Zz7zsfn1dfVw9zJ4MHg45n1xZifxsX5xNTszJ3k+cPb2c/a5+LC64Lr3uDgmOzGw9jl2ZWZ/J2G5YbVmt3b+/nOmsX6/5/Lz5zknsbU+5XU6NXCzveV3Orgzpj34M6G6MngmPfK4sjf99nJ98zZ3/jf+OrVmsiU3//Bmeffweb8nNrcxZ6Z3e+CyebLnuSV6Zzhycnp4cXJm8zYwprL5c/n+4L8nOP+3+vP9Mbq68fFlNXKy+r5xtjI3fTD4sLghubc5NrAwtzMzuWa152a5t7A/fzryvz9w8fi2cfKgv+Y3cXK+eHCm9X368nmzub73sj32djHzJn7yp3b4efp156U1df9xZ7MyYLF6OHOyZrZ+9/U5p/c5cDDw5j+6cTOgvmC9f7P+M+f3cPG9NWfncTjy9jFn9TXguzrm+b9wvmC7Omd19ea4p/IztjZ58jd9+rU9cjMmcLOw5yY/+mGyMWdn9fZ2f7L7t7J2t2C+8bc687Hm+vIy5mblOLl3eXgy5Tv5M/+4+bKw9WCxO+YlZnChtzc/MHsnvfD1d35ncXh2MCY38P16dScyczM5YLeme/ayoLglPmU+d/1zJ+e39fY3JXVn9jX+Mec+/vk7tWYxfvH/Mn1ycfU/++e9JXFwpz6z+/fx8vhy8+a+fvV+5X7yJj+4snB4PzF5Or6lZ3l/e7r+OvE/P7g7Jn94fvAncz61Nqf++Pbmsj56OWC28nO+9Xjzuf9nsCCycflmuDL9M7XxsP6+MHO59Xh693Z+c6d/uPDmsTJ/cDB5Nfe2cX4nuLX7/6G/uzg1MvP+drZ7tX+mvrewJ/Dxv/n5siG9ev5x5r4nfeG1//l5f3Unc+amNfD6d7gyMSUlMnc1N7Y4/vn5eH9+9TbmOb0x+H92t/owpTiyvjpn53mnsPYxMPZmtn/+P7d4/rh1MnH1/rghsPYy8/7y/v7y/r74dTb/fj+/uPhx8fh5dzv1+yG9dmdnMKe3sna2+zvlOPm45rM1cDI/eibw8jv9Mj46Nfe1ebU5tjCzNv54sPYyfmZhp3jnf74hpnL6ObB3ZnAhpzq+N3qlcXl2sbc29Xiy/v77NT5npn53djf3P7918OG1+b/68Po9NXH7sfG/dSd65Xk5vz42dzYnIbG+Or+/O6encX99N7i5vfFlcbu34La6eid19vr/tfa1Nqcyfnj+dXYxfjb7sr3hsvkxc7G7OXqyPebyIbA5f/Jz8TdyZ/J5uHf5+TsnJjJlML09PjVnJ3e2Zja9fj+9Oyd6/eGxuab4pyfmfvBndzd+tXl+fjEzvr+/c6Z+OzJ15+am+T7nNvIwMaV3cP/nvjpx5XZhuf7z9js2pjjx93Gztv5//rF3JvmnJ+b+srewevrzMzg3cTCweDY9/fFgtfd+cfkgsXq65TZ58Ca2Zud+ODp+PvE/cP755j++93q6/zIxvT99YLoy92bm+DJ1cn66uPBm8v47/Xn7s6Cw8Hr3fye4dSYycCcyuX86Z/fzsPa7Mr529zO++CU68zMzobJ+NXYztzgy+7X9Oz85ZzX1+SU1d3Yx5XjmunM3MXcyJnX+/vU3/Te5+bE2OTC6Mbugurgx+Hi7J/87u7YzsiGytvK9cyZ3NfOlPvY6pn/hsn5+v7snPzpldXn+N7I6u/5m4Lq/piU/+rJ4pyG38HZ2cPfz8Ca78PKx5nB4eWa18aZ9ZuY4t7Zxcf56uHY25nd4sKa48/p/tqVm+7D4ube6sb655ni152dw97H5Mz47NvX2ev1n4bV3cv96Nzm1Z/+weXG1JyewcLG2Mjr+PiYycCaxezr98ee7Orfx9z94cbc+pXK6crh9Pzs9NTiypjJ2eb1ysH//f+f+obP2dzIyf/7xp/Yx8nY9+fO75vF1ZqV5ezAy5XswMP/wJTj+t/MzMr6n+fdzNT/y+bF7OTs+8CYzv/nmOzs9+L51JjM55vg48XE+sjDxOHm48rvwuaY6cDM7M7k9JTq6MXE+sjD6+7K+P787OPv9eTI/Ojm2ZSegu//nJT//vj77ObD1N3q+dfAwdrF2s737OzXx/nf/52cnf7X+Pv7yNzm4p6c2fjDwN/+79T36MTi4u/D74aZ+pjG5sjI4OiZ1OPvlMfP996fnPfkmsXgneuZ28yC6+6a3cDB3eqa4MTZgsjY4tfg4ujlwunU4tiGldnXnZzA/v7d2ODXnOPUwOfJ9OrOwP7/x9fh2PnX7JTX1/3PnJ355Pnq5OOcw87+zp/qlOid5Znf1Or3ysPpw5iY5Pvi+ZrK/p6Cx/zIydyVxcD09YLs7/vfwtzInPjo6Pia3fXu3czM4crOxcKc7pn32PX559r9lezmy/n51/n6wMKfgvTPz/SblJj12ODO5NzPyvf64eDelcLp6+7+y5/omevVm8XZ+8GZ9+bJ14bnzuuZ257p/f+fguPa3J3k2sf/1fTm/+zJyteV7vSCxOLDgs7jhsz0nJye35j+ld/elZWays6f9MbGmYb34tzg68ni5NfXn+TA18zP6drX/ejp/cPs2OjX/vfYycnV78v3/O/86Zz9xZudncXvlfrhnpiVncnEyuSV2Ovb48Piy9v9x+7Hm+zDlcngwNT97p+en5/HytvigvnjmMbcxP7A3vjphvX95N2YxdzFgobuxeX//4be9OWUxvTiweHa2Nuc2MKC6P7mlZ7cwcXc98TX2/7Z/crV/Jzv6vSe9/mUmsXi4OzG6cSZ/s7K9OPB+9nawMjJmNzFnsbAwfTYmtTg/tfgyPfn55vGhtjK4OPalOX+7snJw+XHn/zM7Mydnd/Y6/3q7Ofq+8zV3PfOw93d9fTvwu+b7JXmyOOZwM/D25Xs5eXM9Jv6wsjH2fvDyv2bxMXdxujj/erL9++UmNuZx9XgyJji3NXf45n6w5r+2sfF3OfCxYaex8WZ2/Tpht3khv+d1/XunfrumNTZ+PX+7pn73oKa5ev1zu7k/fzm6Jjpm5vr/s/4n5+Z1ZTK3PSG9fri3+LLhpXu4/2YwcPqxsfc3e/Z4czvwc77/d799cfvwOTq9/r8xPr8xe7vwfrZ+Znuyob1xeLb2Jvc2NvHyMHCmdX8ncfH6dXCmOH+y5nAmsefmOn84sjB3OTrxMjM7v7j9/iZmdTUxs7MmNXGyMLU6ded2s/cn5XP7+P5nJzl4szExsbLmenmxJX+4tv9xffI9OTV19ed/f354fr1n+XJ+8PKyJj8//nr/OSY6/mZ6eza6uz4/Zrk5JiZm8nYn97qzuPA3v7Aw/qYnNTH1P/47JuV3MjjxdXH4eHB9eWe5ejX/pvi5938+Nn5xfnkzsXf9cvu39meyZSb3s7B5Mz6wunVndX04evm2+jF/8fBmdTim+jH4uLVmMfvmJvens7U+OXE+ZnL28vh5ceU4ZrPyuDZ//7i2uCZwsTO2P2G9Mb54Pr7xdfu3pn06e6Y/+bDzJTY3//p5czmxZnd2vzeytzpxuL9nsr/nf3Znp3n5p6a95yaxMPFxsbd5tzgw9TdmdeV4dz/ysrlwtTG6MrcyMLn7+rc3cT11enpwP6e4Ofcn8z169rp3fyb5fnUxNnM58D1zOb179njwMGV2und+c7J4v3F68rPz575+/XPzJ3J2/Tf5/ufwP3F6eOczOzDxsvLxefVlcTj55+YmN3n5t339cDg3+Xf19fHhsqcw9qV/t+C/uva2M774tf4nP3/+e7OxcvK5eri6/v9nOTa/c/8ht/GyPrP6c7eztTvm5vJw+ie58Pu+OT64Zzk5erB4YLs6cnvztfi2P3U+fzO19jimffln5rCwJ/+ysPfx9Tl/JXezMv5mff1mprs3pXBwdz7+Nzu7+Ta/8CUhuvE6Yb63obu48/5n5+V9cze9/Td5tTBx/rintXU4cbd5Pz+ncLlzsX74uCUn9ec7JzAmc/Unsv7+p/dnujelOzM6+fU39rj4YLs4dXHxOaV+ezJ6cbl3M6V2fSGy5v/3MH1x+fU1Oz77tXmldzD5O6cm5TandfFnMXewebnwfybhu7MnJ3f9+L3mezL7+vLz8Xe+Nnl+P7k9N3kw/yC6Mffysf+mv3u++rLy8PcmM/Z9cfL4p/mx5rmwsXb6+rY+5j0yd7OhuyGwv3Pnf3XnPrgncz7wefl+P/d2t6f+8H46Zrf6dz9z5ycn/jJ/8TCzv74z+nU/dj5mseYm/zG1cPpn8D17N3KnPzC+++Uy+n67Mvp393l4NSVwIbny8v41OLB7+nc/5X8mMf17szD5sPn6sLmxp76xdnu6Pra3ePV69zPzNnOxtiezMTl1Ib56MHUwpvfn9eC39zv+Jr4xt3c2sDPxf7k7OjU1Njr5ZznmMzG+J+a18+Z58/72cDBxtjj/vjuwM7hhtz55c7p3P+aw+yd4sreldnPyeTDnv3n+/vglZrO1J3a6MzL/8jI75r06tvfzN3BwPfm+t333uLP69yY5+XL/pSUnc/7nf7En/qfnd3mnO7K59T+4u/7/JyaxZ7V3fv63NWcztSdldmd2Z3HwuL57sLVx5/XneScncrd49nu5ZrsnPfM+vjZypnL74bH6MnLy+LA4t6f2dmG2MP6xtnrw8XI6ujH1+bBmPXH4MWayujDhsDY65nZ6p/h/c/39JrF2ZvqwpnHhtzAxc7F1ZroypmG2NvhwffF5/iZ+vrcxvXc6frAmZ+C/ebigp3Zz/T4m/jkn/+G39n4/cv52N/o6dqV6PvvyM/f2djYwev5z92dzMPOxd7K1f7pmfrU4vXkleeGyMnP+Pqe357l/J2UwtjimuHJ//rE5Ojrm+TA+vec18aVyuz/nNXFxP3fwvfZ/sTC6tjJ//r6mOfcyMfBx9XqxseV+c7F19WUyPzX38fv2fqC9e7X/Pud45/d5tXn7OrIxMzd4PjC/cnpw+z93Zycldv0zMPr+enc5+T7/uaY6MCcz8Sc7v/B6vTB1ePmyM7/55j11OfU3OHM6Mfh+djK1ZTcleTf+tXC//ebhpvey8XI3MPcn/vbwO/lxf+GyMLrmf7Kn4bB4fWayNjpnOvB2ODDwdefm9zm2JX59NTpx+rq6unG48rlwcqbwPqClO/h+dSaydj7wOvH3/XH5sb+yuXH7+Wewcb9y9jinsLJ/PnZ5vrExsXczJvbxt/09MjJ4srH2sXVndTOmYbKnZXBzujDypmfmObf/t/I//zP4obC4+7I5OTb2MXG4ODAwMrBnMX8+OP+7/n34sLi/5rE4Zrewsr17sLI7P3v5dr/1cfG+8f45t2Gyp3nx9z6zOCZm5vn9czn1eeV+v/VzobL+Jvo+JXh3eTUx8DdnfXE39/awOPG9/fOwu/I+NvP3eX+ntfe3p7glMnrmtnP78vc+/eb/Oz15uvg4sP5mvzC5eHllfzl4Z6c5dmU28fg6N6d39/qxOnh/uDO5sKUlMv/z8rd3O/E2dvd29n5mdrn3ZXF/Mv7+OX1m8ObzN/Pz8/MwdnEyOPo5p2cmejpyOOG+sXXxJzD9PzH98Dpn/mZlJ7lx8HbyvfMlNqewNfV6sfK3Oro/t75mODclfz4mJiZ75jHm8zgw9Xs38fq6/6fnf7ZnufM/JiGwMn36p3JnZ6byZrF9drb7v7C4f3iwsfk9d75w+z/y8nE/c/ixJTAn9XZm9fU5+P1/t3L3N7OguH44MHkxZTX1Mj1guzh3IKZ2eyZz4L6wd+bwP763/Sd597s/eLD5P/m+87V7/309/r8x/zcnsjJ4pviwJybgsmGmdqU//n4wdjd4cnonun99fna4OT4/ZrC5+fh44Lu2PmV2NjH2fmYzN7/6pri3Mrs2NTFyOSU19rH/enDndTOyNjZmN/H9fXg1drGwcKZ+9Xr6erC/ubr/f/76uv/y8HH/tnY4cnB6c/Cn92a9NScwcnX78Cb2trDhuWUlNvL3ZWUz5jFnOLv1JjI1e705pzl/tvGxsiC3erK6Z6dmuKe4OLGlfmb5+XXx/z8zuP54+XV5sfb5dXp6ezl6vz/x++U3uX8ns6Gmefh/czB+u78y8/cxuj8xsn0xpvrgsOf5Zz9z/jZyOjV/Nvq/tT96era9MPnz+bsxpiaxsPiwt7ZxN6cy87F9Z74nu7LxtyG/+nkxsz0+PTV1ejolYL0ydfXncvH78PlmOmClezv+Z+cndv47srk2MyG9cPr6d/Hm/zC4+XZ987Y/ZmVyeTf+uLmzN3D+uLn5cHBxuLr+/z698ea6dzJ49nhmc6ayuPk5tyZ5+nP+M+a3Jzhyv7lmNzi9Ib/mIafw9jA3JvIn9rewcDCm+bU+J/g4pX955XL1dfg/piC5eXZ3fXY2Jvk5tyZnfvc2ZT15vTp4O/4nO7h2tnm4ILO/MOZxcPdw8Gcm8yGy+KU6pjL6cDamMTp28zi/viYw9v9md3XxfrH7ufJxeqe4N/c+cbv3Mv4lc/uxuuazsb73NnB/czcyMmYmdzLxPTU4MPp1djV1NXumJjpxu+U48/qmPj328efy9fblJX7+OT4lOr0x+f45ZSZ9+Xh9cj8/+7Iwt/Mxe/r/trO+N7K75jm3JXa25Xs5Mv1+/ycnPXj+/XuzNnJxOf39/nk/unX7+fX3/j0mMf82u/c9fTBxsSf9IKc6sPgw/XF6erOw/nFmszv/sLnwu+C3P3Kws+Y6uH4nunM5N+cz+rC1JnE3Pv95fnU6Jn1xILJy4bohtv0lYbAyfv/+/z5+Jz75/n74M/V+f/g+Mb/xcrc/9Tk4sPm15rX6MHgwf3J2vnk2+Sc5pT19YbkydT99duVhtvPy+vb65/C5N/b/9Xd4+bEy9/n+M+GhsfsmOjI3fWV/P3B1Nef/ePU2OLjy/XU/4LY5+XM+d/5y/nF3/6c5O/V59nEy8+bhvXj++frlJTi5J7H156Y/Nqa/c+U6IbllOn81ezh4c73wNjr/p/i9+zX5e7b1O7Fn4KG5MnsgujMm9fU+Nnl9/TY55/By9eY7O/X9JTo9ZXUy9zj5d/1/vnj/J3+4NTZhsLH1Nr92tzuwv2d7O+C7Mz65sz+6oLI59ufwOHF6+//25jK9MmZmdjFgtfjx4Ls5tnjzv78wPjayPXalMOaw8nGzs+e55X575rXz8fgwsD7z+Pj3sX92MKCw8PrwJzC3c/hz+H32dzAxvuZz/n57ub7nJv+++nL5eKZlMvH5/jlnf/J54ab4YLn/57gnfjOnOH5/9XV3J2dldrh3t/o95n7x+Wex8rHn9TIyOP+59/F6eje2fX77Ib/6unh5Oubwf+f5deby/X79fXq3MPYyZzc5tT1w+H4/t6a6ZjD3YL5+NjG6IKC7Oj6+vfGmPiU39fC/dTJnOnDyOf5hubL/v7c6urI/Jjpy9fj4uLO4+vL28TCxJXV4eDexs7Hx8XI2dzg4+CehujLyfmY6f7L+NTX+dfj4/3klcbHw8T3nufn9Ibd55ubz5rL3sTe7ob3yebA6sX53Pjv6MbdgtTHxv3cyfSe1f+fn5/6wMXCm+rAmfXAyd31wc6V+Mfc29rH55rp5/3kztj63t/91Orn1+jY3MzD7vzB4vzj3pr65djL4uidmOHXmpr+w93CmuT5yMWYnYae+f3gnv3q54LF2dX4n57cn/v52sTcw/rjx5705OLh5dTvz/3X5JTjycmC2u/I2ePZmOb44On9+tTJ/Z70xpvDm9nKy/ybwM/O3erin5rP5fn/24LOlc/sx+/h2NWYgvXBx5/sndzP2cjMhs/egv+U3MXB3ILm1f6d1Pzc+sz5xZvG7MnO2dXlmMyd4JmUgvnix9/57v3YzuXfzob77+/X3MH+2OXF5Nfk7OXj+9eZ9eXgxOzo6+v4153OlPXqyuD74vvoxeHs9JnemdrpnJvJ2fnhz9jmlZ+V9N2bm/zc79rF987+5sKUyp/84+LB2ZX97/+dx/7Pytv77//+me/MwcTGlZ/895rg1MrK5Z/1xP3fx/jAxd3h78z34uKf+pj3m8bJ5tze+P3a5YLB1eXm35Wfmceax/rOxuDs1ev//NnE3/fi9+fklePOwvrg/ujUn/jc/v7Km57bme6Cx5nV65+a5dvumNXn9Z7ildSfwJ/Z1/r7wpzoxtqC2u776uzunobkmfjI28/56+Hj5fj53en/2tTe/OzE756ZmOXkgsz0lcr+yN3a7O+VxcL3yebdwp3j1dv79J3+1Mnn58Dh/v6C2u7ryN/L1OXf3f3b2Jv3zNzm/sTZxs+dweSZ1eTV/Zuf9MjH6Mnvgu7938P62Pni/p7/lN7BnJz5393q/+f9wcbv1eOZyebAxefkgtvh+PnV5+bH1O/U5eWcysPb+oKdx8Lh4/nf+fvM3NXMwsPmlf7FlfSZ9NeayZ/l+JTi9fvO3vn+nZTn9fnmnpvGlejI6Yadn86V28bsy9Wc2tnZ2cHf+vfY5P/4lcvi+vfFlebpnZTXm+n/4t/645vJ5Mzn+uv97ODs5d/GgtnlnuLe3OXd3MnL4uT9n+OUw8jMxMHY7J6bwJ+GxOeb9MnAw+Lb9c/O4uXX9fiUlf7h98ie3cLd+uP9x+Ta3+iVlYKcnP3dmp77/ezMzP/0mJvJhvfHwMfp38Of75vM7+rA9JXm4P3E9cOcndf4we/5+OPf69XY/eWYz9jkmcKZ1cD++9ed//+C9dnd2+f54J/d7/6Z2MToxJTO2OP04caC3PvD9/7cyuzb3c/63snDw9jJ1dmZ2cHn6uSbz8eV1fTk5NrEzvrg99r9m5vo2fSb2ujO+Pnvx9eZ+dT9mcnJ4tnC2cn7787b3tia5pTj25+c6/r+wt3c58jiyevk1OvGxuLr+8TplJ3Zw4bl+cf6yOqCxZ7L4emGwcnd1Z7I/sHU/pTV3N/G3P7/xuXC9NTC6v3L25ub/Jmandjahv74npzH/pya/5///trf2uvpnungmsLO6enr+crq1/jcgp/k+cHY38vV3dTEwub+x9ic5fXEmZ3gz8DC+Oz+/8aV/eXHwvzL9fqcnNjrlN+b+8zm3NnX2uf4+cX7/O/L4Nzn6dTuyuzp5/35xOLO6fn74/fL6cid6/TPmNv5zt7B/ob82f/M1ev96embzvyZ3saUzsrl/O7+mfrc1M/f4/v/msPPzvj728f338nglODMztnmmerq5tnX/e7pgpzpnZ3cw+fb793Bmt/U1Nnh2PTc5t3jldfMwuLZ4/Tp5PjawtTUwZrk59ufxsb11+KC4fz3lJXL+5rh2eHO58Pfz93l487OxczF5snLnM7P6ezm5suf3snuy/jMm/WGnNvj4eHY9c+c5MzAx9zs6tjr6eXXyOfbhp386dzdm5jl/MbKldnumvnl6ZTb38/HydziyPrDxuXG1fnq5Nvlx+XVztWe4svX4tnc+uqV+t3V+vruwoae+P7jwezGwOfk28+cgtrp9fn4+JnhxMDUx+vd48idlPjGx+P75pvH+OXbmZ/n6Prmzv7d58/6w9775+vh3P7Lld+YypubyMKZ+sHm4pT1wOqe+obY6+6a1eCewP6d1/7YlcqGmujcyuXAy/XdnJTj6frHyN3Hw+iVzOH4+JXDwf7B/djeyMjphv+bzPTcw8nYm9zE4v7i7p/b+dT+3PvIz9Trx/TH29Xi7O7/lMnsnPz46+id4f7E/sz/guDAzsnunvTpnNXXguX5/e6cmd/i1+HHlYbH9MzdlNjBzMvd3O/I2eaV5pqZ+9fm+uzG797GmJzj5unK5ujAgurjmuCe5eCb2u/czMHh95nsyOTDnZuUgs6Cxd3V3p3r7t7dzPrEzPSZ2vXMwsvH1Zrl3Yb64+Tr3uDHx9Tb4+D45eWV+MTH5/3UndSfyMLD3dzUyMbH3MvZxOTozOL575voyemb5fqdm/351OzB7vvd3snP953n3uPvz+Du4eDiyP7Gytz59dr9yv3a5Mnfwfmc+p+bm+z/+/zj5fqd1Jzr4Jrdw+bD/fjIwuTk/dSd/srC95rbz/nh2OqbxMP83Nza+J3r4N/U4MLl5MbD7Pj0mpTJ54aZ38fm9OH+2fvk+svH99rdz/3u2+vUhsDOw/nv/vXgyPXk59rv2ub6+MfC/O+dnN/ogp78//qZ1+LezIb+yPf4m9nF1ffu7/7K3PzhxNnpyOL4n9Sa9MbX/fz72dTd/IL43+bC15rG7PSd2vrH2oL4+OCc1NnB/NmZzOGZm8Ts2J3J/ur9ztzL2+nBhtT5wuHv/ePj/9/g4Zzl5eLXy+/s5Nfalf3Yn+DL15z92fudwcz+/sP02ev455Xgyv/b2+n92ZqZguH8wtrV2cH3yPT+7Nv4ndeU6Z7K2svh/tjr4uLs3tnP7sfG/uz8y+CemNrmw9nJwp7p45TG3+T39ejq/Mb4lZ7B2e7+yPT4x97L/JXZ7OGezJuC95Xf1J/I+szf2dyVm9yenOeG4+zi3eri2oLI7O/lzujM98mexZjm3OqZxYbuzoLv5+Tv18vl/MOc/dvf+t/6gpz7392aw/qdy+vUgvj56MfE5PXG/O+e5c+V2fvX+uvZ+e/pyuLamc7B6eLb2OLvncrqz8Gd5876ysLkyfnG3eTb+cee+sLP5eafxN3j6fn17sbH2Nno/pT95unK/ZSY6uX7+pTVwuze6cjJxcWe1P/H/8ic+efZm5v5387MzMjD3sHXz8TKyf/B5J7l9Zvp5+Xfx+Xd3PXY7uLDxd/L5t3Cx+7cmefJ19XOy9jgydnkwd3on8TfwcP46sTV1Z6Vx8Dk15rf7uXA2Njc7PzM6PXXnsfK/877ndnd7tvb6sLHx/runPiVx+jVxtT77pTEmOyZ/5qZ5ZWU4pTEyMWf2cyZ+NmU2d2Zmp7HlMv61/TDwcX9zuTL2MLLyfz+/Z7EyMTj2OKe+8Hn9YLd3MDO/enn5OXoxveZ2+HGm5n9mejKm9f5z9XY+Pvg9J7H3Zvcztj64JWZ4dmV3s7FhuLJ5OjXztnmmcabmP3C487GxMH//PfI5N3L4f3L7pjZlNnA9Prdgt7D/pz879qZw8vXxdXfm5ubnsz73dzY3MPc3svo1/79leaG3f30y/38xN3bwd3Cwtr63MvZzsPI4undgpzJ/ZXsnJ6dwp76lfXimMOC7OWf38bJ753H6uvH9Zjm4OmV2f/M+sDD3Pfv6/nV/eaCwsLXhv3d3PjXnd7Izvuczsae+cn6mJrK4cje+9j0wuPfhtTA3Z7DlcvGwO6UlJ79zs/d6pzm3frGwsTLgtqV6vzfy5nHnPSC/ZXs6fz65sPAwM7f6+qVx+zrxOv15+zl+ILh/9TF2fvYys/H2+vXx8Tsgpnr/Ybexv3Zxs7Fwtf59cTKwp/73/X8/tX83M7K4Jn82Mv73vfnht2d2//Fx8aZmJzehpTew4KY5pXvwZ6dmP/83d3O1N/f593XnuPi/NTlxdro6ePcmsrr3MrIxtyb/Jzg7/3ow+nn2tvqy8/c4OWdnfjclJj83O7Z78yGy/ebwPnE7ILa7NyZgsPf/saf38vZnZzX+fr5z/v15uX948ziwMmd15uYmMrLxuPgyeWZ4JrAmOqb+Z/E19+b+5zVxPuClezC+N6CmMz0/p2exJ3YnpTm2pif/8HB+sPu2Znn98jDxt2bwcCZ6v+f//rDyObV9Zya28mc2Nr7zNTd58T5msbm7Ofq24b4y9fiyfzM69f5+5z9+OXi5Jjry5n5ypXHw8GG6t/KypXm2didm+ie4ciV6dji3PqGnv7Xy5XsyMbg9JzchtWUx9XC1MTIgpzPycDnxcrlmfTLhsjF153L1er39ZzF7+bZmN+bwOeCnc/onp7i2frGmvqVw5XV9ciaydTXnsnAyt2d4/3/wcTVx9fXzpX/5OeGwP3aneXZ/93C38Xr4/qdmvvo7uXEyODl5eWb6f3d3J/rn5zehsPU697G2fvGyczA28ney5Xs1Ibp+Njq5pz4ncvBncif4f3lm+OGx4L9z5X34uH/msP/w+iYxPSGwsD759/628z92fzEw+7u9d7lw8PD2NjI+sDbx5j43fnF6+H7mvjf+8/Z/9X96+75wfjI/OL7htjv3PvMz9fO4fXB5sz0hv7Xzvna2df/2Priw8+Yx/vZ+8ecxP/g5Jvi5uSU/OSZ5sjoy9f1/uvIz+nI38H6/vvB+/3+7v/bnt3Fw+yb6e7Kysvh/obPm+LX3sbe/f7c1N3Jy53n5Oyaldib7N3H6eWY9JT0n/nZzu/8yOPL5sbMz8aey/j7nOnr/5+Ux/6d3/zu5szo5uzI/NXHxOX7zsn939/59OT02/rrzsrmyvfXlM7m/dX0w4Lm4+zc1Mrj4N/BmJnA9+nalebslMvc793Vn+//mJ/X+5zh4Oj6zN777tWCyf/u+YKZxMvd3Mfp6/n4nMfpzN3CnuuG/OyV35v/m/vJwPfUye6e+fjK5djZ3djb6tiVw+jinuLPxuP4++z//5vcwpnAguDf3fef2/382vXUwMPY5/T4lfmVz87mzvr+4vTq/cPH/+nV79+ZzMCY2vic4Muc6+PswuWG48rqz4b05Z2d2/ib3NeZ99rbneeCwdzH6pX/m4LrxJnExe7+7OaY+oLI3vj5mpn54srCwsnEypnox/3Y3/XYxJnr2Pvc2Nzh/ev94NTeyNvBwc7DnYbh3934lfiY5sz8n53418qG+eqVz+zGzvXgxcr+/dzJ/M/Jyeb6xcr82ev41+Lv2sT/xpvpner51Orb39fL3Pqb+NSdxcLMx+7DxNTn+/jDmJXH3/qZ38Te2/309N3B1drv2sr37MCUx931nsXf45nAwMzBwcL6/Ovm3cLJ7unVx8fh2MTd+c/J68yb+vr79/Sdyffd/sjI4Mbm3MOd7saVgsufnMP0ycnP4c/O6t/Mn8LGx9z84u7D7PiG+u7/1/fHhvzq7uCV152c793kzMjqwvrOncrG7tnG5+TX/svE7O/D9cj1z5zV3/fl3Nzintfn7vnVy+rDweTYy/zeyMOcnMafndebw+qem8n0+Pjs+c6f6vvfy9fu2emd1NnV6duewePs78ic7/7bwZmexdzY+57elOLI4syV4fjY/8bd+dz36ob6+crplcnhycvY3MnD5p+b78z74tfYyOL8gvXC/cL91Z39z8+Un//e/p3bxseUm/r/+/WYmOebzIb6xtnZ4s6cydqVlMWC2pv7zoLEms7FlOCb/cPg+tXEzJrm1Zz+yP33lZz1/cmZ/+L0w93B997D3IL11eOC7uTendn3zubfx8HIzN3Dy8bgmPfHmun/78/16/7n1Z7q9OHhx+adnffUgob0gt7HlZTOntvh/OT038vsweXqyP/m5eHZlZ79/ZXgzMXd5Pfs/svf3eDB+MLUzJyb1cvqwvmG+8mU79vvxcv77OP+ycKC4pXV5tyax+fhxOj0xMX1xt74y+f/lOKYlNffyJ/d4+P6wsb/4unD/dvUnePL/cDM9+PDnZ2VlNfF6+Ld4MLkmf+b2cPs5Zmb59qU+d6U4uf+3sae5cWG5N7B2t2YneeZ2tWcwdjCmuf+2/We+/mV5sLezuSY6vr438PF5cL9+JvL2cGf5+bm3sPYn4Lhx/mfm9vZnOmYlNjC/ebX5fz+/uzI9efg7Mj5mZjf5dfOw+/i4PSd4Yafn8TP1evImZ7m/ubd2cjXmsmU3PThxcHA3+786/iUx8Wf9YLs4vXH29ze35jY/pmezJj5++P+mv3n+NfZ+PmYz+fJn5T5ntrg6fv9/v3o+eLY2P7f/tTF3e/dn86c5u/v29qG7pT0nM+V1eHU39zG3Yba6srlhv/v1/3s6trq+8TOmduC9OXF68zL6Nziwtjj49v+wt+byOrd5MDM3d2f+5/Jxcbe6NfK7Ibb9fvCyOf9xeP53ZnOx8/6n8Lrx+j55ILr5+DsnPnK5eaY9JmYxpiZyMXV3N3JyprCy9raleHvzpmYnvqUz8r41/ib5YLs5ODu6NzH9P382NXn75rm3f3d3NzjnJqYnuvI58DIm/Xc29/3zpX5hvfg/OCUycvnxpnP/ZnChvfDm8rF4cyG2v7mnJ/P6sLq1/j73OaV4frX99f4m+f32ub4wu/j7/Tn197mmvva/uac1+fi2JnVnZ7h3uHJlML6+8yCzNn77tzolZ7d18bHn+Lj5MHP6eT1mfn54+jUw+/X3dvHntnL+fr4ndXYnPni9OD0x8b03t3lwv/clNncz/mf25nF+vvJ2t3ZlOTM2fj9n9zi4vfb4Zna4JiC18nL1Z3Vw97Py9rB7PX97Ob+z/v5wsjk55yY2ujO58bg/v77/pvUwMDJ/ObI/9nr4obpyJXhmvSblfrJ9Nfj//vdmcju/sP6/+7Lmcr/yt/U1ZrM48+C9c/G+5rr9/eYm8/PnPfm4Pv74eTGxd2ez9j84Ojf15rOlcn/x/7f28zc2MHhzpib/O7+wMfFxuD0ysXn+/vayMrsmsyfn//5y5r/nsj+4cn79ePpzOrH9Nec2f/hyv/jnPzFx4ad+cr0msfi2cnmyeT7/t7Y58bAxf7mxMWV2OeezJvp4u7BweDYw4bD5vnZ3/7P4eTk3Z7KnMLj6cLp/sHh/+vM3+P1+OrF3OvHxdzY3v//hubmzsjc48L5yObi3cTHx8bB5O7U697p29SYzNni4dqf3sSf/t7d+J7r+fXm4v7q/sLZlP/qmeXG4sTGysOd1Pzs/5vo5dzj+5T4nOn17tX4ycn4lZjq/MLI9fjczuiC9fqZ2sPl+sjGxtyZw8zn+sb738Hc5pzr38fh5Pue++ud4uf09Jjh7MnJwML75cf8nN3MwpWbx+Ta6tndx8jD6+KY5t7gysfi6ZydycrGws/P6Oz3xeWGncjL6JrDhtuV2e/Pm8Hg5sHnnfjc98LY58H57OzL4v3a4uCC9fWc2dn0w/XX5sHUwoLJ9dz/3M7chpTh2MHF3ez42ePK38WVmdrfzPjd3cjaxuzGzNWUzubEyJn5/fXU1Nzsxe7Cw+vXmcvPmM7Z4PvlyMPcwvuZ6vv17srixeX1nP3Y6dzj68/f5uSG7vrB3NTLnpzD7OSGw+nH+pz72ffL3uH7wcPf//jmyuHj+dji6vfs4obsyPSG+sDO35TJ5uH4mcPZz/We+OPUy+mdytXdxMz5+8/3n9ye4+nL192Y+8rFzJjkm/fayszL1M70+uPd7PjHhvr/w+XX/eH6neuc6PuawcbF1+buyvXmlIaf/snnmZWUm/rM+vrC7JXC6Znu1efi+cr05d3d1Z/P2vjZ3P7d/O7+3cH0xuCblfzH7Jj37P34w+Wd6sCG65nA2MzO/trF4tTs5pSf++Ll1J361M7amZXZ5ujD9+zb9cHM2obJ2sT/zuHH+5zglf7b6pnK9eri+s6V1Yb6wNj6mPmcycLEw//b48zuw+jOzMPCwvWUw5XOgsfC4eHY7tzBw8zB3NyczNnE/cTFwNra1ZrL2IL56sGf3dj32ePawd38msDBweTJ++eY38P53ZiY2cHin5v//tnmmJ3im+X5+uSC/uH4md3/+9n655zvnZ7a1Z7u6sbYwcrczMz5xczA3N3g1eLpxuSGzu/Fm+jjnJTEyebJ7/j5nNidwtX9leyenO/gzP75/fjhx+bLxdflnZyf3N+U6tzj+dr+4+TeytrIwu6V2svVmMybz+vEx9/d2dT4wfz56+Hn5t7bwd7g6Mvonv3l1+SC5frIw5ze2JnKnJzmyv7C5v7cwP/Z+Mj0lZno4NrAyMDo2cLX5v7pnuzc5cDhzu707Pye7sLKmZzd3eXHxuTU4sjgxuX9nJ2a+uvkw9n82Ov5+fjZ/cb398rEx8WUyPSd3J6b2tednOaU+ujn6Pjb7pnVne+b45XZ7Jzf3NzB+dT795/dwM/EyP3Zw8Lpx5ydws/V657u58rdwPjGxMHZ2pmYyOPpm/zZ9MCcmcibyNv++czalJnmmsrA3p3ry+Hh/vqU5sHD9MPX58T8wPmc/enDw4b62c/v2eHOnILh/fz46fz4x5Wfw8HO+JT9x4Ls7+L86ZXFxpua+tiC+fj4zNef2J76lNzB+ZXglZXlw9jdgsXpy+7dhvyc2/Wa3J6ezuf54+fO4cqa5cHB5Njl5dTi4vrGlZvZ6NSa2dzf3sCU6Ofs19fbz9ff7Nnn99X3+pv5/Jvk/v34xsjFxcfensXf/9rL68nPw+H43v2V7MX6m/2Zy9/kmYLG3Z2c+Pze6p7K6f/6m5z4z8fd4/rexp3bmdTOxZTr6tz438zYgvvv1/r7nM/n1cnd95/9mPed/cn39J7v9PfX19ecnJzD6vf6/+vqmPiVnOWf3f7pn871xufgy5/3+t2e3Pua+JTk25Xsw57Ez9nm5uOU2tScmsPGwePulcafy/f4/OjLwdz1lMrf7N3hnd6d+emCxdvq+8ub35zlnOyc+ZzE28CazMzsnZzHyNzCmd3i+e7E3dXq9YbP7Pf9nOLH4+P0yYae/87+6pnB6uX919zfyuWZ69nM5vnVlJTV4/jgn5nnwv3q3ZTkyNTD/uuYncnFytyZ5/n519zL/PyGnP7Z+crZ+Nnl+cecwMb7/ZXs1ejM6ZzBm97B/cb+nsSemNfD7MGV15XB753Z+cjqlJru4/36nPvb3Zz49+H++ZX1lcrLmJvq18/8/uL9x+OYxcvbxeTU78ebw//M3vrV+8uC/8HVnsOU1eiYw+ve/934/p/Xguzgwcie9+Dgwf/Y18/e7NThwf3ky/7qwc+Gz/Sd4Nzjlfr4y87d4cH4y5nA/+CChuH+mZTGwpmf1+P41N7C/fTK95zUyOLU+JjVlMbGw4LV1+j3hvrj593H6pXM5Z7h/J6VmObF7JTH6Jvf4Of5mcOc58rf+M+bxOf9xvr7+5Tp4fjey5jszOWc4pXcm/SC7/yd6Mvdlengy9fP9eT17sHE6ubM15+Z5d7X/8GVy5Xs+MnOx8vMmPqZ9MPF+YKV7PnK//z91J3Dy9XIzvv3n8n9gszDlJ3a287V75T8mvnbysbL2ejimPXu2d+d4Mad4P7Vysfh/52bwuCC4On568zclfj9xcf1mMHX4fj725/M6+CCye/H78nK/cb+/dzjzuTf1fj15srA2ePP+OzVnO6C7+fnhtSZ5OaY/fT36v3fwujhyc6e3NudzvTn/Jvg+pXew5n718fh95vszsXXlNnh5djY987p1+6c4sH05syd2O7P+NfiwdXIgs703PyV2cX3yc/n+Pvn5sj/49jiwdXVmP/b99/3+57I3c/K9+vH/MrX+f7Y6/rg6JT5w/nv+vvYnM/O+eX/+tjd3NTd2ufnzMPFmdvL7OX5/Nya+/v9+fjeyd/ZmtyVzsjp/eDDguzv3f31nuzUzszp5cT0mOLCwPTP2pz9+9ns5s6c+Mzo7JrGnOrA3dv4mPrd6+TA6NTan/js6/rd5O+axfjI4oLB78Tf2/jgn8vh3pTsw8L6mZju/dXP5ZjMmNX1yN//y5zg++fpw9/a+NTphsDFm9zr6vnXnMHs+uzXneybzOmC7Obd4Jr6neud/e6e3f7m6eDY3OPMhuvb/u7MntyYys7k3/fB5c7k/MKC4frB//Wc6Nzl1/eY3fziy9Xi+YL9+P/879Tq2Ov/5OmV7oL4m5nb6+fB/MLd9/3gxtXa1+nF6+7C1cT6+936mcCYhsDIn9j355yVwuLv3+fqyv7Z/prA5unI48nP2tj4z5zq2c70nMbp55jMmcbo6sLHyt704Z3B4Nn5+dz75JneldvD3dXe+f3Z2NqcnJjg5Mbf5Mjqw93G/YLP4v7sy8vF7PSC/f7P9Jjlxd/k9fXl2tjpypTgmJz36pqZzPvZx5+fm52Ymf3g2JX43//3mMPuxujm4pjv19/J9M+czOD9ycDGn/rG+ILL2Mf+mf6e++6enerExu7b4f7bzv7p6p7FmtnB2Z2a3MSf6//G1fjm3Nub+9z45dX+/ubayP/UyIbu4u//mveaxpvsz5+fxsDX2Zn7++fOnsXc+N2bxduV7MnMyM/n5veG5cfL5dqY6uL81Mjb+fvAyO/r19n1xZ7Oydqey8nJ/PT3nsrhnZvB7vfl7Mba+ceG5Mbsy/X7//XmmtnY4c7Z+/j+lffM3sPgxeHD59T5npyVwPvg+c6cx+mU5sT1/sbs+oaZlena68T/2Oji5d372dnZ6c/EzOLolMbl4PXj4pn63s7U+e/b1fvb48nL4d/M35zv6N7r/fif2OvrysTvldzk1crV2erC4sj85piG2Mbc3MfD7ur6++X43sjd5eTD9d7f9/XF/fTd/emfnPqGmvzFm93uzMPX6/3j4uDpmeCGwOz938L5mdWG5djV5vXM+f3m59/Oweri4MDD/P3n5MvLxOLgw/r5xuLAlcadmcT/z/z+7P7G+NvM2e/V4sb11/rp4Nf5xMrl+dma3Prc79ue5cv+/efr25XVmMKZ9MGG48Da4JuU3Ibs48bGn9ne+N/1/8HmxN/O/sH1/f3KmcvF1OKe+8fHnZyY5dnImeTP6cjB2OPG2dnmx/zZwOebnO/44v3Lw8X8y8bb4fvb+P2Uwu7/4fXozNSd3/34w5qa3+fax5iZmpvnm/TU6uSZwNTFwPXPmufj+c77guvihubO6uDYndqZ1N3a++PmmMTa4sPLw574xNWC6MCGmu7d4cTkmsDh9+X649TAgtrvnOng4Mfk6ejpnZz5w5TCyJv45Zv92evl9/Sb7uKc/e+Y3uad2ODr2s7ow+Xh/f3l2Z2c+tia39n99fXc39znm8rX1Pn+6vXXy4ad6c7ay9rVwv/rlN7fzOOb+/Xh/J2b2/jv+v3nyMPo/5v3mMvBwsfv2MSb9+ncw9SZ/viYypj16sCbwMH0w8Ti/d3u5efj3efjxOzMhuPY+8j16uKcw9vjyfz7xvid6Nfs3M7F/s7KmOru6ZvKx+TklOnCms/Y68zA2NnG/OH42vvM3MDv4sjr+uzn9f3Zw5XH3f7Fx87r+drGlYb85d+bzPT949zMyJTh+fqaxcbc3cz64sPU4svs1dr6hsKbzIbZlOWYxtTX1PXp+sHM+tfk5OPY45rHx+r6wcPB3P//9+fs5Jie797iydvs/ODI+Pvr1ZXV2P7m4vz9wuPowprZ+f/Y7PyYlMjoztn/mZv65ZTj6+f86eXalcvpm4af3v3+nZmVlMPmxdXm/8Pe/fzLxd3G15T419nh/v/43OPMlf3D3+vu4t7/+MfL75/A3NzIwvnExcbp9JvHwv+U48nkmMDHzv3q/t/pwv+c6sH79+rCm8Xn9NfKydWbx9jj5Z7c7Ora79TVnJ2bxt754dT+65/4w8nvx+Cc2e6UxOTFmt7/9dz03Jjr+uP3/5XM5sjHx+r5x5399fjA2p76/sbH7tzc2erI3NmbhtWazMqehvf13ZnCyPWexNX9ndXc6e/4yPnk+NTq+ZzllZThwfTK9/no++LC4+adlf7hlJ3p4cvhztr73ePk9JvIlN3PnsPFwd3b4unU2ebGyuTXlfXcy9Sd4sjfxtzM3MzIwu+Z5+vV2siehsP5+PT76PeYxPzpm5uZ15zl6P3hxNTX2dSYzN7A4PvO+p/o3PX75Njvz5n0mZjg3Pjs7s/p5u6Gntfp+Z3glPjezP346Ib16vrqyOjJ1OCUlcznms/c3pqUxcP0mMzC2ZqGyZ/U/MWYw4LC9f7X5fj9+d2Uw+Dp3cb05ejOzoL1/9/36Pn5+9nU2Nzmy+bdm8+a/eqe9N6e4Yb854bY3+fM9Onc3cz6z+vawujHwfjGhuXf75/l/eabmN3uy53A28X4xobr/+me6Mz+mPjXmPv17O/7nOeYyuXGy93d/J7r2feb9+/j/NX+1NWYhuGZlcbpmPSbzJid4pmZ3OLclZ/1mcjl5PTVw+TkhvrH48Sew/+e4t/j5+PunOD+y5z56Jjv5cLL/Judxtfi9PfE5Onh1NrrwNqegv3KxZXc9Mbg//zo/dzu+8Da/deY2MX03uPV35rvzufl+ef4w+jG+enm/ceG/5SU4OOa2+b76MzU4JrI++L9xfTOhuj0ncnY2cDCmsHu1NnV1dTg4MT+597ogv2cnd37yJ7f18yd/Z/O4fqdhs6Z9dz93Z/i3Nvd99vp+ObMz9zd3puYxsmfyeL4+P3++Jrk2cHd4/vjleGdmsLv+9Tq/Pf1w8rO3szlx+TP75jl+eroxcDgxvzlwfn/x+nVw9zj7tzAxvf3xvjdlfXf3+b5lcbcws75yOCVldTL2Ojr4enOwtzp6f7Bn5jOyt+Z2snjwenb35rm7t74y+XGye6f79zbmNz3nJjKzMTi19/G5eSd+sfq3dz5z+n74enF753ZxJ3X5+n3z+PkztmfmsLB2Nzm6un/4Nv85+b+29uV/fmbm/rC55vE/s/FxMD3+5qC69Sd4MbA5pTZ+Zn/6sHq6PTix8PA/uKGyeHBmcaY4v3P/sf+w8ns15WVmuPYwdXanpXkmvvj2sfu7uec+9Tb4cTnnePcguTa9+Lf6Jju3Mj6wpT42unG78iC+JvHmOLj55jX6PvY6N345trbycDuwp3gyd3d7+TsxNXF6+X5w8P6xP/FyPfi+d/499WbzJzGxv38y8fd/tn3+Mnd+OnGnNj0mtvm3Onc7sv8zJn9+OKf/8bK5dzglMnO3syG+Pf06Z6c+PX7mOzV7Nznx9nq3dXV5d/fwuP3nMXA+8jbmcyb+eX01eT86/3UnJ3q7MLl3dzg7vf37OCZnJzJ9eTs9cb99fj/yP3/xMLG2uLryN2bw/jP+tfl55TF1JyU3O/Y9MT55cju4NT82drc/vjl6P7i2oKV7P/q3tXk+uLs7v75x+re+OianZWZxvnF18rH6enk5OTa/P/f2/n7792YyOP4x/3C6urJ4PfJ4f7Kxtzj45X63Z/+7+jA3t6c2t3Cy+LB3deY9+Weyvz84+nY7Nyfw5vX2fz1m53Y2czX/+P53MjklfXkztjY4+7myJ36wZ3028j0x9rDnezi/d/f+tee/8HpxfyY5+bv/ML76/vs5cfD+Z6Z2sia5Pvu+9nA1ZnH257/6d7j5tn43f/17vnmzsrolcTj+s+Zy52U/frI5IbamvfIn/j4+PjOlZXM2MvFzN3lwODC/dj1+v3+5c+a+/jV+5XJ//7E6v7p4uzU/s789MmG28v5/8vrxd352ZuV1MGG7srY5ufg/8OZ+OHv2suV7NjD+N752veY9f+f9P/83fv+wf/c4+7jlePO4vfm+uXuwvjd+dvs+MbD1OvIm+SCx93/+8Hr25Xs3O/mncPB+f/C9MT5lJjI2MuG3+LG2OrAwMTg+NTC1Jjn5uDihtv5w8TX3sHjnPXmwNic2OjJ/+P+xfX64cSG6sjr3sbO55qG2N36gtnfn/jP5OPawt/5+diV4Mzj/9zcwf7H6PfP/Zqe+dvfmOXkyebd++jb5tnm+fv+3Of9lezc/OzhnJ6YlcrJncz/gsKClPvg38DumPnM5ObJz8DF/eH6weTkyOnJmtvj/ZnL/9f1wMnU3s+V4OXo/cSZ/P3YhpmYm/n9mvmUn9/m38/B3sHCm8rj//3k+9z83e/UgprizsjK1P3Vnceex8vrneLa3MjU5+bI4+eeldT5/dXr/uz75dmenPXjy8jPwpTh5/zZ+/7u6vyYxvnn2p7X5cv+n/qb6f3g9MTf6Pua5OKf/ujK+t3B+tiC+PrEnuvg+8aYyebGxNid3eL03dzm7tvl+/XL7MTCzt6f753lmJuY2J7axf/cnf3u4drXz8jJ5+f76t7g5vz+7P7C+JjB+cPv74bFneuegt7mlZ/hzsn//4LCm8Lg58nAx8HmzuDL78PGnujO5u/HnpzCn/eG9cvD6eTZ3Nyb4NX+gpqUnfSYmu/325vO+eL04+HumMLOx/z/w9rfn+P4moLc38H8nZWC7/j4wduVn8P3n5jr2puZ+Zjo6ILkmZzEmJr12Pqfz/niwcuUw8Tf5pzb5O7q/OjV1ebO3tXVm97r7Ib/ncmf59idmuje2fXp9OfkzMSbnMTF99yexdTG7pTI7v39nsfDwPr9wuDJ4+eUn9/mn9jcmN/FztzA/sz6/8TX1NTZw+LEmMvv3Zqb2cyYwfzp49nB5NjP98bD5O7Ywdf0nN3v5+Df4dSZ6tfZ4p3X797mmJyen97jn9iZ/MzA2PrFwtX+ncPi/MbD18Tg/dfs79WGm+L11+LA9drd2en++/jBnMDk5tqY+/z/nM7H35Tvgv3+z+n51/vZzMSdnfn+2+aZ/+CUn/3Zn5zJyenP79mez9nj/uHXxvrk1OLVgs/0xpjPmMjD3u/fm+md+sac186Z5cHH3sLUnvudhsjg+pTl5/jX+JyU/JqUx8mG68n9157/+fjZ++eU3MTf/OLj+dTnlMvPmJvGnMn//9fr9/Ta28Dl3PnU1ZXVnp3qwpiC5s/Ky+fH5+/klO7ihsT7+f/v+OjG9+/U4uf+3Zjg4+f3+s/Jy8z63evp3PzJ6dvl4uCfwczB5+Ph1eXc5+vI/On92sfcyfnA2Oj8+O7j+s/smOiV2fyc6Mn7+MLE/8TnzvTkm5WGhsTh/J3B4MD37MTKlJ+YxpvZwejb5c/6xfzsntWc3ubY/PTF+J6GlJzC4JrK6Z3n1cOf6sDm6uLA++Lvm/7Dwcf9++r55eGf5JjKhobKldnr6/j8yM/5xuyZ1O7ixZzbzNzVguTm4s7B6dTnlOPg5+v1nZuUxZ37n9/KmJzKxcX1++bC3/X65JSe3fTc/t/nxPvX7JnUyvSV1ZrolJXI2NjB78TGxeCfyOvD6u784sjpn+XXnN/I5sL52+vq/Ozr1PnHnpzhzMb/m8/X95jb3pXu9M/X4PeC6Zzi3J/66MD0zvra75/O2ezjguTu5pTG69X/z8TlzuXH6+Hk98j568vK+JTOw4Kdycz+nobcgvzo68Hd/Nn9/t3B3cTDnt3D5+L++ZvJ78efneHcmPrBwPfH1c7n4viZ2Njin9ji3pTjmcKZ3Z3czOPv/sPox5SC/ub93PXo6/razPvr6dXoycbG5Pj05PXl3d/I4vnD1cfG2v3P+M/i2cr+4vSd2/yG/+vs++nd2Z7Jwcn/3N74gun72sqCycbi5fWY44Lfw/vKn+KbnfucxOCd6Mfsx8bU4P3E6tzjx8Dm2ded+dmU2sDd5/vGx8HG+Z74meLZ28rb/tmcxMfP1Z/GhvTH/pn1ncXIwcTo2Mnd/cOZ1c6U//yfm8LugsybyOL5w5SZ38T/y8aelOPpm9v36+P43pz//PX36vzL3v7o98eG9OLpx5j3nd76nsjOxP/cz8XEyOjo7N7r2puGgsLJ4snf3M/3yezl2fvaxdzAmPTFz+7+lYbCmf7Iy53X387j1/rlmcri1ML7nszV3J+elf3V5J3s7+Ka5Ib6y8Pumvia/9vg9M7anfTfmfvl49z71eTagtTHw8ebzPvP3//u69Te3s+dmsfB2v7c++eC6MzY4sfd9/f378TDwd3n++Xo7OqZ7tqU+5nY29TvnfXA3ZTa/vyV4/fs2fXuypnL5t/kxsvk5NeGnMPZnp3n4pn+n5njxubly+vO153JzMn5gs/7+cPLler948H/+cbGmZiYlOPr95/mnfTH/OT+6+X96t+Y3ZTGz/jf2sud1dnYwsLl1cHMxMbi/8Oe7OL91JzoxpXqm+7CxODZ6/j74Jzjw+TIw8b1x9rLmefs/Zib15rI6Mv568vM64LAyPXD7v/L/9T399z43O/f1d2bn5WZlZX5/9jX9/Tl4tj8yufi7O7J9ZT7hu+G6JXUxtjHnP2V7NSexOjPguHG/uPvmMvp7ubEwPT7++X62OvP7+TX2sObmZ3ux8LU2PTj+N/5nsOUwujPm+P5x9Xe75nV+Nyf+pjU/5XMnev4+5T/6P791Jza3OH79fzf1f6dxpX0lPrH5oLa7JT1/MDX4ZXM+5nZ3vjX/PeY4OSc5/fbwP7Ox5Xj5pTLmfSalcz82fv6xNjGz/2ew+fP+N2Cwp2d2uzB6/vmmej4gv3G5Jji9Oyb1f/s/N3+2OvVnsyG5Oj7xpX39fWd5pjGhsDf7Mva357Yn+7h7/jK5cL+3eWU4//DlePJnNXh1f74+Ojmxsn35sHrgt/f/cPs3d7c3p/L7uv32sTO34KdwcjvxePOleSYycnO7u75xpTJ4suG2uuY74L6153uyNjn2OGG/Jzh3YLp1Nzk78HY4Obphurkw4bIxOjJ697+ydTM/cv8yN3E1eru+dfFwurHm8je5J3o95mVmeLYxsDOzuLI95z32e/Zy8yU38XonJ7Yncn/5P2G6Zj09ZX++YLs7pzV3+PUz/nC1O/++Pv9xcj8lcTA6suGwsf57+X/+OPn3+P958+YwILfy9jKw4bFlPjE3tqbwe+e+9zL5uad4Onsys7n1Mif4sjd2eP03934yurmxcDuw8LX39rhhued1fvAlJzHydud98zMzOvegtrvmubg3svL7IKcne/Y4pjhnPXohsn1/ubphtflleyC4f6Um/razPXnn8P74suV+J2VnOWd78rv1dz5z4KV7M7m2PzC/eiCxOfO2J/B3eTBwdjJn8LM4eTXmPTnxsbVlcXc7+H9zMzJxObM7sze5Jv9+OPa4YKd4deC6Jvq3tfi1fef4eDI3efUyffs18fB153umOLenN3h4+/96JTChsv3lejE75zb5NTP/O+Yw9fZmP/hgv7r/Jngy+jezs/L3v/c6/WV79+Y+uz94Myf3dz79+iZnP2C7OfMw/jr2dzM3PnU3MjvmPqa6//U5df9z//O2eH5z4bX+tzcmMzV1eb168bMwO7A18/Gz8n75ef82t79x/75wN399JmczPvE2/vE2JTb3M//2O7Hx/7E3MaV3PrIwPzOzsvC2proypnkhvrcwN+ayfn6x+6e6s/X3MaU5szolP2V+cnb3dec5d3MhvvnytTL3Jya4eXU7IKUyIbZx+aZyuf/w5vmz/n4z8rPxNiC+djXnsTllcfEz53K4t31zszHw5vOwtnunpqG28PFlJTE3sn1/u6a+pvEw/vc6tuG5uPAypnelf3O5cHDmfnX75j31cf7gp2GmZTe9Z7Pm5z++/jglOn95ZjY4JmZzs6Gy8LJyPXj2/XI29zV5/7q/Zr17NTB+v/G1N3vmOjozNfL2cDAnP/uwt3P1eP32tWZ3dz63MHV2umc1O7ggufYyNvDnv71guziwOjfxO/549TuxMb7553vldf54pT8/+rFxt3V2uOaz+TmnefU6/zuw8bCn/jiye796uHvn+WZzviGmffPw8nmwZWd9cDL3MLBmOvAmMPfn9rpx5ub6cjmw8XA5uLfysbe++Tv6OTVmJnM/O/01P2fxNflwcLnz/3rwN2f1ff3z/n3wOP09fTglZXC5tz67NXD7NrJ5JSGnvXY/c6U/PnOmsfj4NjL2OmZ++XU+M7Z/+DChtfE/sP13cPM/8bB7s/Ewe/A3+bZyfzrzpTk3NXp6uDhm935/P/Z6Jre2s6C2OPJzJj76Prh2eHL4MvFgveb1MXCzJvmmPvJ/PvhwOXkxN2V95jv15SZlYbC5ZydwprKnuXI2df5/ef1nM7X2uDOx8T0mYbKgtzJ4e7Z6ezY6uz06cDOlYbI2Mn/yffDhurrxMOV/P3gy+Gdnc7B+N3m3/qZxdnm6+GGmvflzPvX4sni6vXm4JuCx+nfx/TM+Mzn69zpnuL3hvjd78Te3Mz6ntrF5Zn6wezU3ubD4cuYx531ldeV2ezd95vA2cHnwfTZxpXB5fzI2urY6Pj3ydv4w/vKyOjY1NzfycGG/sbF+N3+1cvl+NfozsKcmoL4m8DUwZ7o9ezKycH91+Ls6O/Uyc7p/u/8y+CZz9vv4fSd4//M5sPJ45mZwtzmxtXl7Ozg6vr7x53lndT9393F3Jnd4ZjOmOfq//vH997G78j+5uL+yuzIyuzs5dnd2tuU6pT/+/jInOHk68fC4c/q7pj95+Sf5JjemJv31YL96sXimt/fz8nB+vzVncXpnJ3A+MXPwprZhp2YlOzv1OXdw5ibhsb0y97++eT+x+CYzu/b/f39huSGw9Th6erl1Mr+3+T1/ZqVlJ7k/5j9nObCm9T6w+Lvlc7LmvjPyemC3ZWU/8n3nJX798j61N/M/Mzq/ceb++vn3OTm3Nvq+fv4zOPkyoLb6ILM9ZvJgsD91JznxMD6yZnd+8zj1MDLxfSZmOXfwv/Pm9TMxdz73OTqmfX1m5v0/dnjxNv06fvcwJ/73YaU4+7bm9nXm8bJx9/59Mng58v+/MH07puCzM/slfzf5OXKz87J5OP0n/Xv9J372OPKyP+C4Mz768jc/9nl7+jc3s6U6cbpleP8zMzi9+jn4d3v5cPnyPnBgpTJ6+bDz5TY3cLV5/31+/nC/5Xg3szs3Mvf3OPl/vrm69jnn9yb3seUwdTo+IL95f354vfG957f/PWUwePg2J/hydTMw9rEzJ+e49+GmPzJgtru5MrU4+nk2sTCm8jI3c/91eL8ztjL9OnC/ded+9nBx9qdyfnL9/nr7OnB5v/61JqGnpXklIbY28Pbzt786Pji5OTs4OHl6ZXm3P3BnobYxePJ+vvsmdjq+ebeyPnp38f8m8Xk/p6U1Z3B2seU5OrUw9vr1MLO1OLgzu7AwNfZ5dnIw5qC5tXl2JT7lN7Y+//4xOf0+8j8leDMx+7V353ux5/s2uP/6d/0lZWYm5ucnMf1wcHMxMKb2u7Z//rC3OL3x5r61M7XysP62NnY5PTl4cObm8rGnt/o9MHcxs7E7ODinuSbnc/ExZiV/erD357qwp/+6cbom9eYx+j05+eG2MTb3OjG9/jihuHj3vz+3czUweXnnOaYmOX9/Mf16sLX7+GY2eHk1//31N/3mN+G6sL9y/Xa5+X5wdza15uc5O776eHkxNXH3cnn6+np29mC1eGe/8z0/d7C357c3PXFmcvnw/3q4OXc7PnX6sPlz9vEmOvuyv7+/pn61Pzo6+rH9Pn/7Iabw8PH++HH+s6b99TD/vrI9OrX2c/8nujsgtuY2p3B3svD3cni2uuc+djjgp6V6eXC3OHVy9id+MfU3+nP4Z7s75SG6+LvwZTUwtragun4hsGVz5rj5uzB+ffM2MHa4M744dyf/fXs5JyY3P/U3+/Y58XH2OnXnOLE3JzJ/OXAzsOczpiC/fnF293qwZWe/OjD1JTbyO6dlOTdysDC2dqdgv3E+eXd9YLs4pz99N6bx9SY3NTGwJvFnsXk2sv4yuXvnNyfhuTmxMuCmtiems+bzuPX+/rGzODshpj0ztnIzvXq+4bv2svB3OaVx8qU+cLGlOTr4JjC75WC+t7r3Zv4+e7v//7ow9WC4MjD+J7F2OT+3sz5yePn+sPk78zm3MTOyeLD4M7Z/JuCy9iZwOrmwJX76MyV5/jB9fvgx5jH9cDa+djix+jL5JvUnZ/76ufun8jC4sTqhsHe3u/7+N7Gw9jl2euegp7048DX5N/X5ZmUmdvimc/G/t2C25rC9/381Jzl64Lj2eyaxcib//j9wfXMn+SelfeZ25jl+//emf386ZXjzMXYy+H1wZTinMXi1J/U757Dle7v9djB+dfK3d7syZiCzOXcmc/E3JznlcCC+PXZmODPy4LVndj17pX16t3n6NnU3OfFgsf06ZXj7sjh4t7r2fefyJv8+fielNTc6cDLztrBwOD/y8ve3f/d1/3Y9JuG9ILglfrJzpjl9JT5w/rvnZyVy8v+9/6c5urO7MbA4M7X3/f0xNWcnt3m+sLc+pnMyMPGwf2V5ILfwpTPlN77xtfmnPjU/P+U2uqZwIKdndXamu/d3Mv7gvfP5tjiw8fB69/42NmdlMb7xcvo7pmbw//invrqmfvcxcLMztzFm+KY2uPi+9ve4+/v2pXr4t/g2/3HxuXoyeXk7+Xo/P7YzsjY2YLkye/6nZTcz/We54Ln5cLihuXg3crd+szY6srFyN76ncLc+MT+3s/X+v2a4uDhhuXL+NSYnPv+9N3M7tX41fjd1Mz7+Jn775rFyJ/Ly/iGmJ7YxcLa6fuc6M71wt/lwMvC4sjBwJjPlcrH1+XPm//dy/+Y+drfhuyYw5XZ4vfZgu7e5PSbw9/sntvs2N+e/cj0z+KC//7P98/8mN6a1OHcgszi6Oqd4cX95uXc98LC2OSYzsHEmveC34bixOb4yNfh5cTMmpzOwcibgpXs2J3Pytnky/nulcHl2Pnd49jImN/V9cKdzpz6+MTP3+Xo4uzL4cHX/Zmb6ZiclZXA2Mbq5d776MTV+IKY4duZ7Pqamf/qyMHq6YL0zJ/H2/vL1NTF19zJhpyd+N+CwvrBytnG9+eV3uTi4dTVmuyV29z8yeaUy/Wcycn42/ic2fnj+NfU4PrI/vvU1ef9y+ec6ZzGzobY3prjmd/j+cWC2+HnmczI7Nns6NX9+ejU5uLh5+qa+drUx9/q7pjUyPyUycnqwPvrmfjiy8GdnOXn5+rbwerJ6d3I5N7D4u/K3MD4z+DX1OXn4snJ9PTqzpnV38zDxOHo9OrA6c/Zx9zP3/vf6+zg/8rK4+fHwZXFm8P54emV487Anuzs5sbVyNXh38v66N3r/vTGmuGf2fie1Jjh/viC7tzKzvje187GxPWc55yb1J/j2Yaez/Wf2+nPz/rCmcP44JXexJnM+8eGndqU/c+dnd7I5Yad5OHvz8bh/+GUwuTp7/rq+8eCxM/e14aez/jbyeqG9OHO1ZXC/8DmwOWbhsLG/f39/MX/ns/flMnPnMPp+Nndm8HElODX3YLl35n/28792t3g3MCenszD/MvZ1crF2MSVn8/32cPAyN/B+5jpwPXUgp+Yw8/91eWc5+LLxuPIz+OZz8XA2MH74/r7z+yc6Jjpy9ra1YLewsKC/fX9yOqY55qYzt3nmJjn7+7f6NXkms7/6vmc55rZm5v53IbCmZ79wuPumcXE/ufj3sXv3Pnf7vnr3vSb2sHZ3pTDy9uZgseY+YKC9w"))
local function swap(frame, image, props, radius)
for _, ch in ipairs(frame:GetChildren()) do
if ch:IsA(__D("+cjV2eHMz8jB")) then ch.Visible = false end
end
props.BackgroundTransparency = 1
props.Image = image
round(mk(__D("5MDMysjhzM/IwQ"), props, frame), radius)
end
swap(logo, icon, { Size = UDim2.fromScale(1, 1) }, 9)
swap(fab, icon, { Size = UDim2.fromScale(1, 1), ZIndex = 41 }, 14)
swap(art, big, { Size = UDim2.fromOffset(190, 190), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), ZIndex = 85 }, 12)
end)
if not ok then warn(__D("9uPo9Y3l2M/wjcHCysKXjQ") .. tostring(err)) end
end)()
setLocked(not K.unlocked)
end
local okUI, errUI = pcall(buildUI)
if not okUI then
warn(__D("9uPo9Y3l2M/wjcjf38KNw8yNxMPZyN/LzM7Il40") .. tostring(errUI))
say(__D("6N/fwo3DzI3Ew9nI38vMzsiXjQ") .. tostring(errUI):sub(1, 60), true)
end
task.spawn(function()
local last = os.clock()
while running() do
task.wait(5)
if K.unlocked then
local expired = not keyOk()
if not expired and os.clock() - last > KEYSYS.Recheck then
last = os.clock()
expired = not (K.data and validateKey(K.data.key))
end
if expired then
clearKey()
if K.onLost then pcall(K.onLost) end
end
end
end
end)
if qot and canFS and isfile(__D("4+j15djPg8HYzA")) then
pcall(function() qot(__D("wcLMyd7Z38TDyoXfyMzJy8TByIWP4+j15djPg8HYzI+EhIWE")) end)
end
