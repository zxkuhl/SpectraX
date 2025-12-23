local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")
local TeleportService = game:GetService("TeleportService")
local VirtualUser = game:GetService("VirtualUser")
local LogService = game:GetService("LogService")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local Camera = workspace.CurrentCamera

if CoreGui:FindFirstChild("SpectraX_MINIMAL") then
    CoreGui.SpectraX_MINIMAL:Destroy()
end

local Theme = {
    Background = Color3.fromRGB(12, 12, 12),
    Element = Color3.fromRGB(20, 20, 20),
    Accent = Color3.fromRGB(150, 80, 255),
    Text = Color3.fromRGB(240, 240, 240),
    SubText = Color3.fromRGB(120, 120, 120),
    Red = Color3.fromRGB(255, 70, 70),
    Green = Color3.fromRGB(70, 255, 120)
}

local State = {
    Flying = false, FlySpeed = 20,
    Noclip = false, InfJump = false,
    CtrlTP = false, Fullbright = false,
    ESP = false, Spin = false,
    XRay = false, Tracers = false,
    Spectating = false, AntiAFK = false,
    NoFog = false
}

local TP_P = nil

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SpectraX_MINIMAL"
ScreenGui.Parent = CoreGui
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local NotifContainer = Instance.new("Frame")
NotifContainer.Parent = ScreenGui
NotifContainer.BackgroundTransparency = 1
NotifContainer.Position = UDim2.new(0.5, -100, 0.9, 0)
NotifContainer.Size = UDim2.new(0, 200, 0, 40)
NotifContainer.ZIndex = 200

local function Notify(text)
    local F = Instance.new("Frame")
    F.Parent = NotifContainer
    F.BackgroundColor3 = Theme.Element
    F.Size = UDim2.new(0, 0, 0, 30)
    F.Position = UDim2.new(0.5, 0, 0, 0)
    F.AnchorPoint = Vector2.new(0.5, 0)
    F.BorderSizePixel = 0
    local C = Instance.new("UICorner", F); C.CornerRadius = UDim.new(0, 6)
    local S = Instance.new("UIStroke", F); S.Color = Theme.Accent; S.Thickness = 1
    local L = Instance.new("TextLabel", F)
    L.BackgroundTransparency = 1; L.Size = UDim2.new(1, 0, 1, 0); L.Font = Enum.Font.GothamMedium
    L.Text = text; L.TextColor3 = Theme.Text; L.TextSize = 12; L.TextTransparency = 1
    TweenService:Create(F, TweenInfo.new(0.3), {Size = UDim2.new(0, 180, 0, 30)}):Play()
    wait(0.1)
    TweenService:Create(L, TweenInfo.new(0.2), {TextTransparency = 0}):Play()
    wait(2)
    TweenService:Create(L, TweenInfo.new(0.2), {TextTransparency = 1}):Play()
    local out = TweenService:Create(F, TweenInfo.new(0.3), {Size = UDim2.new(0, 0, 0, 30)})
    out:Play()
    out.Completed:Wait(); F:Destroy()
end

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Parent = ScreenGui
Main.BackgroundColor3 = Theme.Background
Main.Position = UDim2.new(0.5, -240, 0.5, -160)
Main.Size = UDim2.new(0, 480, 0, 320)
Main.BorderSizePixel = 0
local MainCorner = Instance.new("UICorner", Main); MainCorner.CornerRadius = UDim.new(0, 8)
local MainStroke = Instance.new("UIStroke", Main); MainStroke.Color = Theme.Element; MainStroke.Thickness = 1

local TopBar = Instance.new("Frame")
TopBar.Parent = Main; TopBar.BackgroundTransparency = 1; TopBar.Size = UDim2.new(1, 0, 0, 40)
local Title = Instance.new("TextLabel")
Title.Parent = TopBar; Title.BackgroundTransparency = 1; Title.Position = UDim2.new(0, 15, 0, 0); Title.Size = UDim2.new(0, 200, 1, 0)
Title.Font = Enum.Font.GothamBold; Title.Text = "SpectraX"; Title.TextColor3 = Theme.Text; Title.TextSize = 16; Title.TextXAlignment = Enum.TextXAlignment.Left

local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = TopBar; CloseBtn.BackgroundTransparency = 1; CloseBtn.Position = UDim2.new(1, -30, 0, 0); CloseBtn.Size = UDim2.new(0, 30, 1, 0)
CloseBtn.Font = Enum.Font.GothamMedium; CloseBtn.Text = "×"; CloseBtn.TextColor3 = Theme.SubText; CloseBtn.TextSize = 20
local MinBtn = Instance.new("TextButton")
MinBtn.Parent = TopBar; MinBtn.BackgroundTransparency = 1; MinBtn.Position = UDim2.new(1, -60, 0, 0); MinBtn.Size = UDim2.new(0, 30, 1, 0)
MinBtn.Font = Enum.Font.GothamMedium; MinBtn.Text = "−"; MinBtn.TextColor3 = Theme.SubText; MinBtn.TextSize = 20

local Sidebar = Instance.new("Frame")
Sidebar.Parent = Main; Sidebar.BackgroundTransparency = 1; Sidebar.Position = UDim2.new(0, 0, 0, 40); Sidebar.Size = UDim2.new(0, 120, 1, -40)
local SideList = Instance.new("UIListLayout", Sidebar); SideList.HorizontalAlignment = Enum.HorizontalAlignment.Center; SideList.SortOrder = Enum.SortOrder.LayoutOrder; SideList.Padding = UDim.new(0, 5)
local SidePad = Instance.new("UIPadding", Sidebar); SidePad.PaddingTop = UDim.new(0, 15)

local PageContainer = Instance.new("Frame")
PageContainer.Parent = Main; PageContainer.BackgroundTransparency = 1; PageContainer.Position = UDim2.new(0, 120, 0, 40); PageContainer.Size = UDim2.new(1, -120, 1, -40)

local function CreateTabBtn(text)
    local B = Instance.new("TextButton"); B.Parent = Sidebar; B.BackgroundColor3 = Theme.Background; B.Size = UDim2.new(0, 100, 0, 30)
    B.Font = Enum.Font.GothamMedium; B.Text = text; B.TextColor3 = Theme.SubText; B.TextSize = 13
    local C = Instance.new("UICorner", B); C.CornerRadius = UDim.new(0, 4)
    return B
end

local Tab1 = CreateTabBtn("Movement")
local Tab2 = CreateTabBtn("Visuals")
local Tab3 = CreateTabBtn("Players")
local Tab4 = CreateTabBtn("Stats")
local Tab5 = CreateTabBtn("Game")
local Tab6 = CreateTabBtn("Info")

local Page1 = Instance.new("Frame", PageContainer); Page1.Size = UDim2.new(1,0,1,0); Page1.BackgroundTransparency = 1
local Page2 = Instance.new("Frame", PageContainer); Page2.Size = UDim2.new(1,0,1,0); Page2.BackgroundTransparency = 1; Page2.Visible = false
local Page3 = Instance.new("Frame", PageContainer); Page3.Size = UDim2.new(1,0,1,0); Page3.BackgroundTransparency = 1; Page3.Visible = false
local Page4 = Instance.new("Frame", PageContainer); Page4.Size = UDim2.new(1,0,1,0); Page4.BackgroundTransparency = 1; Page4.Visible = false
local Page5 = Instance.new("Frame", PageContainer); Page5.Size = UDim2.new(1,0,1,0); Page5.BackgroundTransparency = 1; Page5.Visible = false
local Page6 = Instance.new("Frame", PageContainer); Page6.Size = UDim2.new(1,0,1,0); Page6.BackgroundTransparency = 1; Page6.Visible = false

local function SwitchTab(btn, page)
    for _, t in pairs({Tab1, Tab2, Tab3, Tab4, Tab5, Tab6}) do t.TextColor3 = Theme.SubText; t.BackgroundColor3 = Theme.Background end
    for _, p in pairs({Page1, Page2, Page3, Page4, Page5, Page6}) do p.Visible = false end
    btn.TextColor3 = Theme.Accent; btn.BackgroundColor3 = Theme.Element; page.Visible = true
end
SwitchTab(Tab1, Page1)
Tab1.MouseButton1Click:Connect(function() SwitchTab(Tab1, Page1) end)
Tab2.MouseButton1Click:Connect(function() SwitchTab(Tab2, Page2) end)
Tab3.MouseButton1Click:Connect(function() SwitchTab(Tab3, Page3) end)
Tab4.MouseButton1Click:Connect(function() SwitchTab(Tab4, Page4) end)
Tab5.MouseButton1Click:Connect(function() SwitchTab(Tab5, Page5) end)
Tab6.MouseButton1Click:Connect(function() SwitchTab(Tab6, Page6) end)

-- Movement Page Buttons
local function CreateButton(text, parent, x, y, callback)
    local B = Instance.new("TextButton"); B.Parent = parent; B.BackgroundColor3 = Theme.Element; B.Position = UDim2.new(0, x, 0, y); B.Size = UDim2.new(0, 165, 0, 35)
    B.Font = Enum.Font.GothamMedium; B.Text = text; B.TextColor3 = Theme.Text; B.TextSize = 12; B.AutoButtonColor = false
    local C = Instance.new("UICorner", B); C.CornerRadius = UDim.new(0, 4)
    local S = Instance.new("UIStroke", B); S.Color = Theme.Element; S.Thickness = 1; S.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    local Toggled = false
    B.MouseButton1Click:Connect(function()
        Toggled = not Toggled
        if Toggled then
            TweenService:Create(B, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(25,25,25)}):Play()
            TweenService:Create(S, TweenInfo.new(0.2), {Color = Theme.Accent}):Play()
            TweenService:Create(B, TweenInfo.new(0.2), {TextColor3 = Theme.Accent}):Play()
        else
            TweenService:Create(B, TweenInfo.new(0.2), {BackgroundColor3 = Theme.Element}):Play()
            TweenService:Create(S, TweenInfo.new(0.2), {Color = Theme.Element}):Play()
            TweenService:Create(B, TweenInfo.new(0.2), {TextColor3 = Theme.Text}):Play()
        end
        callback(Toggled, B)
    end)
    return B
end

local function CreateClickButton(text, parent, x, y, callback)
    local B = Instance.new("TextButton"); B.Parent = parent; B.BackgroundColor3 = Theme.Element; B.Position = UDim2.new(0, x, 0, y); B.Size = UDim2.new(0, 165, 0, 35)
    B.Font = Enum.Font.GothamMedium; B.Text = text; B.TextColor3 = Theme.Text; B.TextSize = 12
    local C = Instance.new("UICorner", B); C.CornerRadius = UDim.new(0, 4)
    local S = Instance.new("UIStroke", B); S.Color = Theme.Element; S.Thickness = 1
    B.MouseButton1Click:Connect(function()
        TweenService:Create(B, TweenInfo.new(0.1), {BackgroundColor3 = Theme.Accent}):Play()
        wait(0.1)
        TweenService:Create(B, TweenInfo.new(0.1), {BackgroundColor3 = Theme.Element}):Play()
        callback()
    end)
end

local function CreateInput(text, parent, x, y, callback)
    local F = Instance.new("Frame"); F.Parent = parent; F.BackgroundColor3 = Theme.Element; F.Position = UDim2.new(0, x, 0, y); F.Size = UDim2.new(0, 165, 0, 35)
    local C = Instance.new("UICorner", F); C.CornerRadius = UDim.new(0, 4)
    local TB = Instance.new("TextBox", F)
    TB.BackgroundTransparency = 1; TB.Size = UDim2.new(1, 0, 1, 0)
    TB.Font = Enum.Font.GothamMedium; TB.Text = text; TB.TextColor3 = Theme.SubText; TB.TextSize = 12
    TB.FocusLost:Connect(function()
        local n = tonumber(string.match(TB.Text, "%d+"))
        if n then callback(n); TB.TextColor3 = Theme.Accent else TB.TextColor3 = Theme.SubText end
    end)
end

-- ESP Folder
local EspFolder = Instance.new("Folder", CoreGui); EspFolder.Name = "SpectraX_ESP"

-- Visuals Page Buttons
CreateButton("ESP (Highlight)", Page2, 10, 15, function(s, btn)
    State.ESP = s
    btn.Text = s and "ESP: Active" or "ESP (Highlight)"
    if s then
        task.spawn(function()
            while State.ESP do
                for _, plr in pairs(Players:GetPlayers()) do
                    if plr ~= LocalPlayer and plr.Character then
                        if not EspFolder:FindFirstChild(plr.Name) then
                            local H = Instance.new("Highlight")
                            H.Name = plr.Name
                            H.Adornee = plr.Character
                            H.FillColor = Theme.Accent
                            H.OutlineColor = Theme.Text
                            H.FillTransparency = 0.5
                            H.OutlineTransparency = 0
                            H.Parent = EspFolder
                        end
                    end
                end
                wait(1)
            end
            EspFolder:ClearAllChildren()
        end)
    else
        EspFolder:ClearAllChildren()
    end
end)

CreateButton("Tracers", Page2, 185, 15, function(s, btn)
    State.Tracers = s
    btn.Text = s and "Tracers: ON" or "Tracers"
end)

CreateButton("Fullbright", Page2, 10, 60, function(s, btn)
    State.Fullbright = s
    btn.Text = s and "Light: On" or "Fullbright"
end)

CreateButton("X-Ray (Walls)", Page2, 185, 60, function(s, btn)
    State.XRay = s
    btn.Text = s and "X-Ray: Active" or "X-Ray (Walls)"
end)

CreateButton("No Fog", Page2, 10, 105, function(s, btn)
    State.NoFog = s
    btn.Text = s and "Fog Removed" or "No Fog"
end)

-- Stats Page Inputs
local function CreateStatInput(name, default, y, callback)
    local L = Instance.new("TextLabel", Page4)
    L.BackgroundTransparency = 1; L.Position = UDim2.new(0, 10, 0, y); L.Size = UDim2.new(0, 200, 0, 20)
    L.Font = Enum.Font.GothamBold; L.Text = name .. " (Default: " .. default .. ")"; L.TextColor3 = Theme.SubText; L.TextSize = 11; L.TextXAlignment = Enum.TextXAlignment.Left
    local F = Instance.new("Frame", Page4)
    F.BackgroundColor3 = Theme.Element; F.Position = UDim2.new(0, 10, 0, y + 22); F.Size = UDim2.new(0, 160, 0, 30)
    Instance.new("UICorner", F).CornerRadius = UDim.new(0, 4)
    local TB = Instance.new("TextBox", F)
    TB.BackgroundTransparency = 1; TB.Size = UDim2.new(1, 0, 1, 0); TB.Font = Enum.Font.GothamMedium; TB.Text = default; TB.TextColor3 = Theme.Text; TB.TextSize = 12
    TB.FocusLost:Connect(function()
        local n = tonumber(TB.Text)
        if n then callback(n); TB.TextColor3 = Theme.Accent else TB.TextColor3 = Theme.SubText end
    end)
end

CreateStatInput("WalkSpeed", "16", 10, function(v) if LocalPlayer.Character then LocalPlayer.Character.Humanoid.WalkSpeed = v; Notify("WalkSpeed: "..v) end end)
CreateStatInput("JumpPower", "50", 70, function(v) if LocalPlayer.Character then LocalPlayer.Character.Humanoid.UseJumpPower = true; LocalPlayer.Character.Humanoid.JumpPower = v; Notify("JumpPower: "..v) end end)
CreateStatInput("Gravity", "196.2", 130, function(v) workspace.Gravity = v; Notify("Gravity: "..v) end)
CreateStatInput("Field of View", "70", 190, function(v) Camera.FieldOfView = v; Notify("FOV: "..v) end)

-- Info Page Links
local AboutTitle = Instance.new("TextLabel", Page6)
AboutTitle.BackgroundTransparency = 1; AboutTitle.Size = UDim2.new(1, 0, 0.3, 0); AboutTitle.Position = UDim2.new(0, 0, 0.1, 0)
AboutTitle.Font = Enum.Font.FredokaOne; AboutTitle.Text = "SpectraX"; AboutTitle.TextColor3 = Theme.Accent; AboutTitle.TextSize = 50

local SubTitle = Instance.new("TextLabel", Page6)
SubTitle.BackgroundTransparency = 1; SubTitle.Position = UDim2.new(0, 0, 0.4, 0); SubTitle.Size = UDim2.new(1, 0, 0, 20)
SubTitle.Font = Enum.Font.Gotham; SubTitle.Text = "pls follow 😭"; SubTitle.TextColor3 = Theme.SubText; SubTitle.TextSize = 14

local function CreateLinkBtn(text, url, yPos)
    local Btn = Instance.new("TextButton", Page6); Btn.BackgroundColor3 = Theme.Element; Btn.Position = UDim2.new(0.5, -100, 0.55, yPos); Btn.Size = UDim2.new(0, 200, 0, 35)
    Btn.Font = Enum.Font.GothamBold; Btn.Text = text; Btn.TextColor3 = Theme.Text; Btn.TextSize = 13
    Instance.new("UICorner", Btn).CornerRadius = UDim.new(0, 20); Instance.new("UIStroke", Btn).Color = Theme.Accent; Instance.new("UIStroke", Btn).Thickness = 1
    Btn.MouseButton1Click:Connect(function() if setclipboard then setclipboard(url); Notify("Link Copied!") else Notify("No Copy Support :(") end end)
end

CreateLinkBtn("TikTok: zxkuhl", "https://www.tiktok.com/@zxkuhl", 0)
CreateLinkBtn("Discord Server", "https://discord.gg/KPUPp4m9pJ", 45)

-- Circle button for minimized GUI
local Circle = Instance.new("TextButton"); Circle.Parent = ScreenGui; Circle.BackgroundColor3 = Theme.Background; Circle.Size = UDim2.new(0, 45, 0, 45); Circle.Position = UDim2.new(0.05, 0, 0.1, 0)
Circle.Text = "S"; Circle.Font = Enum.Font.GothamBold; Circle.TextColor3 = Theme.Accent; Circle.TextSize = 22; Circle.Visible = false; Circle.AutoButtonColor = true
local CC = Instance.new("UICorner", Circle); CC.CornerRadius = UDim.new(1, 0)
local CS = Instance.new("UIStroke", Circle); CS.Color = Theme.Accent; CS.Thickness = 1.5; CS.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- Drag Logic for Main and Circle
local function MakeDrag(frame, handle)
    local dragging, dragStart, startPos
    handle.InputBegan:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true; dragStart = input.Position; startPos = frame.Position end end)
    handle.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end end)
    UserInputService.InputChanged:Connect(function(input) if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then local delta = input.Position - dragStart; TweenService:Create(frame, TweenInfo.new(0.05), {Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)}):Play() end end)
end
MakeDrag(Main, TopBar)

local CircleDragged = false
local function CircleDragLogic()
    local dragging, dragStart, startPos
    Circle.InputBegan:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true; dragStart = input.Position; startPos = Circle.Position; CircleDragged = false end end)
    Circle.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end end)
    UserInputService.InputChanged:Connect(function(input) if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then local delta = input.Position - dragStart; if delta.Magnitude > 3 then CircleDragged = true; TweenService:Create(Circle, TweenInfo.new(0.05), {Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)}):Play() end end end)
end
CircleDragLogic()

-- Close/Minimize/Maximize
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)
MinBtn.MouseButton1Click:Connect(function() Main.Visible = false; Circle.Visible = true; Circle.Size = UDim2.new(0,0,0,0); TweenService:Create(Circle, TweenInfo.new(0.4, Enum.EasingStyle.Back), {Size = UDim2.new(0,45,0,45)}):Play() end)
Circle.MouseButton1Click:Connect(function() if not CircleDragged then Circle.Visible = false; Main.Visible = true; Main.Size = UDim2.new(0,0,0,0); TweenService:Create(Main, TweenInfo.new(0.4, Enum.EasingStyle.Back), {Size = UDim2.new(0, 480, 0, 320)}):Play() end end)

-- Animate initial GUI
Main.Size = UDim2.new(0,0,0,0)
TweenService:Create(Main, TweenInfo.new(0.5, Enum.EasingStyle.Quint), {Size = UDim2.new(0, 480, 0, 320)}):Play()

-- Runtime loops
RunService.RenderStepped:Connect(function()
    -- Noclip
    if State.Noclip and LocalPlayer.Character then
        for _,v in pairs(LocalPlayer.Character:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide = false end end
    end
end)
UserInputService.JumpRequest:Connect(function() if State.InfJump and LocalPlayer.Character then LocalPlayer.Character.Humanoid:ChangeState("Jumping") end end)
Mouse.Button1Down:Connect(function() if State.CtrlTP and UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) and Mouse.Target then LocalPlayer.Character:MoveTo(Mouse.Hit.p) end end)

-- Notify script loaded
Notify("SpectraX Loaded")
