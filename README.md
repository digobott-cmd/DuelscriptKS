--// KS MOD MENU - KALEBZIN DUELS
--// Coloque em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

--==================================================
-- CONFIGURAÇÕES
--==================================================

local walkSpeed = 16
local flySpeed = 50
local flying = false
local spinning = false
local noclip = false

local flyConnection
local flyVelocity
local spinConnection
local noclipConnection

--==================================================
-- GUI
--==================================================

local gui = Instance.new("ScreenGui")
gui.Name = "KS_ModMenu"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

--==================================================
-- BOTÃO KS
--==================================================

local ks = Instance.new("TextButton")
ks.Name = "KSButton"
ks.Size = UDim2.new(0,65,0,65)
ks.Position = UDim2.new(0,20,0.5,-30)
ks.BackgroundColor3 = Color3.fromRGB(105,45,180)
ks.Text = "KS"
ks.TextColor3 = Color3.fromRGB(255,255,255)
ks.TextSize = 22
ks.Font = Enum.Font.GothamBold
ks.AutoButtonColor = false
ks.Parent = gui

local ksCorner = Instance.new("UICorner")
ksCorner.CornerRadius = UDim.new(1,0)
ksCorner.Parent = ks

local ksStroke = Instance.new("UIStroke")
ksStroke.Color = Color3.fromRGB(190,130,255)
ksStroke.Thickness = 2
ksStroke.Parent = ks

--==================================================
-- MENU PRINCIPAL
--==================================================

local menu = Instance.new("Frame")
menu.Name = "Menu"
menu.Size = UDim2.new(0,250,0,300)
menu.BackgroundColor3 = Color3.fromRGB(24,14,38)
menu.Visible = false
menu.Parent = gui

local menuCorner = Instance.new("UICorner")
menuCorner.CornerRadius = UDim.new(0,14)
menuCorner.Parent = menu

local menuStroke = Instance.new("UIStroke")
menuStroke.Color = Color3.fromRGB(145,70,220)
menuStroke.Thickness = 2
menuStroke.Parent = menu

--==================================================
-- TÍTULO
--==================================================

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,-20,0,32)
title.Position = UDim2.new(0,10,0,3)
title.BackgroundTransparency = 1
title.Text = "KS  •  MOD MENU"
title.TextColor3 = Color3.fromRGB(220,175,255)
title.TextSize = 17
title.Font = Enum.Font.GothamBold
title.Parent = menu

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1,-20,0,18)
subtitle.Position = UDim2.new(0,10,0,32)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Kalebzin duels"
subtitle.TextColor3 = Color3.fromRGB(165,135,185)
subtitle.TextSize = 9
subtitle.Font = Enum.Font.Gotham
subtitle.Parent = menu

--==================================================
-- FUNÇÃO DE BOTÃO
--==================================================

local function makeButton(text,x,y,width,parent)

	local button = Instance.new("TextButton")

	button.Size = UDim2.new(0,width or 90,0,32)
	button.Position = UDim2.new(0,x,0,y)

	button.BackgroundColor3 = Color3.fromRGB(65,35,90)
	button.Text = text
	button.TextColor3 = Color3.fromRGB(255,255,255)
	button.TextSize = 13
	button.Font = Enum.Font.GothamBold
	button.AutoButtonColor = false
	button.Parent = parent or menu

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0,8)
	corner.Parent = button

	return button
end

--==================================================
-- FLY
--==================================================

local flyButton = makeButton("✈ FLY: OFF",12,58,105)

local flySpeedLabel = Instance.new("TextLabel")
flySpeedLabel.Size = UDim2.new(0,115,0,32)
flySpeedLabel.Position = UDim2.new(0,123,0,58)
flySpeedLabel.BackgroundColor3 = Color3.fromRGB(45,25,60)
flySpeedLabel.Text = "FLY: 50"
flySpeedLabel.TextColor3 = Color3.fromRGB(255,255,255)
flySpeedLabel.TextSize = 13
flySpeedLabel.Font = Enum.Font.GothamBold
flySpeedLabel.Parent = menu

local flyMinus = makeButton("−",12,98,45)
local flyPlus = makeButton("+",62,98,45)
local flyReset = makeButton("RESET",112,98,126)

--==================================================
-- WALK SPEED
--==================================================

local walkSpeedLabel = Instance.new("TextLabel")
walkSpeedLabel.Size = UDim2.new(0,226,0,30)
walkSpeedLabel.Position = UDim2.new(0,12,0,138)
walkSpeedLabel.BackgroundColor3 = Color3.fromRGB(45,25,60)
walkSpeedLabel.Text = "WALK SPEED: 16"
walkSpeedLabel.TextColor3 = Color3.fromRGB(255,255,255)
walkSpeedLabel.TextSize = 13
walkSpeedLabel.Font = Enum.Font.GothamBold
walkSpeedLabel.Parent = menu

local walkMinus = makeButton("−",12,176,65)
local walkPlus = makeButton("+",83,176,65)
local walkReset = makeButton("RESET",154,176,84)

--==================================================
-- SPIN
--==================================================

local spinButton = makeButton("🔄 SPIN: OFF",12,218,110)

--==================================================
-- CONFIG
--==================================================

local configButton = makeButton("⚙ CONFIG",128,218,110)

--==================================================
-- BOTÕES INFERIORES
--==================================================

local close = makeButton("FECHAR",12,260,110)
local configClose = makeButton("CONFIG",128,260,110)

--==================================================
-- MENU DE CONFIGURAÇÕES
--==================================================

local configMenu = Instance.new("Frame")
configMenu.Name = "ConfigMenu"
configMenu.Size = UDim2.new(0,220,0,150)
configMenu.BackgroundColor3 = Color3.fromRGB(24,14,38)
configMenu.Visible = false
configMenu.Parent = gui

local configCorner = Instance.new("UICorner")
configCorner.CornerRadius = UDim.new(0,14)
configCorner.Parent = configMenu

local configStroke = Instance.new("UIStroke")
configStroke.Color = Color3.fromRGB(145,70,220)
configStroke.Thickness = 2
configStroke.Parent = configMenu

local configTitle = Instance.new("TextLabel")
configTitle.Size = UDim2.new(1,-20,0,35)
configTitle.Position = UDim2.new(0,10,0,5)
configTitle.BackgroundTransparency = 1
configTitle.Text = "⚙ CONFIGURAÇÕES"
configTitle.TextColor3 = Color3.fromRGB(220,175,255)
configTitle.TextSize = 16
configTitle.Font = Enum.Font.GothamBold
configTitle.Parent = configMenu

--==================================================
-- NOCLIP
--==================================================

local noclipButton = makeButton(
	"👻 NOCLIP: OFF",
	12,
	48,
	196,
	configMenu
)

local configBack = makeButton(
	"VOLTAR",
	12,
	100,
	196,
	configMenu
)

--==================================================
-- WALK SPEED
--==================================================

local function updateWalkSpeed()

	walkSpeedLabel.Text = "WALK SPEED: "..walkSpeed

	local character = player.Character

	if character then

		local humanoid = character:FindFirstChildOfClass("Humanoid")

		if humanoid then
			humanoid.WalkSpeed = walkSpeed
		end

	end
end

--==================================================
-- FLY
--==================================================

local function stopFly()

	flying = false

	if flyConnection then
		flyConnection:Disconnect()
		flyConnection = nil
	end

	if flyVelocity then
		flyVelocity:Destroy()
		flyVelocity = nil
	end

	flyButton.Text = "✈ FLY: OFF"
	flyButton.BackgroundColor3 = Color3.fromRGB(65,35,90)
end

local function startFly()

	local character = player.Character
	if not character then return end

	local root = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")

	if not root or not humanoid then
		return
	end

	flying = true

	flyVelocity = Instance.new("BodyVelocity")
	flyVelocity.MaxForce = Vector3.new(
		math.huge,
		math.huge,
		math.huge
	)

	flyVelocity.Velocity = Vector3.zero
	flyVelocity.Parent = root

	flyButton.Text = "✈ FLY: ON"
	flyButton.BackgroundColor3 = Color3.fromRGB(125,60,190)

	flyConnection = RunService.RenderStepped:Connect(function()

		if not flying or not root.Parent then
			stopFly()
			return
		end

		local move = humanoid.MoveDirection

		if move.Magnitude > 0 then
			flyVelocity.Velocity = move.Unit * flySpeed
		else
			flyVelocity.Velocity = Vector3.zero
		end

	end)
end

flyButton.MouseButton1Click:Connect(function()

	if flying then
		stopFly()
	else
		startFly()
	end

end)

--==================================================
-- FLY SPEED
--==================================================

local function updateFlySpeed()
	flySpeedLabel.Text = "FLY: "..flySpeed
end

flyPlus.MouseButton1Click:Connect(function()

	flySpeed = math.min(flySpeed + 10,300)
	updateFlySpeed()

end)

flyMinus.MouseButton1Click:Connect(function()

	flySpeed = math.max(flySpeed - 10,10)
	updateFlySpeed()

end)

flyReset.MouseButton1Click:Connect(function()

	flySpeed = 50
	updateFlySpeed()

end)

--==================================================
-- WALK SPEED BOTÕES
--==================================================

walkPlus.MouseButton1Click:Connect(function()

	walkSpeed = math.min(walkSpeed + 5,200)
	updateWalkSpeed()

end)

walkMinus.MouseButton1Click:Connect(function()

	walkSpeed = math.max(walkSpeed - 5,5)
	updateWalkSpeed()

end)

walkReset.MouseButton1Click:Connect(function()

	walkSpeed = 16
	updateWalkSpeed()

end)

--==================================================
-- SPIN
--==================================================

local function stopSpin()

	spinning = false

	if spinConnection then
		spinConnection:Disconnect()
		spinConnection = nil
	end

	spinButton.Text = "🔄 SPIN: OFF"
	spinButton.BackgroundColor3 = Color3.fromRGB(65,35,90)
end

local function startSpin()

	spinning = true

	spinButton.Text = "🔄 SPIN: ON"
	spinButton.BackgroundColor3 = Color3.fromRGB(125,60,190)

	spinConnection = RunService.RenderStepped:Connect(function()

		if not spinning then return end

		local character = player.Character
		if not character then return end

		local root = character:FindFirstChild("HumanoidRootPart")
		local humanoid = character:FindFirstChildOfClass("Humanoid")

		if root and humanoid then

			if humanoid.MoveDirection.Magnitude > 0 then

				root.CFrame = root.CFrame * CFrame.Angles(
					0,
					math.rad(12),
					0
				)

			end

		end

	end)
end

spinButton.MouseButton1Click:Connect(function()

	if spinning then
		stopSpin()
	else
		startSpin()
	end

end)

--==================================================
-- NOCLIP
--==================================================

local function stopNoclip()

	noclip = false

	if noclipConnection then
		noclipConnection:Disconnect()
		noclipConnection = nil
	end

	local character = player.Character

	if character then

		for _, part in ipairs(character:GetDescendants()) do

			if part:IsA("BasePart") then
				part.CanCollide = true
			end

		end

	end

	noclipButton.Text = "👻 NOCLIP: OFF"
	noclipButton.BackgroundColor3 = Color3.fromRGB(65,35,90)
end

local function startNoclip()

	noclip = true

	noclipButton.Text = "👻 NOCLIP: ON"
	noclipButton.BackgroundColor3 = Color3.fromRGB(125,60,190)

	noclipConnection = RunService.Stepped:Connect(function()

		if not noclip then return end

		local character = player.Character

		if character then

			for _, part in ipairs(character:GetDescendants()) do

				if part:IsA("BasePart") then
					part.CanCollide = false
				end

			end

		end

	end)
end

noclipButton.MouseButton1Click:Connect(function()

	if noclip then
		stopNoclip()
	else
		startNoclip()
	end

end)

--==================================================
-- POSIÇÃO
--==================================================

local function updateMenuPosition()

	local x = ks.Position.X.Offset
	local y = ks.Position.Y.Offset

	menu.Position = UDim2.new(
		0,
		x,
		0,
		y + 70
	)

	configMenu.Position = UDim2.new(
		0,
		x,
		0,
		y + 70
	)

end

--==================================================
-- ABRIR / FECHAR CONFIG
--==================================================

configButton.MouseButton1Click:Connect(function()

	menu.Visible = false
	configMenu.Visible = true

	updateMenuPosition()

end)

configClose.MouseButton1Click:Connect(function()

	menu.Visible = false
	configMenu.Visible = true

	updateMenuPosition()

end)

configBack.MouseButton1Click:Connect(function()

	configMenu.Visible = false
	menu.Visible = true

	updateMenuPosition()

end)

--==================================================
-- ABRIR MENU
--==================================================

ks.MouseButton1Click:Connect(function()

	if configMenu.Visible then
		configMenu.Visible = false
		menu.Visible = true
	else
		menu.Visible = not menu.Visible
	end

	if menu.Visible then
		updateMenuPosition()
	end

end)

close.MouseButton1Click:Connect(function()

	menu.Visible = false
	configMenu.Visible = false

end)

--==================================================
-- ARRASTAR KS
--==================================================

local dragging = false
local dragStart
local startPosition

local function updateDrag(input)

	local delta = input.Position - dragStart

	local newX = startPosition.X.Offset + delta.X
	local newY = startPosition.Y.Offset + delta.Y

	local screenSize = camera.ViewportSize

	newX = math.clamp(
		newX,
		0,
		screenSize.X - ks.AbsoluteSize.X
	)

	newY = math.clamp(
		newY,
		0,
		screenSize.Y - ks.AbsoluteSize.Y
	)

	ks.Position = UDim2.new(
		0,
		newX,
		0,
		newY
	)

	if menu.Visible or configMenu.Visible then
		updateMenuPosition()
	end

end

ks.InputBegan:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then

		dragging = true
		dragStart = input.Position
		startPosition = ks.Position

	end

end)

ks.InputChanged:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseMovement
	or input.UserInputType == Enum.UserInputType.Touch then

		if dragging then
			updateDrag(input)
		end

	end

end)

UserInputService.InputEnded:Connect(function(input)

	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then

		dragging = false

	end

end)

--==================================================
-- RESPAWN
--==================================================

player.CharacterAdded:Connect(function()

	task.wait(0.5)

	stopFly()
	stopSpin()
	stopNoclip()
	updateWalkSpeed()

end)

--==================================================
-- INICIALIZAÇÃO
--==================================================

updateWalkSpeed()
updateFlySpeed()
