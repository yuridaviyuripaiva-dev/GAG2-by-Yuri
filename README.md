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

-- ==================== LOG DE USO (Discord Webhook) ====================
-- Cole o link do seu webhook do Discord aqui (Configurações do Canal > Integrações > Webhooks)
local LOG_WEBHOOK = "https://discord.com/api/webhooks/1516177223739244694/raZSi2bJ20f7KjFwFyFi7qzgtO2AJg4URR3yfD3ONsFLAimwxWITVIVbBInoN81UalQt"

if LOG_WEBHOOK ~= "" then
    task.spawn(function()
        pcall(function()
            -- Idade da conta
            local accountAge = "?"
            pcall(function() accountAge = tostring(LP.AccountAge) .. " dias" end)

            -- Tipo de membership (Premium/None)
            local membership = "None"
            pcall(function() membership = tostring(LP.MembershipType.Name) end)

            -- Nome/versão do executor
            local executorName, executorVer = "Desconhecido", "?"
            pcall(function() executorName, executorVer = identifyexecutor() end)

            -- Quantidade de players no server
            local playerCount = #Players:GetPlayers()

            -- Avatar headshot (thumbnail = canto direito, image = grande no embed)
            local avatarUrl = "https://www.roblox.com/headshot-thumbnail/image?userId="
                .. tostring(LP.UserId) .. "&width=420&height=420&format=png"

            -- Avatar corpo inteiro (aparece como imagem grande abaixo dos fields)
            local avatarFullUrl = "https://www.roblox.com/bust-thumbnail/image?userId="
                .. tostring(LP.UserId) .. "&width=420&height=420&format=png"

            -- Link do perfil
            local profileUrl = "https://www.roblox.com/users/" .. tostring(LP.UserId) .. "/profile"

            local payload = {
                username = "GAG2 Logger",
                avatar_url = avatarUrl,
                embeds = {{
                    title = "🟢 Script Carregado - Grow a Garden 2",
                    color = 3066993,
                    thumbnail = { url = avatarUrl },
                    image = { url = avatarFullUrl },
                    fields = {
                        { name = "👤 Usuário",        value = LP.Name, inline = true },
                        { name = "🏷️ Display Name",   value = LP.DisplayName, inline = true },
                        { name = "🆔 UserId",          value = "[" .. tostring(LP.UserId) .. "](" .. profileUrl .. ")", inline = true },
                        { name = "⭐ Membership",   value = membership, inline = true },
                        { name = "📅 Conta criada há", value = accountAge, inline = true },
                        { name = "🌍 Idioma",      value = tostring(LP.LocaleId or "?"), inline = true },
                        { name = "🛠️ Executor",    value = tostring(executorName) .. " v" .. tostring(executorVer), inline = true },
                        { name = "👥 Players no server", value = tostring(playerCount), inline = true },
                        { name = "🎮 PlaceId",     value = tostring(game.PlaceId), inline = true },
                        { name = "🔑 JobId",       value = "`" .. tostring(game.JobId) .. "`", inline = false },
                    },
                    footer = { text = "King_Yuri Script Logger" },
                    timestamp = os.date("!%Y-%m-%dT%H:%M:%SZ"),
                }}
            }
            local body = game:GetService("HttpService"):JSONEncode(payload)
            local req = (syn and syn.request) or (http and http.request) or http_request or request
            req({
                Url = LOG_WEBHOOK,
                Method = "POST",
                Headers = {["Content-Type"] = "application/json"},
                Body = body
            })
        end)
        -- erros são ignorados de propósito (não quebra o script se o webhook falhar)
    end)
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
-- Registra elementos da UI para que possam ter suas cores trocadas via applyTheme()
local themeItems = {}      -- {inst=Instance, prop="BackgroundColor3"/"TextColor3"/"Color", key="BG"/"WHITE"/etc}
local themeToggles = {}     -- {frame=Frame, getOn=function} (cor "ligado" do toggle)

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
local bindingKey  = nil  -- tecla sendo rebindada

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
-- Usa AssemblyLinearVelocity direto no HRP, preservando Y (gravidade/pulo intactos)
-- Sem LinearVelocity constraint = sem conflito com hitbox expandido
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

    -- Mantém WalkSpeed normal: é o que faz a animação de correr tocar certo.
    -- A velocidade real extra é aplicada via LinearVelocity (força física), não
    -- via WalkSpeed nem via troca direta de AssemblyLinearVelocity (que conflita
    -- com o controller do Humanoid e causa o bug de "andar duro/de costas").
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
    speedLV.MaxAxesForce = Vector3.new(15000, 0, 15000) -- Y=0: gravidade/pulo normais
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

-- Reaplica ao respawnar (um único listener)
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

-- Linha decorativa no topo (gradiente visual)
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

-- Avatar do jogador (ImageLabel com headshot via userId)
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

-- Título e subtítulo à direita do avatar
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

-- Botão fechar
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

-- Trocar aba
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

-- Aplica um tema completo: atualiza C e todos os elementos registrados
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
-- Calcula um "bounding box" aproximado de um Model/Folder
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

    -- 1) Atributo Owner / OwnerName / UserId em Models/Folders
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

    -- 2) Nome do objeto contém o nome (ou display name) do player
    for _, obj in pairs(WS:GetDescendants()) do
        if (obj:IsA("Model") or obj:IsA("Folder")) and matchesMe(obj.Name) then
            return obj
        end
    end

    -- 3) Placa/sign com o nome do usuário, sobe até achar plot/farm/garden/island pequeno o bastante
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

    -- 4) Fallback: plot/garden/farm/island pequeno mais próximo do personagem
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

    -- Zera velocidade e desativa colisão por um instante: evita o personagem ser
    -- "lançado" pra fora se a posição cair dentro de outro objeto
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

-- Lista de nomes comuns de frutas/colheitas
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

-- Verifica se um terreno/plot está "aberto" (assume aberto, exceto se achar indicador de trancado)
local function isPlotOpen(plot)
    for _, d in pairs(plot:GetDescendants()) do
        local n = d.Name:lower()
        -- Atributos explícitos
        local okL, locked = pcall(function() return d:GetAttribute("Locked") end)
        if okL and locked == true then return false end
        local okO, openAttr = pcall(function() return d:GetAttribute("Open") end)
        if okO and openAttr == false then return false end
        -- Gate/porta/cerca com colisão ativa = fechado
        if n:find("gate") or n:find("door") or n:find("fence") or n:find("portao") or n:find("porta") or n:find("lock") then
            if d:IsA("BasePart") and d.CanCollide then
                return false
            end
        end
    end
    return true
end

-- Auto Roubar: TP nas frutas de outros jogadores com base aberta (sem checar horário)
-- Verifica se uma fruta ainda está disponível pra coletar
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

    -- Coleta TODOS os ProximityPrompts de colheita de QUALQUER plot que não seja meu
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

            -- Só prompts de colheita/pegar
            if wordMatch(at, collectWords) or wordMatch(ot, collectWords) then
                -- Exclui coisas que não são frutas
                if not wordMatch(pn, ignoreWords) and not wordMatch(at, ignoreWords) then
                    local part = prompt.Parent
                    if part and part:IsA("BasePart") then
                        -- Acha o plot ancestral (pra checar se é meu e se está aberto)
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

    -- Ordena por distância
    table.sort(targets, function(a,b) return a.dist < b.dist end)

    for _, t in ipairs(targets) do
        if not autoSteal then return end
        if isFruitCollectable(t.part) then
            -- TP até a fruta
            tpTo(t.part.Position)
            task.wait(0.3)

            -- Dispara o prompt
        pcall(function() fireproximityprompt(t.prompt) end)
        -- Também tenta ClickDetectors no mesmo objeto
        for _, c in pairs(t.part:GetChildren()) do
            if c:IsA("ClickDetector") then fireClick(c) end
        end
        task.wait(0.2)
        end
    end

    -- Também tenta remotes genéricos de colheita
    for _, rName in ipairs({"Harvest","HarvestCrop","Collect","CollectCrop","Steal","StealCrop","Pick"}) do
        fireRemote(rName)
    end
end

-- Anti-Roubo: se alguém entrar no MEU terreno, dá TP nela e bate automático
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
    local thrp = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
    if hrp and thrp then
        -- Apenas gira (não reposiciona) pra não conflitar com o TP feito em antiTheft
        local lookCF = CFrame.new(hrp.Position, Vector3.new(thrp.Position.X, hrp.Position.Y, thrp.Position.Z))
        hrp.CFrame = CFrame.new(hrp.Position) * (lookCF - lookCF.Position)
    end

    local tool = char:FindFirstChildOfClass("Tool")
    if tool then
        pcall(function() tool:Activate() end)
        pcall(function() tool:Deactivate() end)
    end

    -- ClickDetector/ProximityPrompt no próprio alvo (alguns jogos usam isso pra "bater")
    if targetChar then
        for _, d in pairs(targetChar:GetDescendants()) do
            if d:IsA("ClickDetector") then fireClick(d) end
            if d:IsA("ProximityPrompt") then firePrompt(d) end
        end
    end

    -- Tenta também remotes genéricos de ataque
    for _, rName in ipairs({"Attack","Hit","Punch","Swing","Bater","Damage","Smack","Kick","Combat"}) do
        fireRemote(rName, targetChar and targetChar.Name)
    end
end

local function antiTheft()
    local center, size = getMyPlotBounds()
    if not center or not size then return end

    local halfX = size.X/2 + 2
    local halfZ = size.Z/2 + 2
    local minY  = center.Y - size.Y/2 - 5
    local maxY  = center.Y + size.Y/2 + 50

    local function isInsideMyPlot(pos)
        return pos.Y >= minY and pos.Y <= maxY
           and math.abs(pos.X - center.X) <= halfX
           and math.abs(pos.Z - center.Z) <= halfZ
    end

    for _, plr in pairs(Players:GetPlayers()) do
        if not antiTheftOn then return end
        if plr ~= LP and plr.Character then
            local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 and isInsideMyPlot(hrp.Position) then
                -- Invasor detectado: TP perto dele (com offset) e ataca sem parar
                while antiTheftOn and plr.Character and hrp.Parent and hum.Health > 0 do
                    local cp = hrp.Position
                    if not isInsideMyPlot(cp) then break end

                    local offset = (hrp.CFrame.LookVector) * 3
                    tpTo(cp - offset)
                    task.wait(0.15)
                    fireAttack(plr.Character)
                    task.wait(0.15)
                    fireAttack(plr.Character)
                    task.wait(0.15)
                end
            end
        end
    end
end

-- ==================== ABA: FARM ====================
local farmTab = makeContent("Farm")

local _, setSpamToggle = makeToggle(farmTab, "🌾 Auto Coletar (Spam E)", function(on) spamCollectOn=on end)
local _, setStealToggle  = makeToggle(farmTab, "🍃 Auto Roubar (Bases abertas)", function(on) autoSteal=on end)
local _, setAntiTheftToggle = makeToggle(farmTab, "🛡️ Anti-Roubo (TP e Bater no Invasor)", function(on) antiTheftOn=on end)
local _, setAntiAfkToggle = makeToggle(farmTab, "🧍 Anti-AFK (Não sair por inatividade)", function(on) antiAfkOn=on end)

-- ==================== ANTI-HIT (não levar dano ao roubar) ====================
-- Desativa CanTouch/CanQuery do próprio personagem: a maioria das armas baseadas em
-- Touched/raycast simplesmente não consegue detectar o personagem pra aplicar dano.
-- A aplicação contínua roda no loop "Anti-Hit ao Roubar" no final do script.
local function setAntiHit(on)
    antiHitOn = on
end

local _, setAntiHitToggle = makeToggle(farmTab, "🥷 Anti-Hit ao Roubar (Outros não te acertam)", function(on) setAntiHit(on) end)

local _, setHitboxToggle = makeToggle(farmTab, "🎯 Hitbox Expandido (Outros Jogadores)", function(on) hitboxOn=on end)
makeSlider(farmTab, "Tamanho do Hitbox", 5, 25, 10, function(val) hitboxSize = val end)

-- Status do auto roubar
local stealLbl = lbl(stealCard, "🍃 Auto Roubar: TP nas frutas de bases abertas", 12, C.GRAY, Enum.Font.Gotham, Enum.TextXAlignment.Center)
stealLbl.Size = UDim2.new(1,0,1,0)

-- ==================== ABA: PLAYER ====================
local playerTab = makeContent("Player")

local _, setSpeedToggle = makeToggle(playerTab, "⚡ Speed Hack", function(on) setSpeed(on) end)
makeSlider(playerTab, "Velocidade", 16, 200, 30, function(val)
    speedVal = val
    if speedOn then setSpeed(true) end
end)

local _, setNoclipToggle = makeToggle(playerTab, "🪂 Noclip (Atravessar Paredes)", function(on) noclip=on end)
local infJumpOn = false
local _, setJumpToggle = makeToggle(playerTab, "🌙 Infinite Jump", function(on)
    infJumpOn = on
end)

-- Permite pular de novo no ar, com a MESMA altura normal do jogo (sem "super pulo")
UIS.JumpRequest:Connect(function()
    if not infJumpOn then return end
    local c = LP.Character
    local h = c and c:FindFirstChildOfClass("Humanoid")
    if h and (h:GetState() == Enum.HumanoidStateType.Freefall or h:GetState() == Enum.HumanoidStateType.Jumping) then
        h:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

makeButton(playerTab, "♻️ Respawn", C.DKGREEN, function()
    LP.Character:BreakJoints()
end)

-- ==================== ABA: TELEPORT ====================
local teleTab = makeContent("Teleport")

local locs = {
    {name="🏪 Loja de Sementes",  tags={"seedshop","seed_shop","seedstore","seed shop","seed"}},
    {name="⚙️ Loja de Gears",     tags={"gearshop","gear_shop","gearstore","gear shop","gear"}},
    {name="💰 Área de Venda",     tags={"sell","market","vendor"}},
    {name="🌿 Meu Jardim",        tags={"garden","farm","plot","myplot"}, mine=true},
    {name="🥚 Área de Ovos/Pets", tags={"egg","pet","hatch"}},
}

-- Palavras que NUNCA devem ser usadas como destino (evita ir pra Guild etc)
local tpExclude = {"guild","guilda","clan","clã"}

local function tpTag(tags)
    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    for _, tag in ipairs(tags) do
        for _, obj in pairs(WS:GetDescendants()) do
            local n = obj.Name:lower()
            local excluded = false
            for _, ex in ipairs(tpExclude) do
                if n:find(ex) then excluded = true break end
            end
            if not excluded and n:find(tag) and (obj:IsA("BasePart") or obj:IsA("Model")) then
                local pos = obj:IsA("Model") and getBounds(obj) or obj.Position
                if pos then
                    tpTo(pos + Vector3.new(0,1,0))
                    return
                end
            end
        end
    end
end

-- Acha a placa/billboard com o nome do jogador + "garden"/"jardim"/"farm"/"plot"
local function findGardenSign()
    for _, gui in pairs(WS:GetDescendants()) do
        if gui:IsA("BillboardGui") or gui:IsA("SurfaceGui") then
            for _, d in pairs(gui:GetDescendants()) do
                if d:IsA("TextLabel") or d:IsA("TextButton") then
                    local ok, txt = pcall(function() return d.Text end)
                    if ok and txt then
                        local lt = tostring(txt):lower()
                        if matchesMe(lt) and (lt:find("garden") or lt:find("jardim") or lt:find("farm") or lt:find("plot")) then
                            local part = gui.Adornee or gui.Parent
                            if part then
                                -- Sobe na hierarquia até achar o Model/Folder do terreno (não o post da placa)
                                local ancestor = part
                                for _ = 1, 8 do
                                    if not ancestor then break end
                                    if (ancestor:IsA("Model") or ancestor:IsA("Folder")) then
                                        local _, size = getBounds(ancestor)
                                        if size and size.X >= 10 and size.Z >= 10 then
                                            return ancestor
                                        end
                                    end
                                    ancestor = ancestor.Parent
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    return nil
end

local function landOnPlot(root)
    if not root then return false end

    -- Acha o chão do terreno: maior Part com palavra "floor","base","ground","soil" no nome
    -- ou simplesmente a maior Part horizontal (X*Z grande, Y pequeno)
    local floor, floorScore = nil, 0
    for _, d in pairs(root:GetDescendants()) do
        if d:IsA("BasePart") then
            local n = d.Name:lower()
            local isFloor = n:find("floor") or n:find("base") or n:find("ground") or n:find("soil") or n:find("grass") or n:find("terra") or n:find("chao") or n:find("plot")
            local area = d.Size.X * d.Size.Z
            local flatness = area / math.max(d.Size.Y, 0.1) -- quanto mais plano, maior score
            local score = flatness + (isFloor and 100000 or 0)
            if score > floorScore then
                floor = d
                floorScore = score
            end
        end
    end

    -- Calcula a bounding box inteira do terreno pra nunca pousar dentro de paredes/telhado/cerca
    local center, size = getBounds(root)

    local landX, landZ = nil, nil
    if floor then
        landX, landZ = floor.Position.X, floor.Position.Z
    elseif center then
        landX, landZ = center.X, center.Z
    end

    local landY
    if center and size then
        landY = center.Y + (size.Y/2) + 4 -- acima de TUDO no terreno
    elseif floor then
        landY = floor.Position.Y + (floor.Size.Y/2) + 3
    end

    if landX and landZ and landY then
        tpTo(Vector3.new(landX, landY, landZ))
        return true
    end
    return false
end

local function tpMyGarden()
    local char = LP.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    -- 1) Tenta achar o plot pela placa "SeuNome's Garden"
    local signPlot = findGardenSign()
    if signPlot and landOnPlot(signPlot) then return end

    -- 2) Fallback: usa o terreno encontrado por getMyPlotRoot
    local root = getMyPlotRoot()
    if root and landOnPlot(root) then return end

    -- 3) Último fallback: tpTag genérico
    tpTag({"garden","farm","plot","myplot"})
end

for _, loc in ipairs(locs) do
    if loc.mine then
        makeButton(teleTab, loc.name, C.DKGREEN, tpMyGarden)
    else
        makeButton(teleTab, loc.name, C.DKGREEN, function() tpTag(loc.tags) end)
    end
end

-- ==================== ABA: CONFIG ====================
local configTab = makeContent("Config")

-- Título seção teclas
local keyTitle = makeCard(configTab, 36)
local kt = lbl(keyTitle, "⌨️  Teclas Configuráveis", 13, C.LIME, Enum.Font.GothamBold, Enum.TextXAlignment.Center)
kt.Size = UDim2.new(1,0,1,0)

-- Rebind helper
local bindLabels = {}
local function makeBindRow(parent, actionName, displayName)
    local card = makeCard(parent, 48)

    local l = lbl(card, displayName, 13, C.WHITE, Enum.Font.Gotham)
    l.Size = UDim2.new(0.55,0,1,0)
    l.Position = UDim2.new(0,12,0,0)

    local keyBtn = Instance.new("TextButton", card)
    keyBtn.Size = UDim2.new(0.38,0,0,30)
    keyBtn.Position = UDim2.new(0.59,0,0.5,-15)
    keyBtn.BackgroundColor3 = C.PANEL
    keyBtn.Text = "[" .. keys[actionName].Name .. "]"
    keyBtn.TextColor3 = C.LIME
    keyBtn.Font = Enum.Font.GothamBold
    keyBtn.TextSize = 12
    keyBtn.BorderSizePixel = 0
    Instance.new("UICorner",keyBtn).CornerRadius = UDim.new(0,8)
    reg(keyBtn, "BackgroundColor3", "PANEL")
    reg(keyBtn, "TextColor3", "LIME")
    bindLabels[actionName] = keyBtn

    keyBtn.MouseButton1Click:Connect(function()
        if bindingKey then return end
        bindingKey = actionName
        keyBtn.Text = "[ ... ]"
        keyBtn.TextColor3 = C.YELLOW

        local conn
        conn = UIS.InputBegan:Connect(function(input, gp)
            if gp then return end
            if input.UserInputType == Enum.UserInputType.Keyboard then
                keys[actionName] = input.KeyCode
                keyBtn.Text = "[" .. input.KeyCode.Name .. "]"
                keyBtn.TextColor3 = C.LIME
                bindingKey = nil
                conn:Disconnect()
            end
        end)
    end)
end

makeBindRow(configTab, "toggleGUI",  "🖥️  Abrir/Fechar GUI")
makeBindRow(configTab, "autoSteal",  "🌙 Toggle Auto Roubar")
makeBindRow(configTab, "autoCollect","🌾 Toggle Auto Coletar")
makeBindRow(configTab, "speed",      "⚡ Toggle Speed Hack")
makeBindRow(configTab, "jump",       "🌙 Toggle Infinite Jump")
makeBindRow(configTab, "tpBase",     "🌿 TP Minha Base")
makeBindRow(configTab, "tpGears",    "⚙️ TP Loja de Gears")
makeBindRow(configTab, "tpSeeds",    "🌱 TP Loja de Sementes")

-- Seção design
local designTitle = makeCard(configTab, 36)
local dt = lbl(designTitle, "🎨  Design do Painel", 13, C.LIME, Enum.Font.GothamBold, Enum.TextXAlignment.Center)
dt.Size = UDim2.new(1,0,1,0)

-- Slider opacidade
makeSlider(configTab, "Opacidade do Painel", 10, 100, 100, function(val)
    Main.BackgroundTransparency = 1 - (val/100)
end)

-- Slider tamanho
makeSlider(configTab, "Tamanho do Painel", 60, 120, 100, function(val)
    local scale = val/100
    Main.Size = UDim2.new(0, math.floor(370*scale), 0, math.floor(520*scale))
end)

-- Temas de cor completos (fundo, topo, cards, textos, destaque)
local themePresets = {
    {name="🟢 Verde",   BG=Color3.fromRGB(10,14,10), TOPBAR=Color3.fromRGB(12,20,12), CARD=Color3.fromRGB(24,36,24), PANEL=Color3.fromRGB(18,26,18), DKGREEN=Color3.fromRGB(40,110,55),  GREEN=Color3.fromRGB(80,200,100),  LIME=Color3.fromRGB(140,230,110), WHITE=Color3.fromRGB(235,245,235), GRAY=Color3.fromRGB(130,160,130)},
    {name="🔵 Azul",    BG=Color3.fromRGB(8,12,20),  TOPBAR=Color3.fromRGB(10,16,26), CARD=Color3.fromRGB(20,30,46), PANEL=Color3.fromRGB(15,22,36), DKGREEN=Color3.fromRGB(40,80,160),  GREEN=Color3.fromRGB(70,150,230),  LIME=Color3.fromRGB(140,200,255), WHITE=Color3.fromRGB(235,242,250), GRAY=Color3.fromRGB(130,150,180)},
    {name="🟣 Roxo",    BG=Color3.fromRGB(16,10,22), TOPBAR=Color3.fromRGB(20,12,28), CARD=Color3.fromRGB(34,22,46), PANEL=Color3.fromRGB(26,17,36), DKGREEN=Color3.fromRGB(120,50,180), GREEN=Color3.fromRGB(170,110,230), LIME=Color3.fromRGB(210,170,255), WHITE=Color3.fromRGB(245,240,250), GRAY=Color3.fromRGB(160,140,180)},
    {name="🔴 Verm",    BG=Color3.fromRGB(20,10,10), TOPBAR=Color3.fromRGB(26,12,12), CARD=Color3.fromRGB(40,24,24), PANEL=Color3.fromRGB(30,18,18), DKGREEN=Color3.fromRGB(180,50,50),  GREEN=Color3.fromRGB(230,90,90),   LIME=Color3.fromRGB(255,150,140), WHITE=Color3.fromRGB(250,235,235), GRAY=Color3.fromRGB(180,140,140)},
    {name="⚫ Preto",   BG=Color3.fromRGB(8,8,8),    TOPBAR=Color3.fromRGB(14,14,14), CARD=Color3.fromRGB(26,26,26), PANEL=Color3.fromRGB(20,20,20), DKGREEN=Color3.fromRGB(55,55,55),   GREEN=Color3.fromRGB(120,120,120), LIME=Color3.fromRGB(200,200,200), WHITE=Color3.fromRGB(240,240,240), GRAY=Color3.fromRGB(140,140,140)},
    {name="🟡 Ouro",    BG=Color3.fromRGB(18,14,6),  TOPBAR=Color3.fromRGB(24,18,8),  CARD=Color3.fromRGB(40,32,14), PANEL=Color3.fromRGB(30,24,10), DKGREEN=Color3.fromRGB(180,140,30), GREEN=Color3.fromRGB(220,190,60),  LIME=Color3.fromRGB(245,225,140), WHITE=Color3.fromRGB(250,248,235), GRAY=Color3.fromRGB(180,165,120)},
    {name="🩵 Ciano",   BG=Color3.fromRGB(6,16,18),  TOPBAR=Color3.fromRGB(8,20,22),  CARD=Color3.fromRGB(18,38,42), PANEL=Color3.fromRGB(13,28,31), DKGREEN=Color3.fromRGB(30,160,180), GREEN=Color3.fromRGB(60,210,230),  LIME=Color3.fromRGB(160,240,250), WHITE=Color3.fromRGB(235,250,250), GRAY=Color3.fromRGB(120,170,180)},
    {name="🩷 Rosa",    BG=Color3.fromRGB(20,10,16), TOPBAR=Color3.fromRGB(26,12,20), CARD=Color3.fromRGB(44,24,38), PANEL=Color3.fromRGB(33,18,29), DKGREEN=Color3.fromRGB(200,60,140), GREEN=Color3.fromRGB(240,110,180), LIME=Color3.fromRGB(255,180,220), WHITE=Color3.fromRGB(250,235,245), GRAY=Color3.fromRGB(190,140,175)},
    {name="🟠 Laranja", BG=Color3.fromRGB(20,12,6),  TOPBAR=Color3.fromRGB(26,15,8),  CARD=Color3.fromRGB(44,28,14), PANEL=Color3.fromRGB(33,21,10), DKGREEN=Color3.fromRGB(200,100,30), GREEN=Color3.fromRGB(240,150,60),  LIME=Color3.fromRGB(255,200,140), WHITE=Color3.fromRGB(250,240,230), GRAY=Color3.fromRGB(190,160,130)},
    {name="⬜ Branco",  BG=Color3.fromRGB(232,236,232), TOPBAR=Color3.fromRGB(244,248,244), CARD=Color3.fromRGB(214,220,214), PANEL=Color3.fromRGB(204,210,204), DKGREEN=Color3.fromRGB(140,170,140), GREEN=Color3.fromRGB(110,180,120), LIME=Color3.fromRGB(60,140,70), WHITE=Color3.fromRGB(25,35,25), GRAY=Color3.fromRGB(90,100,90)},
}

local themeColorRow
for i, pt in ipairs(themePresets) do
    if (i-1) % 3 == 0 then
        themeColorRow = makeCard(configTab, 48)
        themeColorRow.BackgroundTransparency = 1
    end
    local cb = Instance.new("TextButton", themeColorRow)
    cb.Size = UDim2.new(1/3,-4,1,0)
    cb.Position = UDim2.new(((i-1)%3)/3,2,0,0)
    cb.BackgroundColor3 = pt.GREEN
    cb.Text = pt.name
    cb.TextColor3 = pt.BG
    cb.Font = Enum.Font.GothamBold
    cb.TextSize = 11
    cb.BorderSizePixel = 0
    Instance.new("UICorner",cb).CornerRadius = UDim.new(0,8)
    cb.MouseButton1Click:Connect(function()
        applyTheme({
            BG=pt.BG, TOPBAR=pt.TOPBAR, CARD=pt.CARD, PANEL=pt.PANEL,
            DKGREEN=pt.DKGREEN, GREEN=pt.GREEN, LIME=pt.LIME, WHITE=pt.WHITE, GRAY=pt.GRAY
        })
    end)
end

-- Créditos / rodapé
local creditsCard = makeCard(configTab, 70)
local c1 = lbl(creditsCard, "Script feito por King_Yuri", 12, C.LIME, Enum.Font.GothamBold, Enum.TextXAlignment.Center)
c1.Size = UDim2.new(1,0,0,22)
c1.Position = UDim2.new(0,0,0,4)

local c2 = lbl(creditsCard, "Todos os direitos reservados", 11, C.GRAY, Enum.Font.Gotham, Enum.TextXAlignment.Center)
c2.Size = UDim2.new(1,0,0,20)
c2.Position = UDim2.new(0,0,0,26)

local c3 = lbl(creditsCard, "Não autorizamos a redistribuição e revenda do script", 10, C.GRAY, Enum.Font.Gotham, Enum.TextXAlignment.Center)
c3.Size = UDim2.new(1,-10,0,20)
c3.Position = UDim2.new(0,5,0,46)
c3.TextWrapped = true

-- ==================== STATUS BAR ====================
local SBar = Instance.new("Frame", Main)
SBar.Size = UDim2.new(1,0,0,28)
SBar.Position = UDim2.new(0,0,1,-28)
SBar.BackgroundColor3 = C.TOPBAR
SBar.BorderSizePixel = 0
reg(SBar, "BackgroundColor3", "TOPBAR")

local SAccent = Instance.new("Frame", SBar)
SAccent.Size = UDim2.new(1,0,0,1)
SAccent.Position = UDim2.new(0,0,0,0)
SAccent.BackgroundColor3 = C.DKGREEN
SAccent.BorderSizePixel = 0
reg(SAccent, "BackgroundColor3", "DKGREEN")

local SDot = lbl(SBar, "●", 10, C.GREEN, Enum.Font.GothamBold)
SDot.Size = UDim2.new(0,16,1,0)
SDot.Position = UDim2.new(0,8,0,0)
SDot.TextXAlignment = Enum.TextXAlignment.Left
reg(SDot, "TextColor3", "GREEN")

local SLbl = lbl(SBar, "Carregando...", 10, C.GRAY)
SLbl.Size = UDim2.new(1,-30,1,0)
SLbl.Position = UDim2.new(0,22,0,0)

-- (temas movidos para a seção de Design abaixo)

-- ==================== NOCLIP LOOP ====================
RunService.Heartbeat:Connect(function()
    local char = LP.Character
    if char then
        for _, v in pairs(char:GetDescendants()) do
            if v:IsA("BasePart") then
                v.CanCollide = not noclip
            end
        end
    end
    stealLbl.Text = autoSteal and "🍃 Auto Roubar ATIVO — procurando bases abertas..." or "🍃 Auto Roubar: TP nas frutas de bases abertas"
    stealLbl.TextColor3 = autoSteal and C.LIME or C.GRAY
end)

-- ==================== ANTI-AFK ====================
local VirtualUser = game:GetService("VirtualUser")
LP.Idled:Connect(function()
    if not antiAfkOn then return end
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end)

-- Backup: simula atividade a cada ~100s, independente do evento Idled
task.spawn(function()
    while true do
        task.wait(100)
        if antiAfkOn then
            pcall(function()
                VirtualUser:CaptureController()
                VirtualUser:ClickButton2(Vector2.new())
            end)
        end
    end
end)

-- Mantém o personagem "ativo" mesmo quando a aba do jogo está em segundo plano
task.spawn(function()
    while true do
        task.wait(15)
        if antiAfkOn then
            local char = LP.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hum and hrp then
                -- pequeno "toque" no Humanoid e na posição evita timeout de inatividade do servidor
                hum:ChangeState(hum:GetState())
                hrp.CFrame = hrp.CFrame * CFrame.new(0,0,0)
            end
        end
    end
end)

-- ==================== AUTO LOOPS ====================
task.spawn(function()
    while true do
        task.wait(4)
        if autoSteal then pcall(stealOthers)  end
    end
end)

-- Anti-Roubo: loop próprio e mais rápido pra reagir na hora
task.spawn(function()
    while true do
        task.wait(1)
        if antiTheftOn then pcall(antiTheft) end
    end
end)

-- Spam Coletar (E): aperta o prompt de colher repetidamente em tudo próximo
task.spawn(function()
    while true do
        task.wait(0.15)
        if spamCollectOn then
            local char = LP.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, obj in pairs(WS:GetDescendants()) do
                    if obj:IsA("ProximityPrompt") then
                        local parentPart = obj.Parent
                        local pos
                        if parentPart and parentPart:IsA("BasePart") then pos = parentPart.Position
                        elseif parentPart and parentPart:IsA("Model") then pos = getBounds(parentPart) end
                        if pos and (pos - hrp.Position).Magnitude <= (obj.MaxActivationDistance + 2) then
                            pcall(function() firePrompt(obj) end)
                        end
                    end
                end
            end
        end
    end
end)

-- Hitbox Expandido: aumenta as partes do corpo dos OUTROS jogadores (nunca a sua ferramenta,
-- redimensionar seu próprio Handle quebra o Weld/Grip e bugava seu personagem)
local HITBOX_PART_NAMES = {
    "HumanoidRootPart","Head","Torso","UpperTorso","LowerTorso",
    "Left Arm","Right Arm","Left Leg","Right Leg",
    "LeftUpperArm","RightUpperArm","LeftLowerArm","RightLowerArm",
    "LeftUpperLeg","RightUpperLeg","LeftLowerLeg","RightLowerLeg","LeftHand","RightHand","LeftFoot","RightFoot",
}
task.spawn(function()
    local originalData = {} -- [player] = {[part]={size=..., canCollide=...}}
    while true do
        task.wait(0.1)

        -- Outros jogadores: aumenta as partes do corpo (facilita você acertá-los)
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                if hitboxOn then
                    originalData[plr] = originalData[plr] or {}
                    for _, pname in ipairs(HITBOX_PART_NAMES) do
                        local part = plr.Character:FindFirstChild(pname)
                        if part and part:IsA("BasePart") then
                            if not originalData[plr][part] then
                                originalData[plr][part] = {size=part.Size, cc=part.CanCollide}
                            end
                            local target = Vector3.new(hitboxSize, hitboxSize, hitboxSize)
                            if (part.Size - target).Magnitude > 0.05 then part.Size = target end
                            if part.CanCollide then part.CanCollide = false end
                        end
                    end
                elseif originalData[plr] then
                    for part, data in pairs(originalData[plr]) do
                        if part and part.Parent then
                            pcall(function()
                                part.Size = data.size
                                part.CanCollide = data.cc
                            end)
                        end
                    end
                    originalData[plr] = nil
                end
            elseif originalData[plr] then
                originalData[plr] = nil
            end
        end
    end
end)

-- Anti-Hit ao Roubar: torna o próprio personagem "intocável" pra Touched/raycast de armas
-- (não impede dano aplicado puramente pelo servidor, mas funciona na maioria dos kits de combate)
task.spawn(function()
    local original = {} -- [part] = {touch=..., query=...}
    while true do
        task.wait(0.2)
        local char = LP.Character
        if antiHitOn and char then
            for _, p in pairs(char:GetDescendants()) do
                if p:IsA("BasePart") then
                    if not original[p] then
                        original[p] = {touch=p.CanTouch, query=p.CanQuery}
                    end
                    if p.CanTouch then p.CanTouch = false end
                    if p.CanQuery then p.CanQuery = false end
                end
            end
        elseif not antiHitOn and next(original) then
            for p, data in pairs(original) do
                if p and p.Parent then
                    pcall(function()
                        p.CanTouch = data.touch
                        p.CanQuery = data.query
                    end)
                end
            end
            original = {}
        end
    end
end)

-- ==================== HOTKEYS ====================
local guiVisible = true
local lastShownPos = Main.Position
local function toggleGUI()
    guiVisible = not guiVisible
    if guiVisible then
        TweenService:Create(Main,TweenInfo.new(0.35,Enum.EasingStyle.Quart),{Position=lastShownPos}):Play()
    else
        lastShownPos = Main.Position
        TweenService:Create(Main,TweenInfo.new(0.35,Enum.EasingStyle.Quart),{Position=UDim2.new(lastShownPos.X.Scale, lastShownPos.X.Offset, -0.8, 0)}):Play()
    end
end

UIS.InputBegan:Connect(function(input, gp)
    if gp or bindingKey then return end
    if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
    local k = input.KeyCode
    if k == keys.toggleGUI then toggleGUI()
    elseif k == keys.autoSteal then autoSteal=not autoSteal setStealToggle(autoSteal)
    elseif k == keys.autoCollect then spamCollectOn=not spamCollectOn setSpamToggle(spamCollectOn)
    elseif k == keys.speed     then setSpeed(not speedOn)   setSpeedToggle(speedOn)
    elseif k == keys.jump      then infJumpOn=not infJumpOn setJumpToggle(infJumpOn)
    elseif k == keys.tpBase    then tpMyGarden()
    elseif k == keys.tpGears   then tpTag({"gearshop","gear_shop","gearstore","gear shop","gear"})
    elseif k == keys.tpSeeds   then tpTag({"seedshop","seed_shop","seedstore","seed shop","seed"})
    end
end)

CloseBtn.MouseButton1Click:Connect(toggleGUI)

-- ==================== DRAG ====================
local dragging, dragInput, dragStart, startPos2
Top.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos2 = Main.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
Top.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end
end)
UIS.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local d = input.Position - dragStart
        Main.Position = UDim2.new(startPos2.X.Scale, startPos2.X.Offset+d.X, startPos2.Y.Scale, startPos2.Y.Offset+d.Y)
        lastShownPos = Main.Position
    end
end)

-- ==================== ENTRADA ====================
TweenService:Create(Main, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
    Position = UDim2.new(0.5,-185,0.5,-260)
}):Play()

SLbl.Text = "GAG2 by King_Yuri  •  [Q] toggle GUI"
print("🌿 Grow a Garden 2 - by King_Yuri carregado!")
