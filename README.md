--[[
    AIMBOT INTELIGENTE - RIO RP / FIVEM STYLE
    - Foca apenas em quem tem item na mão
    - Ignora mortos
    - Suavização para evitar Ban
    - Controles: PC (E), Console (Seta Baixo), Mobile (Botão GUI)
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local GuiService = game:GetService("GuiService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- CONFIGURAÇÕES
local Settings = {
    AimKeyPC = Enum.KeyCode.E,        -- Tecla para ativar no PC
    AimKeyConsole = Enum.KeyCode.DPadDown, -- Tecla para ativar no Controle
    FOV = 120,                        -- Área de captura (Círculo no centro da tela)
    Smoothness = 0.2,                 -- Suavidade (0.1 = Rápido / 0.5 = Lento/Legit)
    CheckWall = true,                 -- Verificar se está atrás da parede (True = Sim)
    OnlyArmed = true                  -- Apenas quem tem arma/item na mão
}

local Aiming = false
local Target = nil
local Mouse = LocalPlayer:GetMouse()

-- CRIAR GUI MOBILE (Botão Flutuante)
local ScreenGui = Instance.new("ScreenGui", game:GetService("CoreGui"))
local MobileBtn = Instance.new("TextButton", ScreenGui)

-- Estilo do Botão Mobile
MobileBtn.Size = UDim2.new(0, 60, 0, 60)
MobileBtn.Position = UDim2.new(0.85, 0, 0.6, 0) -- Lado direito da tela
MobileBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MobileBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MobileBtn.Text = "AIM\nOFF"
MobileBtn.Font = Enum.Font.GothamBold
MobileBtn.TextSize = 14
MobileBtn.BackgroundTransparency = 0.2
MobileBtn.Draggable = true
MobileBtn.Active = true

local corner = Instance.new("UICorner", MobileBtn)
corner.CornerRadius = UDim.new(1, 0) -- Botão Redondo
local stroke = Instance.new("UIStroke", MobileBtn)
stroke.Color = Color3.fromRGB(255, 0, 0)
stroke.Thickness = 2

-- FUNÇÃO: Alternar o Aimbot
local function ToggleAimbot()
    Aiming = not Aiming
    if Aiming then
        MobileBtn.Text = "AIM\nON"
        MobileBtn.BackgroundColor3 = Color3.fromRGB(255, 0, 0) -- Vermelho quando ligado
        stroke.Color = Color3.fromRGB(255, 255, 255)
    else
        MobileBtn.Text = "AIM\nOFF"
        MobileBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        stroke.Color = Color3.fromRGB(255, 0, 0)
        Target = nil -- Limpa o alvo
    end
end

-- CONTROLES (PC e Console)
UserInputService.InputBegan:Connect(function(input, gpe)
    if not gpe then
        if input.KeyCode == Settings.AimKeyPC or input.KeyCode == Settings.AimKeyConsole then
            ToggleAimbot()
        end
    end
end)

-- CONTROLE (Mobile)
MobileBtn.MouseButton1Click:Connect(ToggleAimbot)

-- FUNÇÃO: Verificar se está atrás da parede
local function IsVisible(targetPart)
    if not Settings.CheckWall then return true end
    local origin = Camera.CFrame.Position
    local direction = targetPart.Position - origin
    local raycastParams = RaycastParams.new()
    raycastParams.FilterDescendantsInstances = {LocalPlayer.Character}
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    raycastParams.IgnoreWater = true

    local result = Workspace:Raycast(origin, direction, raycastParams)
    if result and result.Instance:IsDescendantOf(targetPart.Parent) then
        return true
    end
    return false
end

-- FUNÇÃO: Buscar melhor alvo
local function GetClosestTarget()
    local closestDist = Settings.FOV
    local closestPly = nil

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") and player.Character:FindFirstChild("HumanoidRootPart") then
            local char = player.Character
            local humanoid = char.Humanoid
            local head = char:FindFirstChild("Head")

            -- 1. Verifica se está vivo
            if humanoid.Health > 0 and head then
                -- 2. Verifica se tem Arma/Item na mão (Se ativado na config)
                local hasTool = char:FindFirstChildOfClass("Tool")
                if not Settings.OnlyArmed or (Settings.OnlyArmed and hasTool) then
                    
                    -- 3. Verifica se está na tela e dentro do FOV
                    local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
                    if onScreen then
                        local mousePos = Vector2.new(Mouse.X, Mouse.Y)
                        -- Ajuste para Mobile/Controle (Usa centro da tela em vez do mouse)
                        if UserInputService.TouchEnabled or UserInputService.GamepadEnabled then
                            mousePos = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
                        end

                        local dist = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude

                        if dist < closestDist then
                            -- 4. Verifica parede
                            if IsVisible(head) then
                                closestDist = dist
                                closestPly = head
                            end
                        end
                    end
                end
            end
        end
    end
    return closestPly
end

-- LOOP PRINCIPAL
RunService.RenderStepped:Connect(function()
    if Aiming then
        -- Se já temos um alvo, verificamos se ele ainda é válido
        if Target and Target.Parent and Target.Parent:FindFirstChild("Humanoid") and Target.Parent.Humanoid.Health > 0 then
             -- Verifica se ainda tem arma (opcional, para parar de mirar se ele guardar a arma)
            if Settings.OnlyArmed and not Target.Parent:FindFirstChildOfClass("Tool") then
                Target = nil
            else
                -- Verifica se saiu do FOV ou entrou atrás da parede
                local screenPos, onScreen = Camera:WorldToViewportPoint(Target.Position)
                if not onScreen or not IsVisible(Target) then
                    Target = GetClosestTarget() -- Busca novo
                end
            end
        else
            Target = GetClosestTarget() -- Busca novo alvo
        end

        -- Mover a câmera suavemente (Legit)
        if Target then
            local currentCFrame = Camera.CFrame
            local targetCFrame = CFrame.new(currentCFrame.Position, Target.Position)
            
            -- Interpolação (Lerp) é o segredo para não parecer robô
            Camera.CFrame = currentCFrame:Lerp(targetCFrame, Settings.Smoothness)
        end
    end
end)
