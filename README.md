--[[
    GZIN HUB - Script para Blox Fruits
    Compatível com Delta Executor
    Versão: 1.0
    Desenvolvido com foco em desempenho e estabilidade
]]

-- Variáveis globais do hub
local GZIN = {
    Name = "GZIN HUB",
    Version = "1.0",
    Creator = "GZIN",
    Settings = {
        AutoFarm = false,
        AutoQuest = false,
        AutoHaki = false,
        AutoCollect = false,
        FastAttack = false,
        AntiAFK = false,
        AutoStats = false,
        AutoObservation = false,
        AutoRace = false,
        FarmSpeed = 15,
        SelectedWeapon = "Sword",
        TeleportNPC = "",
        TeleportIsland = ""
    },
    Players = {},
    Player = game.Players.LocalPlayer,
    Character = nil,
    Humanoid = nil,
    RootPart = nil,
    Toggles = {},
    Notifications = {}
}

-- Função para criar notificações
local function CreateNotification(title, text, duration)
    duration = duration or 5
    local notif = Instance.new("ScreenGui")
    notif.Name = "GZINNotification"
    notif.Parent = game.CoreGui
    
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 350, 0, 60)
    frame.Position = UDim2.new(0.5, -175, 0.1, 10)
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    frame.BorderSizePixel = 0
    frame.BackgroundTransparency = 0.1
    frame.ClipsDescendants = true
    frame.Parent = notif
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = frame
    
    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(40, 40, 50)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(60, 60, 70))
    })
    gradient.Parent = frame
    
    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, -20, 0, 20)
    titleLabel.Position = UDim2.new(0, 10, 0, 5)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Text = title
    titleLabel.TextColor3 = Color3.fromRGB(255, 200, 50)
    titleLabel.TextScaled = true
    titleLabel.Font = Enum.Font.GothamBold
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = frame
    
    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, -20, 0, 30)
    textLabel.Position = UDim2.new(0, 10, 0, 28)
    textLabel.BackgroundTransparency = 1
    textLabel.Text = text
    textLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
    textLabel.TextScaled = true
    textLabel.Font = Enum.Font.Gotham
    textLabel.TextXAlignment = Enum.TextXAlignment.Left
    textLabel.TextWrapped = true
    textLabel.Parent = frame
    
    -- Animação de entrada
    frame.Position = UDim2.new(0.5, -175, 0.1, -70)
    game:GetService("TweenService"):Create(frame, 
        TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), 
        {Position = UDim2.new(0.5, -175, 0.1, 10)}
    ):Play()
    
    game:GetService("Debris"):AddItem(notif, duration)
end

-- Função para atualizar personagem
local function UpdateCharacter()
    GZIN.Character = GZIN.Player.Character
    if GZIN.Character then
        GZIN.Humanoid = GZIN.Character:FindFirstChild("Humanoid")
        GZIN.RootPart = GZIN.Character:FindFirstChild("HumanoidRootPart")
        return true
    end
    return false
end

-- Sistema Anti AFK
local function AntiAFK()
    if GZIN.Settings.AntiAFK then
        game:GetService("VirtualUser"):CaptureController()
        game:GetService("VirtualUser"):ClickButton2(Vector2.new())
        game:GetService("VirtualUser"):ClickButton2(Vector2.new())
    end
end

-- Auto Stats
local function AutoStats()
    if GZIN.Settings.AutoStats and GZIN.Player then
        local stats = GZIN.Player:FindFirstChild("Data") and GZIN.Player.Data:FindFirstChild("Stats")
        if stats and stats.Value > 0 then
            local melee = GZIN.Player:FindFirstChild("Melee")
            if melee then
                melee.Level = melee.Level + stats.Value
                stats.Value = 0
            end
        end
    end
end

-- Auto Haki
local function AutoHaki()
    if GZIN.Settings.AutoHaki and GZIN.Character then
        local haki = GZIN.Character:FindFirstChild("Haki")
        if haki and not haki.Value then
            game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer("EnableHaki")
        end
    end
end

-- Auto Observation Haki
local function AutoObservation()
    if GZIN.Settings.AutoObservation and GZIN.Player then
        local obs = GZIN.Player:FindFirstChild("Observation")
        if obs and obs.Value < 1 then
            game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer("BuyObservation")
        end
    end
end

-- Fast Attack
local function FastAttack()
    if GZIN.Settings.FastAttack and GZIN.Character then
        local animator = GZIN.Character:FindFirstChild("Animator")
        if animator then
            for _, track in pairs(animator:GetPlayingAnimationTracks()) do
                track:Stop()
            end
        end
    end
end

-- Auto Collect Drops
local function AutoCollectDrops()
    if GZIN.Settings.AutoCollect and GZIN.RootPart then
        for _, v in pairs(workspace:GetChildren()) do
            if v:IsA("Tool") and v:FindFirstChild("Handle") then
                local distance = (v.Handle.Position - GZIN.RootPart.Position).Magnitude
                if distance < 50 then
                    v.Handle.CFrame = GZIN.RootPart.CFrame
                    fireclickdetector(v:FindFirstChild("ClickDetector"))
                    wait(0.2)
                end
            end
        end
    end
end

-- Teleport para ilhas
local function TeleportToIsland(islandName)
    for _, v in pairs(workspace:GetChildren()) do
        if v:IsA("Model") and v.Name:lower():find(islandName:lower()) then
            local root = v:FindFirstChild("HumanoidRootPart") or v:FindFirstChild("RootPart")
            if root and GZIN.RootPart then
                GZIN.RootPart.CFrame = root.CFrame * CFrame.new(0, 5, 0)
                CreateNotification("Teleport", "Teleportado para " .. islandName, 3)
                return true
            end
        end
    end
    CreateNotification("Erro", "Ilha não encontrada: " .. islandName, 3)
    return false
end

-- Teleport para NPCs
local function TeleportToNPC(npcName)
    for _, v in pairs(workspace:GetChildren()) do
        if v:IsA("Model") and v:FindFirstChild("Humanoid") and v.Name:lower():find(npcName:lower()) then
            local root = v:FindFirstChild("HumanoidRootPart")
            if root and GZIN.RootPart then
                GZIN.RootPart.CFrame = root.CFrame * CFrame.new(0, 3, -5)
                CreateNotification("Teleport", "Teleportado para " .. npcName, 3)
                return true
            end
        end
    end
    CreateNotification("Erro", "NPC não encontrado: " .. npcName, 3)
    return false
end

-- Auto Farm
local function AutoFarm()
    if not GZIN.Settings.AutoFarm or not UpdateCharacter() then return end
    
    local target = nil
    local minDistance = 999999
    
    for _, v in pairs(workspace:GetChildren()) do
        if v:IsA("Model") and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
            if v:FindFirstChild("HumanoidRootPart") then
                local distance = (v.HumanoidRootPart.Position - GZIN.RootPart.Position).Magnitude
                if distance < 200 and distance < minDistance then
                    local isBoss = v:FindFirstChild("Boss") or v.Name:lower():find("boss")
                    if (GZIN.Settings.AutoBosses and isBoss) or (not isBoss and not GZIN.Settings.AutoBosses) then
                        target = v
                        minDistance = distance
                    end
                end
            end
        end
    end
    
    if target and target.HumanoidRootPart then
        GZIN.RootPart.CFrame = target.HumanoidRootPart.CFrame * CFrame.new(0, 0, -5)
        wait(0.1)
        
        -- Atacar
        local weapon = GZIN.Character:FindFirstChild(GZIN.Settings.SelectedWeapon)
        if weapon then
            local args = {weapon}
            game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer("Attack", args)
        end
        
        -- Auto Quest
        if GZIN.Settings.AutoQuest then
            local questData = GZIN.Player:FindFirstChild("Quest")
            if questData and questData.Value == "" then
                local args = {"StartQuest", target.Name}
                game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer(args)
            end
        end
        
        -- Auto Race
        if GZIN.Settings.AutoRace then
            local race = GZIN.Player:FindFirstChild("Race")
            if race then
                local args = {"Race", "V4"}
                game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer(args)
            end
        end
    end
end

-- Loop principal
game:GetService("RunService").Heartbeat:Connect(function()
    if GZIN.Settings.AutoFarm then
        pcall(AutoFarm)
    end
    if GZIN.Settings.AutoCollect then
        pcall(AutoCollectDrops)
    end
    if GZIN.Settings.AutoStats then
        pcall(AutoStats)
    end
    if GZIN.Settings.AutoHaki then
        pcall(AutoHaki)
    end
    if GZIN.Settings.AutoObservation then
        pcall(AutoObservation)
    end
    if GZIN.Settings.FastAttack then
        pcall(FastAttack)
    end
    pcall(AntiAFK)
end)

-- Interface do Hub
local function CreateUI()
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "GZIN_HUB"
    screenGui.Parent = game.CoreGui
    
    -- Frame principal
    local mainFrame = Instance.new("Frame")
    mainFrame.Size = UDim2.new(0, 450, 0, 550)
    mainFrame.Position = UDim2.new(0.5, -225, 0.5, -275)
    mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
    mainFrame.BackgroundTransparency = 0.05
    mainFrame.BorderSizePixel = 0
    mainFrame.ClipsDescendants = true
    mainFrame.Parent = screenGui
    
    -- Background gradient
    local background = Instance.new("Frame")
    background.Size = UDim2.new(1, 0, 1, 0)
    background.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    background.BackgroundTransparency = 0.9
    background.Parent = mainFrame
    
    local backgroundGradient = Instance.new("UIGradient")
    backgroundGradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(40, 40, 50)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(20, 20, 30))
    })
    backgroundGradient.Parent = background
    
    -- Corner
    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 12)
    mainCorner.Parent = mainFrame
    
    -- Título
    local titleFrame = Instance.new("Frame")
    titleFrame.Size = UDim2.new(1, 0, 0, 50)
    titleFrame.BackgroundColor3 = Color3.fromRGB(255, 200, 50)
    titleFrame.BackgroundTransparency = 0.2
    titleFrame.Parent = mainFrame
    
    local titleCorner = Instance.new("UICorner")
    titleCorner.CornerRadius = UDim.new(0, 12)
    titleCorner.Parent = titleFrame
    
    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, -40, 1, 0)
    titleLabel.Position = UDim2.new(0, 20, 0, 0)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Text = "GZIN HUB"
    titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    titleLabel.TextScaled = true
    titleLabel.Font = Enum.Font.GothamBold
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = titleFrame
    
    -- Botão minimizar
    local minimizeBtn = Instance.new("TextButton")
    minimizeBtn.Size = UDim2.new(0, 30, 0, 30)
    minimizeBtn.Position = UDim2.new(1, -40, 0, 10)
    minimizeBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    minimizeBtn.BackgroundTransparency = 0.5
    minimizeBtn.Text = "-"
    minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    minimizeBtn.TextScaled = true
    minimizeBtn.Font = Enum.Font.GothamBold
    minimizeBtn.Parent = titleFrame
    
    local minCorner = Instance.new("UICorner")
    minCorner.CornerRadius = UDim.new(0, 6)
    minCorner.Parent = minimizeBtn
    
    local minimized = false
    
    minimizeBtn.MouseButton1Click:Connect(function()
        minimized = not minimized
        if minimized then
            mainFrame.Size = UDim2.new(0, 450, 0, 50)
            minimizeBtn.Text = "+"
        else
            mainFrame.Size = UDim2.new(0, 450, 0, 550)
            minimizeBtn.Text = "-"
        end
    end)
    
    -- Scroll frame para conteúdo
    local scrollFrame = Instance.new("ScrollingFrame")
    scrollFrame.Size = UDim2.new(1, -20, 1, -70)
    scrollFrame.Position = UDim2.new(0, 10, 0, 60)
    scrollFrame.BackgroundTransparency = 1
    scrollFrame.ScrollBarThickness = 4
    scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(255, 200, 50)
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
    scrollFrame.Parent = mainFrame
    
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.FillDirection = Enum.FillDirection.Vertical
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = scrollFrame
    
    local function CreateSection(title)
        local section = Instance.new("Frame")
        section.Size = UDim2.new(1, 0, 0, 0)
        section.BackgroundTransparency = 1
        section.Parent = scrollFrame
        
        local titleLabel2 = Instance.new("TextLabel")
        titleLabel2.Size = UDim2.new(1, 0, 0, 25)
        titleLabel2.BackgroundTransparency = 1
        titleLabel2.Text = title
        titleLabel2.TextColor3 = Color3.fromRGB(255, 200, 50)
        titleLabel2.TextScaled = true
        titleLabel2.Font = Enum.Font.GothamBold
        titleLabel2.TextXAlignment = Enum.TextXAlignment.Left
        titleLabel2.Parent = section
        
        local line = Instance.new("Frame")
        line.Size = UDim2.new(1, 0, 0, 2)
        line.Position = UDim2.new(0, 0, 0, 28)
        line.BackgroundColor3 = Color3.fromRGB(255, 200, 50)
        line.BackgroundTransparency = 0.5
        line.Parent = section
        
        return section, titleLabel2
    end
    
    local function CreateToggle(parent, label, callback)
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(1, 0, 0, 30)
        frame.BackgroundTransparency = 1
        frame.Parent = parent
        
        local label2 = Instance.new("TextLabel")
        label2.Size = UDim2.new(0.7, 0, 1, 0)
        label2.BackgroundTransparency = 1
        label2.Text = label
        label2.TextColor3 = Color3.fromRGB(200, 200, 210)
        label2.TextScaled = true
        label2.Font = Enum.Font.Gotham
        label2.TextXAlignment = Enum.TextXAlignment.Left
        label2.Parent = frame
        
        local toggleBtn = Instance.new("TextButton")
        toggleBtn.Size = UDim2.new(0, 50, 0, 24)
        toggleBtn.Position = UDim2.new(0.8, 0, 0.5, -12)
        toggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
        toggleBtn.Text = "OFF"
        toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        toggleBtn.TextScaled = true
        toggleBtn.Font = Enum.Font.GothamBold
        toggleBtn.Parent = frame
        
        local toggleCorner = Instance.new("UICorner")
        toggleCorner.CornerRadius = UDim.new(0, 4)
        toggleCorner.Parent = toggleBtn
        
        local state = false
        
        toggleBtn.MouseButton1Click:Connect(function()
            state = not state
            toggleBtn.Text = state and "ON" or "OFF"
            toggleBtn.BackgroundColor3 = state and Color3.fromRGB(50, 200, 50) or Color3.fromRGB(60, 60, 70)
            callback(state)
        end)
        
        return toggleBtn, state
    end
    
    -- Criar seções da interface
    local farmSection, _ = CreateSection("⚔️ Auto Farm")
    local farmToggle, farmState = CreateToggle(farmSection, "Auto Farm", function(state)
        GZIN.Settings.AutoFarm = state
    end)
    
    -- Adicionar opções de farm
    local farmOptions = Instance.new("Frame")
    farmOptions.Size = UDim2.new(1, 0, 0, 0)
    farmOptions.BackgroundTransparency = 1
    farmOptions.Parent = farmSection
    
    local layout2 = Instance.new("UIListLayout")
    layout2.Padding = UDim.new(0, 4)
    layout2.FillDirection = Enum.FillDirection.Vertical
    layout2.SortOrder = Enum.SortOrder.LayoutOrder
    layout2.Parent = farmOptions
    
    -- Velocidade do farm
    local speedFrame = Instance.new("Frame")
    speedFrame.Size = UDim2.new(1, 0, 0, 30)
    speedFrame.BackgroundTransparency = 1
    speedFrame.Parent = farmOptions
    
    local speedLabel = Instance.new("TextLabel")
    speedLabel.Size = UDim2.new(0.5, 0, 1, 0)
    speedLabel.BackgroundTransparency = 1
    speedLabel.Text = "Velocidade: " .. GZIN.Settings.FarmSpeed
    speedLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
    speedLabel.TextScaled = true
    speedLabel.Font = Enum.Font.Gotham
    speedLabel.TextXAlignment = Enum.TextXAlignment.Left
    speedLabel.Parent = speedFrame
    
    local speedSlider = Instance.new("TextButton")
    speedSlider.Size = UDim2.new(0.4, 0, 0.8, 0)
    speedSlider.Position = UDim2.new(0.6, 0, 0.1, 0)
    speedSlider.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    speedSlider.Text = tostring(GZIN.Settings.FarmSpeed)
    speedSlider.TextColor3 = Color3.fromRGB(255, 255, 255)
    speedSlider.TextScaled = true
    speedSlider.Font = Enum.Font.GothamBold
    speedSlider.Parent = speedFrame
    
    local sliderCorner = Instance.new("UICorner")
    sliderCorner.CornerRadius = UDim.new(0, 4)
    sliderCorner.Parent = speedSlider
    
    speedSlider.MouseButton1Click:Connect(function()
        local speed = GZIN.Settings.FarmSpeed
        if speed < 30 then
            speed = speed + 1
        else
            speed = 1
        end
        GZIN.Settings.FarmSpeed = speed
        speedSlider.Text = tostring(speed)
        speedLabel.Text = "Velocidade: " .. speed
    end)
    
    -- Armas
    local weaponFrame = Instance.new("Frame")
    weaponFrame.Size = UDim2.new(1, 0, 0, 30)
    weaponFrame.BackgroundTransparency = 1
    weaponFrame.Parent = farmOptions
    
    local weaponLabel = Instance.new("TextLabel")
    weaponLabel.Size = UDim2.new(0.4, 0, 1, 0)
    weaponLabel.BackgroundTransparency = 1
    weaponLabel.Text = "Arma: " .. GZIN.Settings.SelectedWeapon
    weaponLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
    weaponLabel.TextScaled = true
    weaponLabel.Font = Enum.Font.Gotham
    weaponLabel.TextXAlignment = Enum.TextXAlignment.Left
    weaponLabel.Parent = weaponFrame
    
    local weaponBtn = Instance.new("TextButton")
    weaponBtn.Size = UDim2.new(0.5, 0, 0.8, 0)
    weaponBtn.Position = UDim2.new(0.5, 0, 0.1, 0)
    weaponBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    weaponBtn.Text = "Sword"
    weaponBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    weaponBtn.TextScaled = true
    weaponBtn.Font = Enum.Font.GothamBold
    weaponBtn.Parent = weaponFrame
    
    local weaponCorner = Instance.new("UICorner")
    weaponCorner.CornerRadius = UDim.new(0, 4)
    weaponCorner.Parent = weaponBtn
    
    local weapons = {"Sword", "Melee", "Gun", "Fruit"}
    local currentWeapon = 1
    
    weaponBtn.MouseButton1Click:Connect(function()
        currentWeapon = currentWeapon % #weapons + 1
        GZIN.Settings.SelectedWeapon = weapons[currentWeapon]
        weaponBtn.Text = weapons[currentWeapon]
        weaponLabel.Text = "Arma: " .. weapons[currentWeapon]
    end)
    
    -- Auto Bosses
    local bossToggle, bossState = CreateToggle(farmOptions, "Auto Bosses", function(state)
        GZIN.Settings.AutoBosses = state
    end)
    
    -- Botões de atalho para toggles principais
    local togglesSection, _ = CreateSection("🔧 Configurações")
    
    CreateToggle(togglesSection, "Auto Quest", function(state)
        GZIN.Settings.AutoQuest = state
    end)
    
    CreateToggle(togglesSection, "Auto Haki", function(state)
        G
