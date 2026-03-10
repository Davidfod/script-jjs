--[[
    AUTO-POLICHINELO EB
    By: CyberNoDry (wcyber)
    Funciona nos principais executores (Xeno, Delta, Fluxus)
]]

local Player = game:GetService("Players").LocalPlayer
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

-- Função auxiliar para criar elementos
local function Create(cls, props)
    local inst = Instance.new(cls)
    for i, v in pairs(props) do inst[i] = v end
    return inst
end

-- TENTATIVA DE PEGAR O CLIENT DE POLICHINELOS DO JOGO
local PolichinelosClient = Player.PlayerGui:FindFirstChild("PolichinelosClient", true)
local IsBotRunning = false

-- INTERFACE PRINCIPAL
local ScreenGui = Create("ScreenGui", { Name = "CyberNoDry_AutoFarm", Parent = CoreGui or Player.PlayerGui })
local MainFrame = Create("Frame", {
    Name = "MainFrame",
    Parent = ScreenGui,
    BackgroundColor3 = Color3.fromRGB(15, 15, 15),
    BorderSizePixel = 0,
    Position = UDim2.new(0.5, -100, 0.5, -75),
    Size = UDim2.new(0, 220, 0, 160),
    Active = true,
    Draggable = true -- Permite mover a frame
})

Create("UICorner", { Parent = MainFrame, CornerRadius = UDim.new(0, 8) })
local Stroke = Create("UIStroke", { Parent = MainFrame, Thickness = 2, Color = Color3.fromRGB(255, 215, 0) }) -- GOLD

-- Título e Créditos
local Title = Create("TextLabel", {
    Parent = MainFrame,
    Text = "CyberNoDry Hub",
    Size = UDim2.new(1, 0, 0, 30),
    BackgroundTransparency = 1,
    TextColor3 = Color3.fromRGB(255, 215, 0),
    Font = Enum.Font.GothamBold,
    TextSize = 14
})

local Credits = Create("TextLabel", {
    Parent = MainFrame,
    Text = "Dev: wcyber / CyberNoDry",
    Position = UDim2.new(0, 0, 1, -20),
    Size = UDim2.new(1, 0, 0, 20),
    BackgroundTransparency = 1,
    TextColor3 = Color3.fromRGB(150, 150, 150),
    Font = Enum.Font.Gotham,
    TextSize = 10
})

-- Botão ATIVAR / DESATIVAR
local ToggleBtn = Create("TextButton", {
    Parent = MainFrame,
    Name = "Toggle",
    Text = "ATIVAR BOT",
    Position = UDim2.new(0.1, 0, 0.35, 0),
    Size = UDim2.new(0.8, 0, 0, 35),
    BackgroundColor3 = Color3.fromRGB(30, 30, 30),
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 12
})
Create("UICorner", { Parent = ToggleBtn })

-- Botão MINIMIZAR
local MinBtn = Create("TextButton", {
    Parent = MainFrame,
    Text = "-",
    Position = UDim2.new(1, -55, 0, 5),
    Size = UDim2.new(0, 20, 0, 20),
    BackgroundColor3 = Color3.fromRGB(40, 40, 40),
    TextColor3 = Color3.new(1, 1, 1)
})

-- Botão FECHAR
local CloseBtn = Create("TextButton", {
    Parent = MainFrame,
    Text = "X",
    Position = UDim2.new(1, -30, 0, 5),
    Size = UDim2.new(0, 20, 0, 20),
    BackgroundColor3 = Color3.fromRGB(150, 0, 0),
    TextColor3 = Color3.new(1, 1, 1)
})

-- LÓGICA DO BOT (Baseada no decompiler)
local function AutoFarmLoop()
    while IsBotRunning do
        task.wait(0.1) -- Velocidade do clique
        pcall(function()
            -- O script do jogo armazena o estado do minigame em um atributo ou variável upvalue.
            -- Como somos um script externo, vamos forçar a função "Complete" que o jogo usa.
            if getgenv().Complete then
                getgenv().Complete()
            else
                -- Fallback: Tenta disparar o Remote do servidor diretamente para ganhar ponto
                local Remote = game:GetService("ReplicatedStorage").Remotes.Polichinelos
                Remote:FireServer("Add", 1)
            end
        end)
    end
end

-- Eventos da Interface
ToggleBtn.MouseButton1Click:Connect(function()
    IsBotRunning = not IsBotRunning
    if IsBotRunning then
        ToggleBtn.Text = "BOT: LIGADO"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
        task.spawn(AutoFarmLoop)
    else
        ToggleBtn.Text = "BOT: DESLIGADO"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    end
end)

MinBtn.MouseButton1Click:Connect(function()
    ToggleBtn.Visible = not ToggleBtn.Visible
    Credits.Visible = not Credits.Visible
    MainFrame.Size = ToggleBtn.Visible and UDim2.new(0, 220, 0, 160) or UDim2.new(0, 220, 0, 35)
end)

CloseBtn.MouseButton1Click:Connect(function()
    IsBotRunning = false
    ScreenGui:Destroy()
end)
