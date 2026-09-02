-- PAWN Script - Complete with All Features
-- Credit: https://github.com/mstudio45/LinoriaLib

local repo = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()
local ThemeManager = loadstring(game:HttpGet(repo .. "addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet(repo .. "addons/SaveManager.lua"))()

local Options = Library.Options
local Toggles = Library.Toggles

Library.ForceCheckbox = false
Library.ShowToggleFrameInKeybinds = true

local Window = Library:CreateWindow({
	Title = "PAWN",
	Footer = "Game ID: " .. game.GameId,
	Icon = nil,
	NotifySide = "Right",
	ShowCustomCursor = true,
})

local Tabs = {
	Bypass = Window:AddTab("Bypass", "shield"),
	Skinchanger = Window:AddTab("Skinchanger", "palette"),
	Combat = Window:AddTab("Combat", "crosshair"),
	["Aimbot v2"] = Window:AddTab("Aimbot v2", "crosshair"),
	["Ragebot v2"] = Window:AddTab("Ragebot v2", "flame"),
	World = Window:AddTab("World", "globe"),
	RageBot = Window:AddTab("RageBot", "flame"),
	Character = Window:AddTab("Character", "user"),
	["Fun Stuff"] = Window:AddTab("Fun Stuff", "sparkles"),
	["UI Settings"] = Window:AddTab("UI Settings", "settings"),
}

-- Services
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local CollectionService = game:GetService("CollectionService")
local ReplicatedFirst = game:GetService("ReplicatedFirst")

local localplayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Config for Skin Changer
if not config then config = {} end
if not config.profile then config.profile = {} end
if not config.profile.skinchanger then
    config.profile.skinchanger = { enabled = false, userid = "1" }
end

-- Silent Aim Config
local SilentAimConfig = {
    HitPart = "Head",
    FOVRadius = 300,
    ShowFOV = false
}

-- Slingshot Bypass Variables
local slingRageConn, slingProjA, slingProjB
local slingTarget = CFrame.new(9000, 9000, 9000)
local slingProjs = {}
local slingEnabled = false

-- Daggers Bypass Variables
local oldFireServer = nil
local daggerEnabled = false

-- Aimbot Variables
local aimbotEnabled = false
local lastShootTime = 0

-- Silent Aim Variables
local silentAimEnabled = false

-- Skinchanger Variables
local skinchangerEnabled = false

-- RageBot Variables
local RagebotInstance = nil
local UseItemRemote = nil

-- Character Variables
local flyConn = nil
local flyEnabled = false
local flySpeed = 50
local infiniteJumpEnabled = false

-- Orbit Variables
local orbConn = nil
local orbAngle = 0
local orbitEnabled = false
local orbitSpeed = 90
local orbitDistance = 8
local orbitHeight = 0

-- Void Variables
local voidConn1, voidConn2, voidConn3 = nil, nil, nil
local voidSpamConn, voidSpamCharConn = nil, nil
local voidEnabled = false
local voidSpamEnabled = false
local voidSpiralAngle = 0
local voidWaveTime = 0
local voidHelixT = 0
local voidStrobePhase = false
local voidBounceDir = { X = 1, Y = 1, Z = 1 }
local voidChaosSeeds = { math.random(), math.random(), math.random() }
local voidConfig = {
    voidX = 1e8, voidY = 1e8, voidZ = 1e8,
    voidSpamInterval = 0.016, voidSpamBurst = 5,
    voidSmooth = false, voidSmoothAlpha = 0.5,
    voidPattern = "random",
    voidAxisX = true, voidAxisY = true, voidAxisZ = true,
    voidXPos = 2500, voidXNeg = 2500,
    voidYPos = 1500, voidYNeg = 1500,
    voidZPos = 2500, voidZNeg = 2500,
}

-- Fun Stuff Variables
local rapidFireConn = nil
local rapidFireEnabled = false
local fastMeleeEnabled = false
local fastMeleeThread = nil

-- Aimbot v2 Variables
local StickyTarget = nil
local StickyLocked = false

-- TP Under Enemy Variables
local TPUnderEnemy = {
    enabled = false,
    connection = nil,
    lockedY = nil,
    startPosition = nil,
    enemyTarget = nil,
    toggle = nil,
    keybind = nil
}

-- Device Spoofer Variables
local DeviceSpooferLastSent = nil
local DeviceSpooferRemoteCache = nil

-- Get UseItemRemote
pcall(function()
    local Remotes = require(ReplicatedStorage:WaitForChild("Remotes"))
    local FighterRemote = Remotes:WaitForChild("Fighter")
    UseItemRemote = FighterRemote:WaitForChild("UseItem")
end)

-- ============================================
-- HELPER FUNCTIONS
-- ============================================

local function dist3(a, b)
    return (a - b).Magnitude
end

local function alive(player)
    local char = player.Character
    if not char then return false end
    local hum = char:FindFirstChild("Humanoid")
    return hum and hum.Health > 0
end

local function getPart(char, partName)
    if partName == "Head" then return char:FindFirstChild("Head") end
    if partName == "HumanoidRootPart" then return char:FindFirstChild("HumanoidRootPart") end
    if partName == "Torso" then return char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso") end
    return char:FindFirstChild(partName) or char:FindFirstChild("HumanoidRootPart")
end

local function isVisible(from, to)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Blacklist
    params.FilterDescendantsInstances = {localplayer.Character}
    local result = workspace:Raycast(from, (to - from), params)
    return result == nil
end

-- ============================================
-- CHARACTER FUNCTIONS
-- ============================================

local function getHrp()
    local char = localplayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function getClosest()
    local closest, closestDist = nil, math.huge
    local char = localplayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil end
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= localplayer and player.Character then
            local targetHrp = player.Character:FindFirstChild("HumanoidRootPart")
            if targetHrp then
                local dist = (targetHrp.Position - hrp.Position).Magnitude
                if dist < closestDist then
                    closestDist = dist
                    closest = player
                end
            end
        end
    end
    return closest
end

-- Infinite Jump
UserInputService.JumpRequest:Connect(function()
    if infiniteJumpEnabled then
        local hum = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
        if hum and hum:GetState() ~= Enum.HumanoidStateType.Dead then
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

-- Fly
local function startFly()
    if flyConn then flyConn:Disconnect() end
    flyConn = RunService.Heartbeat:Connect(function(dt)
        local tHrp = getHrp()
        if not tHrp or not flyEnabled then return end
        local h = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
        if h then h:ChangeState(Enum.HumanoidStateType.Physics) end
        local c = workspace.CurrentCamera
        local md = Vector3.zero
        if h and h.MoveDirection.Magnitude > 0 then
            local fl = Vector3.new(c.CFrame.LookVector.X, 0, c.CFrame.LookVector.Z)
            md = fl.Magnitude > 0.001
                and Vector3.new(h.MoveDirection.X, c.CFrame.LookVector.Y * h.MoveDirection:Dot(fl.Unit), h.MoveDirection.Z)
                or Vector3.new(h.MoveDirection.X, c.CFrame.LookVector.Y, h.MoveDirection.Z)
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then md = md + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then md = md - Vector3.new(0, 1, 0) end
        tHrp.AssemblyLinearVelocity = Vector3.zero
        tHrp.AssemblyAngularVelocity = Vector3.zero
        if md.Magnitude > 0 then
            tHrp.CFrame = tHrp.CFrame + (md.Unit * (flySpeed * dt))
        end
    end)
end

local function stopFly()
    if flyConn then flyConn:Disconnect() flyConn = nil end
    local hrp = getHrp()
    if hrp then hrp.AssemblyLinearVelocity = Vector3.zero; hrp.AssemblyAngularVelocity = Vector3.zero end
    local h = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
    if h then h:ChangeState(Enum.HumanoidStateType.GettingUp) end
end

-- Orbit
local function startOrbit()
    if orbConn then orbConn:Disconnect() end
    local hum = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum:ChangeState(Enum.HumanoidStateType.Physics) end
    orbAngle = 0
    orbConn = RunService.Heartbeat:Connect(function(dt)
        if not orbitEnabled then return end
        local myHrp = getHrp()
        if not myHrp then return end
        local cl = getClosest()
        if cl and cl.Character then
            local hrp = cl.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                local speedMod = (orbitSpeed or 90) / 500
                orbAngle = orbAngle + (speedMod * dt * 60)
                local radius = orbitDistance or 8
                local height = orbitHeight or 0
                local offset = Vector3.new(math.cos(orbAngle) * radius, height, math.sin(orbAngle) * radius)
                myHrp.CFrame = CFrame.new(hrp.Position + offset, hrp.Position)
                pcall(function()
                    myHrp.AssemblyLinearVelocity = Vector3.zero
                    myHrp.AssemblyAngularVelocity = Vector3.zero
                end)
            end
        end
    end)
end

local function stopOrbit()
    if orbConn then orbConn:Disconnect() orbConn = nil end
    orbitEnabled = false
    local hum = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum:ChangeState(Enum.HumanoidStateType.GettingUp) end
end

-- Void Pattern Generator
local function getVoidSpamDelta(dt)
    local xp, xn = voidConfig.voidXPos, voidConfig.voidXNeg
    local yp, yn = voidConfig.voidYPos, voidConfig.voidYNeg
    local zp, zn = voidConfig.voidZPos, voidConfig.voidZNeg
    local ax, ay, az = voidConfig.voidAxisX, voidConfig.voidAxisY, voidConfig.voidAxisZ
    local p = voidConfig.voidPattern
    if p == "spiral" then
        voidSpiralAngle = voidSpiralAngle + 0.35
        return Vector3.new(
            ax and math.cos(voidSpiralAngle) * (xp + xn) / 2 or 0,
            ay and math.sin(voidSpiralAngle * 0.6) * (yp + yn) / 2 or 0,
            az and math.sin(voidSpiralAngle) * (zp + zn) / 2 or 0
        )
    elseif p == "wave" then
        voidWaveTime = voidWaveTime + dt * 8
        return Vector3.new(
            ax and math.sin(voidWaveTime) * (xp + xn) / 2 or 0,
            ay and math.sin(voidWaveTime * 1.7) * (yp + yn) / 2 or 0,
            az and math.cos(voidWaveTime * 0.9) * (zp + zn) / 2 or 0
        )
    elseif p == "bounce" then
        local step = Vector3.new(
            ax and voidBounceDir.X * (xp + xn) / 3 or 0,
            ay and voidBounceDir.Y * (yp + yn) / 3 or 0,
            az and voidBounceDir.Z * (zp + zn) / 3 or 0
        )
        if math.random() < 0.25 then voidBounceDir.X = -voidBounceDir.X end
        if math.random() < 0.25 then voidBounceDir.Y = -voidBounceDir.Y end
        if math.random() < 0.25 then voidBounceDir.Z = -voidBounceDir.Z end
        return step
    elseif p == "chaos" then
        voidChaosSeeds[1] = (voidChaosSeeds[1] * 1664525 + 1013904223) % 1
        voidChaosSeeds[2] = (voidChaosSeeds[2] * 22695477 + 1) % 1
        voidChaosSeeds[3] = (voidChaosSeeds[3] * 214013 + 2531011) % 1
        return Vector3.new(
            ax and (voidChaosSeeds[1] * (xp + xn) - xn) or 0,
            ay and (voidChaosSeeds[2] * (yp + yn) - yn) or 0,
            az and (voidChaosSeeds[3] * (zp + zn) - zn) or 0
        )
    elseif p == "cross" then
        local tog = (math.floor(tick() * 10)) % 2 == 0
        return Vector3.new(
            ax and (tog and (math.random() * (xp + xn) - xn) or 0) or 0,
            ay and (not tog and (math.random() * (yp + yn) - yn) or 0) or 0,
            az and (tog and (math.random() * (zp + zn) - zn) or 0) or 0
        )
    elseif p == "helix" then
        voidHelixT = voidHelixT + dt * 6
        return Vector3.new(
            ax and math.cos(voidHelixT * 2) * (xp + xn) / 2 or 0,
            ay and math.sin(voidHelixT) * (yp + yn) / 8 or 0,
            az and math.sin(voidHelixT * 2) * (zp + zn) / 2 or 0
        )
    elseif p == "strobe" then
        voidStrobePhase = not voidStrobePhase
        local s = voidStrobePhase and 1 or -1
        return Vector3.new(
            ax and s * xp or 0,
            ay and s * yp or 0,
            az and s * zp or 0
        )
    else -- random
        return Vector3.new(
            ax and (math.random() * (xp + xn) - xn) or 0,
            ay and (math.random() * (yp + yn) - yn) or 0,
            az and (math.random() * (zp + zn) - zn) or 0
        )
    end
end

local function startVoid()
    if voidConn1 then voidConn1:Disconnect() end
    if voidConn2 then voidConn2:Disconnect() end
    if voidConn3 then voidConn3:Disconnect() end
    if voidSpamConn then voidSpamConn:Disconnect() end
    if voidSpamCharConn then voidSpamCharConn:Disconnect() end

    voidSpiralAngle = 0
    voidWaveTime = 0
    voidHelixT = 0
    voidStrobePhase = false
    voidBounceDir = { X = 1, Y = 1, Z = 1 }
    voidChaosSeeds = { math.random(), math.random(), math.random() }

    local voidToggle = false
    voidConn1 = RunService.Heartbeat:Connect(function()
        if not voidEnabled or not getHrp() then return end
        voidToggle = not voidToggle
        local hrp = getHrp()
        local vx, vy, vz = voidConfig.voidX, voidConfig.voidY, voidConfig.voidZ
        if voidToggle then
            hrp.CFrame = CFrame.new(math.random(-vx, vx), vy, math.random(-vz, vz))
        else
            hrp.CFrame = CFrame.new(math.random(vx, vx * 2), -vy, math.random(vz, vz * 2))
        end
        hrp.AssemblyLinearVelocity = Vector3.new(math.random(-1e5, 1e5), math.random(-1e5, 1e5), math.random(-1e5, 1e5))
        hrp.AssemblyAngularVelocity = Vector3.new(math.random(-1e5, 1e5), math.random(-1e5, 1e5), math.random(-1e5, 1e5))
    end)

    voidConn2 = RunService.RenderStepped:Connect(function()
        if not voidEnabled or not getHrp() then return end
        getHrp().CFrame = getHrp().CFrame * CFrame.new(math.random(-50, 50), math.random(-50, 50), math.random(-50, 50))
    end)

    voidConn3 = RunService.Stepped:Connect(function()
        if not voidEnabled or not getHrp() then return end
        if getHrp().Position.Magnitude > 1e7 then
            getHrp().CFrame = CFrame.new(0, voidConfig.voidY, 0)
        end
    end)

    voidSpamCharConn = localplayer.CharacterAdded:Connect(function(ch)
        local root = ch:WaitForChild("HumanoidRootPart")
        local humanoid = ch:WaitForChild("Humanoid")
        task.wait(0.2)
        if voidSpamEnabled and humanoid then
            humanoid:ChangeState(Enum.HumanoidStateType.Physics)
        end
    end)

    local acc, dtBuf = 0, 0
    voidSpamConn = RunService.Heartbeat:Connect(function(dt)
        if not voidSpamEnabled then
            if voidSpamConn then voidSpamConn:Disconnect() voidSpamConn = nil end
            return
        end
        local root = getHrp()
        if not root or not root.Parent then return end
        local humanoid = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid.Health <= 0 then return end
        dtBuf = dtBuf + dt
        acc = acc + dt
        local interval = math.max(voidConfig.voidSpamInterval, 0.005)
        if acc < interval then return end
        acc = acc % interval
        local burst = math.clamp(voidConfig.voidSpamBurst, 1, 20)
        for _ = 1, burst do
            if not root or not root.Parent then break end
            local pos = root.Position
            local look = root.CFrame.LookVector
            local delta = getVoidSpamDelta(dtBuf / burst)
            local newPos
            if voidConfig.voidSmooth then
                newPos = pos:Lerp(pos + delta, math.clamp(voidConfig.voidSmoothAlpha, 0.01, 1))
            else
                newPos = pos + delta
            end
            root.CFrame = CFrame.new(newPos, newPos + look)
        end
        dtBuf = 0
    end)
end

local function stopVoid()
    if voidConn1 then voidConn1:Disconnect() voidConn1 = nil end
    if voidConn2 then voidConn2:Disconnect() voidConn2 = nil end
    if voidConn3 then voidConn3:Disconnect() voidConn3 = nil end
    if voidSpamConn then voidSpamConn:Disconnect() voidSpamConn = nil end
    if voidSpamCharConn then voidSpamCharConn:Disconnect() voidSpamCharConn = nil end
    voidEnabled = false
    voidSpamEnabled = false
end

-- Skin Changer
local function applyskin(c)
    if not (config.profile.skinchanger.enabled and c) then return end
    local h = c:WaitForChild("Humanoid", 5)
    if not h then return end
    local targetId = tonumber(config.profile.skinchanger.userid)
    if not targetId then return end
    pcall(function()
        local model = game:GetService("Players"):CreateHumanoidModelFromUserId(targetId)
        if not model then return end
        for _, obj in ipairs(c:GetChildren()) do
            if obj:IsA("Accessory") or obj:IsA("Shirt") or obj:IsA("Pants") or obj:IsA("BodyColors") or obj:IsA("CharacterMesh") or obj:IsA("ShirtGraphic") then
                obj:Destroy()
            end
        end
        local head = c:FindFirstChild("Head")
        if head then
            local face = head:FindFirstChildOfClass("Decal")
            if face then face:Destroy() end
        end
        for _, obj in ipairs(model:GetChildren()) do
            if obj:IsA("Accessory") or obj:IsA("Shirt") or obj:IsA("Pants") or obj:IsA("BodyColors") or obj:IsA("CharacterMesh") or obj:IsA("ShirtGraphic") then
                obj:Clone().Parent = c
            elseif obj.Name == "Head" then
                local targetFace = obj:FindFirstChildOfClass("Decal")
                if targetFace and head then
                    targetFace:Clone().Parent = head
                end
            end
        end
        model:Destroy()
    end)
end

-- ============================================
-- AIMBOT V2 FUNCTIONS
-- ============================================

-- Find target within FOV
local function findTarget()
    local best, bestD = nil, Options.AimFOV.Value or 300
    local ctr = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local camP = Camera.CFrame.Position
    
    for _, p in ipairs(Players:GetPlayers()) do
        if p == localplayer or not alive(p) then continue end
        
        local ch = p.Character
        if not ch then continue end
        
        local part = getPart(ch, Options.AimPart.Value or "Head")
        if not part then continue end
        
        if dist3(camP, part.Position) > (Options.AimDist.Value or 500) then continue end
        
        if Toggles.AimVisCheck.Value and not isVisible(camP, part.Position) then continue end
        
        local sp, on = Camera:WorldToViewportPoint(part.Position)
        if on then
            local d = (Vector2.new(sp.X, sp.Y) - ctr).Magnitude
            if d < bestD then
                bestD = d
                best = p
            end
        end
    end
    
    return best
end

-- Aim at target with smoothing
local function aimAt(tgt)
    if not tgt or not tgt.Character then return end
    
    local part = getPart(tgt.Character, Options.AimPart.Value or "Head")
    if not part then return end
    
    if Toggles.AimSticky.Value and StickyTarget ~= tgt then
        StickyTarget = tgt
        StickyLocked = true
    end
    
    if Toggles.AimHardLock.Value then
        -- Hard lock with CFrame (instant, 100% accurate)
        pcall(function()
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position)
        end)
        return
    end
    
    -- MouseMoveRel aimbot with smoothing options
    local sp, on = Camera:WorldToViewportPoint(part.Position)
    if not on then return end
    
    local vp = Camera.ViewportSize
    local delta = Vector2.new(sp.X, sp.Y) - Vector2.new(vp.X / 2, vp.Y / 2)
    
    -- Apply smoothing based on selection
    local sm
    if Toggles.AimMouseHard.Value then
        -- Hard lock with mousemoverel (no smoothing)
        sm = 1
    else
        -- Smooth mousemoverel
        sm = Options.AimSm.Value or 5
    end
    
    if Toggles.AimSticky.Value and StickyLocked then
        sm = sm * (1 - (Options.AimStickyStr.Value or 0))
    end
    
    sm = math.clamp(sm, 1, 20)
    mousemoverel(math.floor(delta.X / sm), math.floor(delta.Y / sm))
end

-- Aimbot v2 loop
local function handleAimbotV2()
    if not Toggles.AimbotV2Enabled.Value then return end
    
    local tgt = findTarget()
    if tgt then
        aimAt(tgt)
    elseif Toggles.AimSticky.Value then
        StickyLocked = false
        StickyTarget = nil
    end
end

-- ============================================
-- RAGEBOT V2 FUNCTIONS (TP Under Enemy)
-- ============================================

local function enableNoclip()
    local char = localplayer.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end
end

local function disableNoclip()
    local char = localplayer.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = true
        end
    end
end

local function getClosestEnemy()
    local char = localplayer.Character
    if not char then return nil end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    
    local closest, minDist = nil, math.huge
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localplayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local dist = (root.Position - player.Character.HumanoidRootPart.Position).Magnitude
            if dist < minDist then
                minDist = dist
                closest = player
            end
        end
    end
    
    return closest
end

local function followEnemy()
    if not TPUnderEnemy.enabled or not TPUnderEnemy.lockedY or not TPUnderEnemy.enemyTarget then return end
    
    local char = localplayer.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    
    local enemyChar = TPUnderEnemy.enemyTarget.Character
    if not enemyChar then
        TPUnderEnemy.enemyTarget = getClosestEnemy()
        return
    end
    
    local enemyRoot = enemyChar:FindFirstChild("HumanoidRootPart")
    if not enemyRoot then
        TPUnderEnemy.enemyTarget = getClosestEnemy()
        return
    end
    
    local enemyPos = enemyRoot.Position
    local followPos = Vector3.new(enemyPos.X, TPUnderEnemy.lockedY, enemyPos.Z)
    
    -- Smooth follow
    local currentPos = root.Position
    local lerpPos = currentPos:lerp(followPos, 0.3)
    root.CFrame = CFrame.new(lerpPos.X, TPUnderEnemy.lockedY, lerpPos.Z) * root.CFrame.Rotation
end

local function toggleTPUnderEnemy()
    if TPUnderEnemy.enabled then
        -- TURN OFF: Return to start position
        if TPUnderEnemy.startPosition then
            local char = localplayer.Character
            if char then
                local root = char:FindFirstChild("HumanoidRootPart")
                if root then
                    root.CFrame = CFrame.new(TPUnderEnemy.startPosition) * root.CFrame.Rotation
                end
            end
        end
        
        disableNoclip()
        if TPUnderEnemy.connection then
            TPUnderEnemy.connection:Disconnect()
            TPUnderEnemy.connection = nil
        end
        
        TPUnderEnemy.enabled = false
        Library:Notify({Title = "TP Under", Description = "Disabled - Returned to start", Time = 3})
        
    else
        -- TURN ON: Save start pos, TP under enemy, lock Y
        local char = localplayer.Character
        if not char then 
            Library:Notify({Title = "TP Under", Description = "No character found!", Time = 3})
            return
        end
        
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then
            Library:Notify({Title = "TP Under", Description = "No root part found!", Time = 3})
            return
        end
        
        TPUnderEnemy.startPosition = root.Position
        
        local enemy = getClosestEnemy()
        if not enemy or not enemy.Character or not enemy.Character:FindFirstChild("HumanoidRootPart") then
            Library:Notify({Title = "TP Under", Description = "No enemy found!", Time = 3})
            return
        end
        
        TPUnderEnemy.enemyTarget = enemy
        local enemyPos = enemy.Character.HumanoidRootPart.Position
        
        -- TP -7.5 under enemy
        local dropPos = Vector3.new(enemyPos.X, enemyPos.Y - 7.5, enemyPos.Z)
        root.CFrame = CFrame.new(dropPos) * root.CFrame.Rotation
        
        -- Lock Y at this height
        TPUnderEnemy.lockedY = dropPos.Y
        
        enableNoclip()
        TPUnderEnemy.connection = RunService.Heartbeat:Connect(followEnemy)
        
        TPUnderEnemy.enabled = true
        Library:Notify({Title = "TP Under", Description = "Enabled - Following enemy (Y locked)", Time = 3})
    end
    
    if TPUnderEnemy.toggle then
        TPUnderEnemy.toggle:Set(TPUnderEnemy.enabled)
    end
end

-- ============================================
-- DEVICE SPOOFER FUNCTIONS
-- ============================================

local function findSetControlsRemote()
    local ok, obj = pcall(function()
        local remotes = ReplicatedStorage:FindFirstChild("Remotes")
        if not remotes then return nil end
        local replication = remotes:FindFirstChild("Replication")
        if not replication then return nil end
        local fighter = replication:FindFirstChild("Fighter")
        if not fighter then return nil end
        return fighter:FindFirstChild("SetControls")
    end)
    if ok then return obj end
    return nil
end

local function sendDeviceSpoofer()
    if not Toggles.DeviceSpooferOn or not Toggles.DeviceSpooferOn.Value then return end
    
    local deviceType = Options.DeviceSpooferType.Value
    if not deviceType then return end
    
    local MAP = {
        PC = "MouseKeyboard",
        Phone = "Touch",
        Controller = "Gamepad",
        VR = "VR",
    }
    
    local mapped = MAP[deviceType] or deviceType
    
    if DeviceSpooferRemoteCache == nil then
        DeviceSpooferRemoteCache = findSetControlsRemote()
    end
    
    if DeviceSpooferRemoteCache == nil then return end
    
    if DeviceSpooferLastSent == mapped then return end
    
    pcall(function()
        DeviceSpooferRemoteCache:FireServer(mapped)
    end)
    
    DeviceSpooferLastSent = mapped
end

-- ============================================
-- SKYBOX FUNCTIONS
-- ============================================

local SkyboxPresets = {
    {
        Name = "Purple Night",
        IDs = {
            SkyboxBk = "rbxassetid://5346760450",
            SkyboxDn = "rbxassetid://5346760689",
            SkyboxFt = "rbxassetid://5346760919",
            SkyboxLf = "rbxassetid://5346761102",
            SkyboxRt = "rbxassetid://5346761335",
            SkyboxUp = "rbxassetid://5346761509",
        }
    },
    {
        Name = "SpongeBob",
        IDs = {
            SkyboxBk = "rbxassetid://15962101128",
            SkyboxDn = "rbxassetid://15970246218",
            SkyboxFt = "rbxassetid://15962101128",
            SkyboxLf = "rbxassetid://15962101128",
            SkyboxRt = "rbxassetid://15962101128",
            SkyboxUp = "rbxassetid://15962901054",
        }
    },
    {
        Name = "Sunset",
        IDs = {
            SkyboxBk = "rbxassetid://35268852",
            SkyboxDn = "rbxassetid://35268837",
            SkyboxFt = "rbxassetid://35268884",
            SkyboxLf = "rbxassetid://35268868",
            SkyboxRt = "rbxassetid://35268872",
            SkyboxUp = "rbxassetid://35268877",
        }
    },
    {
        Name = "Earth",
        IDs = {
            SkyboxBk = "rbxassetid://166509999",
            SkyboxDn = "rbxassetid://166510057",
            SkyboxFt = "rbxassetid://166510116",
            SkyboxLf = "rbxassetid://166510092",
            SkyboxRt = "rbxassetid://166510131",
            SkyboxUp = "rbxassetid://166510114",
        }
    },
    {
        Name = "Purple Nebula",
        IDs = {
            SkyboxBk = "rbxassetid://129876530632297",
            SkyboxDn = "rbxassetid://108406529909981",
            SkyboxFt = "rbxassetid://104400530594543",
            SkyboxLf = "rbxassetid://73372229972523",
            SkyboxRt = "rbxassetid://87408857415924",
            SkyboxUp = "rbxassetid://137817405681365",
        }
    },
    {
        Name = "Saturn",
        IDs = {
            SkyboxBk = "rbxassetid://1898724755",
            SkyboxDn = "rbxassetid://1898727189",
            SkyboxFt = "rbxassetid://1898722814",
            SkyboxLf = "rbxassetid://1898729298",
            SkyboxRt = "rbxassetid://1898741025",
            SkyboxUp = "rbxassetid://1898736761",
        }
    },
    {
        Name = "Night Sky",
        IDs = {
            SkyboxBk = "rbxassetid://159345665",
            SkyboxDn = "rbxassetid://159345711",
            SkyboxFt = "rbxassetid://159345789",
            SkyboxLf = "rbxassetid://159345836",
            SkyboxRt = "rbxassetid://159345884",
            SkyboxUp = "rbxassetid://159345925",
        }
    },
    {
        Name = "Clouds",
        IDs = {
            SkyboxBk = "rbxassetid://169776713",
            SkyboxDn = "rbxassetid://169776790",
            SkyboxFt = "rbxassetid://169776854",
            SkyboxLf = "rbxassetid://169776934",
            SkyboxRt = "rbxassetid://169777029",
            SkyboxUp = "rbxassetid://169777119",
        }
    },
    {
        Name = "Desert",
        IDs = {
            SkyboxBk = "rbxassetid://159452169",
            SkyboxDn = "rbxassetid://159452199",
            SkyboxFt = "rbxassetid://159452235",
            SkyboxLf = "rbxassetid://159452276",
            SkyboxRt = "rbxassetid://159452315",
            SkyboxUp = "rbxassetid://159452346",
        }
    },
}

local SkyboxNames = {} for _,p in ipairs(SkyboxPresets) do table.insert(SkyboxNames, p.Name) end

local currentSkybox = nil

local function applySkybox(name)
    if not name then return end
    local preset
    for _, p in ipairs(SkyboxPresets) do
        if p.Name == name then
            preset = p
            break
        end
    end
    if not preset then return end
    
    local sky = Lighting:FindFirstChild("Sky")
    if not sky then
        sky = Instance.new("Sky")
        sky.Parent = Lighting
    end
    
    for key, id in pairs(preset.IDs) do
        sky[key] = id
    end
    
    currentSkybox = name
end

local function resetSkybox()
    local sky = Lighting:FindFirstChild("Sky")
    if sky then
        sky:Destroy()
    end
    currentSkybox = nil
end

-- ============================================
-- COMBAT FUNCTIONS (Original)
-- ============================================

-- Aimbot (Original)
local function handleAimbot()
    if not aimbotEnabled then return end
    local cl = getClosest()
    local hrp = getHrp()
    local char = localplayer.Character
    if cl and cl.Character and cl.Character:FindFirstChild("Head") and hrp and char then
        local hd = cl.Character.Head
        local cam = workspace.CurrentCamera
        cam.CFrame = CFrame.lookAt(cam.CFrame.Position, hd.Position)
        local t = char:FindFirstChildOfClass("Tool")
        if t then t:Activate() end
        if tick() - lastShootTime > 0.05 then
            lastShootTime = tick()
            pcall(function()
                if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
                    local center = cam.ViewportSize / 2
                    if firetouchtap then firetouchtap(center) elseif touchtap then touchtap(center) end
                else
                    if mouse1click then mouse1click() else VirtualUser:ClickButton1(Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)) end
                end
            end)
        end
    end
end

local function startAimbot()
    RunService:BindToRenderStep("CombatAimbot", Enum.RenderPriority.Camera.Value + 1, handleAimbot)
end

local function stopAimbot()
    RunService:UnbindFromRenderStep("CombatAimbot")
end

-- Silent Aim
local phem4 = Drawing.new("Circle")
phem4.Visible = SilentAimConfig.ShowFOV
phem4.Radius = SilentAimConfig.FOVRadius
phem4.Color = Color3.fromRGB(255, 255, 255)
phem4.Thickness = 1
phem4.Filled = false

local phem7 = require(ReplicatedStorage.Modules.Utility)
local phem8 = phem7.Raycast

local function phem9()
    local phem10 = Vector2.new(workspace.CurrentCamera.ViewportSize.X / 2, workspace.CurrentCamera.ViewportSize.Y / 2)
    local phem11 = nil
    local phem12 = SilentAimConfig.FOVRadius
    for phem13, phem14 in CollectionService:GetTagged("Entity") do
        if phem14 == localplayer.Character then continue end
        local phem15 = phem14:FindFirstChild(SilentAimConfig.HitPart, true)
        if not phem15 or not phem15:IsA("BasePart") then continue end
        local phem16, phem17 = workspace.CurrentCamera:WorldToViewportPoint(phem15.Position)
        if not phem17 then continue end
        local phem18 = (phem10 - Vector2.new(phem16.X, phem16.Y)).Magnitude
        if phem18 < phem12 then
            phem12 = phem18
            phem11 = phem15
        end
    end
    return phem11
end

local function setupSilentAim()
    if not silentAimEnabled then return end
    phem7.Raycast = function(self, phem19, phem20, phem21, phem22, phem23, phem24)
        if type(phem21) ~= "number" or phem21 < 100 then
            return phem8(self, phem19, phem20, phem21, phem22, phem23, phem24)
        end
        local phem25 = phem9()
        if not phem25 then
            return phem8(self, phem19, phem20, phem21, phem22, phem23, phem24)
        end
        local phem26 = phem25.Position
        local phem27 = (phem26 - phem19).Unit
        local phem28 = (phem26 - phem19).Magnitude
        if phem28 > phem21 then
            phem28 = phem21
            phem26 = phem19 + (phem27 * phem21)
        end
        return {
            Position = phem26,
            Distance = phem28,
            Instance = phem25,
            Material = phem25.Material,
            Normal = -phem27
        }
    end
end

local function removeSilentAim()
    phem7.Raycast = phem8
end

-- ============================================
-- BYPASS FUNCTIONS
-- ============================================

-- Slingshot Bypass
local function startSlingRage()
    if slingRageConn then slingRageConn:Disconnect() end
    slingProjA = workspace.ChildAdded:Connect(function(o)
        if not o:IsA("BasePart") then return end
        if o.Name == "CoreProjectile" then slingProjs[o] = true
        elseif o.Name == "Part" then task.defer(function()
            if o and o.Parent and o.AssemblyLinearVelocity.Magnitude > 50 then slingProjs[o] = true end
        end) end
    end)
    slingProjB = workspace.ChildRemoved:Connect(function(o) slingProjs[o] = nil end)
    slingRageConn = RunService.Heartbeat:Connect(function()
        if not slingEnabled then return end
        pcall(function()
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= localplayer and p.Character then
                    local h = p.Character:FindFirstChild("HumanoidRootPart")
                    if h then h.CFrame = slingTarget; h.AssemblyLinearVelocity = Vector3.zero; h.AssemblyAngularVelocity = Vector3.zero end
                end
            end
            for _, o in pairs(workspace:GetChildren()) do
                if o.Name == "CoreProjectile" and o:IsA("BasePart") then
                    o.CFrame = slingTarget; o.AssemblyLinearVelocity = Vector3.zero
                end
            end
            for p in pairs(slingProjs) do
                if p and p.Parent then p.CFrame = slingTarget; p.AssemblyLinearVelocity = Vector3.zero
                else slingProjs[p] = nil end
            end
        end)
    end)
end

-- Daggers Bypass
local function setupDaggerBypass()
    if oldFireServer then return end
    oldFireServer = hookfunction(Instance.new("RemoteEvent").FireServer, newcclosure(function(self, ...)
        if not checkcaller() and daggerEnabled then
            local n, a = self.Name:lower(), table.concat({ ... }, " "):lower()
            if (n:find("dagger") or n:find("knife") or n:find("throw") or n:find("blade"))
            and not (a:find(localplayer.Name:lower()) or a:find("owner")) then
                return
            end
        end
        return oldFireServer(self, ...)
    end))
end

local function removeDaggerBypass()
    if oldFireServer then
        local remoteEvent = Instance.new("RemoteEvent")
        local original = remoteEvent.FireServer
        hookfunction(Instance.new("RemoteEvent").FireServer, original)
        oldFireServer = nil
    end
end

-- ============================================
-- AC BYPASS (FULL)
-- ============================================

local function setupACBypass()
    local _stbl; _stbl = hookfunction(getrenv().setmetatable, newcclosure(function(tbl, mt)
        if mt and typeof(mt) == "table" and rawget(mt, "__mode") == "kv" then
            local tr = debug.traceback()
            if tr:find("MiscellaneousController") then
                return _stbl({1,2,3}, {})
            end
        end
        return _stbl(tbl, mt)
    end))

    coroutine.wrap(function()
        pcall(function()
            local function _proc(o)
                pcall(function()
                    if o:IsA("LocalScript") or o:IsA("ModuleScript") then
                        local _s, nm = pcall(function() return o.Name:lower() end)
                        if not _s or not nm then return end
                        local _tags = {"anticheat","ac","detection","ban","kick","security","moderation"}
                        for _i = 1, #_tags do
                            if nm:find(_tags[_i]) then
                                pcall(function() o.Disabled = true end)
                                break
                            end
                        end
                    end
                end)
            end
            pcall(function()
                local _desc = game:GetDescendants()
                for _i = 1, #_desc do _proc(_desc[_i]) end
            end)
            pcall(function() game.DescendantAdded:Connect(_proc) end)
        end)
        pcall(function()
            local _nc = game:GetService("NetworkClient")
            if not _nc then return end
            _nc.ChildAdded:Connect(function(ch)
                pcall(function()
                    local _ok, _n = pcall(function() return ch.Name:lower() end)
                    if _ok and _n then
                        if _n:find("anticheat") or _n:find("detection") then
                            pcall(function() ch:Destroy() end)
                        end
                    end
                end)
            end)
        end)
    end)()

    local _fakeEv
    pcall(function()
        _fakeEv = Instance.new("RemoteEvent")
        _fakeEv.Name = "ClientAlert"
        _fakeEv.Parent = localplayer
    end)

    pcall(function()
        local _rf = game:GetService("ReplicatedFirst")
        local _tgt = _rf:WaitForChild("LocalScript3", 10)
        local _ct = 0
        local _gc = getgc(false)
        for _i = 1, #_gc do
            local _fn = _gc[_i]
            if type(_fn) ~= "function" then continue end
            local _ok1, _env = pcall(getfenv, _fn)
            if not _ok1 or type(_env) ~= "table" then continue end
            local _ok2, _scr = pcall(function() return rawget(_env, "script") end)
            if not _ok2 or not _scr or typeof(_scr) ~= "Instance" then continue end
            local _ok3, _ss = pcall(tostring, _scr)
            if not _ok3 then continue end
            if not (_scr == _tgt or (type(_ss) == "string" and _ss:find("LoadingScreen"))) then continue end
            local _ok4, _consts = pcall(debug.getconstants, _fn)
            if not _ok4 or type(_consts) ~= "table" then continue end
            for _j = 1, #_consts do
                local _c = _consts[_j]
                if type(_c) == "string" and (_c:find("TakeTheL") or _c:find("ban") or _c:find("kick")) then
                    pcall(function()
                        hookfunction(_fn, function() end)
                        _ct += 1
                    end)
                    break
                end
            end
        end
    end)
end

-- ============================================
-- SKINCHANGER (FULL)
-- ============================================

local function setupSkinchanger()
    if not skinchangerEnabled then return end
    
    local _plrs    = game:GetService("Players")
    local _rs      = game:GetService("ReplicatedStorage")
    local _http    = game:GetService("HttpService")
    local _run     = game:GetService("RunService")
    local _ws      = game:GetService("Workspace")
    local _lp      = _plrs.LocalPlayer
    local _pscripts = _lp.PlayerScripts
    local _ctrl    = _pscripts.Controllers
    local _mods    = _rs:WaitForChild("Modules", 10)

    local _enumLib = require(_mods:WaitForChild("EnumLibrary", 10))
    if _enumLib then pcall(function() _enumLib:WaitForEnumBuilder() end) end

    local _cosLib  = require(_mods:WaitForChild("CosmeticLibrary", 10))
    local _itmLib  = require(_mods:WaitForChild("ItemLibrary", 10))
    local _datCtrl = require(_ctrl:WaitForChild("PlayerDataController", 10))

    local _eq, _favs = {}, {}
    local _buildingWep, _viewProf = nil, nil
    local _lastWep = nil
    local _fakeInv = {}

    local function _mkCosmetic(nm, ctype, opts)
        local _base = _cosLib.Cosmetics[nm]
        if not _base then return nil end
        local _d = {}
        for k, v in pairs(_base) do _d[k] = v end
        _d.Name = nm
        _d.Type = _d.Type or ctype
        _d.Seed = _d.Seed or math.random(1, 1000000)
        if _enumLib then
            local _s, _eid = pcall(_enumLib.ToEnum, _enumLib, nm)
            if _s and _eid then
                _d.Enum = _eid
                _d.ObjectID = _d.ObjectID or _eid
            end
        end
        if opts then
            if opts.inverted ~= nil then _d.Inverted = opts.inverted end
            if opts.favoritesOnly ~= nil then _d.OnlyUseFavorites = opts.favoritesOnly end
        end
        return _d
    end

    -- Skinchanger config as .json (default)
    local _cfgFile = "PAWN/Rivals/Skinchanger/skins.json"
    local _saveLock = false

    local function _stripForSave()
        local _out = {}
        for wn, cos in pairs(_eq) do
            _out[wn] = {}
            for ct, cd in pairs(cos) do
                if cd and cd.Name then
                    _out[wn][ct] = {
                        Name = cd.Name,
                        Inverted = cd.Inverted,
                        OnlyUseFavorites = cd.OnlyUseFavorites
                    }
                end
            end
        end
        return { equipped = _out, favorites = _favs }
    end

    local function _loadCfg()
        if not isfile or not readfile then return end
        local _ok1, _ex = pcall(isfile, _cfgFile)
        if not _ok1 or not _ex then return end
        local _ok2, _raw = pcall(readfile, _cfgFile)
        if not _ok2 or not _raw or _raw == "" then return end
        local _ok3, _dec = pcall(_http.JSONDecode, _http, _raw)
        if not _ok3 or not _dec then return end
        if _dec.favorites then
            _favs = _dec.favorites
        end
        if _dec.equipped then
            _eq = {}
            local _cnt = 0
            for wn, cos in pairs(_dec.equipped) do
                _eq[wn] = {}
                for ct, sd in pairs(cos) do
                    if sd and sd.Name then
                        if _cosLib.Cosmetics[sd.Name] then
                            local _cloned = _mkCosmetic(sd.Name, ct, {
                                inverted = sd.Inverted,
                                favoritesOnly = sd.OnlyUseFavorites
                            })
                            if _cloned then
                                _eq[wn][ct] = _cloned
                                _cnt += 1
                            end
                        end
                    end
                end
                if not next(_eq[wn]) then _eq[wn] = nil end
            end
        end
    end

    local function _saveCfg()
        if not writefile or _saveLock then return end
        _saveLock = true
        task.spawn(function()
            task.wait(1)
            local _payload = _stripForSave()
            local _ok, _enc = pcall(_http.JSONEncode, _http, _payload)
            if _ok then
                pcall(writefile, _cfgFile, _enc)
            end
            _saveLock = false
        end)
    end

    _loadCfg()

    local _cosTypes = {"Skin","Wrap","Charm","Dance","Emote"}
    local function _isCosType(cosObj)
        if not cosObj then return false end
        for _, t in ipairs(_cosTypes) do
            if cosObj.Type == t then return true end
        end
        return false
    end

    _cosLib.OwnsCosmeticNormally = function(self, inv, nm, wep)
        local c = _cosLib.Cosmetics[nm]
        if c and c.Type == "Skin" then return true end
        return false
    end
    _cosLib.OwnsCosmeticUniversally = function(self, inv, nm, wep)
        local c = _cosLib.Cosmetics[nm]
        if c and c.Type == "Skin" then return true end
        return false
    end
    _cosLib.OwnsCosmeticForWeapon = function(self, inv, nm, wep)
        local c = _cosLib.Cosmetics[nm]
        if c and c.Type == "Skin" then return true end
        return false
    end

    local _origOwns = _cosLib.OwnsCosmetic
    _cosLib.OwnsCosmetic = function(self, inv, nm, wep)
        if nm:find("MISSING_") or nm == "Bubble Gun" then
            return _origOwns(self, inv, nm, wep)
        end
        local c = _cosLib.Cosmetics[nm]
        if c and _isCosType(c) then return true end
        return _origOwns(self, inv, nm, wep)
    end

    local _origGet = _datCtrl.Get
    _datCtrl.Get = function(self, key)
        local _val = _origGet(self, key)
        if key == "CosmeticInventory" then
            local _prx = {}
            if _val then
                for k, v in pairs(_val) do
                    local c = _cosLib.Cosmetics[k]
                    if c and _isCosType(c) then _prx[k] = v end
                end
            end
            return setmetatable(_prx, {
                __index = function(t, k)
                    local c = _cosLib.Cosmetics[k]
                    if c and _isCosType(c) then return true end
                    return nil
                end
            })
        end
        if key == "FavoritedCosmetics" then
            local _res = _val and table.clone(_val) or {}
            for wep, fv in pairs(_favs) do
                _res[wep] = _res[wep] or {}
                for nm, isFav in pairs(fv) do
                    local c = _cosLib.Cosmetics[nm]
                    if c and _isCosType(c) then
                        _res[wep][nm] = isFav
                    end
                end
            end
            return _res
        end
        return _val
    end

    local _origGetWep = _datCtrl.GetWeaponData
    _datCtrl.GetWeaponData = function(self, wn)
        local _d = _origGetWep(self, wn)
        if not _d then return nil end
        local _m = {}
        for k, v in pairs(_d) do _m[k] = v end
        _m.Name = wn
        if _eq[wn] then
            for ct, cd in pairs(_eq[wn]) do
                _m[ct] = cd
            end
        end
        return _m
    end

    local _fightCtrl
    pcall(function()
        _fightCtrl = require(_ctrl:WaitForChild("FighterController", 10))
    end)

    if hookmetamethod then
        local _remotes   = _rs:FindFirstChild("Remotes")
        local _dataRem   = _remotes and _remotes:FindFirstChild("Data")
        local _equipRem  = _dataRem and _dataRem:FindFirstChild("EquipCosmetic")
        local _favRem    = _dataRem and _dataRem:FindFirstChild("FavoriteCosmetic")
        local _repRem    = _remotes and _remotes:FindFirstChild("Replication")
        local _fightRem  = _repRem and _repRem:FindFirstChild("Fighter")
        local _useItmRem = _fightRem and _fightRem:FindFirstChild("UseItem")

        if _equipRem then
            local _onc
            _onc = hookmetamethod(game, "__namecall", function(self, ...)
                if getnamecallmethod() ~= "FireServer" then
                    return _onc(self, ...)
                end
                local _a = {...}

                if _useItmRem and self == _useItmRem then
                    local _oid = _a[1]
                    if _fightCtrl then
                        pcall(function()
                            local _f = _fightCtrl:GetFighter(_lp)
                            if _f and _f.Items then
                                for _, itm in pairs(_f.Items) do
                                    if itm:Get("ObjectID") == _oid then
                                        _lastWep = itm.Name
                                        break
                                    end
                                end
                            end
                        end)
                    end
                end

                if self == _equipRem then
                    local _wn   = _a[1]
                    local _ct   = _a[2]
                    local _cn   = _a[3]
                    local _opts = _a[4] or {}
                    if _cn and _cn ~= "None" and _cn ~= "" then
                        local _inv = _datCtrl:Get("CosmeticInventory")
                        if _inv and rawget(_inv, _cn) then
                            return _onc(self, ...)
                        end
                    end
                    _eq[_wn] = _eq[_wn] or {}
                    if not _cn or _cn == "None" or _cn == "" then
                        _eq[_wn][_ct] = nil
                        if not next(_eq[_wn]) then _eq[_wn] = nil end
                    else
                        local _cloned = _mkCosmetic(_cn, _ct, {
                            inverted = _opts.IsInverted,
                            favoritesOnly = _opts.OnlyUseFavorites
                        })
                        if _cloned then _eq[_wn][_ct] = _cloned end
                    end
                    task.defer(function()
                        pcall(function() _datCtrl.CurrentData:Replicate("WeaponInventory") end)
                    end)
                    _saveCfg()
                    return
                end

                if self == _favRem then
                    local _cos = _cosLib.Cosmetics[_a[2]]
                    if _cos then
                        _favs[_a[1]] = _favs[_a[1]] or {}
                        _favs[_a[1]][_a[2]] = _a[3] or nil
                        task.spawn(function()
                            pcall(function() _datCtrl.CurrentData:Replicate("FavoritedCosmetics") end)
                        end)
                        _saveCfg()
                    end
                    return
                end

                return _onc(self, ...)
            end)
        end
    end

    local _cliItem
    pcall(function()
        _cliItem = require(_lp.PlayerScripts.Modules.ClientReplicatedClasses.ClientFighter.ClientItem)
    end)

    if _cliItem and _cliItem._CreateViewModel then
        local _origCVM = _cliItem._CreateViewModel
        _cliItem._CreateViewModel = function(self, vmRef)
            local _wn  = self.Name
            local _wp  = self.ClientFighter and self.ClientFighter.Player
            _buildingWep = (_wp == _lp) and _wn or nil
            if _wp == _lp and _eq[_wn] then
                local _dk = self:ToEnum("Data")
                if vmRef[_dk] then
                    if _eq[_wn].Skin then
                        vmRef[_dk][self:ToEnum("Skin")] = _eq[_wn].Skin
                        vmRef[_dk][self:ToEnum("Name")] = _eq[_wn].Skin.Name
                    end
                    if _eq[_wn].Charm then vmRef[_dk][self:ToEnum("Charm")] = _eq[_wn].Charm end
                    if _eq[_wn].Wrap  then vmRef[_dk][self:ToEnum("Wrap")]  = _eq[_wn].Wrap  end
                elseif vmRef.Data then
                    if _eq[_wn].Skin  then vmRef.Data.Skin  = _eq[_wn].Skin; vmRef.Data.Name = _eq[_wn].Skin.Name end
                    if _eq[_wn].Charm then vmRef.Data.Charm = _eq[_wn].Charm end
                    if _eq[_wn].Wrap  then vmRef.Data.Wrap  = _eq[_wn].Wrap  end
                end
            end
            local _r = _origCVM(self, vmRef)
            _buildingWep = nil
            return _r
        end
    end

    local _vmMod = _lp.PlayerScripts.Modules.ClientReplicatedClasses.ClientFighter.ClientItem:FindFirstChild("ClientViewModel")
    if _vmMod then
        local _CVM = require(_vmMod)
        local _origNew = _CVM.new
        _CVM.new = function(repData, cliItm)
            local _wp  = cliItm.ClientFighter and cliItm.ClientFighter.Player
            local _wn  = _buildingWep or cliItm.Name
            if _wp == _lp and _eq[_wn] then
                local _RC  = require(_rs.Modules.ReplicatedClass)
                local _dk  = _RC:ToEnum("Data")
                repData[_dk] = repData[_dk] or {}
                local _cos = _eq[_wn]
                if _cos.Skin  then repData[_dk][_RC:ToEnum("Skin")]  = _cos.Skin  end
                if _cos.Charm then repData[_dk][_RC:ToEnum("Charm")] = _cos.Charm end
                if _cos.Wrap  then repData[_dk][_RC:ToEnum("Wrap")]  = _cos.Wrap  end
            end
            return _origNew(repData, cliItm)
        end
    end
    
    setupACBypass()
end

-- ============================================
-- RAGEBOT (FULL) - Original
-- ============================================

local function setupRagebot()
    if RagebotInstance then return end
    
    local success, result = pcall(function()
        local Modules = require(ReplicatedStorage:WaitForChild("Modules"))
        local CONSTANTS = require(Modules:WaitForChild("CONSTANTS"))
        local utility = require(Modules:WaitForChild("utility"))
        local ClientFighter = require(localplayer.PlayerScripts.Controllers.ClientFighter)
        
        local Remotes = require(ReplicatedStorage:WaitForChild("Remotes"))
        local Replication = Remotes:WaitForChild("Replication")
        local FighterRemote = Remotes:WaitForChild("Fighter")
        UseItemRemote = FighterRemote:WaitForChild("UseItem")
        
        local IS_PRIVATE_SERVER = game.PlaceId == CONSTANTS.IS_PRIVATE_SERVER
        
        local Ragebot = {}
        Ragebot.__index = Ragebot
        
        local function randomUnitVector()
            return Random.new():NextUnitVector()
        end
        
        local function generateGUID()
            return HttpService:GenerateGUID(false)
        end
        
        function Ragebot.new()
            local self = setmetatable({}, Ragebot)
            
            self.characters = {}
            self.duelCache = {}
            self.priorities = {}
            self.voidedPlayers = {}
            
            self.attackNum = 0
            self.heavyAttackNum = 0
            self.reloadCooldown = 0
            self.lastAttack = 0
            self.attackThread = nil
            self.reloadThreads = {}
            
            self.desync = {
                enabled = false,
                pitch = 0,
                yaw = 0,
                customPitch = 0,
                customYaw = 0,
                floorHide = false,
                physicsRep = nil,
            }
            
            self.status = {
                enabled = false,
                text = "",
                weapon = nil,
            }
            
            self.events = {
                force_cframe_change = Instance.new("BindableEvent"),
                ragebot_status = Instance.new("BindableEvent"),
            }
            
            self:trackCharacters()
            self:setupValidation()
            self:setupAntiAim()
            self:setupVoidPosition()
            self:setupVoidSpam()
            self:setupPriorityTargeting()
            self:setupIndicator()
            
            RunService.RenderStepped:Connect(function()
                if not Toggles.ragebot_enabled.Value then
                    self.status.enabled = false
                    return
                end
                self.status.enabled = true
            end)
            
            RunService.Heartbeat:Connect(function()
                if Toggles.ragebot_enabled.Value and Toggles.ragebot_void_spam.Value then
                    if self.attackThread and coroutine.status(self.attackThread) ~= "dead" then
                        return
                    end
                    self.attackThread = task.spawn(function()
                        self:voidLoop()
                    end)
                end
            end)
            
            return self
        end
        
        function Ragebot:trackCharacters()
            local function add(plr, char)
                self.characters[plr] = char
                self.duelCache[plr] = cloneref(char)
            end
            local function remove(plr)
                self.characters[plr] = nil
                self.duelCache[plr] = nil
                self.priorities[plr] = nil
                self.voidedPlayers[plr] = nil
            end
            local function hook(plr)
                if plr.Character then add(plr, plr.Character) end
                plr.CharacterAdded:Connect(function(char) add(plr, char) end)
                plr.CharacterRemoving:Connect(function() remove(plr) end)
            end
            for _, plr in ipairs(Players:GetPlayers()) do hook(plr) end
            Players.PlayerAdded:Connect(hook)
        end
        
        function Ragebot:setupValidation()
            local function hasFlag(char, name)
                local flag = char and char:FindFirstChild(name)
                return flag ~= nil
            end
            
            function self:isAlly(char)
                local flag = char and char:FindFirstChild("_is_ally")
                return flag ~= nil and flag.Value == true
            end
            
            function self:isAlive(char)
                local hum = char and char:FindFirstChild("Humanoid")
                return hum ~= nil and hum.Health > 0
            end
            
            function self:getClientFighter(char)
                local client = char and char:FindFirstChild("ClientFighter")
                return client or (char and char:GetAttribute("client_fighter"))
            end
            
            function self:getHitbox(char)
                local head = char and (char:FindFirstChild("HitboxHead") or char:FindFirstChild("Head"))
                return head or (char and char:FindFirstChild("HumanoidRootPart"))
            end
            
            function self:validateTarget(char)
                if not char then return false end
                if self:isAlly(char) then return false end
                if not self:isAlive(char) then return false end
                if not self:getClientFighter(char) then return false end
                if not hasFlag(char, "Health") then return false end
                return true
            end
        end
        
        function Ragebot:setupAntiAim()
            local self = self
            
            function self:applyDesync(cframe, hrp, rep)
                if rep then
                    rep.CFrame = cframe
                end
                if hrp then
                    self.events.force_cframe_change:Fire(hrp, cframe)
                end
            end
            
            function self:unbindAntiAim()
                pcall(function()
                    RunService:UnbindFromRenderStep("RagebotAntiAim")
                end)
            end
            
            function self:desyncCFrame(hrp)
                local base = hrp.CFrame
                local yaw = math.rad(self.desync.yaw)
                local pitch = math.rad(self.desync.pitch)
                local customYaw = math.rad(self.desync.customYaw)
                local customPitch = math.rad(self.desync.customPitch)
                return CFrame.new(base.Position)
                    * CFrame.Angles(0, yaw + customYaw, 0)
                    * CFrame.Angles(pitch + customPitch, 0, 0)
            end
            
            RunService:BindToRenderStep("RagebotAntiAim", Enum.RenderPriority.Camera.Value, function()
                if not Toggles.ragebot_enabled.Value then
                    self:unbindAntiAim()
                    return
                end
                local character = localplayer.Character
                if not character then return end
                local hrp = character:FindFirstChild("HumanoidRootPart")
                if not hrp then return end
                
                self.desync.enabled = Toggles.anti_aim_enabled.Value
                self.desync.pitch = Options.anti_aim_pitch.Value
                self.desync.yaw = Options.anti_aim_yaw.Value
                self.desync.customPitch = Options.anti_aim_custom_pitch.Value
                self.desync.customYaw = Options.anti_aim_custom_yaw.Value
                self.desync.floorHide = Toggles.anti_aim_floor_hide.Value
                
                local rep = character:FindFirstChild("PhysicsRepRootPart") or hrp
                self.desync.physicsRep = rep
                
                if not self.desync.enabled then
                    rep.CFrame = hrp.CFrame
                    return
                end
                
                if self.desync.floorHide and hrp.Position.Y < 8 then
                    self:applyDesync(hrp.CFrame * CFrame.new(0, -3, 0), hrp, rep)
                    return
                end
                
                self:applyDesync(self:desyncCFrame(hrp), hrp, rep)
            end)
        end
        
        function Ragebot:setupVoidPosition()
            local self = self
            local cache = {}
            
            local function collectBarriers()
                local barriers = {}
                local map = workspace:FindFirstChild("Map")
                local barrierFolder = map and map:FindFirstChild("Barriers")
                if barrierFolder then
                    for _, part in ipairs(barrierFolder:GetChildren()) do
                        if part:IsA("BasePart") then
                            table.insert(barriers, part)
                        end
                    end
                end
                return barriers
            end
            
            local function collectSpawns()
                local positions = {}
                local spawns = workspace:FindFirstChild("Spawns")
                if not spawns then return positions end
                for _, obj in ipairs(spawns:GetDescendants()) do
                    if obj:IsA("Model") then
                        local pos = obj:FindFirstChild("Position")
                        if pos and pos:IsA("Vector3Value") then
                            table.insert(positions, pos.Value)
                        end
                    elseif obj:IsA("BasePart") then
                        table.insert(positions, obj.Position)
                    end
                end
                return positions
            end
            
            function self:getVoidPosition()
                local now = tick()
                if cache.expire and now < cache.expire and cache.position then
                    return cache.position
                end
                
                local params = RaycastParams.new()
                params.FilterType = Enum.RaycastFilterType.Whitelist
                params.FilterDescendantsInstances = collectBarriers()
                params.BruteForceAllSlow = true
                
                local candidates = collectSpawns()
                for _, origin in ipairs(candidates) do
                    local from = origin + Vector3.new(0, 2, 0)
                    local result = workspace:Raycast(from, Vector3.new(0, -500, 0), params)
                    if result then
                        local hit = result.Position
                        if hit.Y < 0 then
                            cache.position = hit
                            cache.expire = now + 1
                            return hit
                        end
                    end
                end
                
                if cache.position then
                    return cache.position
                end
                return nil
            end
            
            function self:voidPositionOrFallback()
                return self:getVoidPosition() or (localplayer.Character and localplayer.Character:FindFirstChild("HumanoidRootPart") and localplayer.Character.HumanoidRootPart.Position)
            end
        end
        
        function Ragebot:setupVoidSpam()
            local self = self
            
            local function getEquippedItem(character)
                return character and character:FindFirstChild("EquippedItem")
            end
            
            local function getRotationCFrame(part)
                return part and part.CFrame.Rotation or CFrame.new()
            end
            
            local function getAnimationKeys(item)
                local viewModel = item and item.ViewModel
                return viewModel and viewModel:GetAnimationKeys() or {}
            end
            
            local function hasRiotShield(character)
                local item = getEquippedItem(character)
                return item and item.Name == "Riot Shield" or false
            end
            
            local function equipItem(character, itemName)
                return pcall(function()
                    local item = getEquippedItem(character)
                    if item and item.EquipItem then
                        item:EquipItem(itemName)
                    end
                end)
            end
            
            local function fireUseItem(payload)
                if not UseItemRemote then return false end
                return pcall(function()
                    UseItemRemote:FireServer(payload)
                end)
            end
            
            function self:voidSpamMelee(target)
                local myChar = localplayer.Character
                local item = getEquippedItem(myChar)
                if not item then return false end
                if item.Info and item.Info.Type ~= "Melee" then return false end
                
                local now = tick()
                local cooldown = item.Info and item.Info.HeavyAttackCooldown or 0.2
                if now - self.lastAttack < cooldown then
                    return false
                end
                self.lastAttack = now
                
                self.heavyAttackNum = self.heavyAttackNum + 1
                
                local hitbox = self:getHitbox(target)
                if not hitbox then return false end
                
                local aimPos = hitbox.Position + randomUnitVector() * 0.35
                local rotation = getRotationCFrame(hasRiotShield(target) and hitbox or target)
                
                local ok = fireUseItem({
                    id = generateGUID(),
                    objectId = HttpService:GenerateGUID(false),
                    item = Options.ragebot_weapon.Value,
                    position = aimPos,
                    heavyAttackNum = self.heavyAttackNum,
                    animationKeys = getAnimationKeys(item),
                    rotation = rotation,
                    one = Vector3.one,
                    startAiming = true,
                    packed = { "\x00", "\x01", "\x02", "\x03" },
                })
                
                if ok then
                    pcall(function()
                        item:StartAiming(aimPos)
                    end)
                    pcall(function()
                        item:HeavyAttack(aimPos)
                    end)
                    self.status.text = string.format("stabbing %s in %s... (void)", target.Name, tostring(aimPos))
                else
                    self.status.text = "void... (backstabbing)"
                end
                return ok
            end
            
            function self:voidSpamRanged(target)
                local myChar = localplayer.Character
                local item = getEquippedItem(myChar)
                if not item then return false end
                if item.Info and item.Info.Type ~= "Gun" then return false end
                
                self.attackNum = self.attackNum + 1
                
                local hitbox = self:getHitbox(target)
                if not hitbox then return false end
                
                local aimPos = hitbox.Position + randomUnitVector() * 0.5
                local rotation = getRotationCFrame(hasRiotShield(target) and hitbox or target)
                
                local ok = fireUseItem({
                    id = generateGUID(),
                    objectId = HttpService:GenerateGUID(false),
                    item = Options.ragebot_weapon.Value,
                    position = aimPos,
                    attackNum = self.attackNum,
                    animationKeys = getAnimationKeys(item),
                    rotation = rotation,
                    one = Vector3.one,
                    packed = { "\x00", "\x01", "\x02", "\x03" },
                })
                
                if ok then
                    pcall(function()
                        item:StartShooting(aimPos)
                    end)
                    self.status.text = "void spamming... (attacking " .. target.Name .. ")"
                else
                    self.status.text = "void..."
                end
                return ok
            end
            
            function self:voidLoop()
                if not Toggles.ragebot_enabled.Value then return end
                if not Toggles.ragebot_void_spam.Value then return end
                
                local myChar = localplayer.Character
                if not myChar then return end
                
                local item = getEquippedItem(myChar)
                if not item then
                    self.status.text = "no usable item(s)... (void)"
                    equipItem(myChar, Options.ragebot_weapon.Value)
                    return
                end
                
                local target = self:getPriorityTarget()
                if not target then return end
                
                local weaponType = item.Info and item.Info.Type
                local data = item.Data
                local ammo = data and data.Ammo
                local reserve = data and data.AmmoReserve
                local now = tick()
                
                if weaponType == "Gun" then
                    if ammo and ammo <= 0 then
                        if reserve and reserve > 0 then
                            if now > self.reloadCooldown then
                                self.status.text = "reloading..."
                                pcall(function()
                                    item:StartReloading()
                                end)
                                self.reloadCooldown = now + 0.4
                                table.insert(self.reloadThreads, tick())
                            end
                            return
                        end
                        local settings = Options.ragebot_settings.Value or {}
                        if settings["swap weapons when empty"] then
                            equipItem(myChar, Options.ragebot_weapon.Value)
                            self.status.text = "swap weapons when empty"
                        end
                        return
                    end
                    
                    if item.Name == "Revolver" then
                        self.attackNum = self.attackNum + 1
                        local hitbox = self:getHitbox(target)
                        local aimPos = hitbox.Position + randomUnitVector() * 0.5
                        fireUseItem({
                            id = generateGUID(),
                            item = Options.ragebot_weapon.Value,
                            position = aimPos,
                            attackNum = self.attackNum,
                            animationKeys = getAnimationKeys(item),
                            rotation = getRotationCFrame(hitbox),
                        })
                        self.status.text = "killing " .. target.Name .. " (Revolver)"
                        return
                    end
                    
                    self:voidSpamRanged(target)
                    return
                end
                
                if weaponType == "Melee" then
                    self:voidSpamMelee(target)
                    return
                end
                
                equipItem(myChar, Options.ragebot_weapon.Value)
                self.status.text = "void..."
            end
            
            RunService.RenderStepped:Connect(function()
                if not Toggles.ragebot_enabled.Value then return end
                if not Toggles.ragebot_void_spam.Value then return end
                local myChar = localplayer.Character
                if not myChar then return end
                local item = getEquippedItem(myChar)
                if not item then return end
                local weaponType = item.Info and item.Info.Type
                if weaponType ~= "Gun" and weaponType ~= "Melee" then
                    self.status.text = "no usable item(s)... (void)"
                end
            end)
        end
        
        function Ragebot:setupPriorityTargeting()
            local self = self
            
            function self:addPriority(player, level)
                self.priorities[player] = level
                if Toggles.ragebot_priority_notification.Value then
                    Library:Notify("added " .. player.Name .. " to ragebot priority", 2)
                end
            end
            
            function self:removePriority(player)
                self.priorities[player] = nil
            end
            
            function self:markVoided(player)
                self.voidedPlayers[player] = true
            end
            
            function self:unmarkVoided(player)
                self.voidedPlayers[player] = nil
            end
            
            function self:getPriorityTarget()
                local cam = workspace.CurrentCamera
                local origin = cam and cam.CFrame.Position
                if not origin then return nil end
                
                local best, bestScore = nil, math.huge
                for player, char in pairs(self.characters) do
                    if player ~= localplayer then
                        if not self:validateTarget(char) then continue end
                        local hrp = char:FindFirstChild("HumanoidRootPart")
                        if hrp then
                            local dist = (hrp.Position - origin).Magnitude
                            local priority = self.priorities[player] or 0
                            local weight = 500
                            if priority > 0 then
                                weight = weight + priority * 100
                            end
                            local score = dist - weight
                            if self.voidedPlayers[player] then
                                score = score - 10000
                            end
                            if score < bestScore then
                                bestScore = score
                                best = char
                            end
                        end
                    end
                end
                return best
            end
        end
        
        function Ragebot:setupIndicator()
            local self = self
            local lastUpdate = 0
            
            RunService.RenderStepped:Connect(function()
                local now = tick()
                if now - lastUpdate < 0.1 then return end
                lastUpdate = now
                
                self.status.enabled = Toggles.ragebot_enabled.Value
                if not self.status.enabled then
                    self.status.text = ""
                    return
                end
                
                local myChar = localplayer.Character
                if not myChar then return end
                local item = myChar:FindFirstChild("EquippedItem")
                local weaponType = item and item.Info and item.Info.Type
                
                if weaponType == "Gun" then
                    self.status.text = "ragebot"
                    self.status.weapon = item.Name
                elseif weaponType == "Melee" then
                    local name = item.Name or "Knife"
                    self.status.text = "ragebot: " .. name
                    self.status.weapon = item
                else
                    self.status.text = "invalid weapons for ragebot"
                    self.status.weapon = nil
                end
                
                if Toggles.indicator_ragebot.Value then
                    local style = Options.indicator_ragebot_style.Value
                    self.events.ragebot_status:Fire(self.status.text)
                end
            end)
        end
        
        function Ragebot:setPriority(player, level)
            return self:addPriority(player, level)
        end
        
        function Ragebot:getState()
            return {
                enabled = self.status.enabled,
                text = self.status.text,
                weapon = self.status.weapon,
                priorityTarget = self:getPriorityTarget(),
            }
        end
        
        function Ragebot:getPriorityList()
            local list = {}
            for player, level in pairs(self.priorities) do
                table.insert(list, { player = player, priority = level })
            end
            return list
        end
        
        function Ragebot:getVoidedPlayers()
            local list = {}
            for player in pairs(self.voidedPlayers) do
                table.insert(list, player)
            end
            return list
        end
        
        return Ragebot
    end)
    
    if success and result then
        RagebotInstance = result.new()
        Library:Notify({
            Title = "RageBot",
            Description = "RageBot initialized successfully!",
            Time = 3,
        })
    else
        warn("Failed to initialize RageBot:", result)
        Library:Notify({
            Title = "RageBot",
            Description = "Failed to initialize RageBot!",
            Time = 3,
        })
    end
end

-- ============================================
-- FUN STUFF FUNCTIONS
-- ============================================

local function startRapidFire()
    if rapidFireConn then rapidFireConn:Disconnect() end
    rapidFireConn = RunService.Heartbeat:Connect(function()
        if rapidFireEnabled then
            local t = localplayer.Character and localplayer.Character:FindFirstChildOfClass("Tool")
            if t then t:Activate() end
        end
    end)
end

local function stopRapidFire()
    if rapidFireConn then rapidFireConn:Disconnect() rapidFireConn = nil end
end

local function startFastMelee()
    if fastMeleeThread then task.cancel(fastMeleeThread) end
    fastMeleeThread = task.spawn(function()
        while fastMeleeEnabled do
            pcall(function()
                local ok, ItemLibrary = pcall(function() return require(game:GetService("ReplicatedStorage").Modules.ItemLibrary) end)
                if ok and ItemLibrary then
                    local Items = rawget(ItemLibrary, "Items")
                    if Items then
                        for _, Item in pairs(Items) do
                            pcall(function()
                                local speed = Item.Name == "Daggers" and 0.09 or 0
                                rawset(Item, "ReloadLength", speed)
                                rawset(Item, "FireRate", 0)
                                rawset(Item, "Cooldown", 0)
                                rawset(Item, "AttackCooldown", 0)
                                rawset(Item, "SwingCooldown", 0)
                                rawset(Item, "ThrowCooldown", 0)
                                rawset(Item, "RecoverTime", 0)
                                rawset(Item, "WindupTime", 0)
                            end)
                        end
                    end
                end
            end)
            task.wait(0.1)
        end
    end)
end

local function stopFastMelee()
    fastMeleeEnabled = false
    if fastMeleeThread then task.cancel(fastMeleeThread) end
end

-- ============================================
-- UI BUILDING
-- ============================================

-- Bypass Tab
local BypassGroup1 = Tabs.Bypass:AddGroupbox({ Side = "Left", Name = "Slingshot Bypass", IconName = "target" })
BypassGroup1:AddToggle("SlingshotBypass", {
    Text = "Enable Slingshot Bypass", Tooltip = "Bypass slingshot restrictions", Default = false,
    Callback = function(Value)
        slingEnabled = Value
        if Value then startSlingRage() else
            if slingRageConn then slingRageConn:Disconnect() slingRageConn = nil end
            if slingProjA then slingProjA:Disconnect() slingProjA = nil end
            if slingProjB then slingProjB:Disconnect() slingProjB = nil end
            slingProjs = {}
        end
    end,
})

local BypassGroup2 = Tabs.Bypass:AddGroupbox({ Side = "Right", Name = "Daggers Bypass", IconName = "sword" })
BypassGroup2:AddToggle("DaggersBypass", {
    Text = "Enable Daggers Bypass", Tooltip = "Bypass daggers restrictions", Default = false,
    Callback = function(Value)
        daggerEnabled = Value
        if Value then setupDaggerBypass() else removeDaggerBypass() end
    end,
})

-- Skinchanger Tab
local SkinchangerGroup = Tabs.Skinchanger:AddGroupbox({ Side = "Left", Name = "Skinchanger", IconName = "palette" })
SkinchangerGroup:AddToggle("SkinchangerToggle", {
    Text = "Enable Skinchanger", Tooltip = "Toggle skinchanger on/off", Default = false,
    Callback = function(Value)
        skinchangerEnabled = Value
        if Value then setupSkinchanger() end
    end,
})

-- Combat Tab (Original)
local CombatGroup1 = Tabs.Combat:AddGroupbox({ Side = "Left", Name = "AimBot", IconName = "crosshair" })
CombatGroup1:AddToggle("AimbotToggle", {
    Text = "Enable Aimbot", Tooltip = "Toggle aimbot on/off", Default = false,
    Callback = function(Value)
        aimbotEnabled = Value
        if Value then startAimbot() else stopAimbot() end
    end,
})

local CombatGroup2 = Tabs.Combat:AddGroupbox({ Side = "Right", Name = "Silent Aim", IconName = "eye" })
CombatGroup2:AddToggle("SilentAimToggle", {
    Text = "Enable Silent Aim", Tooltip = "Toggle silent aim on/off", Default = false,
    Callback = function(Value)
        silentAimEnabled = Value
        if Value then setupSilentAim() else removeSilentAim() end
    end,
})
CombatGroup2:AddSlider("SilentAimFOV", {
    Text = "FOV Radius", Default = 300, Min = 50, Max = 500, Rounding = 0, Suffix = "px",
    Callback = function(Value)
        SilentAimConfig.FOVRadius = Value
        phem4.Radius = Value
    end,
})
CombatGroup2:AddDropdown("SilentAimHitPart", {
    Values = { "Head", "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso" }, Default = 1,
    Text = "Hit Part",
    Callback = function(Value) SilentAimConfig.HitPart = Value end,
})
CombatGroup2:AddToggle("SilentAimFOVToggle", {
    Text = "Show FOV Circle", Default = false,
    Callback = function(Value)
        SilentAimConfig.ShowFOV = Value
        phem4.Visible = Value
    end,
})

-- Silent Aim FOV Render
RunService.RenderStepped:Connect(function()
    if not silentAimEnabled then phem4.Visible = false return end
    phem4.Position = workspace.CurrentCamera.ViewportSize / 2
    phem4.Radius = SilentAimConfig.FOVRadius
    phem4.Visible = SilentAimConfig.ShowFOV
end)

-- Aimbot v2 Tab
local AimbotV2Group = Tabs["Aimbot v2"]:AddGroupbox({ Side = "Left", Name = "AimBot v2", IconName = "crosshair" })
AimbotV2Group:AddToggle("AimbotV2Enabled", {
    Text = "Enable Aimbot v2",
    Tooltip = "Toggle aimbot v2 on/off",
    Default = false,
    Callback = function(Value)
        if Value then
            RunService:BindToRenderStep("AimbotV2", Enum.RenderPriority.Camera.Value + 1, handleAimbotV2)
            Library:Notify({Title = "Aimbot v2", Description = "Enabled!", Time = 2})
        else
            RunService:UnbindFromRenderStep("AimbotV2")
            StickyTarget = nil
            StickyLocked = false
            Library:Notify({Title = "Aimbot v2", Description = "Disabled!", Time = 2})
        end
    end,
})

AimbotV2Group:AddSlider("AimFOV", {
    Text = "FOV Radius", Default = 300, Min = 50, Max = 500, Rounding = 0, Suffix = "px",
})
AimbotV2Group:AddSlider("AimDist", {
    Text = "Max Distance", Default = 500, Min = 100, Max = 1000, Rounding = 0, Suffix = " studs",
})
AimbotV2Group:AddSlider("AimSm", {
    Text = "Smoothing", Default = 5, Min = 1, Max = 20, Rounding = 0,
})
AimbotV2Group:AddDropdown("AimPart", {
    Values = { "Head", "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso" }, Default = 1, Text = "Target Part",
})
AimbotV2Group:AddToggle("AimVisCheck", { Text = "Visibility Check", Default = true })
AimbotV2Group:AddToggle("AimSticky", { Text = "Sticky Target", Default = false })
AimbotV2Group:AddSlider("AimStickyStr", {
    Text = "Sticky Strength", Default = 0, Min = 0, Max = 1, Rounding = 2,
})
AimbotV2Group:AddToggle("AimHardLock", { Text = "Hard Lock (CFrame)", Default = false })
AimbotV2Group:AddToggle("AimMouseHard", { Text = "Hard Mouse Lock", Default = false })

-- Ragebot v2 Tab
local RagebotV2Group = Tabs["Ragebot v2"]:AddGroupbox({ Side = "Left", Name = "TP Under Enemy", IconName = "user" })
RagebotV2Group:AddToggle("TPUnderToggle", {
    Text = "TP Under Enemy",
    Tooltip = "Teleport under and follow enemy (Y locked)",
    Default = false,
    Callback = function(Value)
        if Value then
            toggleTPUnderEnemy()
        else
            if TPUnderEnemy.enabled then
                toggleTPUnderEnemy()
            end
        end
    end,
})

-- World Tab
local WorldGroup = Tabs.World:AddGroupbox({ Side = "Left", Name = "Skybox", IconName = "globe" })

local skyboxToggle = WorldGroup:AddToggle("SkyboxToggle", {
    Text = "Enable Skybox",
    Tooltip = "Toggle skybox on/off",
    Default = false,
    Callback = function(Value)
        if Value then
            local selected = Options.SkyboxSelect.Value
            if selected then applySkybox(selected) end
        else
            resetSkybox()
        end
    end,
})

WorldGroup:AddDropdown("SkyboxSelect", {
    Values = SkyboxNames,
    Default = 1,
    Text = "Select Skybox",
    Callback = function(Value)
        if Toggles.SkyboxToggle.Value then
            applySkybox(Value)
        end
    end,
})

-- Character Tab - Device Spoofer
local SpoofGroup = Tabs.Character:AddGroupbox({ Side = "Right", Name = "Device Spoofer", IconName = "smartphone" })
SpoofGroup:AddToggle("DeviceSpooferOn", {
    Text = "Enable Device Spoofer",
    Default = false,
    Tooltip = "Spoof your input device type",
    Callback = function(Value)
        if Value then
            sendDeviceSpoofer()
        else
            DeviceSpooferLastSent = nil
        end
    end,
})
SpoofGroup:AddDropdown("DeviceSpooferType", {
    Values = {"PC","Phone","Controller","VR"},
    Default = "PC",
    Text = "Device Type",
})
SpoofGroup:AddButton({
    Text = "Apply Now",
    Func = sendDeviceSpoofer
})

-- Device Spoofer Heartbeat
RunService.Heartbeat:Connect(function()
    if Toggles.DeviceSpooferOn and Toggles.DeviceSpooferOn.Value then
        sendDeviceSpoofer()
    end
end)

-- Character Tab (Existing)
local CharacterGroup = Tabs.Character:AddGroupbox({ Side = "Left", Name = "Movement", IconName = "move" })
CharacterGroup:AddToggle("FlyToggle", {
    Text = "Fly", Tooltip = "Toggle fly on/off", Default = false,
    Callback = function(Value)
        flyEnabled = Value
        if Value then startFly() else stopFly() end
    end,
})
CharacterGroup:AddSlider("FlySpeed", {
    Text = "Fly Speed", Default = 50, Min = 10, Max = 200, Rounding = 0, Suffix = " studs/s",
    Callback = function(Value) flySpeed = Value end,
})
CharacterGroup:AddToggle("InfiniteJumpToggle", {
    Text = "Infinite Jump", Tooltip = "Allows you to jump infinitely in mid-air", Default = false,
    Callback = function(Value)
        infiniteJumpEnabled = Value
        Library:Notify({ Title = "Infinite Jump", Description = Value and "Enabled!" or "Disabled!", Time = 2 })
    end,
})

local SkinGroup = Tabs.Character:AddGroupbox({ Side = "Left", Name = "Skin Avatar Changer", IconName = "user" })
SkinGroup:AddToggle("SkinChangerEnabled", {
    Text = "Enable Skin Changer", Default = false,
    Callback = function(Value)
        config.profile.skinchanger.enabled = Value
        if Value and localplayer.Character then applyskin(localplayer.Character) end
    end,
})
SkinGroup:AddInput("SkinChangerValue", {
    Text = "User ID", Default = "1", Numeric = true, Finished = true, Placeholder = "type user id...",
    Callback = function(Value)
        config.profile.skinchanger.userid = Value or "1"
        if config.profile.skinchanger.enabled and localplayer.Character then applyskin(localplayer.Character) end
    end,
})

local OrbitGroup = Tabs.Character:AddGroupbox({ Side = "Right", Name = "Orbit", IconName = "rotate-cw" })
OrbitGroup:AddToggle("OrbitToggle", {
    Text = "Enable Orbit", Tooltip = "Toggle orbit around nearest player", Default = false,
    Callback = function(Value)
        orbitEnabled = Value
        if Value then startOrbit() else stopOrbit() end
    end,
})
OrbitGroup:AddSlider("OrbitSpeed", { Text = "Orbit Speed", Default = 90, Min = 10, Max = 300, Rounding = 0, Callback = function(v) orbitSpeed = v end })
OrbitGroup:AddSlider("OrbitDistance", { Text = "Orbit Distance", Default = 8, Min = 2, Max = 20, Rounding = 1, Suffix = " studs", Callback = function(v) orbitDistance = v end })
OrbitGroup:AddSlider("OrbitHeight", { Text = "Orbit Height", Default = 0, Min = -5, Max = 10, Rounding = 1, Suffix = " studs", Callback = function(v) orbitHeight = v end })

local VoidGroup = Tabs.Character:AddGroupbox({ Side = "Right", Name = "Void", IconName = "shield-off" })
VoidGroup:AddToggle("VoidToggle", {
    Text = "Enable Void (Extreme + Spam)", Tooltip = "Toggle void extreme and spam combined", Default = false,
    Callback = function(Value)
        voidEnabled = Value
        voidSpamEnabled = Value
        if Value then startVoid() else stopVoid() end
    end,
})

-- CharacterAdded handler for skin changer
localplayer.CharacterAdded:Connect(function(c)
    task.wait(0.5)
    applyskin(c)
end)

-- Fun Stuff Tab
local FunGroup1 = Tabs["Fun Stuff"]:AddGroupbox({ Side = "Left", Name = "Combat", IconName = "swords" })
FunGroup1:AddToggle("RapidFireToggle", {
    Text = "Rapid Fire", Tooltip = "Enable rapid fire (also works on melee!)", Default = false,
    Callback = function(Value)
        rapidFireEnabled = Value
        if Value then startRapidFire() else stopRapidFire() end
    end,
})

local FunGroup2 = Tabs["Fun Stuff"]:AddGroupbox({ Side = "Right", Name = "Melee", IconName = "sword" })
FunGroup2:AddToggle("FastMeleeToggle", {
    Text = "Fast Melee", Tooltip = "Enable fast melee attacks", Default = false,
    Callback = function(Value)
        fastMeleeEnabled = Value
        if Value then startFastMelee() else stopFastMelee() end
    end,
})

-- RageBot Tab (Original)
local RagebotGroup = Tabs.RageBot:AddGroupbox({ Side = "Left", Name = "RageBot Settings", IconName = "flame" })
RagebotGroup:AddToggle("ragebot_enabled", {
    Text = "Enable RageBot", Default = false,
    Callback = function(Value)
        if Value then setupRagebot() else
            if RagebotInstance then RagebotInstance.status.enabled = false; RagebotInstance = nil end
        end
    end,
})
RagebotGroup:AddToggle("ragebot_void_spam", { Text = "Void Spam", Default = false })
RagebotGroup:AddDropdown("ragebot_weapon", {
    Values = { "Assault Rifle", "Sniper", "Shotgun", "Handgun", "Knife", "Daggers", "Katana" }, Default = 1,
    Text = "Weapon",
})
RagebotGroup:AddToggle("ragebot_priority_notification", { Text = "Priority Notifications", Default = true })
RagebotGroup:AddToggle("indicator_ragebot", { Text = "Show Indicator", Default = false })

local AntiAimGroup = Tabs.RageBot:AddGroupbox({ Side = "Right", Name = "Anti-Aim Settings", IconName = "shield" })
AntiAimGroup:AddToggle("anti_aim_enabled", { Text = "Enable Anti-Aim", Default = false })
AntiAimGroup:AddToggle("anti_aim_floor_hide", { Text = "Floor Hide", Default = false })
AntiAimGroup:AddDropdown("anti_aim_pitch", {
    Values = { "disabled", "up", "down", "jitter", "custom" }, Default = 1, Text = "Pitch",
})
AntiAimGroup:AddDropdown("anti_aim_yaw", {
    Values = { "disabled", "jitter", "180", "custom" }, Default = 1, Text = "Yaw",
})
AntiAimGroup:AddSlider("anti_aim_custom_pitch", { Text = "Custom Pitch", Default = 0, Min = -180, Max = 180, Rounding = 1, Suffix = "°" })
AntiAimGroup:AddSlider("anti_aim_custom_yaw", { Text = "Custom Yaw", Default = 0, Min = -180, Max = 180, Rounding = 1, Suffix = "°" })

-- ============================================
-- UI SETTINGS TAB
-- ============================================

-- UI Settings
local MenuGroup = Tabs["UI Settings"]:AddLeftGroupbox("Menu", "wrench")

MenuGroup:AddToggle("KeybindMenuOpen", {
	Default = Library.KeybindFrame.Visible,
	Text = "Open Keybind Menu",
	Callback = function(value)
		Library.KeybindFrame.Visible = value
	end,
})
MenuGroup:AddToggle("ShowCustomCursor", {
	Text = "Custom Cursor",
	Default = Library.ShowCustomCursor,
	Callback = function(Value)
		Library.ShowCustomCursor = Value
	end,
})
MenuGroup:AddToggle("AlwaysOnTop", {
	Text = "Always On Top",
	Default = Window.AlwaysOnTop,
	Callback = function(Value)
		Window:SetAlwaysOnTop(Value)
	end,
})
MenuGroup:AddDropdown("NotificationSide", {
	Values = { "Left", "Right" },
	Default = "Right",

	Text = "Notification Side",

	Callback = function(Value)
		Library:SetNotifySide(Value)
	end,
})
MenuGroup:AddDropdown("DPIDropdown", {
	Values = { "50%", "75%", "100%", "125%", "150%", "175%", "200%" },
	Default = "100%",

	Text = "DPI Scale",

	Callback = function(Value)
		Value = Value:gsub("%%", "")
		local DPI = tonumber(Value)

		Library:SetDPIScale(DPI)
	end,
})

MenuGroup:AddSlider("UICornerSlider", {
	Text = "Corner Radius",
	Default = Library.CornerRadius,
	Min = 0,
	Max = 20,
	Rounding = 0,
	Callback = function(value)
		Window:SetCornerRadius(value)
	end
})

MenuGroup:AddDivider()
MenuGroup:AddLabel("Menu bind")
	:AddKeyPicker("MenuKeybind", { Default = "RightShift", NoUI = true, Text = "Menu keybind" })

MenuGroup:AddButton("Unload", function()
	Library:Unload()
end)

Library.ToggleKeybind = Options.MenuKeybind -- Allows you to have a custom keybind for the menu

-- ============================================
-- CONFIGURATION & THEME MANAGEMENT
-- ============================================

-- Initialize addons
ThemeManager:SetLibrary(Library)
SaveManager:SetLibrary(Library)

-- Ignore theme settings from being saved in configs
SaveManager:IgnoreThemeSettings()

-- Ignore MenuKeybind from being saved in configs
SaveManager:SetIgnoreIndexes({ "MenuKeybind" })

-- Set folders for saving (default .json)
ThemeManager:SetFolder("PAWN/Rivals/Themes")
SaveManager:SetFolder("PAWN/Rivals/Configuration")

-- Build Config Section (Right Side of UI Settings tab)
SaveManager:BuildConfigSection(Tabs["UI Settings"])

-- Apply Theme Manager to the UI Settings tab (Left Side)
ThemeManager:ApplyToTab(Tabs["UI Settings"])

-- Auto-load a saved config if marked for autoload
SaveManager:LoadAutoloadConfig()
