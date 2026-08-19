-- example script by https://github.com/mstudio45/LinoriaLib/blob/main/Example.lua and modified by deivid
-- You can suggest changes with a pull request or something

local repo = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()
local ThemeManager = loadstring(game:HttpGet(repo .. "addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet(repo .. "addons/SaveManager.lua"))()

local Options = Library.Options
local Toggles = Library.Toggles

Library.ForceCheckbox = false
Library.ShowToggleFrameInKeybinds = true

-- ============================================================
-- EXECUTOR DETECTION & FOLDER CREATION
-- ============================================================

local function detectExecutor()
    local executorName = "Unknown"
    local isDelta = false
    local isScriptWare = false
    local isSynapse = false
    local isKrnl = false
    local isElectron = false
    local isFluxus = false
    local isArceusX = false
    local isVegaX = false
    local isHydrogen = false
    local isCodex = false
    local isSirius = false
    local isCalamari = false
    local isOxygenU = false
    local isXeno = false
    local isZeno = false
    local isCyan = false
    local isSwift = false
    local isAWP = false
    local isElysian = false
    local isValyse = false
    local isFree = false
    
    pcall(function()
        if getexecutorname and getexecutorname() == "Delta" then
            isDelta = true
            executorName = "Delta"
        end
        
        if syn and syn.request then
            isScriptWare = true
            executorName = "ScriptWare"
        end
        
        if synapse_x or syn then
            isSynapse = true
            executorName = "Synapse X"
        end
        
        if krnl and krnl.load then
            isKrnl = true
            executorName = "Krnl"
        end
        
        if electron and electron.load then
            isElectron = true
            executorName = "Electron"
        end
        
        if fluxus and fluxus.load then
            isFluxus = true
            executorName = "Fluxus"
        end
        
        if arceus_x or arceus then
            isArceusX = true
            executorName = "Arceus X"
        end
        
        if vega_x or vega then
            isVegaX = true
            executorName = "Vega X"
        end
        
        if hydrogen and hydrogen.load then
            isHydrogen = true
            executorName = "Hydrogen"
        end
        
        if codex and codex.load then
            isCodex = true
            executorName = "Codex"
        end
        
        if sirius and sirius.load then
            isSirius = true
            executorName = "Sirius"
        end
        
        if calamari and calamari.load then
            isCalamari = true
            executorName = "Calamari"
        end
        
        if oxygen_u or oxygen then
            isOxygenU = true
            executorName = "Oxygen U"
        end
        
        if xeno and xeno.load then
            isXeno = true
            executorName = "Xeno"
        end
        
        if zeno and zeno.load then
            isZeno = true
            executorName = "Zeno"
        end
        
        if cyan and cyan.load then
            isCyan = true
            executorName = "Cyan"
        end
        
        if swift and swift.load then
            isSwift = true
            executorName = "Swift"
        end
        
        if awp and awp.load then
            isAWP = true
            executorName = "AWP"
        end
        
        if elysian and elysian.load then
            isElysian = true
            executorName = "Elysian"
        end
        
        if valyse and valyse.load then
            isValyse = true
            executorName = "Valyse"
        end
        
        if not isDelta and not isScriptWare and not isSynapse and not isKrnl and 
           not isElectron and not isFluxus and not isArceusX and not isVegaX and
           not isHydrogen and not isCodex and not isSirius and not isCalamari and
           not isOxygenU and not isXeno and not isZeno and not isCyan and
           not isSwift and not isAWP and not isElysian and not isValyse then
            isFree = true
            executorName = "Unknown Executor"
        end
    end)
    
    return {
        Name = executorName,
        IsDelta = isDelta,
        IsScriptWare = isScriptWare,
        IsSynapse = isSynapse,
        IsKrnl = isKrnl,
        IsElectron = isElectron,
        IsFluxus = isFluxus,
        IsArceusX = isArceusX,
        IsVegaX = isVegaX,
        IsHydrogen = isHydrogen,
        IsCodex = isCodex,
        IsSirius = isSirius,
        IsCalamari = isCalamari,
        IsOxygenU = isOxygenU,
        IsXeno = isXeno,
        IsZeno = isZeno,
        IsCyan = isCyan,
        IsSwift = isSwift,
        IsAWP = isAWP,
        IsElysian = isElysian,
        IsValyse = isValyse,
        IsFree = isFree
    }
end

local function createAgnXFolder()
    pcall(function()
        local workspace = game:GetService("Workspace")
        local executorInfo = detectExecutor()
        
        local agnxFolder = Instance.new("Folder")
        agnxFolder.Name = "AgnX"
        agnxFolder.Parent = workspace
        
        local scriptsFolder = Instance.new("Folder")
        scriptsFolder.Name = "Scripts"
        scriptsFolder.Parent = agnxFolder
        
        local configFolder = Instance.new("Folder")
        configFolder.Name = "Config"
        configFolder.Parent = agnxFolder
        
        local logsFolder = Instance.new("Folder")
        logsFolder.Name = "Logs"
        logsFolder.Parent = agnxFolder
        
        local executorInfoValue = Instance.new("StringValue")
        executorInfoValue.Name = "ExecutorInfo"
        executorInfoValue.Value = "Executor: " .. executorInfo.Name .. " | Loaded: " .. os.date("%Y-%m-%d %H:%M:%S")
        executorInfoValue.Parent = agnxFolder
        
        local versionValue = Instance.new("StringValue")
        versionValue.Name = "Version"
        versionValue.Value = "AgnX v4.0 (Paid)"
        versionValue.Parent = agnxFolder
        
        local executorType = Instance.new("StringValue")
        executorType.Name = "ExecutorType"
        if executorInfo.IsDelta then
            executorType.Value = "Delta"
        elseif executorInfo.IsScriptWare then
            executorType.Value = "ScriptWare"
        elseif executorInfo.IsSynapse then
            executorType.Value = "Synapse X"
        elseif executorInfo.IsKrnl then
            executorType.Value = "Krnl"
        elseif executorInfo.IsElectron then
            executorType.Value = "Electron"
        elseif executorInfo.IsFluxus then
            executorType.Value = "Fluxus"
        elseif executorInfo.IsArceusX then
            executorType.Value = "Arceus X"
        elseif executorInfo.IsVegaX then
            executorType.Value = "Vega X"
        elseif executorInfo.IsHydrogen then
            executorType.Value = "Hydrogen"
        elseif executorInfo.IsCodex then
            executorType.Value = "Codex"
        elseif executorInfo.IsSirius then
            executorType.Value = "Sirius"
        elseif executorInfo.IsCalamari then
            executorType.Value = "Calamari"
        elseif executorInfo.IsOxygenU then
            executorType.Value = "Oxygen U"
        elseif executorInfo.IsXeno then
            executorType.Value = "Xeno"
        elseif executorInfo.IsZeno then
            executorType.Value = "Zeno"
        elseif executorInfo.IsCyan then
            executorType.Value = "Cyan"
        elseif executorInfo.IsSwift then
            executorType.Value = "Swift"
        elseif executorInfo.IsAWP then
            executorType.Value = "AWP"
        elseif executorInfo.IsElysian then
            executorType.Value = "Elysian"
        elseif executorInfo.IsValyse then
            executorType.Value = "Valyse"
        else
            executorType.Value = "Unknown/Free"
        end
        executorType.Parent = agnxFolder
        
        local timestamp = Instance.new("StringValue")
        timestamp.Name = "LoadTime"
        timestamp.Value = os.date("%Y-%m-%d %H:%M:%S")
        timestamp.Parent = agnxFolder
        
        print("✅ Created AgnX folder in workspace!")
        print("📁 Path: workspace.AgnX")
        print("📌 Executor: " .. executorInfo.Name)
        
        return agnxFolder
    end)
end

createAgnXFolder()

local Window = Library:CreateWindow({
    Title = "AgnX v4.o (Paid)",
    Footer = "Version: 4.0 | Paid | discord.gg/2K9YuG9HYb",
    Icon = nil,
    NotifySide = "Right",
    ShowCustomCursor = true,
})

-- Create tabs
local Tabs = {
    SkinChanger = Window:AddTab("SkinChanger", "user"),
    RageBot = Window:AddTab("RageBot", "bot"),
    ["¿v,o?"] = Window:AddTab("¿v,o?", "orbit"),
    NoClip = Window:AddTab("NoClip", "noclip"),
    SilentAim = Window:AddTab("Silent Aim", "crosshair"),
    AimBot = Window:AddTab("AimBot (risk of ban)", "crosshair"),
    ESP = Window:AddTab("ESP", "eye"),
    Animation = Window:AddTab("Animation", "animation"),
    Notification = Window:AddTab("Notification", "notification"),
    UnlockAll = Window:AddTab("Unlock All", "unlock"),
    Bloxstrap = Window:AddTab("Bloxstrap", "settings"),
    Stretched = Window:AddTab("Stretched Resolution", "settings"),
    Cursor = Window:AddTab("Cursor", "mouse"),
    ["UI Settings"] = Window:AddTab("UI Settings", "settings"),
}

-- ============================================================
-- SPOOFER TAB (Level, Winstreak, Elo)
-- ============================================================

-- Add Spoofer tab
Tabs.Spoofer = Window:AddTab("Spoofer", "settings")

-- Get LocalPlayer
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Spoofer configuration
local SpooferConfig = {
    enabled = true,
    level = 996,
    winstreak = 999,
    elo = 3000
}

-- Spoof function for Level
local function spoofLevel(player, value)
    if player ~= LocalPlayer then return end
    if not SpooferConfig.enabled then return end

    -- 1. CustomLeaderstats > "Level" IntValue
    local leaderstats = player:FindFirstChild("CustomLeaderstats")
    if leaderstats then
        local levelVal = leaderstats:FindFirstChild("Level")
        if levelVal and levelVal:IsA("IntValue") then
            levelVal.Value = value
        end
    end

    -- 2. Direct leaderstats fallback
    local stats = player:FindFirstChild("leaderstats")
    if stats then
        local lvl = stats:FindFirstChild("Level")
        if lvl and lvl:IsA("IntValue") then
            lvl.Value = value
        end
    end

    -- 3. Attributes
    pcall(function() player:SetAttribute("Level", value) end)
    pcall(function() player:SetAttribute("PlayerLevel", value) end)
    pcall(function() player:SetAttribute("Lvl", value) end)
end

-- Spoof function for Winstreak
local function spoofWinstreak(player, value)
    if player ~= LocalPlayer then return end
    if not SpooferConfig.enabled then return end

    local leaderstats = player:FindFirstChild("CustomLeaderstats")
    if leaderstats then
        local winStreak = leaderstats:FindFirstChild("Win Streak")
        if winStreak then
            if winStreak:IsA("Folder") then
                local intVal = winStreak:FindFirstChildWhichIsA("IntValue")
                if intVal then intVal.Value = value end
            elseif winStreak:IsA("IntValue") then
                winStreak.Value = value
            end
        end
    end

    local stats = player:FindFirstChild("leaderstats")
    if stats then
        local ws = stats:FindFirstChild("Winstreak") or stats:FindFirstChild("WinStreak")
        if ws and ws:IsA("IntValue") then
            ws.Value = value
        end
    end

    pcall(function() player:SetAttribute("StatisticDuelsWinStreak", value) end)
    pcall(function() player:SetAttribute("WinStreak", value) end)
    pcall(function() player:SetAttribute("Winstreak", value) end)
    pcall(function() player:SetAttribute("Streak", value) end)
end

-- Spoof function for Elo
local function spoofElo(player, value)
    if player ~= LocalPlayer then return end
    if not SpooferConfig.enabled then return end

    local leaderstats = player:FindFirstChild("CustomLeaderstats")
    if leaderstats then
        local eloVal = leaderstats:FindFirstChild("Elo")
        if eloVal and eloVal:IsA("IntValue") then eloVal.Value = value end
        local ratingVal = leaderstats:FindFirstChild("Rating")
        if ratingVal and ratingVal:IsA("IntValue") then ratingVal.Value = value end
        local mmrVal = leaderstats:FindFirstChild("MMR")
        if mmrVal and mmrVal:IsA("IntValue") then mmrVal.Value = value end
    end

    local stats = player:FindFirstChild("leaderstats")
    if stats then
        local e = stats:FindFirstChild("Elo") or stats:FindFirstChild("Rating") or stats:FindFirstChild("MMR")
        if e and e:IsA("IntValue") then e.Value = value end
    end

    pcall(function() player:SetAttribute("Elo", value) end)
    pcall(function() player:SetAttribute("Rating", value) end)
    pcall(function() player:SetAttribute("MMR", value) end)
    pcall(function() player:SetAttribute("ELO", value) end)
end

-- Apply all spoofs
local function applyAllSpoofs()
    if not SpooferConfig.enabled then return end
    spoofLevel(LocalPlayer, SpooferConfig.level)
    spoofWinstreak(LocalPlayer, SpooferConfig.winstreak)
    spoofElo(LocalPlayer, SpooferConfig.elo)
end

-- Watch for CustomLeaderstats being added
local function watchLeaderstats(player)
    if player ~= LocalPlayer then return end
    local conn
    conn = player.ChildAdded:Connect(function(child)
        if child.Name == "CustomLeaderstats" then
            task.wait(0.1)
            applyAllSpoofs()
            if conn then conn:Disconnect() end
        end
    end)
    applyAllSpoofs()
end

watchLeaderstats(LocalPlayer)

-- Persistent loop
task.spawn(function()
    while task.wait(3) do
        if SpooferConfig.enabled then
            applyAllSpoofs()
        end
    end
end)

-- Load the Spoofer UI
function LoadSpooferUI()
    local SpooferGroup = Tabs.Spoofer:AddLeftGroupbox("Spoofer Settings", "settings")
    
    SpooferGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable all spoofing:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = SpooferGroup:AddLabel({
        Text = "Status: ✅ Active",
        DoesWrap = true,
        Size = 14,
    })
    
    SpooferGroup:AddToggle("SpooferToggle", {
        Text = "Enable Spoofing",
        Tooltip = "Toggle all spoofing on/off",
        Default = true,
        Callback = function(Value)
            SpooferConfig.enabled = Value
            if Value then
                statusLabel:SetText("Status: ✅ Active")
                applyAllSpoofs()
                Library:Notify({
                    Title = "Spoofing Enabled",
                    Description = "All spoofs are now active!",
                    Time = 2,
                })
            else
                statusLabel:SetText("Status: ❌ Disabled")
                Library:Notify({
                    Title = "Spoofing Disabled",
                    Description = "All spoofs have been disabled.",
                    Time = 2,
                })
            end
            print("🔄 Spoofing: " .. (Value and "ON" or "OFF"))
        end,
    })
    
    SpooferGroup:AddDivider()
    
    SpooferGroup:AddLabel({
        Text = "Level Spoofer",
        DoesWrap = true,
        Size = 15,
        Color = Color3.fromRGB(100, 200, 255),
    })
    
    SpooferGroup:AddTextBox("LevelTextBox", {
        Text = "Enter Level",
        Default = tostring(SpooferConfig.level),
        Numeric = true,
        Finished = true,
        Callback = function(Value)
            local num = tonumber(Value)
            if num and num > 0 then
                SpooferConfig.level = math.floor(num)
                if SpooferConfig.enabled then
                    spoofLevel(LocalPlayer, SpooferConfig.level)
                end
                print("📊 Level set to: " .. SpooferConfig.level)
                Library:Notify({
                    Title = "Level Updated",
                    Description = "Level set to: " .. SpooferConfig.level,
                    Time = 1,
                })
            else
                Library:Notify({
                    Title = "Invalid Input",
                    Description = "Please enter a valid number.",
                    Time = 2,
                })
            end
        end,
    })
    
    SpooferGroup:AddDivider()
    
    SpooferGroup:AddLabel({
        Text = "Winstreak Spoofer",
        DoesWrap = true,
        Size = 15,
        Color = Color3.fromRGB(255, 200, 100),
    })
    
    SpooferGroup:AddTextBox("WinstreakTextBox", {
        Text = "Enter Winstreak",
        Default = tostring(SpooferConfig.winstreak),
        Numeric = true,
        Finished = true,
        Callback = function(Value)
            local num = tonumber(Value)
            if num and num >= 0 then
                SpooferConfig.winstreak = math.floor(num)
                if SpooferConfig.enabled then
                    spoofWinstreak(LocalPlayer, SpooferConfig.winstreak)
                end
                print("📊 Winstreak set to: " .. SpooferConfig.winstreak)
                Library:Notify({
                    Title = "Winstreak Updated",
                    Description = "Winstreak set to: " .. SpooferConfig.winstreak,
                    Time = 1,
                })
            else
                Library:Notify({
                    Title = "Invalid Input",
                    Description = "Please enter a valid number.",
                    Time = 2,
                })
            end
        end,
    })
    
    SpooferGroup:AddDivider()
    
    SpooferGroup:AddLabel({
        Text = "Elo Spoofer",
        DoesWrap = true,
        Size = 15,
        Color = Color3.fromRGB(255, 150, 200),
    })
    
    SpooferGroup:AddTextBox("EloTextBox", {
        Text = "Enter Elo",
        Default = tostring(SpooferConfig.elo),
        Numeric = true,
        Finished = true,
        Callback = function(Value)
            local num = tonumber(Value)
            if num and num >= 0 then
                SpooferConfig.elo = math.floor(num)
                if SpooferConfig.enabled then
                    spoofElo(LocalPlayer, SpooferConfig.elo)
                end
                print("📊 Elo set to: " .. SpooferConfig.elo)
                Library:Notify({
                    Title = "Elo Updated",
                    Description = "Elo set to: " .. SpooferConfig.elo,
                    Time = 1,
                })
            else
                Library:Notify({
                    Title = "Invalid Input",
                    Description = "Please enter a valid number.",
                    Time = 2,
                })
            end
        end,
    })
    
    SpooferGroup:AddDivider()
    
    SpooferGroup:AddButton({
        Text = "Apply All Spoofs Now",
        Func = function()
            if SpooferConfig.enabled then
                applyAllSpoofs()
                Library:Notify({
                    Title = "Spoofs Applied",
                    Description = "Level: " .. SpooferConfig.level .. " | Winstreak: " .. SpooferConfig.winstreak .. " | Elo: " .. SpooferConfig.elo,
                    Time = 3,
                })
                print("✅ All spoofs applied!")
            else
                Library:Notify({
                    Title = "Spoofing Disabled",
                    Description = "Enable spoofing first!",
                    Time = 2,
                })
            end
        end,
    })
    
    SpooferGroup._statusLabel = statusLabel
end

-- ============================================================
-- LOAD ALL FEATURES IMMEDIATELY (NO KEY REQUIRED)
-- ============================================================

local FullUILoaded = false

function LoadFullUI()
    if FullUILoaded then return end
    FullUILoaded = true
    
    LoadSkinChangerUI()
    LoadRageBotUI()
    LoadVoidOrbitUI()
    LoadNoClipUI()
    LoadSilentAimUI()
    LoadAimBotUI()
    LoadESPUI()
    LoadAnimationUI()
    LoadNotificationUI()
    LoadUnlockAllUI()
    LoadBloxstrapUI()
    LoadStretchedUI()
    LoadCursorUI()
    LoadSpooferUI()  -- Load the Spoofer tab
    LoadUISettings()
    
    Library:Notify({
        Title = "Welcome!",
        Description = "All features unlocked! Enjoy!",
        Time = 3,
    })
end

task.spawn(function()
    task.wait(0.5)
    LoadFullUI()
end)

-- ============================================================
-- UNLOCK ALL TAB
-- ============================================================

function LoadUnlockAllUI()
    local UnlockGroup = Tabs.UnlockAll:AddLeftGroupbox("Unlock All", "unlock")
    
    UnlockGroup:AddLabel({
        Text = "Click the button below to unlock everything:",
        DoesWrap = true,
        Size = 16,
    })
    
    UnlockGroup:AddButton({
        Text = "🚀 Unlock All",
        Func = function()
            print("Launching Unlock All...")
            Library:Notify({
                Title = "Unlocking",
                Description = "Unlocking all features...",
                Time = 2,
            })
            
            task.spawn(function()
                RunUnlockAll()
            end)
        end,
    })
    
    UnlockGroup:AddLabel({
        Text = "⚠️ This will unlock all items in the game",
        DoesWrap = true,
        Size = 14,
        Color = Color3.fromRGB(255, 200, 0),
    })
    
    UnlockGroup:AddLabel({
        Text = "📌 Uses external script from pastefy",
        DoesWrap = true,
        Size = 13,
    })
end

function RunUnlockAll()
    print("Running Unlock All...")
    
    pcall(function()
        local success, result = pcall(function()
            return loadstring(game:HttpGet('https://pastefy.app/7wVhe3Ef/raw'))()
        end)
        
        if success then
            print("✅ Unlock All executed successfully!")
            Library:Notify({
                Title = "Success!",
                Description = "All items have been unlocked!",
                Time = 3,
            })
        else
            print("❌ Failed to execute Unlock All: " .. tostring(result))
            Library:Notify({
                Title = "Error!",
                Description = "Failed to unlock all items: " .. tostring(result),
                Time = 3,
            })
        end
    end)
end

-- ============================================================
-- BLOXSTRAP TAB
-- ============================================================

function LoadBloxstrapUI()
    local BloxstrapGroup = Tabs.Bloxstrap:AddLeftGroupbox("Bloxstrap", "settings")
    
    BloxstrapGroup:AddLabel({
        Text = "Click the button below to run Bloxstrap:",
        DoesWrap = true,
        Size = 16,
    })
    
    BloxstrapGroup:AddButton({
        Text = "⚡ Run Bloxstrap",
        Func = function()
            print("Running Bloxstrap...")
            Library:Notify({
                Title = "Running Bloxstrap",
                Description = "Bloxstrap is being initialized...",
                Time = 2,
            })
            
            task.spawn(function()
                RunBloxstrap()
            end)
        end,
    })
    
    BloxstrapGroup:AddLabel({
        Text = "⚠️ Bloxstrap may take a moment to load",
        DoesWrap = true,
        Size = 14,
        Color = Color3.fromRGB(255, 200, 0),
    })
    
    BloxstrapGroup:AddLabel({
        Text = "📌 Loads from GitHub repository",
        DoesWrap = true,
        Size = 13,
    })
end

function RunBloxstrap()
    print("Running Bloxstrap...")
    
    getgenv().autosetup = {
        path = 'Bloxstrap',
        setup = true
    }
    
    pcall(function()
        local success, result = pcall(function()
            return loadstring(game:HttpGet('https://raw.githubusercontent.com/qwertyui-is-back/Bloxstrap/main/Initiate.lua'), 'lol')()
        end)
        
        if success then
            print("✅ Bloxstrap executed successfully!")
            Library:Notify({
                Title = "Success!",
                Description = "Bloxstrap has been initialized!",
                Time = 3,
            })
        else
            print("❌ Failed to execute Bloxstrap: " .. tostring(result))
            Library:Notify({
                Title = "Error!",
                Description = "Failed to run Bloxstrap: " .. tostring(result),
                Time = 3,
            })
        end
    end)
end

-- ============================================================
-- SKIN CHANGER (Full unlocker)
-- ============================================================

local skinChangerRunning = false
local skinChangerConnections = {}

function LoadSkinChangerUI()
    local SkinGroup = Tabs.SkinChanger:AddLeftGroupbox("Skin Changer", "user")
    
    SkinGroup:AddLabel({
        Text = "Click the button below to activate the skin changer:",
        DoesWrap = true,
        Size = 16,
    })
    
    SkinGroup:AddButton({
        Text = "Activate Skin Changer",
        Func = function()
            if skinChangerRunning then
                Library:Notify({
                    Title = "Already Active",
                    Description = "Skin changer is already running!",
                    Time = 2,
                })
                return
            end
            
            print("Activating Skin Changer...")
            Library:Notify({
                Title = "Activating",
                Description = "Skin changer is being activated...",
                Time = 2,
            })
            
            task.spawn(function()
                RunSkinChanger()
            end)
        end,
    })
    
    local statusLabel = SkinGroup:AddLabel({
        Text = "Status: ❌ Not Active",
        DoesWrap = true,
        Size = 14,
    })
    
    skinChangerConnections.statusLabel = statusLabel
    
    local function updateSkinStatus(active)
        if active then
            statusLabel:SetText("Status: ✅ Active - All skins unlocked!")
        else
            statusLabel:SetText("Status: ❌ Not Active")
        end
    end
    
    skinChangerConnections.updateStatus = updateSkinStatus
end

function RunSkinChanger()
    if skinChangerRunning then return end
    skinChangerRunning = true
    
    if skinChangerConnections.updateStatus then
        skinChangerConnections.updateStatus(true)
    end
    
    print("Running Skin Changer...")
    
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
        _fakeEv.Parent = game.Players.LocalPlayer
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

    task.wait(4)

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

    local _cfgFile = "rivals_unlocker_config.json"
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
        if not _ok2 or not _raw or _raw == "" then return end        local _ok3, _dec = pcall(_http.JSONDecode, _http, _raw)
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
    
    Library:Notify({
        Title = "Success!",
        Description = "Skin changer has been activated successfully!",
        Time = 3,
    })
    print("Skin Changer activated successfully!")
end

-- ============================================================
-- RAGEBOT (OLD - WITH DESYNC)
-- ============================================================

local rageBotRunning = false
local rageBotInstance = nil

function LoadRageBotUI()
    local RageGroup = Tabs.RageBot:AddLeftGroupbox("RageBot", "bot")
    
    RageGroup:AddLabel({
        Text = "Click the button below to activate the rage bot:",
        DoesWrap = true,
        Size = 16,
    })
    
    RageGroup:AddButton({
        Text = "Activate RageBot",
        Func = function()
            if rageBotRunning then
                Library:Notify({
                    Title = "Already Active",
                    Description = "RageBot is already running!",
                    Time = 2,
                })
                return
            end
            
            print("Activating RageBot...")
            Library:Notify({
                Title = "Activating",
                Description = "RageBot is being activated...",
                Time = 2,
            })
            
            task.spawn(function()
                RunRageBot()
            end)
        end,
    })
    
    local statusLabel = RageGroup:AddLabel({
        Text = "Status: ❌ Not Active",
        DoesWrap = true,
        Size = 14,
    })
    
    RageGroup:AddButton({
        Text = "Deactivate RageBot",
        Func = function()
            if rageBotRunning and rageBotInstance then
                rageBotInstance:Shutdown()
                rageBotRunning = false
                rageBotInstance = nil
                statusLabel:SetText("Status: ❌ Not Active")
                
                Library:Notify({
                    Title = "RageBot Deactivated",
                    Description = "RageBot has been stopped!",
                    Time = 2,
                })
                print("RageBot deactivated!")
            else
                Library:Notify({
                    Title = "Not Active",
                    Description = "RageBot is not currently running!",
                    Time = 2,
                })
            end
        end,
    })
    
    RageGroup:AddSlider("RageBotFOVSlider", {
        Text = "FOV Radius",
        Default = 200,
        Min = 50,
        Max = 500,
        Rounding = 0,
        Callback = function(value)
            if rageBotRunning and rageBotInstance then
                _G.RageBotFOV = value
                print("🔄 RageBot FOV updated to: " .. value)
            end
            _G.RageBotFOV = value
        end
    })
    
    RageGroup._statusLabel = statusLabel
end

function RunRageBot()
    if rageBotRunning then return end
    
    if Tabs.RageBot and Tabs.RageBot._statusLabel then
        Tabs.RageBot._statusLabel:SetText("Status: 🔄 Activating...")
    end
    
    print("Running RageBot...")
    
    local __a1b2c3 = setmetatable({}, {
        __index = function(__d4e5f6, __g7h8i9)
            local __j0k1l2, __m3n4o5 = pcall(function()
                return game:GetService(__g7h8i9)
            end)
            if __m3n4o5 then
                return cloneref(__m3n4o5)
            end
            return nil
        end
    })

    local __p6q7r8 = getgenv()
    if __p6q7r8.__s9t0u1 then
        __p6q7r8.__s9t0u1:Shutdown()
    end

    local __v2w3x4 = __a1b2c3.Players
    local __y5z6a7 = __a1b2c3.RunService
    local __b8c9d0 = __a1b2c3.ReplicatedStorage
    local __e1f2g3 = __a1b2c3.Workspace
    local __h4i5j6 = __a1b2c3.UserInputService
    local __k7l8m9 = __v2w3x4.LocalPlayer
    local __n0o1p2 = __e1f2g3.CurrentCamera
    local __q3r4s5 = __k7l8m9.PlayerScripts
    local __t6u7v8 = require(__q3r4s5.Modules.ItemTypes.Gun)
    local __w9x0y1 = require(__b8c9d0.Modules.Utility)

    local __z2a3b4 = setmetatable({}, {
        __index = function(_, __c5d6e7)
            local __f8g9h0 = __k7l8m9.Character
            if not __f8g9h0 then return nil end
            if __c5d6e7 == "__root" then
                return __f8g9h0:FindFirstChild("HumanoidRootPart")
            elseif __c5d6e7 == "__head" then
                return __f8g9h0:FindFirstChild("Head")
            end
            return nil
        end
    })

    __p6q7r8.__s9t0u1 = {}

    do
        local __i1j2k3 = __p6q7r8.__s9t0u1

        function __i1j2k3:__init()
            self.__active = true
            self.__target = nil
            self.__desync = false
            self.__conn1 = nil
            self.__conn2 = nil
            self.__task1 = nil
            self.__oldfunc = nil
            self:__setup()
        end

        function __i1j2k3:__setup()
            self.__conn1 = __y5z6a7.Heartbeat:Connect(function()
                if not self.__active then return end
                self.__target = self:__find()
            end)

            local __l4m5n6 = __t6u7v8.StartShooting
            self.__oldfunc = __l4m5n6
            __t6u7v8.StartShooting = function(__o7p8q9, ...)
                local __r0s1t2 = {__l4m5n6(__o7p8q9, ...)}
                if not __o7p8q9.ClientFighter or not __o7p8q9.ClientFighter.IsLocalPlayer then
                    return unpack(__r0s1t2)
                end

                local __u3v4w5 = __r0s1t2[3]
                if not __u3v4w5 or typeof(__u3v4w5) ~= "table" then
                    return unpack(__r0s1t2)
                end

                __r0s1t2[4] = true
                local __x6y7z8 = self.__target

                if not self.__active or not __x6y7z8 or not __x6y7z8.Character then
                    return unpack(__r0s1t2)
                end

                if not self.__desync or self.__curr ~= __x6y7z8 then
                    self:__desync_start(__x6y7z8)
                    task.wait(0.1)
                end

                if self.__task1 then
                    task.cancel(self.__task1)
                    self.__task1 = nil
                end

                local __a9b0c1 = __x6y7z8.Character:FindFirstChild("Head")
                if not __a9b0c1 then return unpack(__r0s1t2) end

                local __d2e3f4 = __a9b0c1.Position
                local __g5h6i7 = __a9b0c1.CFrame
                local __j8k9l0 = __d2e3f4 - Vector3.new(0, 5, 0)
                local __m1n2o3 = CFrame.lookAt(__j8k9l0, __d2e3f4)
                local __p4q5r6 = __g5h6i7:ToObjectSpace(CFrame.new(__d2e3f4 + Vector3.new(math.random(), math.random(), math.random())))

                __u3v4w5[utf8.char(0)] = __w9x0y1:EncodeCFrame(CFrame.new(__j8k9l0, __d2e3f4) * CFrame.Angles(__m1n2o3:ToOrientation()))
                __u3v4w5[utf8.char(1)] = __w9x0y1:EncodeCFrame(CFrame.new(__d2e3f4) * CFrame.Angles(__m1n2o3:ToOrientation()))
                __u3v4w5[utf8.char(2)] = __a9b0c1
                __u3v4w5[utf8.char(3)] = __w9x0y1:EncodeCFrame(__p4q5r6)

                self.__task1 = task.delay(0.15, function()
                    self:__desync_stop()
                end)

                return unpack(__r0s1t2)
            end
        end

        function __i1j2k3:__find()
            local myChar = __k7l8m9.Character
            if not myChar then return nil end
            local myRoot = myChar:FindFirstChild("HumanoidRootPart")
            if not myRoot then return nil end
           
            local closest = nil
            local closestDist = math.huge
            local MAX_DISTANCE = _G.RageBotFOV or 200

            for _, player in next, __v2w3x4:GetPlayers() do
                if player == __k7l8m9 then continue end
                if player:GetAttribute("TeamID") == __k7l8m9:GetAttribute("TeamID") then continue end
               
                local char = player.Character
                if not char then continue end

                local root = char:FindFirstChild("HumanoidRootPart")
                local head = char:FindFirstChild("Head")
                local hum = char:FindFirstChildWhichIsA("Humanoid")
                
                if not (root and head and hum and hum.Health > 0) then continue end
               
                local dist = (myRoot.Position - root.Position).Magnitude
                
                if dist > MAX_DISTANCE then continue end
                
                if dist < closestDist then
                    closestDist = dist
                    closest = player
                end
            end
            
            return closest
        end

        function __i1j2k3:__desync_start(__c3d4e5)
            if self.__conn2 then self.__conn2:Disconnect() end
            self.__desync = true
            self.__curr = __c3d4e5

            self.__conn2 = __y5z6a7.Heartbeat:Connect(function()
                if not self.__desync then return end
                local __f6g7h8 = __z2a3b4.__root
                if not __f6g7h8 then return end

                local __i9j0k1 = __c3d4e5.Character and __c3d4e5.Character:FindFirstChild("HumanoidRootPart")
                if not __i9j0k1 then
                    self:__desync_stop()
                    return
                end

                local __l2m3n4 = __f6g7h8.CFrame
                local __o5p6q7 = __f6g7h8.Velocity
                local __r8s9t0 = __f6g7h8.RotVelocity

                __f6g7h8.CFrame = __i9j0k1.CFrame * CFrame.new(0, -5, 0)

                __y5z6a7:BindToRenderStep("__restore", 101, function()
                    __f6g7h8.CFrame = __l2m3n4
                    __f6g7h8.Velocity = __o5p6q7
                    __f6g7h8.RotVelocity = __r8s9t0
                    __y5z6a7:UnbindFromRenderStep("__restore")
                end)
            end)
        end

        function __i1j2k3:__desync_stop()
            self.__desync = false
            self.__curr = nil
            if self.__conn2 then
                self.__conn2:Disconnect()
                self.__conn2 = nil
            end
        end

        function __i1j2k3:Shutdown()
            self.__active = false
            if self.__conn1 then self.__conn1:Disconnect() end
            if self.__conn2 then self.__conn2:Disconnect() end
            if self.__task1 then task.cancel(self.__task1) end
            if self.__oldfunc then
                __t6u7v8.StartShooting = self.__oldfunc
            end
        end

        __i1j2k3:__init()
    end
    
    rageBotInstance = __p6q7r8.__s9t0u1
    rageBotRunning = true
    
    if Tabs.RageBot and Tabs.RageBot._statusLabel then
        Tabs.RageBot._statusLabel:SetText("Status: ✅ Active - RageBot running!")
    end
    
    local fovValue = _G.RageBotFOV or 200
    Library:Notify({
        Title = "Success!",
        Description = "RageBot activated! FOV: " .. fovValue,
        Time = 3,
    })
    print("RageBot activated successfully! FOV: " .. fovValue)
end

-- ============================================================
-- VOID + ORBIT TAB (¿v,o?)
-- ============================================================

function LoadVoidOrbitUI()
    local VoidOrbitGroup = Tabs["¿v,o?"]:AddLeftGroupbox("Void + Orbit", "orbit")
    
    VoidOrbitGroup:AddLabel({
        Text = "Click the button below to activate the Void + Orbit menu:",
        DoesWrap = true,
        Size = 16,
    })
    
    VoidOrbitGroup:AddButton({
        Text = "Launch Void + Orbit",
        Func = function()
            print("Launching Void + Orbit...")
            Library:Notify({
                Title = "Launching",
                Description = "Void + Orbit is being launched...",
                Time = 2,
            })
            
            task.spawn(function()
                RunVoidOrbit()
            end)
        end,
    })
    
    VoidOrbitGroup:AddLabel({
        Text = "Features:",
        DoesWrap = true,
        Size = 14,
    })
    
    VoidOrbitGroup:AddLabel({
        Text = "🕳️ Void - Teleports you to Y=19191982629268252711",
        DoesWrap = true,
        Size = 13,
    })
    
    VoidOrbitGroup:AddLabel({
        Text = "🌀 Orbit - Horizontal fast spin around your head",
        DoesWrap = true,
        Size = 13,
    })
    
    VoidOrbitGroup:AddLabel({
        Text = "GUI is draggable",
        DoesWrap = true,
        Size = 13,
    })
end

function RunVoidOrbit()
    print("Running Void + Orbit...")
    
    local _stbl
    _stbl = hookfunction(getrenv().setmetatable, newcclosure(function(tbl, mt)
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
            local function disableScripts(obj)
                pcall(function()
                    if obj:IsA("LocalScript") or obj:IsA("ModuleScript") then
                        local success, name = pcall(function() return obj.Name:lower() end)
                        if not success or not name then return end
                        local keywords = {"anticheat","ac","detection","ban","kick","security","moderation"}
                        for i = 1, #keywords do
                            if name:find(keywords[i]) then
                                pcall(function() obj.Disabled = true end)
                                break
                            end
                        end
                    end
                end)
            end
            
            pcall(function()
                local descendants = game:GetDescendants()
                for i = 1, #descendants do disableScripts(descendants[i]) end
            end)
            pcall(function() game.DescendantAdded:Connect(disableScripts) end)
        end)
        
        pcall(function()
            local network = game:GetService("NetworkClient")
            if not network then return end
            network.ChildAdded:Connect(function(child)
                pcall(function()
                    local success, name = pcall(function() return child.Name:lower() end)
                    if success and name then
                        if name:find("anticheat") or name:find("detection") then
                            pcall(function() child:Destroy() end)
                        end
                    end
                end)
            end)
        end)
    end)()

    pcall(function()
        local fakeEvent = Instance.new("RemoteEvent")
        fakeEvent.Name = "ClientAlert"
        fakeEvent.Parent = game.Players.LocalPlayer
    end)

    pcall(function()
        local replicatedFirst = game:GetService("ReplicatedFirst")
        local targetScript = replicatedFirst:WaitForChild("LocalScript3", 10)
        local gc = getgc(false)
        
        for i = 1, #gc do
            local func = gc[i]
            if type(func) ~= "function" then continue end
            
            local success, env = pcall(getfenv, func)
            if not success or type(env) ~= "table" then continue end
            
            local success2, scriptObj = pcall(function() return rawget(env, "script") end)
            if not success2 or not scriptObj or typeof(scriptObj) ~= "Instance" then continue end
            
            if scriptObj == targetScript then
                local success3, constants = pcall(debug.getconstants, func)
                if not success3 or type(constants) ~= "table" then continue end
                
                for j = 1, #constants do
                    local const = constants[j]
                    if type(const) == "string" and (const:find("TakeTheL") or const:find("ban") or const:find("kick")) then
                        pcall(function() hookfunction(func, function() end) end)
                        break
                    end
                end
            end
        end
    end)

    task.wait(4)

    local players = game:GetService("Players")
    local runService = game:GetService("RunService")
    local localPlayer = players.LocalPlayer
    local character = localPlayer.Character or localPlayer.CharacterAdded:Wait()
    local hrp = character:WaitForChild("HumanoidRootPart")
    
    local angle = 0
    local voidActive = false
    local orbitActive = false
    local voidConn, orbitConn
    
    local gui = Instance.new("ScreenGui", localPlayer.PlayerGui)
    gui.Name = "VoidOrbitMenu"
    gui.ResetOnSpawn = false
    
    local frame = Instance.new("Frame", gui)
    frame.Size = UDim2.new(0, 180, 0, 150)
    frame.Position = UDim2.new(0.5, -90, 0.5, -75)
    frame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
    frame.Active = true
    frame.Draggable = true
    Instance.new("UICorner", frame)
    local stroke = Instance.new("UIStroke", frame)
    stroke.Color = Color3.fromRGB(100, 100, 200)
    
    local title = Instance.new("TextLabel", frame)
    title.Size = UDim2.new(1, 0, 0, 30)
    title.BackgroundTransparency = 1
    title.Text = "Void & Orbit"
    title.TextColor3 = Color3.fromRGB(220, 220, 255)
    title.Font = Enum.Font.GothamBold
    title.TextSize = 16
    
    local voidBtn = Instance.new("TextButton", frame)
    voidBtn.Size = UDim2.new(0, 160, 0, 40)
    voidBtn.Position = UDim2.new(0, 10, 0, 40)
    voidBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
    voidBtn.Text = "VOID"
    voidBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    voidBtn.Font = Enum.Font.GothamBold
    voidBtn.TextSize = 15
    Instance.new("UICorner", voidBtn)
    
    voidBtn.Activated:Connect(function()
        voidActive = not voidActive
        if voidActive then
            voidBtn.BackgroundColor3 = Color3.fromRGB(60, 40, 150)
            voidBtn.Text = "VOID: ON"
            print("🕳️ Void: ON - Teleporting to Y=19191982629268252711")
            voidConn = runService.Heartbeat:Connect(function()
                if hrp and voidActive then
                    hrp.CFrame = CFrame.new(1, 19191982629268252711, 32)
                end
            end)
        else
            voidBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
            voidBtn.Text = "VOID"
            print("🕳️ Void: OFF")
            if voidConn then voidConn:Disconnect() voidConn = nil end
        end
    end)
    
    local orbitBtn = Instance.new("TextButton", frame)
    orbitBtn.Size = UDim2.new(0, 160, 0, 40)
    orbitBtn.Position = UDim2.new(0, 10, 0, 90)
    orbitBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
    orbitBtn.Text = "ORBIT"
    orbitBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    orbitBtn.Font = Enum.Font.GothamBold
    orbitBtn.TextSize = 15
    Instance.new("UICorner", orbitBtn)
    
    orbitBtn.Activated:Connect(function()
        orbitActive = not orbitActive
        if orbitActive then
            orbitBtn.BackgroundColor3 = Color3.fromRGB(60, 40, 150)
            orbitBtn.Text = "ORBIT: ON"
            print("🌀 Orbit: ON - Horizontal fast spin")
            orbitConn = runService.Heartbeat:Connect(function()
                local target = localPlayer.Character and localPlayer.Character:FindFirstChild("Head")
                if target and orbitActive then
                    angle = angle + 0.5
                    hrp.CFrame = CFrame.new(
                        target.Position + Vector3.new(math.cos(angle)*6, 0, math.sin(angle)*6),
                        target.Position
                    )
                end
            end)
        else
            orbitBtn.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
            orbitBtn.Text = "ORBIT"
            print("🌀 Orbit: OFF")
            if orbitConn then orbitConn:Disconnect() orbitConn = nil end
        end
    end)
    
    localPlayer.CharacterAdded:Connect(function(c)
        character = c
        hrp = c:WaitForChild("HumanoidRootPart")
        print("🔄 Character respawned")
    end)
    
    _G.VoidOrbit = {
        Void = {
            On = function()
                if not voidActive then
                    voidBtn.Activated:Fire()
                end
            end,
            Off = function()
                if voidActive then
                    voidBtn.Activated:Fire()
                end
            end,
            Toggle = function()
                voidBtn.Activated:Fire()
            end,
            Status = function()
                print("🕳️ VOID: " .. (voidActive and "ON" or "OFF"))
            end
        },
        Orbit = {
            On = function()
                if not orbitActive then
                    orbitBtn.Activated:Fire()
                end
            end,
            Off = function()
                if orbitActive then
                    orbitBtn.Activated:Fire()
                end
            end,
            Toggle = function()
                orbitBtn.Activated:Fire()
            end,
            Status = function()
                print("🌀 ORBIT: " .. (orbitActive and "ON" or "OFF"))
            end
        },
        Status = function()
            print("═══════════════════════════════════════════")
            print("🕳️ VOID & ORBIT STATUS:")
            print("  Void: " .. (voidActive and "ON" or "OFF"))
            print("  Orbit: " .. (orbitActive and "ON" or "OFF"))
            print("═══════════════════════════════════════════")
        end
    }
    
    Library:Notify({
        Title = "Success!",
        Description = "Void + Orbit menu launched!",
        Time = 3,
    })
    
    print("═══════════════════════════════════════════")
    print("✅ VOID & ORBIT + ANTI-CHEAT BYPASS LOADED!")
    print("═══════════════════════════════════════════")
end

-- ============================================================
-- NOCLIP (STANDALONE SYSTEM WITH TOGGLE)
-- ============================================================

local noclipStandaloneRunning = false
local noclipStandaloneEnabled = false
local noclipStandaloneGUI = nil
local noclipStandaloneConnections = {}

function LoadNoClipUI()
    local NoClipGroup = Tabs.NoClip:AddLeftGroupbox("Standalone NoClip System", "noclip")
    
    NoClipGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable the NoClip system:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = NoClipGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateStatus()
        if noclipStandaloneRunning and noclipStandaloneEnabled then
            statusLabel:SetText("Status: ✅ Active - Press N to toggle")
        elseif noclipStandaloneRunning and not noclipStandaloneEnabled then
            statusLabel:SetText("Status: ⏸️ Paused - Press N to enable")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    NoClipGroup:AddToggle("NoClipToggle", {
        Text = "Enable NoClip System",
        Tooltip = "Toggle Standalone NoClip on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling Standalone NoClip...")
                Library:Notify({
                    Title = "NoClip System Enabled",
                    Description = "Press N to toggle noclip on/off!",
                    Time = 3,
                })
                
                if not noclipStandaloneRunning then
                    task.spawn(function()
                        RunStandaloneNoClip()
                    end)
                end
                updateStatus()
            else
                print("Disabling Standalone NoClip...")
                Library:Notify({
                    Title = "NoClip System Disabled",
                    Description = "Standalone NoClip has been disabled.",
                    Time = 2,
                })
                
                if noclipStandaloneRunning then
                    StopStandaloneNoClip()
                end
                updateStatus()
            end
        end,
    })
    
    NoClipGroup:AddLabel({
        Text = "Controls:",
        DoesWrap = true,
        Size = 14,
    })
    
    NoClipGroup:AddLabel({
        Text = "🟢 N Key - Toggle noclip on/off",
        DoesWrap = true,
        Size = 13,
    })
    
    NoClipGroup:AddLabel({
        Text = "🟢 Right Alt - Show/Hide GUI",
        DoesWrap = true,
        Size = 13,
    })
    
    NoClipGroup:AddLabel({
        Text = "🟢 Click GUI button - Toggle noclip",
        DoesWrap = true,
        Size = 13,
    })
    
    NoClipGroup:AddLabel({
        Text = "🟢 Drag window - Move anywhere",
        DoesWrap = true,
        Size = 13,
    })
    
    NoClipGroup._statusLabel = statusLabel
    NoClipGroup._updateStatus = updateStatus
end

function StopStandaloneNoClip()
    noclipStandaloneRunning = false
    noclipStandaloneEnabled = false
    
    for _, conn in ipairs(noclipStandaloneConnections) do
        conn:Disconnect()
    end
    noclipStandaloneConnections = {}
    
    if noclipStandaloneGUI then
        noclipStandaloneGUI:Destroy()
        noclipStandaloneGUI = nil
    end
    
    local char = game.Players.LocalPlayer.Character
    if char then
        for _, part in pairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
            hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
        end
    end
    
    if _G.NoClip then
        _G.NoClip.Off()
    end
    
    print("Standalone NoClip stopped!")
end

function RunStandaloneNoClip()
    if noclipStandaloneRunning then return end
    
    if Tabs.NoClip and Tabs.NoClip._updateStatus then
        Tabs.NoClip._updateStatus()
    end
    
    print("Running Standalone NoClip...")
    
    local g = game
    local plrs = g:GetService("Players")
    local rs = g:GetService("RunService")
    local lp = plrs.LocalPlayer
    local uis = g:GetService("UserInputService")
    
    local function toggleNoclip()
        noclipStandaloneEnabled = not noclipStandaloneEnabled
        local char = lp.Character
        if char then
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = not noclipStandaloneEnabled
                end
            end
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                if noclipStandaloneEnabled then
                    hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                else
                    hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
                    hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
                end
            end
        end
        return noclipStandaloneEnabled
    end
    
    local renderConnection = rs.RenderStepped:Connect(function()
        if noclipStandaloneEnabled then
            local char = lp.Character
            if char then
                for _, part in pairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then
                    hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                end
            end
        end
    end)
    table.insert(noclipStandaloneConnections, renderConnection)
    
    local function createNoclipGUI()
        local screenGui = Instance.new("ScreenGui")
        screenGui.Name = "NoclipGUI"
        screenGui.Parent = g:GetService("CoreGui")
        screenGui.Enabled = true
        noclipStandaloneGUI = screenGui
        
        local mainFrame = Instance.new("Frame")
        mainFrame.Name = "MainFrame"
        mainFrame.Size = UDim2.new(0, 220, 0, 140)
        mainFrame.Position = UDim2.new(0.5, -110, 0.5, -70)
        mainFrame.BackgroundColor3 = Color3.new(0.08, 0.08, 0.12)
        mainFrame.BackgroundTransparency = 0.1
        mainFrame.BorderSizePixel = 0
        mainFrame.Parent = screenGui
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 12)
        corner.Parent = mainFrame
        
        local title = Instance.new("TextLabel")
        title.Name = "Title"
        title.Size = UDim2.new(1, 0, 0, 35)
        title.Position = UDim2.new(0, 0, 0, 0)
        title.BackgroundColor3 = Color3.new(0.2, 0.4, 0.8)
        title.BackgroundTransparency = 0.2
        title.Text = "🚪 NOCLIP SYSTEM"
        title.TextColor3 = Color3.new(1, 1, 1)
        title.TextScaled = true
        title.Font = Enum.Font.GothamBold
        title.Parent = mainFrame
        
        local titleCorner = Instance.new("UICorner")
        titleCorner.CornerRadius = UDim.new(0, 12)
        titleCorner.Parent = title
        
        local statusLabel = Instance.new("TextLabel")
        statusLabel.Name = "StatusLabel"
        statusLabel.Size = UDim2.new(0.8, 0, 0, 25)
        statusLabel.Position = UDim2.new(0.1, 0, 0, 40)
        statusLabel.BackgroundTransparency = 1
        statusLabel.Text = "Status: ❌ Off"
        statusLabel.TextColor3 = Color3.new(1, 0.3, 0.3)
        statusLabel.TextScaled = true
        statusLabel.Font = Enum.Font.GothamBold
        statusLabel.Parent = mainFrame
        
        local toggleButton = Instance.new("TextButton")
        toggleButton.Name = "ToggleButton"
        toggleButton.Size = UDim2.new(0.8, 0, 0, 45)
        toggleButton.Position = UDim2.new(0.1, 0, 0, 70)
        toggleButton.BackgroundColor3 = Color3.new(0.3, 0.3, 0.3)
        toggleButton.Text = "🔴 NOCLIP: OFF"
        toggleButton.TextColor3 = Color3.new(1, 1, 1)
        toggleButton.TextScaled = true
        toggleButton.Font = Enum.Font.GothamBold
        toggleButton.Parent = mainFrame
        
        local toggleCorner = Instance.new("UICorner")
        toggleCorner.CornerRadius = UDim.new(0, 8)
        toggleCorner.Parent = toggleButton
        
        local closeButton = Instance.new("TextButton")
        closeButton.Name = "CloseButton"
        closeButton.Size = UDim2.new(0, 30, 0, 30)
        closeButton.Position = UDim2.new(1, -40, 0, 3)
        closeButton.BackgroundColor3 = Color3.new(0.8, 0.2, 0.2)
        closeButton.Text = "✕"
        closeButton.TextColor3 = Color3.new(1, 1, 1)
        closeButton.TextScaled = true
        closeButton.Font = Enum.Font.GothamBold
        closeButton.Parent = mainFrame
        
        local closeCorner = Instance.new("UICorner")
        closeCorner.CornerRadius = UDim.new(0, 8)
        closeCorner.Parent = closeButton
        
        toggleButton.MouseButton1Click:Connect(function()
            local state = toggleNoclip()
            toggleButton.BackgroundColor3 = state and Color3.new(0, 1, 0) or Color3.new(0.3, 0.3, 0.3)
            toggleButton.Text = state and "✅ NOCLIP: ON" or "🔴 NOCLIP: OFF"
            statusLabel.Text = state and "Status: ✅ Active" or "Status: ❌ Off"
            statusLabel.TextColor3 = state and Color3.new(0, 1, 0) or Color3.new(1, 0.3, 0.3)
            print(state and "🟢 Noclip ENABLED" or "🔴 Noclip DISABLED")
            
            if Tabs.NoClip and Tabs.NoClip._updateStatus then
                Tabs.NoClip._updateStatus()
            end
        end)
        
        closeButton.MouseButton1Click:Connect(function()
            screenGui.Enabled = false
        end)
        
        local dragToggle = false
        local dragInput = nil
        local dragStart = nil
        local startPos = nil
        
        mainFrame.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragToggle = true
                dragStart = input.Position
                startPos = mainFrame.Position
                input.Changed:Connect(function()
                    if input.UserInputState == Enum.UserInputState.End then
                        dragToggle = false
                    end
                end)
            end
        end)
        
        mainFrame.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                dragInput = input
            end
        end)
        
        g:GetService("RunService").Heartbeat:Connect(function()
            if dragToggle and dragInput then
                local delta = dragInput.Position - dragStart
                mainFrame.Position = UDim2.new(
                    startPos.X.Scale,
                    startPos.X.Offset + delta.X,
                    startPos.Y.Scale,
                    startPos.Y.Offset + delta.Y
                )
            end
        end)
        
        return screenGui
    end
    
    createNoclipGUI()
    
    local keybindConnection = uis.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then return end
        if input.KeyCode == Enum.KeyCode.N then
            local state = toggleNoclip()
            if noclipStandaloneGUI then
                local mainFrame = noclipStandaloneGUI:FindFirstChild("MainFrame")
                if mainFrame then
                    local toggleButton = mainFrame:FindFirstChild("ToggleButton")
                    local statusLabel = mainFrame:FindFirstChild("StatusLabel")
                    if toggleButton then
                        toggleButton.BackgroundColor3 = state and Color3.new(0, 1, 0) or Color3.new(0.3, 0.3, 0.3)
                        toggleButton.Text = state and "✅ NOCLIP: ON" or "🔴 NOCLIP: OFF"
                    end
                    if statusLabel then
                        statusLabel.Text = state and "Status: ✅ Active" or "Status: ❌ Off"
                        statusLabel.TextColor3 = state and Color3.new(0, 1, 0) or Color3.new(1, 0.3, 0.3)
                    end
                end
            end
            print(state and "🟢 Noclip ENABLED (N key)" or "🔴 Noclip DISABLED (N key)")
            if Tabs.NoClip and Tabs.NoClip._updateStatus then
                Tabs.NoClip._updateStatus()
            end
        end
    end)
    table.insert(noclipStandaloneConnections, keybindConnection)
    
    local guiKeybindConnection = uis.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then return end
        if input.KeyCode == Enum.KeyCode.RightAlt then
            if noclipStandaloneGUI then
                noclipStandaloneGUI.Enabled = not noclipStandaloneGUI.Enabled
                print(noclipStandaloneGUI.Enabled and "🟢 Noclip GUI Visible" or "🔴 Noclip GUI Hidden")
            end
        end
    end)
    table.insert(noclipStandaloneConnections, guiKeybindConnection)
    
    _G.NoClip = {
        Toggle = function()
            local state = toggleNoclip()
            print(state and "🟢 Noclip ENABLED" or "🔴 Noclip DISABLED")
            if Tabs.NoClip and Tabs.NoClip._updateStatus then
                Tabs.NoClip._updateStatus()
            end
            return state
        end,
        On = function()
            if not noclipStandaloneEnabled then
                toggleNoclip()
            end
            if Tabs.NoClip and Tabs.NoClip._updateStatus then
                Tabs.NoClip._updateStatus()
            end
        end,
        Off = function()
            if noclipStandaloneEnabled then
                toggleNoclip()
            end
            if Tabs.NoClip and Tabs.NoClip._updateStatus then
                Tabs.NoClip._updateStatus()
            end
        end,
        Status = function()
            print("═══════════════════════════════════════════")
            print("🚪 NOCLIP STATUS:")
            print("  Active: " .. tostring(noclipStandaloneEnabled))
            print("  System Running: " .. tostring(noclipStandaloneRunning))
            print("  Controls: N key to toggle, Right Alt for GUI")
            print("═══════════════════════════════════════════")
        end
    }
    
    noclipStandaloneRunning = true
    
    if Tabs.NoClip and Tabs.NoClip._updateStatus then
        Tabs.NoClip._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "Standalone NoClip activated! Press N to toggle.",
        Time = 3,
    })
    
    print("=== NOCLIP SYSTEM LOADED ===")
end

-- ============================================================
-- SILENT AIM
-- ============================================================

local silentAimProvidedRunning = false
local silentAimProvidedConnections = {}
local silentAimProvidedFOVCircle = nil
local silentAimProvidedOldRaycast = nil

function LoadSilentAimUI()
    local SilentGroup = Tabs.SilentAim:AddLeftGroupbox("Silent Aim", "crosshair")
    
    SilentGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable Silent Aim:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = SilentGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateStatus()
        if silentAimProvidedRunning then
            statusLabel:SetText("Status: ✅ Active - Silent Aim enabled!")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    SilentGroup:AddToggle("SilentAimToggle", {
        Text = "Enable Silent Aim",
        Tooltip = "Toggle Silent Aim on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling Silent Aim...")
                Library:Notify({
                    Title = "Silent Aim Enabled",
                    Description = "Silent Aim is now active!",
                    Time = 2,
                })
                
                if not silentAimProvidedRunning then
                    task.spawn(function()
                        RunSilentAimProvided()
                    end)
                end
                updateStatus()
            else
                print("Disabling Silent Aim...")
                Library:Notify({
                    Title = "Silent Aim Disabled",
                    Description = "Silent Aim has been disabled.",
                    Time = 2,
                })
                
                if silentAimProvidedRunning then
                    StopSilentAimProvided()
                end
                updateStatus()
            end
        end,
    })
    
    SilentGroup:AddLabel({
        Text = "Aims at nearest enemy in FOV",
        DoesWrap = true,
        Size = 14,
    })
    
    SilentGroup:AddLabel({
        Text = "🟣 White FOV Circle",
        DoesWrap = true,
        Size = 13,
    })
    
    SilentGroup:AddLabel({
        Text = "🎯 Targets Head by default",
        DoesWrap = true,
        Size = 13,
    })
    
    SilentGroup._statusLabel = statusLabel
    SilentGroup._updateStatus = updateStatus
end

function StopSilentAimProvided()
    silentAimProvidedRunning = false
    
    for _, conn in ipairs(silentAimProvidedConnections) do
        conn:Disconnect()
    end
    silentAimProvidedConnections = {}
    
    if silentAimProvidedFOVCircle then
        silentAimProvidedFOVCircle:Remove()
        silentAimProvidedFOVCircle = nil
    end
    
    if silentAimProvidedOldRaycast then
        local phem7 = require(game:GetService("ReplicatedStorage").Modules.Utility)
        phem7.Raycast = silentAimProvidedOldRaycast
        silentAimProvidedOldRaycast = nil
    end
    
    if _G.SilentAim then
        _G.SilentAim.Off = nil
    end
    
    print("Silent Aim stopped!")
end

function RunSilentAimProvided()
    if silentAimProvidedRunning then return end
    
    if Tabs.SilentAim and Tabs.SilentAim._updateStatus then
        Tabs.SilentAim._updateStatus()
    end
    
    print("Running Silent Aim...")
    
    getgenv().Config = {
        HitPart = "Head",
        FOVRadius = 300,
        ShowFOV = true
    }

    local phem1_plrs = game:GetService("Players")
    local phem2_cs = game:GetService("CollectionService")
    local phem5 = game:GetService("ReplicatedStorage")
    local phem6 = phem1_plrs.LocalPlayer
    local phem7 = require(phem5.Modules.Utility)
    local phem8 = phem7.Raycast

    silentAimProvidedOldRaycast = phem8

    silentAimProvidedFOVCircle = Drawing.new("Circle")
    silentAimProvidedFOVCircle.Visible = getgenv().Config.ShowFOV
    silentAimProvidedFOVCircle.Radius = getgenv().Config.FOVRadius
    silentAimProvidedFOVCircle.Color = Color3.fromRGB(255, 255, 255)
    silentAimProvidedFOVCircle.Thickness = 1
    silentAimProvidedFOVCircle.Filled = false

    local renderConnection = game:GetService("RunService").RenderStepped:Connect(function()
        if silentAimProvidedFOVCircle then
            silentAimProvidedFOVCircle.Position = workspace.CurrentCamera.ViewportSize / 2
            silentAimProvidedFOVCircle.Radius = getgenv().Config.FOVRadius
            silentAimProvidedFOVCircle.Visible = getgenv().Config.ShowFOV
        end
    end)
    table.insert(silentAimProvidedConnections, renderConnection)

    local function phem9()
        local phem10 = Vector2.new(workspace.CurrentCamera.ViewportSize.X / 2, workspace.CurrentCamera.ViewportSize.Y / 2)
        local phem11 = nil
        local phem12 = getgenv().Config.FOVRadius
        for phem13, phem14 in phem2_cs:GetTagged("Entity") do
            if phem14 == phem6.Character then 
                continue 
            end
            local phem15 = phem14:FindFirstChild(getgenv().Config.HitPart, true)
            if not phem15 or not phem15:IsA("BasePart") then 
                continue 
            end
            local phem16, phem17 = workspace.CurrentCamera:WorldToViewportPoint(phem15.Position)
            if not phem17 then 
                continue 
            end
            local phem18 = (phem10 - Vector2.new(phem16.X, phem16.Y)).Magnitude
            if phem18 < phem12 then
                phem12 = phem18
                phem11 = phem15
            end
        end
        return phem11
    end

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
    
    _G.SilentAim = {
        SetFOV = function(radius)
            getgenv().Config.FOVRadius = radius or 300
            if silentAimProvidedFOVCircle then
                silentAimProvidedFOVCircle.Radius = getgenv().Config.FOVRadius
            end
            print("🎯 FOV Radius set to: " .. getgenv().Config.FOVRadius)
        end,
        SetHitPart = function(part)
            getgenv().Config.HitPart = part or "Head"
            print("🎯 Hit Part set to: " .. getgenv().Config.HitPart)
        end,
        ToggleFOV = function(state)
            getgenv().Config.ShowFOV = state
            if silentAimProvidedFOVCircle then
                silentAimProvidedFOVCircle.Visible = state
            end
            print("🎯 FOV Circle visible: " .. tostring(getgenv().Config.ShowFOV))
        end,
        Status = function()
            print("═══════════════════════════════════════════")
            print("🎯 SILENT AIM STATUS:")
            print("  Hit Part: " .. getgenv().Config.HitPart)
            print("  FOV Radius: " .. getgenv().Config.FOVRadius)
            print("  FOV Visible: " .. tostring(getgenv().Config.ShowFOV))
            print("═══════════════════════════════════════════")
        end
    }
    
    silentAimProvidedRunning = true
    
    if Tabs.SilentAim and Tabs.SilentAim._updateStatus then
        Tabs.SilentAim._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "Silent Aim activated!",
        Time = 3,
    })
    
    print("✅ SILENT AIM LOADED!")
end

-- ============================================================
-- AIMBOT (COMBINED SYSTEM)
-- ============================================================

local combinedAimbotRunning = false
local combinedAimbotConnections = {}
local combinedAimbotFOVCircle = nil
local combinedAimbotOldRaycast = nil
local combinedAimbotConfig = {
    Enabled = false,
    SilentAimEnabled = false,
    VisualAimEnabled = false,
    Smoothing = 0.3,
    FOVRadius = 200,
    AimPart = "Head",
    ShowFOV = false,
}

function LoadAimBotUI()
    local AimBotGroup = Tabs.AimBot:AddLeftGroupbox("Combined Aimbot System", "crosshair")
    
    AimBotGroup:AddLabel({
        Text = "⚠️ WARNING: This feature may result in a ban!",
        DoesWrap = true,
        Size = 16,
        Color = Color3.fromRGB(255, 0, 0),
    })
    
    AimBotGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable the combined aimbot:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = AimBotGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateStatus()
        if combinedAimbotRunning and combinedAimbotConfig.Enabled then
            statusLabel:SetText("Status: ✅ Active - Press L to toggle")
        elseif combinedAimbotRunning and not combinedAimbotConfig.Enabled then
            statusLabel:SetText("Status: ⏸️ Paused - Press L to enable")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    AimBotGroup:AddToggle("CombinedAimbotToggle", {
        Text = "Enable Combined Aimbot",
        Tooltip = "Toggle Combined Aimbot on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling Combined Aimbot...")
                Library:Notify({
                    Title = "Combined Aimbot Enabled",
                    Description = "Press L to toggle aimbot on/off!",
                    Time = 3,
                })
                
                if not combinedAimbotRunning then
                    task.spawn(function()
                        RunCombinedAimbot()
                    end)
                end
                updateStatus()
            else
                print("Disabling Combined Aimbot...")
                Library:Notify({
                    Title = "Combined Aimbot Disabled",
                    Description = "Combined Aimbot has been disabled.",
                    Time = 2,
                })
                
                if combinedAimbotRunning then
                    StopCombinedAimbot()
                end
                updateStatus()
            end
        end,
    })
    
    AimBotGroup:AddDivider()
    
    AimBotGroup:AddLabel({
        Text = "Aimbot Modes:",
        DoesWrap = true,
        Size = 14,
    })
    
    AimBotGroup:AddToggle("SilentAimMode", {
        Text = "Silent Aim (Bullet Redirect)",
        Tooltip = "Redirects bullets to target",
        Default = false,
        Callback = function(Value)
            combinedAimbotConfig.SilentAimEnabled = Value
            print("🔇 Silent Aim: " .. (Value and "ON" or "OFF"))
        end,
    })
    
    AimBotGroup:AddToggle("VisualAimMode", {
        Text = "Visual Aim (Camera Lock)",
        Tooltip = "Locks camera to target",
        Default = false,
        Callback = function(Value)
            combinedAimbotConfig.VisualAimEnabled = Value
            print("👁️ Visual Aim: " .. (Value and "ON" or "OFF"))
        end,
    })
    
    AimBotGroup:AddDivider()
    
    AimBotGroup:AddLabel({
        Text = "Settings:",
        DoesWrap = true,
        Size = 14,
    })
    
    AimBotGroup:AddSlider("CombinedAimbotFOV", {
        Text = "FOV Radius",
        Default = 200,
        Min = 50,
        Max = 800,
        Rounding = 0,
        Callback = function(value)
            combinedAimbotConfig.FOVRadius = value
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Radius = value
            end
            print("🎯 FOV Radius set to: " .. value)
        end
    })
    
    AimBotGroup:AddSlider("CombinedAimbotSmoothing", {
        Text = "Aim Smoothing",
        Default = 3,
        Min = 1,
        Max = 10,
        Rounding = 0,
        Callback = function(value)
            combinedAimbotConfig.Smoothing = value / 10
            print("🎯 Smoothing set to: " .. combinedAimbotConfig.Smoothing)
        end
    })
    
    AimBotGroup:AddDropdown("CombinedAimbotPart", {
        Values = { "Head", "HumanoidRootPart" },
        Default = "Head",
        Text = "Target Body Part",
        Callback = function(Value)
            combinedAimbotConfig.AimPart = Value
            print("🎯 Target Part set to: " .. Value)
        end,
    })
    
    AimBotGroup:AddToggle("CombinedAimbotShowFOV", {
        Text = "Show FOV Circle",
        Tooltip = "Display FOV circle on screen",
        Default = false,
        Callback = function(Value)
            combinedAimbotConfig.ShowFOV = Value
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Visible = Value and combinedAimbotConfig.Enabled
            end
            print("🔄 FOV Circle: " .. (Value and "Visible" or "Hidden"))
        end,
    })
    
    AimBotGroup._statusLabel = statusLabel
    AimBotGroup._updateStatus = updateStatus
end

function StopCombinedAimbot()
    combinedAimbotRunning = false
    combinedAimbotConfig.Enabled = false
    
    for _, conn in ipairs(combinedAimbotConnections) do
        conn:Disconnect()
    end
    combinedAimbotConnections = {}
    
    if combinedAimbotFOVCircle then
        combinedAimbotFOVCircle:Remove()
        combinedAimbotFOVCircle = nil
    end
    
    if combinedAimbotOldRaycast then
        local util = require(game:GetService("ReplicatedStorage").Modules.Utility)
        util.Raycast = combinedAimbotOldRaycast
        combinedAimbotOldRaycast = nil
    end
    
    if _G.Aimbot then
        _G.Aimbot.Off()
    end
    
    print("Combined Aimbot stopped!")
end

function RunCombinedAimbot()
    if combinedAimbotRunning then return end
    
    if Tabs.AimBot and Tabs.AimBot._updateStatus then
        Tabs.AimBot._updateStatus()
    end
    
    print("Running Combined Aimbot...")
    
    local g = game
    local plrs = g:GetService("Players")
    local rs = g:GetService("RunService")
    local lp = plrs.LocalPlayer
    local uis = g:GetService("UserInputService")
    local mouse = lp:GetMouse()
    local rep = g:GetService("ReplicatedStorage")
    local cam = workspace.CurrentCamera
    
    local util = require(rep.Modules.Utility)
    
    combinedAimbotOldRaycast = util.Raycast
    
    local function getTargets()
        local targets = {}
        local char = lp.Character
        if not char then return targets end
        
        for _, v in pairs(plrs:GetPlayers()) do
            if v ~= lp and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = v.Character.HumanoidRootPart
                local hum = v.Character:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    table.insert(targets, {
                        Player = v,
                        Character = v.Character,
                        RootPart = hrp,
                        Humanoid = hum,
                        Head = v.Character:FindFirstChild("Head")
                    })
                end
            end
        end
        return targets
    end
    
    local function getClosestToCenter()
        local char = lp.Character
        if not char then return end
        
        local targets = getTargets()
        if #targets == 0 then return end
        
        local best, bestDist = nil, combinedAimbotConfig.FOVRadius
        local viewportSize = cam.ViewportSize / 2
        
        for _, target in pairs(targets) do
            local rootPart = target.RootPart
            if rootPart then
                local pos, onScreen = cam:WorldToViewportPoint(rootPart.Position)
                if onScreen then
                    local dist = (Vector2.new(pos.X, pos.Y) - viewportSize).Magnitude
                    if dist < bestDist then
                        best = target
                        bestDist = dist
                    end
                end
            end
        end
        return best
    end
    
    local function getTargetPart(target)
        if not target then return end
        if combinedAimbotConfig.AimPart == "Head" and target.Head then
            return target.Head
        elseif combinedAimbotConfig.AimPart == "HumanoidRootPart" and target.RootPart then
            return target.RootPart
        else
            return target.Head or target.RootPart
        end
    end
    
    local old_ray = util.Raycast
    util.Raycast = function(s, o, d, len, f, ft, viz)
        if combinedAimbotConfig.SilentAimEnabled and combinedAimbotConfig.Enabled and len == 999 and len > 100 and f then
            local target = getClosestToCenter()
            local targetPart = getTargetPart(target)
            if targetPart then
                local hitpos = targetPart.Position
                if not combinedAimbotConfig.VisualAimEnabled then
                    hitpos = hitpos + Vector3.new(
                        math.random(-100, 100) / 1000,
                        math.random(-100, 100) / 1000,
                        math.random(-100, 100) / 1000
                    )
                end
                return {
                    Position = hitpos,
                    Distance = (hitpos - o).Magnitude,
                    Instance = targetPart,
                    Material = targetPart.Material,
                    Normal = Vector3.yAxis
                }
            end
        end
        return old_ray(s, o, d, len, f, ft, viz)
    end
    
    local function updateVisualAim()
        if not combinedAimbotConfig.VisualAimEnabled or not combinedAimbotConfig.Enabled then return end
        
        local target = getClosestToCenter()
        local targetPart = getTargetPart(target)
        if not targetPart then return end
        
        local currentCF = cam.CFrame
        local targetCF = CFrame.new(currentCF.Position, targetPart.Position)
        cam.CFrame = currentCF:Lerp(targetCF, combinedAimbotConfig.Smoothing)
    end
    
    local function createFOVCircle()
        if combinedAimbotFOVCircle then
            combinedAimbotFOVCircle.Visible = false
            combinedAimbotFOVCircle = nil
        end
        
        if not combinedAimbotConfig.ShowFOV or not combinedAimbotConfig.Enabled then return end
        
        combinedAimbotFOVCircle = Drawing.new("Circle")
        combinedAimbotFOVCircle.Thickness = 1
        combinedAimbotFOVCircle.NumSides = 64
        combinedAimbotFOVCircle.Radius = combinedAimbotConfig.FOVRadius
        combinedAimbotFOVCircle.Color = Color3.new(0, 1, 0)
        combinedAimbotFOVCircle.Filled = false
        combinedAimbotFOVCircle.Position = cam.ViewportSize / 2
        combinedAimbotFOVCircle.Visible = true
        combinedAimbotFOVCircle.Transparency = 0.5
    end
    
    local function toggleAimbot()
        combinedAimbotConfig.Enabled = not combinedAimbotConfig.Enabled
        
        if combinedAimbotConfig.Enabled then
            print("🎯 Combined Aimbot: ON")
            print("📌 Silent Aim: " .. (combinedAimbotConfig.SilentAimEnabled and "ON" or "OFF"))
            print("📌 Visual Aim: " .. (combinedAimbotConfig.VisualAimEnabled and "ON" or "OFF"))
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Visible = combinedAimbotConfig.ShowFOV
            end
        else
            print("🎯 Combined Aimbot: OFF")
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Visible = false
            end
        end
        
        if Tabs.AimBot and Tabs.AimBot._updateStatus then
            Tabs.AimBot._updateStatus()
        end
    end
    
    local keybindConnection = uis.InputBegan:Connect(function(input)
        if input.KeyCode == Enum.KeyCode.L then
            toggleAimbot()
        end
    end)
    table.insert(combinedAimbotConnections, keybindConnection)
    
    local renderConnection = rs.RenderStepped:Connect(function()
        if combinedAimbotFOVCircle and combinedAimbotFOVCircle.Visible then
            combinedAimbotFOVCircle.Position = cam.ViewportSize / 2
            combinedAimbotFOVCircle.Radius = combinedAimbotConfig.FOVRadius
        end
        
        updateVisualAim()
        
        if combinedAimbotConfig.ShowFOV and combinedAimbotConfig.Enabled and not combinedAimbotFOVCircle then
            createFOVCircle()
        end
    end)
    table.insert(combinedAimbotConnections, renderConnection)
    
    _G.Aimbot = {
        Toggle = toggleAimbot,
        On = function()
            combinedAimbotConfig.Enabled = true
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Visible = combinedAimbotConfig.ShowFOV
            end
            print("🎯 Combined Aimbot: ON")
            if Tabs.AimBot and Tabs.AimBot._updateStatus then
                Tabs.AimBot._updateStatus()
            end
        end,
        Off = function()
            combinedAimbotConfig.Enabled = false
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Visible = false
            end
            print("🎯 Combined Aimbot: OFF")
            if Tabs.AimBot and Tabs.AimBot._updateStatus then
                Tabs.AimBot._updateStatus()
            end
        end,
        SetFOV = function(radius)
            combinedAimbotConfig.FOVRadius = radius or 200
            if combinedAimbotFOVCircle then
                combinedAimbotFOVCircle.Radius = combinedAimbotConfig.FOVRadius
            end
            print("🎯 FOV Radius set to: " .. combinedAimbotConfig.FOVRadius)
        end,
        SetSmoothing = function(value)
            combinedAimbotConfig.Smoothing = math.clamp(value or 0.3, 0, 1)
            print("🎯 Smoothing set to: " .. combinedAimbotConfig.Smoothing)
        end,
        SetHitPart = function(part)
            combinedAimbotConfig.AimPart = part or "Head"
            print("🎯 Target Part set to: " .. combinedAimbotConfig.AimPart)
        end,
        ToggleSilentAim = function(state)
            combinedAimbotConfig.SilentAimEnabled = state
            print("🔇 Silent Aim: " .. (state and "ON" or "OFF"))
        end,
        ToggleVisualAim = function(state)
            combinedAimbotConfig.VisualAimEnabled = state
            print("👁️ Visual Aim: " .. (state and "ON" or "OFF"))
        end,
        Status = function()
            print("═══════════════════════════════════════════")
            print("🎯 COMBINED AIMBOT STATUS:")
            print("  Enabled: " .. tostring(combinedAimbotConfig.Enabled))
            print("  Silent Aim: " .. tostring(combinedAimbotConfig.SilentAimEnabled))
            print("  Visual Aim: " .. tostring(combinedAimbotConfig.VisualAimEnabled))
            print("  Target Part: " .. combinedAimbotConfig.AimPart)
            print("  FOV Radius: " .. combinedAimbotConfig.FOVRadius)
            print("  Smoothing: " .. combinedAimbotConfig.Smoothing)
            print("  Show FOV: " .. tostring(combinedAimbotConfig.ShowFOV))
            print("  Keybind: L")
            print("═══════════════════════════════════════════")
        end
    }
    
    combinedAimbotRunning = true
    
    if Tabs.AimBot and Tabs.AimBot._updateStatus then
        Tabs.AimBot._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "Combined Aimbot activated! Press L to toggle.",
        Time = 3,
    })
    
    print("✅ COMBINED AIMBOT LOADED!")
end

-- ============================================================
-- ESP
-- ============================================================

local espRunning = false
local espConnections = {}
local espObjects = {}
local espConfig = {
    Enabled = false,
    TeamCheck = true,
    HighlightColor = Color3.fromRGB(255, 0, 0),
    OutlineColor = Color3.fromRGB(255, 255, 255),
    Keybind = Enum.KeyCode.L
}

function LoadESPUI()
    local ESPGroup = Tabs.ESP:AddLeftGroupbox("ESP", "eye")
    
    ESPGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable ESP:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = ESPGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateESPStatus()
        if espRunning and espConfig.Enabled then
            statusLabel:SetText("Status: ✅ Active - ESP enabled!")
        elseif espRunning and not espConfig.Enabled then
            statusLabel:SetText("Status: ⏸️ Paused - Press L to enable")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    ESPGroup:AddToggle("ESPToggle", {
        Text = "Enable ESP",
        Tooltip = "Toggle ESP on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling ESP...")
                Library:Notify({
                    Title = "ESP Enabled",
                    Description = "Wallhack + ESP is now active! Press L to toggle visibility.",
                    Time = 3,
                })
                
                if not espRunning then
                    task.spawn(function()
                        RunESP()
                    end)
                else
                    espConfig.Enabled = true
                    _G.Wallhack.On()
                    updateESPStatus()
                end
            else
                print("Disabling ESP...")
                Library:Notify({
                    Title = "ESP Disabled",
                    Description = "Wallhack + ESP has been disabled.",
                    Time = 2,
                })
                
                if espRunning then
                    StopESP()
                end
                updateESPStatus()
            end
        end,
    })
    
    ESPGroup._statusLabel = statusLabel
    ESPGroup._updateStatus = updateESPStatus
end

function StopESP()
    espRunning = false
    espConfig.Enabled = false
    
    for _, conn in ipairs(espConnections) do
        conn:Disconnect()
    end
    espConnections = {}
    
    for player, esp in pairs(espObjects) do
        if esp.Highlight then
            esp.Highlight:Destroy()
        end
        if esp.NameTag then
            esp.NameTag:Destroy()
        end
    end
    espObjects = {}
    
    if _G.Wallhack then
        _G.Wallhack.Off()
    end
    
    print("ESP stopped!")
end

function RunESP()
    if espRunning then return end
    
    print("Running ESP...")
    
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local UserInputService = game:GetService("UserInputService")
    local Camera = workspace.CurrentCamera
    local LocalPlayer = Players.LocalPlayer

    espConfig.Enabled = true

    local function createESP(player)
        if espObjects[player] then return end
        if player == LocalPlayer then return end
        
        local character = player.Character
        if not character then return end
        
        local highlight = Instance.new("Highlight")
        highlight.Parent = character
        highlight.FillColor = espConfig.HighlightColor
        highlight.FillTransparency = 0.4
        highlight.OutlineColor = espConfig.OutlineColor
        highlight.OutlineTransparency = 0.2
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Enabled = espConfig.Enabled
        
        local nameTag = Instance.new("BillboardGui")
        nameTag.Parent = character
        nameTag.Size = UDim2.new(0, 150, 0, 40)
        nameTag.Adornee = character:FindFirstChild("Head") or character:FindFirstChild("HumanoidRootPart")
        nameTag.StudsOffset = Vector3.new(0, 3.5, 0)
        nameTag.MaxDistance = 2000
        nameTag.ResetOnSpawn = false
        
        local nameLabel = Instance.new("TextLabel")
        nameLabel.Parent = nameTag
        nameLabel.Size = UDim2.new(1, 0, 1, 0)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = player.Name
        nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
        nameLabel.TextScaled = true
        nameLabel.Font = Enum.Font.GothamBold
        nameLabel.TextStrokeTransparency = 0.3
        nameLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        
        local healthBar = Instance.new("Frame")
        healthBar.Parent = nameTag
        healthBar.Size = UDim2.new(0.8, 0, 0, 5)
        healthBar.Position = UDim2.new(0.1, 0, 1, 2)
        healthBar.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        healthBar.BorderSizePixel = 1
        healthBar.BorderColor3 = Color3.fromRGB(0, 0, 0)
        
        local healthFill = Instance.new("Frame")
        healthFill.Parent = healthBar
        healthFill.Size = UDim2.new(1, 0, 1, 0)
        healthFill.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        healthFill.BackgroundTransparency = 0
        healthFill.BorderSizePixel = 0
        
        local distanceLabel = Instance.new("TextLabel")
        distanceLabel.Parent = nameTag
        distanceLabel.Size = UDim2.new(0.5, 0, 0.3, 0)
        distanceLabel.Position = UDim2.new(0.25, 0, 1.3, 0)
        distanceLabel.BackgroundTransparency = 1
        distanceLabel.Text = ""
        distanceLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        distanceLabel.TextScaled = true
        distanceLabel.Font = Enum.Font.Gotham
        
        espObjects[player] = {
            Highlight = highlight,
            NameTag = nameTag,
            NameLabel = nameLabel,
            HealthBar = healthBar,
            HealthFill = healthFill,
            DistanceLabel = distanceLabel
        }
    end

    local function updateESP()
        for player, esp in pairs(espObjects) do
            if not player or not player.Character or not player.Character.Parent then
                if esp.Highlight then esp.Highlight:Destroy() end
                if esp.NameTag then esp.NameTag:Destroy() end
                espObjects[player] = nil
                continue
            end
            
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
            if humanoid and esp.HealthFill then
                local healthPercent = humanoid.Health / humanoid.MaxHealth
                esp.HealthFill.Size = UDim2.new(healthPercent, 0, 1, 0)
                
                if healthPercent > 0.5 then
                    esp.HealthFill.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
                elseif healthPercent > 0.25 then
                    esp.HealthFill.BackgroundColor3 = Color3.fromRGB(255, 255, 0)
                else
                    esp.HealthFill.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
                end
            end
            
            if esp.DistanceLabel and esp.NameTag and esp.NameTag.Adornee then
                local distance = (esp.NameTag.Adornee.Position - Camera.CFrame.Position).Magnitude
                esp.DistanceLabel.Text = math.floor(distance) .. "m"
            end
        end
    end

    local function removeESP(player)
        if espObjects[player] then
            if espObjects[player].Highlight then
                espObjects[player].Highlight:Destroy()
            end
            if espObjects[player].NameTag then
                espObjects[player].NameTag:Destroy()
            end
            espObjects[player] = nil
        end
    end

    local function toggleESP()
        espConfig.Enabled = not espConfig.Enabled
        
        for player, esp in pairs(espObjects) do
            if esp.Highlight then
                esp.Highlight.Enabled = espConfig.Enabled
            end
            if esp.NameTag then
                esp.NameTag.Enabled = espConfig.Enabled
            end
        end
        
        if espConfig.Enabled then
            print("👁️ ESP: ON")
            if Tabs.ESP and Tabs.ESP._updateStatus then
                Tabs.ESP._updateStatus()
            end
        else
            print("👁️ ESP: OFF")
            if Tabs.ESP and Tabs.ESP._updateStatus then
                Tabs.ESP._updateStatus()
            end
        end
    end

    local keybindConnection = UserInputService.InputBegan:Connect(function(input)
        if input.KeyCode == espConfig.Keybind then
            toggleESP()
        end
    end)
    table.insert(espConnections, keybindConnection)

    local playerAddedConnection = Players.PlayerAdded:Connect(function(player)
        if espConfig.Enabled then
            task.wait(0.5)
            createESP(player)
        end
    end)
    table.insert(espConnections, playerAddedConnection)

    local playerRemovingConnection = Players.PlayerRemoving:Connect(function(player)
        removeESP(player)
    end)
    table.insert(espConnections, playerRemovingConnection)

    local characterAddedConnection = LocalPlayer.CharacterAdded:Connect(function()
        task.wait(0.5)
        Camera = workspace.CurrentCamera
        if espConfig.Enabled then
            for player in pairs(espObjects) do
                removeESP(player)
            end
            for _, player in ipairs(Players:GetPlayers()) do
                if player ~= LocalPlayer then
                    task.wait(0.05)
                    createESP(player)
                end
            end
        end
    end)
    table.insert(espConnections, characterAddedConnection)

    local renderConnection = RunService.RenderStepped:Connect(function()
        if espConfig.Enabled then
            updateESP()
        end
    end)
    table.insert(espConnections, renderConnection)

    _G.Wallhack = {
        Toggle = toggleESP,
        On = function()
            espConfig.Enabled = true
            for _, player in ipairs(Players:GetPlayers()) do
                if player ~= LocalPlayer then
                    createESP(player)
                end
            end
            print("👁️ ESP: ON")
            if Tabs.ESP and Tabs.ESP._updateStatus then
                Tabs.ESP._updateStatus()
            end
        end,
        Off = function()
            espConfig.Enabled = false
            for player, esp in pairs(espObjects) do
                if esp.Highlight then
                    esp.Highlight.Enabled = false
                end
                if esp.NameTag then
                    esp.NameTag.Enabled = false
                end
            end
            print("👁️ ESP: OFF")
            if Tabs.ESP and Tabs.ESP._updateStatus then
                Tabs.ESP._updateStatus()
            end
        end,
        SetColor = function(color)
            espConfig.HighlightColor = color or Color3.fromRGB(255, 0, 0)
            for player, esp in pairs(espObjects) do
                if esp.Highlight then
                    esp.Highlight.FillColor = espConfig.HighlightColor
                end
            end
            print("🎨 Highlight color updated")
        end,
        ToggleTeamCheck = function(state)
            espConfig.TeamCheck = state
            print("👥 Team Check: " .. (state and "ON" or "OFF"))
        end,
        Status = function()
            print("═══════════════════════════════════════════")
            print("👁️ ESP STATUS:")
            print("  Enabled: " .. tostring(espConfig.Enabled))
            print("  Team Check: " .. tostring(espConfig.TeamCheck))
            print("  Highlight Color: " .. tostring(espConfig.HighlightColor))
            print("  Players Tracked: " .. #espObjects)
            print("  Keybind: L")
            print("═══════════════════════════════════════════")
        end
    }

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            task.wait(0.05)
            createESP(player)
        end
    end

    espRunning = true
    
    if Tabs.ESP and Tabs.ESP._updateStatus then
        Tabs.ESP._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "ESP activated! Press L to toggle visibility.",
        Time = 3,
    })
    
    print("✅ WALLHACK + ESP LOADED!")
end

-- ============================================================
-- ANIMATION TAB
-- ============================================================

local noAnimations = false
local animationPlayer = nil
local animationCharacter = nil
local animationHumanoid = nil
local animationAnimator = nil
local animationPlayedConnection = nil
local animationConnections = {}

function LoadAnimationUI()
    local AnimationGroup = Tabs.Animation:AddLeftGroupbox("No Animation", "animation")
    
    AnimationGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable all animations:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = AnimationGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateStatus()
        if noAnimations then
            statusLabel:SetText("Status: ✅ Active - All animations disabled!")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    AnimationGroup:AddToggle("AnimationToggle", {
        Text = "Disable All Animations",
        Tooltip = "Toggle all animations on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling No Animation...")
                Library:Notify({
                    Title = "No Animation Enabled",
                    Description = "All animations have been disabled!",
                    Time = 2,
                })
                
                if not noAnimations then
                    task.spawn(function()
                        StartNoAnimations()
                    end)
                end
                updateStatus()
            else
                print("Disabling No Animation...")
                Library:Notify({
                    Title = "No Animation Disabled",
                    Description = "Animations have been restored.",
                    Time = 2,
                })
                
                if noAnimations then
                    StopNoAnimations()
                end
                updateStatus()
            end
        end,
    })
    
    AnimationGroup:AddButton({
        Text = "Force Reset Animations",
        Func = function()
            if noAnimations then
                local player = game.Players.LocalPlayer
                local char = player.Character
                if char then
                    local hum = char:FindFirstChild("Humanoid")
                    if hum then
                        local animator = hum:FindFirstChild("Animator")
                        if animator then
                            for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                                track:Stop()
                            end
                        end
                    end
                end
                Library:Notify({
                    Title = "Reset Applied",
                    Description = "All animations have been stopped!",
                    Time = 2,
                })
            else
                Library:Notify({
                    Title = "Not Active",
                    Description = "No Animation is currently disabled.",
                    Time = 2,
                })
            end
        end,
    })
    
    AnimationGroup:AddLabel({
        Text = "This will disable all animations including:",
        DoesWrap = true,
        Size = 14,
    })
    
    AnimationGroup:AddLabel({
        Text = "• Equip animations • Shoot animations",
        DoesWrap = true,
        Size = 13,
    })
    
    AnimationGroup:AddLabel({
        Text = "• Reload animations • Scope animations",
        DoesWrap = true,
        Size = 13,
    })
    
    AnimationGroup:AddLabel({
        Text = "• Movement animations • And more!",
        DoesWrap = true,
        Size = 13,
    })
    
    AnimationGroup._statusLabel = statusLabel
    AnimationGroup._updateStatus = updateStatus
end

function StopNoAnimations()
    noAnimations = false
    
    if animationPlayedConnection then
        animationPlayedConnection:Disconnect()
        animationPlayedConnection = nil
    end
    
    for _, conn in ipairs(animationConnections) do
        conn:Disconnect()
    end
    animationConnections = {}
    
    if animationCharacter then
        local animateScript = animationCharacter:FindFirstChild("Animate")
        if animateScript and animateScript:IsA("LocalScript") then
            animateScript.Disabled = false
        end
    end
    
    if _G.NoAnimations then
        _G.NoAnimations.Off()
    end
    
    print("No Animation stopped! Animations restored.")
end

function StartNoAnimations()
    if noAnimations then return end
    
    print("Starting No Animation...")
    
    animationPlayer = game.Players.LocalPlayer
    animationCharacter = animationPlayer.Character or animationPlayer.CharacterAdded:Wait()
    animationHumanoid = animationCharacter:WaitForChild("Humanoid")
    animationAnimator = animationHumanoid:WaitForChild("Animator")
    
    local function disableAnimateScript(char)
        local animateScript = char:FindFirstChild("Animate")
        if animateScript and animateScript:IsA("LocalScript") then
            animateScript.Disabled = true
        end
    end
    
    local function stopAllAnimations()
        if not animationAnimator then return end
        for _, track in ipairs(animationAnimator:GetPlayingAnimationTracks()) do
            track:Stop()
        end
    end
    
    local function onAnimationPlayed(track)
        if noAnimations then
            track:Stop()
        end
    end
    
    disableAnimateScript(animationCharacter)
    stopAllAnimations()
    
    if animationPlayedConnection then
        animationPlayedConnection:Disconnect()
    end
    animationPlayedConnection = animationAnimator.AnimationPlayed:Connect(onAnimationPlayed)
    
    local respawnConnection = animationPlayer.CharacterAdded:Connect(function(newChar)
        animationCharacter = newChar
        animationHumanoid = animationCharacter:WaitForChild("Humanoid")
        animationAnimator = animationHumanoid:WaitForChild("Animator")
        
        if animationPlayedConnection then
            animationPlayedConnection:Disconnect()
        end
        animationPlayedConnection = animationAnimator.AnimationPlayed:Connect(onAnimationPlayed)
        
        if noAnimations then
            task.wait()
            disableAnimateScript(animationCharacter)
            stopAllAnimations()
        end
    end)
    table.insert(animationConnections, respawnConnection)
    
    _G.NoAnimations = {
        Toggle = function()
            if noAnimations then
                StopNoAnimations()
            else
                StartNoAnimations()
            end
            if Tabs.Animation and Tabs.Animation._updateStatus then
                Tabs.Animation._updateStatus()
            end
        end,
        On = function()
            if not noAnimations then StartNoAnimations() end
            if Tabs.Animation and Tabs.Animation._updateStatus then
                Tabs.Animation._updateStatus()
            end
        end,
        Off = function()
            if noAnimations then StopNoAnimations() end
            if Tabs.Animation and Tabs.Animation._updateStatus then
                Tabs.Animation._updateStatus()
            end
        end,
        Status = function()
            print("═══════════════════════════════════════════")
            print("🎮 NO ANIMATION STATUS:")
            print("  Active: " .. tostring(noAnimations))
            print("═══════════════════════════════════════════")
        end
    }
    
    noAnimations = true
    
    if Tabs.Animation and Tabs.Animation._updateStatus then
        Tabs.Animation._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "All animations have been disabled!",
        Time = 3,
    })
    
    print("✅ NO ANIMATION LOADED!")
end

-- ============================================================
-- NOTIFICATION TAB
-- ============================================================

local notificationActive = false
local notificationConnections = {}

function LoadNotificationUI()
    local NotificationGroup = Tabs.Notification:AddLeftGroupbox("Hit Notification", "notification")
    
    NotificationGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable hit notifications:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = NotificationGroup:AddLabel({
        Text = "Status: ❌ Disabled",
        DoesWrap = true,
        Size = 14,
    })
    
    local function updateStatus()
        if notificationActive then
            statusLabel:SetText("Status: ✅ Active - Hit notifications enabled!")
        else
            statusLabel:SetText("Status: ❌ Disabled")
        end
    end
    
    NotificationGroup:AddToggle("NotificationToggle", {
        Text = "Enable Hit Notifications",
        Tooltip = "Toggle hit notifications on/off",
        Default = false,
        Callback = function(Value)
            if Value then
                print("Enabling Hit Notifications...")
                Library:Notify({
                    Title = "Hit Notifications Enabled",
                    Description = "You will see hit notifications when shooting enemies!",
                    Time = 2,
                })
                
                if not notificationActive then
                    task.spawn(function()
                        StartNotifications()
                    end)
                end
                updateStatus()
            else
                print("Disabling Hit Notifications...")
                Library:Notify({
                    Title = "Hit Notifications Disabled",
                    Description = "Hit notifications have been disabled.",
                    Time = 2,
                })
                
                if notificationActive then
                    StopNotifications()
                end
                updateStatus()
            end
        end,
    })
    
    NotificationGroup:AddLabel({
        Text = "When enabled, you'll see notifications showing:",
        DoesWrap = true,
        Size = 14,
    })
    
    NotificationGroup:AddLabel({
        Text = "• Hit: {DMG} - Damage dealt",
        DoesWrap = true,
        Size = 13,
    })
    
    NotificationGroup:AddLabel({
        Text = "• {NAME} - Player name",
        DoesWrap = true,
        Size = 13,
    })
    
    NotificationGroup:AddLabel({
        Text = "• {PART} - Body part hit",
        DoesWrap = true,
        Size = 13,
    })
    
    NotificationGroup._statusLabel = statusLabel
    NotificationGroup._updateStatus = updateStatus
end

function StopNotifications()
    notificationActive = false
    
    for _, conn in ipairs(notificationConnections) do
        conn:Disconnect()
    end
    notificationConnections = {}
    
    print("Hit notifications stopped!")
end

function StartNotifications()
    if notificationActive then return end
    
    print("Starting Hit Notifications...")
    
    local Players = game:GetService("Players")
    local LocalPlayer = Players.LocalPlayer
    
    local function onDamageDealt(target, damage, part)
        if not notificationActive then return end
        if not target or not target.Character then return end
        
        local playerName = target.Name
        local partName = part and part.Name or "Unknown"
        local damageAmount = math.floor(damage or 0)
        
        Library:Notify({
            Title = "💥 Hit!",
            Description = "Hit: " .. damageAmount .. " | " .. playerName .. " | " .. partName,
            Time = 2,
        })
        
        print("💥 Hit: " .. damageAmount .. " | " .. playerName .. " | " .. partName)
    end
    
    local function hookDamageRemote(remote)
        if not remote or not remote:IsA("RemoteEvent") then return end
        
        local oldFire = remote.FireServer
        remote.FireServer = function(self, ...)
            local args = {...}
            for i, arg in ipairs(args) do
                if typeof(arg) == "number" and arg > 0 and arg < 1000 then
                    local target = nil
                    local part = nil
                    for j, arg2 in ipairs(args) do
                        if typeof(arg2) == "Instance" and arg2:IsA("BasePart") then
                            part = arg2
                            local parent = arg2.Parent
                            if parent and parent:IsA("Model") then
                                for _, player in ipairs(Players:GetPlayers()) do
                                    if player.Character == parent then
                                        target = player
                                        break
                                    end
                                end
                            end
                        end
                    end
                    if target then
                        onDamageDealt(target, arg, part)
                    end
                end
            end
            return oldFire(self, ...)
        end
    end
    
    local function findAndHookRemotes()
        for _, child in ipairs(game:GetService("ReplicatedStorage"):GetChildren()) do
            if child:IsA("RemoteEvent") and (child.Name:lower():find("damage") or child.Name:lower():find("hit") or child.Name:lower():find("shoot") or child.Name:lower():find("attack")) then
                hookDamageRemote(child)
                print("📡 Hooked damage remote: " .. child.Name)
            end
        end
        
        for _, child in ipairs(LocalPlayer:GetChildren()) do
            if child:IsA("RemoteEvent") and (child.Name:lower():find("damage") or child.Name:lower():find("hit") or child.Name:lower():find("shoot") or child.Name:lower():find("attack")) then
                hookDamageRemote(child)
                print("📡 Hooked damage remote: " .. child.Name)
            end
        end
    end
    
    findAndHookRemotes()
    
    local function hookHumanoidDamage()
        for _, player in ipairs(Players:GetPlayers()) do
            if player == LocalPlayer then continue end
            local char = player.Character
            if char then
                local humanoid = char:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    local oldTakeDamage = humanoid.TakeDamage
                    humanoid.TakeDamage = function(self, amount)
                        local result = oldTakeDamage(self, amount)
                        if notificationActive and amount > 0 then
                            local hitPart = nil
                            for _, part in ipairs(char:GetDescendants()) do
                                if part:IsA("BasePart") and part:IsDescendantOf(char) then
                                    hitPart = part
                                    break
                                end
                            end
                            onDamageDealt(player, amount, hitPart)
                        end
                        return result
                    end
                end
            end
        end
    end
    
    hookHumanoidDamage()
    
    local playerAddedConn = Players.PlayerAdded:Connect(function(player)
        task.wait(0.5)
        hookHumanoidDamage()
    end)
    table.insert(notificationConnections, playerAddedConn)
    
    local characterAddedConn = Players.PlayerAdded:Connect(function(player)
        player.CharacterAdded:Connect(function()
            task.wait(0.5)
            hookHumanoidDamage()
        end)
    end)
    table.insert(notificationConnections, characterAddedConn)
    
    task.spawn(function()
        while notificationActive do
            task.wait(10)
            findAndHookRemotes()
            hookHumanoidDamage()
        end
    end)
    
    notificationActive = true
    
    if Tabs.Notification and Tabs.Notification._updateStatus then
        Tabs.Notification._updateStatus()
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "Hit notifications activated!",
        Time = 3,
    })
    
    print("✅ HIT NOTIFICATIONS LOADED!")
end

-- ============================================================
-- STRETCHED RESOLUTION
-- ============================================================

local stretchActive = false
local stretchConnection = nil

function LoadStretchedUI()
    local StretchGroup = Tabs.Stretched:AddLeftGroupbox("Stretched Resolution", "settings")
    
    StretchGroup:AddLabel({
        Text = "Click the button below to activate stretched resolution:",
        DoesWrap = true,
        Size = 16,
    })
    
    local statusLabel = StretchGroup:AddLabel({
        Text = "Status: ❌ Not Active",
        DoesWrap = true,
        Size = 14,
    })
    
    StretchGroup:AddButton({
        Text = "Activate Stretched Resolution",
        Func = function()
            if stretchActive then
                Library:Notify({
                    Title = "Already Active",
                    Description = "Stretched resolution is already running!",
                    Time = 2,
                })
                return
            end
            
            print("Activating Stretched Resolution...")
            Library:Notify({
                Title = "Activating",
                Description = "Stretched resolution is being activated...",
                Time = 2,
            })
            
            task.spawn(function()
                RunStretched()
            end)
        end,
    })
    
    StretchGroup:AddButton({
        Text = "Deactivate Stretched Resolution",
        Func = function()
            if stretchActive then
                StopStretched()
                statusLabel:SetText("Status: ❌ Not Active")
                
                Library:Notify({
                    Title = "Stretched Resolution Deactivated",
                    Description = "Stretched resolution has been stopped!",
                    Time = 2,
                })
                print("Stretched resolution deactivated!")
            else
                Library:Notify({
                    Title = "Not Active",
                    Description = "Stretched resolution is not currently running!",
                    Time = 2,
                })
            end
        end,
    })
    
    StretchGroup._statusLabel = statusLabel
end

function RunStretched()
    if stretchActive then return end
    
    if Tabs.Stretched and Tabs.Stretched._statusLabel then
        Tabs.Stretched._statusLabel:SetText("Status: 🔄 Activating...")
    end
    
    print("Running Stretched Resolution...")
    
    local Camera = workspace.CurrentCamera
    
    stretchConnection = game:GetService("RunService").RenderStepped:Connect(function()
        if Camera and Camera.CFrame then
            Camera.CFrame = Camera.CFrame * CFrame.new(0, 0, 0, 1, 0, 0, 0, 0.67, 0, 0, 0, 1)
        end
    end)
    
    stretchActive = true
    getgenv().StretchActive = true
    
    if Tabs.Stretched and Tabs.Stretched._statusLabel then
        Tabs.Stretched._statusLabel:SetText("Status: ✅ Active - Stretched resolution enabled!")
    end
    
    Library:Notify({
        Title = "Success!",
        Description = "Stretched resolution has been activated successfully!",
        Time = 3,
    })
    print("Stretched resolution activated successfully!")
end

function StopStretched()
    if stretchConnection then
        stretchConnection:Disconnect()
        stretchConnection = nil
    end
    
    stretchActive = false
    getgenv().StretchActive = false
    
    print("Stretched resolution stopped!")
end

-- ============================================================
-- CURSOR
-- ============================================================

local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local cursorEnabled = true
local cursorToggleKey = Enum.KeyCode.Tab

function LoadCursorUI()
    local CursorGroup = Tabs.Cursor:AddLeftGroupbox("Cursor Control", "mouse")
    
    CursorGroup:AddLabel({
        Text = "Toggle the switch below to enable/disable the custom cursor:",
        DoesWrap = true,
        Size = 16,
    })
    
    CursorGroup:AddToggle("CursorToggle", {
        Text = "Enable Custom Cursor",
        Tooltip = "Toggle custom cursor on/off",
        Default = true,
        Callback = function(Value)
            if Value then
                print("Enabling Custom Cursor...")
                Library:Notify({
                    Title = "Cursor Enabled",
                    Description = "Custom cursor is now active!",
                    Time = 2,
                })
                cursorEnabled = true
                forceEnableCursor()
            else
                print("Disabling Custom Cursor...")
                Library:Notify({
                    Title = "Cursor Disabled",
                    Description = "Custom cursor has been disabled",
                    Time = 2,
                })
                cursorEnabled = false
                forceDisableCursor()
            end
        end,
    })
    
    local KeyGroup2 = Tabs.Cursor:AddRightGroupbox("Keybind Settings", "key")
    
    KeyGroup2:AddLabel({
        Text = "Press the keybind below to toggle the cursor:",
        DoesWrap = true,
        Size = 14,
    })
    
    KeyGroup2:AddKeyPicker("CursorKeybind", {
        Default = "Tab",
        Mode = "Press",
        Text = "Toggle Cursor Keybind",
        NoUI = false,
        Callback = function()
            cursorEnabled = not cursorEnabled
            if cursorEnabled then
                forceEnableCursor()
                Library:Notify({
                    Title = "Cursor Enabled",
                    Description = "Custom cursor is now active!",
                    Time = 1,
                })
                if Toggles.CursorToggle then
                    Toggles.CursorToggle:SetValue(true)
                end
            else
                forceDisableCursor()
                Library:Notify({
                    Title = "Cursor Disabled",
                    Description = "Custom cursor has been disabled",
                    Time = 1,
                })
                if Toggles.CursorToggle then
                    Toggles.CursorToggle:SetValue(false)
                end
            end
        end,
    })
end

local function forceEnableCursor()
    UserInputService.MouseIconEnabled = true
    UserInputService.MouseBehavior = Enum.MouseBehavior.Default
end

local function forceDisableCursor()
    UserInputService.MouseIconEnabled = false
    UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == cursorToggleKey then
        cursorEnabled = not cursorEnabled
        if cursorEnabled then
            forceEnableCursor()
            print("🟢 Mouse Cursor ENABLED")
        else
            forceDisableCursor()
            print("🔴 Mouse Cursor DISABLED")
        end
    end
end)

RunService.RenderStepped:Connect(function()
    if cursorEnabled then
        forceEnableCursor()
    end
end)

forceEnableCursor()
print("✅ Mouse Cursor Script Loaded")
print("🔑 Toggle Key: " .. cursorToggleKey.Name .. " | Press it to toggle cursor")

-- ============================================================
-- UI SETTINGS
-- ============================================================

function LoadUISettings()
    local PaidGroup = Tabs["UI Settings"]:AddLeftGroupbox("💰 Paid Features", "dollar")
    
    PaidGroup:AddLabel({
        Text = "🔒 All features are unlocked!",
        DoesWrap = true,
        Size = 16,
    })
    
    PaidGroup:AddLabel({
        Text = "✅ This is the PAID version",
        DoesWrap = true,
        Size = 14,
    })
    
    PaidGroup:AddDivider()
    
    local MenuGroup = Tabs["UI Settings"]:AddRightGroupbox("Menu Settings", "wrench")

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

    MenuGroup:AddDivider()
    MenuGroup:AddButton("Exit Script", function()
        Library:Notify({
            Title = "Exiting Script",
            Description = "Cleaning up and exiting...",
            Time = 2,
        })
        
        task.wait(1)
        
        if rageBotRunning and rageBotInstance then
            rageBotInstance:Shutdown()
            rageBotRunning = false
            rageBotInstance = nil
        end
        
        StopStandaloneNoClip()
        StopSilentAimProvided()
        StopCombinedAimbot()
        StopESP()
        StopNoAnimations()
        StopNotifications()
        StopStretched()
        
        Library:Unload()
        
        print("✅ Script has been exited successfully!")
        
        if Window and Window.Gui then
            Window.Gui:Destroy()
        end
    end)

    Library.ToggleKeybind = Options.MenuKeybind

    ThemeManager:SetLibrary(Library)
    SaveManager:SetLibrary(Library)

    SaveManager:IgnoreThemeSettings()
    SaveManager:SetIgnoreIndexes({ "MenuKeybind" })

    ThemeManager:SetFolder("MyScriptHub")
    SaveManager:SetFolder("MyScriptHub/specific-game")
    SaveManager:SetSubFolder("specific-place")

    SaveManager:BuildConfigSection(Tabs["UI Settings"])
    ThemeManager:ApplyToTab(Tabs["UI Settings"])

    SaveManager:LoadAutoloadConfig()
end

Library:OnUnload(function()
    if rageBotRunning and rageBotInstance then
        rageBotInstance:Shutdown()
        rageBotRunning = false
        rageBotInstance = nil
    end
    
    StopStandaloneNoClip()
    StopSilentAimProvided()
    StopCombinedAimbot()
    StopESP()
    StopNoAnimations()
    StopNotifications()
    StopStretched()
    
    print("Unloaded!")
end)

print("✅ Script loaded successfully! All features are unlocked!")
print("📁 Created AgnX folder in workspace!")
print("📌 Unlock All and Bloxstrap tabs added!")
