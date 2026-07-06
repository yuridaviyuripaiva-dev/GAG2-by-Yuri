-- ================================================
--   Grow a Garden 2 - Script GUI
--   by King_Yuri
--   Executor: KRNL, Synapse, Fluxus
-- ================================================

local Players        = game:GetService("Players")
local TweenService   = game:GetService("TweenService")
local UIS            = game:GetService("UserInputService")
local RunService     = game:GetService("RunService")
local RepStorage     = game:GetService("ReplicatedStorage")
local Lighting       = game:GetService("Lighting")
local WS             = game:GetService("Workspace")

local LP   = Players.LocalPlayer
local Char = LP.Character or LP.CharacterAdded:Wait()

if LP.PlayerGui:FindFirstChild("GAG2GUI") then
    LP.PlayerGui.GAG2GUI:Destroy()
end

-- ==================== CORES ====================
local C = {
    BG       = Color3.fromRGB(10, 14, 10),
    PANEL    = Color3.fromRGB(18, 26, 18),
    CARD     = Color3.fromRGB(24, 36, 24),
    GREEN    = Color3.fromRGB(80, 200, 100),
    DKGREEN  = Color3.fromRGB(40, 110, 55),
    LIME     = Color3.fromRGB(140, 230, 110),
    WHITE    = Color3.fromRGB(235, 245, 235),
    GRAY     = Color3.fromRGB(130, 160, 130),
    TOPBAR   = Color3.fromRGB(12, 20, 12),
    TOGOFF   = Color3.fromRGB(40, 50, 40),
    RED      = Color3.fromRGB(200, 70, 70),
    YELLOW   = Color3.fromRGB(220, 200, 60),
}

-- ==================== SISTEMA DE TEMA ====================
local themeItems = {}
local themeToggles = {}

local function reg(inst, prop, key)
    table.insert(themeItems, {inst=inst, prop=prop, key=key})
    return inst
end

-- ==================== ESTADOS ====================
local autoSteal   = false
local antiTheftOn = false
local antiAfkOn   = false
local spamCollectOn = false
local hitboxOn    = false
local antiHitOn   = false
local hitboxSize  = 10
local noclip      = false
local speedOn     = false
local speedVal    = 30
local bindingKey  = nil

-- Teclas configuráveis
local keys = {
    toggleGUI  = Enum.KeyCode.Q,
    autoSteal  = Enum.KeyCode.G,
    autoCollect= Enum.KeyCode.F,
    speed      = Enum.KeyCode.J,
    jump       = Enum.KeyCode.K,
    tpBase     = Enum.KeyCode.H,
    tpGears    = Enum.KeyCode.N,
    tpSeeds    = Enum.KeyCode.M,
}

-- ==================== SPEED HACK CORRIGIDO ====================
local speedConn
local speedAttach, speedLV

local function cleanSpeed()
    if speedConn then speedConn:Disconnect() speedConn = nil end
    if speedLV and speedLV.Parent then speedLV:Destroy() end
    if speedAttach and speedAttach.Parent then speedAttach:Destroy() end
    speedLV, speedAttach = nil, nil
end

local function setSpeed(on)
    speedOn = on
    cleanSpeed()

    local char = LP.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local hrp = char and char:FindFirstChild("HumanoidRootPart")

    if hum then hum.WalkSpeed = 16 end
    if not on or not hrp then return end

    speedAttach = Instance.new("Attachment")
    speedAttach.Name = "SpeedAttach"
    speedAttach.Parent = hrp

    speedLV = Instance.new("LinearVelocity")
    speedLV.Name = "SpeedLV"
    speedLV.Attachment0 = speedAttach
    speedLV.RelativeTo = Enum.ActuatorRelativeTo.World
    speedLV.ForceLimitMode = Enum.ForceLimitMode.PerAxis
    speedLV.MaxAxesForce = Vector3.new(15000, 0, 15000)
    speedLV.VectorVelocity = Vector3.new(0,0,0)
    speedLV.Enabled = false
    speedLV.Parent = hrp

    speedConn = RunService.Heartbeat:Connect(function()
        if not speedOn then return end
        local ch = LP.Character
        local h  = ch and ch:FindFirstChildOfClass("Humanoid")
        local r  = ch and ch:FindFirstChild("HumanoidRootPart")
        local lv = r and r:FindFirstChild("SpeedLV")
        if not h or not r or not lv then return end
        if h:GetState() == Enum.HumanoidStateType.Dead then return end

        local moveDir = h.MoveDirection
        if moveDir.Magnitude > 0.05 then
            local flat = Vector3.new(moveDir.X, 0, moveDir.Z).Unit
            lv.VectorVelocity = flat * speedVal
            lv.Enabled = true
        else
            lv.Enabled = false
            lv.VectorVelocity = Vector3.new(0,0,0)
        end
    end)
end

LP.CharacterAdded:Connect(function(char)
    task.wait(1.2)
    Char = char
    cleanSpeed()
    if speedOn then setSpeed(true) end
end)

-- ==================== SCREEN GUI ====================
local SG = Instance.new("ScreenGui")
SG.Name = "GAG2GUI"
SG.ResetOnSpawn = false
SG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
SG.Parent = LP.PlayerGui

-- ==================== JANELA ====================
local Main = Instance.new("Frame", SG)
Main.Name = "Main"
Main.Size = UDim2.new(0, 370, 0, 520)
Main.Position = UDim2.new(0.5, -185, -0.9, 0)
Main.BackgroundColor3 = C.BG
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 16)
local MS = Instance.new("UIStroke", Main)
MS.Color = C.DKGREEN
MS.Thickness = 1.5
reg(Main, "BackgroundColor3", "BG")
reg(MS, "Color", "DKGREEN")

-- ==================== TOPBAR ====================
local Top = Instance.new("Frame", Main)
Top.Size = UDim2.new(1, 0, 0, 72)
Top.BackgroundColor3 = C.TOPBAR
Top.BorderSizePixel = 0
Instance.new("UICorner", Top).CornerRadius = UDim.new(0, 14)
reg(Top, "BackgroundColor3", "TOPBAR")
local TFix = Instance.new("Frame", Top)
TFix.Size = UDim2.new(1, 0, 0, 14)
TFix.Position = UDim2.new(0, 0, 1, -14)
TFix.BackgroundColor3 = C.TOPBAR
TFix.BorderSizePixel = 0
reg(TFix, "BackgroundColor3", "TOPBAR")

local TopAccent = Instance.new("Frame", Top)
TopAccent.Size = UDim2.new(1, 0, 0, 2)
TopAccent.Position = UDim2.new(0, 0, 0, 0)
TopAccent.BackgroundColor3 = C.GREEN
TopAccent.BorderSizePixel = 0
reg(TopAccent, "BackgroundColor3", "GREEN")

local function lbl(parent, txt, size, color, font, xAlign)
    local l = Instance.new("TextLabel", parent)
    l.BackgroundTransparency = 1
    l.Text = txt
    l.TextSize = size or 14
    l.TextColor3 = color or C.WHITE
    l.Font = font or Enum.Font.Gotham
    l.TextXAlignment = xAlign or Enum.TextXAlignment.Left
    local key = "WHITE"
    if color == C.GRAY then key = "GRAY"
    elseif color == C.LIME then key = "LIME"
    elseif color == C.YELLOW then key = "YELLOW"
    end
    reg(l, "TextColor3", key)
    return l
end

local AvatarBorder = Instance.new("Frame", Top)
AvatarBorder.Size = UDim2.new(0, 48, 0, 48)
AvatarBorder.Position = UDim2.new(0, 10, 0.5, -24)
AvatarBorder.BackgroundColor3 = C.GREEN
AvatarBorder.BorderSizePixel = 0
Instance.new("UICorner", AvatarBorder).CornerRadius = UDim.new(1, 0)
reg(AvatarBorder, "BackgroundColor3", "GREEN")

local AvatarImg = Instance.new("ImageLabel", AvatarBorder)
AvatarImg.Size = UDim2.new(1, -4, 1, -4)
AvatarImg.Position = UDim2.new(0, 2, 0, 2)
AvatarImg.BackgroundColor3 = C.CARD
AvatarImg.BorderSizePixel = 0
AvatarImg.Image = "https://www.roblox.com/headshot-thumbnail/image?userId=" .. tostring(LP.UserId) .. "&width=150&height=150&format=png"
AvatarImg.ImageColor3 = Color3.fromRGB(255,255,255)
Instance.new("UICorner", AvatarImg).CornerRadius = UDim.new(1, 0)
reg(AvatarImg, "BackgroundColor3", "CARD")

local TitleLbl = lbl(Top, "🌿 Grow a Garden 2", 14, C.LIME, Enum.Font.GothamBold)
TitleLbl.Size = UDim2.new(1, -110, 0, 20)
TitleLbl.Position = UDim2.new(0, 66, 0, 10)

local UserLbl = lbl(Top, LP.DisplayName, 11, C.WHITE, Enum.Font.Gotham)
UserLbl.Size = UDim2.new(1, -110, 0, 16)
UserLbl.Position = UDim2.new(0, 66, 0, 30)
UserLbl.TextTruncate = Enum.TextTruncate.AtEnd

local SubLbl = lbl(Top, "by King_Yuri", 10, C.GRAY)
SubLbl.Size = UDim2.new(1, -110, 0, 14)
SubLbl.Position = UDim2.new(0, 66, 0, 48)

local CloseBtn = Instance.new("TextButton", Top)
CloseBtn.Size = UDim2.new(0, 26, 0, 26)
CloseBtn.Position = UDim2.new(1, -36, 0, 8)
CloseBtn.BackgroundColor3 = C.RED
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = C.WHITE
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 13
CloseBtn.BorderSizePixel = 0
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(1, 0)
reg(CloseBtn, "TextColor3", "WHITE")

-- ==================== TAB BAR ====================
local TabBar = Instance.new("Frame", Main)
TabBar.Size = UDim2.new(1,-20,0,36)
TabBar.Position = UDim2.new(0,10,0,78)
TabBar.BackgroundTransparency = 1

local tabNames = {"🌾 Farm","⚡ Player","🗺️ Teleport","⚙️ Config"}
local tabKeys  = {"Farm","Player","Teleport","Config"}
local tabBtns = {}
local tabFrames = {}

for i, name in ipairs(tabNames) do
    local key = tabKeys[i]
    local b = Instance.new("TextButton", TabBar)
    b.Size = UDim2.new(1/#tabNames,-4,1,0)
    b.Position = UDim2.new((i-1)/#tabNames,2,0,0)
    b.BackgroundColor3 = i==1 and C.GREEN or C.CARD
    b.Text = name
    b.TextColor3 = i==1 and C.BG or C.GRAY
    b.Font = Enum.Font.GothamBold
    b.TextSize = 10
    b.BorderSizePixel = 0
    Instance.new("UICorner",b).CornerRadius = UDim.new(0,8)
    tabBtns[key] = b
end

local function makeContent(name)
    local f = Instance.new("ScrollingFrame", Main)
    f.Size = UDim2.new(1,-20,0,372)
    f.Position = UDim2.new(0,10,0,122)
    f.BackgroundTransparency = 1
    f.ScrollBarThickness = 3
    f.ScrollBarImageColor3 = C.DKGREEN
    reg(f, "ScrollBarImageColor3", "DKGREEN")
    f.CanvasSize = UDim2.new(0,0,0,0)
    f.Visible = name == "Farm"
    f.BorderSizePixel = 0
    tabFrames[name] = f
    local layout = Instance.new("UIListLayout", f)
    layout.Padding = UDim.new(0,8)
    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        f.CanvasSize = UDim2.new(0,0,0,layout.AbsoluteContentSize.Y+10)
    end)
    return f
end

for name, btn in pairs(tabBtns) do
    btn.MouseButton1Click:Connect(function()
        for n,b in pairs(tabBtns) do
            TweenService:Create(b,TweenInfo.new(0.15),{
                BackgroundColor3 = n==name and C.GREEN or C.CARD
            }):Play()
            b.TextColor3 = n==name and C.BG or C.GRAY
        end
        for n,f in pairs(tabFrames) do f.Visible = n==name end
    end)
end

local function applyTheme(newC)
    for k,v in pairs(newC) do C[k] = v end

    for _, item in ipairs(themeItems) do
        local ok = pcall(function()
            item.inst[item.prop] = C[item.key]
        end)
    end

    for _, t in ipairs(themeToggles) do
        if t.getOn() then
            t.frame.BackgroundColor3 = C.GREEN
        end
    end

    for n, b in pairs(tabBtns) do
        local active = tabFrames[n] and tabFrames[n].Visible
        b.BackgroundColor3 = active and C.GREEN or C.CARD
        b.TextColor3 = active and C.BG or C.GRAY
    end
end

-- ==================== COMPONENTES ====================
local function makeCard(parent, height)
    local card = Instance.new("Frame", parent)
    card.Size = UDim2.new(1,0,0,height or 48)
    card.BackgroundColor3 = C.CARD
    card.BorderSizePixel = 0
    Instance.new("UICorner",card).CornerRadius = UDim.new(0,10)
    local cs = Instance.new("UIStroke", card)
    cs.Color = Color3.fromRGB(50,70,50)
    cs.Thickness = 1
    cs.Transparency = 0.5
    reg(card, "BackgroundColor3", "CARD")
    return card
end

local function makeToggle(parent, labelTxt, onToggle)
    local card = makeCard(parent, 48)
    local l = lbl(card, labelTxt, 13, C.WHITE, Enum.Font.Gotham)
    l.Size = UDim2.new(0.65,0,1,0)
    l.Position = UDim2.new(0,12,0,0)

    local bg = Instance.new("Frame", card)
    bg.Size = UDim2.new(0,46,0,24)
    bg.Position = UDim2.new(1,-58,0.5,-12)
    bg.BackgroundColor3 = C.TOGOFF
    bg.BorderSizePixel = 0
    Instance.new("UICorner",bg).CornerRadius = UDim.new(1,0)

    local circle = Instance.new("Frame", bg)
    circle.Size = UDim2.new(0,18,0,18)
    circle.Position = UDim2.new(0,3,0.5,-9)
    circle.BackgroundColor3 = C.WHITE
    circle.BorderSizePixel = 0
    Instance.new("UICorner",circle).CornerRadius = UDim.new(1,0)
    reg(circle, "BackgroundColor3", "WHITE")

    local isOn = false
    local hitbox = Instance.new("TextButton", card)
    hitbox.Size = UDim2.new(0,46,0,24)
    hitbox.Position = UDim2.new(1,-58,0.5,-12)
    hitbox.BackgroundTransparency = 1
    hitbox.Text = ""

    local function setState(v)
        isOn = v
        TweenService:Create(bg,TweenInfo.new(0.2),{BackgroundColor3=isOn and C.GREEN or C.TOGOFF}):Play()
        TweenService:Create(circle,TweenInfo.new(0.2),{
            Position=isOn and UDim2.new(1,-21,0.5,-9) or UDim2.new(0,3,0.5,-9)
        }):Play()
        if onToggle then onToggle(isOn) end
    end

    table.insert(themeToggles, {frame=bg, getOn=function() return isOn end})
    hitbox.MouseButton1Click:Connect(function() setState(not isOn) end)
    return card, setState
end

local function makeButton(parent, labelTxt, color, onClick)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1,0,0,42)
    btn.BackgroundColor3 = color or C.DKGREEN
    btn.Text = labelTxt
    btn.TextColor3 = C.WHITE
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.BorderSizePixel = 0
    Instance.new("UICorner",btn).CornerRadius = UDim.new(0,10)
    local bs = Instance.new("UIStroke", btn)
    bs.Color = C.GREEN
    bs.Thickness = 1
    bs.Transparency = 0.7
    reg(btn, "TextColor3", "WHITE")
    if color == nil or color == C.DKGREEN then
        reg(btn, "BackgroundColor3", "DKGREEN")
    end
    local isAccent = (color == nil or color == C.DKGREEN)
    btn.MouseEnter:Connect(function()
        TweenService:Create(bs, TweenInfo.new(0.12), {Transparency=0.1}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(bs, TweenInfo.new(0.2), {Transparency=0.7}):Play()
    end)
    btn.MouseButton1Click:Connect(function()
        TweenService:Create(btn,TweenInfo.new(0.08),{BackgroundColor3=C.LIME}):Play()
        task.wait(0.12)
        TweenService:Create(btn,TweenInfo.new(0.15),{BackgroundColor3= isAccent and C.DKGREEN or color}):Play()
        if onClick then onClick() end
    end)
    return btn
end

local function makeSlider(parent, labelTxt, minV, maxV, defV, onChange)
    local card = makeCard(parent, 64)

    local l = lbl(card, labelTxt, 13, C.WHITE, Enum.Font.Gotham)
    l.Size = UDim2.new(0.65,0,0,22)
    l.Position = UDim2.new(0,12,0,6)

    local vl = lbl(card, tostring(defV), 13, C.LIME, Enum.Font.GothamBold, Enum.TextXAlignment.Right)
    vl.Size = UDim2.new(0.3,0,0,22)
    vl.Position = UDim2.new(0.68,-12,0,6)

    local track = Instance.new("Frame", card)
    track.Size = UDim2.new(1,-24,0,6)
    track.Position = UDim2.new(0,12,0,40)
    track.BackgroundColor3 = C.PANEL
    track.BorderSizePixel = 0
    Instance.new("UICorner",track).CornerRadius = UDim.new(1,0)
    reg(track, "BackgroundColor3", "PANEL")

    local fill = Instance.new("Frame", track)
    fill.Size = UDim2.new((defV-minV)/(maxV-minV),0,1,0)
    fill.BackgroundColor3 = C.GREEN
    fill.BorderSizePixel = 0
    Instance.new("UICorner",fill).CornerRadius = UDim.new(1,0)
    reg(fill, "BackgroundColor3", "GREEN")

    local knob = Instance.new("Frame", track)
    knob.Size = UDim2.new(0,14,0,14)
    knob.Position = UDim2.new((defV-minV)/(maxV-minV),-7,0.5,-7)
    knob.BackgroundColor3 = C.WHITE
    knob.BorderSizePixel = 0
    Instance.new("UICorner",knob).CornerRadius = UDim.new(1,0)
    reg(knob, "BackgroundColor3", "WHITE")

    local drag = false
    local hit = Instance.new("TextButton", track)
    hit.Size = UDim2.new(1,0,4,0)
    hit.Position = UDim2.new(0,0,-1.5,0)
    hit.BackgroundTransparency = 1
    hit.Text = ""

    local function update(input)
        local rel = math.clamp((input.Position.X - track.AbsolutePosition.X)/track.AbsoluteSize.X,0,1)
        local val = math.floor(minV+(maxV-minV)*rel)
        fill.Size = UDim2.new(rel,0,1,0)
        knob.Position = UDim2.new(rel,-7,0.5,-7)
        vl.Text = tostring(val)
        if onChange then onChange(val) end
    end

    hit.MouseButton1Down:Connect(function() drag=true end)
    UIS.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 then drag=false end end)
    UIS.InputChanged:Connect(function(i) if drag and i.UserInputType==Enum.UserInputType.MouseMovement then update(i) end end)
    return card
end

-- ==================== FARM LOGIC ====================
local function getBounds(obj)
    if obj:IsA("Model") then
        local ok, cf, size = pcall(function() return obj:GetBoundingBox() end)
        if ok and cf then return cf.Position, size end
    end
    local minV, maxV
    for _, d in pairs(obj:GetDescendants()) do
        if d:IsA("BasePart") then
            local p, half = d.Position, d.Size/2
            local lo, hi = p-half, p+half
            if not minV then minV, maxV = lo, hi else
                minV = Vector3.new(math.min(minV.X,lo.X),math.min(minV.Y,lo.Y),math.min(minV.Z,lo.Z))
                maxV = Vector3.new(math.max(maxV.X,hi.X),math.max(maxV.Y,hi.Y),math.max(maxV.Z,hi.Z))
            end
        end
    end
    if not minV then return nil, nil end
    return (minV+maxV)/2, (maxV-minV)
end

local function matchesMe(text)
    if not text then return false end
    text = tostring(text):lower()
    local n1 = LP.Name:lower()
    local n2 = LP.DisplayName:lower()
    return text:find(n1, 1, true) ~= nil or (n2 ~= "" and text:find(n2, 1, true) ~= nil)
end

local function getMyPlotRoot()
    local userId = tostring(LP.UserId)

    for _, obj in pairs(WS:GetDescendants()) do
        if obj:IsA("Model") or obj:IsA("Folder") then
            local ok, attrs = pcall(function() return obj:GetAttributes() end)
            if ok and attrs then
                for k, v in pairs(attrs) do
                    local key = tostring(k):lower()
                    if (key:find("owner") or key:find("player") or key:find("user")) and
                       (matchesMe(v) or tostring(v) == userId) then
                        return obj
                    end
                end
            end
        end
    end

    for _, obj in pairs(WS:GetDescendants()) do
        if (obj:IsA("Model") or obj:IsA("Folder")) and matchesMe(obj.Name) then
            return obj
        end
    end

    for _, obj in pairs(WS:GetDescendants()) do
        if obj:IsA("StringValue") or obj:IsA("TextLabel") then
            local ok, val = pcall(function() return obj.Value or obj.Text end)
            if ok and matchesMe(val) then
                local ancestor = obj.Parent
                for _ = 1, 6 do
                    if not ancestor then break end
                    if (ancestor:IsA("Model") or ancestor:IsA("Folder")) and
                       (ancestor.Name:lower():find("plot") or ancestor.Name:lower():find("farm") or ancestor.Name:lower():find("garden") or ancestor.Name:lower():find("island")) then
                        local _, size = getBounds(ancestor)
                        if size and size.X < 300 and size.Z < 300 then
                            return ancestor
                        end
                    end
                    ancestor = ancestor.Parent
                end
            end
        end
    end

    local char = LP.Character
    if not char then return nil end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil end
    local closest, closestDist = nil, math.huge
    for _, obj in pairs(WS:GetDescendants()) do
        if (obj:IsA("Model") or obj:IsA("Folder")) and
           (obj.Name:lower():find("plot") or obj.Name:lower():find("garden") or obj.Name:lower():find("farm") or obj.Name:lower():find("island")) then
            local center, size = getBounds(obj)
            if center and size and size.X < 300 and size.Z < 300 then
                local dist = (center - hrp.Position).Magnitude
                if dist < closestDist then closest=obj closestDist=dist end
            end
        end
    end
    return closest
end

local function tpTo(pos)
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    hrp.AssemblyLinearVelocity = Vector3.new(0,0,0)
    hrp.AssemblyAngularVelocity = Vector3.new(0,0,0)
    local wasCollide = hrp.CanCollide
    hrp.CanCollide = false
    if hum then hum:ChangeState(Enum.HumanoidStateType.Physics) end

    hrp.CFrame = CFrame.new(pos + Vector3.new(0,4,0))

    task.delay(0.3, function()
        if hrp and hrp.Parent then
            hrp.AssemblyLinearVelocity = Vector3.new(0,0,0)
            hrp.CanCollide = wasCollide
            if hum and hum.Parent then hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
        end
    end)
end

local function firePrompt(obj)
    pcall(function() fireproximityprompt(obj) end)
end
local function fireClick(obj)
    pcall(function() fireclickdetector(obj) end)
end
local function fireRemote(name, ...)
    local args = {...}
    local containers = {RepStorage, RepStorage:FindFirstChild("Remotes"), RepStorage:FindFirstChild("Events"), RepStorage:FindFirstChild("Packets")}
    for _, c in pairs(containers) do
        if c then
            for _, obj in pairs(c:GetDescendants()) do
                if obj.Name:lower():find(name:lower()) and (obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction")) then
                    if obj:IsA("RemoteEvent") then
                        pcall(function() obj:FireServer(table.unpack(args)) end)
                    else
                        pcall(function() obj:InvokeServer(table.unpack(args)) end)
                    end
                end
            end
        end
    end
end

local fruitNames = {
    "carrot","strawberry","blueberry","tomato","pumpkin","watermelon","apple","corn",
    "potato","pepper","cactus","bamboo","coconut","mango","grape","mushroom","cacao",
    "banana","orange","pineapple","melon","cherry","peach","pear","lemon","lime",
    "onion","garlic","broccoli","cauliflower","eggplant","cucumber","radish","beet",
    "rose","sunflower","cranberry","durian","papaya","passionfruit","kiwi","bell pepper",
}

local fruitExclude = {
    "sign","placa","board","mailbox","mail","npc","shop","loja","gear","egg","pet",
    "expand","upgrade","fence","cerca","decor","lamp","bench","stall","barraca","crate",
}

local function looksLikeFruit(n)
    n = n:lower()
    for _, ex in ipairs(fruitExclude) do
        if n:find(ex) then return false end
    end
    for _, f in ipairs(fruitNames) do
        if n:find(f) then return true end
    end
    return false
end

local function isPlotOpen(plot)
    for _, d in pairs(plot:GetDescendants()) do
        local n = d.Name:lower()
        local okL, locked = pcall(function() return d:GetAttribute("Locked") end)
        if okL and locked == true then return false end
        local okO, openAttr = pcall(function() return d:GetAttribute("Open") end)
        if okO and openAttr == false then return false end
        if n:find("gate") or n:find("door") or n:find("fence") or n:find("portao") or n:find("porta") or n:find("lock") then
            if d:IsA("BasePart") and d.CanCollide then
                return false
            end
        end
    end
    return true
end

local function isFruitCollectable(obj)
    if typeof(obj) ~= "Instance" then return true end
    if not obj.Parent then return false end
    if obj:IsA("BasePart") then
        if obj.Transparency >= 0.9 then return false end
        if obj.Size.Magnitude < 0.15 then return false end
    end
    return true
end

local function stealOthers()
    local char = LP.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    local myRoot = getMyPlotRoot()

    local targets = {}
    local collectWords = {"harvest","pick","collect","steal","colh","gather","take","pegar","coletar"}
    local ignoreWords  = {"mail","box","sign","placa","quest","notif","reward","claim","gift",
                          "shop","loja","gear","egg","pet","expand","upgrade","npc","board","open","enter"}

    local function wordMatch(txt, list)
        txt = (txt or ""):lower()
        for _, w in ipairs(list) do if txt:find(w) then return true end end
        return false
    end

    for _, prompt in pairs(WS:GetDescendants()) do
        if prompt:IsA("ProximityPrompt") then
            local at = prompt.ActionText or ""
            local ot = prompt.ObjectText or ""
            local pn = (prompt.Parent and prompt.Parent.Name) or ""

            if wordMatch(at, collectWords) or wordMatch(ot, collectWords) then
                if not wordMatch(pn, ignoreWords) and not wordMatch(at, ignoreWords) then
                    local part = prompt.Parent
                    if part and part:IsA("BasePart") then
                        local plotAncestor = nil
                        local ancestor = part.Parent
                        for _ = 1, 8 do
                            if not ancestor then break end
                            if (ancestor:IsA("Model") or ancestor:IsA("Folder")) then
                                local an = ancestor.Name:lower()
                                if an:find("plot") or an:find("garden") or an:find("farm") or an:find("island") then
                                    plotAncestor = ancestor
                                    break
                                end
                            end
                            ancestor = ancestor.Parent
                        end

                        local isOnMyPlot = (myRoot ~= nil) and (plotAncestor == myRoot)
                        local plotIsOpen = (plotAncestor == nil) or isPlotOpen(plotAncestor)

                        if not isOnMyPlot and plotIsOpen then
                            local dist = (part.Position - hrp.Position).Magnitude
                            if dist < 400 then
                                table.insert(targets, {prompt=prompt, part=part, dist=dist})
                            end
                        end
                    end
                end
            end
        end
    end

    table.sort(targets, function(a,b) return a.dist < b.dist end)

    for _, t in ipairs(targets) do
        if not autoSteal then return end
        if isFruitCollectable(t.part) then
            tpTo(t.part.Position)
            task.wait(0.3)

            pcall(function() fireproximityprompt(t.prompt) end)
            for _, c in pairs(t.part:GetChildren()) do
                if c:IsA("ClickDetector") then fireClick(c) end
            end
            task.wait(0.2)
        end
    end

    for _, rName in ipairs({"Harvest","HarvestCrop","Collect","CollectCrop","Steal","StealCrop","Pick"}) do
        fireRemote(rName)
    end
end

local function getMyPlotBounds()
    local root = getMyPlotRoot()
    if not root then return nil end
    local center, size = getBounds(root)
    if not center or not size then return nil end
    return center, size
end

local function fireAttack(targetChar)
    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
   
