--!strict
-- Title: Auto Ball Slash Menu
-- Place: StarterPlayer > StarterPlayerScripts
-- Designed for your own Roblox experience.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

--// Configuration
local CONFIG = {
    DetectionRadius = 35,
    SlashCooldown = 0.18,
    BallFolderName = "Balls",
    SlashRemoteName = "SlashBall",
}

local enabled = false
local connection: RBXScriptConnection? = nil
local lastSlash = 0

--//==================================================
--// UI
--//==================================================

local gui = Instance.new("ScreenGui")
gui.Name = "AutoSlashMenu"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = playerGui

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(280, 170)
main.Position = UDim2.new(0.5, -140, 0.5, -85)
main.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(80, 80, 95)
stroke.Thickness = 1
stroke.Parent = main

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -20, 0, 40)
title.Position = UDim2.fromOffset(10, 5)
title.BackgroundTransparency = 1
title.Text = "⚔ AUTO SLASH BALL"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 20
title.Font = Enum.Font.GothamBold
title.Parent = main

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -20, 0, 25)
status.Position = UDim2.fromOffset(10, 48)
status.BackgroundTransparency = 1
status.Text = "Status: OFF"
status.TextColor3 = Color3.fromRGB(255, 90, 90)
status.TextSize = 15
status.Font = Enum.Font.GothamMedium
status.Parent = main

local toggle = Instance.new("TextButton")
toggle.Size = UDim2.new(1, -30, 0, 45)
toggle.Position = UDim2.fromOffset(15, 82)
toggle.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
toggle.BorderSizePixel = 0
toggle.Text = "ENABLE AUTO SLASH"
toggle.TextColor3 = Color3.fromRGB(255, 255, 255)
toggle.TextSize = 15
toggle.Font = Enum.Font.GothamBold
toggle.AutoButtonColor = true
toggle.Parent = main

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 8)
toggleCorner.Parent = toggle

local info = Instance.new("TextLabel")
info.Size = UDim2.new(1, -20, 0, 25)
info.Position = UDim2.fromOffset(10, 135)
info.BackgroundTransparency = 1
info.Text = "Radius: 35 studs"
info.TextColor3 = Color3.fromRGB(160, 160, 170)
info.TextSize = 12
info.Font = Enum.Font.Gotham
info.Parent = main

--//==================================================
--// Utility
--//==================================================

local function getCharacterRoot(): BasePart?
    local character = player.Character
    if not character then
        return nil
    end

    return character:FindFirstChild("HumanoidRootPart") :: BasePart?
end

local function getNearestBall(): BasePart?
    local root = getCharacterRoot()
    if not root then
        return nil
    end

    local folder = workspace:FindFirstChild(CONFIG.BallFolderName)
    if not folder then
        return nil
    end

    local nearest: BasePart? = nil
    local nearestDistance = CONFIG.DetectionRadius

    for _, object in ipairs(folder:GetChildren()) do
        local part: BasePart?

        if object:IsA("BasePart") then
            part = object
        elseif object:IsA("Model") then
            part = object.PrimaryPart
        end

        if part then
            local distance = (part.Position - root.Position).Magnitude

            if distance <= nearestDistance then
                nearest = part
                nearestDistance = distance
            end
        end
    end

    return nearest
end

--//==================================================
--// Slash
--//==================================================

local function slashBall(ball: BasePart)
    local remote = game:GetService("ReplicatedStorage")
        :FindFirstChild(CONFIG.SlashRemoteName)

    if remote and remote:IsA("RemoteEvent") then
        remote:FireServer(ball)
    end
end

local function processAutoSlash()
    if not enabled then
        return
    end

    local now = os.clock()

    if now - lastSlash < CONFIG.SlashCooldown then
        return
    end

    local ball = getNearestBall()

    if ball then
        lastSlash = now
        slashBall(ball)
    end
end

--//==================================================
--// Toggle
--//==================================================

local function setEnabled(value: boolean)
    enabled = value

    if enabled then
        status.Text = "Status: ON"
        status.TextColor3 = Color3.fromRGB(80, 255, 130)
        toggle.Text = "DISABLE AUTO SLASH"

        if not connection then
            connection = RunService.Heartbeat:Connect(processAutoSlash)
        end
    else
        status.Text = "Status: OFF"
        status.TextColor3 = Color3.fromRGB(255, 90, 90)
        toggle.Text = "ENABLE AUTO SLASH"

        if connection then
            connection:Disconnect()
            connection = nil
        end
    end
end

toggle.MouseButton1Click:Connect(function()
    setEnabled(not enabled)
end)

--//==================================================
--// Draggable Window
--//==================================================

local dragging = false
local dragStart: Vector2
local startPosition: UDim2

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = main.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if not dragging then
        return
    end

    if input.UserInputType ~= Enum.UserInputType.MouseMovement
        and input.UserInputType ~= Enum.UserInputType.Touch then
        return
    end

    local delta = input.Position - dragStart

    main.Position = UDim2.new(
        startPosition.X.Scale,
        startPosition.X.Offset + delta.X,
        startPosition.Y.Scale,
        startPosition.Y.Offset + delta.Y
    )
end)

--// Cleanup
gui.Destroying:Connect(function()
    if connection then
        connection:Disconnect()
        connection = nil
    end
end)
