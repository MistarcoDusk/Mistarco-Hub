-- Mistarco Hub - Steal a Brainrot | v1.2.8
-- Criado para Roblox, moderno, com GUI, ESP, Noclip, Teleporte, Plataforma e ajustes de movimento

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Config padrões
local RISE_SPEED = 6
local JUMP_POWER = 50
local PLATFORM_SIZE = Vector3.new(10,1,10)
local FOLLOW_PLAYER_XZ = true
local platformActive = false
local platformPart = nil
local risingConnection = nil
local savedPos = nil
local noclipActive = false
local ESPs = {}

-- Funções utilitárias
local function getChar() return LocalPlayer.Character end
local function getHRP() local c=getChar() if c then return c:FindFirstChild("HumanoidRootPart") end end
local function notify(title,text)
    pcall(function() game:GetService("StarterGui"):SetCore("SendNotification",{Title=title,Text=text,Duration=3}) end)
    print(title..": "..text)
end

--[[====================
      Plataforma
=====================]]--
local function createPlatform()
    local hrp = getHRP()
    if not hrp then return end
    local part = Instance.new("Part")
    part.Name = "MistarcoPlatform"
    part.Size = PLATFORM_SIZE
    part.Anchored = true
    part.CanCollide = true
    part.Material = Enum.Material.Neon
    part.Color = Color3.fromRGB(0,255,140)
    part.Transparency = 0.3
    part.Position = hrp.Position - Vector3.new(0,5,0)
    part.Parent = workspace
    local light = Instance.new("PointLight",part)
    light.Range = 12 light.Brightness=1
    return part
end

local function destroyPlatform()
    if risingConnection then pcall(function() risingConnection:Disconnect() end) risingConnection=nil end
    if platformPart then pcall(function() platformPart:Destroy() end) platformPart=nil end
end

local function startPlatform()
    if platformActive and not platformPart then platformPart=createPlatform() end
    if not platformPart then return end
    risingConnection = RunService.Heartbeat:Connect(function(dt)
        if not platformActive or not platformPart or not platformPart.Parent then destroyPlatform() return end
        local pos=platformPart.Position
        local newY=pos.Y+(RISE_SPEED*dt)
        local newX,newZ=pos.X,pos.Z
        if FOLLOW_PLAYER_XZ then
            local hrp=getHRP()
            if hrp then newX=pos.X+(hrp.Position.X-pos.X)*math.min(1,6*dt)
                        newZ=pos.Z+(hrp.Position.Z-pos.Z)*math.min(1,6*dt) end
        end
        platformPart.CFrame=CFrame.new(newX,newY,newZ)
    end)
end

--[[====================
      Teleporte
=====================]]--
local DATA_FILE="Mistarco_SavedPos.json"
local TELEPORT_RETRIES=2
local TELEPORT_CHECK_DELAY=0.7
local TELEPORT_TOLERANCE=3

-- Persistência
pcall(function()
    if isfile and readfile and isfile(DATA_FILE) then
        local raw=readfile(DATA_FILE)
        local ok,tbl=pcall(function() return HttpService:JSONDecode(raw) end)
        if ok and type(tbl)=="table" and tbl.x then
            savedPos=Vector3.new(tbl.x,tbl.y,tbl.z)
        end
    end
end)
local function persistSavedPos()
    pcall(function()
        if writefile and savedPos then
            writefile(DATA_FILE,HttpService:JSONEncode({x=savedPos.X,y=savedPos.Y,z=savedPos.Z}))
        end
    end)
end

local function saveCurrentPosition()
    local hrp=getHRP()
    if not hrp then notify("Save","Sem personagem") return false end
    savedPos=hrp.Position
    persistSavedPos()
    notify("Save","Posição salva!")
    return true
end

local function tryTeleportLocalWithRetries(targetPos,maxRetries)
    maxRetries=maxRetries or TELEPORT_RETRIES
    for attempt=1,maxRetries do
        pcall(function()
            local hrp=getHRP()
            if hrp then hrp.CFrame=CFrame.new(targetPos+Vector3.new(0,2,0)) end
        end)
        task.wait(0.2+0.12*attempt)
        local hrp=getHRP()
        if hrp and (hrp.Position-targetPos).Magnitude<=TELEPORT_TOLERANCE then return true end
    end
    return false
end

local function checkIfReverted(targetPos)
    task.delay(TELEPORT_CHECK_DELAY,function()
        local hrp=getHRP()
        if not hrp then return end
        local dist=(hrp.Position-targetPos).Magnitude
        if dist>TELEPORT_TOLERANCE then notify("Teleport","Servidor revertou o teleporte!") 
        else notify("Teleport","Teleport OK") end
    end)
end

local function teleportToSaved()
    if not savedPos then notify("Teleport","Sem posição salva") return false end
    local ok=tryTeleportLocalWithRetries(savedPos)
    checkIfReverted(savedPos)
    return ok
end

--[[====================
      Noclip
=====================]]--
local function toggleNoclip()
    noclipActive=not noclipActive
    notify("Noclip",noclipActive and "Ativado" or "Desativado")
end
RunService.Stepped:Connect(function()
    if noclipActive then
        local c=getChar()
        if c then for _,p in pairs(c:GetChildren()) do if p:IsA("BasePart") then p.CanCollide=false end end end
    end
end)

--[[====================
      ESP
=====================]]--
local function updateESP()
    for _,p in pairs(Players:GetPlayers()) do
        if p~=LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            if not ESPs[p] then
                local box=Instance.new("BoxHandleAdornment")
                box.Adornee=p.Character:FindFirstChild("HumanoidRootPart")
                box.AlwaysOnTop=true
                box.ZIndex=10
                box.Size=Vector3.new(2,3,1)
                box.Color3=Color3.fromRGB(255,0,0)
                box.Parent=workspace
                ESPs[p]=box
            end
        end
    end
end
RunService.Heartbeat:Connect(updateESP)

--[[====================
      GUI
=====================]]--
local gui = Instance.new("ScreenGui")
gui.Name="MistarcoHubGui"
gui.ResetOnSpawn=false
gui.Parent=PlayerGui

local frame=Instance.new("Frame",gui)
frame.Size=UDim2.new(0,400,0,200)
frame.Position=UDim2.new(0.5,-200,0.2,0)
frame.BackgroundColor3=Color3.fromRGB(15,15,15)
frame.BorderSizePixel=0
frame.Active=true

local title=Instance.new("TextLabel",frame)
title.Size=UDim2.new(1,0,0,36)
title.Position=UDim2.new(0,0,0,0)
title.BackgroundColor3=Color3.fromRGB(25,25,25)
title.Text="Mistarco Hub 🎮"
title.TextColor3=Color3.fromRGB(255,255,255)
title.TextScaled=true

local yPos=40
local function createButton(text,callback)
    local btn=Instance.new("TextButton",frame)
    btn.Size=UDim2.new(0,180,0,30)
    btn.Position=UDim2.new(0,10,0,yPos)
    btn.Text=text
    btn.TextColor3=Color3.fromRGB(255,255,255)
    btn.BackgroundColor3=Color3.fromRGB(40,40,40)
    btn.BorderSizePixel=0
    btn.MouseButton1Click:Connect(callback)
    yPos=yPos+36
end

createButton("Salvar Posição 💾",function() saveCurrentPosition() end)
createButton("Teleport 🚀",teleportToSaved)
createButton("Toggle Noclip 👻",toggleNoclip)
createButton("Ativar Plataforma 🟩",function() platformActive=not platformActive
    if platformActive then startPlatform() notify("Plataforma","Ativada") else destroyPlatform() notify("Plataforma","Desativada") end
end)

-- Velocidade e pulo
local speedBox=Instance.new("TextBox",frame)
speedBox.Size=UDim2.new(0,180,0,30)
speedBox.Position=UDim2.new(0,200,0,40)
speedBox.BackgroundColor3=Color3.fromRGB(30,30,30)
speedBox.TextColor3=Color3.fromRGB(255,255,255)
speedBox.PlaceholderText="Velocidade"
speedBox.Text=tostring(RISE_SPEED)
speedBox.ClearTextOnFocus=false
speedBox.FocusLost:Connect(function(enter)
    local val=tonumber(speedBox.Text)
    if val and val>0 then RISE_SPEED=val else speedBox.Text=tostring(RISE_SPEED) end
end)

local jumpBox=Instance.new("TextBox",frame)
jumpBox.Size=UDim2.new(0,180,0,30)
jumpBox.Position=
