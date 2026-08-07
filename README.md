if not game:IsLoaded() then game.Loaded:Wait() end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local LP = Players.LocalPlayer

-- Nơi lưu GUI
local ParentGui = LP:WaitForChild("PlayerGui", 15)

-- Dọn dẹp GUI cũ
for _, name in ipairs({"CustomMainHubGui", "MM2FrameGui", "STFrameGui", "FoodieFrameGui"}) do
    if ParentGui:FindFirstChild(name) then ParentGui[name]:Destroy() end
end

-- =======================================================
-- TẠO GUI CHÍNH (GIỐNG HÌNH MẪU 100%)
-- =======================================================
local MainGui = Instance.new("ScreenGui", ParentGui)
MainGui.Name = "CustomMainHubGui"
MainGui.ResetOnSpawn = false
MainGui.DisplayOrder = 9999

-- Nút mở menu tròn nhỏ
local OpenBtn = Instance.new("TextButton", MainGui)
OpenBtn.Size = UDim2.new(0, 45, 0, 45)
OpenBtn.Position = UDim2.new(0, 15, 0, 15)
OpenBtn.BackgroundColor3 = Color3.fromRGB(25, 30, 35)
OpenBtn.Text = "MENU"
OpenBtn.TextColor3 = Color3.fromRGB(150, 220, 150)
OpenBtn.Font = Enum.Font.SourceSansBold
OpenBtn.TextSize = 13
OpenBtn.Active = true
OpenBtn.Draggable = true
Instance.new("UICorner", OpenBtn).CornerRadius = UDim.new(1, 0)
local OpenStroke = Instance.new("UIStroke", OpenBtn)
OpenStroke.Color = Color3.fromRGB(45, 60, 50)
OpenStroke.Thickness = 1.5

-- Bảng Main Hub màu tối
local MainFrame = Instance.new("Frame", MainGui)
MainFrame.Size = UDim2.new(0, 320, 0, 270)
MainFrame.Position = UDim2.new(0.5, -160, 0.4, -135)
MainFrame.BackgroundColor3 = Color3.fromRGB(12, 16, 15)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)

local MainStroke = Instance.new("UIStroke", MainFrame)
MainStroke.Color = Color3.fromRGB(30, 40, 35)
MainStroke.Thickness = 1

OpenBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

-- Layout danh sách các Option
local Container = Instance.new("Frame", MainFrame)
Container.Size = UDim2.new(1, -20, 1, -20)
Container.Position = UDim2.new(0, 10, 0, 10)
Container.BackgroundTransparency = 1

local ListLayout = Instance.new("UIListLayout", Container)
ListLayout.SortOrder = Enum.SortOrder.LayoutOrder
ListLayout.Padding = UDim.new(0, 8)

-- Hàm tạo item menu giống hệt trong ảnh
local function CreateMenuItem(iconId, titleText, subText, onClick)
    local ItemBtn = Instance.new("TextButton", Container)
    ItemBtn.Size = UDim2.new(1, 0, 0, 65)
    ItemBtn.BackgroundColor3 = Color3.fromRGB(18, 24, 22)
    ItemBtn.Text = ""
    ItemBtn.AutoButtonColor = true
    Instance.new("UICorner", ItemBtn).CornerRadius = UDim.new(0, 8)

    local Icon = Instance.new("ImageLabel", ItemBtn)
    Icon.Size = UDim2.new(0, 42, 0, 42)
    Icon.Position = UDim2.new(0, 10, 0.5, -21)
    Icon.BackgroundTransparency = 1
    Icon.Image = iconId
    Icon.ImageColor3 = Color3.fromRGB(140, 200, 140)

    local Title = Instance.new("TextLabel", ItemBtn)
    Title.Size = UDim2.new(1, -65, 0, 22)
    Title.Position = UDim2.new(0, 60, 0, 12)
    Title.BackgroundTransparency = 1
    Title.Text = titleText
    Title.TextColor3 = Color3.fromRGB(160, 210, 160)
    Title.TextSize = 18
    Title.Font = Enum.Font.SourceSansBold
    Title.TextXAlignment = Enum.TextXAlignment.Left

    local SubTitle = Instance.new("TextLabel", ItemBtn)
    SubTitle.Size = UDim2.new(1, -65, 0, 18)
    SubTitle.Position = UDim2.new(0, 60, 0, 34)
    SubTitle.BackgroundTransparency = 1
    SubTitle.Text = subText
    SubTitle.TextColor3 = Color3.fromRGB(90, 120, 100)
    SubTitle.TextSize = 13
    SubTitle.Font = Enum.Font.SourceSans
    SubTitle.TextXAlignment = Enum.TextXAlignment.Left

    local Line = Instance.new("Frame", ItemBtn)
    Line.Size = UDim2.new(1, -60, 0, 1)
    Line.Position = UDim2.new(0, 60, 1, -1)
    Line.BackgroundColor3 = Color3.fromRGB(30, 40, 35)
    Line.BorderSizePixel = 0

    ItemBtn.MouseButton1Click:Connect(onClick)
    return ItemBtn
end

-- =======================================================
-- TẠO CÁC KHUNG GIAO DIỆN CHỨC NĂNG CON
-- =======================================================
local function CreateSubMenu(menuName)
    local Gui = Instance.new("ScreenGui", ParentGui)
    Gui.Name = menuName .. "FrameGui"
    Gui.ResetOnSpawn = false
    Gui.DisplayOrder = 10000

    local Frame = Instance.new("Frame", Gui)
    Frame.Size = UDim2.new(0, 280, 0, 360)
    Frame.Position = UDim2.new(0.5, -140, 0.5, -180)
    Frame.BackgroundColor3 = Color3.fromRGB(15, 20, 22)
    Frame.Active = true
    Frame.Draggable = true
    Frame.Visible = false
    Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 10)

    local Title = Instance.new("TextLabel", Frame)
    Title.Size = UDim2.new(1, -40, 0, 35)
    Title.Position = UDim2.new(0, 12, 0, 5)
    Title.BackgroundTransparency = 1
    Title.Text = menuName
    Title.TextColor3 = Color3.fromRGB(160, 210, 160)
    Title.Font = Enum.Font.SourceSansBold
    Title.TextSize = 16
    Title.TextXAlignment = Enum.TextXAlignment.Left

    local CloseBtn = Instance.new("TextButton", Frame)
    CloseBtn.Size = UDim2.new(0, 24, 0, 24)
    CloseBtn.Position = UDim2.new(1, -30, 0, 8)
    CloseBtn.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
    CloseBtn.Text = "X"
    CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    CloseBtn.Font = Enum.Font.SourceSansBold
    Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 4)
    CloseBtn.MouseButton1Click:Connect(function() Frame.Visible = false end)

    local Scroll = Instance.new("ScrollingFrame", Frame)
    Scroll.Size = UDim2.new(1, -16, 1, -48)
    Scroll.Position = UDim2.new(0, 8, 0, 40)
    Scroll.BackgroundTransparency = 1
    Scroll.ScrollBarThickness = 4

    local Layout = Instance.new("UIListLayout", Scroll)
    Layout.SortOrder = Enum.SortOrder.LayoutOrder
    Layout.Padding = UDim.new(0, 6)

    return Frame, Scroll
end

local MM2Frame, MM2Scroll = CreateSubMenu("Murder Mystery 2")
local STFrame, STScroll = CreateSubMenu("Slap Tower")
local FoodFrame, FoodScroll = CreateSubMenu("Foodie")

-- Tạo mục trên Main Menu
CreateMenuItem("rbxassetid://10723380228", "Murder Mystery 2", "Script Version v0.1", function()
    MM2Frame.Visible = not MM2Frame.Visible
end)

CreateMenuItem("rbxassetid://10723345749", "Slap Tower", "Script Version v0.1", function()
    STFrame.Visible = not STFrame.Visible
end)

CreateMenuItem("rbxassetid://10723382098", "Foodie", "Script Version v0.1", function()
    FoodFrame.Visible = not FoodFrame.Visible
end)

-- =======================================================
-- NÚT ĐIỀU KHIỂN BẬT/TẮT CHUNG
-- =======================================================
local function AddToggle(parent, txt, callback)
    local state = false
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -6, 0, 32)
    btn.BackgroundColor3 = Color3.fromRGB(25, 32, 35)
    btn.Text = "  " .. txt .. ": OFF"
    btn.TextColor3 = Color3.fromRGB(180, 180, 180)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 12
    btn.TextXAlignment = Enum.TextXAlignment.Left
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(35, 110, 65) or Color3.fromRGB(25, 32, 35)
        btn.Text = "  " .. txt .. (state and ": ON" or ": OFF")
        btn.TextColor3 = state and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(180, 180, 180)
        callback(state)
    end)
end

local function AddBtn(parent, txt, callback)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -6, 0, 30)
    btn.BackgroundColor3 = Color3.fromRGB(35, 45, 50)
    btn.Text = txt
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 12
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

-- =======================================================
-- KHÔI PHỤC TOÀN BỘ CHỨC NĂNG SLAP TOWER
-- =======================================================
local selectedPlayerName = nil
local SelectBtn = AddBtn(STScroll, "🎯 Chọn Người: (Chưa chọn)", function() end)

SelectBtn.MouseButton1Click:Connect(function()
    local plrs = {}
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP then table.insert(plrs, p.Name) end
    end
    if #plrs > 0 then
        local currIdx = 0
        for i, name in ipairs(plrs) do
            if name == selectedPlayerName then currIdx = i break end
        end
        currIdx = currIdx % #plrs + 1
        selectedPlayerName = plrs[currIdx]
        SelectBtn.Text = "🎯 Đã chọn: " .. selectedPlayerName
    else
        SelectBtn.Text = "🎯 Không có người chơi khác"
        selectedPlayerName = nil
    end
end)

local function LockTargetPosition(hrp, destCFrame)
    if hrp then
        task.spawn(function()
            for _ = 1, 5 do
                hrp.CFrame = destCFrame
                hrp.AssemblyLinearVelocity = Vector3.zero
                hrp.AssemblyAngularVelocity = Vector3.zero
                task.wait(0.02)
            end
        end)
    end
end

AddToggle(STScroll, "🧲 Kéo 1 Người Tới Chỗ Bạn", function(s)
    if s then
        _G.BringSingleLoop = RunService.Heartbeat:Connect(function()
            if selectedPlayerName then
                local targetPlayer = Players:FindFirstChild(selectedPlayerName)
                local myChar = LP.Character
                if targetPlayer and targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") and myChar and myChar:FindFirstChild("HumanoidRootPart") then
                    targetPlayer.Character.HumanoidRootPart.CFrame = myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3)
                    targetPlayer.Character.HumanoidRootPart.AssemblyLinearVelocity = Vector3.zero
                end
            end
        end)
    else
        if _G.BringSingleLoop then _G.BringSingleLoop:Disconnect() _G.BringSingleLoop = nil end
        if selectedPlayerName then
            local targetPlayer = Players:FindFirstChild(selectedPlayerName)
            local myChar = LP.Character
            if targetPlayer and targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") and myChar and myChar:FindFirstChild("HumanoidRootPart") then
                LockTargetPosition(targetPlayer.Character.HumanoidRootPart, myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3))
            end
        end
    end
end)

AddToggle(STScroll, "🧲 Kéo TẤT CẢ Tới Chỗ Bạn", function(s)
    if s then
        _G.BringAllLoop = RunService.Heartbeat:Connect(function()
            local myChar = LP.Character
            if myChar and myChar:FindFirstChild("HumanoidRootPart") then
                local targetCFrame = myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3)
                for _, p in pairs(Players:GetPlayers()) do
                    if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                        p.Character.HumanoidRootPart.CFrame = targetCFrame
                        p.Character.HumanoidRootPart.AssemblyLinearVelocity = Vector3.zero
                    end
                end
            end
        end)
    else
        if _G.BringAllLoop then _G.BringAllLoop:Disconnect() _G.BringAllLoop = nil end
        local myChar = LP.Character
        if myChar and myChar:FindFirstChild("HumanoidRootPart") then
            local finalCFrame = myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3)
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    LockTargetPosition(p.Character.HumanoidRootPart, finalCFrame)
                end
            end
        end
    end
end)

AddToggle(STScroll, "Auto Slap (Tự Động Tát)", function(s)
    _G.AutoSlap = s
    task.spawn(function()
        while _G.AutoSlap do
            task.wait(0.1)
            local tool = LP.Character and LP.Character:FindFirstChildOfClass("Tool")
            if tool then
                if tool:FindFirstChild("Click") then tool.Click:FireServer() else tool:Activate() end
            end
        end
    end)
end)

local flying, bodyVel, bodyGyro
AddToggle(STScroll, "Chế Độ Bay (Fly)", function(s)
    flying = s
    local char = LP.Character
    if flying and char and char:FindFirstChild("HumanoidRootPart") then
        bodyVel = Instance.new("BodyVelocity", char.HumanoidRootPart)
        bodyVel.MaxForce = Vector3.new(1e6, 1e6, 1e6)
        bodyGyro = Instance.new("BodyGyro", char.HumanoidRootPart)
        bodyGyro.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
        task.spawn(function()
            while flying and char and char:FindFirstChild("HumanoidRootPart") do
                local cam = workspace.CurrentCamera
                local hum = char:FindFirstChildOfClass("Humanoid")
                local moveDir = hum and hum.MoveDirection or Vector3.zero
                bodyVel.Velocity = moveDir.Magnitude > 0 and cam.CFrame.LookVector * 50 or Vector3.zero
                bodyGyro.CFrame = cam.CFrame
                RunService.RenderStepped:Wait()
            end
        end)
    else
        if bodyVel then bodyVel:Destroy() end
        if bodyGyro then bodyGyro:Destroy() end
    end
end)

AddToggle(STScroll, "Đi Xuyên Tường (Noclip)", function(s)
    if s then
        _G.STNoclip = RunService.Stepped:Connect(function()
            if LP.Character then
                for _, p in pairs(LP.Character:GetDescendants()) do
                    if p:IsA("BasePart") then p.CanCollide = false end
                end
            end
        end)
    elseif _G.STNoclip then
        _G.STNoclip:Disconnect()
    end
end)

local stSpd = {16, 35, 60, 100}
local stIdx = 1
local STSpdBtn = AddBtn(STScroll, "⚡ Tốc Độ Chạy: 16", function()
    stIdx = stIdx % #stSpd + 1
    STSpdBtn.Text = "⚡ Tốc Độ Chạy: " .. stSpd[stIdx]
    if LP.Character and LP.Character:FindFirstChildOfClass("Humanoid") then
        LP.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = stSpd[stIdx]
    end
end)

local stJmp = {50, 90, 140, 200}
local jmpIdx = 1
local STJmpBtn = AddBtn(STScroll, "🦘 Lực Nhảy: 50", function()
    jmpIdx = jmpIdx % #stJmp + 1
    STJmpBtn.Text = "🦘 Lực Nhảy: " .. stJmp[jmpIdx]
    if LP.Character and LP.Character:FindFirstChildOfClass("Humanoid") then
        LP.Character:FindFirstChildOfClass("Humanoid").UseJumpPower = true
        LP.Character:FindFirstChildOfClass("Humanoid").JumpPower = stJmp[jmpIdx]
    end
end)

AddToggle(STScroll, "ESP Nhìn Người Chơi", function(s)
    if s then
        _G.STESP = RunService.RenderStepped:Connect(function()
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local hl = p.Character:FindFirstChild("ST_ESP") or Instance.new("Highlight", p.Character)
                    hl.Name = "ST_ESP"
                    hl.FillColor = Color3.fromRGB(255, 215, 0)
                    hl.FillTransparency = 0.5
                end
            end
        end)
    elseif _G.STESP then
        _G.STESP:Disconnect()
        for _, p in pairs(Players:GetPlayers()) do
            if p.Character and p.Character:FindFirstChild("ST_ESP") then p.Character.ST_ESP:Destroy() end
        end
    end
end)

-- =======================================================
-- KHÔI PHỤC TOÀN BỘ CHỨC NĂNG MURDER MYSTERY 2
-- =======================================================
AddToggle(MM2Scroll, "ESP Nhìn Vai Trò", function(s)
    if s then
        _G.MM2ESP = RunService.RenderStepped:Connect(function()
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local hl = p.Character:FindFirstChild("MM2_ESP") or Instance.new("Highlight", p.Character)
                    hl.Name = "MM2_ESP"
                    local isM = p.Backpack:FindFirstChild("Knife") or p.Character:FindFirstChild("Knife")
                    local isS = p.Backpack:FindFirstChild("Gun") or p.Character:FindFirstChild("Gun")
                    hl.FillColor = isM and Color3.fromRGB(255, 50, 50) or (isS and Color3.fromRGB(50, 150, 255) or Color3.fromRGB(50, 255, 100))
                    hl.FillTransparency = 0.4
                end
            end
        end)
    elseif _G.MM2ESP then
        _G.MM2ESP:Disconnect()
        for _, p in pairs(Players:GetPlayers()) do
            if p.Character and p.Character:FindFirstChild("MM2_ESP") then p.Character.MM2_ESP:Destroy() end
        end
    end
end)

AddToggle(MM2Scroll, "Auto Nhặt Xu", function(s)
    _G.AutoCoin = s
    task.spawn(function()
        while _G.AutoCoin do
            task.wait(0.2)
            if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                for _, v in pairs(workspace:GetDescendants()) do
                    if v.Name == "CoinContainer" or v.Name == "Coin" then
                        local p = v:IsA("BasePart") and v or v:FindFirstChildWhichIsA("BasePart")
                        if p then LP.Character.HumanoidRootPart.CFrame = p.CFrame task.wait(0.1) end
                    end
                end
            end
        end
    end)
end)

AddBtn(MM2Scroll, "🔫 Nhặt Súng Rơi", function()
    if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        for _, v in pairs(workspace:GetDescendants()) do
            if v.Name == "GunDrop" or (v:IsA("Tool") and v.Name == "Gun") then
                local p = v:IsA("BasePart") and v or v:FindFirstChildWhichIsA("BasePart")
                if p then LP.Character.HumanoidRootPart.CFrame = p.CFrame break end
            end
        end
    end
end)

AddToggle(MM2Scroll, "Đi Xuyên Tường (Noclip)", function(s)
    if s then
        _G.MM2Noclip = RunService.Stepped:Connect(function()
            if LP.Character then
                for _, p in pairs(LP.Character:GetDescendants()) do
                    if p:IsA("BasePart") then p.CanCollide = false end
                end
            end
        end)
    elseif _G.MM2Noclip then
        _G.MM2Noclip:Disconnect()
    end
end)

-- =======================================================
-- KHÔI PHỤC TOÀN BỘ CHỨC NĂNG FOODIE
-- =======================================================
AddBtn(FoodScroll, "🍲 Ăn Thức Ăn Nhanh", function()
    if LP.Character then
        local tool = LP.Character:FindFirstChildOfClass("Tool")
        if tool then tool:Activate() end
    end
end)
