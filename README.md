local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- Настройки полёта
local flySpeed = 50
local isFlying = false
local bodyVelocity
local bodyGyro

-- Функция для безопасного удаления объектов
local function safeDestroy(instance)
    if instance and instance.Parent then
        instance:Destroy()
    end
end

local function toggleFlight()
    if isFlying then
        -- Выключаем полёт
        safeDestroy(bodyVelocity)
        safeDestroy(bodyGyro)
        humanoid.PlatformStand = false
        isFlying = false
        print("Flight: OFF")
    else
        -- Включаем полёт
        humanoid.PlatformStand = true
        
        -- Создаём BodyVelocity для движения
        bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.Velocity = Vector3.zero
        bodyVelocity.MaxForce = Vector3.new(40000, 40000, 40000)
        bodyVelocity.Parent = humanoidRootPart
        
        -- Создаём BodyGyro для стабилизации
        bodyGyro = Instance.new("BodyGyro")
        bodyGyro.D = 1000
        bodyGyro.P = 10000
        bodyGyro.MaxTorque = Vector3.new(40000, 40000, 40000)
        bodyGyro.CFrame = humanoidRootPart.CFrame
        bodyGyro.Parent = humanoidRootPart
        
        isFlying = true
        print("Flight: ON | Controls: WASD - Move, Space - Up, LCtrl - Down")
    end
end

-- Обработка нажатия клавиши F
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.F then
        toggleFlight()
    end
end)

-- Основной цикл полёта
RunService.Heartbeat:Connect(function()
    if isFlying and bodyVelocity and bodyGyro and humanoidRootPart then
        local direction = Vector3.zero
        
        -- Движение вперёд/назад
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then
            direction = direction + humanoidRootPart.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then
            direction = direction - humanoidRootPart.CFrame.LookVector
        end
        
        -- Движение влево/вправо
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then
            direction = direction - humanoidRootPart.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then
            direction = direction + humanoidRootPart.CFrame.RightVector
        end
        
        -- Вертикальное движение
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            direction = direction + Vector3.yAxis
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            direction = direction - Vector3.yAxis
        end
        
        -- Нормализуем направление если двигаемся по диагонали
        if direction.Magnitude > 0 then
            direction = direction.Unit
        end
        
        bodyVelocity.Velocity = direction * flySpeed
        bodyGyro.CFrame = humanoidRootPart.CFrame
    end
end)

-- Обработка смены персонажа
player.CharacterAdded:Connect(function(newCharacter)
    character = newCharacter
    humanoid = character:WaitForChild("Humanoid")
    humanoidRootPart = character:WaitForChild("HumanoidRootPart")
    
    -- Автоматически выключаем полёт при смене персонажа
    if isFlying then
        safeDestroy(bodyVelocity)
        safeDestroy(bodyGyro)
        isFlying = false
    end
end)

-- Автоматическая очистка при выходе
player.CharacterRemoving:Connect(function()
    if isFlying then
        safeDestroy(bodyVelocity)
        safeDestroy(bodyGyro)
        isFlying = false
    end
end)

print("Flight Script Loaded! Press F to toggle flight.")![Screenshot_20251122-085021](https://github.com/user-attachments/assets/fe8f6650-6b4c-4fb6-97a1-69a09f44e8a1)
