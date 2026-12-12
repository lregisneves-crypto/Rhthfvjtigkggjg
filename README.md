
--==================================================
-- AI SCRIPT BUILDER V1
--==================================================

local GEMINI_API_KEY = "AQ.Ab8RN6LNGar70Cfc7qVXboa5SnhQHz1jRAaew6DUzVM0F2KGKQ"
local GEMINI_MODEL = "gemini-3.1-flash-lite-preview"

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")

local Player = Players.LocalPlayer

--==================================================
-- CONFIGURAÇÕES
--==================================================

local Config = {
    Title = "AI SCRIPT BUILDER",
    Size = UDim2.fromOffset(580, 460),
    Theme = "Dark",
}

local Games = {
    "Blox Fruits",
    "Brookhaven",
    "Murder Mystery 2",
    "Blade Ball",
    "Grow a Garden",
    "Pet Simulator 99",
    "Adopt Me",
    "BedWars",
    "Doors",
    "Arsenal",
    "Jailbreak",
    "King Legacy",
    "Tower of Hell",
    "Dress to Impress",
    "Natural Disaster Survival",
    "Evade",
    "Flee the Facility",
    "Piggy",
    "Royale High",
    "Bloxburg",
    "Shindo Life",
    "Anime Adventures",
    "Anime Fighters",
    "Anime Defenders",
    "Strongest Battlegrounds",
    "Brookhaven RP",
    "Blade Ball",
    "Fisch",
    "Murderers VS Sheriffs",
    "Work at a Pizza Place",
    "Theme Park Tycoon 2",
    "Restaurant Tycoon 2",
    "Build A Boat",
    "Pet Simulator X",
    "Ninja Legends",
    "Combat Warriors",
    "Breaking Point",
    "Speed Run 4",
    "Obby Creator",
    "Mega Easy Obby",
    "Prison Life",
    "Phantom Forces",
    "Mining Simulator",
    "Super Bomb Survival",
    "Outro jogo"
}

local SelectedCommands = {}

--==================================================
-- WINDUI
--==================================================

local success, WindUI = pcall(function()
    return loadstring(game:HttpGet(
        "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
    ))()
end)

if not success or not WindUI then
    warn("Não foi possível carregar WindUI.")
    return
end

local Window = WindUI:CreateWindow({
    Title = "AI SCRIPT BUILDER",
    Icon = "bot",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Theme = nil,
    Resizable = false,
    SideBarWidth = 200,
    BackgroundImageTransparency = 0.42,
    HideSearchBar = true,
    ScrollBarEnabled = true,
})

--==================================================
-- ABA INICIAL
--==================================================

local Main = Window:Tab({
    Title = "Início",
    Icon = "house",
})

Main:Paragraph({
    Title = "AI SCRIPT BUILDER",
    Desc = "Crie seus próprios projetos e interfaces Roblox.",
})

Main:Button({
    Title = "Inteligência Artificial",
    Icon = "bot",
    Callback = function()
        Window:SelectTab("Inteligência Artificial")
    end
})

Main:Button({
    Title = "Perguntas",
    Icon = "clipboard-list",
    Callback = function()
        Window:SelectTab("Perguntas")
    end
})

--==================================================
-- ABA GEMINI
--==================================================

local AI = Window:Tab({
    Title = "Inteligência Artificial",
    Icon = "bot",
})

local ChatHistory = {}

AI:Paragraph({
    Title = "Gemini 3.1 Flash Lite Preview",
    Desc = "Assistente para criação de projetos e scripts Roblox.",
})

AI:Input({
    Title = "Sua mensagem",
    Placeholder = "Descreva o que deseja criar...",
    Callback = function(value)
        ChatHistory.Pending = value
    end
})

AI:Button({
    Title = "Enviar mensagem",
    Icon = "send",
    Callback = function()
        if not ChatHistory.Pending or ChatHistory.Pending == "" then
            return
        end

        if GEMINI_API_KEY == "COLOQUE_SUA_API_AQUI" then
            warn("Configure sua API Gemini no começo do código.")
            return
        end

        -- A conexão deve ser feita através de um servidor HTTPS
        -- protegido que utilize a chave Gemini no servidor.
        warn("Configure o endpoint HTTPS seguro do Gemini.")
    end
})

AI:Paragraph({
    Title = "Status",
    Desc = "Aguardando conexão segura com Gemini."
})

--==================================================
-- ABA PERGUNTAS
--==================================================

local Questions = Window:Tab({
    Title = "Perguntas",
    Icon = "list",
})

Questions:Paragraph({
    Title = "Criador personalizado",
    Desc = "Escolha um jogo e monte seu próprio projeto.",
})

Questions:Input({
    Title = "Nome do script",
    Placeholder = "Digite o nome...",
    Callback = function(value)
        SelectedCommands.ScriptName = value
    end
})

Questions:Dropdown({
    Title = "Escolha o jogo",
    Values = Games,
    Multi = false,
    Callback = function(value)
        SelectedCommands.Game = value
        print("Jogo selecionado:", value)
    end
})

local AvailableCommands = {
    "Interface personalizada",
    "Notificações",
    "Informações do jogador",
    "Menu de configurações",
    "Sistema de teleporte autorizado",
    "Sistema de velocidade para Studio",
    "Sistema de pulo para Studio",
    "Personalização de cores",
    "Sistema de abas",
    "Sistema de minimização",
}

Questions:Dropdown({
    Title = "Escolha os comandos",
    Values = AvailableCommands,
    Multi = true,
    Callback = function(values)
        SelectedCommands.Commands = values
    end
})

Questions:Input({
    Title = "Nova categoria",
    Placeholder = "Nome da categoria...",
    Callback = function(value)
        SelectedCommands.NewCategory = value
    end
})

Questions:Input({
    Title = "Comandos personalizados",
    Placeholder = "Descreva os comandos...",
    Callback = function(value)
        SelectedCommands.CustomCommands = value
    end
})

Questions:Button({
    Title = "Gerar projeto",
    Icon = "code",
    Callback = function()
        print("Nome:", SelectedCommands.ScriptName)
        print("Jogo:", SelectedCommands.Game)
        print("Comandos:", SelectedCommands.Commands)
        print("Categoria:", SelectedCommands.NewCategory)
        print("Personalizados:", SelectedCommands.CustomCommands)
        warn("Projeto pronto para geração no ambiente de desenvolvimento.")
    end
})

--==================================================
-- FINAL
--==================================================

local Settings = Window:Tab({
    Title = "Configurações",
    Icon = "settings",
})

Settings:Paragraph({
    Title = "AI SCRIPT BUILDER V1",
    Desc = "Criador de projetos Roblox.",
})

Settings:Button({
    Title = "Fechar painel",
    Icon = "x",
    Callback = function()
        Window:Destroy()
    end
})

print("AI SCRIPT BUILDER V1 carregado!")
