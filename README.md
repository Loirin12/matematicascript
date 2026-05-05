-- LocalScript em StarterGui.MathGUI

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local answerRemote = ReplicatedStorage:FindFirstChild("AnswerRemote")
local questionRemote = ReplicatedStorage:FindFirstChild("QuestionRemote")

-- Variáveis
local autoAnswerActive = false
local antiAfkActive = false
local currentQuestion = nil
local currentOptions = {}

-- ============ CRIAR INTERFACE ============

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MathTowerGUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame principal
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 350, 0, 550)
mainFrame.Position = UDim2.new(0.5, -175, 0.5, -275)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
mainFrame.BackgroundTransparency = 0.05
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 50)
title.Position = UDim2.new(0, 0, 0, 10)
title.BackgroundTransparency = 1
title.Text = "MATH TOWER RACE"
title.TextColor3 = Color3.fromRGB(255, 215, 0)
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.Parent = mainFrame

-- Subtítulo
local subTitle = Instance.new("TextLabel")
subTitle.Size = UDim2.new(1, 0, 0, 25)
subTitle.Position = UDim2.new(0, 0, 0, 55)
subTitle.BackgroundTransparency = 1
subTitle.Text = "Complete Math System"
subTitle.TextColor3 = Color3.fromRGB(150, 150, 150)
subTitle.TextSize = 12
subTitle.Font = Enum.Font.Gotham
subTitle.Parent = mainFrame

-- Botão AUTO ANSWER
local autoAnswerFrame = Instance.new("Frame")
autoAnswerFrame.Size = UDim2.new(0.8, 0, 0, 45)
autoAnswerFrame.Position = UDim2.new(0.1, 0, 0, 100)
autoAnswerFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
autoAnswerFrame.BorderSizePixel = 0
autoAnswerFrame.Parent = mainFrame

local autoAnswerBtn = Instance.new("TextButton")
autoAnswerBtn.Size = UDim2.new(1, 0, 1, 0)
autoAnswerBtn.BackgroundTransparency = 1
autoAnswerBtn.Text = "Auto Answer"
autoAnswerBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
autoAnswerBtn.TextSize = 16
autoAnswerBtn.Font = Enum.Font.GothamBold
autoAnswerBtn.Parent = autoAnswerFrame

local autoAnswerStatus = Instance.new("TextLabel")
autoAnswerStatus.Size = UDim2.new(0, 60, 1, 0)
autoAnswerStatus.Position = UDim2.new(1, -70, 0, 0)
autoAnswerStatus.BackgroundTransparency = 1
autoAnswerStatus.Text = "OFF"
autoAnswerStatus.TextColor3 = Color3.fromRGB(255, 100, 100)
autoAnswerStatus.TextSize = 14
autoAnswerStatus.TextXAlignment = Enum.TextXAlignment.Right
autoAnswerStatus.Parent = autoAnswerFrame

-- Botão ANTI-AFK
local antiAfkFrame = Instance.new("Frame")
antiAfkFrame.Size = UDim2.new(0.8, 0, 0, 45)
antiAfkFrame.Position = UDim2.new(0.1, 0, 0, 160)
antiAfkFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
antiAfkFrame.BorderSizePixel = 0
antiAfkFrame.Parent = mainFrame

local antiAfkBtn = Instance.new("TextButton")
antiAfkBtn.Size = UDim2.new(1, 0, 1, 0)
antiAfkBtn.BackgroundTransparency = 1
antiAfkBtn.Text = "Anti-AFK"
antiAfkBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
antiAfkBtn.TextSize = 16
antiAfkBtn.Font = Enum.Font.GothamBold
antiAfkBtn.Parent = antiAfkFrame

local antiAfkStatus = Instance.new("TextLabel")
antiAfkStatus.Size = UDim2.new(0, 60, 1, 0)
antiAfkStatus.Position = UDim2.new(1, -70, 0, 0)
antiAfkStatus.BackgroundTransparency = 1
antiAfkStatus.Text = "OFF"
antiAfkStatus.TextColor3 = Color3.fromRGB(255, 100, 100)
antiAfkStatus.TextSize = 14
antiAfkStatus.TextXAlignment = Enum.TextXAlignment.Right
antiAfkStatus.Parent = antiAfkFrame

-- Divisória
local divider = Instance.new("Frame")
divider.Size = UDim2.new(0.85, 0, 0, 2)
divider.Position = UDim2.new(0.075, 0, 0, 220)
divider.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
divider.BorderSizePixel = 0
divider.Parent = mainFrame

-- Labels de pontos e nível
local pointsLabel = Instance.new("TextLabel")
pointsLabel.Size = UDim2.new(0.4, 0, 0, 30)
pointsLabel.Position = UDim2.new(0.05, 0, 0, 235)
pointsLabel.BackgroundTransparency = 1
pointsLabel.Text = "Pontos: 0"
pointsLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
pointsLabel.TextSize = 14
pointsLabel.TextXAlignment = Enum.TextXAlignment.Left
pointsLabel.Font = Enum.Font.GothamBold
pointsLabel.Parent = mainFrame

local levelLabel = Instance.new("TextLabel")
levelLabel.Size = UDim2.new(0.4, 0, 0, 30)
levelLabel.Position = UDim2.new(0.55, 0, 0, 235)
levelLabel.BackgroundTransparency = 1
levelLabel.Text = "Nível: 1"
levelLabel.TextColor3 = Color3.fromRGB(255, 200, 100)
levelLabel.TextSize = 14
levelLabel.TextXAlignment = Enum.TextXAlignment.Right
levelLabel.Font = Enum.Font.GothamBold
levelLabel.Parent = mainFrame

-- Pergunta atual
local questionFrame = Instance.new("Frame")
questionFrame.Size = UDim2.new(0.85, 0, 0, 60)
questionFrame.Position = UDim2.new(0.075, 0, 0, 275)
questionFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
questionFrame.BackgroundTransparency = 0.2
questionFrame.BorderSizePixel = 0
questionFrame.Parent = mainFrame

local questionText = Instance.new("TextLabel")
questionText.Size = UDim2.new(1, 0, 1, 0)
questionText.BackgroundTransparency = 1
questionText.Text = "Carregando..."
questionText.TextColor3 = Color3.fromRGB(255, 255, 255)
questionText.TextSize = 24
questionText.Font = Enum.Font.GothamBold
questionText.Parent = questionFrame

-- Label do tipo da questão
local typeLabel = Instance.new("TextLabel")
typeLabel.Size = UDim2.new(0.85, 0, 0, 20)
typeLabel.Position = UDim2.new(0.075, 0, 0, 340)
typeLabel.BackgroundTransparency = 1
typeLabel.Text = "Assunto: ---"
typeLabel.TextColor3 = Color3.fromRGB(150, 150, 200)
typeLabel.TextSize = 11
typeLabel.Font = Enum.Font.Gotham
typeLabel.Parent = mainFrame

-- Frame das respostas
local respostaFrame = Instance.new("Frame")
respostaFrame.Size = UDim2.new(0.9, 0, 0, 120)
respostaFrame.Position = UDim2.new(0.05, 0, 0, 370)
respostaFrame.BackgroundTransparency = 1
respostaFrame.Parent = mainFrame

-- Criar 4 botões de resposta
local botoes = {}
local cores = {
    Color3.fromRGB(255, 80, 80),
    Color3.fromRGB(80, 255, 80),
    Color3.fromRGB(80, 80, 255),
    Color3.fromRGB(255, 200, 80)
}

for i = 1, 4 do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.45, 0, 0, 50)
    btn.Position = UDim2.new(i == 1 or i == 3 and 0.05 or 0.5, 0, i <= 2 and 0 or 0.55, 0)
    btn.BackgroundColor3 = cores[i]
    btn.Text = "?"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 18
    btn.Font = Enum.Font.GothamBold
    btn.Parent = respostaFrame
    botoes[i] = btn
    
    btn.MouseButton1Click:Connect(function()
        if answerRemote then
            answerRemote:FireServer(btn.Text)
        end
    end)
end

-- ============ COISAS DO JOGO ============

-- Atualizar pontos e nível
local function updateStats()
    local points = player:GetAttribute("Points") or 0
    local level = player:GetAttribute("Level") or 1
    pointsLabel.Text = "Pontos: " .. points
    levelLabel.Text = "Nível: " .. level
end

player:GetAttributeChangedSignal("Points"):Connect(updateStats)
player:GetAttributeChangedSignal("Level"):Connect(updateStats)
updateStats()

-- Receber pergunta do servidor
if questionRemote then
    questionRemote.OnClientEvent:Connect(function(data)
        currentQuestion = data.text
        currentOptions = data.options or {}
        
        questionText.Text = data.text
        
        -- Mostrar tipo da questão
        local typeNames = {
            soma = "➕ Soma",
            subtracao = "➖ Subtração",
            multiplicacao = "✖️ Multiplicação",
            divisao = "➗ Divisão",
            potencia = "🔺 Potenciação",
            raiz = "√ Raiz Quadrada",
            angulo = "📐 Ângulos",
            fracao = "🧮 Frações",
            equacao = "📏 Equações",
            geometria = "🔷 Geometria",
            log = "📊 Logaritmos",
            trigo = "📐 Trigonometria",
            media = "📈 Média",
            porcentagem = "% Porcentagem",
            primo = "🔢 Números Primos",
            metrico = "⚖️ Sistema Métrico"
        }
        
        local typeName = typeNames[data.type] or "📚 Matemática"
        typeLabel.Text = "Assunto: " .. typeName
        
        -- Distribuir opções nos botões
        for i = 1, 4 do
            if currentOptions[i] then
                botoes[i].Text = tostring(currentOptions[i])
            else
                botoes[i].Text = "?"
            end
        end
    end)
end

-- ============ AUTO ANSWER ============

local function solveMathQuestion(question)
    -- Potenciação
    local base, exp = question:match("(%d+)%(%%?(%d+)")
    if base and exp then
        return tonumber(base) ^ tonumber(exp)
    end
    
    -- Formato 2³
    base, exp = question:match("(%d+)([³⁴⁵⁶⁷⁸⁹])")
    if base and exp then
        local expTable = {["³"]=3, ["⁴"]=4, ["⁵"]=5, ["⁶"]=6, ["⁷"]=7, ["⁸"]=8, ["⁹"]=9}
        return tonumber(base) ^ expTable[exp]
    end
    
    -- Raiz quadrada
    local num = question:match("√(%d+)")
    if num then
        return math.sqrt(tonumber(num))
    end
    
    -- Logaritmos
    local logVal = question:match("log (%d+)")
    if logVal then
        return math.log10(tonumber(logVal))
    end
    
    local logVal2 = question:match("log₂ (%d+)")
    if logVal2 then
        return math.log(tonumber(logVal2)) / math.log(2)
    end
    
    -- Trigonometria
    local trigo = {
        ["sen 0°"] = 0, ["sen 30°"] = 0.5, ["sen 45°"] = 0.707, ["sen 60°"] = 0.866, ["sen 90°"] = 1,
        ["sen 180°"] = 0, ["cos 0°"] = 1, ["cos 60°"] = 0.5, ["cos 90°"] = 0, ["cos 180°"] = -1,
        ["tg 0°"] = 0, ["tg 45°"] = 1, ["tg 30°"] = 0.577,
    }
    if trigo[question:lower()] then
        return trigo[question:lower()]
    end
    
    -- Multiplicação
    local a, b = question:match("(%d+) x (%d+)")
    if a and b then return tonumber(a) * tonumber(b) end
    
    -- Soma
    a, b = question:match("(%d+) %+ (%d+)")
    if a and b then return tonumber(a) + tonumber(b) end
    
    -- Subtração
    a, b = question:match("(%d+) %- (%d+)")
    if a and b then return tonumber(a) - tonumber(b) end
    
    -- Divisão
    a, b = question:match("(%d+) / (%d+)")
    if a and b then return tonumber(a) / tonumber(b) end
    
    -- Porcentagem
    local pct, val = question:match("(%d+)%% de (%d+)")
    if pct and val then return (tonumber(pct) / 100) * tonumber(val) end
    
    -- Média
    if question:match("Média de") then
        local numbers = {}
        for num in question:gmatch("%d+") do
            table.insert(numbers, tonumber(num))
        end
        local sum = 0
        for _, n in ipairs(numbers) do sum = sum + n end
        return sum / #numbers
    end
    
    return nil
end

local function startAutoAnswer()
    while autoAnswerActive do
        if currentQuestion then
            local answer = solveMathQuestion(currentQuestion)
            if answer then
                -- Arredondar para 2 casas decimais
                answer = math.floor(answer * 100 + 0.5) / 100
                
                -- Procurar o botão com a resposta
                for _, btn in ipairs(botoes) do
                    local btnValue = tonumber(btn.Text)
                    if btnValue and math.abs(btnValue - answer) < 0.01 then
                        btn:Fire()
                        break
                    end
                end
            end
        end
        task.wait(0.3)
    end
end

autoAnswerBtn.MouseButton1Click:Connect(function()
    autoAnswerActive = not autoAnswerActive
    autoAnswerStatus.Text = autoAnswerActive and "ON" or "OFF"
    autoAnswerStatus.TextColor3 = autoAnswerActive and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    
    if autoAnswerActive then
        task.spawn(startAutoAnswer)
    end
end)

-- ============ ANTI-AFK ============

local function startAntiAFK()
    local UIS = game:GetService("UserInputService")
    local runService = game:GetService("RunService")
    
    while antiAfkActive do
        -- Simular movimento do mouse
        local currentPos = UIS:GetMouseLocation()
        UIS:SetMouseDelta(Vector2.new(2, 0))
        task.wait(0.1)
        UIS:SetMouseDelta(Vector2.new(-2, 0))
        
        -- Pequeno movimento da câmera
        local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        if hrp then
            local rot = hrp.Orientation
            hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(1), 0)
            task.wait(0.1)
            hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(-1), 0)
        end
        
        task.wait(45) -- Espera 45 segundos
    end
end

antiAfkBtn.MouseButton1Click:Connect(function()
    antiAfkActive = not antiAfkActive
    antiAfkStatus.Text = antiAfkActive and "ON" or "OFF"
    antiAfkStatus.TextColor3 = antiAfkActive and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    
    if antiAfkActive then
        task.spawn(startAntiAFK)
    end
end)

-- Arrastar menu
local dragging = false
local dragInput
local dragStart
local startPos

mainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

mainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

print("✅ Sistema de Matemática Carregado!")
print("📚 Assuntos disponíveis: Soma, Subtração, Multiplicação, Divisão, Potenciação, Raiz, Ângulos, Frações, Equações, Geometria, Logaritmos, Trigonometria, Média, Porcentagem, Números Primos, Sistema Métrico")
