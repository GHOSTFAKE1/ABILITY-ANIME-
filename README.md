# ABILITY-ANIME-
ABILITY 

-- GHOST FAKE V17.1
-- LocalScript
-- StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "GhostFakeV17"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local function create(class, props, parent)
	local obj = Instance.new(class)
	for k, v in pairs(props) do
		obj[k] = v
	end
	obj.Parent = parent
	return obj
end

local function tween(obj, info, props)
	local t = TweenService:Create(obj, info, props)
	t:Play()
	return t
end

local black = Color3.fromRGB(10, 10, 12)
local panelColor = Color3.fromRGB(17, 17, 20)
local red = Color3.fromRGB(220, 35, 45)
local white = Color3.fromRGB(245, 245, 245)
local gray = Color3.fromRGB(130, 130, 140)

-- INTRO ANIMADA

local intro = create("Frame", {
	Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = black,
	BorderSizePixel = 0
}, gui)

local introTitle = create("TextLabel", {
	Size = UDim2.new(1, 0, 0, 55),
	Position = UDim2.new(0, 0, 0.27, 0),
	BackgroundTransparency = 1,
	Text = "GHOST FAKE",
	TextColor3 = red,
	Font = Enum.Font.GothamBlack,
	TextSize = 35,
	TextTransparency = 1
}, intro)

local introSub = create("TextLabel", {
	Size = UDim2.new(1, 0, 0, 30),
	Position = UDim2.new(0, 0, 0.38, 0),
	BackgroundTransparency = 1,
	Text = "INITIALIZING SYSTEM...",
	TextColor3 = white,
	Font = Enum.Font.GothamBold,
	TextSize = 12,
	TextTransparency = 1
}, intro)

local car = create("TextLabel", {
	Size = UDim2.new(0, 180, 0, 80),
	Position = UDim2.new(0, -200, 0.55, 0),
	BackgroundTransparency = 1,
	Text = "🏎️",
	TextSize = 65,
	Rotation = 0
}, intro)

tween(car, TweenInfo.new(1.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
	Position = UDim2.new(0.5, -90, 0.55, 0)
})

task.wait(1.2)

tween(introTitle, TweenInfo.new(0.6), {TextTransparency = 0})
tween(introSub, TweenInfo.new(0.6), {TextTransparency = 0})

task.wait(1.8)

tween(intro, TweenInfo.new(0.5), {BackgroundTransparency = 1})
task.wait(0.55)
intro:Destroy()

-- MENÚ PRINCIPAL

local main = create("Frame", {
	Name = "Main",
	Size = UDim2.new(0, 390, 0, 490),
	Position = UDim2.new(0.5, -195, 0.5, -245),
	BackgroundColor3 = black,
	BorderSizePixel = 0,
	ClipsDescendants = true
}, gui)

create("UICorner", {CornerRadius = UDim.new(0, 12)}, main)
create("UIStroke", {Color = red, Thickness = 1.5}, main)

local header = create("Frame", {
	Size = UDim2.new(1, 0, 0, 55),
	BackgroundColor3 = Color3.fromRGB(20, 20, 24),
	BorderSizePixel = 0
}, main)

create("UICorner", {CornerRadius = UDim.new(0, 12)}, header)

local title = create("TextLabel", {
	Size = UDim2.new(0, 220, 1, 0),
	Position = UDim2.new(0, 15, 0, 0),
	BackgroundTransparency = 1,
	Text = "GHOST FAKE V17.1",
	TextColor3 = red,
	Font = Enum.Font.GothamBlack,
	TextSize = 18,
	TextXAlignment = Enum.TextXAlignment.Left
}, header)

local minimize = create("TextButton", {
	Size = UDim2.new(0, 35, 0, 32),
	Position = UDim2.new(1, -83, 0, 11),
	BackgroundColor3 = Color3.fromRGB(45, 45, 50),
	Text = "—",
	TextColor3 = white,
	Font = Enum.Font.GothamBold,
	TextSize = 18
}, header)

local close = create("TextButton", {
	Size = UDim2.new(0, 35, 0, 32),
	Position = UDim2.new(1, -43, 0, 11),
	BackgroundColor3 = red,
	Text = "X",
	TextColor3 = white,
	Font = Enum.Font.GothamBold,
	TextSize = 15
}, header)

create("UICorner", {CornerRadius = UDim.new(0, 7)}, minimize)
create("UICorner", {CornerRadius = UDim.new(0, 7)}, close)

-- ARRASTRAR MENÚ DESDE EL ENCABEZADO

local dragging = false
local dragStart
local startPos

header.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = main.Position
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and (
		input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch
	) then
		local delta = input.Position - dragStart
		main.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

UIS.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)

local minimized = false

minimize.MouseButton1Click:Connect(function()
	minimized = not minimized
	if minimized then
		main:TweenSize(UDim2.new(0, 190, 0, 55), "Out", "Quad", 0.25, true)
		minimize.Text = "+"
	else
		main:TweenSize(UDim2.new(0, 390, 0, 490), "Out", "Quad", 0.25, true)
		minimize.Text = "—"
	end
end)

close.MouseButton1Click:Connect(function()
	gui:Destroy()
end)

-- PESTAÑAS

local tabBar = create("Frame", {
	Size = UDim2.new(1, -16, 0, 75),
	Position = UDim2.new(0, 8, 0, 62),
	BackgroundTransparency = 1
}, main)

local tabGrid = create("UIGridLayout", {
	CellSize = UDim2.new(0, 88, 0, 32),
	CellPadding = UDim2.new(0, 4, 0, 4),
	FillDirectionMaxCells = 4,
	SortOrder = Enum.SortOrder.LayoutOrder
}, tabBar)

local search = create("TextBox", {
	Size = UDim2.new(1, -16, 0, 34),
	Position = UDim2.new(0, 8, 0, 143),
	BackgroundColor3 = panelColor,
	Text = "",
	PlaceholderText = "Buscar función...",
	PlaceholderColor3 = gray,
	TextColor3 = white,
	Font = Enum.Font.Gotham,
	TextSize = 13,
	ClearTextOnFocus = false
}, main)

create("UICorner", {CornerRadius = UDim.new(0, 7)}, search)

local content = create("ScrollingFrame", {
	Size = UDim2.new(1, -16, 1, -190),
	Position = UDim2.new(0, 8, 0, 185),
	BackgroundColor3 = panelColor,
	BorderSizePixel = 0,
	ScrollBarThickness = 5,
	ScrollBarImageColor3 = red,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y
}, main)

create("UICorner", {CornerRadius = UDim.new(0, 8)}, content)

local layout = create("UIListLayout", {
	Padding = UDim.new(0, 7),
	SortOrder = Enum.SortOrder.LayoutOrder
}, content)

create("UIPadding", {
	PaddingTop = UDim.new(0, 9),
	PaddingBottom = UDim.new(0, 9),
	PaddingLeft = UDim.new(0, 8),
	PaddingRight = UDim.new(0, 8)
}, content)

local tabs = {
	"Movement",
	"Visuals",
	"Player",
	"Effects",
	"Teleport",
	"Security",
	"Tools",
	"Settings"
}

local selectedTab = "Movement"
local buttons = {}
local states = {}

local function getCharacter()
	return player.Character or player.CharacterAdded:Wait()
end

local function getHumanoid()
	return getCharacter():FindFirstChildOfClass("Humanoid")
end

local function getRoot()
	return getCharacter():FindFirstChild("HumanoidRootPart")
end

local function clearContent()
	for _, item in ipairs(content:GetChildren()) do
		if item:IsA("TextButton") or item:IsA("TextLabel") then
			item:Destroy()
		end
	end
	buttons = {}
end

local function addSection(name)
	create("TextLabel", {
		Size = UDim2.new(1, -5, 0, 27),
		BackgroundColor3 = Color3.fromRGB(35, 20, 23),
		Text = "  " .. string.upper(name),
		TextColor3 = red,
		Font = Enum.Font.GothamBlack,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left
	}, content)
end

local function addToggle(name, callback)
	local button = create("TextButton", {
		Size = UDim2.new(1, -5, 0, 42),
		BackgroundColor3 = Color3.fromRGB(27, 27, 31),
		Text = "",
		AutoButtonColor = false
	}, content)

	create("UICorner", {CornerRadius = UDim.new(0, 7)}, button)

	create("TextLabel", {
		Size = UDim2.new(0.68, 0, 1, 0),
		Position = UDim2.new(0, 12, 0, 0),
		BackgroundTransparency = 1,
		Text = name,
		TextColor3 = white,
		Font = Enum.Font.GothamBold,
		TextSize = 12,
		TextXAlignment = Enum.TextXAlignment.Left
	}, button)

	local enabled = false

	local indicator = create("TextLabel", {
		Size = UDim2.new(0, 68, 0, 27),
		Position = UDim2.new(1, -78, 0.5, -13),
		BackgroundColor3 = Color3.fromRGB(55, 55, 60),
		Text = "OFF",
		TextColor3 = white,
		Font = Enum.Font.GothamBold,
		TextSize = 11
	}, button)

	create("UICorner", {CornerRadius = UDim.new(0, 6)}, indicator)

	local entry = {
		name = name,
		button = button,
		getEnabled = function()
			return enabled
		end
	}

	table.insert(buttons, entry)

	button.MouseButton1Click:Connect(function()
		enabled = not enabled
		indicator.Text = enabled and "ON" or "OFF"
		indicator.BackgroundColor3 = enabled and red or Color3.fromRGB(55, 55, 60)

		if callback then
			callback(enabled)
		end
	end)
end

-- MOVEMENT

local flyConnection
local flyVelocity

local function setFly(enabled)
	if enabled then
		local root = getRoot()
		if not root then return end

		local attachment = Instance.new("Attachment")
		attachment.Parent = root

		flyVelocity = Instance.new("LinearVelocity")
		flyVelocity.Attachment0 = attachment
		flyVelocity.MaxForce = 100000
		flyVelocity.VectorVelocity = Vector3.zero
		flyVelocity.RelativeTo = Enum.ActuatorRelativeTo.World
		flyVelocity.Parent = root

		flyConnection = RunService.RenderStepped:Connect(function()
			if not flyVelocity or not root.Parent then return end

			local camera = workspace.CurrentCamera
			local direction = Vector3.zero

			if UIS:IsKeyDown(Enum.KeyCode.W) then
				direction += camera.CFrame.LookVector
			end
			if UIS:IsKeyDown(Enum.KeyCode.S) then
				direction -= camera.CFrame.LookVector
			end
			if UIS:IsKeyDown(Enum.KeyCode.A) then
				direction -= camera.CFrame.RightVector
			end
			if UIS:IsKeyDown(Enum.KeyCode.D) then
				direction += camera.CFrame.RightVector
			end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then
				direction += Vector3.new(0, 1, 0)
			end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
				direction -= Vector3.new(0, 1, 0)
			end

			flyVelocity.VectorVelocity = direction.Magnitude > 0
				and direction.Unit * 45 or Vector3.zero
		end)
	else
		if flyConnection then flyConnection:Disconnect() end
		if flyVelocity then
			local attachment = flyVelocity.Attachment0
			flyVelocity:Destroy()
			if attachment then attachment:Destroy() end
		end
		flyConnection = nil
		flyVelocity = nil
	end
end

local function showTab(tab)
	selectedTab = tab
	clearContent()

	if tab == "Movement" then
		addSection("Movement")
		addToggle("FLY", setFly)

		addToggle("DASH", function(enabled)
			if enabled then
				local root = getRoot()
				if root then
					root.AssemblyLinearVelocity =
						workspace.CurrentCamera.CFrame.LookVector * 75
				end
			end
		end)

		addToggle("DOUBLE JUMP", function(enabled)
			states.DoubleJump = enabled
		end)

		addToggle("SLIDE", function(enabled)
			local humanoid = getHumanoid()
			if humanoid then
				humanoid.WalkSpeed = enabled and 24 or 16
			end
		end)

		addToggle("WALL RUN STATUS", function(enabled)
			states.WallRun = enabled
		end)

		addToggle("SPEED BOOST", function(enabled)
			local humanoid = getHumanoid()
			if humanoid then
				humanoid.WalkSpeed = enabled and 28 or 16
			end
		end)

	elseif tab == "Visuals" then
		addSection("Visuals")

		addToggle("NAME TAGS", function(enabled)
			for _, target in ipairs(Players:GetPlayers()) do
				if target ~= player and target.Character then
					local head = target.Character:FindFirstChild("Head")
					if head then
						local old = head:FindFirstChild("GhostNameTag")
						if old then old:Destroy() end

						if enabled then
							local tag = Instance.new("BillboardGui")
							tag.Name = "GhostNameTag"
							tag.Size = UDim2.new(0, 150, 0, 30)
							tag.StudsOffset = Vector3.new(0, 2.5, 0)
							tag.AlwaysOnTop = true
							tag.Parent = head

							local label = Instance.new("TextLabel")
							label.Size = UDim2.fromScale(1, 1)
							label.BackgroundTransparency = 1
							label.Text = target.DisplayName
							label.TextColor3 = red
							label.TextStrokeTransparency = 0
							label.Font = Enum.Font.GothamBold
							label.TextSize = 13
							label.Parent = tag
						end
					end
				end
			end
		end)

		addToggle("NIGHT VISION", function(enabled)
			Lighting.Brightness = enabled and 3 or 1
			Lighting.ClockTime = enabled and 14 or 12
		end)

		addToggle("RAINBOW SKY EFFECT", function(enabled)
			states.Rainbow = enabled
		end)

		addToggle("ESP DEBUG VISUAL", function(enabled)
			for _, target in ipairs(Players:GetPlayers()) do
				if target ~= player and target.Character then
					local old = target.Character:FindFirstChild("GhostDebugHighlight")
					if old then old:Destroy() end

					if enabled then
						local highlight = Instance.new("Highlight")
						highlight.Name = "GhostDebugHighlight"
						highlight.FillColor = red
						highlight.OutlineColor = white
						highlight.Parent = target.Character
					end
				end
			end
		end)

	elseif tab == "Player" then
		addSection("Player")

		addToggle("CLONE VISUAL", function(enabled)
			local character = getCharacter()
			if enabled then
				character.Archivable = true
				local clone = character:Clone()
				clone.Name = "GhostVisualClone"
				clone.Parent = workspace
				clone:MoveTo(character:GetPivot().Position + Vector3.new(5, 0, 0))
			else
				local clone = workspace:FindFirstChild("GhostVisualClone")
				if clone then clone:Destroy() end
			end
		end)

		addToggle("AURA VISUAL", function(enabled)
			local root = getRoot()
			if root then
				local old = root:FindFirstChild("GhostAura")
				if old then old:Destroy() end

				if enabled then
					local light = Instance.new("PointLight")
					light.Name = "GhostAura"
					light.Color = red
					light.Brightness = 2
					light.Range = 12
					light.Parent = root
				end
			end
		end)

		addToggle("PARTICLES", function(enabled)
			local root = getRoot()
			if root then
				local old = root:FindFirstChild("GhostParticles")
				if old then old:Destroy() end

				if enabled then
					local emitter = Instance.new("ParticleEmitter")
					emitter.Name = "GhostParticles"
					emitter.Texture = "rbxasset://textures/particles/sparkles_main.dds"
					emitter.Rate = 15
					emitter.Lifetime = NumberRange.new(0.5, 1)
					emitter.Speed = NumberRange.new(1, 3)
					emitter.Parent = root
				end
			end
		end)

	elseif tab == "Effects" then
		addSection("Effects")

		addToggle("VISUAL EXPLOSION", function(enabled)
			if enabled then
				local root = getRoot()
				if root then
					local explosion = Instance.new("Explosion")
					explosion.Position = root.Position
					explosion.BlastRadius = 0
					explosion.BlastPressure = 0
					explosion.Parent = workspace
				end
			end
		end)

		addToggle("COLOR EFFECT", function(enabled)
			local effect = Lighting:FindFirstChild("GhostColorEffect")
			if effect then effect:Destroy() end

			if enabled then
				local color = Instance.new("ColorCorrectionEffect")
				color.Name = "GhostColorEffect"
				color.TintColor = red
				color.Saturation = 0.3
				color.Parent = Lighting
			end
		end)

		addToggle("TIME STOP VISUAL", function(enabled)
			states.TimeStop = enabled
		end)

	elseif tab == "Teleport" then
		addSection("Teleport")

		addToggle("SAVE POSITION", function(enabled)
			if enabled then
				local root = getRoot()
				if root then
					states.SavedPosition = root.CFrame
				end
			end
		end)

		addToggle("QUICK TELEPORT", function(enabled)
			if enabled and states.SavedPosition then
				local root = getRoot()
				if root then
					root.CFrame = states.SavedPosition
				end
			end
		end)

		addToggle("RETURN SPAWN", function(enabled)
			if enabled then
				local root = getRoot()
				if root then
					local spawn = workspace:FindFirstChildWhichIsA("SpawnLocation", true)
					if spawn then
						root.CFrame = spawn.CFrame + Vector3.new(0, 4, 0)
					end
				end
			end
		end)

	elseif tab == "Security" then
		addSection("Security")

		addToggle("ANTI-AFK STATUS", function(enabled)
			states.AntiAFK = enabled
		end)

		addToggle("ZONE PROTECTION STATUS", function(enabled)
			states.ZoneProtection = enabled
		end)

	elseif tab == "Tools" then
		addSection("Tools")

		local fpsLabel = create("TextLabel", {
			Size = UDim2.new(1, -5, 0, 35),
			BackgroundColor3 = Color3.fromRGB(27, 27, 31),
			Text = "FPS: --",
			TextColor3 = white,
			Font = Enum.Font.GothamBold,
			TextSize = 13
		}, content)

		addToggle("FPS COUNTER", function(enabled)
			states.FPS = enabled
			fpsLabel.Visible = enabled
		end)

		addToggle("COORDINATES", function(enabled)
			states.Coordinates = enabled
		end)

		addToggle("CLOCK", function(enabled)
			states.Clock = enabled
		end)

		addToggle("CROSSHAIR", function(enabled)
			local old = gui:FindFirstChild("GhostCrosshair")
			if old then old:Destroy() end

			if enabled then
				local cross = create("TextLabel", {
					Name = "GhostCrosshair",
					Size = UDim2.new(0, 30, 0, 30),
					Position = UDim2.new(0.5, -15, 0.5, -15),
					BackgroundTransparency = 1,
					Text = "+",
					TextColor3 = red,
					TextSize = 25,
					Font = Enum.Font.GothamBlack
				}, gui)
			end
		end)

		RunService.RenderStepped:Connect(function()
			if fpsLabel.Parent and states.FPS then
				fpsLabel.Text = "FPS: " .. math.floor(1 / math.max(RunService.RenderStepped:Wait(), 0.001))
			end
		end)

	elseif tab == "Settings" then
		addSection("Settings")

		addToggle("RESET LIGHTING", function(enabled)
			if enabled then
				Lighting.Brightness = 1
				Lighting.ClockTime = 12
				Lighting.FogEnd = 100000
				local effect = Lighting:FindFirstChild("GhostColorEffect")
				if effect then effect:Destroy() end
			end
		end)

		addToggle("RESET SPEED", function(enabled)
			if enabled then
				local humanoid = getHumanoid()
				if humanoid then
					humanoid.WalkSpeed = 16
					humanoid.JumpPower = 50
				end
			end
		end)
	end
end

for index, tabName in ipairs(tabs) do
	local tabButton = create("TextButton", {
		BackgroundColor3 = tabName == selectedTab and red or Color3.fromRGB(35, 35, 40),
		Text = string.upper(tabName),
		TextColor3 = white,
		Font = Enum.Font.GothamBold,
		TextSize = 10,
		LayoutOrder = index
	}, tabBar)

	create("UICorner", {CornerRadius = UDim.new(0, 6)}, tabButton)

	tabButton.MouseButton1Click:Connect(function()
		selectedTab = tabName

		for _, child in ipairs(tabBar:GetChildren()) do
			if child:IsA("TextButton") then
				child.BackgroundColor3 =
					child.Text == string.upper(tabName)
					and red or Color3.fromRGB(35, 35, 40)
			end
		end

		showTab(tabName)
	end)
end

search:GetPropertyChangedSignal("Text"):Connect(function()
	local query = string.lower(search.Text)

	for _, entry in ipairs(buttons) do
		entry.button.Visible = string.find(string.lower(entry.name), query, 1, true) ~= nil
	end
end)

-- DOBLE SALTO

local jumpCount = 0

player.CharacterAdded:Connect(function(character)
	jumpCount = 0

	local humanoid = character:WaitForChild("Humanoid")

	humanoid.StateChanged:Connect(function(_, newState)
		if newState == Enum.HumanoidStateType.Landed then
			jumpCount = 0
		end
	end)
end)

UIS.JumpRequest:Connect(function()
	if not states.DoubleJump then return end

	local humanoid = getHumanoid()
	local root = getRoot()

	if humanoid and root and humanoid.FloorMaterial == Enum.Material.Air then
		if jumpCount < 1 then
			jumpCount += 1
			root.AssemblyLinearVelocity =
				Vector3.new(root.AssemblyLinearVelocity.X, 50, root.AssemblyLinearVelocity.Z)
		end
	end
end)

-- EFECTOS VISUALES

local rainbowHue = 0

RunService.RenderStepped:Connect(function(dt)
	if states.Rainbow then
		rainbowHue = (rainbowHue + dt * 0.2) % 1
		Lighting.Ambient = Color3.fromHSV(rainbowHue, 0.8, 1)
	end
end)

-- PESTAÑA INICIAL

showTab("Movement")
