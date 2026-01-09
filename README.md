
    TempoSemDoacao = 600,     -- 10 minutos sem Robux = Troca de server
    MinimoPlayersPerto = 3,   -- Se tiver menos de 3 pessoas, procura lugar melhor
    DelayServerHop = 300,     -- Espera 5 min para evitar Shadow Ban
    AutoReivindicar = true,   -- Pega a barraca sozinho
    PrioridadeSpawn = true    -- Foca sempre perto do nascimento dos players
local Players = game:GetService("Players")
local LP = Players.LocalPlayer
local TeleportService = game:GetService("TeleportService")
local HttpService = 

-- Função Anti-Kick (Anti-AFK)
if getconnections then
    for _, v in pairs(getconnections(LP.Idled)) do v:Disable() end
else
    LP.Idled:Connect(function()
        game:GetService("VirtualUser"):Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
        task.wait(1)
        game:GetService("VirtualUser"):Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
    end)
end


local function BuscarMelhorLugar()
    local booths = workspace:WaitForChild("BoothInteractions"):GetChildren() -- Caminho comum no PLS DONATE
    local melhorBooth = nil
    local maxPlayers = -1

    for _, booth in pairs(booths) do
        if not booth:FindFirstChild("Owner") then -- Se a barraca estiver livre
            local count = 0
            for _, p in pairs(Players:GetPlayers()) do
                if p.Character and (p.Character.PrimaryPart.Position - booth.Position).Magnitude < 50 then
                    count = count + 1
                end
            end
            if count > maxPlayers then
                maxPlayers = count
                melhorBooth = booth
            end
        end
    end
    
local function SmartHop()
    print("🔄 Buscando servidor mais lucrativo...")
    local sfUrl = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Desc&limit=100"
    local success, result = pcall(function()
        return HttpService:JSONDecode(game:HttpGet(sfUrl))
    end)
    
    if success then
        for _, server in pairs(result.data) do
            if server.playing < server.maxPlayers and server.id ~= game.JobId then
                TeleportService:TeleportToPlaceInstance(game.PlaceId, server.id)
                break
            end
        end
    end
end

-- Execução de Reivindicação
task.spawn(function()
    task.wait(5)
    local alvo = BuscarMelhorLugar()
    if alvo then
        print("📍 Movendo para área de alta atividade...")
        LP.Character.HumanoidRootPart.CFrame = alvo.CFrame
        task.wait(1)
        -- Simula o E para pegar a barraca (Evento varia conforme o jogo)
        fireproximityprompt(alvo:FindFirstChildOfClass("ProximityPrompt"))
    end
end)

-- Loop de Monitoramento
local tempoEntrada = tick()
while task.wait(60) do
    -- Se passar o tempo da config sem ganhar nada, ele pula
    if tick() - tempoEntrada > _G.Config.TempoSemDoacao then
        SmartHop()
    end
end
