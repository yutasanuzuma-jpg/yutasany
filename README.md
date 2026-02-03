local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- VARIÁVEIS GERAIS
local Player = game.Players.LocalPlayer
local Camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")

-- CONFIGURAÇÕES
local RaioDoCirculo = 80
local AimbotAtivado = false
local EspAtivado = false
local AimSpeed = 1 

-- GUI PARA O CÍRCULO DO FOV
local visualGui = Instance.new("ScreenGui", Player:WaitForChild("PlayerGui"))
visualGui.Name = "Gemini_Combat_Ultimate"
visualGui.IgnoreGuiInset = true

-- JANELA PRINCIPAL
local Window = Rayfield:CreateWindow({
   Name = "Universal Hub | Gemini 2026",
   LoadingTitle = "Iniciando Combate...",
   LoadingSubtitle = "Aimbot Unstoppable & ESP",
   ConfigurationSaving = { Enabled = false },
   KeySystem = false,
})

local Tab = Window:CreateTab("Combat", 4483362458)

-- CÍRCULO DO FOV
local CirculoFOV = Instance.new("Frame", visualGui)
CirculoFOV.Size = UDim2.new(0, RaioDoCirculo * 2, 0, RaioDoCirculo * 2)
CirculoFOV.AnchorPoint = Vector2.new(0.5, 0.5)
CirculoFOV.Position = UDim2.new(0.5, 0, 0.5, 0)
CirculoFOV.BackgroundTransparency = 1
CirculoFOV.Visible = false
local StrokeFOV = Instance.new("UIStroke", CirculoFOV)
StrokeFOV.Thickness = 2
Instance.new("UICorner", CirculoFOV).CornerRadius = UDim.new(1, 0)

-------------------------------------------------------------------------------
-- VERIFICAÇÃO DE PAREDE (MELHORADA PARA DISTÂNCIA ZERO)
-------------------------------------------------------------------------------
local function estaVisivel(targetPart)
    local origin = Camera.CFrame.Position
    local direction = (targetPart.Position - origin).Unit * (targetPart.Position - origin).Magnitude
    
    local raycastParams = RaycastParams.new()
    -- Ignora VOCÊ para o Aimbot funcionar mesmo se o player estiver dentro de você
    raycastParams.FilterDescendantsInstances = {Player.Character, visualGui}
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude

    local result = workspace:Raycast(origin, direction, raycastParams)
    
    -- Se não houver nada entre você e o alvo (ou apenas o alvo), está visível
    if not result or result.Instance:IsDescendantOf(targetPart.Parent) then
        return true
    end
    return false
end

-------------------------------------------------------------------------------
-- INTERFACE
-------------------------------------------------------------------------------
Tab:CreateSection("Aimbot & Velocidade")

Tab:CreateToggle({
   Name = "Ativar Aimbot (Grudado)",
   CurrentValue = false,
   Callback = function(Value)
       AimbotAtivado = Value
       CirculoFOV.Visible = Value
   end,
})

Tab:CreateSlider({
   Name = "Velocidade da Mira (Snap)",
   Range = {0.1, 5},
   Increment = 0.1,
   CurrentValue = 1,
   Callback = function(Value)
       AimSpeed = Value
   end,
})

Tab:CreateSlider({
   Name = "Tamanho do FOV",
   Range = {50, 600},
   Increment = 10,
   CurrentValue = 80,
   Callback = function(Value)
       RaioDoCirculo = Value
       CirculoFOV.Size = UDim2.new(0, Value * 2, 0, Value * 2)
   end,
})

Tab:CreateSection("Visual (Wallhack)")

Tab:CreateToggle({
   Name = "ESP Rainbow (Todos os Players)",
   CurrentValue = false,
   Callback = function(Value)
       EspAtivado = Value
       if not Value then
           for _, p in pairs(game.Players:GetPlayers()) do
               if p.Character and p.Character:FindFirstChild("ESP_Highlight") then
                   p.Character.ESP_Highlight:Destroy()
               end
           end
       end
   end,
})

Tab:CreateSection("Opções")

Tab:CreateButton({
   Name = "DESATIVAR E FECHAR SCRIPT",
   Callback = function()
       AimbotAtivado = false
       EspAtivado = false
       visualGui:Destroy()
       for _, p in pairs(game.Players:GetPlayers()) do
           if p.Character and p.Character:FindFirstChild("ESP_Highlight") then
               p.Character.ESP_Highlight:Destroy()
           end
       end
       Rayfield:Destroy()
   end,
})

-------------------------------------------------------------------------------
-- LOOP DE RENDERIZAÇÃO
-------------------------------------------------------------------------------
RunService.RenderStepped:Connect(function()
    local color = Color3.fromHSV(tick() % 5 / 5, 0.8, 1)
    StrokeFOV.Color = color
    
    -- Lógica de Aimbot "Unstoppable"
    if AimbotAtivado then
        local Alvo = nil
        local MenorDist = RaioDoCirculo
        
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= Player and p.Character and p.Character:FindFirstChild("Head") and p.Character:FindFirstChild("Humanoid") and p.Character.Humanoid.Health > 0 then
                
                -- Pega a posição na tela
                local Pos, Vis = Camera:WorldToViewportPoint(p.Character.Head.Position)
                
                -- Se o player estiver muito perto ou "dentro", Vis pode ser falso mas a distância é minúscula.
                -- Por isso, calculamos a distância na tela de qualquer forma se estiver no FOV.
                local DistTela = (Vector2.new(Pos.X, Pos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                
                if DistTela <= MenorDist then
                    -- Verifica parede, mas o filtro já ignora o seu corpo
                    if estaVisivel(p.Character.Head) then
                        Alvo = p.Character.Head
                        MenorDist = DistTela
                    end
                end
            end
        end

        if Alvo then
            local targetCFrame = CFrame.lookAt(Camera.CFrame.Position, Alvo.Position)
            
            if AimSpeed >= 1 then
                -- Se a velocidade for 1 ou mais (até 5), a mira é instantânea
                Camera.CFrame = targetCFrame
            else
                -- Se for menor que 1, ela suaviza
                Camera.CFrame = Camera.CFrame:Lerp(targetCFrame, AimSpeed)
            end
        end
    end
    
    -- Lógica de ESP Rainbow
    if EspAtivado then
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= Player and p.Character then
                local h = p.Character:FindFirstChild("ESP_Highlight")
                if not h then
                    h = Instance.new("Highlight", p.Character)
                    h.Name = "ESP_Highlight"
                    h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    h.FillAlpha = 0.5
                end
                h.FillColor = color
                h.OutlineColor = Color3.new(1, 1, 1)
            end
        end
    end
end)
