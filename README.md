-- =====================================================================
-- ⚡✨ ZAYVENN HUB v11.0 • BASIC EDIT) ✨⚡
-- 🎯 Aim Ao Atirar (Silent/Magnet) | 💾 Auto-Save | 🔄 Auto-Exec | 🌈 UI Pro
-- =====================================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local VirtualUser = game:GetService("VirtualUser")

local LocalPlayer = Players.LocalPlayer or Players.PlayerAdded:Wait()
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Mouse = LocalPlayer:GetMouse()

-- 📱 Compatibilidade total com Delta Executor / Mobile & PC
local genv = (getgenv and getgenv()) or _G
local setclip = setclipboard or toclipboard or set_clipboard or (Clipboard and Clipboard.set)
local writef = writefile
local readf = readfile
local isf = isfile
local qot = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport) or (delta and delta.queue_on_teleport)

-- Seleciona o melhor container de UI (Delta gethui ou PlayerGui)
local GuiParent = (gethui and gethui()) or PlayerGui

-- 🔄 Descarrega versões anteriores
if genv.ZayvennUnload then pcall(genv.ZayvennUnload) end
for _, parent in ipairs({GuiParent, PlayerGui}) do
	for _, n in ipairs({"ZayvennInfinityUI", "ZayvennHubV8", "ZayvennHubV10", "ZayvennHubV11", "ZayvennHubV12"}) do
		local old = parent:FindFirstChild(n)
		if old then pcall(function() old:Destroy() end) end
	end
end

-- ==================== ⚙️ BASE & SEGURANÇA ====================
local running = true
local Connections = {}
local function connect(signal, fn)
	local c = signal:Connect(fn)
	table.insert(Connections, c)
	return c
end

local warned = {}
local function safe(fn, ...)
	local ok, err = pcall(fn, ...)
	if not ok and not warned[tostring(err)] then
		warned[tostring(err)] = true
		warn("[⚡ Zayvenn Hub v11] " .. tostring(err))
	end
end

local function getCamera() return Workspace.CurrentCamera end
local function getHum(char) return char and char:FindFirstChildOfClass("Humanoid") end
local function getRoot(char)
	return char and (char:FindFirstChild("HumanoidRootPart") or char.PrimaryPart or char:FindFirstChildWhichIsA("BasePart"))
end

-- ==================== 💾 CONFIG & AUTO-SAVE (DELTA WORKSPACE) ====================
local CONFIG_FILE = "ZayvennHub_v11_ProEdit.json"

local Config = {
	-- 👁️ ESP
	ESPBox = false, ESPTrace = false, ESPHealth = false, ESPDistance = false, ESPChams = false,
	ESPMaxDist = 2000,
	ESPColorR = 255, ESPColorG = 45, ESPColorB = 105,
	TeamCheck = false,

	-- 🎯 Aimbot & Aim Ao Atirar
	Aimbot = false,
	ShootAim = false,
	BulletMagnet = false,
	AimPrediction = false,
	PredictionVal = 0.135,
	ShowFOV = false, FOVSize = 130, AimSmooth = 0.45, WallCheck = false,
	TargetPart = "Head",
	Hitbox = false, HitboxSize = 15,

	-- 🏃 Player
	Fly = false, FlySpeed = 45,
	Speed = false, SpeedMode = "Normal", SpeedVal = 30,
	Jump = false, JumpVal = 90, InfJump = false,
	NoFog = false, Noclip = false, AntiVoid = false, CameraFOV = 70,

	-- 💾 Sistema
	AutoSave = true,
	AutoExecute = true,
	ThemeIndex = 1,
	GitHubURL = "https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPO/main/ZayvennHubV11.lua"
}

local function getESPColor()
	return Color3.fromRGB(Config.ESPColorR, Config.ESPColorG, Config.ESPColorB)
end

local function saveConfig()
	if not Config.AutoSave then return end
	pcall(function()
		if writef then
			writef(CONFIG_FILE, HttpService:JSONEncode(Config))
		end
	end)
end

local function loadConfig()
	pcall(function()
		if isf and readf and isf(CONFIG_FILE) then
			local data = HttpService:JSONDecode(readf(CONFIG_FILE))
			if type(data) == "table" then
				for k, v in pairs(data) do
					if Config[k] ~= nil and type(Config[k]) == type(v) then
						Config[k] = v
					end
				end
			end
		end
	end)
end
loadConfig()

-- 🔄 Auto-Execute no Teleporte (Delta Compatível)
local function setupAutoExecute()
	pcall(function()
		if qot and Config.AutoExecute then
			if genv.ZayvennScriptSource then
				qot(genv.ZayvennScriptSource)
			elseif Config.GitHubURL and not Config.GitHubURL:find("SEU_USUARIO") then
				qot('loadstring(game:HttpGet("' .. Config.GitHubURL .. '"))()')
			end
		end
	end)
end
connect(LocalPlayer.OnTeleport, function()
	if Config.AutoExecute then
		saveConfig()
		setupAutoExecute()
	end
end)

local DefaultWalk, DefaultJump = 16, 50
do
	local h = getHum(LocalPlayer.Character)
	if h then DefaultWalk, DefaultJump = h.WalkSpeed, h.JumpPower end
end
local OrigFogEnd, OrigFogStart = Lighting.FogEnd, Lighting.FogStart

local function isEnemy(plr)
	if plr == LocalPlayer then return false end
	if Config.TeamCheck and plr.Team ~= nil and plr.Team == LocalPlayer.Team then return false end
	return true
end

-- ==================== 🌈 TEMAS COLORIDOS ====================
local Themes = {
	{Name = "💖 Cyber Pink",   Primary = Color3.fromRGB(255, 45, 115), Secondary = Color3.fromRGB(150, 40, 255), Accent = Color3.fromRGB(0, 225, 255)},
	{Name = "💜 Roxo Galaxy",  Primary = Color3.fromRGB(155, 55, 255), Secondary = Color3.fromRGB(65, 115, 255), Accent = Color3.fromRGB(255, 90, 200)},
	{Name = "💎 Azul Neon",    Primary = Color3.fromRGB(0, 195, 255),  Secondary = Color3.fromRGB(0, 100, 255),  Accent = Color3.fromRGB(80, 255, 200)},
	{Name = "💚 Esmeralda",    Primary = Color3.fromRGB(30, 230, 130), Secondary = Color3.fromRGB(0, 160, 210),  Accent = Color3.fromRGB(160, 255, 80)},
	{Name = "🔥 Ouro Solar",   Primary = Color3.fromRGB(255, 155, 25), Secondary = Color3.fromRGB(255, 50, 80),  Accent = Color3.fromRGB(255, 230, 90)}
}
local CurrentTheme = Themes[Config.ThemeIndex] or Themes[1]
local ON_COLOR = CurrentTheme.Primary
local OFF_COLOR = Color3.fromRGB(38, 38, 56)

-- ==================== 🖥️ GUI BASE ====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ZayvennHubV11"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.DisplayOrder = 999
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = GuiParent

local ESPFolder = Instance.new("Folder")
ESPFolder.Name = "ESP"
ESPFolder.Parent = ScreenGui

-- ==================== 🔔 SISTEMA DE NOTIFICAÇÕES ====================
local NotifHolder = Instance.new("Frame")
NotifHolder.Size = UDim2.new(0, 240, 1, -24)
NotifHolder.Position = UDim2.new(1, -252, 0, 12)
NotifHolder.BackgroundTransparency = 1
NotifHolder.Parent = ScreenGui

local NL = Instance.new("UIListLayout", NotifHolder)
NL.Padding = UDim.new(0, 8)
NL.VerticalAlignment = Enum.VerticalAlignment.Bottom
NL.HorizontalAlignment = Enum.HorizontalAlignment.Right

local function notify(title, text, color)
	if not running then return end
	local c = color or ON_COLOR
	local Card = Instance.new("Frame")
	Card.Size = UDim2.new(0, 0, 0, 50)
	Card.BackgroundColor3 = Color3.fromRGB(14, 14, 22)
	Card.ClipsDescendants = true
	Card.Parent = NotifHolder
	Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 12)

	local St = Instance.new("UIStroke", Card)
	St.Color = c
	St.Thickness = 1.8

	local Bar = Instance.new("Frame")
	Bar.Size = UDim2.new(0, 4, 1, -12)
	Bar.Position = UDim2.new(0, 6, 0, 6)
	Bar.BackgroundColor3 = c
	Bar.BorderSizePixel = 0
	Bar.Parent = Card
	Instance.new("UICorner", Bar).CornerRadius = UDim.new(1, 0)

	local T1 = Instance.new("TextLabel")
	T1.Size = UDim2.new(1, -24, 0, 20)
	T1.Position = UDim2.new(0, 18, 0, 6)
	T1.BackgroundTransparency = 1
	T1.Text = "✨ " .. title
	T1.TextColor3 = c
	T1.Font = Enum.Font.GothamBlack
	T1.TextSize = 12
	T1.TextXAlignment = Enum.TextXAlignment.Left
	T1.Parent = Card

	local T2 = Instance.new("TextLabel")
	T2.Size = UDim2.new(1, -24, 0, 18)
	T2.Position = UDim2.new(0, 18, 0, 25)
	T2.BackgroundTransparency = 1
	T2.Text = text
	T2.TextColor3 = Color3.fromRGB(230, 230, 245)
	T2.Font = Enum.Font.GothamBold
	T2.TextSize = 10
	T2.TextXAlignment = Enum.TextXAlignment.Left
	T2.Parent = Card

	TweenService:Create(Card, TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 235, 0, 50)}):Play()
	task.delay(2.4, function()
		if Card and Card.Parent then
			local t = TweenService:Create(Card, TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 50)})
			t:Play()
			t.Completed:Wait()
			Card:Destroy()
		end
	end)
end

-- ==================== ⭕ FOV CIRCLE & LINHA DE ALVO ====================
local FOVCircle = Instance.new("Frame")
FOVCircle.AnchorPoint = Vector2.new(0.5, 0.5)
FOVCircle.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVCircle.Size = UDim2.new(0, Config.FOVSize * 2, 0, Config.FOVSize * 2)
FOVCircle.BackgroundTransparency = 1
FOVCircle.Visible = Config.ShowFOV
FOVCircle.Parent = ScreenGui
Instance.new("UICorner", FOVCircle).CornerRadius = UDim.new(1, 0)

local FOVStroke = Instance.new("UIStroke", FOVCircle)
FOVStroke.Color = getESPColor()
FOVStroke.Thickness = 2
local FOVGrad = Instance.new("UIGradient", FOVStroke)
FOVGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, CurrentTheme.Primary),
	ColorSequenceKeypoint.new(0.5, CurrentTheme.Secondary),
	ColorSequenceKeypoint.new(1, CurrentTheme.Accent)
})

local TargetSnapLine = Instance.new("Frame")
TargetSnapLine.AnchorPoint = Vector2.new(0.5, 0.5)
TargetSnapLine.BorderSizePixel = 0
TargetSnapLine.BackgroundColor3 = Color3.fromRGB(255, 230, 0)
TargetSnapLine.Visible = false
TargetSnapLine.Parent = ScreenGui

local TargetLockBadge = Instance.new("TextLabel")
TargetLockBadge.AnchorPoint = Vector2.new(0.5, 0.5)
TargetLockBadge.Size = UDim2.new(0, 24, 0, 24)
TargetLockBadge.BackgroundTransparency = 1
TargetLockBadge.Text = "🎯"
TargetLockBadge.TextSize = 16
TargetLockBadge.Visible = false
TargetLockBadge.Parent = ScreenGui

-- ==================== ⚡ BOTÃO FLUTUANTE ====================
local FloatBtn = Instance.new("TextButton")
FloatBtn.Size = UDim2.new(0, 56, 0, 56)
FloatBtn.Position = UDim2.new(0.05, 0, 0.22, 0)
FloatBtn.BackgroundColor3 = Color3.fromRGB(14, 14, 24)
FloatBtn.Text = "⚡Z"
FloatBtn.TextSize = 20
FloatBtn.Font = Enum.Font.GothamBlack
FloatBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
FloatBtn.Visible = false
FloatBtn.Parent = ScreenGui
Instance.new("UICorner", FloatBtn).CornerRadius = UDim.new(1, 0)

local FloatStroke = Instance.new("UIStroke", FloatBtn)
FloatStroke.Color = Color3.fromRGB(255, 255, 255)
FloatStroke.Thickness = 2.8
local FloatGrad = Instance.new("UIGradient", FloatStroke)

-- ==================== 💎 JANELA PRINCIPAL v11.0 PRO EDIT ====================
local MAIN_SIZE = UDim2.new(0, 475, 0, 325)
local Main = Instance.new("Frame")
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.Size = UDim2.new(0, 0, 0, 0)
Main.Position = UDim2.new(0.5, 0, 0.5, 0)
Main.BackgroundColor3 = Color3.fromRGB(11, 11, 18)
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Parent = ScreenGui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 16)

local MainBgGrad = Instance.new("UIGradient", Main)
MainBgGrad.Rotation = 45
MainBgGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(18, 16, 28)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(12, 12, 20)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(20, 14, 28))
})

local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Thickness = 2.5
MainStroke.Color = Color3.fromRGB(255, 255, 255)
local MainGrad = Instance.new("UIGradient", MainStroke)

local function updateThemeGradients()
	local seq = ColorSequence.new({
		ColorSequenceKeypoint.new(0, CurrentTheme.Primary),
		ColorSequenceKeypoint.new(0.5, CurrentTheme.Secondary),
		ColorSequenceKeypoint.new(1, CurrentTheme.Accent)
	})
	FloatGrad.Color = seq
	MainGrad.Color = seq
	FOVGrad.Color = seq
	ON_COLOR = CurrentTheme.Primary
end
updateThemeGradients()

TweenService:Create(Main, TweenInfo.new(0.55, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = MAIN_SIZE}):Play()

task.spawn(function()
	local rot = 0
	while running and ScreenGui.Parent do
		rot = (rot + 2) % 360
		MainGrad.Rotation = rot
		FloatGrad.Rotation = rot
		FOVGrad.Rotation = rot
		RunService.RenderStepped:Wait()
	end
end)

local function makeDraggable(frame)
	local dragging, dragInput, dragStart, startPos
	connect(frame.InputBegan, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragging = false end
			end)
		end
	end)
	connect(frame.InputChanged, function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)
	connect(UserInputService.InputChanged, function(input)
		if input == dragInput and dragging then
			local d = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
end
makeDraggable(Main)
makeDraggable(FloatBtn)

-- ==================== 👑 CABEÇALHO (TOPBAR) ====================
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, -16, 0, 48)
TopBar.Position = UDim2.new(0, 8, 0, 8)
TopBar.BackgroundColor3 = Color3.fromRGB(18, 18, 30)
TopBar.BorderSizePixel = 0
TopBar.Parent = Main
Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 12)

local TopStroke = Instance.new("UIStroke", TopBar)
TopStroke.Color = Color3.fromRGB(45, 45, 70)
TopStroke.Thickness = 1

local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(0, 34, 0, 34)
Logo.Position = UDim2.new(0, 8, 0.5, -17)
Logo.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Logo.Text = "⚡"
Logo.TextColor3 = Color3.fromRGB(255, 255, 255)
Logo.Font = Enum.Font.GothamBlack
Logo.TextSize = 18
Logo.Parent = TopBar
Instance.new("UICorner", Logo).CornerRadius = UDim.new(0, 10)
local LogoGrad = Instance.new("UIGradient", Logo)
LogoGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, CurrentTheme.Primary),
	ColorSequenceKeypoint.new(1, CurrentTheme.Secondary)
})

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0, 210, 0, 20)
Title.Position = UDim2.new(0, 50, 0, 6)
Title.BackgroundTransparency = 1
Title.Text = "✨ ZAYVENN HUB ✨"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 15
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local Sub = Instance.new("TextLabel")
Sub.Size = UDim2.new(0, 230, 0, 14)
Sub.Position = UDim2.new(0, 50, 0, 26)
Sub.BackgroundTransparency = 1
Sub.Text = "🔥 v11.0 PRO EDIT • DELTA & GITHUB"
Sub.TextColor3 = CurrentTheme.Accent
Sub.Font = Enum.Font.GothamBold
Sub.TextSize = 9
Sub.TextXAlignment = Enum.TextXAlignment.Left
Sub.Parent = TopBar

local FPSBadge = Instance.new("TextLabel")
FPSBadge.Size = UDim2.new(0, 78, 0, 26)
FPSBadge.Position = UDim2.new(1, -122, 0.5, -13)
FPSBadge.BackgroundColor3 = Color3.fromRGB(25, 25, 40)
FPSBadge.Text = "🚀 60 FPS"
FPSBadge.TextColor3 = Color3.fromRGB(80, 255, 150)
FPSBadge.Font = Enum.Font.GothamBlack
FPSBadge.TextSize = 10
FPSBadge.Parent = TopBar
Instance.new("UICorner", FPSBadge).CornerRadius = UDim.new(0, 8)
local FPSStroke = Instance.new("UIStroke", FPSBadge)
FPSStroke.Color = Color3.fromRGB(50, 200, 120)
FPSStroke.Thickness = 1

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 30, 0, 30)
MinBtn.Position = UDim2.new(1, -38, 0.5, -15)
MinBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 48)
MinBtn.Text = "➖"
MinBtn.TextColor3 = Color3.fromRGB(255, 100, 140)
MinBtn.Font = Enum.Font.GothamBlack
MinBtn.TextSize = 12
MinBtn.Parent = TopBar
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 8)

connect(MinBtn.MouseButton1Click, function()
	local t = TweenService:Create(Main, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
	t:Play()
	t.Completed:Wait()
	Main.Visible = false
	FloatBtn.Visible = true
end)

connect(FloatBtn.MouseButton1Click, function()
	FloatBtn.Visible = false
	Main.Visible = true
	TweenService:Create(Main, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = MAIN_SIZE}):Play()
end)

-- ==================== 📂 SIDEBAR + PERFIL DO JOGADOR ====================
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 134, 1, -72)
Sidebar.Position = UDim2.new(0, 8, 0, 64)
Sidebar.BackgroundColor3 = Color3.fromRGB(16, 16, 26)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 12)
local SideStroke = Instance.new("UIStroke", Sidebar)
SideStroke.Color = Color3.fromRGB(40, 40, 62)
SideStroke.Thickness = 1

local TabHolder = Instance.new("Frame")
TabHolder.Size = UDim2.new(1, 0, 1, -54)
TabHolder.Position = UDim2.new(0, 0, 0, 6)
TabHolder.BackgroundTransparency = 1
TabHolder.Parent = Sidebar
local SL = Instance.new("UIListLayout", TabHolder)
SL.Padding = UDim.new(0, 5)
SL.HorizontalAlignment = Enum.HorizontalAlignment.Center

local ProfileCard = Instance.new("Frame")
ProfileCard.Size = UDim2.new(1, -12, 0, 42)
ProfileCard.Position = UDim2.new(0, 6, 1, -48)
ProfileCard.BackgroundColor3 = Color3.fromRGB(24, 24, 38)
ProfileCard.Parent = Sidebar
Instance.new("UICorner", ProfileCard).CornerRadius = UDim.new(0, 10)
local ProfStroke = Instance.new("UIStroke", ProfileCard)
ProfStroke.Color = CurrentTheme.Primary
ProfStroke.Thickness = 1

local AvatarImg = Instance.new("ImageLabel")
AvatarImg.Size = UDim2.new(0, 30, 0, 30)
AvatarImg.Position = UDim2.new(0, 6, 0.5, -15)
AvatarImg.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
AvatarImg.Parent = ProfileCard
Instance.new("UICorner", AvatarImg).CornerRadius = UDim.new(1, 0)
task.spawn(function()
	pcall(function()
		local content = Players:GetUserThumbnailAsync(LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
		AvatarImg.Image = content
	end)
end)

local ProfName = Instance.new("TextLabel")
ProfName.Size = UDim2.new(1, -44, 0, 16)
ProfName.Position = UDim2.new(0, 40, 0, 6)
ProfName.BackgroundTransparency = 1
ProfName.Text = "👑 " .. LocalPlayer.DisplayName
ProfName.TextColor3 = Color3.fromRGB(255, 255, 255)
ProfName.Font = Enum.Font.GothamBlack
ProfName.TextSize = 10
ProfName.TextTruncate = Enum.TextTruncate.AtEnd
ProfName.TextXAlignment = Enum.TextXAlignment.Left
ProfName.Parent = ProfileCard

local ProfSub = Instance.new("TextLabel")
ProfSub.Size = UDim2.new(1, -44, 0, 14)
ProfSub.Position = UDim2.new(0, 40, 0, 21)
ProfSub.BackgroundTransparency = 1
ProfSub.Text = "💎 v11.0 PRO"
ProfSub.TextColor3 = Color3.fromRGB(80, 255, 160)
ProfSub.Font = Enum.Font.GothamBold
ProfSub.TextSize = 9
ProfSub.TextXAlignment = Enum.TextXAlignment.Left
ProfSub.Parent = ProfileCard

local PageContainer = Instance.new("Frame")
PageContainer.Size = UDim2.new(1, -158, 1, -72)
PageContainer.Position = UDim2.new(0, 150, 0, 64)
PageContainer.BackgroundColor3 = Color3.fromRGB(16, 16, 26)
PageContainer.BorderSizePixel = 0
PageContainer.Parent = Main
Instance.new("UICorner", PageContainer).CornerRadius = UDim.new(0, 12)
local PageStroke = Instance.new("UIStroke", PageContainer)
PageStroke.Color = Color3.fromRGB(40, 40, 62)
PageStroke.Thickness = 1

local Pages, TabButtons = {}, {}

local function createTab(name)
	local Btn = Instance.new("TextButton")
	Btn.Size = UDim2.new(1, -12, 0, 34)
	Btn.BackgroundColor3 = Color3.fromRGB(24, 24, 38)
	Btn.Text = name
	Btn.TextColor3 = Color3.fromRGB(175, 175, 205)
	Btn.Font = Enum.Font.GothamBlack
	Btn.TextSize = 11
	Btn.Parent = TabHolder
	Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 8)

	local Page = Instance.new("ScrollingFrame")
	Page.Size = UDim2.new(1, -14, 1, -14)
	Page.Position = UDim2.new(0, 7, 0, 7)
	Page.BackgroundTransparency = 1
	Page.BorderSizePixel = 0
	Page.ScrollBarThickness = 3
	Page.ScrollBarImageColor3 = ON_COLOR
	Page.CanvasSize = UDim2.new(0, 0, 0, 0)
	Page.AutomaticCanvasSize = Enum.AutomaticSize.Y
	Page.Visible = false
	Page.Parent = PageContainer

	local L = Instance.new("UIListLayout", Page)
	L.Padding = UDim.new(0, 6)

	table.insert(Pages, Page)
	table.insert(TabButtons, Btn)

	connect(Btn.MouseButton1Click, function()
		for i, p in ipairs(Pages) do
			p.Visible = false
			TweenService:Create(TabButtons[i], TweenInfo.new(0.25), {
				BackgroundColor3 = Color3.fromRGB(24, 24, 38),
				TextColor3 = Color3.fromRGB(175, 175, 205)
			}):Play()
		end
		Page.Visible = true
		Page.Position = UDim2.new(0, 7, 0, 18)
		TweenService:Create(Page, TweenInfo.new(0.25, Enum.EasingStyle.Quad), {Position = UDim2.new(0, 7, 0, 7)}):Play()
		TweenService:Create(Btn, TweenInfo.new(0.25), {
			BackgroundColor3 = ON_COLOR,
			TextColor3 = Color3.fromRGB(255, 255, 255)
		}):Play()
	end)
	return Page
end

local AimbotPage = createTab("🎯 Aim & Tiro")
local EspPage    = createTab("👁️ ESP & Cores")
local PlayerPage = createTab("🏃 Players")
local TPPage     = createTab("⚡ TP & Delta")

Pages[1].Visible = true
TabButtons[1].BackgroundColor3 = ON_COLOR
TabButtons[1].TextColor3 = Color3.fromRGB(255, 255, 255)

-- ==================== 🧩 COMPONENTES VISUAIS ====================
local function addSection(page, title)
	local Sec = Instance.new("Frame")
	Sec.Size = UDim2.new(1, -4, 0, 24)
	Sec.BackgroundTransparency = 1
	Sec.Parent = page

	local L = Instance.new("TextLabel")
	L.Size = UDim2.new(1, -8, 1, 0)
	L.Position = UDim2.new(0, 4, 0, 0)
	L.BackgroundTransparency = 1
	L.Text = title
	L.TextColor3 = CurrentTheme.Accent
	L.Font = Enum.Font.GothamBlack
	L.TextSize = 11
	L.TextXAlignment = Enum.TextXAlignment.Left
	L.Parent = Sec
	return L
end

local function newCard(page, h)
	local Card = Instance.new("Frame")
	Card.Size = UDim2.new(1, -4, 0, h)
	Card.BackgroundColor3 = Color3.fromRGB(22, 22, 35)
	Card.Parent = page
	Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 10)
	return Card
end

local function newLabel(parent, text, size, pos, ts)
	local L = Instance.new("TextLabel")
	L.Size = size
	L.Position = pos
	L.BackgroundTransparency = 1
	L.Text = text
	L.TextColor3 = Color3.fromRGB(240, 240, 250)
	L.Font = Enum.Font.GothamBold
	L.TextSize = ts or 11
	L.TextXAlignment = Enum.TextXAlignment.Left
	L.Parent = parent
	return L
end

local function addSwitch(page, text, default, callback)
	local Card = newCard(page, 40)
	local CS = Instance.new("UIStroke", Card)
	CS.Color = default and ON_COLOR or Color3.fromRGB(38, 38, 58)
	CS.Thickness = 1.2

	newLabel(Card, text, UDim2.new(1, -68, 1, 0), UDim2.new(0, 12, 0, 0))

	local Bg = Instance.new("TextButton")
	Bg.Size = UDim2.new(0, 46, 0, 22)
	Bg.Position = UDim2.new(1, -54, 0.5, -11)
	Bg.BackgroundColor3 = default and ON_COLOR or OFF_COLOR
	Bg.Text = ""
	Bg.Parent = Card
	Instance.new("UICorner", Bg).CornerRadius = UDim.new(1, 0)

	local Knob = Instance.new("Frame")
	Knob.Size = UDim2.new(0, 16, 0, 16)
	Knob.Position = default and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
	Knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Knob.Parent = Bg
	Instance.new("UICorner", Knob).CornerRadius = UDim.new(1, 0)

	local state = default
	connect(Bg.MouseButton1Click, function()
		state = not state
		TweenService:Create(CS, TweenInfo.new(0.2), {Color = state and ON_COLOR or Color3.fromRGB(38, 38, 58)}):Play()
		TweenService:Create(Bg, TweenInfo.new(0.25), {BackgroundColor3 = state and ON_COLOR or OFF_COLOR}):Play()
		TweenService:Create(Knob, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
			Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
		}):Play()
		notify(text, state and "✅ Ativado com sucesso!" or "❌ Desativado!", state and Color3.fromRGB(45, 235, 125) or Color3.fromRGB(255, 70, 95))
		safe(callback, state)
		saveConfig()
	end)
end

local function addDualSelector(page, label, t1, t2, defaultSel, callback)
	local Card = newCard(page, 60)
	local CS = Instance.new("UIStroke", Card)
	CS.Color = Color3.fromRGB(38, 38, 58)
	CS.Thickness = 1

	newLabel(Card, label, UDim2.new(1, -16, 0, 20), UDim2.new(0, 12, 0, 4), 10).TextColor3 = Color3.fromRGB(195, 195, 225)

	local function mk(text, x, active)
		local B = Instance.new("TextButton")
		B.Size = UDim2.new(0.46, 0, 0, 26)
		B.Position = UDim2.new(x, 0, 0, 27)
		B.BackgroundColor3 = active and ON_COLOR or Color3.fromRGB(34, 34, 52)
		B.Text = text
		B.TextColor3 = active and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(170, 170, 195)
		B.Font = Enum.Font.GothamBlack
		B.TextSize = 10
		B.Parent = Card
		Instance.new("UICorner", B).CornerRadius = UDim.new(0, 7)
		return B
	end

	local B1 = mk(t1, 0.03, defaultSel == 1)
	local B2 = mk(t2, 0.51, defaultSel == 2)

	local function select(sel)
		local on, off = (sel == 1) and B1 or B2, (sel == 1) and B2 or B1
		TweenService:Create(on, TweenInfo.new(0.2), {BackgroundColor3 = ON_COLOR, TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
		TweenService:Create(off, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(34, 34, 52), TextColor3 = Color3.fromRGB(170, 170, 195)}):Play()
		safe(callback, sel)
		saveConfig()
	end
	connect(B1.MouseButton1Click, function() select(1) end)
	connect(B2.MouseButton1Click, function() select(2) end)
end

local function addNumberInput(page, label, default, callback)
	local Card = newCard(page, 40)
	local CS = Instance.new("UIStroke", Card)
	CS.Color = Color3.fromRGB(38, 38, 58)
	CS.Thickness = 1

	newLabel(Card, label, UDim2.new(0.65, 0, 1, 0), UDim2.new(0, 12, 0, 0))

	local Box = Instance.new("TextBox")
	Box.Size = UDim2.new(0, 68, 0, 24)
	Box.Position = UDim2.new(1, -76, 0.5, -12)
	Box.BackgroundColor3 = Color3.fromRGB(14, 14, 22)
	Box.Text = tostring(default)
	Box.TextColor3 = CurrentTheme.Accent
	Box.Font = Enum.Font.GothamBlack
	Box.TextSize = 12
	Box.ClearTextOnFocus = false
	Box.Parent = Card
	Instance.new("UICorner", Box).CornerRadius = UDim.new(0, 6)

	local S = Instance.new("UIStroke", Box)
	S.Color = ON_COLOR
	S.Thickness = 1.2

	local last = default
	connect(Box.FocusLost, function()
		local n = tonumber(Box.Text)
		if n then
			last = n
			safe(callback, n)
			saveConfig()
		else
			Box.Text = tostring(last)
		end
	end)
end

local function addColorPicker(page, label, callback)
	local Card = newCard(page, 60)
	local CS = Instance.new("UIStroke", Card)
	CS.Color = Color3.fromRGB(38, 38, 58)
	CS.Thickness = 1

	newLabel(Card, label, UDim2.new(1, -16, 0, 20), UDim2.new(0, 12, 0, 4), 10).TextColor3 = Color3.fromRGB(205, 205, 230)
	local Colors = {
		Color3.fromRGB(255, 45, 105),
		Color3.fromRGB(165, 55, 255),
		Color3.fromRGB(0, 225, 255),
		Color3.fromRGB(40, 240, 110),
		Color3.fromRGB(255, 215, 0),
		Color3.fromRGB(255, 255, 255)
	}
	local strokes = {}
	for i, col in ipairs(Colors) do
		local B = Instance.new("TextButton")
		B.Size = UDim2.new(0, 34, 0, 24)
		B.Position = UDim2.new(0, 12 + (i - 1) * 44, 0, 28)
		B.BackgroundColor3 = col
		B.Text = ""
		B.Parent = Card
		Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
		local s = Instance.new("UIStroke", B)
		s.Color = Color3.fromRGB(255, 255, 255)
		s.Thickness = (i == 1) and 2.2 or 0
		strokes[i] = s
		connect(B.MouseButton1Click, function()
			for _, st in ipairs(strokes) do st.Thickness = 0 end
			s.Thickness = 2.2
			safe(callback, col)
			saveConfig()
		end)
	end
end

local function addButton(page, text, color, callback)
	local B = Instance.new("TextButton")
	B.Size = UDim2.new(1, -4, 0, 38)
	B.BackgroundColor3 = color
	B.Text = text
	B.TextColor3 = Color3.fromRGB(255, 255, 255)
	B.Font = Enum.Font.GothamBlack
	B.TextSize = 11
	B.Parent = page
	Instance.new("UICorner", B).CornerRadius = UDim.new(0, 9)
	local BS = Instance.new("UIStroke", B)
	BS.Color = Color3.fromRGB(255, 255, 255)
	BS.Transparency = 0.65
	BS.Thickness = 1
	connect(B.MouseButton1Click, function() safe(callback, B) end)
	return B
end

-- ==================== 💀 HITBOX EXPANDER ====================
local HitboxOrig = {}
local function restoreHitboxes()
	for part, d in pairs(HitboxOrig) do
		if part and part.Parent then
			pcall(function()
				part.Size = d.Size
				part.Transparency = d.Transparency
				part.Color = d.Color
				part.Material = d.Material
				part.CanCollide = d.CanCollide
				part.Massless = d.Massless
			end)
		end
	end
	table.clear(HitboxOrig)
end

local function getTargetPart(char)
	if not char then return nil end
	if Config.TargetPart == "Head" then
		return char:FindFirstChild("Head") or getRoot(char)
	end
	return getRoot(char)
end

local function updateHitbox()
	if not Config.Hitbox then return end
	local espCol = getESPColor()
	for _, plr in ipairs(Players:GetPlayers()) do
		if isEnemy(plr) and plr.Character then
			local hum = getHum(plr.Character)
			local part = getTargetPart(plr.Character)
			if part and part:IsA("BasePart") and (not hum or hum.Health > 0) then
				if not HitboxOrig[part] then
					HitboxOrig[part] = {
						Size = part.Size, Transparency = part.Transparency, Color = part.Color,
						Material = part.Material, CanCollide = part.CanCollide, Massless = part.Massless
					}
				end
				part.Size = Vector3.new(Config.HitboxSize, Config.HitboxSize, Config.HitboxSize)
				part.Transparency = 0.65
				part.Color = espCol
				part.Material = Enum.Material.Neon
				part.CanCollide = false
				part.Massless = true
			end
		end
	end
end

-- ==================== 🎯 SISTEMA DE AIMBOT & AIM AO ATIRAR ====================
local function isVisible(part, char)
	if not Config.WallCheck then return true end
	local cam = getCamera()
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {LocalPlayer.Character}
	local res = Workspace:Raycast(cam.CFrame.Position, part.Position - cam.CFrame.Position, params)
	return res == nil or res.Instance:IsDescendantOf(char)
end

local function getPredictedPosition(part)
	if Config.AimPrediction and part:IsA("BasePart") then
		return part.Position + (part.AssemblyLinearVelocity * Config.PredictionVal)
	end
	return part.Position
end

local function getClosestTarget()
	local cam = getCamera()
	if not cam then return nil end
	local center = cam.ViewportSize / 2
	local best, shortest = nil, Config.FOVSize
	for _, plr in ipairs(Players:GetPlayers()) do
		if isEnemy(plr) and plr.Character then
			local hum = getHum(plr.Character)
			local part = getTargetPart(plr.Character)
			if part and (not hum or hum.Health > 0) then
				local p, on = cam:WorldToViewportPoint(part.Position)
				if on then
					local d = (Vector2.new(p.X, p.Y) - center).Magnitude
					if d < shortest and isVisible(part, plr.Character) then
						shortest, best = d, part
					end
				end
			end
		end
	end
	return best
end

local firingNow = false
local function triggerShootAim()
	if not (Config.ShootAim or Config.BulletMagnet) then return end
	local target = getClosestTarget()
	if not target then return end
	local cam = getCamera()
	if not cam then return end

	local aimPos = getPredictedPosition(target)

	if Config.ShootAim then
		cam.CFrame = CFrame.new(cam.CFrame.Position, aimPos)
	end

	if Config.BulletMagnet and not firingNow then
		firingNow = true
		local origCFrame = target.CFrame
		local origSize = target.Size
		local origCanCollide = target.CanCollide
		pcall(function()
			local dist = (target.Position - cam.CFrame.Position).Magnitude
			local rayPoint = cam.CFrame.Position + (cam.CFrame.LookVector * math.clamp(dist, 4, 500))
			target.CanCollide = false
			target.Size = Vector3.new(18, 18, 18)
			target.CFrame = CFrame.new(rayPoint)
		end)
		task.delay(0.06, function()
			pcall(function()
				if target and target.Parent then
					target.CFrame = origCFrame
					if not Config.Hitbox then
						target.Size = origSize
						target.CanCollide = origCanCollide
					end
				end
			end)
			firingNow = false
		end)
	end
end

local HookedTools = {}
local function hookCharacterTools(char)
	if not char then return end
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("Tool") and not HookedTools[child] then
			HookedTools[child] = true
			connect(child.Activated, function()
				safe(triggerShootAim)
			end)
		end
	end
	connect(char.ChildAdded, function(child)
		if child:IsA("Tool") and not HookedTools[child] then
			HookedTools[child] = true
			connect(child.Activated, function()
				safe(triggerShootAim)
			end)
		end
	end)
end
if LocalPlayer.Character then hookCharacterTools(LocalPlayer.Character) end
connect(LocalPlayer.CharacterAdded, hookCharacterTools)

connect(UserInputService.InputBegan, function(input, gpe)
	if gpe then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		local char = LocalPlayer.Character
		local hasTool = char and char:FindFirstChildOfClass("Tool")
		if hasTool or Config.ShootAim then
			safe(triggerShootAim)
		end
	end
end)

local function updateAimbot()
	local cam = getCamera()
	if not cam then return end
	local t = getClosestTarget()

	if t and (Config.Aimbot or Config.ShootAim or Config.BulletMagnet) then
		local p, on = cam:WorldToViewportPoint(t.Position)
		if on then
			local center = cam.ViewportSize / 2
			local targetVec = Vector2.new(p.X, p.Y)
			local d = targetVec - center
			TargetSnapLine.Visible = true
			TargetSnapLine.Size = UDim2.fromOffset(d.Magnitude, 1.5)
			TargetSnapLine.Position = UDim2.fromOffset((center.X + targetVec.X) / 2, (center.Y + targetVec.Y) / 2)
			TargetSnapLine.Rotation = math.deg(math.atan2(d.Y, d.X))

			TargetLockBadge.Visible = true
			TargetLockBadge.Position = UDim2.fromOffset(targetVec.X, targetVec.Y)
		else
			TargetSnapLine.Visible = false
			TargetLockBadge.Visible = false
		end
	else
		TargetSnapLine.Visible = false
		TargetLockBadge.Visible = false
	end

	if Config.Aimbot and t then
		local aimPos = getPredictedPosition(t)
		local goal = CFrame.new(cam.CFrame.Position, aimPos)
		cam.CFrame = cam.CFrame:Lerp(goal, math.clamp(Config.AimSmooth, 0.05, 1))
	end
end

-- ==================== 👁️ ESP COMPLETO ====================
local ESPObjects = {}
local function createESP(plr)
	local o = {}
	o.Box = Instance.new("Frame")
	o.Box.BackgroundTransparency = 1
	o.Box.BorderSizePixel = 0
	o.Box.Visible = false
	o.Box.Parent = ESPFolder
	o.BoxStroke = Instance.new("UIStroke", o.Box)
	o.BoxStroke.Thickness = 1.6

	o.HpBg = Instance.new("Frame")
	o.HpBg.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
	o.HpBg.BorderSizePixel = 0
	o.HpBg.Visible = false
	o.HpBg.Parent = ESPFolder

	o.HpFill = Instance.new("Frame")
	o.HpFill.BorderSizePixel = 0
	o.HpFill.Parent = o.HpBg

	o.Label = Instance.new("TextLabel")
	o.Label.AnchorPoint = Vector2.new(0.5, 1)
	o.Label.Size = UDim2.new(0, 190, 0, 14)
	o.Label.BackgroundTransparency = 1
	o.Label.TextStrokeTransparency = 0
	o.Label.Font = Enum.Font.GothamBlack
	o.Label.TextSize = 10
	o.Label.Visible = false
	o.Label.Parent = ESPFolder

	o.Line = Instance.new("Frame")
	o.Line.AnchorPoint = Vector2.new(0.5, 0.5)
	o.Line.BorderSizePixel = 0
	o.Line.Visible = false
	o.Line.Parent = ESPFolder

	ESPObjects[plr] = o
	return o
end

local function hideESP(o)
	o.Box.Visible = false
	o.HpBg.Visible = false
	o.Label.Visible = false
	o.Line.Visible = false
end

local function removeESP(plr)
	local o = ESPObjects[plr]
	if o then
		for _, k in ipairs({"Box", "HpBg", "Label", "Line", "Highlight"}) do
			if o[k] then pcall(function() o[k]:Destroy() end) end
		end
		ESPObjects[plr] = nil
	end
end

local function updateESP()
	local cam = getCamera()
	if not cam then return end
	local vp = cam.ViewportSize
	local bottomCenter = Vector2.new(vp.X / 2, vp.Y)
	local myRoot = getRoot(LocalPlayer.Character)
	local anyOn = Config.ESPBox or Config.ESPTrace or Config.ESPHealth or Config.ESPDistance
	local espCol = getESPColor()

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local o = ESPObjects[plr] or createESP(plr)
			local drawn = false
			if anyOn then
				local char = plr.Character
				local root = getRoot(char)
				local hum = getHum(char)
				if root and isEnemy(plr) and (not hum or hum.Health > 0) then
					local dist = myRoot and (myRoot.Position - root.Position).Magnitude or 0
					if dist <= Config.ESPMaxDist then
						local rp = cam:WorldToViewportPoint(root.Position)
						if rp.Z > 0 then
							local top = cam:WorldToViewportPoint(root.Position + Vector3.new(0, 2.9, 0))
							local bot = cam:WorldToViewportPoint(root.Position - Vector3.new(0, 3.1, 0))
							local h = math.max(math.abs(bot.Y - top.Y), 8)
							local w = h * 0.55
							local x, y = rp.X - w / 2, top.Y
							drawn = true

							o.Box.Visible = Config.ESPBox
							if Config.ESPBox then
								o.Box.Position = UDim2.fromOffset(x, y)
								o.Box.Size = UDim2.fromOffset(w, h)
								o.BoxStroke.Color = espCol
							end

							local showHp = Config.ESPHealth and hum ~= nil
							o.HpBg.Visible = showHp
							if showHp then
								local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
								o.HpBg.Position = UDim2.fromOffset(x - 6, y)
								o.HpBg.Size = UDim2.fromOffset(3, h)
								o.HpFill.Size = UDim2.new(1, 0, pct, 0)
								o.HpFill.Position = UDim2.new(0, 0, 1 - pct, 0)
								o.HpFill.BackgroundColor3 = Color3.fromHSV(pct * 0.33, 1, 1)
							end

							local showText = Config.ESPDistance or showHp
							o.Label.Visible = showText
							if showText then
								local txt = "⚡ " .. plr.DisplayName
								if Config.ESPDistance then txt = txt .. string.format(" [%dm]", math.floor(dist)) end
								if showHp then txt = txt .. string.format(" • ❤️%d", math.floor(hum.Health)) end
								o.Label.Text = txt
								o.Label.TextColor3 = espCol
								o.Label.Position = UDim2.fromOffset(rp.X, y - 2)
							end

							o.Line.Visible = Config.ESPTrace
							if Config.ESPTrace then
								local e = Vector2.new(rp.X, bot.Y)
								local d = bottomCenter - e
								o.Line.Size = UDim2.fromOffset(d.Magnitude, 1.5)
								o.Line.Position = UDim2.fromOffset((bottomCenter.X + e.X) / 2, (bottomCenter.Y + e.Y) / 2)
								o.Line.Rotation = math.deg(math.atan2(-d.Y, -d.X))
								o.Line.BackgroundColor3 = espCol
							end
						end
					end
				end
			end
			if not drawn then hideESP(o) end
		end
	end
end

local function updateChams()
	local espCol = getESPColor()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local o = ESPObjects[plr] or createESP(plr)
			local char = plr.Character
			if Config.ESPChams and char and isEnemy(plr) then
				if not o.Highlight or o.Highlight.Parent ~= char then
					if o.Highlight then o.Highlight:Destroy() end
					local hl = Instance.new("Highlight")
					hl.Name = "ZayvennCham"
					hl.FillTransparency = 0.45
					hl.OutlineTransparency = 0
					hl.OutlineColor = Color3.fromRGB(255, 255, 255)
					hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					hl.Adornee = char
					hl.Parent = char
					o.Highlight = hl
				end
				o.Highlight.FillColor = espCol
			elseif o.Highlight then
				o.Highlight:Destroy()
				o.Highlight = nil
			end
		end
	end
end

-- ==================== 🏃 MOVIMENTO & PLAYER ====================
local flyBV
local function stopFly()
	if flyBV then flyBV:Destroy() flyBV = nil end
end

local function updateMovement(dt)
	local cam = getCamera()
	local char = LocalPlayer.Character
	local hum, root = getHum(char), getRoot(char)
	if not hum then return end

	if Config.Speed then
		if Config.SpeedMode == "Normal" then
			hum.WalkSpeed = Config.SpeedVal
		elseif root and hum.MoveDirection.Magnitude > 0 then
			root.CFrame = root.CFrame + hum.MoveDirection * (Config.SpeedVal * dt)
		end
	end
	if Config.Jump then
		hum.UseJumpPower = true
		hum.JumpPower = Config.JumpVal
	end
	if Config.AntiVoid and root and root.Position.Y < Workspace.FallenPartsDestroyHeight + 25 then
		root.AssemblyLinearVelocity = Vector3.new(0, 115, 0)
	end
	if Config.NoFog then
		Lighting.FogEnd, Lighting.FogStart = 100000, 100000
		for _, v in ipairs(Lighting:GetChildren()) do
			if v:IsA("Atmosphere") then v.Density = 0 end
		end
	end
	if Config.CameraFOV ~= 70 and cam then cam.FieldOfView = Config.CameraFOV end

	if Config.Fly and root and cam then
		if not flyBV or flyBV.Parent ~= root then
			stopFly()
			flyBV = Instance.new("BodyVelocity")
			flyBV.MaxForce = Vector3.new(9e9, 9e9, 9e9)
			flyBV.Velocity = Vector3.zero
			flyBV.Parent = root
		end
		local mv = cam.CFrame:VectorToObjectSpace(hum.MoveDirection)
		local dir = cam.CFrame.LookVector * (-mv.Z) + cam.CFrame.RightVector * mv.X
		flyBV.Velocity = (dir.Magnitude > 0.05) and dir.Unit * Config.FlySpeed or Vector3.zero
	end
end

-- ==================== 🎯 ABA 1: AIMBOT & TIRO MÁGICO ====================
addSection(AimbotPage, "🔫 SISTEMA DE TIRO AUTOMÁTICO (SILENT / SNAP)")
addSwitch(AimbotPage, "🔫 Aim Ao Atirar (Puxa Mira no Tiro)", Config.ShootAim, function(v)
	Config.ShootAim = v
end)
addSwitch(AimbotPage, "🧲 Bullet Magnet (Tiro Vai Direto no Alvo)", Config.BulletMagnet, function(v)
	Config.BulletMagnet = v
end)
addSwitch(AimbotPage, "🔮 Predição de Movimento (Alvos Correndo)", Config.AimPrediction, function(v)
	Config.AimPrediction = v
end)
addNumberInput(AimbotPage, "⚡ Força da Predição (0.10 a 0.30)", Config.PredictionVal, function(n)
	Config.PredictionVal = math.clamp(n, 0.01, 1)
end)

addSection(AimbotPage, "🎯 AIMBOT CONTÍNUO & FOV")
addSwitch(AimbotPage, "🎯 Aimbot Lock Contínuo", Config.Aimbot, function(v) Config.Aimbot = v end)
addSwitch(AimbotPage, "⭕ Mostrar Círculo FOV Colorido", Config.ShowFOV, function(v)
	Config.ShowFOV = v
	FOVCircle.Visible = v
end)
addNumberInput(AimbotPage, "🔍 Tamanho do FOV", Config.FOVSize, function(n)
	Config.FOVSize = math.clamp(n, 20, 600)
	FOVCircle.Size = UDim2.new(0, Config.FOVSize * 2, 0, Config.FOVSize * 2)
end)
addNumberInput(AimbotPage, "🧈 Suavidade da Mira (0.05 a 1)", Config.AimSmooth, function(n)
	Config.AimSmooth = math.clamp(n, 0.05, 1)
end)
addSwitch(AimbotPage, "🧱 WallCheck (Só Visíveis)", Config.WallCheck, function(v) Config.WallCheck = v end)
addDualSelector(AimbotPage, "🎯 PARTE DO CORPO ALVO:", "💀 CABEÇA (HEAD)", "🛡️ PEITO (TORSO)", (Config.TargetPart == "Head" and 1 or 2), function(sel)
	restoreHitboxes()
	Config.TargetPart = (sel == 1) and "Head" or "HumanoidRootPart"
end)

addSection(AimbotPage, "💀 EXPANSOR DE HITBOX")
addSwitch(AimbotPage, "💀 Hitbox Expander Neon", Config.Hitbox, function(v)
	Config.Hitbox = v
	if not v then restoreHitboxes() end
end)
addNumberInput(AimbotPage, "📏 Tamanho da Hitbox", Config.HitboxSize, function(n)
	Config.HitboxSize = math.clamp(n, 2, 100)
end)

-- ==================== 👁️ ABA 2: ESP & CORES ====================
addSection(EspPage, "👁️ VISÃO DE JOGADORES (ESP)")
addSwitch(EspPage, "📦 ESP Box 2D", Config.ESPBox, function(v) Config.ESPBox = v end)
addSwitch(EspPage, "📏 ESP Trace (Linhas)", Config.ESPTrace, function(v) Config.ESPTrace = v end)
addSwitch(EspPage, "❤️ ESP Vida (Barra + HP)", Config.ESPHealth, function(v) Config.ESPHealth = v end)
addSwitch(EspPage, "📍 ESP Nome + Distância", Config.ESPDistance, function(v) Config.ESPDistance = v end)
addSwitch(EspPage, "✨ ESP Chams (Brilho Neon)", Config.ESPChams, function(v) Config.ESPChams = v end)
addSwitch(EspPage, "🛡️ Ignorar Meu Time (TeamCheck)", Config.TeamCheck, function(v)
	Config.TeamCheck = v
	restoreHitboxes()
end)

addSection(EspPage, "🎨 PERSONALIZAÇÃO & DISTÂNCIA")
addNumberInput(EspPage, "📐 Distância Máx. ESP", Config.ESPMaxDist, function(n)
	Config.ESPMaxDist = math.clamp(n, 50, 20000)
end)
addColorPicker(EspPage, "🌈 COR DA ESP E HITBOX:", function(c)
	Config.ESPColorR = math.floor(c.R * 255)
	Config.ESPColorG = math.floor(c.G * 255)
	Config.ESPColorB = math.floor(c.B * 255)
end)

-- ==================== 🏃 ABA 3: PLAYERS ====================
addSection(PlayerPage, "🕊️ VOO & VELOCIDADE")
addSwitch(PlayerPage, "🕊️ Fly Suave (Joystick / WASD)", Config.Fly, function(v)
	Config.Fly = v
	if not v then stopFly() end
end)
addNumberInput(PlayerPage, "💨 Velocidade do Fly", Config.FlySpeed, function(n)
	Config.FlySpeed = math.clamp(n, 5, 300)
end)
addSwitch(PlayerPage, "⚡ Ativar Super Speed", Config.Speed, function(v)
	Config.Speed = v
	local h = getHum(LocalPlayer.Character)
	if h and not v then h.WalkSpeed = DefaultWalk end
end)
addDualSelector(PlayerPage, "⚙️ MODO DO SPEED:", "⚡ NORMAL", "🔥 CFRAME (BYPASS)", (Config.SpeedMode == "Normal" and 1 or 2), function(sel)
	Config.SpeedMode = (sel == 1) and "Normal" or "CFrame"
	local h = getHum(LocalPlayer.Character)
	if h and sel == 2 then h.WalkSpeed = DefaultWalk end
end)
addNumberInput(PlayerPage, "🔢 Valor do Speed", Config.SpeedVal, function(n) Config.SpeedVal = n end)

addSection(PlayerPage, "🦘 PULO & HABILIDADES EXTRAS")
addSwitch(PlayerPage, "🚀 Ativar Super Pulo", Config.Jump, function(v)
	Config.Jump = v
	local h = getHum(LocalPlayer.Character)
	if h and not v then h.JumpPower = DefaultJump end
end)
addNumberInput(PlayerPage, "🔢 Força do Pulo", Config.JumpVal, function(n) Config.JumpVal = n end)
addSwitch(PlayerPage, "🦘 Pulo Infinito no Ar", Config.InfJump, function(v) Config.InfJump = v end)
addSwitch(PlayerPage, "👻 Noclip (Atravessar Paredes)", Config.Noclip, function(v) Config.Noclip = v end)
addSwitch(PlayerPage, "🛡️ Anti-Void (Não Cair no Vazio)", Config.AntiVoid, function(v) Config.AntiVoid = v end)
addSwitch(PlayerPage, "🌫️ Remover Neblina (No Fog)", Config.NoFog, function(v)
	Config.NoFog = v
	if not v then Lighting.FogEnd, Lighting.FogStart = OrigFogEnd, OrigFogStart end
end)
addNumberInput(PlayerPage, "🔭 FOV da Câmera", Config.CameraFOV, function(n)
	Config.CameraFOV = math.clamp(n, 30, 120)
	getCamera().FieldOfView = Config.CameraFOV
end)

-- ==================== ⚡ ABA 4: TP, DELTA & GITHUB ====================
addSection(TPPage, "📱 AUTO EXECUTE (1 CLIQUE)")
addButton(TPPage, "📋 COPIAR LOADSTRING PARA GITHUB (1 CLIQUE)", Color3.fromRGB(0, 175, 235), function()
	if setclip then
		setclip('loadstring(game:HttpGet("' .. Config.GitHubURL .. '"))()')
		notify("Copiado!", "📋 Loadstring copiada para a área de transferência!", Color3.fromRGB(0, 225, 255))
	else
		notify("Aviso", "Seu executor não suporta setclipboard", Color3.fromRGB(255, 160, 40))
	end
end)
addSwitch(TPPage, "💾 Auto-Save Config (Delta Workspace)", Config.AutoSave, function(v)
	Config.AutoSave = v
	if v then saveConfig() end
end)
addSwitch(TPPage, "🔄 Auto-Execute ao Teleportar", Config.AutoExecute, function(v)
	Config.AutoExecute = v
end)
addButton(TPPage, "🌈 TROCAR TEMA DE CORES DA UI (" .. CurrentTheme.Name .. ")", CurrentTheme.Primary, function(btn)
	Config.ThemeIndex = (Config.ThemeIndex % #Themes) + 1
	CurrentTheme = Themes[Config.ThemeIndex]
	updateThemeGradients()
	Sub.TextColor3 = CurrentTheme.Accent
	ProfStroke.Color = CurrentTheme.Primary
	btn.Text = "🌈 TROCAR TEMA DE CORES DA UI (" .. CurrentTheme.Name .. ")"
	btn.BackgroundColor3 = CurrentTheme.Primary
	saveConfig()
	notify("Tema Alterado!", "Novo tema: " .. CurrentTheme.Name, CurrentTheme.Primary)
end)

addSection(TPPage, "🚀 UTILIDADES & OTIMIZAÇÃO")
local fpsApplied = false
addButton(TPPage, "🚀 ULTRA FPS BOOST (TIRAR 100% DO LAG)", Color3.fromRGB(0, 165, 110), function(btn)
	if fpsApplied then return end
	fpsApplied = true
	Lighting.GlobalShadows = false
	pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
	for _, v in ipairs(Lighting:GetChildren()) do
		if v:IsA("PostEffect") then v.Enabled = false end
	end
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj:IsA("BasePart") then
			obj.CastShadow = false
			obj.Reflectance = 0
		elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") then
			obj.Enabled = false
		end
	end
	btn.Text = "✅ ULTRA FPS BOOST ATIVADO!"
	btn.BackgroundColor3 = Color3.fromRGB(45, 45, 65)
	notify("FPS Boost", "🚀 Jogo otimizado no máximo!", Color3.fromRGB(45, 235, 115))
end)

addButton(TPPage, "📍 PEGAR FERRAMENTA CLICK-TP", Color3.fromRGB(0, 145, 225), function()
	local tool = Instance.new("Tool")
	tool.RequiresHandle = false
	tool.Name = "⚡ Click TP"
	tool.Activated:Connect(function()
		local r = getRoot(LocalPlayer.Character)
		if r and Mouse.Hit then r.CFrame = CFrame.new(Mouse.Hit.Position + Vector3.new(0, 3, 0)) end
	end)
	tool.Parent = LocalPlayer:WaitForChild("Backpack")
	notify("Click-TP", "📍 Ferramenta adicionada na mochila!", Color3.fromRGB(0, 215, 255))
end)

addButton(TPPage, "🔄 REENTRAR NO SERVIDOR (REJOIN)", Color3.fromRGB(115, 55, 220), function()
	saveConfig()
	notify("Reentrando...", "🔄 Teleportando para o servidor!", Color3.fromRGB(160, 90, 255))
	task.wait(0.5)
	TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
end)

addSection(TPPage, "👤 TELEPORTE & ESPIAR JOGADORES")
local ListFrame = Instance.new("Frame")
ListFrame.Size = UDim2.new(1, -4, 0, 0)
ListFrame.AutomaticSize = Enum.AutomaticSize.Y
ListFrame.BackgroundTransparency = 1
ListFrame.Parent = TPPage
local ListLayout = Instance.new("UIListLayout", ListFrame)
ListLayout.Padding = UDim.new(0, 5)

local spectating = nil
local function stopSpectate()
	spectating = nil
	local h = getHum(LocalPlayer.Character)
	if h then getCamera().CameraSubject = h end
end

local refreshList
refreshList = function()
	for _, c in ipairs(ListFrame:GetChildren()) do
		if c:IsA("Frame") then c:Destroy() end
	end
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local Row = Instance.new("Frame")
			Row.Size = UDim2.new(1, 0, 0, 36)
			Row.BackgroundColor3 = Color3.fromRGB(22, 22, 35)
			Row.Parent = ListFrame
			Instance.new("UICorner", Row).CornerRadius = UDim.new(0, 8)

			local N = newLabel(Row, "👤 " .. plr.DisplayName, UDim2.new(0.5, -8, 1, 0), UDim2.new(0, 10, 0, 0))
			N.TextTruncate = Enum.TextTruncate.AtEnd

			local Go = Instance.new("TextButton")
			Go.Size = UDim2.new(0.22, -4, 0, 26)
			Go.Position = UDim2.new(0.52, 0, 0.5, -13)
			Go.BackgroundColor3 = ON_COLOR
			Go.Text = "📍 TP"
			Go.TextColor3 = Color3.fromRGB(255, 255, 255)
			Go.Font = Enum.Font.GothamBlack
			Go.TextSize = 10
			Go.Parent = Row
			Instance.new("UICorner", Go).CornerRadius = UDim.new(0, 6)
			Go.MouseButton1Click:Connect(function()
				local mine, theirs = getRoot(LocalPlayer.Character), getRoot(plr.Character)
				if mine and theirs then
					mine.CFrame = theirs.CFrame * CFrame.new(0, 0, 3)
					notify("Teleporte", "⚡ Foi até " .. plr.DisplayName, Color3.fromRGB(0, 215, 255))
				end
			end)

			local Spec = Instance.new("TextButton")
			Spec.Size = UDim2.new(0.24, -4, 0, 26)
			Spec.Position = UDim2.new(0.75, 0, 0.5, -13)
			Spec.BackgroundColor3 = (spectating == plr) and Color3.fromRGB(0, 180, 255) or Color3.fromRGB(38, 38, 58)
			Spec.Text = (spectating == plr) and "👁️ ON" or "👁️ VER"
			Spec.TextColor3 = Color3.fromRGB(255, 255, 255)
			Spec.Font = Enum.Font.GothamBlack
			Spec.TextSize = 10
			Spec.Parent = Row
			Instance.new("UICorner", Spec).CornerRadius = UDim.new(0, 6)
			Spec.MouseButton1Click:Connect(function()
				if spectating == plr then
					stopSpectate()
				else
					local h = getHum(plr.Character)
					if h then
						spectating = plr
						getCamera().CameraSubject = h
						notify("Espiando", "👁️ Vendo " .. plr.DisplayName, Color3.fromRGB(0, 215, 255))
					end
				end
				refreshList()
			end)
		end
	end
end
refreshList()
connect(Players.PlayerAdded, function() task.wait(0.5) refreshList() end)
connect(Players.PlayerRemoving, function(plr)
	removeESP(plr)
	if spectating == plr then stopSpectate() end
	task.wait(0.1)
	refreshList()
end)

-- Anti-AFK
connect(LocalPlayer.Idled, function()
	pcall(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end)
end)

-- Pulo Infinito
connect(UserInputService.JumpRequest, function()
	if Config.InfJump then
		local h = getHum(LocalPlayer.Character)
		if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- ==================== ❌ FECHAR HUB ====================
local function Unload()
	running = false
	saveConfig()
	for _, c in ipairs(Connections) do pcall(function() c:Disconnect() end) end
	restoreHitboxes()
	stopFly()
	for plr in pairs(ESPObjects) do removeESP(plr) end
	local h = getHum(LocalPlayer.Character)
	if h then
		h.WalkSpeed = DefaultWalk
		h.JumpPower = DefaultJump
		getCamera().CameraSubject = h
	end
	Lighting.FogEnd, Lighting.FogStart = OrigFogEnd, OrigFogStart
	if ScreenGui then ScreenGui:Destroy() end
end
genv.ZayvennUnload = Unload

addButton(TPPage, "❌ FECHAR HUB (SALVAR E LIMPAR TUDO)", Color3.fromRGB(200, 35, 65), function()
	Unload()
end)

-- ==================== 🔄 LOOPS PRINCIPAIS ====================
connect(RunService.Stepped, function()
	if Config.Noclip and LocalPlayer.Character then
		for _, p in ipairs(LocalPlayer.Character:GetDescendants()) do
			if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
		end
	end
end)

local fpsCounter = 0
local lastFpsTime = os.clock()
connect(RunService.RenderStepped, function(dt)
	fpsCounter = fpsCounter + 1
	if os.clock() - lastFpsTime >= 0.5 then
		local fps = math.floor(fpsCounter / (os.clock() - lastFpsTime))
		FPSBadge.Text = "🚀 " .. tostring(fps) .. " FPS"
		fpsCounter = 0
		lastFpsTime = os.clock()
	end

	safe(updateMovement, dt)
	safe(updateAimbot)
	safe(updateHitbox)
	safe(updateESP)
end)

task.spawn(function()
	while running and ScreenGui.Parent do
		safe(updateChams)
		task.wait(0.5)
	end
end)

notify("Zayvenn Hub v11.0 PRO EDIT ✨", "📱 Pronto no Delta Executor!", CurrentTheme.Primary).new(0, 14)
local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Thickness = 2.2
MainStroke.Color = Color3.fromRGB(255, 255, 255)
local MainGrad = Instance.new("UIGradient", MainStroke)
MainGrad.Color = FloatGrad.Color

TweenService:Create(Main, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = MAIN_SIZE}):Play()

task.spawn(function()
	local rot = 0
	while running and ScreenGui.Parent do
		rot = (rot + 2) % 360
		MainGrad.Rotation = rot
		FloatGrad.Rotation = rot
		RunService.RenderStepped:Wait()
	end
end)

local function makeDraggable(frame)
	local dragging, dragInput, dragStart, startPos
	connect(frame.InputBegan, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragging = false end
			end)
		end
	end)
	connect(frame.InputChanged, function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)
	connect(UserInputService.InputChanged, function(input)
		if input == dragInput and dragging then
			local d = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end)
end
makeDraggable(Main)
makeDraggable(FloatBtn)

-- Cabeçalho
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 44)
TopBar.BackgroundColor3 = Color3.fromRGB(17, 17, 26)
TopBar.BorderSizePixel = 0
TopBar.Parent = Main
Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 14)

local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(0, 30, 0, 30)
Logo.Position = UDim2.new(0, 10, 0.5, -15)
Logo.BackgroundColor3 = Color3.fromRGB(235, 40, 90)
Logo.Text = "Z⚡"
Logo.TextColor3 = Color3.fromRGB(255, 255, 255)
Logo.Font = Enum.Font.GothamBlack
Logo.TextSize = 15
Logo.Parent = TopBar
Instance.new("UICorner", Logo).CornerRadius = UDim.new(0, 8)
local LogoGrad = Instance.new("UIGradient", Logo)
LogoGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 60, 110)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(140, 40, 255))
})

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0, 200, 0, 20)
Title.Position = UDim2.new(0, 48, 0, 6)
Title.BackgroundTransparency = 1
Title.Text = "ZAYVENN HUB"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local Sub = Instance.new("TextLabel")
Sub.Size = UDim2.new(0, 220, 0, 14)
Sub.Position = UDim2.new(0, 48, 0, 24)
Sub.BackgroundTransparency = 1
Sub.Text = "v10.0  •  ESP FIX EDITION"
Sub.TextColor3 = Color3.fromRGB(255, 80, 130)
Sub.Font = Enum.Font.GothamBold
Sub.TextSize = 9
Sub.TextXAlignment = Enum.TextXAlignment.Left
Sub.Parent = TopBar

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 28, 0, 28)
MinBtn.Position = UDim2.new(1, -36, 0.5, -14)
MinBtn.BackgroundColor3 = Color3.fromRGB(28, 28, 42)
MinBtn.Text = "—"
MinBtn.TextColor3 = Color3.fromRGB(255, 90, 130)
MinBtn.Font = Enum.Font.GothamBlack
MinBtn.TextSize = 13
MinBtn.Parent = TopBar
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 8)

connect(MinBtn.MouseButton1Click, function()
	local t = TweenService:Create(Main, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
	t:Play()
	t.Completed:Wait()
	Main.Visible = false
	FloatBtn.Visible = true
end)
connect(FloatBtn.MouseButton1Click, function()
	FloatBtn.Visible = false
	Main.Visible = true
	TweenService:Create(Main, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = MAIN_SIZE}):Play()
end)

-- ==================== ABAS ====================
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 122, 1, -56)
Sidebar.Position = UDim2.new(0, 8, 0, 50)
Sidebar.BackgroundColor3 = Color3.fromRGB(16, 16, 24)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 10)
local SL = Instance.new("UIListLayout", Sidebar)
SL.Padding = UDim.new(0, 6)
SL.HorizontalAlignment = Enum.HorizontalAlignment.Center
Instance.new("UIPadding", Sidebar).PaddingTop = UDim.new(0, 8)

local PageContainer = Instance.new("Frame")
PageContainer.Size = UDim2.new(1, -144, 1, -56)
PageContainer.Position = UDim2.new(0, 136, 0, 50)
PageContainer.BackgroundColor3 = Color3.fromRGB(16, 16, 24)
PageContainer.BorderSizePixel = 0
PageContainer.Parent = Main
Instance.new("UICorner", PageContainer).CornerRadius = UDim.new(0, 10)

local Pages, TabButtons = {}, {}
local ON_COLOR, OFF_COLOR = Color3.fromRGB(235, 45, 95), Color3.fromRGB(42, 42, 60)

local function createTab(name)
	local Btn = Instance.new("TextButton")
	Btn.Size = UDim2.new(1, -12, 0, 40)
	Btn.BackgroundColor3 = Color3.fromRGB(24, 24, 35)
	Btn.Text = name
	Btn.TextColor3 = Color3.fromRGB(165, 165, 190)
	Btn.Font = Enum.Font.GothamBold
	Btn.TextSize = 11
	Btn.Parent = Sidebar
	Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 8)

	local Page = Instance.new("ScrollingFrame")
	Page.Size = UDim2.new(1, -12, 1, -12)
	Page.Position = UDim2.new(0, 6, 0, 6)
	Page.BackgroundTransparency = 1
	Page.BorderSizePixel = 0
	Page.ScrollBarThickness = 3
	Page.ScrollBarImageColor3 = ON_COLOR
	Page.CanvasSize = UDim2.new(0, 0, 0, 0)
	Page.AutomaticCanvasSize = Enum.AutomaticSize.Y
	Page.Visible = false
	Page.Parent = PageContainer
	local L = Instance.new("UIListLayout", Page)
	L.Padding = UDim.new(0, 6)

	table.insert(Pages, Page)
	table.insert(TabButtons, Btn)

	connect(Btn.MouseButton1Click, function()
		for i, p in ipairs(Pages) do
			p.Visible = false
			TweenService:Create(TabButtons[i], TweenInfo.new(0.25), {BackgroundColor3 = Color3.fromRGB(24, 24, 35), TextColor3 = Color3.fromRGB(165, 165, 190)}):Play()
		end
		Page.Visible = true
		Page.Position = UDim2.new(0, 6, 0, 18)
		TweenService:Create(Page, TweenInfo.new(0.25, Enum.EasingStyle.Quad), {Position = UDim2.new(0, 6, 0, 6)}):Play()
		TweenService:Create(Btn, TweenInfo.new(0.25), {BackgroundColor3 = ON_COLOR, TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
	end)
	return Page
end

local EspPage    = createTab("👁️ ESP & Cores")
local AimbotPage = createTab("🎯 Aimbot")
local PlayerPage = createTab("🏃 Players")
local TPPage     = createTab("👤 TP & Extras")
Pages[1].Visible = true
TabButtons[1].BackgroundColor3 = ON_COLOR
TabButtons[1].TextColor3 = Color3.fromRGB(255, 255, 255)

-- ==================== COMPONENTES ====================
local function newCard(page, h)
	local Card = Instance.new("Frame")
	Card.Size = UDim2.new(1, -4, 0, h)
	Card.BackgroundColor3 = Color3.fromRGB(23, 23, 34)
	Card.Parent = page
	Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 8)
	return Card
end

local function newLabel(parent, text, size, pos, ts)
	local L = Instance.new("TextLabel")
	L.Size = size
	L.Position = pos
	L.BackgroundTransparency = 1
	L.Text = text
	L.TextColor3 = Color3.fromRGB(235, 235, 245)
	L.Font = Enum.Font.GothamBold
	L.TextSize = ts or 11
	L.TextXAlignment = Enum.TextXAlignment.Left
	L.Parent = parent
	return L
end

local function addSwitch(page, text, default, callback)
	local Card = newCard(page, 40)
	local CS = Instance.new("UIStroke", Card)
	CS.Color = Color3.fromRGB(40, 40, 58)
	CS.Thickness = 1
	newLabel(Card, text, UDim2.new(1, -65, 1, 0), UDim2.new(0, 12, 0, 0))

	local Bg = Instance.new("TextButton")
	Bg.Size = UDim2.new(0, 44, 0, 22)
	Bg.Position = UDim2.new(1, -52, 0.5, -11)
	Bg.BackgroundColor3 = default and ON_COLOR or OFF_COLOR
	Bg.Text = ""
	Bg.Parent = Card
	Instance.new("UICorner", Bg).CornerRadius = UDim.new(1, 0)

	local Knob = Instance.new("Frame")
	Knob.Size = UDim2.new(0, 16, 0, 16)
	Knob.Position = default and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
	Knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Knob.Parent = Bg
	Instance.new("UICorner", Knob).CornerRadius = UDim.new(1, 0)

	local state = default
	connect(Bg.MouseButton1Click, function()
		state = not state
		TweenService:Create(CS, TweenInfo.new(0.2), {Color = state and ON_COLOR or Color3.fromRGB(40, 40, 58)}):Play()
		TweenService:Create(Bg, TweenInfo.new(0.25), {BackgroundColor3 = state and ON_COLOR or OFF_COLOR}):Play()
		TweenService:Create(Knob, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
			Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
		}):Play()
		notify(text, state and "Ativado!" or "Desativado!", state and Color3.fromRGB(45, 235, 115) or Color3.fromRGB(255, 70, 90))
		safe(callback, state)
	end)
end

local function addDualSelector(page, label, t1, t2, callback)
	local Card = newCard(page, 58)
	newLabel(Card, label, UDim2.new(1, -16, 0, 20), UDim2.new(0, 10, 0, 4), 10).TextColor3 = Color3.fromRGB(190, 190, 215)

	local function mk(text, x, active)
		local B = Instance.new("TextButton")
		B.Size = UDim2.new(0.46, 0, 0, 26)
		B.Position = UDim2.new(x, 0, 0, 26)
		B.BackgroundColor3 = active and ON_COLOR or Color3.fromRGB(36, 36, 52)
		B.Text = text
		B.TextColor3 = active and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(170, 170, 195)
		B.Font = Enum.Font.GothamBold
		B.TextSize = 10
		B.Parent = Card
		Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
		return B
	end
	local B1, B2 = mk(t1, 0.03, true), mk(t2, 0.51, false)

	local function select(sel)
		local on, off = (sel == 1) and B1 or B2, (sel == 1) and B2 or B1
		TweenService:Create(on, TweenInfo.new(0.2), {BackgroundColor3 = ON_COLOR, TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
		TweenService:Create(off, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(36, 36, 52), TextColor3 = Color3.fromRGB(170, 170, 195)}):Play()
		safe(callback, sel)
	end
	connect(B1.MouseButton1Click, function() select(1) end)
	connect(B2.MouseButton1Click, function() select(2) end)
end

local function addNumberInput(page, label, default, callback)
	local Card = newCard(page, 38)
	newLabel(Card, label, UDim2.new(0.65, 0, 1, 0), UDim2.new(0, 12, 0, 0))
	local Box = Instance.new("TextBox")
	Box.Size = UDim2.new(0, 64, 0, 24)
	Box.Position = UDim2.new(1, -72, 0.5, -12)
	Box.BackgroundColor3 = Color3.fromRGB(14, 14, 20)
	Box.Text = tostring(default)
	Box.TextColor3 = Color3.fromRGB(255, 80, 130)
	Box.Font = Enum.Font.GothamBlack
	Box.TextSize = 12
	Box.ClearTextOnFocus = false
	Box.Parent = Card
	Instance.new("UICorner", Box).CornerRadius = UDim.new(0, 6)
	local S = Instance.new("UIStroke", Box)
	S.Color = ON_COLOR
	S.Thickness = 1
	local last = default
	connect(Box.FocusLost, function()
		local n = tonumber(Box.Text)
		if n then last = n safe(callback, n) else Box.Text = tostring(last) end
	end)
end

local function addColorPicker(page, label, callback)
	local Card = newCard(page, 58)
	newLabel(Card, label, UDim2.new(1, -16, 0, 20), UDim2.new(0, 10, 0, 4), 10).TextColor3 = Color3.fromRGB(200, 200, 225)
	local Colors = {
		Color3.fromRGB(255, 45, 85), Color3.fromRGB(170, 50, 255), Color3.fromRGB(0, 220, 255),
		Color3.fromRGB(40, 235, 100), Color3.fromRGB(255, 215, 0), Color3.fromRGB(255, 255, 255)
	}
	local strokes = {}
	for i, col in ipairs(Colors) do
		local B = Instance.new("TextButton")
		B.Size = UDim2.new(0, 30, 0, 24)
		B.Position = UDim2.new(0, 10 + (i - 1) * 41, 0, 27)
		B.BackgroundColor3 = col
		B.Text = ""
		B.Parent = Card
		Instance.new("UICorner", B).CornerRadius = UDim.new(0, 6)
		local s = Instance.new("UIStroke", B)
		s.Color = Color3.fromRGB(255, 255, 255)
		s.Thickness = (i == 1) and 2.2 or 0
		strokes[i] = s
		connect(B.MouseButton1Click, function()
			for _, st in ipairs(strokes) do st.Thickness = 0 end
			s.Thickness = 2.2
			safe(callback, col)
		end)
	end
end

local function addButton(page, text, color, callback)
	local B = Instance.new("TextButton")
	B.Size = UDim2.new(1, -4, 0, 38)
	B.BackgroundColor3 = color
	B.Text = text
	B.TextColor3 = Color3.fromRGB(255, 255, 255)
	B.Font = Enum.Font.GothamBlack
	B.TextSize = 11
	B.Parent = page
	Instance.new("UICorner", B).CornerRadius = UDim.new(0, 8)
	connect(B.MouseButton1Click, function() safe(callback, B) end)
	return B
end

-- ==================== HITBOX (com restauração correta) ====================
local HitboxOrig = {}
local function restoreHitboxes()
	for part, d in pairs(HitboxOrig) do
		if part and part.Parent then
			pcall(function()
				part.Size = d.Size
				part.Transparency = d.Transparency
				part.Color = d.Color
				part.Material = d.Material
				part.CanCollide = d.CanCollide
				part.Massless = d.Massless
			end)
		end
	end
	table.clear(HitboxOrig)
end

local function getTargetPart(char)
	if not char then return nil end
	if Config.TargetPart == "Head" then
		return char:FindFirstChild("Head") or getRoot(char)
	end
	return getRoot(char)
end

local function updateHitbox()
	if not Config.Hitbox then return end
	for _, plr in ipairs(Players:GetPlayers()) do
		if isEnemy(plr) and plr.Character then
			local hum = getHum(plr.Character)
			local part = getTargetPart(plr.Character)
			if part and part:IsA("BasePart") and (not hum or hum.Health > 0) then
				if not HitboxOrig[part] then
					HitboxOrig[part] = {
						Size = part.Size, Transparency = part.Transparency, Color = part.Color,
						Material = part.Material, CanCollide = part.CanCollide, Massless = part.Massless
					}
				end
				part.Size = Vector3.new(Config.HitboxSize, Config.HitboxSize, Config.HitboxSize)
				part.Transparency = 0.6
				part.Color = Config.ESPColor
				part.Material = Enum.Material.Neon
				part.CanCollide = false
				part.Massless = true
			end
		end
	end
end

-- ==================== ESP (objetos reutilizados) ====================
local ESPObjects = {}

local function createESP(plr)
	local o = {}
	o.Box = Instance.new("Frame")
	o.Box.BackgroundTransparency = 1
	o.Box.BorderSizePixel = 0
	o.Box.Visible = false
	o.Box.Parent = ESPFolder
	o.BoxStroke = Instance.new("UIStroke", o.Box)
	o.BoxStroke.Thickness = 1.6

	o.HpBg = Instance.new("Frame")
	o.HpBg.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
	o.HpBg.BorderSizePixel = 0
	o.HpBg.Visible = false
	o.HpBg.Parent = ESPFolder
	o.HpFill = Instance.new("Frame")
	o.HpFill.BorderSizePixel = 0
	o.HpFill.Parent = o.HpBg

	o.Label = Instance.new("TextLabel")
	o.Label.AnchorPoint = Vector2.new(0.5, 1)
	o.Label.Size = UDim2.new(0, 180, 0, 14)
	o.Label.BackgroundTransparency = 1
	o.Label.TextStrokeTransparency = 0
	o.Label.Font = Enum.Font.GothamBlack
	o.Label.TextSize = 10
	o.Label.Visible = false
	o.Label.Parent = ESPFolder

	o.Line = Instance.new("Frame")
	o.Line.AnchorPoint = Vector2.new(0.5, 0.5)
	o.Line.BorderSizePixel = 0
	o.Line.Visible = false
	o.Line.Parent = ESPFolder

	ESPObjects[plr] = o
	return o
end

local function hideESP(o)
	o.Box.Visible = false
	o.HpBg.Visible = false
	o.Label.Visible = false
	o.Line.Visible = false
end

local function removeESP(plr)
	local o = ESPObjects[plr]
	if o then
		for _, k in ipairs({"Box", "HpBg", "Label", "Line", "Highlight"}) do
			if o[k] then pcall(function() o[k]:Destroy() end) end
		end
		ESPObjects[plr] = nil
	end
end

local function updateESP()
	local cam = getCamera()
	if not cam then return end
	local vp = cam.ViewportSize
	local bottomCenter = Vector2.new(vp.X / 2, vp.Y)
	local myRoot = getRoot(LocalPlayer.Character)
	local anyOn = Config.ESPBox or Config.ESPTrace or Config.ESPHealth or Config.ESPDistance

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local o = ESPObjects[plr] or createESP(plr)
			local drawn = false

			if anyOn then
				local char = plr.Character
				local root = getRoot(char)
				local hum = getHum(char)
				if root and isEnemy(plr) and (not hum or hum.Health > 0) then
					local dist = myRoot and (myRoot.Position - root.Position).Magnitude or 0
					if dist <= Config.ESPMaxDist then
						local rp = cam:WorldToViewportPoint(root.Position)
						if rp.Z > 0 then
							local top = cam:WorldToViewportPoint(root.Position + Vector3.new(0, 2.9, 0))
							local bot = cam:WorldToViewportPoint(root.Position - Vector3.new(0, 3.1, 0))
							local h = math.max(math.abs(bot.Y - top.Y), 8)
							local w = h * 0.55
							local x, y = rp.X - w / 2, top.Y
							drawn = true

							-- Box
							o.Box.Visible = Config.ESPBox
							if Config.ESPBox then
								o.Box.Position = UDim2.fromOffset(x, y)
								o.Box.Size = UDim2.fromOffset(w, h)
								o.BoxStroke.Color = Config.ESPColor
							end

							-- Barra de vida
							local showHp = Config.ESPHealth and hum ~= nil
							o.HpBg.Visible = showHp
							if showHp then
								local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
								o.HpBg.Position = UDim2.fromOffset(x - 6, y)
								o.HpBg.Size = UDim2.fromOffset(3, h)
								o.HpFill.Size = UDim2.new(1, 0, pct, 0)
								o.HpFill.Position = UDim2.new(0, 0, 1 - pct, 0)
								o.HpFill.BackgroundColor3 = Color3.fromHSV(pct * 0.33, 1, 1)
							end

							-- Texto (nome / distância / HP)
							local showText = Config.ESPDistance or showHp
							o.Label.Visible = showText
							if showText then
								local txt = plr.DisplayName
								if Config.ESPDistance then txt = txt .. string.format(" [%dm]", math.floor(dist)) end
								if showHp then txt = txt .. string.format(" | %d HP", math.floor(hum.Health)) end
								o.Label.Text = txt
								o.Label.TextColor3 = Config.ESPColor
								o.Label.Position = UDim2.fromOffset(rp.X, y - 2)
							end

							-- Trace
							o.Line.Visible = Config.ESPTrace
							if Config.ESPTrace then
								local e = Vector2.new(rp.X, bot.Y)
								local d = bottomCenter - e
								o.Line.Size = UDim2.fromOffset(d.Magnitude, 1.5)
								o.Line.Position = UDim2.fromOffset((bottomCenter.X + e.X) / 2, (bottomCenter.Y + e.Y) / 2)
								o.Line.Rotation = math.deg(math.atan2(-d.Y, -d.X))
								o.Line.BackgroundColor3 = Config.ESPColor
							end
						end
					end
				end
			end

			if not drawn then hideESP(o) end
		end
	end
end

-- Chams (Highlight) – método mais compatível
local function updateChams()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local o = ESPObjects[plr] or createESP(plr)
			local char = plr.Character
			if Config.ESPChams and char and isEnemy(plr) then
				if not o.Highlight or o.Highlight.Parent ~= char then
					if o.Highlight then o.Highlight:Destroy() end
					local hl = Instance.new("Highlight")
					hl.Name = "ZayvennCham"
					hl.FillTransparency = 0.5
					hl.OutlineTransparency = 0
					hl.OutlineColor = Color3.fromRGB(255, 255, 255)
					hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					hl.Adornee = char
					hl.Parent = char
					o.Highlight = hl
				end
				o.Highlight.FillColor = Config.ESPColor
			elseif o.Highlight then
				o.Highlight:Destroy()
				o.Highlight = nil
			end
		end
	end
end

-- ==================== AIMBOT ====================
local function isVisible(part, char)
	if not Config.WallCheck then return true end
	local cam = getCamera()
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {LocalPlayer.Character}
	local res = Workspace:Raycast(cam.CFrame.Position, part.Position - cam.CFrame.Position, params)
	return res == nil or res.Instance:IsDescendantOf(char)
end

local function getClosestTarget()
	local cam = getCamera()
	local center = cam.ViewportSize / 2
	local best, shortest = nil, Config.FOVSize
	for _, plr in ipairs(Players:GetPlayers()) do
		if isEnemy(plr) and plr.Character then
			local hum = getHum(plr.Character)
			local part = getTargetPart(plr.Character)
			if part and (not hum or hum.Health > 0) then
				local p, on = cam:WorldToViewportPoint(part.Position)
				if on then
					local d = (Vector2.new(p.X, p.Y) - center).Magnitude
					if d < shortest and isVisible(part, plr.Character) then
						shortest, best = d, part
					end
				end
			end
		end
	end
	return best
end

local function updateAimbot()
	if not Config.Aimbot then return end
	local cam = getCamera()
	local t = getClosestTarget()
	if t then
		local goal = CFrame.new(cam.CFrame.Position, t.Position)
		cam.CFrame = cam.CFrame:Lerp(goal, math.clamp(Config.AimSmooth, 0.05, 1))
	end
end

-- ==================== MOVIMENTO ====================
local flyBV
local function stopFly()
	if flyBV then flyBV:Destroy() flyBV = nil end
end

local function updateMovement(dt)
	local cam = getCamera()
	local char = LocalPlayer.Character
	local hum, root = getHum(char), getRoot(char)
	if not hum then return end

	if Config.Speed then
		if Config.SpeedMode == "Normal" then
			hum.WalkSpeed = Config.SpeedVal
		elseif root and hum.MoveDirection.Magnitude > 0 then
			root.CFrame = root.CFrame + hum.MoveDirection * (Config.SpeedVal * dt)
		end
	end

	if Config.Jump then
		hum.UseJumpPower = true
		hum.JumpPower = Config.JumpVal
	end

	if Config.AntiVoid and root and root.Position.Y < Workspace.FallenPartsDestroyHeight + 25 then
		root.AssemblyLinearVelocity = Vector3.new(0, 110, 0)
	end

	if Config.NoFog then
		Lighting.FogEnd, Lighting.FogStart = 100000, 100000
		for _, v in ipairs(Lighting:GetChildren()) do
			if v:IsA("Atmosphere") then v.Density = 0 end
		end
	end

	if Config.CameraFOV ~= 70 then cam.FieldOfView = Config.CameraFOV end

	-- Fly pelo joystick do Roblox
	if Config.Fly and root then
		if not flyBV or flyBV.Parent ~= root then
			stopFly()
			flyBV = Instance.new("BodyVelocity")
			flyBV.MaxForce = Vector3.new(9e9, 9e9, 9e9)
			flyBV.Velocity = Vector3.zero
			flyBV.Parent = root
		end
		local mv = cam.CFrame:VectorToObjectSpace(hum.MoveDirection)
		local dir = cam.CFrame.LookVector * (-mv.Z) + cam.CFrame.RightVector * mv.X
		flyBV.Velocity = (dir.Magnitude > 0.05) and dir.Unit * Config.FlySpeed or Vector3.zero
	end
end

-- ==================== ABA ESP ====================
addSwitch(EspPage, "📦 ESP Box 2D", false, function(v) Config.ESPBox = v end)
addSwitch(EspPage, "📏 ESP Trace (Linhas)", false, function(v) Config.ESPTrace = v end)
addSwitch(EspPage, "❤️ ESP Vida (Barra + HP)", false, function(v) Config.ESPHealth = v end)
addSwitch(EspPage, "📍 ESP Nome + Distância", false, function(v) Config.ESPDistance = v end)
addSwitch(EspPage, "✨ ESP Chams (Brilho)", false, function(v) Config.ESPChams = v end)
addSwitch(EspPage, "🛡️ Ignorar Meu Time", false, function(v)
	Config.TeamCheck = v
	restoreHitboxes()
end)
addNumberInput(EspPage, "📐 Distância Máx. ESP", Config.ESPMaxDist, function(n)
	Config.ESPMaxDist = math.clamp(n, 50, 20000)
end)
addColorPicker(EspPage, "🎨 COR DA ESP, FOV E HITBOX:", function(c)
	Config.ESPColor = c
	FOVStroke.Color = c
end)

-- ==================== ABA AIMBOT ====================
addSwitch(AimbotPage, "🎯 Ativar Aimbot", false, function(v) Config.Aimbot = v end)
addSwitch(AimbotPage, "⭕ Mostrar Círculo FOV", false, function(v)
	Config.ShowFOV = v
	FOVCircle.Visible = v
end)
addNumberInput(AimbotPage, "🔍 Tamanho do FOV", Config.FOVSize, function(n)
	Config.FOVSize = math.clamp(n, 20, 600)
	FOVCircle.Size = UDim2.new(0, Config.FOVSize * 2, 0, Config.FOVSize * 2)
end)
addNumberInput(AimbotPage, "🧈 Suavidade (0.05 a 1)", Config.AimSmooth, function(n)
	Config.AimSmooth = math.clamp(n, 0.05, 1)
end)
addSwitch(AimbotPage, "🧱 WallCheck (só visíveis)", false, function(v) Config.WallCheck = v end)
addDualSelector(AimbotPage, "ALVO (AIMBOT E HITBOX):", "🎯 CABEÇA", "🛡️ CORPO", function(sel)
	restoreHitboxes()
	Config.TargetPart = (sel == 1) and "Head" or "HumanoidRootPart"
end)
addSwitch(AimbotPage, "💀 Hitbox Expander", false, function(v)
	Config.Hitbox = v
	if not v then restoreHitboxes() end
end)
addNumberInput(AimbotPage, "📏 Tamanho da Hitbox", Config.HitboxSize, function(n)
	Config.HitboxSize = math.clamp(n, 2, 100)
end)

-- ==================== ABA PLAYERS ====================
addSwitch(PlayerPage, "🕊️ Fly (Joystick)", false, function(v)
	Config.Fly = v
	if not v then stopFly() end
end)
addNumberInput(PlayerPage, "💨 Velocidade do Fly", Config.FlySpeed, function(n)
	Config.FlySpeed = math.clamp(n, 5, 300)
end)
addSwitch(PlayerPage, "⚡ Ativar Speed", false, function(v)
	Config.Speed = v
	local h = getHum(LocalPlayer.Character)
	if h and not v then h.WalkSpeed = DefaultWalk end
end)
addDualSelector(PlayerPage, "MODO DO SPEED:", "⚡ NORMAL", "🔥 CFRAME", function(sel)
	Config.SpeedMode = (sel == 1) and "Normal" or "CFrame"
	local h = getHum(LocalPlayer.Character)
	if h and sel == 2 then h.WalkSpeed = DefaultWalk end
end)
addNumberInput(PlayerPage, "🔢 Valor do Speed", Config.SpeedVal, function(n) Config.SpeedVal = n end)
addSwitch(PlayerPage, "🚀 Ativar Jump Power", false, function(v)
	Config.Jump = v
	local h = getHum(LocalPlayer.Character)
	if h and not v then h.JumpPower = DefaultJump end
end)
addNumberInput(PlayerPage, "🔢 Valor do Jump", Config.JumpVal, function(n) Config.JumpVal = n end)
addSwitch(PlayerPage, "🦘 Pulo Infinito", false, function(v) Config.InfJump = v end)
addSwitch(PlayerPage, "🧱 Noclip", false, function(v) Config.Noclip = v end)
addSwitch(PlayerPage, "🛡️ Anti-Void", false, function(v) Config.AntiVoid = v end)
addSwitch(PlayerPage, "🌫️ No Fog", false, function(v)
	Config.NoFog = v
	if not v then Lighting.FogEnd, Lighting.FogStart = OrigFogEnd, OrigFogStart end
end)
addNumberInput(PlayerPage, "🔭 FOV da Câmera", Config.CameraFOV, function(n)
	Config.CameraFOV = math.clamp(n, 30, 120)
	getCamera().FieldOfView = Config.CameraFOV
end)

-- ==================== ABA TP & EXTRAS ====================
local fpsApplied = false
addButton(TPPage, "🚀 FPS BOOST (TIRAR LAG)", Color3.fromRGB(0, 160, 105), function(btn)
	if fpsApplied then return end
	fpsApplied = true
	Lighting.GlobalShadows = false
	pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
	for _, v in ipairs(Lighting:GetChildren()) do
		if v:IsA("PostEffect") then v.Enabled = false end
	end
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj:IsA("BasePart") then
			obj.CastShadow = false
			obj.Reflectance = 0
		elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") then
			obj.Enabled = false
		end
	end
	btn.Text = "✅ FPS BOOST APLICADO"
	btn.BackgroundColor3 = Color3.fromRGB(45, 45, 65)
	notify("FPS Boost", "Sombras e efeitos desativados!", Color3.fromRGB(45, 235, 115))
end)

addButton(TPPage, "📍 PEGAR FERRAMENTA CLICK-TP", Color3.fromRGB(0, 150, 220), function()
	local mouse = LocalPlayer:GetMouse()
	local tool = Instance.new("Tool")
	tool.RequiresHandle = false
	tool.Name = "Click TP"
	tool.Activated:Connect(function()
		local r = getRoot(LocalPlayer.Character)
		if r and mouse.Hit then r.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0)) end
	end)
	tool.Parent = LocalPlayer:WaitForChild("Backpack")
	notify("Click-TP", "Ferramenta no inventário!", Color3.fromRGB(0, 210, 255))
end)

local TPLabel = newLabel(TPPage, "👤 JOGADORES (TP / VER):", UDim2.new(1, -4, 0, 20), UDim2.new(0, 0, 0, 0), 10)
local ListFrame = Instance.new("Frame")
ListFrame.Size = UDim2.new(1, -4, 0, 0)
ListFrame.AutomaticSize = Enum.AutomaticSize.Y
ListFrame.BackgroundTransparency = 1
ListFrame.Parent = TPPage
local ListLayout = Instance.new("UIListLayout", ListFrame)
ListLayout.Padding = UDim.new(0, 5)

local spectating = nil
local function stopSpectate()
	spectating = nil
	local h = getHum(LocalPlayer.Character)
	if h then getCamera().CameraSubject = h end
end

local refreshList
refreshList = function()
	for _, c in ipairs(ListFrame:GetChildren()) do
		if c:IsA("Frame") then c:Destroy() end
	end
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local Row = Instance.new("Frame")
			Row.Size = UDim2.new(1, 0, 0, 36)
			Row.BackgroundColor3 = Color3.fromRGB(23, 23, 34)
			Row.Parent = ListFrame
			Instance.new("UICorner", Row).CornerRadius = UDim.new(0, 8)

			local N = newLabel(Row, "👤 " .. plr.DisplayName, UDim2.new(0.5, -8, 1, 0), UDim2.new(0, 10, 0, 0))
			N.TextTruncate = Enum.TextTruncate.AtEnd

			local Go = Instance.new("TextButton")
			Go.Size = UDim2.new(0.22, -4, 0, 26)
			Go.Position = UDim2.new(0.52, 0, 0.5, -13)
			Go.BackgroundColor3 = ON_COLOR
			Go.Text = "📍 TP"
			Go.TextColor3 = Color3.fromRGB(255, 255, 255)
			Go.Font = Enum.Font.GothamBlack
			Go.TextSize = 10
			Go.Parent = Row
			Instance.new("UICorner", Go).CornerRadius = UDim.new(0, 6)
			Go.MouseButton1Click:Connect(function()
				local mine, theirs = getRoot(LocalPlayer.Character), getRoot(plr.Character)
				if mine and theirs then
					mine.CFrame = theirs.CFrame * CFrame.new(0, 0, 3)
					notify("Teleporte", "Foi até " .. plr.DisplayName, Color3.fromRGB(0, 210, 255))
				end
			end)

			local Spec = Instance.new("TextButton")
			Spec.Size = UDim2.new(0.24, -4, 0, 26)
			Spec.Position = UDim2.new(0.75, 0, 0.5, -13)
			Spec.BackgroundColor3 = (spectating == plr) and Color3.fromRGB(0, 180, 255) or Color3.fromRGB(40, 40, 58)
			Spec.Text = (spectating == plr) and "👁️ ON" or "👁️ VER"
			Spec.TextColor3 = Color3.fromRGB(255, 255, 255)
			Spec.Font = Enum.Font.GothamBlack
			Spec.TextSize = 10
			Spec.Parent = Row
			Instance.new("UICorner", Spec).CornerRadius = UDim.new(0, 6)
			Spec.MouseButton1Click:Connect(function()
				if spectating == plr then
					stopSpectate()
				else
					local h = getHum(plr.Character)
					if h then
						spectating = plr
						getCamera().CameraSubject = h
						notify("Espiando", plr.DisplayName, Color3.fromRGB(0, 210, 255))
					end
				end
				refreshList()
			end)
		end
	end
end
refreshList()

connect(Players.PlayerAdded, function() task.wait(0.5) refreshList() end)
connect(Players.PlayerRemoving, function(plr)
	removeESP(plr)
	if spectating == plr then stopSpectate() end
	task.wait(0.1)
	refreshList()
end)

-- Anti-AFK
connect(LocalPlayer.Idled, function()
	pcall(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end)
end)

-- Pulo infinito
connect(UserInputService.JumpRequest, function()
	if Config.InfJump then
		local h = getHum(LocalPlayer.Character)
		if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- ==================== FECHAR HUB ====================
local function Unload()
	running = false
	for _, c in ipairs(Connections) do pcall(function() c:Disconnect() end) end
	restoreHitboxes()
	stopFly()
	for plr in pairs(ESPObjects) do removeESP(plr) end
	local h = getHum(LocalPlayer.Character)
	if h then
		h.WalkSpeed = DefaultWalk
		h.JumpPower = DefaultJump
		getCamera().CameraSubject = h
	end
	Lighting.FogEnd, Lighting.FogStart = OrigFogEnd, OrigFogStart
	if ScreenGui then ScreenGui:Destroy() end
end
genv.ZayvennUnload = Unload

addButton(TPPage, "❌ FECHAR HUB (LIMPAR TUDO)", Color3.fromRGB(180, 35, 55), function()
	Unload()
end)

-- ==================== LOOPS ====================
connect(RunService.Stepped, function()
	if Config.Noclip and LocalPlayer.Character then
		for _, p in ipairs(LocalPlayer.Character:GetDescendants()) do
			if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
		end
	end
end)

connect(RunService.RenderStepped, function(dt)
	safe(updateMovement, dt)
	safe(updateAimbot)
	safe(updateHitbox)
	safe(updateESP)
end)

task.spawn(function()
	while running and ScreenGui.Parent do
		safe(updateChams)
		task.wait(0.5)
	end
end)

notify("Zayvenn Hub v10.0", "Carregado com sucesso!", Color3.fromRGB(0, 210, 255))
