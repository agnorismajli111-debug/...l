-- example script by https://github.com/mstudio45/LinoriaLib/blob/main/Example.lua and modified by deivid
-- You can suggest changes with a pull request or something

local repo = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()
local ThemeManager = loadstring(game:HttpGet(repo .. "addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet(repo .. "addons/SaveManager.lua"))()

local Options = Library.Options
local Toggles = Library.Toggles

Library.ForceCheckbox = false -- Forces AddToggle to AddCheckbox
Library.ShowToggleFrameInKeybinds = true -- Make toggle keybinds work inside the keybinds UI (aka adds a toggle to the UI). Good for mobile users (Default value = true)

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
	Orbit = Window:AddTab("Orbit", "orbit"),
	BypassSLING = Window:AddTab("Bypass SLING", "shield"),
	NoClip = Window:AddTab("NoClip", "noclip"),
	Void = Window:AddTab("Void", "void"),
	SilentAim = Window:AddTab("Silent Aim", "crosshair"),
	AimBot = Window:AddTab("AimBot", "crosshair"),
	ESP = Window:AddTab("ESP", "eye"),
	Stretched = Window:AddTab("Stretched Resolution", "settings"),
	Cursor = Window:AddTab("Cursor", "mouse"),
	["UI Settings"] = Window:AddTab("UI Settings", "settings"),
}

-- ============================================================
-- LOAD ALL FEATURES IMMEDIATELY (NO KEY REQUIRED)
-- ============================================================

local FullUILoaded = false

function LoadFullUI()
	if FullUILoaded then return end
	FullUILoaded = true
	
	-- Load all UI elements
	LoadSkinChangerUI()
	LoadRageBotUI()
	LoadOrbitUI()
	LoadBypassSLINGUI()
	LoadNoClipUI()
	LoadVoidUI()
	LoadSilentAimUI()
	LoadAimBotUI()
	LoadESPUI()
	LoadStretchedUI()
	LoadCursorUI()
	LoadUISettings()
	
	Library:Notify({
		Title = "Welcome!",
		Description = "All features unlocked! Enjoy!",
		Time = 3,
	})
end

-- Load everything immediately
task.spawn(function()
	task.wait(0.5)
	LoadFullUI()
end)

-- ============================================================
-- SKIN CHANGER - FULL SCRIPT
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
	
	-- AC Bypass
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

	-- Unlock All Skins / Wraps / Charms.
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
	
	Library:Notify({
		Title = "Success!",
		Description = "Skin changer has been activated successfully!",
		Time = 3,
	})
	print("Skin Changer activated successfully!")
end

-- ============================================================
-- RAGEBOT - FULL SCRIPT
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
-- ORBIT TAB
-- ============================================================

local orbitActive = false
local orbitConnection = nil
local orbitAngle = 0

function LoadOrbitUI()
	local OrbitGroup = Tabs.Orbit:AddLeftGroupbox("Orbit", "orbit")
	
	OrbitGroup:AddLabel({
		Text = "Toggle the switch below to enable/disable orbit:",
		DoesWrap = true,
		Size = 16,
	})
	
	local statusLabel = OrbitGroup:AddLabel({
		Text = "Status: ❌ Disabled",
		DoesWrap = true,
		Size = 14,
	})
	
	local function updateStatus()
		if orbitActive then
			statusLabel:SetText("Status: ✅ Active - Orbiting around target")
		else
			statusLabel:SetText("Status: ❌ Disabled")
		end
	end
	
	OrbitGroup:AddToggle("OrbitToggle", {
		Text = "Enable Orbit",
		Tooltip = "Toggle orbit on/off",
		Default = false,
		Callback = function(Value)
			if Value then
				print("Enabling Orbit...")
				Library:Notify({
					Title = "Orbit Enabled",
					Description = "You will now orbit around the nearest enemy!",
					Time = 2,
				})
				orbitActive = true
				StartOrbit()
			else
				print("Disabling Orbit...")
				Library:Notify({
					Title = "Orbit Disabled",
					Description = "Orbit has been disabled",
					Time = 2,
				})
				orbitActive = false
				StopOrbit()
			end
			updateStatus()
		end,
	})
	
	OrbitGroup:AddSlider("OrbitSpeedSlider", {
		Text = "Orbit Speed",
		Default = 0.18,
		Min = 0.05,
		Max = 0.5,
		Rounding = 2,
		Callback = function(value)
			_G.OrbitSpeed = value
			print("🔄 Orbit speed updated to: " .. value)
		end
	})
	
	OrbitGroup:AddSlider("OrbitRadiusSlider", {
		Text = "Orbit Radius",
		Default = 6,
		Min = 3,
		Max = 15,
		Rounding = 1,
		Callback = function(value)
			_G.OrbitRadius = value
			print("🔄 Orbit radius updated to: " .. value)
		end
	})
	
	OrbitGroup._statusLabel = statusLabel
	OrbitGroup._updateStatus = updateStatus
end

function StopOrbit()
	orbitActive = false
	if orbitConnection then
		orbitConnection:Disconnect()
		orbitConnection = nil
	end
	print("Orbit stopped!")
end

function StartOrbit()
	if orbitActive and orbitConnection then
		StopOrbit()
	end
	
	if not orbitActive then return end
	
	print("Starting Orbit...")
	
	local v10 = game:GetService("RunService")
	local v11 = game.Players.LocalPlayer
	
	local function getClosest()
		local myChar = v11.Character
		if not myChar then return nil end
		local myRoot = myChar:FindFirstChild("HumanoidRootPart")
		if not myRoot then return nil end
		
		local closest = nil
		local closestDist = math.huge
		
		for _, player in ipairs(game.Players:GetPlayers()) do
			if player == v11 then continue end
			if player:GetAttribute("TeamID") == v11:GetAttribute("TeamID") then continue end
			
			local char = player.Character
			if not char then continue end
			
			local root = char:FindFirstChild("HumanoidRootPart")
			local hum = char:FindFirstChildWhichIsA("Humanoid")
			
			if not (root and hum and hum.Health > 0) then continue end
			
			local dist = (myRoot.Position - root.Position).Magnitude
			if dist < closestDist then
				closestDist = dist
				closest = player
			end
		end
		
		return closest
	end
	
	local speed = _G.OrbitSpeed or 0.18
	local radius = _G.OrbitRadius or 6
	
	orbitConnection = v10.Heartbeat:Connect(function()
		if not orbitActive then return end
		
		local target = getClosest()
		if target and target.Character then
			local hrp = target.Character:FindFirstChild("HumanoidRootPart")
			if hrp then
				orbitAngle = orbitAngle + speed
				local v13 = v11.Character and v11.Character:FindFirstChild("HumanoidRootPart")
				if v13 then
					v13.CFrame = CFrame.new(hrp.Position + Vector3.new(math.cos(orbitAngle) * radius, 4, math.sin(orbitAngle) * radius), hrp.Position)
				end
			end
		end
	end)
	
	print("✅ Orbit started! Speed: " .. speed .. ", Radius: " .. radius)
end

-- ============================================================
-- BYPASS SLING TAB
-- ============================================================

local bypassSLINGActive = false
local bypassSLINGConnections = {}
local bypassSLINGProjectiles = {}

function LoadBypassSLINGUI()
	local BypassGroup = Tabs.BypassSLING:AddLeftGroupbox("Bypass SLING", "shield")
	
	BypassGroup:AddLabel({
		Text = "Toggle the switch below to enable/disable Bypass SLING:",
		DoesWrap = true,
		Size = 16,
	})
	
	local statusLabel = BypassGroup:AddLabel({
		Text = "Status: ❌ Disabled",
		DoesWrap = true,
		Size = 14,
	})
	
	local function updateStatus()
		if bypassSLINGActive then
			statusLabel:SetText("Status: ✅ Active - Bypass SLING enabled!")
		else
			statusLabel:SetText("Status: ❌ Disabled")
		end
	end
	
	BypassGroup:AddToggle("BypassSLINGToggle", {
		Text = "Enable Bypass SLING",
		Tooltip = "Toggle Bypass SLING on/off",
		Default = false,
		Callback = function(Value)
			if Value then
				print("Enabling Bypass SLING...")
				Library:Notify({
					Title = "Bypass SLING Enabled",
					Description = "Bypass SLING is now active!",
					Time = 2,
				})
				bypassSLINGActive = true
				StartBypassSLING()
			else
				print("Disabling Bypass SLING...")
				Library:Notify({
					Title = "Bypass SLING Disabled",
					Description = "Bypass SLING has been disabled",
					Time = 2,
				})
				bypassSLINGActive = false
				StopBypassSLING()
			end
			updateStatus()
		end,
	})
	
	BypassGroup._statusLabel = statusLabel
	BypassGroup._updateStatus = updateStatus
end

function StopBypassSLING()
	bypassSLINGActive = false
	
	for _, conn in ipairs(bypassSLINGConnections) do
		conn:Disconnect()
	end
	bypassSLINGConnections = {}
	
	bypassSLINGProjectiles = {}
	
	print("Bypass SLING stopped!")
end

function StartBypassSLING()
	if bypassSLINGActive and #bypassSLINGConnections > 0 then
		StopBypassSLING()
	end
	
	if not bypassSLINGActive then return end
	
	print("Starting Bypass SLING...")
	
	local v8 = game:GetService("Players")
	local v10 = game:GetService("RunService")
	local v11 = v8.LocalPlayer
	local workspace = game:GetService("Workspace")
	local targetPos = CFrame.new(0, 0, 0)
	
	local childAddedConn = workspace.ChildAdded:Connect(function(o)
		if not bypassSLINGActive then return end
		if not o:IsA("BasePart") then return end
		if o.Name == "CoreProjectile" then 
			bypassSLINGProjectiles[o] = true
		elseif o.Name == "Part" then 
			task.defer(function()
				if bypassSLINGActive and o and o.Parent and o.AssemblyLinearVelocity and o.AssemblyLinearVelocity.Magnitude > 50 then 
					bypassSLINGProjectiles[o] = true 
				end 
			end) 
		end
	end)
	table.insert(bypassSLINGConnections, childAddedConn)
	
	local childRemovedConn = workspace.ChildRemoved:Connect(function(o) 
		bypassSLINGProjectiles[o] = nil 
	end)
	table.insert(bypassSLINGConnections, childRemovedConn)
	
	local slingConn = v10.Heartbeat:Connect(function()
		if not bypassSLINGActive then return end
		
		pcall(function()
			for _, p in pairs(v8:GetPlayers()) do
				if p ~= v11 and p.Character then
					local h = p.Character:FindFirstChild("HumanoidRootPart")
					if h then 
						h.CFrame = targetPos 
						h.AssemblyLinearVelocity = Vector3.zero 
						h.AssemblyAngularVelocity = Vector3.zero 
					end
				end 
			end
			
			for _, o in pairs(workspace:GetChildren()) do
				if o.Name == "CoreProjectile" and o:IsA("BasePart") then
					o.CFrame = targetPos 
					o.AssemblyLinearVelocity = Vector3.zero 
				end 
			end
			
			for p in pairs(bypassSLINGProjectiles) do
				if p and p.Parent then 
					p.CFrame = targetPos 
					p.AssemblyLinearVelocity = Vector3.zero
				else 
					bypassSLINGProjectiles[p] = nil 
				end 
			end
		end)
	end)
	table.insert(bypassSLINGConnections, slingConn)
	
	print("✅ Bypass SLING started!")
end

-- ============================================================
-- NOCLIP TAB
-- ============================================================

local noclipActive = false
local noclipConnections = {}
local noclipCharacter = nil
local noclipHumanoid = nil

function LoadNoClipUI()
	local NoClipGroup = Tabs.NoClip:AddLeftGroupbox("NoClip", "noclip")
	
	NoClipGroup:AddLabel({
		Text = "Toggle the switch below to enable/disable NoClip:",
		DoesWrap = true,
		Size = 16,
	})
	
	local statusLabel = NoClipGroup:AddLabel({
		Text = "Status: ❌ Disabled",
		DoesWrap = true,
		Size = 14,
	})
	
	local function updateStatus()
		if noclipActive then
			statusLabel:SetText("Status: ✅ Active - NoClip enabled!")
		else
			statusLabel:SetText("Status: ❌ Disabled")
		end
	end
	
	NoClipGroup:AddToggle("NoClipToggle", {
		Text = "Enable NoClip",
		Tooltip = "Toggle NoClip on/off",
		Default = false,
		Callback = function(Value)
			if Value then
				print("Enabling NoClip...")
				Library:Notify({
					Title = "NoClip Enabled",
					Description = "NoClip is now active! You can walk through walls.",
					Time = 2,
				})
				
				if not noclipActive then
					task.spawn(function()
						StartNoClip()
					end)
				end
				updateStatus()
			else
				print("Disabling NoClip...")
				Library:Notify({
					Title = "NoClip Disabled",
					Description = "NoClip has been disabled.",
					Time = 2,
				})
				
				if noclipActive then
					StopNoClip()
				end
				updateStatus()
			end
		end,
	})
	
	NoClipGroup._statusLabel = statusLabel
	NoClipGroup._updateStatus = updateStatus
end

function StopNoClip()
	noclipActive = false
	
	for _, conn in ipairs(noclipConnections) do
		conn:Disconnect()
	end
	noclipConnections = {}
	
	if noclipCharacter then
		for _, part in ipairs(noclipCharacter:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = true
			end
		end
		if noclipHumanoid then
			noclipHumanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, true)
		end
	end
	
	if _G.NoClip then
		_G.NoClip.Off()
	end
	
	print("NoClip stopped!")
end

function StartNoClip()
	if noclipActive then return end
	
	print("Starting NoClip...")
	
	local player = game.Players.LocalPlayer
	noclipCharacter = player.Character or player.CharacterAdded:Wait()
	noclipHumanoid = noclipCharacter:WaitForChild("Humanoid")
	
	local function updateNoclip(state)
		if not noclipCharacter then return end
		for _, part in ipairs(noclipCharacter:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = not state
			end
		end
		if noclipHumanoid then
			if state then
				noclipHumanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, false)
			else
				noclipHumanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, true)
			end
		end
	end
	
	local respawnConnection = player.CharacterAdded:Connect(function(newChar)
		noclipCharacter = newChar
		noclipHumanoid = noclipCharacter:WaitForChild("Humanoid")
		if noclipActive then
			task.wait(0.5)
			updateNoclip(true)
			print("🔓 NoClip re-applied on respawn")
		end
	end)
	table.insert(noclipConnections, respawnConnection)
	
	local enforceConnection = game:GetService("RunService").Heartbeat:Connect(function()
		if noclipActive and noclipCharacter and noclipCharacter.Parent then
			for _, part in ipairs(noclipCharacter:GetDescendants()) do
				if part:IsA("BasePart") then
					part.CanCollide = false
				end
			end
		end
	end)
	table.insert(noclipConnections, enforceConnection)
	
	_G.NoClip = {
		Toggle = function()
			if noclipActive then
				StopNoClip()
			else
				StartNoClip()
			end
			if Tabs.NoClip and Tabs.NoClip._updateStatus then
				Tabs.NoClip._updateStatus()
			end
		end,
		On = function()
			if not noclipActive then StartNoClip() end
			if Tabs.NoClip and Tabs.NoClip._updateStatus then
				Tabs.NoClip._updateStatus()
			end
		end,
		Off = function()
			if noclipActive then StopNoClip() end
			if Tabs.NoClip and Tabs.NoClip._updateStatus then
				Tabs.NoClip._updateStatus()
			end
		end,
		Status = function()
			print("═══════════════════════════════════════════")
			print("🔓 NOCLIP STATUS:")
			print("  Active: " .. tostring(noclipActive))
			print("  Keybind: None (console only)")
			print("═══════════════════════════════════════════")
		end
	}
	
	noclipActive = true
	updateNoclip(true)
	
	if Tabs.NoClip and Tabs.NoClip._updateStatus then
		Tabs.NoClip._updateStatus()
	end
	
	Library:Notify({
		Title = "Success!",
		Description = "NoClip activated! You can walk through walls.",
		Time = 3,
	})
	
	print("✅ NOCLIP LOADED!")
end

-- ============================================================
-- VOID TAB
-- ============================================================

local voidActive = false
local voidConnection = nil

function LoadVoidUI()
	local VoidGroup = Tabs.Void:AddLeftGroupbox("Void Teleport", "void")
	
	VoidGroup:AddLabel({
		Text = "Toggle the switch below to enable/disable void teleport:",
		DoesWrap = true,
		Size = 16,
	})
	
	local statusLabel = VoidGroup:AddLabel({
		Text = "Status: ❌ Disabled",
		DoesWrap = true,
		Size = 14,
	})
	
	local function updateStatus()
		if voidActive then
			statusLabel:SetText("Status: ✅ Active - Teleporting to void")
		else
			statusLabel:SetText("Status: ❌ Disabled")
		end
	end
	
	VoidGroup:AddToggle("VoidToggle", {
		Text = "Enable Void Teleport",
		Tooltip = "Toggle teleport to void on/off",
		Default = false,
		Callback = function(Value)
			if Value then
				print("Enabling Void Teleport...")
				Library:Notify({
					Title = "Void Teleport Enabled",
					Description = "You will be teleported to the void!",
					Time = 2,
				})
				voidActive = true
				StartVoidTeleport()
			else
				print("Disabling Void Teleport...")
				Library:Notify({
					Title = "Void Teleport Disabled",
					Description = "Void teleport has been disabled",
					Time = 2,
				})
				voidActive = false
				StopVoidTeleport()
			end
			updateStatus()
		end,
	})
	
	VoidGroup:AddLabel({
		Text = "When enabled: Teleports you to the void",
		DoesWrap = true,
		Size = 13,
	})
	
	VoidGroup:AddLabel({
		Text = "When disabled: Returns you to normal position",
		DoesWrap = true,
		Size = 13,
	})
	
	VoidGroup:AddButton({
		Text = "Reset Character Now",
		Func = function()
			ResetCharacter()
			Library:Notify({
				Title = "Character Reset",
				Description = "Your character has been reset!",
				Time = 2,
			})
		end,
	})
	
	VoidGroup._statusLabel = statusLabel
	VoidGroup._updateStatus = updateStatus
end

function ResetCharacter()
	pcall(function()
		local player = game.Players.LocalPlayer
		local character = player.Character
		if character then
			character:BreakJoints()
			print("Character reset triggered")
		end
	end)
end

function StopVoidTeleport()
	voidActive = false
	if voidConnection then
		voidConnection:Disconnect()
		voidConnection = nil
	end
	print("Void teleport stopped!")
end

function StartVoidTeleport()
	if voidActive and voidConnection then
		StopVoidTeleport()
	end
	
	if not voidActive then return end
	
	print("Starting Void Teleport...")
	
	local v10 = game:GetService("RunService")
	local v11 = game.Players.LocalPlayer
	
	voidConnection = v10.Heartbeat:Connect(function()
		if not voidActive then return end
		
		local v13 = v11.Character and v11.Character:FindFirstChild("HumanoidRootPart")
		if v13 and voidActive then 
			v13.CFrame = CFrame.new(v13.Position.X + 2e15, 999999, v13.Position.Z + 2e15) 
		end
	end)
	
	print("✅ Void teleport started!")
end

-- ============================================================
-- SILENT AIM
-- ============================================================

local silentAimRunning = false
local silentAimConnections = {}
local silentAimFOVCircle = nil
local silentAimOriginalRaycast = nil
local silentAimHooked = false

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
		if silentAimRunning then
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
				
				if not silentAimRunning then
					task.spawn(function()
						RunSilentAim()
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
				
				if silentAimRunning then
					StopSilentAim()
				end
				updateStatus()
			end
		end,
	})
	
	SilentGroup:AddSlider("SilentAimFOVSlider", {
		Text = "FOV Radius",
		Default = 300,
		Min = 50,
		Max = 500,
		Rounding = 0,
		Callback = function(value)
			if silentAimRunning then
				getgenv().Config.FOVRadius = value
				if silentAimFOVCircle then
					silentAimFOVCircle.Radius = value
				end
				print("🔄 Silent Aim FOV updated to: " .. value)
			end
			getgenv().Config.FOVRadius = value
		end
	})
	
	SilentGroup:AddDropdown("SilentAimHitPart", {
		Values = { "Body", "Head", "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso" },
		Default = "Body",
		Text = "Target Part",
		Callback = function(Value)
			if silentAimRunning then
				getgenv().Config.HitPart = Value
				print("🎯 Silent Aim Hit Part set to: " .. Value)
			end
			getgenv().Config.HitPart = Value
		end,
	})
	
	SilentGroup:AddToggle("SilentAimShowFOV", {
		Text = "Show FOV Circle",
		Tooltip = "Display FOV circle on screen",
		Default = true,
		Callback = function(Value)
			if silentAimRunning and silentAimFOVCircle then
				getgenv().Config.ShowFOV = Value
				silentAimFOVCircle.Visible = Value
				print("🔄 FOV Circle: " .. (Value and "Visible" or "Hidden"))
			end
			getgenv().Config.ShowFOV = Value
		end,
	})
	
	SilentGroup._statusLabel = statusLabel
	SilentGroup._updateStatus = updateStatus
end

function StopSilentAim()
	silentAimRunning = false
	
	for _, conn in ipairs(silentAimConnections) do
		conn:Disconnect()
	end
	silentAimConnections = {}
	
	if silentAimFOVCircle then
		silentAimFOVCircle:Remove()
		silentAimFOVCircle = nil
	end
	
	if silentAimHooked and silentAimOriginalRaycast then
		local phem7 = require(game:GetService("ReplicatedStorage").Modules.Utility)
		phem7.Raycast = silentAimOriginalRaycast
		silentAimHooked = false
		silentAimOriginalRaycast = nil
	end
	
	if _G.SilentAim then
		getgenv().Config.Enabled = false
	end
	
	print("Silent Aim stopped!")
end

function RunSilentAim()
	if silentAimRunning then return end
	
	if Tabs.SilentAim and Tabs.SilentAim._updateStatus then
		Tabs.SilentAim._updateStatus()
	end
	
	print("Running Silent Aim...")
	
	if not getgenv().Config then
		getgenv().Config = {
			HitPart = "Body",
			FOVRadius = 300,
			ShowFOV = true
		}
	end
	
	local phem1_plrs = game:GetService("Players")
	local phem2_cs = game:GetService("CollectionService")
	local phem5 = game:GetService("ReplicatedStorage")
	local phem6 = phem1_plrs.LocalPlayer
	local phem7 = require(phem5.Modules.Utility)
	local phem8 = phem7.Raycast
	
	silentAimOriginalRaycast = phem8
	silentAimHooked = true
	
	silentAimFOVCircle = Drawing.new("Circle")
	silentAimFOVCircle.Visible = getgenv().Config.ShowFOV
	silentAimFOVCircle.Radius = getgenv().Config.FOVRadius
	silentAimFOVCircle.Color = Color3.fromRGB(255, 255, 255)
	silentAimFOVCircle.Thickness = 1
	silentAimFOVCircle.Filled = false
	
	local renderConnection = game:GetService("RunService").RenderStepped:Connect(function()
		if silentAimFOVCircle then
			silentAimFOVCircle.Position = workspace.CurrentCamera.ViewportSize / 2
			silentAimFOVCircle.Radius = getgenv().Config.FOVRadius
			silentAimFOVCircle.Visible = getgenv().Config.ShowFOV
		end
	end)
	table.insert(silentAimConnections, renderConnection)
	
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
			if silentAimFOVCircle then
				silentAimFOVCircle.Radius = getgenv().Config.FOVRadius
			end
			print("🎯 FOV Radius set to: " .. getgenv().Config.FOVRadius)
		end,
		SetHitPart = function(part)
			getgenv().Config.HitPart = part or "Body"
			print("🎯 Hit Part set to: " .. getgenv().Config.HitPart)
		end,
		ToggleFOV = function(state)
			getgenv().Config.ShowFOV = state
			if silentAimFOVCircle then
				silentAimFOVCircle.Visible = state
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
	
	silentAimRunning = true
	
	if Tabs.SilentAim and Tabs.SilentAim._updateStatus then
		Tabs.SilentAim._updateStatus()
	end
	
	Library:Notify({
		Title = "Success!",
		Description = "Silent Aim activated!",
		Time = 3,
	})
	
	print("✅ Silent Aim loaded!")
end

-- ============================================================
-- AIMBOT
-- ============================================================

local aimbotRunning = false
local aimbotFlag = false
local aimbotFOVCircle = nil
local aimbotConnections = {}
local aimbotFOV = 150
local aimbotSmoothness = 0.3
local aimbotHitPart = "Head"

function LoadAimBotUI()
	local AimBotGroup = Tabs.AimBot:AddLeftGroupbox("AimBot Settings", "crosshair")
	
	AimBotGroup:AddLabel({
		Text = "Toggle the switch below to enable/disable the aimbot:",
		DoesWrap = true,
		Size = 16,
	})
	
	AimBotGroup:AddToggle("AimBotToggle", {
		Text = "Enable Aimbot",
		Tooltip = "Toggle aimbot on/off",
		Default = false,
		Callback = function(Value)
			if Value then
				print("Enabling Aimbot...")
				Library:Notify({
					Title = "Aimbot Enabled",
					Description = "Aimbot is now active!",
					Time = 2,
				})
				task.spawn(function()
					RunAimbotScript()
				end)
			else
				print("Disabling Aimbot...")
				Library:Notify({
					Title = "Aimbot Disabled",
					Description = "Aimbot has been disabled",
					Time = 2,
				})
				StopAimbotScript()
			end
		end,
	})
	
	AimBotGroup:AddSlider("AimBotFOVSlider", {
		Text = "FOV Radius",
		Default = 150,
		Min = 50,
		Max = 500,
		Rounding = 0,
		Callback = function(value)
			aimbotFOV = value
			if aimbotFOVCircle then
				aimbotFOVCircle.Radius = value
			end
		end
	})
	
	AimBotGroup:AddSlider("AimBotSmoothnessSlider", {
		Text = "Smoothness",
		Default = 0.3,
		Min = 0.1,
		Max = 1.0,
		Rounding = 1,
		Callback = function(value)
			aimbotSmoothness = value
		end
	})
	
	AimBotGroup:AddDropdown("AimBotHitPart", {
		Values = { "Head", "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso" },
		Default = "Head",
		Text = "Target Part",
		Callback = function(Value)
			aimbotHitPart = Value
		end,
	})
	
	AimBotGroup:AddToggle("AimBotShowFOV", {
		Text = "Show FOV Circle",
		Tooltip = "Display FOV circle on screen",
		Default = true,
		Callback = function(Value)
			if aimbotFOVCircle then
				aimbotFOVCircle.Visible = Value
			end
		end,
	})
end

function RunAimbotScript()
	if aimbotRunning then return end
	aimbotRunning = true
	aimbotFlag = true
	
	print("Running Aimbot Script...")
	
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
	
	local Players = game:GetService("Players")
	local RunService = game:GetService("RunService")
	local UserInputService = game:GetService("UserInputService")
	local Workspace = game:GetService("Workspace")
	local Camera = Workspace.CurrentCamera
	local LocalPlayer = Players.LocalPlayer
	
	aimbotFOVCircle = Drawing.new("Circle")
	aimbotFOVCircle.Visible = true
	aimbotFOVCircle.Radius = aimbotFOV
	aimbotFOVCircle.Color = Color3.fromRGB(255, 0, 0)
	aimbotFOVCircle.Thickness = 2
	aimbotFOVCircle.Filled = false
	aimbotFOVCircle.Position = Camera.ViewportSize / 2
	
	local updateConnection = RunService.RenderStepped:Connect(function()
		if not aimbotFlag then return end
		if aimbotFOVCircle then
			aimbotFOVCircle.Position = Camera.ViewportSize / 2
			aimbotFOVCircle.Radius = aimbotFOV
			
			local showFOV = Options.AimBotShowFOV and Options.AimBotShowFOV.Value
			if showFOV == nil then showFOV = true end
			aimbotFOVCircle.Visible = showFOV and aimbotFlag
		end
	end)
	table.insert(aimbotConnections, updateConnection)
	
	local function getClosestPlayer()
		local localChar = LocalPlayer.Character
		if not localChar then return nil end
		
		local localRoot = localChar:FindFirstChild("HumanoidRootPart")
		if not localRoot then return nil end
		
		local localTeam = LocalPlayer.Team
		local centerScreen = Camera.ViewportSize / 2
		local closestPlayer = nil
		local closestDistance = aimbotFOV
		
		for _, player in ipairs(Players:GetPlayers()) do
			if player == LocalPlayer then continue end
			if player.Team == localTeam then continue end
			
			local char = player.Character
			if not char then continue end
			
			local targetPart = char:FindFirstChild(aimbotHitPart)
			if not targetPart then continue end
			
			local humanoid = char:FindFirstChildWhichIsA("Humanoid")
			if not humanoid or humanoid.Health <= 0 then continue end
			
			local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
			if not onScreen then continue end
			
			local distance = (Vector2.new(screenPos.X, screenPos.Y) - centerScreen).Magnitude
			
			if distance < closestDistance then
				closestDistance = distance
				closestPlayer = player
			end
		end
		
		return closestPlayer
	end
	
	local function smoothAim(targetPosition)
		local currentCFrame = Camera.CFrame
		local targetCFrame = CFrame.new(currentCFrame.Position, targetPosition)
		
		local lerpedCFrame = currentCFrame:Lerp(targetCFrame, aimbotSmoothness)
		Camera.CFrame = lerpedCFrame
	end
	
	local aimLoop = RunService.Heartbeat:Connect(function()
		if not aimbotFlag then return end
		
		local closest = getClosestPlayer()
		if closest and closest.Character then
			local targetPart = closest.Character:FindFirstChild(aimbotHitPart)
			if targetPart then
				smoothAim(targetPart.Position)
			end
		end
	end)
	table.insert(aimbotConnections, aimLoop)
	
	print("✅ Aimbot script loaded successfully!")
	print("📍 FOV: " .. aimbotFOV .. " | Smoothness: " .. aimbotSmoothness .. " | Target: " .. aimbotHitPart)
end

function StopAimbotScript()
	aimbotFlag = false
	aimbotRunning = false
	
	for _, conn in ipairs(aimbotConnections) do
		conn:Disconnect()
	end
	aimbotConnections = {}
	
	if aimbotFOVCircle then
		aimbotFOVCircle:Remove()
		aimbotFOVCircle = nil
	end
	
	print("Aimbot script stopped")
end

-- ============================================================
-- ESP TAB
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
-- UI SETTINGS (WITH PAID SECTION)
-- ============================================================

function LoadUISettings()
	-- Paid Section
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
	
	-- Menu Settings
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
		
		-- Stop all running scripts
		if rageBotRunning and rageBotInstance then
			rageBotInstance:Shutdown()
			rageBotRunning = false
			rageBotInstance = nil
		end
		
		StopOrbit()
		StopBypassSLING()
		StopNoClip()
		StopVoidTeleport()
		StopSilentAim()
		StopAimbotScript()
		StopESP()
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
	
	StopOrbit()
	StopBypassSLING()
	StopNoClip()
	StopVoidTeleport()
	StopSilentAim()
	StopAimbotScript()
	StopESP()
	StopStretched()
	
	print("Unloaded!")
end)

print("✅ Script loaded successfully! All features are unlocked!")
