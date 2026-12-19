
local WindUI = loadstring(game:HttpGet(
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local TextChatService = game:GetService("TextChatService")
local player = Players.LocalPlayer

local Window = WindUI:CreateWindow({
    Title = "EQP TORRETO",
    Icon = "shield",
    Author = "Sistema de Comandos",
    Folder = "EquipeTorretto",
    Size = UDim2.fromOffset(570, 460),
    Transparent = true,
    Theme = "Dark"
})

local function enviarChat(mensagem)
    local canais = TextChatService:FindFirstChild("TextChannels")
    local canal = canais and canais:FindFirstChild("RBXGeneral")

    if canal then
        canal:SendAsync(mensagem)
    else
        warn("Canal de chat não encontrado.")
    end
end

-- ABA 1: COMANDOS
local Comandos = Window:Tab({
    Title = "Comandos",
    Icon = "terminal"
})

Comandos:Section({
    Title = "Comandos da Equipe"
})

local function criarBotao(nome, comando)
    Comandos:Button({
        Title = nome,
        Desc = "Enviar " .. comando .. " ao chat",
        Callback = function()
            enviarChat(comando)
        end
    })
end

criarBotao(".KILL", ".KILL 90% TORAX")
criarBotao(".FURA PNEU", ".FURA PNEU")
criarBotao(".RENDER", ".RENDER EQP TORRETO")
criarBotao(".REVISTAR", ".REVISTAR")

Comandos:Section({
    Title = "Arma equipada"
})

local armaLabel = Comandos:Paragraph({
    Title = "Arma atual",
    Desc = "Nenhuma arma identificada"
})

local function atualizarArma()
    local character = player.Character
    if not character then return end

    local tool = character:FindFirstChildOfClass("Tool")

    if tool then
        armaLabel:SetDesc("Arma: " .. tool.Name)
    else
        armaLabel:SetDesc("Nenhuma arma equipada")
    end
end

player.CharacterAdded:Connect(function(character)
    character.ChildAdded:Connect(function()
        task.wait(0.1)
        atualizarArma()
    end)

    character.ChildRemoved:Connect(function()
        task.wait(0.1)
        atualizarArma()
    end)
end)

if player.Character then
    atualizarArma()
end

Comandos:Button({
    Title = "ATUALIZAR ARMA",
    Callback = atualizarArma
})

Comandos:Section({
    Title = "Criar botão personalizado"
})

local comandoNome = ""
local comandoTexto = ""

Comandos:Input({
    Title = "Nome do botão",
    Placeholder = "Ex: KILLER",
    Callback = function(valor)
        comandoNome = valor
    end
})

Comandos:Input({
    Title = "Comando do chat",
    Placeholder = "Ex: //KILLER EXPLOEXOO",
    Callback = function(valor)
        comandoTexto = valor
    end
})

Comandos:Button({
    Title = "CRIAR BOTÃO",
    Callback = function()
        if comandoNome ~= "" and comandoTexto ~= "" then
            criarBotao(comandoNome, comandoTexto)
            WindUI:Notify({
                Title = "EQP TORRETO",
                Content = "Botão criado com sucesso!",
                Duration = 3
            })
            comandoNome = ""
            comandoTexto = ""
        end
    end
})

-- ABA 2: OTIMIZAÇÃO
local Otimizacao = Window:Tab({
    Title = "Otimização",
    Icon = "gauge"
})

Otimizacao:Section({
    Title = "Limite de FPS"
})

local fps = 60

Otimizacao:Dropdown({
    Title = "Selecionar FPS",
    Values = {"20", "60", "100", "120"},
    Value = "60",
    Callback = function(valor)
        fps = tonumber(valor)
        setfpscap(fps)
    end
})

Otimizacao:Section({
    Title = "Qualidade gráfica"
})

local function graficosBatata()
    settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
    Lighting.GlobalShadows = false

    for _, objeto in ipairs(workspace:GetDescendants()) do
        if objeto:IsA("BasePart") then
            objeto.Material = Enum.Material.SmoothPlastic
            objeto.CastShadow = false
        end
    end
end

local function graficosMedios()
    settings().Rendering.QualityLevel = Enum.QualityLevel.Automatic
    Lighting.GlobalShadows = true
end

local function graficosAltos()
    settings().Rendering.QualityLevel = Enum.QualityLevel.Level10
    Lighting.GlobalShadows = true
end

Otimizacao:Button({
    Title = "BATATA ULTRA",
    Desc = "Desempenho máximo",
    Callback = graficosBatata
})

Otimizacao:Button({
    Title = "INTERMEDIÁRIO",
    Desc = "Equilibrado",
    Callback = graficosMedios
})

Otimizacao:Button({
    Title = "ALTO",
    Desc = "Qualidade visual",
    Callback = graficosAltos
})

Otimizacao:Button({
    Title = "RESTAURAR GRÁFICOS",
    Callback = function()
        settings().Rendering.QualityLevel = Enum.QualityLevel.Automatic
        Lighting.GlobalShadows = true
    end
})

WindUI:Notify({
    Title = "EQP TORRETO",
    Content = "Hub carregado!",
    Duration = 5
})
