if not game:IsLoaded() then game.Loaded:Wait() end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LP = Players.LocalPlayer

-- Lấy trực tiếp PlayerGui
local ParentGui = LP:WaitForChild("PlayerGui", 15)

-- Dọn dẹp GUI cũ tránh trùng lặp
for _, name in ipairs({"MainScriptHub", "SlapTowerMenu", "MM2CustomMenu", "FoodieMenu"}) do
    if ParentGui:FindFirstChild(name) then ParentGui[name]:Destroy() end
end

-- =======================================================
-- 1. TẠO HUB BẢNG CHỌN BAN ĐẦU (MENU TỔNG)
-- =======================================================
local HubGui = Instance.new("ScreenGui", ParentGui)
HubGui.Name = "MainScriptHub"
HubGui.ResetOnSpawn = false

local OpenHubBtn = Instance.new("TextButton", HubGui)
OpenHubBtn.Name = "Hub_OpenButton"
OpenHubBtn.Size = UDim2.new(0, 50, 0, 50)
OpenHubBtn.Position = UDim2.new(1, -60, 0.36, 0)
OpenHubBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
OpenHubBtn.Text = "HUB"
OpenHubBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
OpenHubBtn.Font = Enum.Font.SourceSansBold
OpenHubBtn.TextSize = 16
OpenHubBtn.Active = true
OpenHubBtn.Draggable = true
Instance.new("UICorner", OpenHubBtn).CornerRadius = UDim.new(1, 0)

local MainContainer = Instance.new("Frame", HubGui)
MainContainer.Size = UDim2.new(0, 260, 0, 210)
MainContainer.Position = UDim2.new(0.5, -130, 0.5, -105)
MainContainer.BackgroundColor3 = Color3.fromRGB(20, 25, 30)
MainContainer.Active = true
MainContainer.Draggable = true
MainContainer.Visible = true
Instance.new("UICorner", MainContainer).CornerRadius = UDim.new(0, 8)

OpenHubBtn.MouseButton1Click:Connect(function()
    MainContainer.Visible = not MainContainer.Visible
end)

local HubScroll = Instance.new("ScrollingFrame", MainContainer)
HubScroll.Size = UDim2.new(1, -12, 1, -12)
HubScroll.Position = UDim2.new(0, 6, 0, 6)
HubScroll.BackgroundTransparency = 1
HubScroll.ScrollBarThickness = 4

local HubLayout = Instance.new("UIListLayout", HubScroll)
HubLayout.SortOrder = Enum.SortOrder.LayoutOrder
HubLayout.Padding = UDim.new(0, 8)

-- =======================================================
-- 2. GUI MM2
-- =======================================================
local MM2Gui = Instance.new("ScreenGui", ParentGui)
MM2Gui.Name = "MM2CustomMenu"
MM2Gui.ResetOnSpawn = false

local MM2Toggle = Instance.new("TextButton", MM2Gui)
MM2Toggle.Size = UDim2.new(0, 50, 0, 50)
MM2Toggle.Position = UDim2.new(1, -60, 0.48, 0)
MM2Toggle.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
MM2Toggle.Text = "MM2"
MM2Toggle.TextColor3 = Color3.fromRGB(255, 255, 255)
MM2Toggle.Font = Enum.Font.SourceSansBold
MM2Toggle.TextSize = 16
MM2Toggle.Visible = false
MM2Toggle.Active = true
MM2Toggle.Draggable = true
Instance.new("UICorner", MM2Toggle).CornerRadius = UDim.new(1, 0)

local MM2Frame = Instance.new("Frame", MM2Gui)
MM2Frame.Size = UDim2.new(0, 280, 0, 320)
MM2Frame.Position = UDim2.new(0.5, -140, 0.5, -160)
MM2Frame.BackgroundColor3 = Color3.fromRGB(30, 33, 42)
MM2Frame.Active = true
MM2Frame.Draggable = true
MM2Frame.Visible = false
Instance.new("UICorner", MM2Frame).CornerRadius = UDim.new(0, 8)

MM2Toggle.MouseButton1Click:Connect(function() MM2Frame.Visible = not MM2Frame.Visible end)

-- =======================================================
-- 3. GUI SLAP TOWER
-- =======================================================
local STGui = Instance.new("ScreenGui", ParentGui)
STGui.Name = "SlapTowerMenu"
STGui.ResetOnSpawn = false

local STToggle = Instance.new("TextButton", STGui)
STToggle.Size = UDim2.new(0, 50, 0, 50)
STToggle.Position = UDim2.new(1, -60, 0.60, 0)
STToggle.BackgroundColor3 = Color3.fromRGB(40, 100, 200)
STToggle.Text = "ST"
STToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
STToggle.Font = Enum.Font.SourceSansBold
STToggle.TextSize = 16
STToggle.Visible = false
STToggle.Active = true
STToggle.Draggable = true
Instance.new("UICorner", STToggle).CornerRadius = UDim.new(1, 0)

local STFrame = Instance.new("Frame", STGui)
STFrame.Size = UDim2.new(0, 280, 0, 380)
STFrame.Position = UDim2.new(0.5, -140, 0.5, -190)
STFrame.BackgroundColor3 = Color3.fromRGB(25, 30, 40)
STFrame.Active = true
STFrame.Draggable = true
STFrame.Visible = false
Instance.new("UICorner", STFrame).CornerRadius = UDim.new(0, 8)

STToggle.MouseButton1Click:Connect(function() STFrame.Visible = not STFrame.Visible end)

-- =======================================================
-- 4. GUI FOODIE / THỨC ĂN
-- =======================================================
local FoodGui = Instance.new("ScreenGui", ParentGui)
FoodGui.Name = "FoodieMenu"
FoodGui.ResetOnSpawn = false

local FoodToggle = Instance.new("TextButton", FoodGui)
FoodToggle.Size = UDim2.new(0, 50, 0, 50)
FoodToggle.Position = UDim2.new(1, -60, 0.72, 0)
FoodToggle.BackgroundColor3 = Color3.fromRGB(220, 130, 30)
FoodToggle.Text = "FOOD"
FoodToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
FoodToggle.Font = Enum.Font.SourceSansBold
FoodToggle.TextSize = 14
FoodToggle.Visible = false
FoodToggle.Active = true
FoodToggle.Draggable = true
Instance.new("UICorner", FoodToggle).CornerRadius = UDim.new(1, 0)

local FoodFrame = Instance.new("Frame", FoodGui)
FoodFrame.Size = UDim2.new(0, 280, 0, 280)
FoodFrame.Position = UDim2.new(0.5, -140, 0.5, -140)
FoodFrame.BackgroundColor3 = Color3.fromRGB(35, 28, 20)
FoodFrame.Active = true
FoodFrame.Draggable = true
FoodFrame.Visible = false
Instance.new("UICorner", FoodFrame).CornerRadius = UDim.new(0, 8)

FoodToggle.MouseButton1Click:Connect(function() FoodFrame.Visible = not FoodFrame.Visible end)

-- =======================================================
-- HÀM TẠO KHUNG BẢNG CHUNG
-- =======================================================
local function BuildMenuHeader(frame, titleText)
    local Title = Instance.new("TextLabel", frame)
    Title.Size = UDim2.new(0, 160, 0, 30)
    Title.Position = UDim2.new(0, 10, 0, 5)
    Title.BackgroundTransparency = 1
    Title.Text = titleText
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.TextSize = 14
    Title.Font = Enum.Font.SourceSansBold
    Title.TextXAlignment = Enum.TextXAlignment.Left

    local CloseBtn = Instance.new("TextButton", frame)
    CloseBtn.Size = UDim2.new(0, 24, 0, 24)
    CloseBtn.Position = UDim2.new(1, -30, 0, 6)
    CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    CloseBtn.Text = "X"
    CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    CloseBtn.Font = Enum.Font.SourceSansBold
    Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 4)
    CloseBtn.MouseButton1Click:Connect(function()
        frame.Visible = false
    end)

    local Scroll = Instance.new("ScrollingFrame", frame)
    Scroll.Size = UDim2.new(1, -12, 1, -40)
    Scroll.Position = UDim2.new(0, 6, 0, 35)
    Scroll.BackgroundTransparency = 1
    Scroll.ScrollBarThickness = 4

    local Layout = Instance.new("UIListLayout", Scroll)
    Layout.SortOrder = Enum.SortOrder.LayoutOrder
    Layout.Padding = UDim.new(0, 6)

    return Scroll
end

local function AddToggle(parent, txt, callback)
    local state = false
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -6, 0, 32)
    btn.BackgroundColor3 = Color3.fromRGB(45, 50, 65)
    btn.Text = "  " .. txt .. ": OFF"
    btn.TextColor3 = Color3.fromRGB(200, 200, 200)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 12
    btn.TextXAlignment = Enum.TextXAlignment.Left
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(0, 160, 90) or Color3.fromRGB(45, 50, 65)
        btn.Text = "  " .. txt .. (state and ": ON" or ": OFF")
        btn.TextColor3 = state and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 200, 200)
        callback(state)
    end)
end

local function AddBtn(parent, txt, callback)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, -6, 0, 30)
    btn.BackgroundColor3 = Color3.fromRGB(55, 75, 100)
    btn.Text = txt
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 12
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

-- =======================================================
-- NỘI DUNG CHỨC NĂNG SLAP TOWER
-- =======================================================
local STScroll = BuildMenuHeader(STFrame, "SLAP TOWER VIP")

local selectedPlayerName = nil

local SelectBtn = Instance.new("TextButton", STScroll)
SelectBtn.Size = UDim2.new(1, -6, 0, 32)
SelectBtn.BackgroundColor3 = Color3.fromRGB(70, 60, 90)
SelectBtn.Text = "🎯 Chọn Người: (Bấm để đổi)"
SelectBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
SelectBtn.Font = Enum.Font.SourceSansBold
SelectBtn.TextSize = 12
Instance.new("UICorner", SelectBtn).CornerRadius = UDim.new(0, 6)

local RefreshBtn = AddBtn(STScroll, "🔄 Cập Nhật Danh Sách Người Chơi", function()
    local plrs = {}
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP then table.insert(plrs, p.Name) end
    end
    if #plrs > 0 then
        local currIdx = 1
        if selectedPlayerName then
            for i, name in ipairs(plrs) do
                if name == selectedPlayerName then currIdx = i break end
            end
            currIdx = currIdx % #plrs + 1
        end
        selectedPlayerName = plrs[currIdx]
        SelectBtn.Text = "🎯 Đã chọn: " .. selectedPlayerName
    else
        SelectBtn.Text = "🎯 Không có người chơi khác"
        selectedPlayerName = nil
    end
end)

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

-- Hàm hỗ trợ định vị và khóa cứng vị trí tại đích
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

-- 1. Kéo CHỈ 1 NGƯỜI ĐƯỢC CHỌN Đi Theo Bạn Tới Đích (Tắt OFF giữ nguyên tại chỗ bạn)
AddToggle(STScroll, "🧲 Kéo 1 Người Chọn Tới Chỗ Bạn", function(s)
    if s then
        _G.BringSingleLoop = RunService.Heartbeat:Connect(function()
            if selectedPlayerName then
                local targetPlayer = Players:FindFirstChild(selectedPlayerName)
                local myChar = LP.Character
                if targetPlayer and targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") and myChar and myChar:FindFirstChild("HumanoidRootPart") then
                    local targetCFrame = myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3)
                    targetPlayer.Character.HumanoidRootPart.CFrame = targetCFrame
                    targetPlayer.Character.HumanoidRootPart.AssemblyLinearVelocity = Vector3.zero
                end
            end
        end)
    else
        if _G.BringSingleLoop then
            _G.BringSingleLoop:Disconnect()
            _G.BringSingleLoop = nil
        end
        if selectedPlayerName then
            local targetPlayer = Players:FindFirstChild(selectedPlayerName)
            local myChar = LP.Character
            if targetPlayer and targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") and myChar and myChar:FindFirstChild("HumanoidRootPart") then
                LockTargetPosition(targetPlayer.Character.HumanoidRootPart, myChar.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3))
            end
        end
    end
end)

-- 2. Kéo TẤT CẢ Người Chơi Đi Theo Bạn (Tắt OFF giữ nguyên tất cả tại chỗ bạn)
AddToggle(STScroll, "🧲 Kéo TẤT CẢ Người Chơi Tới Chỗ Bạn", function(s)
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
        if _G.BringAllLoop then
            _G.BringAllLoop:Disconnect()
            _G.BringAllLoop = nil
        end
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
                if tool:FindFirstChild("Click") then
                    tool.Click:FireServer()
                else
                    tool:Activate()
                end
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
-- NỘI DUNG CHỨC NĂNG MURDER MYSTERY 2
-- =======================================================
local MM2Scroll = BuildMenuHeader(MM2Frame, "MURDER MYSTERY 2 VIP")

AddToggle(MM2Scroll, "ESP Nhìn Vai Trò (Murderer/Sheriff)", function(s)
    if s then
        _G.MM2ESP = RunService.RenderStepped:Connect(function()
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local hl = p.Character:FindFirstChild("MM2_ESP") or Instance.new("Highlight", p.Character)
                    hl.Name = "MM2_ESP"
                    local isM = p.Backpack:FindFirstChild("Knife") or p.Character:FindFirstChild("Knife")
                    local isS = p.Backpack:FindFirstChild("Gun") or p.Character:FindFirstChild("Gun")
                    hl.FillColor = isM and Color3.fromRGB(255, 0, 0) or (isS and Color3.fromRGB(0, 150, 255) or Color3.fromRGB(0, 255, 100))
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

AddToggle(MM2Scroll, "Auto Nhặt Xu (Coin)", function(s)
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

AddBtn(MM2Scroll, "🔫 Tự Động Nhặt Súng Drop", function()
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
            
