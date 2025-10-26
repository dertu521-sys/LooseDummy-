local screenGui = Instance.new("ScreenGui")
screenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Создаем первую кнопку
local button1 = Instance.new("TextButton")
button1.Size = UDim2.new(0, 100, 0, 50) -- Размер кнопки
button1.Position = UDim2.new(0.85, -75, 0.9, -25) -- Позиция кнопки
button1.Text = "knife tool" -- Текст на кнопке
button1.Parent = screenGui

-- Создаем анимацию для первой кнопки
local animation1 = Instance.new("Animation")
animation1.AnimationId = "rbxassetid://6047327690" -- ID анимации
local animator = game.Players.LocalPlayer.Character:WaitForChild("Humanoid"):WaitForChild("Animator")

-- Обработчик нажатия на первую кнопку
button1.MouseButton1Click:Connect(function()
    local animationTrack = animator:LoadAnimation(animation1)
    animationTrack:Play()
    
    wait(0.2)
    local args = {
        CFrame.new(378.1688537597656, 31.070714950561523, -1190.686279296875, 0.887391984462738, 0, 0.4610156714916229, 0, 1, 0, -0.4610156714916229, 0, 0.887391984462738)
    }
    
    for i = 1, 5 do
        game:GetService("ReplicatedStorage"):WaitForChild("Attacks"):WaitForChild("DioKnifeThrow"):FireServer(unpack(args))
        wait(0) -- Задержка между вызовами
    end
end)

-- Создаем вторую кнопку
local button2 = Instance.new("TextButton")
button2.Size = UDim2.new(0, 100, 0, 50) -- Размер кнопки
button2.Position = UDim2.new(0.85, -75, 0.9, -100) -- Позиция кнопки
button2.Text = "knife good" -- Текст на кнопке
button2.Parent = screenGui

-- Создаем анимацию для второй кнопки
local animation2 = Instance.new("Animation")
animation2.AnimationId = "rbxassetid://6044178884" -- ID анимации

-- Обработчик нажатия на вторую кнопку
button2.MouseButton1Click:Connect(function()
    local animationTrack = animator:LoadAnimation(animation2)
    animationTrack:Play()

    wait(0.3)
    
    local playerPosition = game.Players.LocalPlayer.Character.HumanoidRootPart.Position
    local numKnives = 15
    local radius = 3 -- Радиус, на котором будут появляться ножи

    for i = 1, numKnives do
        local angle = math.random(0, 360) -- Случайный угол для направления ножа
        local xOffset = radius * math.cos(math.rad(angle))
        local zOffset = radius * math.sin(math.rad(angle))

        local args = {
            CFrame.new(playerPosition.X + xOffset, playerPosition.Y, playerPosition.Z + zOffset, 
                        0.887391984462738, 0, 0.4610156714916229, 
                        0, 1, 0, 
                        -0.4610156714916229, 0, 0.887391984462738)
        }

        game:GetService("ReplicatedStorage"):WaitForChild("Attacks"):WaitForChild("DioKnifeThrow"):FireServer(unpack(args))
        wait(0) -- Задержка между вызовами
    end
end)

-- Создаем третью кнопку
local button3 = Instance.new("TextButton")
button3.Size = UDim2.new(0, 100, 0, 50) -- Размер кнопки
button3.Position = UDim2.new(0.05, 0, 0.9, -25) -- Позиция кнопки (в нижнем левом углу)
button3.Text = "knife combo" -- Текст на кнопке
button3.Parent = screenGui

-- Создаем анимацию для третьей кнопки
local animation3 = Instance.new("Animation")
animation3.AnimationId = "rbxassetid://604391984462738" -- ID анимации (замените на нужный ID)
-- Обработчик нажатия на третью кнопку
button3.MouseButton1Click:Connect(function()
    local animationTrack = animator:LoadAnimation(animation3)
    animationTrack:Play()

    wait(0.3) -- Задержка перед появлением первых ножей
    local playerPosition = game.Players.LocalPlayer.Character.HumanoidRootPart.Position

    -- Первые 2 ножа
    for i = 1, 2 do
        local angle = math.random(0, 360) -- Случайный угол для направления ножа
        local xOffset = 3 * math.cos(math.rad(angle))
        local zOffset = 3 * math.sin(math.rad(angle))

        local args = {
            CFrame.new(playerPosition.X + xOffset, playerPosition.Y, playerPosition.Z + zOffset, 
                        0.887391984462738, 0, 0.4610156714916229, 
                        0, 1, 0, 
                        -0.4610156714916229, 0, 0.887391984462738)
        }

        game:GetService("ReplicatedStorage"):WaitForChild("Attacks"):WaitForChild("DioKnifeThrow"):FireServer(unpack(args))
        wait(0) -- Задержка между ножами
    end

    wait(0.3) -- Задержка перед следующей группой ножей
    -- Следующие 5 ножей
    for i = 1, 5 do
        local angle = math.random(0, 360) -- Случайный угол для направления ножа
        local xOffset = 3 * math.cos(math.rad(angle))
        local zOffset = 3 * math.sin(math.rad(angle))

        local args = {
            CFrame.new(playerPosition.X + xOffset, playerPosition.Y, playerPosition.Z + zOffset, 
                        0.887391984462738, 0, 0.4610156714916229, 
                        0, 1, 0, 
                        -0.4610156714916229, 0, 0.887391984462738)
        }

        game:GetService("ReplicatedStorage"):WaitForChild("Attacks"):WaitForChild("DioKnifeThrow"):FireServer(unpack(args))
        wait(0) -- Задержка между ножами
    end

    wait(0.4) -- Задержка перед последней группой ножей
    -- Последние 10 ножей
    for i = 1, 10 do
        local angle = math.random(0, 360) -- Случайный угол для направления ножа
        local xOffset = 3 * math.cos(math.rad(angle))
        local zOffset = 3 * math.sin(math.rad(angle))

        local args = {
            CFrame.new(playerPosition.X + xOffset, playerPosition.Y, playerPosition.Z + zOffset, 
                        0.887391984462738, 0, 0.4610156714916229, 
                        0, 1, 0, 
                        -0.4610156714916229, 0, 0.887391984462738)
        }

        game:GetService("ReplicatedStorage"):WaitForChild("Attacks"):WaitForChild("DioKnifeThrow"):FireServer(unpack(args))
        wait(0) -- Задержка между вызовами
    end
end)
