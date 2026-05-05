-- LocalScript em StarterGui.MathGUI (VERSÃO CORRIGIDA)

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
local botoesResposta = {} -- Armazenar os botões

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
mainFrame.Active = true
mainFrame.Draggable = true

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
subTitle.Text = "Auto Solve System"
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

-- Label de status do Auto Answer
local autoAnswerDebug = Instance.new("TextLabel")
autoAnswerDebug.Size = UDim2.new(0.85, 0, 0, 20)
autoAnswerDebug.Position = UDim2.new(0.075, 0, 0, 360)
autoAnswerDebug.BackgroundTransparency = 1
autoAnswerDebug.Text = "⚙️ Auto Answer: Aguardando"
autoAnswerDebug.TextColor3 = Color3.fromRGB(200, 200, 200)
autoAnswerDebug.TextSize = 11
autoAnswerDebug.Font = Enum.Font.Gotham
autoAnswerDebug.Parent = mainFrame

-- Frame das respostas (botões 1, 2, 3, 4)
local respostaFrame = Instance.new("Frame")
respostaFrame.Size = UDim2.new(0.9, 0, 0, 120)
respostaFrame.Position = UDim2.new(0.05, 0, 0, 390)
respostaFrame.BackgroundTransparency = 1
respostaFrame.Parent = mainFrame

-- Criar 4 botões de resposta (1, 2, 3, 4)
local botoes = {}
local cores = {
    Color3.fromRGB(255, 80, 80),   -- Botão 1
    Color3.fromRGB(80, 255, 80),   -- Botão 2
    Color3.fromRGB(80, 80, 255),   -- Botão 3
    Color3.fromRGB(255, 200, 80)    -- Botão 4
}

-- Posições dos botões (2x2 grid)
local posicoes = {
    {0.05, 0},     -- Botão 1: canto superior esquerdo
    {0.525, 0},    -- Botão 2: canto superior direito
    {0.05, 0.55},  -- Botão 3: canto inferior esquerdo
    {0.525, 0.55}  -- Botão 4: canto inferior direito
}

for i = 1, 4 do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.425, 0, 0, 50)
    btn.Position = UDim2.new(posicoes[i][1], 0, posicoes[i][2], 0)
    btn.BackgroundColor3 = cores[i]
    btn.Text = tostring(i)  -- Mostra 1, 2, 3, 4
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 24
    btn.Font = Enum.Font.GothamBold
    btn.Parent = respostaFrame
    botoes[i] = btn
    
    -- Valor que este botão representa (vai mudar conforme a pergunta)
    btn.Valor = nil
    
    btn.MouseButton1Click:Connect(function()
        if answerRemote and btn.Valor then
            print("🔘 Jogador clicou no botão " .. i .. " (Valor: " .. btn.Valor .. ")")
            answerRemote:FireServer(btn.Valor)
        end
    end)
end

-- ============ ATUALIZAR PONTOS ============

local function updateStats()
    local points = player:GetAttribute("Points") or 0
    local level = player:GetAttribute("Level") or 1
    pointsLabel.Text = "Pontos: " .. points
    levelLabel.Text = "Nível: " .. level
end

player:GetAttributeChangedSignal("Points"):Connect(updateStats)
player:GetAttributeChangedSignal("Level"):Connect(updateStats)
updateStats()

-- ============ RECEBER PERGUNTA DO SERVIDOR ============

if questionRemote then
    questionRemote.OnClientEvent:Connect(function(data)
        currentQuestion = data.text
        currentOptions = data.options or {}
        
        questionText.Text = data.text
        
        -- Nomes dos assuntos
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
        
        -- Distribuir os VALORES nos botões (1, 2, 3, 4)
        for i = 1, 4 do
            if currentOptions[i] then
                botoes[i].Valor = currentOptions[i]
                -- Opcional: mostrar o valor no botão
                botoes[i].Text = tostring(currentOptions[i])
            else
                botoes[i].Valor = nil
                botoes[i].Text = "?"
            end
        end
        
        print("📋 Nova pergunta recebida: " .. data.text)
        print("📋 Opções: " .. table.concat(currentOptions, ", "))
        
        -- Se Auto Answer estiver ativo, responde automaticamente
        if autoAnswerActive then
            task.spawn(function()
                ResponderAutomaticamente()
            end)
        end
    end)
end

-- ============ FUNÇÃO PARA RESPONDER AUTOMATICAMENTE ============

local function solveMathQuestion(question)
    -- Limpar a pergunta
    local q = question:gsub("%s", "")
    
    print("🔍 Calculando: " .. q)
    
    -- ===== POTENCIAÇÃO (2³, 5²) =====
    -- Formato: 2³
    local base, exp = q:match("(%d+)([³⁴⁵⁶⁷⁸⁹])")
    if base and exp then
        local expTable = {["³"]=3, ["⁴"]=4, ["⁵"]=5, ["⁶"]=6, ["⁷"]=7, ["⁸"]=8, ["⁹"]=9}
        local resultado = tonumber(base) ^ expTable[exp]
        print("🔢 Potenciação: " .. base .. "^" .. expTable[exp] .. " = " .. resultado)
        return resultado
    end
    
    -- Formato: 2^3
    base, exp = q:match("(%d+)[%^](%d+)")
    if base and exp then
        local resultado = tonumber(base) ^ tonumber(exp)
        print("🔢 Potenciação: " .. base .. "^" .. exp .. " = " .. resultado)
        return resultado
    end
    
    -- ===== RAIZ QUADRADA =====
    local num = q:match("√(%d+)")
    if num then
        local resultado = math.sqrt(tonumber(num))
        print("🔢 Raiz: √" .. num .. " = " .. resultado)
        return resultado
    end
    
    -- ===== MULTIPLICAÇÃO =====
    local a, b = q:match("(%d+)x(%d+)")
    if a and b then
        local resultado = tonumber(a) * tonumber(b)
        print("🔢 Multiplicação: " .. a .. " x " .. b .. " = " .. resultado)
        return resultado
    end
    
    a, b = q:match("(%d+)%*(%d+)")
    if a and b then
        local resultado = tonumber(a) * tonumber(b)
        print("🔢 Multiplicação: " .. a .. " * " .. b .. " = " .. resultado)
        return resultado
    end
    
    -- ===== SOMA =====
    a, b = q:match("(%d+)%+(%d+)")
    if a and b then
        local resultado = tonumber(a) + tonumber(b)
        print("🔢 Soma: " .. a .. " + " .. b .. " = " .. resultado)
        return resultado
    end
    
    -- ===== SUBTRAÇÃO =====
    a, b = q:match("(%d+)%-(%d+)")
    if a and b then
        local resultado = tonumber(a) - tonumber(b)
        print("🔢 Subtração: " .. a .. " - " .. b .. " = " .. resultado)
        return resultado
    end
    
    -- ===== DIVISÃO =====
    a, b = q:match("(%d+)/(%d+)")
    if a and b then
        local resultado = tonumber(a) / tonumber(b)
        print("🔢 Divisão: " .. a .. " / " .. b .. " = " .. resultado)
        return resultado
    end
    
    -- ===== ÂNGULOS =====
    if q:find("Ângulo reto") or q:find("angulo reto") then
        print("🔢 Ângulo reto = 90")
        return 90
    end
    if q:find("Ângulo raso") or q:find("angulo raso") then
        print("🔢 Ângulo raso = 180")
        return 180
    end
    if q:find("Ângulo completo") or q:find("angulo completo") then
        print("🔢 Ângulo completo = 360")
        return 360
    end
    if q:find("Complemento") then
        local ang = q:match("(%d+)")
        if ang then
            local resultado = 90 - tonumber(ang)
            print("🔢 Complemento de " .. ang .. " = " .. resultado)
            return resultado
        end
    end
    if q:find("Suplemento") then
        local ang = q:match("(%d+)")
        if ang then
            local resultado = 180 - tonumber(ang)
            print("🔢 Suplemento de " .. ang .. " = " .. resultado)
            return resultado
        end
    end
    
    -- ===== TRIGONOMETRIA =====
    local trigo = {
        ["sen0"] = 0, ["sen30"] = 0.5, ["sen45"] = 0.707, ["sen60"] = 0.866, ["sen90"] = 1,
        ["cos0"] = 1, ["cos60"] = 0.5, ["cos90"] = 0, ["cos180"] = -1,
        ["tg0"] = 0, ["tg45"] = 1
    }
    
    for k, v in pairs(trigo) do
        if q:lower():find(k) then
            print("🔢 Trigonometria: " .. k .. " = " .. v)
            return v
        end
    end
    
    -- ===== PORCENTAGEM =====
    local pct, val = q:match("(%d+)%% de (%d+)")
    if pct and val then
        local resultado = (tonumber(pct) / 100) * tonumber(val)
        print("🔢 Porcentagem: " .. pct .. "% de " .. val .. " = " .. resultado)
        return resultado
    end
    
    -- ===== FRAÇÕES =====
    if q:find("1/2") then return 0.5 end
    if q:find("1/4") then return 0.25 end
    if q:find("3/4") then return 0.75 end
    
    -- ===== LOGARITMOS =====
    if q:find("log 1000") then return 3 end
    if q:find("log 100") then return 2 end
    if q:find("log 10") then return 1 end
    if q:find("log 1") then return 0 end
    
    print("⚠️ Não foi possível calcular: " .. q)
    return nil
end

-- Função que responde automaticamente
local function ResponderAutomaticamente()
    if not autoAnswerActive then return end
    if not currentQuestion then 
        autoAnswerDebug.Text = "⚙️ Auto Answer: Sem pergunta ativa"
        return 
    end
    
    autoAnswerDebug.Text = "⚙️ Auto Answer: Calculando..."
    autoAnswerDebug.TextColor3 = Color3.fromRGB(255, 255, 100)
    
    -- Calcular a resposta
    local respostaCorreta = solveMathQuestion(currentQuestion)
    
    if respostaCorreta then
        -- Arredondar para 2 casas decimais
        respostaCorreta = math.floor(respostaCorreta * 100 + 0.5) / 100
        
        autoAnswerDebug.Text = "⚙️ Auto Answer: Resposta = " .. respostaCorreta
        print("✅ Resposta calculada: " .. respostaCorreta)
        
        -- Procurar qual botão tem este valor
        local botaoEncontrado = nil
        local indiceBotao = nil
        
        for i, btn in ipairs(botoes) do
            if btn.Valor then
                local valorBtn = tonumber(btn.Valor)
                if valorBtn and math.abs(valorBtn - respostaCorreta) < 0.01 then
                    botaoEncontrado = btn
                    indiceBotao = i
                    break
                end
            end
        end
        
        if botaoEncontrado then
            autoAnswerDebug.Text = "⚙️ Auto Answer: Clicando no botão " .. indiceBotao .. " (" .. respostaCorreta .. ")"
            autoAnswerDebug.TextColor3 = Color3.fromRGB(100, 255, 100)
            
            -- Aguardar um pouco para parecer mais natural
            task.wait(0.3)
            
            -- Clicar no botão
            botaoEncontrado:Fire()
            
            print("🎯 Auto Answer clicou no botão " .. indiceBotao .. " com valor " .. respostaCorreta)
            
            -- Resetar debug após 2 segundos
            task.wait(2)
            if autoAnswerActive then
                autoAnswerDebug.Text = "⚙️ Auto Answer: Aguardando próxima pergunta"
                autoAnswerDebug.TextColor3 = Color3.fromRGB(200, 200, 200)
            end
        else
            autoAnswerDebug.Text = "⚠️ Auto Answer: Resposta " .. respostaCorreta .. " não encontrada nos botões!"
            autoAnswerDebug.TextColor3 = Color3.fromRGB(255, 100, 100)
            print("❌ Resposta " .. respostaCorreta .. " não está nas opções!")
            print("Opções disponíveis:")
            for i, btn in ipairs(botoes) do
                print("  Botão " .. i .. ": " .. tostring(btn.Valor))
            end
        end
    else
        autoAnswerDebug.Text = "⚠️ Auto Answer: Não consegui calcular a pergunta!"
        autoAnswerDebug.TextColor3 = Color3.fromRGB(255, 100, 100)
        print("❌ Falha ao calcular: " .. currentQuestion)
    end
end

-- ============ AUTO ANSWER (LOOP PRINCIPAL) ============

local autoAnswerLoop = nil

local function startAutoAnswer()
    if autoAnswerLoop then
        task.cancel(autoAnswerLoop)
    end
    
    autoAnswerLoop = task.spawn(function()
        while autoAnswerActive do
            if currentQuestion then
                ResponderAutomaticamente()
            else
                autoAnswerDebug.Text = "⚙️ Auto Answer: Aguardando pergunta..."
            end
            task.wait(0.5) -- Verifica a cada 0.5 segundos
        end
    end)
end

autoAnswerBtn.MouseButton1Click:Connect(function()
    autoAnswerActive = not autoAnswerActive
    autoAnswerStatus.Text = autoAnswerActive and "ON" or "OFF"
    autoAnswerStatus.TextColor3 = autoAnswerActive and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    
    if autoAnswerActive then
        autoAnswerDebug.Text = "⚙️ Auto Answer: ATIVADO - Aguardando pergunta"
        autoAnswerDebug.TextColor3 = Color3.fromRGB(100, 255, 100)
        startAutoAnswer()
        print("🤖 Auto Answer ATIVADO!")
    else
        autoAnswerDebug.Text = "⚙️ Auto Answer: DESATIVADO"
        autoAnswerDebug.TextColor3 = Color3.fromRGB(150, 150, 150)
        print("🤖 Auto Answer DESATIVADO!")
    end
end)

-- ============ ANTI-AFK ============

local antiAfkLoop = nil

local function startAntiAFK()
    if antiAfkLoop then
        task.cancel(antiAfkLoop)
    end
    
    antiAfkLoop = task.spawn(function()
        local UIS = game:GetService("UserInputService")
        local contador = 0
        
        while antiAfkActive do
            contador = contador + 1
            
            -- Simular movimento do mouse a cada 30 segundos
            if contador % 30 == 0 then
                local currentPos = UIS:GetMouseLocation()
                UIS:SetMouseDelta(Vector2.new(1, 0))
                task.wait(0.05)
                UIS:SetMouseDelta(Vector2.new(-1, 0))
                print("🔄 Anti-AFK: Movimento simulado")
            end
            
            -- Simular tecla a cada 45 segundos
            if contador % 45 == 0 then
                local VirtualUser = game:GetService("VirtualUser")
                if VirtualUser then
                    VirtualUser:CaptureController()
                    VirtualUser:ClickButton1(Vector2.new(0, 0))
                end
                print("🔄 Anti-AFK: Clique simulado")
            end
            
            task.wait(1)
        end
    end)
end

antiAfkBtn.MouseButton1Click:Connect(function()
    antiAfkActive = not antiAfkActive
    antiAfkStatus.Text = antiAfkActive and "ON" or "OFF"
    antiAfkStatus.TextColor3 = antiAfkActive and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    
    if antiAfkActive then
        startAntiAFK()
        print("💤 Anti-AFK ATIVADO!")
    else
        if antiAfkLoop then
            task.cancel(antiAfkLoop)
        end
        print("💤 Anti-AFK DESATIVADO!")
    end
end)

print("✅ Sistema de Matemática Carregado!")
print("📚 Assuntos: Soma, Subtração, Multiplicação, Divisão, Potenciação, Raiz, Ângulos, Frações, Porcentagem, Logaritmos, Trigonometria")
print("🤖 Auto Answer: Clique no botão para ativar")
print("💤 Anti-AFK: Clique no botão para ativar")
