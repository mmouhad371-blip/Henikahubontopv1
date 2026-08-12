local success, err = pcall(function()
-- Henika Hub - Version stable avec interface complète
print("Henika Hub : chargement...")

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local Stats = game:GetService("Stats")
local MaterialService = game:GetService("MaterialService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SoundService = game:GetService("SoundService")
local LP = Players.LocalPlayer
local PlayerGui = LP:WaitForChild("PlayerGui")

print("Henika Hub : variables initialisées")

-- === CONFIGURATION ===
local NS = 59.5
local CS = 28.8
local LAGGER_SPEED = 29
local LAGGER_CARRY_SPEED = 15
local currentSpeedMode = "Normal"
autoCarrySpeedEnabled = false
local autoStealEnabled = false
local selectedStealMode = "Normal"
local autoStealRadius = 62
_G.HenikaStealRadii = _G.HenikaStealRadii or {Normal = 62, Semi = 9}
local selectedAimbotMode = "Normal"
local AIMBOT_SPEED = 58
local LAGGER_AIMBOT_SPEED = 40
_G.HenikaAntiBypassAimbotSpeed = _G.HenikaAntiBypassAimbotSpeed or 58
if _G.HenikaAntiBypassLaggerAimbotSpeed == nil or tonumber(_G.HenikaAntiBypassLaggerAimbotSpeed) == 58 then _G.HenikaAntiBypassLaggerAimbotSpeed = 40 end
local autoSwingEnabled = false
local mirrorTPDownEnabled = false
_G.HenikaNormalAimbotOn = _G.HenikaNormalAimbotOn or false
_G.HenikaAntiBypassAimbotOn = _G.HenikaAntiBypassAimbotOn or false
_G.HenikaAntiDesyncAimbotOn = _G.HenikaAntiDesyncAimbotOn or false
local antiDesyncAutoSwingEnabled = false
local batCounterEnabled = false
local medCounterEnabled = false
local antiKickEnabled = false
local autoResetOnMedEnabled = false  -- désactivé par défaut
local espEnabled = false
local showTracerEnabled = false
local ragdollCountdownEnabled = false
local fpsBoostEnabled = false
local antiLagVisualEnabled = false
local nukeOptimiserEnabled = false
local fovEnabled = false
local fovValue = 70
local noCamCollisionEnabled = false
_G.HenikaNoPlayerCollisionEnabled = _G.HenikaNoPlayerCollisionEnabled or false
local skyTheme = "Off"
local autoLeftEnabled = false
local autoRightEnabled = false

_G.HenikaVersion = _G.HenikaVersion or "V2"
_G.HenikaMobileButtonScale = _G.HenikaMobileButtonScale or 1.0
_G.HenikaMobileButtonPositions = _G.HenikaMobileButtonPositions or {}
_G.HenikaGuiLocked = _G.HenikaGuiLocked == true

local mobileButtonsLocked = false

-- === NOUVELLE LOGIQUE INF JUMP (MANUAL / HOLD) ===
local infJumpEnabled = false
local infJumpMode = "manual"
local holdInfJumpConn = nil
local UIS = UserInputService

local function startHoldInfJump()
    if holdInfJumpConn then holdInfJumpConn:Disconnect() end
    holdInfJumpConn = RunService.Heartbeat:Connect(function()
        if not infJumpEnabled or infJumpMode ~= "hold" then return end
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not root or not hum then return end
        local isJumpHeld = UIS:IsKeyDown(Enum.KeyCode.Space) or (hum.Jump == true)
        if isJumpHeld and root.Velocity.Y < 35 then
            root.Velocity = Vector3.new(root.Velocity.X, 55, root.Velocity.Z)
        end
        if root.Velocity.Y < -120 then
            root.Velocity = Vector3.new(root.Velocity.X, -120, root.Velocity.Z)
        end
    end)
end

local function stopHoldInfJump()
    if holdInfJumpConn then holdInfJumpConn:Disconnect(); holdInfJumpConn = nil end
end

local function setupManualInfJump()
    UIS.JumpRequest:Connect(function()
        if not infJumpEnabled or infJumpMode ~= "manual" then return end
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        if root then
            root.Velocity = Vector3.new(root.Velocity.X, 55, root.Velocity.Z)
        end
    end)
    UIS.InputBegan:Connect(function(input)
        if not infJumpEnabled or infJumpMode ~= "manual" then return end
        if UIS:GetFocusedTextBox() then return end
        if input.KeyCode == Enum.KeyCode.Space then
            local char = LP.Character
            if not char then return end
            local root = char:FindFirstChild("HumanoidRootPart")
            if root then
                task.delay(0.12, function()
                    if root and root.Parent and infJumpEnabled and infJumpMode == "manual" then
                        root.Velocity = Vector3.new(root.Velocity.X, 55, root.Velocity.Z)
                    end
                end)
            end
        end
    end)
end
setupManualInfJump()

local function applyInfJumpMode()
    if infJumpEnabled then
        if infJumpMode == "hold" then startHoldInfJump() else stopHoldInfJump() end
    else
        stopHoldInfJump()
    end
end

-- === IMAGES DE FOND ===
local BackgroundIDs = {
    "99416158073201",
    "126860692354524",
    "73226092831324",
    "90280869222992",
}
local currentBackgroundIndex = 1

-- === SAUVEGARDE DES PARAMÈTRES ===
_G.HenikaSettings = _G.HenikaSettings or {}

local function saveSettings()
    _G.HenikaSettings = {
        NS = NS,
        CS = CS,
        LAGGER_SPEED = LAGGER_SPEED,
        LAGGER_CARRY_SPEED = LAGGER_CARRY_SPEED,
        currentSpeedMode = currentSpeedMode,
        autoCarrySpeedEnabled = autoCarrySpeedEnabled,
        autoStealEnabled = autoStealEnabled,
        selectedStealMode = selectedStealMode,
        autoStealRadius = autoStealRadius,
        selectedAimbotMode = selectedAimbotMode,
        autoSwingEnabled = autoSwingEnabled,
        mirrorTPDownEnabled = mirrorTPDownEnabled,
        antiDesyncAutoSwingEnabled = antiDesyncAutoSwingEnabled,
        batCounterEnabled = batCounterEnabled,
        medCounterEnabled = medCounterEnabled,
        antiKickEnabled = antiKickEnabled,
        autoResetOnMedEnabled = autoResetOnMedEnabled,
        espEnabled = espEnabled,
        showTracerEnabled = showTracerEnabled,
        ragdollCountdownEnabled = ragdollCountdownEnabled,
        fpsBoostEnabled = fpsBoostEnabled,
        antiLagVisualEnabled = antiLagVisualEnabled,
        nukeOptimiserEnabled = nukeOptimiserEnabled,
        fovEnabled = fovEnabled,
        fovValue = fovValue,
        noCamCollisionEnabled = noCamCollisionEnabled,
        skyTheme = skyTheme,
        autoLeftEnabled = autoLeftEnabled,
        autoRightEnabled = autoRightEnabled,
        infJumpEnabled = infJumpEnabled,
        infJumpMode = infJumpMode,
        antiRagdollEnabled = antiRagdollEnabled,
        selectedAnimationPack = selectedAnimationPack,
        autoTPEnabled = autoTPEnabled,
        currentBackgroundIndex = currentBackgroundIndex,
        mobileButtonsLocked = mobileButtonsLocked,
    }
end

local function loadSettings()
    local s = _G.HenikaSettings
    if not s then return end
    NS = s.NS or NS
    CS = s.CS or CS
    LAGGER_SPEED = s.LAGGER_SPEED or LAGGER_SPEED
    LAGGER_CARRY_SPEED = s.LAGGER_CARRY_SPEED or LAGGER_CARRY_SPEED
    currentSpeedMode = s.currentSpeedMode or "Normal"
    autoCarrySpeedEnabled = s.autoCarrySpeedEnabled or false
    autoStealEnabled = s.autoStealEnabled or false
    selectedStealMode = s.selectedStealMode or "Normal"
    autoStealRadius = s.autoStealRadius or 62
    selectedAimbotMode = s.selectedAimbotMode or "Normal"
    autoSwingEnabled = s.autoSwingEnabled or false
    mirrorTPDownEnabled = s.mirrorTPDownEnabled or false
    antiDesyncAutoSwingEnabled = s.antiDesyncAutoSwingEnabled or false
    batCounterEnabled = s.batCounterEnabled or false
    medCounterEnabled = s.medCounterEnabled or false
    antiKickEnabled = s.antiKickEnabled or false
    autoResetOnMedEnabled = s.autoResetOnMedEnabled or false
    espEnabled = s.espEnabled or false
    showTracerEnabled = s.showTracerEnabled or false
    ragdollCountdownEnabled = s.ragdollCountdownEnabled or false
    fpsBoostEnabled = s.fpsBoostEnabled or false
    antiLagVisualEnabled = s.antiLagVisualEnabled or false
    nukeOptimiserEnabled = s.nukeOptimiserEnabled or false
    fovEnabled = s.fovEnabled or false
    fovValue = s.fovValue or 70
    noCamCollisionEnabled = s.noCamCollisionEnabled or false
    skyTheme = s.skyTheme or "Off"
    autoLeftEnabled = s.autoLeftEnabled or false
    autoRightEnabled = s.autoRightEnabled or false
    infJumpEnabled = s.infJumpEnabled or false
    infJumpMode = s.infJumpMode or "manual"
    antiRagdollEnabled = s.antiRagdollEnabled or false
    selectedAnimationPack = s.selectedAnimationPack or "OFF"
    autoTPEnabled = s.autoTPEnabled or false
    currentBackgroundIndex = s.currentBackgroundIndex or 1
    mobileButtonsLocked = s.mobileButtonsLocked or false
end
loadSettings()

applyInfJumpMode()

-- === FONCTION POUR OBTENIR LA VITESSE SELON LE MODE ===
function getCurrentSpeedValue()
    if currentSpeedMode == "Carry" then return CS
    elseif currentSpeedMode == "Lagger" then return LAGGER_SPEED
    elseif currentSpeedMode == "Lagger Carry" then return LAGGER_CARRY_SPEED
    else return NS end
end

-- === FONCTION POUR APPLIQUER LA VITESSE AU PERSONNAGE ===
local speedLabel = nil
local speedDisplayGui = nil

function applySpeedToPlayer()
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local targetSpeed = getCurrentSpeedValue()
    if hum.WalkSpeed ~= targetSpeed then
        hum.WalkSpeed = targetSpeed
    end
    if speedLabel then
        speedLabel.Text = string.format("%s %.1f", currentSpeedMode, targetSpeed)
    end
end

-- === CRÉATION DU BILLBOARD POUR LA VITESSE ===
local function setupSpeedDisplay()
    local character = LP.Character or LP.CharacterAdded:Wait()
    local gui = Instance.new("BillboardGui")
    gui.Name = "SpeedDisplay"
    gui.Size = UDim2.new(0, 120, 0, 30)
    gui.StudsOffset = Vector3.new(0, 3, 0)
    gui.AlwaysOnTop = true
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    gui.Parent = character

    local label = Instance.new("TextLabel")
    label.Name = "SpeedLabel"
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = "Normal " .. string.format("%.1f", NS)
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextSize = 16
    label.Font = Enum.Font.GothamBlack
    label.TextStrokeTransparency = 0.3
    label.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    label.Parent = gui

    LP.CharacterAdded:Connect(function(newChar)
        task.wait(0.1)
        gui.Parent = newChar
        applySpeedToPlayer()
    end)

    return gui, label
end

local speedGui, speedLabel = setupSpeedDisplay()

-- === MISE À JOUR CONTINUE DE LA VITESSE ===
RunService.Heartbeat:Connect(function()
    applySpeedToPlayer()
end)

-- === KEYBINDS ===
local DEFAULT_SPEED_KEYBINDS = {
    SpeedToggle = Enum.KeyCode.Q,
    LaggerToggle = Enum.KeyCode.R,
    DropBrainrot = Enum.KeyCode.X,
    Aimbot = Enum.KeyCode.E,
    AntiDesyncAimbot = Enum.KeyCode.V,
    AutoLeft = Enum.KeyCode.Z,
    AutoRight = Enum.KeyCode.C,
    InstantReset = Enum.KeyCode.T,
    ToggleUI = Enum.KeyCode.LeftControl,
}
local DEFAULT_TP_DOWN_KEYBIND = Enum.KeyCode.F

local speedKeybinds = {}
for k, v in pairs(DEFAULT_SPEED_KEYBINDS) do speedKeybinds[k] = v end
local tpDownKeybind = DEFAULT_TP_DOWN_KEYBIND

-- === FONCTIONS UTILES ===
function keyToString(key)
    if not key then return "None" end
    return tostring(key):gsub("Enum.KeyCode.", "")
end

function stringToKeyCode(value)
    if type(value) ~= "string" or value == "" or value == "None" then return nil end
    return Enum.KeyCode[value]
end

function udim2ToTable(u)
    return {xs = u.X.Scale, xo = u.X.Offset, ys = u.Y.Scale, yo = u.Y.Offset}
end

function tableToUDim2(t, fallback)
    if type(t) == "table" then
        return UDim2.new(tonumber(t.xs) or 0, tonumber(t.xo) or 0, tonumber(t.ys) or 0, tonumber(t.yo) or 0)
    end
    return fallback
end

-- === INSTA RESET ===
_G.HenikaCursedResetRemote = _G.HenikaCursedResetRemote or nil
_G.HenikaCursedResetGuid = _G.HenikaCursedResetGuid or "f888ee6e-c86d-46e1-93d7-0639d6635d42"
pcall(function()
    if not _G.HenikaCursedResetHooked and hookfunction and newcclosure then
        _G.HenikaCursedResetHooked = true
        local oldFire
        oldFire = hookfunction(Instance.new("RemoteEvent").FireServer, newcclosure(function(self, ...)
            if not _G.HenikaCursedResetRemote and typeof(self) == "Instance" and self:IsA("RemoteEvent") and self.Name:sub(1,3) == "RE/" then
                _G.HenikaCursedResetRemote = self
            end
            return oldFire(self, ...)
        end))
    end
end)

function _G.HenikaCursedInstaReset()
    if not _G.HenikaCursedResetRemote then
        for _, desc in ipairs(ReplicatedStorage:GetDescendants()) do
            if desc:IsA("RemoteEvent") and desc.Name:sub(1,3) == "RE/" then
                _G.HenikaCursedResetRemote = desc
                break
            end
        end
    end
    if not _G.HenikaCursedResetRemote then return end
    local character = LP.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid and humanoid.Health <= 0 then
        pcall(function() _G.HenikaCursedResetRemote:FireServer(_G.HenikaCursedResetGuid, LP, "balloon") end)
        return
    end
    local resetDetected = false
    local resetConns = {}
    if humanoid then
        table.insert(resetConns, humanoid.Died:Connect(function() resetDetected = true end))
        table.insert(resetConns, humanoid:GetPropertyChangedSignal("Health"):Connect(function()
            if humanoid.Health <= 0 then resetDetected = true end
        end))
    end
    if character then
        table.insert(resetConns, character.AncestryChanged:Connect(function(_, parent)
            if not parent then resetDetected = true end
        end))
    end
    task.spawn(function()
        for _ = 1, 10 do
            if resetDetected then break end
            pcall(function() _G.HenikaCursedResetRemote:FireServer(_G.HenikaCursedResetGuid, LP, "balloon") end)
            task.wait(0.05)
        end
        for _, conn in ipairs(resetConns) do pcall(function() conn:Disconnect() end) end
    end)
end

-- === AUTO TP DOWN ===
local autoTPEnabled = false
local autoTPHeight = 20
local autoTPConn = nil
local autoTPLastRun = 0

local function doAutoTPDown(force)
    local char=LP.Character;if not char then return end
    local hrp=char:FindFirstChild("HumanoidRootPart");if not hrp then return end
    local hum2=char:FindFirstChildOfClass("Humanoid");if not hum2 then return end
    if not force then
        if hum2.FloorMaterial~=Enum.Material.Air then return end
        if hrp.Position.Y<autoTPHeight then return end
    end
    hrp.CFrame=CFrame.new(hrp.Position.X,-7.00,hrp.Position.Z)
        *CFrame.Angles(0,select(2,hrp.CFrame:ToEulerAnglesYXZ()),0)
    hrp.AssemblyLinearVelocity=Vector3.zero
end

local function startAutoTP()
    autoTPEnabled = true
    if autoTPConn then autoTPConn:Disconnect(); autoTPConn=nil end
    autoTPLastRun = 0
    autoTPConn = RunService.Heartbeat:Connect(function()
        if not autoTPEnabled then return end
        local now = tick()
        if now - autoTPLastRun < 0.1 then return end
        autoTPLastRun = now
        pcall(function() doAutoTPDown(false) end)
    end)
end

local function stopAutoTP()
    autoTPEnabled = false
    if autoTPConn then autoTPConn:Disconnect(); autoTPConn=nil end
end

local function runTPFloor()
    pcall(function() doAutoTPDown(true) end)
end

-- === DROP BRAINROT ===
local dropBrainrotActive = false
local DROP_ASCEND_DURATION = 0.2
local DROP_ASCEND_SPEED = 150

local function runDropBrainrot()
    if dropBrainrotActive then return end
    if autoTPEnabled then stopAutoTP() end
    local char = LP.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    dropBrainrotActive = true
    local startTime = tick()
    local dropConn
    dropConn = RunService.Heartbeat:Connect(function()
        local currentChar = LP.Character
        local currentRoot = currentChar and currentChar:FindFirstChild("HumanoidRootPart")
        if not currentChar or not currentRoot then
            if dropConn then dropConn:Disconnect() end
            dropBrainrotActive = false
            return
        end
        if tick() - startTime >= DROP_ASCEND_DURATION then
            if dropConn then dropConn:Disconnect() end
            local rayParams = RaycastParams.new()
            rayParams.FilterDescendantsInstances = {currentChar}
            rayParams.FilterType = Enum.RaycastFilterType.Exclude
            local rayResult = workspace:Raycast(currentRoot.Position, Vector3.new(0, -2000, 0), rayParams)
            if rayResult then
                local hum = currentChar:FindFirstChildOfClass("Humanoid")
                local offset = (hum and hum.HipHeight or 2) + (currentRoot.Size.Y / 2)
                currentRoot.CFrame = CFrame.new(currentRoot.Position.X, rayResult.Position.Y + offset, currentRoot.Position.Z)
                currentRoot.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
                currentRoot.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
            end
            dropBrainrotActive = false
            return
        end
        currentRoot.Velocity = Vector3.new(currentRoot.Velocity.X, DROP_ASCEND_SPEED, currentRoot.Velocity.Z)
    end)
end

-- === ANTI RAGDOLL ===
local antiRagdollEnabled = false
local antiRagdollConn = nil

local function startAntiRagdoll()
    if antiRagdollConn then return end
    antiRagdollConn = RunService.Heartbeat:Connect(function()
        if not antiRagdollEnabled then return end
        local char = LP.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        if not (hum and root) then return end
        local s = hum:GetState()
        if s == Enum.HumanoidStateType.Physics or s == Enum.HumanoidStateType.Ragdoll or s == Enum.HumanoidStateType.FallingDown then
            for _, d in ipairs(char:GetDescendants()) do
                if d:IsA("BallSocketConstraint") or (d:IsA("Attachment") and d.Name:find("RagdollAttachment")) then
                    pcall(function() d:Destroy() end)
                end
            end
            for _, obj in ipairs(char:GetDescendants()) do
                if obj:IsA("Motor6D") and obj.Enabled == false then
                    obj.Enabled = true
                end
            end
            if hum.Health > 0 then hum:ChangeState(Enum.HumanoidStateType.Running) end
            root.Anchored = false
            root.AssemblyLinearVelocity = Vector3.zero
        end
    end)
end

local function stopAntiRagdoll()
    if antiRagdollConn then antiRagdollConn:Disconnect(); antiRagdollConn=nil end
end

-- === ANIMATIONS ===
local selectedAnimationPack = "OFF"
local AnimationPackList = {"OFF", "Unwalk", "Hit Harder", "Zombie", "Ninja", "Knight", "Elder", "Levitate", "Astronaut", "Pirate", "Toy", "Vampire", "Werewolf", "Rthro", "Stylish"}
local AnimationPackIndex = 1
local unwalkEnabled = false
local unwalkSavedAnimate = nil
local hitHarderAnimEnabled = false

local AnimationPacks = {
    ["Zombie"] = {idle = {{"rbxassetid://616158929",1},{"rbxassetid://616158929",1}}, walk="rbxassetid://616168032", run="rbxassetid://616163682", jump="rbxassetid://616161997", fall="rbxassetid://616157476", climb="rbxassetid://616156119"},
    ["Ninja"] = {idle = {{"rbxassetid://656117400",1},{"rbxassetid://656117400",1}}, walk="rbxassetid://656121766", run="rbxassetid://656118852", jump="rbxassetid://656117878", fall="rbxassetid://656115606", climb="rbxassetid://656114359"},
    ["Knight"] = {idle = {{"rbxassetid://657595757",1},{"rbxassetid://657595757",1}}, walk="rbxassetid://657552124", run="rbxassetid://657564596", jump="rbxassetid://658409194", fall="rbxassetid://657600338", climb="rbxassetid://658360781"},
    ["Elder"] = {idle = {{"rbxassetid://845397899",1},{"rbxassetid://845397899",1}}, walk="rbxassetid://845403856", run="rbxassetid://845386501", jump="rbxassetid://845398858", fall="rbxassetid://845397673", climb="rbxassetid://845392038"},
    ["Levitate"] = {idle = {{"rbxassetid://616006778",1},{"rbxassetid://616006778",1}}, walk="rbxassetid://616013216", run="rbxassetid://616013216", jump="rbxassetid://616008936", fall="rbxassetid://616005863", climb="rbxassetid://616003713"},
    ["Astronaut"] = {idle = {{"rbxassetid://891621366",1},{"rbxassetid://891621366",1}}, walk="rbxassetid://891636393", run="rbxassetid://891636393", jump="rbxassetid://891627522", fall="rbxassetid://891617961", climb="rbxassetid://891609353"},
    ["Pirate"] = {idle = {{"rbxassetid://750781874",1},{"rbxassetid://750781874",1}}, walk="rbxassetid://750785693", run="rbxassetid://750783738", jump="rbxassetid://750782230", fall="rbxassetid://750780242", climb="rbxassetid://750779899"},
    ["Toy"] = {idle = {{"rbxassetid://782841498",1},{"rbxassetid://782841498",1}}, walk="rbxassetid://782843345", run="rbxassetid://782842708", jump="rbxassetid://782847020", fall="rbxassetid://782846423", climb="rbxassetid://782843869"},
    ["Vampire"] = {idle = {{"rbxassetid://1083445855",1},{"rbxassetid://1083445855",1}}, walk="rbxassetid://1083473930", run="rbxassetid://1083462077", jump="rbxassetid://1083455352", fall="rbxassetid://1083443587", climb="rbxassetid://1083439238"},
    ["Werewolf"] = {idle = {{"rbxassetid://1083195517",1},{"rbxassetid://1083195517",1}}, walk="rbxassetid://1083178339", run="rbxassetid://1083216690", jump="rbxassetid://1083218792", fall="rbxassetid://1083189019", climb="rbxassetid://1083182000"},
    ["Rthro"] = {idle = {{"rbxassetid://2510196951",1},{"rbxassetid://2510196951",1}}, walk="rbxassetid://2510202577", run="rbxassetid://2510198475", jump="rbxassetid://2510197830", fall="rbxassetid://2510195892", climb="rbxassetid://2510192778"},
    ["Stylish"] = {idle = {{"rbxassetid://616136790",1},{"rbxassetid://616136790",1}}, walk="rbxassetid://616146177", run="rbxassetid://616140816", jump="rbxassetid://616139451", fall="rbxassetid://616134815", climb="rbxassetid://616133594"},
}

local OriginalAnims = {}

local function getAnimate(char)
    char = char or LP.Character
    return char and char:FindFirstChild("Animate") or nil
end

local function stopCurrentAnimations(char)
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    for _, track in ipairs(hum:GetPlayingAnimationTracks()) do pcall(function() track:Stop(0) end) end
end

local function backupAnimations(char)
    local animate = getAnimate(char)
    if not animate or next(OriginalAnims) ~= nil then return end
    local function getId(obj) return obj and obj.AnimationId or nil end
    OriginalAnims = {
        idle1 = getId(animate.idle and animate.idle:FindFirstChild("Animation1")),
        idle2 = getId(animate.idle and animate.idle:FindFirstChild("Animation2")),
        walk = getId(animate.walk and animate.walk:FindFirstChild("WalkAnim")),
        run = getId(animate.run and animate.run:FindFirstChild("RunAnim")),
        jump = getId(animate.jump and animate.jump:FindFirstChild("JumpAnim")),
        fall = getId(animate.fall and animate.fall:FindFirstChild("FallAnim")),
        climb = getId(animate.climb and animate.climb:FindFirstChild("ClimbAnim")),
    }
end

local function setAnimId(obj, id)
    if obj and id then pcall(function() obj.AnimationId = id end) end
end

local function reloadAnimate(animate)
    if not animate then return end
    pcall(function()
        animate.Disabled = true
        task.wait()
        animate.Disabled = false
    end)
end

local function resetAnimations()
    local char = LP.Character
    local animate = getAnimate(char)
    if not animate or next(OriginalAnims) == nil then return end
    stopCurrentAnimations(char)
    setAnimId(animate.idle and animate.idle:FindFirstChild("Animation1"), OriginalAnims.idle1)
    setAnimId(animate.idle and animate.idle:FindFirstChild("Animation2"), OriginalAnims.idle2)
    setAnimId(animate.walk and animate.walk:FindFirstChild("WalkAnim"), OriginalAnims.walk)
    setAnimId(animate.run and animate.run:FindFirstChild("RunAnim"), OriginalAnims.run)
    setAnimId(animate.jump and animate.jump:FindFirstChild("JumpAnim"), OriginalAnims.jump)
    setAnimId(animate.fall and animate.fall:FindFirstChild("FallAnim"), OriginalAnims.fall)
    setAnimId(animate.climb and animate.climb:FindFirstChild("ClimbAnim"), OriginalAnims.climb)
    reloadAnimate(animate)
end

local function applyAnimationPack(packName)
    selectedAnimationPack = packName or "OFF"
    if selectedAnimationPack == "Unwalk" then
        resetAnimations()
        unwalkEnabled = true
        local char = LP.Character
        local animate = getAnimate(char)
        if animate then
            if not unwalkSavedAnimate then unwalkSavedAnimate = animate:Clone() end
            stopCurrentAnimations(char)
            animate:Destroy()
        end
        return
    end
    if unwalkEnabled then
        unwalkEnabled = false
        local char = LP.Character
        if char and not char:FindFirstChild("Animate") and unwalkSavedAnimate then
            local newAnimate = unwalkSavedAnimate:Clone()
            newAnimate.Parent = char
        end
    end
    if selectedAnimationPack == "Hit Harder" then
        resetAnimations()
        hitHarderAnimEnabled = true
        local char = LP.Character
        local animate = getAnimate(char)
        if animate then
            backupAnimations(char)
            stopCurrentAnimations(char)
            setAnimId(animate.idle and animate.idle:FindFirstChild("Animation1"), "rbxassetid://133806214992291")
            setAnimId(animate.idle and animate.idle:FindFirstChild("Animation2"), "rbxassetid://94970088341563")
            setAnimId(animate.walk and animate.walk:FindFirstChild("WalkAnim"), "rbxassetid://707897309")
            setAnimId(animate.run and animate.run:FindFirstChild("RunAnim"), "rbxassetid://707861613")
            setAnimId(animate.jump and animate.jump:FindFirstChild("JumpAnim"), "rbxassetid://116936326516985")
            setAnimId(animate.fall and animate.fall:FindFirstChild("FallAnim"), "rbxassetid://116936326516985")
            reloadAnimate(animate)
        end
        return
    end
    if hitHarderAnimEnabled then
        hitHarderAnimEnabled = false
        resetAnimations()
    end
    if selectedAnimationPack == "OFF" then
        resetAnimations()
        return
    end
    local pack = AnimationPacks[selectedAnimationPack]
    local char = LP.Character
    local animate = getAnimate(char)
    if not pack or not animate then return end
    backupAnimations(char)
    stopCurrentAnimations(char)
    setAnimId(animate.idle and animate.idle:FindFirstChild("Animation1"), pack.idle[1][1])
    setAnimId(animate.idle and animate.idle:FindFirstChild("Animation2"), pack.idle[2][1])
    setAnimId(animate.walk and animate.walk:FindFirstChild("WalkAnim"), pack.walk)
    setAnimId(animate.run and animate.run:FindFirstChild("RunAnim"), pack.run)
    setAnimId(animate.jump and animate.jump:FindFirstChild("JumpAnim"), pack.jump)
    setAnimId(animate.fall and animate.fall:FindFirstChild("FallAnim"), pack.fall)
    setAnimId(animate.climb and animate.climb:FindFirstChild("ClimbAnim"), pack.climb)
    reloadAnimate(animate)
end

-- === AUTO LEFT / RIGHT ===
_G.HenikaAutoPathPoints = {
    L1=Vector3.new(-476.48,-6.28,92.73), L2=Vector3.new(-483.12,-4.95,94.80), LFace=Vector3.new(-482.25,-4.96,92.09),
    R1=Vector3.new(-476.16,-6.52,25.62), R2=Vector3.new(-483.06,-5.03,25.48), RFace=Vector3.new(-482.06,-6.93,35.47),
}
_G.HenikaAutoPathState = {leftConn=nil,rightConn=nil,leftPhase=1,rightPhase=1}

function _G.HenikaStopAutoLeft()
    local S=_G.HenikaAutoPathState
    if S.leftConn then S.leftConn:Disconnect(); S.leftConn=nil end
    S.leftPhase=1
    local char=LP.Character
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    local hrp=char and char:FindFirstChild("HumanoidRootPart")
    if hum then hum:Move(Vector3.zero,false) end
    if hrp then hrp.AssemblyLinearVelocity=Vector3.new(0,hrp.AssemblyLinearVelocity.Y,0) end
end

function _G.HenikaStopAutoRight()
    local S=_G.HenikaAutoPathState
    if S.rightConn then S.rightConn:Disconnect(); S.rightConn=nil end
    S.rightPhase=1
    local char=LP.Character
    local hum=char and char:FindFirstChildOfClass("Humanoid")
    local hrp=char and char:FindFirstChild("HumanoidRootPart")
    if hum then hum:Move(Vector3.zero,false) end
    if hrp then hrp.AssemblyLinearVelocity=Vector3.new(0,hrp.AssemblyLinearVelocity.Y,0) end
end

function _G.HenikaSetAutoLeft(on)
    autoLeftEnabled = on
    if on then
        autoRightEnabled=false
        if _G.HenikaStopAutoRight then _G.HenikaStopAutoRight() end
        _G.HenikaStartAutoLeft()
    else
        _G.HenikaStopAutoLeft()
    end
end

function _G.HenikaSetAutoRight(on)
    autoRightEnabled = on
    if on then
        autoLeftEnabled=false
        if _G.HenikaStopAutoLeft then _G.HenikaStopAutoLeft() end
        _G.HenikaStartAutoRight()
    else
        _G.HenikaStopAutoRight()
    end
end

function _G.HenikaStartAutoLeft()
    local S=_G.HenikaAutoPathState
    if S.leftConn then S.leftConn:Disconnect() end
    S.leftPhase=1
    S.leftConn=RunService.Heartbeat:Connect(function()
        if not autoLeftEnabled then return end
        local char=LP.Character; if not char then return end
        local hrp=char:FindFirstChild("HumanoidRootPart")
        local hum=char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return end
        local st=hum:GetState()
        if hum.PlatformStand or st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown then hum:Move(Vector3.zero,false); return end
        local P=_G.HenikaAutoPathPoints
        local spd = getCurrentSpeedValue()
        if S.leftPhase==1 then
            local tgt=Vector3.new(P.L1.X,hrp.Position.Y,P.L1.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                S.leftPhase=2
                local d=P.L2-hrp.Position
                local mv=Vector3.new(d.X,0,d.Z).Unit
                hum:Move(mv,false)
                hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
                return
            end
            local d=P.L1-hrp.Position
            local mv=Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false)
            hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        elseif S.leftPhase==2 then
            local tgt=Vector3.new(P.L2.X,hrp.Position.Y,P.L2.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                hum:Move(Vector3.zero,false)
                hrp.AssemblyLinearVelocity=Vector3.zero
                autoLeftEnabled=false
                if S.leftConn then S.leftConn:Disconnect(); S.leftConn=nil end
                S.leftPhase=1
                if P.LFace and (P.LFace-hrp.Position).Magnitude>0.01 then
                    hrp.CFrame=CFrame.new(hrp.Position,Vector3.new(P.LFace.X,hrp.Position.Y,P.LFace.Z))
                end
                return
            end
            local d=P.L2-hrp.Position
            local mv=Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false)
            hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        end
    end)
end

function _G.HenikaStartAutoRight()
    local S=_G.HenikaAutoPathState
    if S.rightConn then S.rightConn:Disconnect() end
    S.rightPhase=1
    S.rightConn=RunService.Heartbeat:Connect(function()
        if not autoRightEnabled then return end
        local char=LP.Character; if not char then return end
        local hrp=char:FindFirstChild("HumanoidRootPart")
        local hum=char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return end
        local st=hum:GetState()
        if hum.PlatformStand or st==Enum.HumanoidStateType.Physics or st==Enum.HumanoidStateType.Ragdoll or st==Enum.HumanoidStateType.FallingDown then hum:Move(Vector3.zero,false); return end
        local P=_G.HenikaAutoPathPoints
        local spd = getCurrentSpeedValue()
        if S.rightPhase==1 then
            local tgt=Vector3.new(P.R1.X,hrp.Position.Y,P.R1.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                S.rightPhase=2
                local d=P.R2-hrp.Position
                local mv=Vector3.new(d.X,0,d.Z).Unit
                hum:Move(mv,false)
                hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
                return
            end
            local d=P.R1-hrp.Position
            local mv=Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false)
            hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        elseif S.rightPhase==2 then
            local tgt=Vector3.new(P.R2.X,hrp.Position.Y,P.R2.Z)
            if (tgt-hrp.Position).Magnitude<1 then
                hum:Move(Vector3.zero,false)
                hrp.AssemblyLinearVelocity=Vector3.zero
                autoRightEnabled=false
                if S.rightConn then S.rightConn:Disconnect(); S.rightConn=nil end
                S.rightPhase=1
                if P.RFace and (P.RFace-hrp.Position).Magnitude>0.01 then
                    hrp.CFrame=CFrame.new(hrp.Position,Vector3.new(P.RFace.X,hrp.Position.Y,P.RFace.Z))
                end
                return
            end
            local d=P.R2-hrp.Position
            local mv=Vector3.new(d.X,0,d.Z).Unit
            hum:Move(mv,false)
            hrp.AssemblyLinearVelocity=Vector3.new(mv.X*spd,hrp.AssemblyLinearVelocity.Y,mv.Z*spd)
        end
    end)
end

-- === BAT BOT ===
_G.HenikaCounterState = {batConn=nil, batDebounce=false}
_G.HenikaBatCounterSlapList = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}

function _G.HenikaFindBatForCounter()
    local c = LP.Character
    if not c then return nil end
    local bp = LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack")
    for _, name in ipairs(_G.HenikaBatCounterSlapList) do
        local t = c:FindFirstChild(name) or (bp and bp:FindFirstChild(name))
        if t then return t end
    end
    for _, ch in ipairs(c:GetChildren()) do
        if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end
    end
    if bp then
        for _, ch in ipairs(bp:GetChildren()) do
            if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end
        end
    end
    return nil
end

function _G.HenikaSwingBatForCounter(bat, char)
    if not bat or not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if bat.Parent ~= char then if hum then pcall(function() hum:EquipTool(bat) end) end end
    task.wait(0.05)
    local remote = bat:FindFirstChildOfClass("RemoteEvent") or bat:FindFirstChildOfClass("RemoteFunction")
    if remote and remote:IsA("RemoteEvent") then
        pcall(function() remote:FireServer() end)
        task.wait(0.15)
        pcall(function() remote:FireServer() end)
    else
        pcall(function() bat:Activate() end)
        task.wait(0.15)
        pcall(function() bat:Activate() end)
    end
end

function _G.HenikaCounterIsRagdoll(hum)
    if not hum then return false end
    local st = hum:GetState()
    return st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown or hum.PlatformStand == true
end

local function henikaBatCounterCheck()
    if not batCounterEnabled then return end
    if _G.HenikaCounterState.batDebounce then return end
    local char = LP.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    if _G.HenikaCounterIsRagdoll(hum) then
        _G.HenikaCounterState.batDebounce = true
        task.spawn(function()
            local bat = _G.HenikaFindBatForCounter()
            if bat then _G.HenikaSwingBatForCounter(bat, char) end
            task.wait(0.5)
            _G.HenikaCounterState.batDebounce = false
        end)
    end
end

function _G.HenikaStartBatCounter()
    if _G.HenikaCounterState.batConn then return end
    _G.HenikaCounterState.batDebounce = false
    _G.HenikaCounterState.batConn = RunService.Heartbeat:Connect(henikaBatCounterCheck)
end

function _G.HenikaStopBatCounter()
    if _G.HenikaCounterState.batConn then _G.HenikaCounterState.batConn:Disconnect(); _G.HenikaCounterState.batConn=nil end
    _G.HenikaCounterState.batDebounce = false
end

-- === MED COUNTER ===
_G.HenikaCounterState.medConns = {}
_G.HenikaCounterState.medDebounce = false
_G.HenikaCounterState.medLastUsed = 0
_G.HenikaMedusaCooldown = 25

function _G.HenikaFindMedusa()
    local c = LP.Character
    if not c then return nil end
    for _, t in ipairs(c:GetChildren()) do if t:IsA("Tool") and (t.Name:lower():find("medusa") or t.Name:lower():find("head") or t.Name:lower():find("stone")) then return t end end
    local bp = LP:FindFirstChild("Backpack") or LP:FindFirstChildOfClass("Backpack")
    if bp then for _, t in ipairs(bp:GetChildren()) do if t:IsA("Tool") and (t.Name:lower():find("medusa") or t.Name:lower():find("head") or t.Name:lower():find("stone")) then return t end end end
    return nil
end

function _G.HenikaUseMedusaCounter()
    if not medCounterEnabled then return end
    if _G.HenikaCounterState.medDebounce then return end
    if tick() - (_G.HenikaCounterState.medLastUsed or 0) < _G.HenikaMedusaCooldown then return end
    local c = LP.Character
    if not c then return end
    _G.HenikaCounterState.medDebounce = true
    local med = _G.HenikaFindMedusa()
    if med then
        if med.Parent ~= c then
            local hum = c:FindFirstChildOfClass("Humanoid")
            if hum then pcall(function() hum:EquipTool(med) end) end
            task.wait(0.05)
        end
        pcall(function() med:Activate() end)
        _G.HenikaCounterState.medLastUsed = tick()
    end
    _G.HenikaCounterState.medDebounce = false
end

function _G.HenikaStartMedCounter(char)
    _G.HenikaStopMedCounter()
    char = char or LP.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            local conn = part:GetPropertyChangedSignal("Anchored"):Connect(function()
                if medCounterEnabled and part.Anchored and part.Transparency == 1 then _G.HenikaUseMedusaCounter() end
            end)
            table.insert(_G.HenikaCounterState.medConns, conn)
        end
    end
    local conn2 = char.DescendantAdded:Connect(function(part)
        if part:IsA("BasePart") then
            local conn = part:GetPropertyChangedSignal("Anchored"):Connect(function()
                if medCounterEnabled and part.Anchored and part.Transparency == 1 then _G.HenikaUseMedusaCounter() end
            end)
            table.insert(_G.HenikaCounterState.medConns, conn)
        end
    end)
    table.insert(_G.HenikaCounterState.medConns, conn2)
end

function _G.HenikaStopMedCounter()
    for _, c in ipairs(_G.HenikaCounterState.medConns) do pcall(function() c:Disconnect() end) end
    _G.HenikaCounterState.medConns = {}
    _G.HenikaCounterState.medDebounce = false
end

-- === NO PLAYER COLLISION ===
_G.HenikaNoPlayerCollisionState = {running=false, connections={}}
function _G.HenikaSetOtherPlayerCollision(state)
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            for _, part in ipairs(plr.Character:GetDescendants()) do
                if part:IsA("BasePart") then pcall(function() part.CanCollide = state end) end
            end
        end
    end
end

function enableNoPlayerCollision()
    if _G.HenikaNoPlayerCollisionState.running then return end
    _G.HenikaNoPlayerCollisionEnabled = true
    _G.HenikaNoPlayerCollisionState.running = true
    for _, conn in ipairs(_G.HenikaNoPlayerCollisionState.connections) do pcall(function() conn:Disconnect() end) end
    _G.HenikaNoPlayerCollisionState.connections = {}
    _G.HenikaSetOtherPlayerCollision(false)
    local conn1 = LP.CharacterAdded:Connect(function() task.wait(0.5); if _G.HenikaNoPlayerCollisionEnabled then _G.HenikaSetOtherPlayerCollision(false) end end)
    table.insert(_G.HenikaNoPlayerCollisionState.connections, conn1)
    local conn2 = Players.PlayerAdded:Connect(function(plr)
        local c = plr.CharacterAdded:Connect(function() task.wait(0.5); if _G.HenikaNoPlayerCollisionEnabled then _G.HenikaSetOtherPlayerCollision(false) end end)
        table.insert(_G.HenikaNoPlayerCollisionState.connections, c)
    end)
    table.insert(_G.HenikaNoPlayerCollisionState.connections, conn2)
    local collisionScanElapsed = 0
    local conn3 = RunService.Heartbeat:Connect(function(dt)
        if not _G.HenikaNoPlayerCollisionEnabled then return end
        collisionScanElapsed = collisionScanElapsed + (dt or 0)
        if collisionScanElapsed < 0.25 then return end
        collisionScanElapsed = 0
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                for _, part in ipairs(plr.Character:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide == true then pcall(function() part.CanCollide = false end) end
                end
            end
        end
    end)
    table.insert(_G.HenikaNoPlayerCollisionState.connections, conn3)
end

function disableNoPlayerCollision()
    if not _G.HenikaNoPlayerCollisionState.running then
        _G.HenikaNoPlayerCollisionEnabled = false
        return
    end
    _G.HenikaNoPlayerCollisionEnabled = false
    _G.HenikaNoPlayerCollisionState.running = false
    for _, conn in ipairs(_G.HenikaNoPlayerCollisionState.connections) do pcall(function() conn:Disconnect() end) end
    _G.HenikaNoPlayerCollisionState.connections = {}
    _G.HenikaSetOtherPlayerCollision(true)
end

-- === SAFE MODE ===
function _G.HenikaSafeModeGetCountdownLabel()
    local ok, label = pcall(function()
        return LP.PlayerGui and LP.PlayerGui:FindFirstChild("DuelsMachineTopFrame") and LP.PlayerGui.DuelsMachineTopFrame:FindFirstChild("DuelsMachineTopFrame") and LP.PlayerGui.DuelsMachineTopFrame.DuelsMachineTopFrame:FindFirstChild("Timer") and LP.PlayerGui.DuelsMachineTopFrame.DuelsMachineTopFrame.Timer:FindFirstChild("Label")
    end)
    return (ok and label) or nil
end

function _G.HenikaSafeModeCountdownNumber(text)
    local t = tostring(text or ""):upper():gsub("^%s+", ""):gsub("%s+$", "")
    if t == "GO" or t == "START" or t == "READY" then return true end
    local n = tonumber(t)
    return n ~= nil and n >= 0 and n <= 10
end

function _G.HenikaSafeModeInDuelCountdown()
    local label = _G.HenikaSafeModeGetCountdownLabel()
    return label and _G.HenikaSafeModeCountdownNumber(label.Text) or false
end

function _G.HenikaSafeModeHoldingBrainrot()
    local ok, val = pcall(function() return LP:GetAttribute("Stealing") end)
    if ok and val == true then return true end
    local ok2, val2 = pcall(function() return LP:GetAttribute("AntiKick") end)
    if ok2 and val2 == true then return true end
    local char = LP.Character
    if not char then return false end
    local ok3, val3 = pcall(function() return char:GetAttribute("Stealing") end)
    if ok3 and val3 == true then return true end
    for _, name in ipairs({"Carrying", "IsCarrying", "Grabbed", "Holding", "StealHold", "HasGrab"}) do
        local v = char:FindFirstChild(name, true)
        if v then
            if v:IsA("BoolValue") and v.Value then return true end
            if v:IsA("ObjectValue") and v.Value then return true end
            if v:IsA("StringValue") and v.Value ~= "" then return true end
        end
    end
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("Model") and child:FindFirstChildWhichIsA("BasePart", true) then
            local n = child.Name:lower()
            if n:find("brainrot") or n:find("animal") or n:find("carry") or n:find("grab") or n:find("steal") or n:find("hold") then return true end
        end
    end
    return false
end

function _G.HenikaSafeModeIsLocked()
    if not antiKickEnabled then return false end
    return _G.HenikaSafeModeInDuelCountdown() or _G.HenikaSafeModeHoldingBrainrot()
end

function _G.HenikaSafeModeForceStop(reason)
    if _G.HenikaNormalAimbotOn and _G.HenikaStopNormalAimbot then _G.HenikaStopNormalAimbot() end
    if _G.HenikaAntiBypassAimbotOn and _G.HenikaStopAntiBypassAimbot then _G.HenikaStopAntiBypassAimbot(false) end
    if _G.HenikaAntiDesyncAimbotOn and _G.HenikaStopAntiDesyncAimbot then _G.HenikaStopAntiDesyncAimbot() end
    if autoLeftEnabled then _G.HenikaSetAutoLeft(false) end
    if autoRightEnabled then _G.HenikaSetAutoRight(false) end
end

function _G.HenikaSafeModeTryStart()
    if _G.HenikaSafeModeIsLocked() then _G.HenikaSafeModeForceStop(); return false end
    return true
end

_G.HenikaSafeModeMonitorStarted = false
if not _G.HenikaSafeModeMonitorStarted then
    _G.HenikaSafeModeMonitorStarted = true
    RunService.Heartbeat:Connect(function()
        if antiKickEnabled and _G.HenikaSafeModeIsLocked() then _G.HenikaSafeModeForceStop() end
    end)
end

-- === AIMBOT ===
_G.HenikaNormalAimbot = {conn=nil, target=nil, swingCooldown=false}

function _G.HenikaFindAimbotBat()
    local char = LP.Character
    if not char then return nil end
    for _, tool in ipairs(char:GetChildren()) do
        if tool:IsA("Tool") and (tool.Name:lower():find("bat") or tool.Name:lower():find("slap")) then return tool end
    end
    local bp = LP:FindFirstChild("Backpack")
    if bp then
        for _, tool in ipairs(bp:GetChildren()) do
            if tool:IsA("Tool") and (tool.Name:lower():find("bat") or tool.Name:lower():find("slap")) then return tool end
        end
    end
    return nil
end

function _G.HenikaGetClosestAimbotTarget()
    local root = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    local closest, minDist = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local tRoot = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tRoot and hum and hum.Health > 0 then
                local dist = (tRoot.Position - root.Position).Magnitude
                if dist < minDist then
                    minDist = dist
                    closest = tRoot
                end
            end
        end
    end
    return closest
end

function _G.HenikaGetNormalAimbotSpeed()
    if currentSpeedMode == "Lagger" or currentSpeedMode == "Lagger Carry" then return tonumber(LAGGER_AIMBOT_SPEED) or 40 end
    return tonumber(AIMBOT_SPEED) or 58
end

function _G.HenikaGetAntiBypassAimbotSpeed()
    if currentSpeedMode == "Lagger" or currentSpeedMode == "Lagger Carry" then return tonumber(_G.HenikaAntiBypassLaggerAimbotSpeed) or 40 end
    return tonumber(_G.HenikaAntiBypassAimbotSpeed) or 58
end

function _G.HenikaStartNormalAimbot()
    if not _G.HenikaSafeModeTryStart() then return false end
    if _G.HenikaStopAntiBypassAimbot then _G.HenikaStopAntiBypassAimbot(false) end
    _G.HenikaAntiBypassAimbotOn = false
    _G.HenikaNormalAimbotOn = true
    if _G.HenikaNormalAimbot.conn then _G.HenikaNormalAimbot.conn:Disconnect() end
    local hum0 = LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
    if hum0 then hum0.AutoRotate = false end
    _G.HenikaNormalAimbot.conn = RunService.RenderStepped:Connect(function()
        if not _G.HenikaNormalAimbotOn or selectedAimbotMode ~= "Normal" then return end
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        local bat = char:FindFirstChildOfClass("Tool") or _G.HenikaFindAimbotBat()
        if bat and bat.Parent ~= char then pcall(function() hum:EquipTool(bat) end) end
        local target = _G.HenikaGetClosestAimbotTarget()
        if not target then return end
        _G.HenikaNormalAimbot.target = target
        local targetVel = target.AssemblyLinearVelocity
        local myPos = root.Position
        local targetPos = target.Position
        local predictPos = targetPos + targetVel * 0.14 + target.CFrame.LookVector * 0.3
        local direction = predictPos - myPos
        if direction.Magnitude < 0.01 then return end
        local flatDir = Vector3.new(direction.X, 0, direction.Z)
        if flatDir.Magnitude < 0.01 then return end
        flatDir = flatDir.Unit
        local chaseSpeed = _G.HenikaGetNormalAimbotSpeed()
        local desiredHeight = targetPos.Y + 3.7
        local yVel = (desiredHeight - myPos.Y) * 19.5 + targetVel.Y * 0.8
        if hum.FloorMaterial ~= Enum.Material.Air then yVel = math.max(yVel, 13) end
        yVel = math.clamp(yVel, -70, 110)
        local desiredVel = Vector3.new(flatDir.X * chaseSpeed, yVel, flatDir.Z * chaseSpeed)
        root.AssemblyLinearVelocity = root.AssemblyLinearVelocity:Lerp(desiredVel, 0.8)
        local speed3 = targetVel.Magnitude
        local predictTime = math.clamp(speed3 / 150, 0.05, 0.2)
        local predictedPos = targetPos + targetVel * predictTime
        local toPredict = predictedPos - myPos
        if toPredict.Magnitude > 0.1 then
            local goalCF = CFrame.lookAt(myPos, predictedPos)
            local diffCF = root.CFrame:Inverse() * goalCF
            local rx, ry, rz = diffCF:ToEulerAnglesXYZ()
            rx = math.clamp(rx, -2.5, 2.5); ry = math.clamp(ry, -2.5, 2.5); rz = math.clamp(rz, -2.5, 2.5)
            root.AssemblyAngularVelocity = root.CFrame:VectorToWorldSpace(Vector3.new(rx * 42, ry * 42, rz * 42))
        end
        if autoSwingEnabled and bat and not _G.HenikaNormalAimbot.swingCooldown then
            _G.HenikaNormalAimbot.swingCooldown = true
            pcall(function() bat:Activate() end)
            task.delay(0.08, function() if _G.HenikaNormalAimbot then _G.HenikaNormalAimbot.swingCooldown = false end end)
        end
    end)
    if _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
    return true
end

function _G.HenikaStopNormalAimbot()
    _G.HenikaNormalAimbotOn = false
    if _G.HenikaNormalAimbot and _G.HenikaNormalAimbot.conn then _G.HenikaNormalAimbot.conn:Disconnect() end
    if _G.HenikaNormalAimbot then _G.HenikaNormalAimbot.target = nil; _G.HenikaNormalAimbot.swingCooldown = false end
    local c = LP.Character
    local root = c and c:FindFirstChild("HumanoidRootPart")
    if root then root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero end
    local hum2 = c and c:FindFirstChildOfClass("Humanoid")
    if hum2 then hum2.AutoRotate = true end
    if _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
end

_G.HenikaAntiBypassAimbot = {conn=nil, swingCooldown=false, prevAutoRotate=nil}
_G.HenikaAntiBypassSlapList = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}

function _G.HenikaAntiBypassFindBat()
    local char = LP.Character
    if not char then return nil end
    for _, name in ipairs(_G.HenikaAntiBypassSlapList) do
        local t = char:FindFirstChild(name)
        if t and t:IsA("Tool") then return t end
    end
    local bp = LP:FindFirstChildOfClass("Backpack")
    if bp then
        for _, name in ipairs(_G.HenikaAntiBypassSlapList) do
            local t = bp:FindFirstChild(name)
            if t and t:IsA("Tool") then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then pcall(function() hum:EquipTool(t) end) end
                return t
            end
        end
    end
    for _, ch in ipairs(char:GetChildren()) do if ch:IsA("Tool") and (ch.Name:lower():find("bat") or ch.Name:lower():find("slap")) then return ch end end
    return nil
end

function _G.HenikaAntiBypassTrySwing()
    if _G.HenikaAntiBypassAimbot.swingCooldown then return end
    _G.HenikaAntiBypassAimbot.swingCooldown = true
    pcall(function()
        local char = LP.Character
        if not char then return end
        local bat = _G.HenikaAntiBypassFindBat()
        if bat then
            if bat.Parent ~= char then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then pcall(function() hum:EquipTool(bat) end) end
            end
            pcall(function() bat:Activate() end)
        end
    end)
    task.delay(0.35, function() if _G.HenikaAntiBypassAimbot then _G.HenikaAntiBypassAimbot.swingCooldown = false end end)
end

function _G.HenikaAntiBypassGetClosest()
    local root = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
    if not root then return nil, math.huge end
    local closest, minDist = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP and plr.Character then
            local tRoot = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")
            if tRoot and hum and hum.Health > 0 then
                local dist = (tRoot.Position - root.Position).Magnitude
                if dist < minDist then
                    minDist = dist
                    closest = tRoot
                end
            end
        end
    end
    return closest, minDist
end

function _G.HenikaStartAntiBypassAimbot()
    if not _G.HenikaSafeModeTryStart() then return false end
    if _G.HenikaStopNormalAimbot then _G.HenikaStopNormalAimbot() end
    _G.HenikaAntiBypassAimbotOn = true
    selectedAimbotMode = "Anti Bypass"
    if _G.HenikaAntiBypassAimbot.conn then _G.HenikaAntiBypassAimbot.conn:Disconnect() end
    local hum0 = LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
    if hum0 then
        if _G.HenikaAntiBypassAimbot.prevAutoRotate == nil then _G.HenikaAntiBypassAimbot.prevAutoRotate = hum0.AutoRotate end
        hum0.AutoRotate = false
    end
    _G.HenikaAntiBypassAimbot.conn = RunService.RenderStepped:Connect(function()
        if not _G.HenikaAntiBypassAimbotOn or selectedAimbotMode ~= "Anti Bypass" then return end
        local char = LP.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        if not char:FindFirstChildOfClass("Tool") then
            local bat = _G.HenikaAntiBypassFindBat()
            if bat then pcall(function() hum:EquipTool(bat) end) end
        end
        local target, targetDist = _G.HenikaAntiBypassGetClosest()
        if not target then return end
        local myPos = root.Position
        local targetPos = target.Position
        local direction = targetPos - myPos
        local flatDir = Vector3.new(direction.X, 0, direction.Z)
        if flatDir.Magnitude > 0 then flatDir = flatDir.Unit else flatDir = Vector3.zero end
        local chaseSpeed = _G.HenikaGetAntiBypassAimbotSpeed()
        local desiredHeight = targetPos.Y + 3.7
        local yVel = (desiredHeight - myPos.Y) * 19.5
        if hum.FloorMaterial ~= Enum.Material.Air then yVel = math.max(yVel, 13) end
        yVel = math.clamp(yVel, -70, 110)
        local desiredVel = Vector3.new(flatDir.X * chaseSpeed, yVel, flatDir.Z * chaseSpeed)
        root.AssemblyLinearVelocity = root.AssemblyLinearVelocity:Lerp(desiredVel, 0.8)
        local toTarget = targetPos - myPos
        if toTarget.Magnitude > 0.1 then
            local goalCF = CFrame.lookAt(myPos, targetPos)
            local diffCF = root.CFrame:Inverse() * goalCF
            local rx, ry, rz = diffCF:ToEulerAnglesXYZ()
            rx = math.clamp(rx, -2.5, 2.5); ry = math.clamp(ry, -2.5, 2.5); rz = math.clamp(rz, -2.5, 2.5)
            root.AssemblyAngularVelocity = root.CFrame:VectorToWorldSpace(Vector3.new(rx * 42, ry * 42, rz * 42))
        end
        if autoSwingEnabled and targetDist <= 8 then _G.HenikaAntiBypassTrySwing() end
    end)
    if _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
    return true
end

function _G.HenikaStopAntiBypassAimbot(keepVisual)
    _G.HenikaAntiBypassAimbotOn = false
    if _G.HenikaAntiBypassAimbot and _G.HenikaAntiBypassAimbot.conn then _G.HenikaAntiBypassAimbot.conn:Disconnect() end
    if _G.HenikaAntiBypassAimbot then _G.HenikaAntiBypassAimbot.swingCooldown = false end
    local c = LP.Character
    local root = c and c:FindFirstChild("HumanoidRootPart")
    if root then root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero end
    local hum = c and c:FindFirstChildOfClass("Humanoid")
    if hum then
        hum.AutoRotate = (_G.HenikaAntiBypassAimbot.prevAutoRotate == nil) and true or _G.HenikaAntiBypassAimbot.prevAutoRotate
        hum.PlatformStand = false
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    if _G.HenikaAntiBypassAimbot then _G.HenikaAntiBypassAimbot.prevAutoRotate = nil end
    if keepVisual ~= false and _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
end

function _G.HenikaToggleAimbotMode()
    if selectedAimbotMode == "Normal" then
        selectedAimbotMode = "Anti Bypass"
    else
        selectedAimbotMode = "Normal"
    end
    if _G.HenikaNormalAimbotOn or _G.HenikaAntiBypassAimbotOn then
        _G.HenikaToggleSelectedAimbot()
        _G.HenikaToggleSelectedAimbot()
    end
    if _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
end

function _G.HenikaToggleSelectedAimbot()
    if selectedAimbotMode == "Anti Bypass" then
        if _G.HenikaAntiBypassAimbotOn then
            _G.HenikaStopAntiBypassAimbot()
        else
            _G.HenikaStartAntiBypassAimbot()
        end
    else
        if _G.HenikaNormalAimbotOn then
            _G.HenikaStopNormalAimbot()
        else
            _G.HenikaStartNormalAimbot()
        end
    end
    if _G.HenikaRefreshAimbotVisual then _G.HenikaRefreshAimbotVisual() end
end

function _G.HenikaRefreshAimbotVisual()
    if _G.HenikaAimbotSetVisual then
        local on = false
        if selectedAimbotMode == "Anti Bypass" then on = _G.HenikaAntiBypassAimbotOn == true else on = _G.HenikaNormalAimbotOn == true end
        _G.HenikaAimbotSetVisual(on)
    end
    if _G.HenikaAimbotModeLabel then _G.HenikaAimbotModeLabel.Text = "Mode: " .. selectedAimbotMode end
end

-- === ANTI-DESYNC AIMBOT ===
_G.HenikaAntiDesync = {conn=nil, hittingCooldown=false, h=nil, hrp=nil}
function _G.HenikaAntiDesyncGetBat()
    local char = LP.Character
    if not char then return nil end
    local tool = char:FindFirstChild("Bat")
    if tool then return tool end
    local bp2 = LP:FindFirstChild("Backpack")
    if bp2 then
        tool = bp2:FindFirstChild("Bat")
        if tool then tool.Parent = char; return tool end
    end
    return nil
end

function _G.HenikaAntiDesyncTrySwing()
    if not _G.HenikaAntiDesync or _G.HenikaAntiDesync.hittingCooldown then return end
    _G.HenikaAntiDesync.hittingCooldown = true
    pcall(function()
        local bat = _G.HenikaAntiDesyncGetBat()
        if bat then
            bat:Activate()
            local ev = bat:FindFirstChildWhichIsA("RemoteEvent")
            if ev then ev:FireServer() end
        end
    end)
    task.delay(0.08, function() if _G.HenikaAntiDesync then _G.HenikaAntiDesync.hittingCooldown = false end end)
end

function _G.HenikaAntiDesyncGetClosestPlayer()
    local hrp = _G.HenikaAntiDesync and _G.HenikaAntiDesync.hrp
    if not hrp then return nil, math.huge end
    local cp, cd = nil, math.huge
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character then
            local tr = p.Character:FindFirstChild("HumanoidRootPart")
            if tr then
                local d = (hrp.Position - tr.Position).Magnitude
                if d < cd then cd = d; cp = p end
            end
        end
    end
    return cp, cd
end

function _G.HenikaAntiDesyncSetupChar(char)
    task.wait(0.1)
    if not _G.HenikaAntiDesync then return end
    _G.HenikaAntiDesync.h = char and char:WaitForChild("Humanoid", 5) or nil
    _G.HenikaAntiDesync.hrp = char and char:WaitForChild("HumanoidRootPart", 5) or nil
end

LP.CharacterAdded:Connect(function(char) pcall(function() _G.HenikaAntiDesyncSetupChar(char) end) end)
if LP.Character then task.spawn(function() pcall(function() _G.HenikaAntiDesyncSetupChar(LP.Character) end) end) end

function _G.HenikaStartAntiDesyncAimbot()
    if not _G.HenikaSafeModeTryStart() then return false end
    if _G.HenikaStopNormalAimbot then _G.HenikaStopNormalAimbot() end
    if _G.HenikaStopAntiBypassAimbot then _G.HenikaStopAntiBypassAimbot(false) end
    _G.HenikaAntiDesyncAimbotOn = true
    if _G.HenikaAntiDesync.conn then _G.HenikaAntiDesync.conn:Disconnect() end
    if LP.Character then pcall(function() _G.HenikaAntiDesyncSetupChar(LP.Character) end) end
    _G.HenikaAntiDesync.conn = RunService.Heartbeat:Connect(function()
        if not (_G.HenikaAntiDesyncAimbotOn and _G.HenikaAntiDesync.h and _G.HenikaAntiDesync.hrp) then return end
        local target, dist = _G.HenikaAntiDesyncGetClosestPlayer()
        if target and target.Character then
            local tr = target.Character:FindFirstChild("HumanoidRootPart")
            if tr then
                if sethiddenproperty then pcall(function() sethiddenproperty(_G.HenikaAntiDesync.hrp, "PhysicsRepRootPart", tr) end) end
                local targetPos = tr.Position + Vector3.new(0, 0.9, 0)
                if (_G.HenikaAntiDesync.hrp.Position - targetPos).Magnitude > 8 then _G.HenikaAntiDesync.hrp.CFrame = CFrame.new(targetPos) end
                local cam = workspace.CurrentCamera
                if cam then cam.CFrame = CFrame.new(cam.CFrame.Position, tr.Position) end
                if antiDesyncAutoSwingEnabled or autoSwingEnabled then _G.HenikaAntiDesyncTrySwing() end
            end
        end
    end)
    if _G.HenikaAntiDesyncSetVisual then _G.HenikaAntiDesyncSetVisual(true) end
    return true
end

function _G.HenikaStopAntiDesyncAimbot()
    _G.HenikaAntiDesyncAimbotOn = false
    if _G.HenikaAntiDesync and _G.HenikaAntiDesync.conn then _G.HenikaAntiDesync.conn:Disconnect() end
    if _G.HenikaAntiDesync then _G.HenikaAntiDesync.hittingCooldown = false end
    if _G.HenikaAntiDesyncSetVisual then _G.HenikaAntiDesyncSetVisual(false) end
end

function _G.HenikaToggleAntiDesyncAimbot()
    if _G.HenikaAntiDesyncAimbotOn then _G.HenikaStopAntiDesyncAimbot() else _G.HenikaStartAntiDesyncAimbot() end
end

-- === MIRROR TP DOWN ===
local MIRROR_TP_DROP_THRESHOLD = 3
local mirrorTPPreviousY = {}
local mirrorTPLastTeleport = 0

local function mirrorTPAimbotActive()
    return (_G.HenikaNormalAimbotOn == true) or (_G.HenikaAntiBypassAimbotOn == true) or (_G.HenikaAntiDesyncAimbotOn == true)
end

local function mirrorTPTeleportDown()
    local character = LP.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid or humanoid.Health <= 0 then return end
    local now = tick()
    if now - mirrorTPLastTeleport < 0.08 then return end
    mirrorTPLastTeleport = now
    local _, yaw = root.CFrame:ToEulerAnglesYXZ()
    root.CFrame = CFrame.new(root.Position.X, -7.00, root.Position.Z) * CFrame.Angles(0, yaw, 0)
    root.Velocity = Vector3.zero
    pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
end

RunService.Heartbeat:Connect(function()
    if not mirrorTPDownEnabled or not mirrorTPAimbotActive() then
        for k in pairs(mirrorTPPreviousY) do mirrorTPPreviousY[k] = nil end
        return
    end
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LP and player.Character then
            local root = player.Character:FindFirstChild("HumanoidRootPart")
            if root then
                local currentY = root.Position.Y
                local previousY = mirrorTPPreviousY[player.UserId]
                if previousY and previousY - currentY >= MIRROR_TP_DROP_THRESHOLD then
                    pcall(mirrorTPTeleportDown)
                    for k in pairs(mirrorTPPreviousY) do mirrorTPPreviousY[k] = nil end
                    return
                end
                mirrorTPPreviousY[player.UserId] = currentY
            end
        end
    end
end)

function _G.HenikaSetMirrorTPDown(enabled)
    mirrorTPDownEnabled = enabled == true
    if not mirrorTPDownEnabled then for k in pairs(mirrorTPPreviousY) do mirrorTPPreviousY[k] = nil end end
end

-- === SPEED MODE (CORRIGÉ) ===
local function setSpeedMode(mode)
    if mode ~= "Normal" and mode ~= "Carry" and mode ~= "Lagger" and mode ~= "Lagger Carry" then mode = "Normal" end
    currentSpeedMode = mode
    if refreshSpeedModeRows then refreshSpeedModeRows() end
    applySpeedToPlayer()
end

-- Trois fonctions distinctes pour les trois boutons
local function toggleLaggerNormal()
    if currentSpeedMode == "Lagger" then
        setSpeedMode("Normal")
    else
        setSpeedMode("Lagger")
    end
end

local function toggleLaggerCarry()
    if currentSpeedMode == "Lagger Carry" then
        setSpeedMode("Normal")
    else
        setSpeedMode("Lagger Carry")
    end
end

local function toggleCarrySpeed()
    if currentSpeedMode == "Carry" then
        setSpeedMode("Normal")
    else
        setSpeedMode("Carry")
    end
end

-- === CONSTRUCTION DE L'INTERFACE ===
print("Henika Hub : construction de l'interface...")

local COLORS = {
    bg = Color3.fromRGB(0,0,0),
    row = Color3.fromRGB(6,6,9),
    stroke = Color3.fromRGB(90,90,105),
    strokeSoft = Color3.fromRGB(60,60,72),
    white = Color3.fromRGB(255,255,255),
    toggleBg = Color3.fromRGB(18,18,26),
    knob = Color3.fromRGB(238,238,245),
}

local function corner(p, r) local c=Instance.new("UICorner"); c.CornerRadius=UDim.new(0,r or 8); c.Parent=p; return c end
local function stroke(p, c, t, tr) local s=Instance.new("UIStroke"); s.ApplyStrokeMode=Enum.ApplyStrokeMode.Border; s.Color=c or COLORS.stroke; s.Thickness=t or 1; s.Transparency=tr or 0.35; s.Parent=p; return s end

local function makeDraggable(frame)
    local dragging, dragStart, startPos, dragInput = false
    frame.InputBegan:Connect(function(input)
        if _G.HenikaGuiLocked then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    frame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if _G.HenikaGuiLocked then return end
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + delta.X,
                startPos.Y.Scale,
                startPos.Y.Offset + delta.Y
            )
        end
    end)
end

local function makeIndividualDraggable(btn, key)
    local dragging, dragStart, startPos, dragInput = false
    btn.InputBegan:Connect(function(input)
        if mobileButtonsLocked then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = btn.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    btn.InputChanged:Connect(function(input)
        if mobileButtonsLocked then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if mobileButtonsLocked then return end
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            local newPos = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + delta.X,
                startPos.Y.Scale,
                startPos.Y.Offset + delta.Y
            )
            btn.Position = newPos
            _G.HenikaMobileButtonPositions[key] = udim2ToTable(newPos)
        end
    end)
end

local Gui = Instance.new("ScreenGui")
Gui.Name = "HenikaHub"
Gui.ResetOnSpawn = false
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.Parent = PlayerGui

-- === MAIN FRAME ===
local Main = Instance.new("Frame")
Main.Name = "Main"
Main.AnchorPoint = Vector2.new(0, 0.5)
Main.Size = UDim2.new(0, 356, 0, 536)
Main.Position = UDim2.new(0, 20, 0.5, 0)
Main.BackgroundColor3 = COLORS.bg
Main.BorderSizePixel = 0
Main.Active = true
Main.ClipsDescendants = false
Main.Parent = Gui
corner(Main, 14)
stroke(Main, COLORS.stroke, 1.1, 0.35)
makeDraggable(Main)

-- === IMAGE DE FOND (AVEC LES 4 IDS) ===
local BackgroundImage = Instance.new("ImageLabel")
BackgroundImage.Name = "BackgroundImage"
BackgroundImage.Size = UDim2.new(1, 0, 1, 0)
BackgroundImage.Position = UDim2.new(0, 0, 0, 0)
BackgroundImage.BackgroundTransparency = 1
BackgroundImage.Image = "rbxassetid://" .. BackgroundIDs[currentBackgroundIndex]
BackgroundImage.ScaleType = Enum.ScaleType.Fit
BackgroundImage.ZIndex = 0
BackgroundImage.Parent = Main

local function cycleBackground()
    currentBackgroundIndex = currentBackgroundIndex % #BackgroundIDs + 1
    BackgroundImage.Image = "rbxassetid://" .. BackgroundIDs[currentBackgroundIndex]
    saveSettings()
    print("Background changé : " .. BackgroundIDs[currentBackgroundIndex])
end

-- === AJOUT DES 4 IMAGES D'INTERFACE (décoratives) ===
local iconIds = {
    "rbxassetid://6023428186",
    "rbxassetid://6023428186",
    "rbxassetid://6023428186",
    "rbxassetid://6023428186"
}
for i = 1, 4 do
    local icon = Instance.new("ImageLabel")
    icon.Name = "Icon" .. i
    icon.BackgroundColor3 = Color3.fromRGB(20,20,30)
    icon.BackgroundTransparency = 0.4
    icon.BorderSizePixel = 0
    icon.Image = iconIds[i]
    icon.ScaleType = Enum.ScaleType.Fit
    icon.Size = UDim2.new(0, 24, 0, 24)
    icon.Position = UDim2.new(0, 18 + (i-1)*32, 0, 72)
    icon.ZIndex = 6
    icon.Parent = Main
    corner(icon, 6)
    stroke(icon, COLORS.strokeSoft, 1, 0.3)
end

-- Message de sauvegarde
local SaveMessage = Instance.new("TextLabel")
SaveMessage.Name = "SaveMessage"
SaveMessage.BackgroundColor3 = Color3.fromRGB(0,0,0)
SaveMessage.BackgroundTransparency = 0.6
SaveMessage.Text = ""
SaveMessage.TextColor3 = Color3.fromRGB(100,255,100)
SaveMessage.TextSize = 14
SaveMessage.Font = Enum.Font.GothamSemibold
SaveMessage.Size = UDim2.new(0, 120, 0, 30)
SaveMessage.Position = UDim2.new(0.5, -60, 1, -50)
SaveMessage.Visible = false
SaveMessage.ZIndex = 10
SaveMessage.Parent = Main
corner(SaveMessage, 8)
stroke(SaveMessage, Color3.fromRGB(100,255,100), 1, 0.5)

-- === MINI FRAME ===
local MiniFrame = Instance.new("Frame")
MiniFrame.Name = "MiniFrame"
MiniFrame.AnchorPoint = Vector2.new(0, 0)
MiniFrame.Size = UDim2.new(0, 78, 0, 28)
MiniFrame.Position = UDim2.new(0, 132, 0, 112)
MiniFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
MiniFrame.BackgroundTransparency = 0
MiniFrame.BorderSizePixel = 0
MiniFrame.Visible = false
MiniFrame.Active = true
MiniFrame.ZIndex = 20
MiniFrame.Parent = Gui
corner(MiniFrame, 8)
stroke(MiniFrame, Color3.fromRGB(120,120,130), 1, 0.22)

local MiniButton = Instance.new("TextButton")
MiniButton.Name = "MiniButton"
MiniButton.Size = UDim2.new(1,0,1,0)
MiniButton.BackgroundTransparency = 1
MiniButton.Text = "H"
MiniButton.TextColor3 = Color3.fromRGB(255,255,255)
MiniButton.TextSize = 20
MiniButton.Font = Enum.Font.GothamBlack
MiniButton.AutoButtonColor = false
MiniButton.ZIndex = 21
MiniButton.Parent = MiniFrame

do
    local miniDragging, miniDragStart, miniStartPos, miniMoved, miniHeldInput = false
    local DRAG_DEADZONE = 6
    MiniButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            miniDragging = true
            miniMoved = false
            miniHeldInput = input
            miniDragStart = input.Position
            miniStartPos = MiniFrame.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if not miniDragging then return end
        if input.UserInputType ~= Enum.UserInputType.MouseMovement and input.UserInputType ~= Enum.UserInputType.Touch then return end
        if not miniDragStart or not miniStartPos then return end
        local delta = input.Position - miniDragStart
        if math.abs(delta.X) > DRAG_DEADZONE or math.abs(delta.Y) > DRAG_DEADZONE then miniMoved = true end
        MiniFrame.Position = UDim2.new(
            miniStartPos.X.Scale,
            miniStartPos.X.Offset + delta.X,
            miniStartPos.Y.Scale,
            miniStartPos.Y.Offset + delta.Y
        )
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input ~= miniHeldInput then return end
        local wasDrag = miniMoved
        miniDragging = false
        miniHeldInput = nil
        miniDragStart = nil
        miniStartPos = nil
        if wasDrag then return end
        Main.Visible = true
        MiniFrame.Visible = false
    end)
end

-- === STEAL BAR ===
local StealBarFrame = Instance.new("Frame")
StealBarFrame.Name = "StealBarFrame"
StealBarFrame.Size = UDim2.new(0, 150, 0, 30)
StealBarFrame.Position = UDim2.new(0, 10, 1, -40)
StealBarFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
StealBarFrame.BackgroundTransparency = 0.4
StealBarFrame.BorderSizePixel = 0
StealBarFrame.Parent = Gui
corner(StealBarFrame, 6)
stroke(StealBarFrame, COLORS.stroke, 1, 0.3)
makeIndividualDraggable(StealBarFrame, "stealbar")

local StealLabel = Instance.new("TextLabel")
StealLabel.Name = "StealLabel"
StealLabel.Size = UDim2.new(1,0,1,0)
StealLabel.BackgroundTransparency = 1
StealLabel.Text = "STEAL 0%"
StealLabel.TextColor3 = COLORS.white
StealLabel.TextSize = 14
StealLabel.Font = Enum.Font.GothamSemibold
StealLabel.TextXAlignment = Enum.TextXAlignment.Center
StealLabel.Parent = StealBarFrame

local StealProgress = Instance.new("Frame")
StealProgress.Name = "Progress"
StealProgress.Size = UDim2.new(0,0,1,0)
StealProgress.BackgroundColor3 = Color3.fromRGB(100,200,255)
StealProgress.BorderSizePixel = 0
StealProgress.Parent = StealBarFrame
corner(StealProgress, 6)

_G.StealBar = {
    SetState = function(state) if state=="STEALING" then StealLabel.Text = "STEALING..." else StealLabel.Text="STEAL 0%" end end,
    SetProgress = function(p) p=math.clamp(p,0,1); StealProgress.Size=UDim2.new(p,0,1,0); StealLabel.Text="STEAL "..math.floor(p*100).."%" end,
    Reset = function() StealProgress.Size=UDim2.new(0,0,1,0); StealLabel.Text="STEAL 0%" end
}

-- === BOUTONS MOBILES (corrigés) ===
local mobileButtons = {
    {text="INSTA RESET", key="instareset", callback=function() _G.HenikaCursedInstaReset() end},
    {text="DROP BR", key="dropbr", callback=function() runDropBrainrot() end},
    {text="AUTO LEFT", key="autoleft", callback=function() _G.HenikaSetAutoLeft(not autoLeftEnabled) end},
    {text="AUTO RIGHT", key="autoright", callback=function() _G.HenikaSetAutoRight(not autoRightEnabled) end},
    {text="BAT BOT", key="batbot", callback=function() batCounterEnabled=not batCounterEnabled; if batCounterEnabled then _G.HenikaStartBatCounter() else _G.HenikaStopBatCounter() end end},
    {text="ANTI DESYNC", key="antidesync", callback=function() _G.HenikaToggleAntiDesyncAimbot() end},
    {text="TP DOWN", key="tpdown", callback=function() runTPFloor() end},
    -- Trois boutons speed corrigés
    {text="LAGGER NORMAL", key="laggernormal", callback=function() toggleLaggerNormal(); refreshSpeedModeRows() end},
    {text="LAGGER CARRY", key="laggercarry", callback=function() toggleLaggerCarry(); refreshSpeedModeRows() end},
    {text="CARRY SPEED", key="carryspeed", callback=function() toggleCarrySpeed(); refreshSpeedModeRows() end},
}

local defaultPositions = {
    instareset = UDim2.new(0.05,0,0.1,0),
    dropbr = UDim2.new(0.20,0,0.1,0),
    autoleft = UDim2.new(0.35,0,0.1,0),
    autoright = UDim2.new(0.50,0,0.1,0),
    batbot = UDim2.new(0.65,0,0.1,0),
    antidesync = UDim2.new(0.80,0,0.1,0),
    tpdown = UDim2.new(0.05,0,0.25,0),
    laggernormal = UDim2.new(0.20,0,0.25,0),
    laggercarry = UDim2.new(0.35,0,0.25,0),
    carryspeed = UDim2.new(0.50,0,0.25,0),
}

function updateMobileButtons()
    for _, data in ipairs(mobileButtons) do
        local btn = Gui:FindFirstChild(data.key)
        if btn then
            local isActive = false
            if data.key == "autoleft" then isActive = autoLeftEnabled
            elseif data.key == "autoright" then isActive = autoRightEnabled
            elseif data.key == "batbot" then isActive = batCounterEnabled
            elseif data.key == "antidesync" then isActive = _G.HenikaAntiDesyncAimbotOn
            elseif data.key == "laggernormal" then isActive = (currentSpeedMode == "Lagger")
            elseif data.key == "laggercarry" then isActive = (currentSpeedMode == "Lagger Carry")
            elseif data.key == "carryspeed" then isActive = (currentSpeedMode == "Carry")
            end

            if isActive then
                btn.BackgroundColor3 = Color3.fromRGB(255,255,255)
                btn.BackgroundTransparency = 0.1
                btn.TextColor3 = Color3.fromRGB(0,0,0)
            else
                btn.BackgroundColor3 = Color3.fromRGB(20,20,30)
                btn.BackgroundTransparency = 0.2
                btn.TextColor3 = COLORS.white
            end
        end
    end
end

local function createMobileButton(data)
    local btn = Instance.new("TextButton")
    btn.Name = data.key
    btn.Text = data.text
    btn.TextColor3 = COLORS.white
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamSemibold
    btn.BackgroundColor3 = Color3.fromRGB(20,20,30)
    btn.BackgroundTransparency = 0.2
    btn.AutoButtonColor = false
    btn.ZIndex = 16
    local scale = _G.HenikaMobileButtonScale or 1.0
    btn.Size = UDim2.new(0, 90 * scale, 0, 30 * scale)
    local pos = _G.HenikaMobileButtonPositions[data.key]
    if pos then btn.Position = tableToUDim2(pos, defaultPositions[data.key] or UDim2.new(0,0,0,0))
    else btn.Position = defaultPositions[data.key] or UDim2.new(0,0,0,0) end
    btn.Parent = Gui
    corner(btn, 0)
    stroke(btn, COLORS.strokeSoft, 1, 0.3)
    btn.MouseButton1Click:Connect(function()
        data.callback()
        updateMobileButtons()
    end)
    makeIndividualDraggable(btn, data.key)
    return btn
end

for _, data in ipairs(mobileButtons) do
    createMobileButton(data)
end

-- === HEADER ===
local LogoIcon = Instance.new("ImageLabel")
LogoIcon.Name = "LogoIcon"
LogoIcon.BackgroundColor3 = Color3.fromRGB(7,7,10)
LogoIcon.BackgroundTransparency = 0.12
LogoIcon.BorderSizePixel = 0
LogoIcon.Image = "rbxassetid://84453255265251"
LogoIcon.ScaleType = Enum.ScaleType.Fit
LogoIcon.Size = UDim2.new(0, 58, 0, 58)
LogoIcon.Position = UDim2.new(0, 16, 0, 17)
LogoIcon.ZIndex = 6
LogoIcon.Parent = Main
corner(LogoIcon, 12)
stroke(LogoIcon, COLORS.strokeSoft, 1, 0.35)

local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.BackgroundTransparency = 1
Title.Size = UDim2.new(1, -118, 0, 30)
Title.Position = UDim2.new(0, 86, 0, 24)
Title.Text = "HENIKA HUB"
Title.TextColor3 = COLORS.white
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 27
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 6
Title.Parent = Main

local Discord = Instance.new("TextLabel")
Discord.Name = "Discord"
Discord.BackgroundTransparency = 1
Discord.Size = UDim2.new(1, -118, 0, 18)
Discord.Position = UDim2.new(0, 87, 0, 55)
Discord.Text = "henika hub"
Discord.TextColor3 = Color3.fromRGB(235,235,245)
Discord.Font = Enum.Font.GothamSemibold
Discord.TextSize = 14
Discord.TextXAlignment = Enum.TextXAlignment.Left
Discord.ZIndex = 6
Discord.Parent = Main

local HeaderDivider = Instance.new("Frame")
HeaderDivider.Name = "HeaderDivider"
HeaderDivider.BackgroundColor3 = Color3.fromRGB(70,70,82)
HeaderDivider.BackgroundTransparency = 0.45
HeaderDivider.BorderSizePixel = 0
HeaderDivider.Size = UDim2.new(1, -34, 0, 1)
HeaderDivider.Position = UDim2.new(0, 17, 0, 96)
HeaderDivider.ZIndex = 6
HeaderDivider.Parent = Main

local Close = Instance.new("TextButton")
Close.Name = "Close"
Close.BackgroundColor3 = Color3.fromRGB(0,0,0)
Close.BackgroundTransparency = 0.28
Close.Text = "-"
Close.TextColor3 = COLORS.white
Close.TextSize = 22
Close.Font = Enum.Font.GothamSemibold
Close.Size = UDim2.new(0, 32, 0, 28)
Close.Position = UDim2.new(1, -42, 0, 14)
Close.AutoButtonColor = false
Close.ZIndex = 5
Close.Parent = Main
corner(Close, 8)
stroke(Close, COLORS.stroke, 1, 0.35)
Close.MouseButton1Click:Connect(function() Main.Visible=false; MiniFrame.Visible=true end)

local LockBtn = Instance.new("TextButton")
LockBtn.Name = "LockGUI"
LockBtn.BackgroundColor3 = Color3.fromRGB(0,0,0)
LockBtn.BackgroundTransparency = 0.28
LockBtn.TextColor3 = COLORS.white
LockBtn.TextSize = 8
LockBtn.Font = Enum.Font.GothamBlack
LockBtn.Size = UDim2.new(0, 32, 0, 28)
LockBtn.Position = UDim2.new(1, -78, 0, 14)
LockBtn.AutoButtonColor = false
LockBtn.ZIndex = 5
LockBtn.Parent = Main
corner(LockBtn, 8)
stroke(LockBtn, COLORS.stroke, 1, 0.35)

function HenikaUpdateGuiLockVisual()
    LockBtn.Text = _G.HenikaGuiLocked and "UNLOCK" or "LOCK"
    LockBtn.BackgroundTransparency = _G.HenikaGuiLocked and 0.08 or 0.28
    local st = LockBtn:FindFirstChildOfClass("UIStroke")
    if st then st.Transparency = _G.HenikaGuiLocked and 0.08 or 0.35; st.Color = _G.HenikaGuiLocked and Color3.fromRGB(255,255,255) or COLORS.stroke end
end
HenikaUpdateGuiLockVisual()
LockBtn.Activated:Connect(function() _G.HenikaGuiLocked = not _G.HenikaGuiLocked; HenikaUpdateGuiLockVisual() end)

-- === CONTENT ===
local Content = Instance.new("Frame")
Content.Name = "Content"
Content.BackgroundTransparency = 1
Content.Position = UDim2.new(0, 13, 0, 145)
Content.Size = UDim2.new(1, -26, 1, -157)
Content.ZIndex = 3
Content.Parent = Main

-- === TABS ===
local Tabs = Instance.new("Frame")
Tabs.Name = "Tabs"
Tabs.BackgroundTransparency = 1
Tabs.Position = UDim2.new(0, 12, 0, 103)
Tabs.Size = UDim2.new(1, -24, 0, 34)
Tabs.ZIndex = 3
Tabs.Parent = Main

local TabLayout = Instance.new("UIListLayout")
TabLayout.FillDirection = Enum.FillDirection.Horizontal
TabLayout.Padding = UDim.new(0, 5)
TabLayout.SortOrder = Enum.SortOrder.LayoutOrder
TabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
TabLayout.Parent = Tabs

local pages = {}
local tabButtons = {}
local tabNames = {"MOVEMENT", "COMBAT", "KEYBINDS", "VISUALS", "SETTINGS"}
local activeTab = "MOVEMENT"

local function addPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 0
    page.ScrollBarImageTransparency = 1
    page.CanvasSize = UDim2.new(0,0,0,0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Size = UDim2.new(1,0,1,0)
    page.ZIndex = 3
    page.Visible = false
    page.Parent = Content
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 7)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = page
    pages[name] = page
    return page
end

for _, name in ipairs(tabNames) do
    addPage(name)
    local btn = Instance.new("TextButton")
    btn.Name = name
    btn.Size = UDim2.new(0, 62, 0, 34)
    btn.BackgroundColor3 = Color3.fromRGB(5,5,8)
    btn.BackgroundTransparency = 0.72
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(170,170,180)
    btn.TextSize = 8
    btn.Font = Enum.Font.GothamBlack
    btn.AutoButtonColor = false
    btn.ZIndex = 4
    btn.Parent = Tabs
    corner(btn, 7)
    stroke(btn, COLORS.stroke, 1, 0.52)
    tabButtons[name] = btn
    btn.MouseButton1Click:Connect(function() setTab(name) end)
end

function setTab(name)
    activeTab = name
    for pageName, page in pairs(pages) do page.Visible = pageName == name end
    for tabName, btn in pairs(tabButtons) do
        local on = tabName == name
        btn.TextColor3 = on and COLORS.white or Color3.fromRGB(170,170,180)
        btn.BackgroundTransparency = on and 0.28 or 0.72
        local st = btn:FindFirstChildOfClass("UIStroke")
        if st then st.Transparency = on and 0.05 or 0.52; st.Color = on and Color3.fromRGB(245,245,255) or COLORS.stroke end
    end
end

-- === HELPERS GUI ===
local function section(parent, text, order)
    local label = Instance.new("TextLabel")
    label.Name = text
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(245,245,255)
    label.TextSize = 11
    label.Font = Enum.Font.GothamBlack
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Size = UDim2.new(1, -6, 0, 15)
    label.LayoutOrder = order
    label.ZIndex = 8
    label.Parent = parent
    return label
end

local function baseRow(parent, labelText, order)
    local row = Instance.new("Frame")
    row.Name = labelText
    row.BackgroundColor3 = COLORS.row
    row.BackgroundTransparency = 0.3
    row.Size = UDim2.new(1, -4, 0, 34)
    row.BorderSizePixel = 0
    row.LayoutOrder = order
    row.ZIndex = 4
    row.Parent = parent
    corner(row, 9)
    stroke(row, COLORS.strokeSoft, 1.15, 0.38)
    local label = Instance.new("TextLabel")
    label.Name = "Label"
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(245,245,255)
    label.TextSize = 12
    label.Font = Enum.Font.GothamSemibold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Position = UDim2.new(0, 12, 0, 0)
    label.Size = UDim2.new(1, -120, 1, 0)
    label.ZIndex = 5
    label.Parent = row
    return row
end

local function toggleRow(parent, labelText, getter, setter, order, extraSpace)
    local row = baseRow(parent, labelText, order)
    local toggle = Instance.new("TextButton")
    toggle.Name = "Toggle"
    toggle.Size = UDim2.new(0, 44, 0, 24)
    toggle.Position = UDim2.new(1, -54, 0.5, -12)
    toggle.BackgroundColor3 = COLORS.toggleBg
    toggle.BorderSizePixel = 0
    toggle.AutoButtonColor = false
    toggle.ZIndex = 6
    toggle.Parent = row
    corner(toggle, 12)
    local knob = Instance.new("Frame")
    knob.Name = "Knob"
    knob.Size = UDim2.new(0, 18, 0, 18)
    knob.Position = UDim2.new(0, 3, 0.5, -9)
    knob.BackgroundColor3 = COLORS.knob
    knob.BorderSizePixel = 0
    knob.ZIndex = 7
    knob.Parent = toggle
    corner(knob, 9)
    if extraSpace then row.Size = UDim2.new(1, -4, 0, 42); toggle.Position = UDim2.new(1, -54, 0.5, -12) end
    local function update()
        local on = getter()
        toggle.BackgroundColor3 = on and Color3.fromRGB(100,200,255) or COLORS.toggleBg
        knob.Position = on and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
    end
    update()
    toggle.MouseButton1Click:Connect(function()
        setter(not getter())
        update()
    end)
    return row
end

-- === MOVEMENT TAB ===
local movePage = pages["MOVEMENT"]

section(movePage, "SPEED SETTINGS", 1)

local modeRow = baseRow(movePage, "Current Mode", 2)
local modeLabel = modeRow.Label
modeLabel.Text = currentSpeedMode

function refreshSpeedModeRows()
    modeLabel.Text = currentSpeedMode
    applySpeedToPlayer()
end

local function createSpeedRow(parent, labelText, getter, setter, order)
    local row = baseRow(parent, labelText, order)
    local box = Instance.new("TextBox")
    box.Size = UDim2.new(0, 50, 0, 22)
    box.Position = UDim2.new(1, -60, 0.5, -11)
    box.BackgroundColor3 = Color3.fromRGB(10,10,16)
    box.BackgroundTransparency = 0.2
    box.Text = tostring(getter())
    box.TextColor3 = COLORS.white
    box.TextSize = 11
    box.Font = Enum.Font.GothamSemibold
    box.ClearTextOnFocus = false
    box.ZIndex = 5
    box.Parent = row
    corner(box, 6)
    stroke(box, COLORS.stroke, 1, 0.4)
    box.FocusLost:Connect(function()
        local val = tonumber(box.Text)
        if val and val > 0 then
            setter(val)
            box.Text = tostring(getter())
            applySpeedToPlayer()
        else
            box.Text = tostring(getter())
        end
    end)
    return row
end

createSpeedRow(movePage, "Normal Speed", function() return NS end, function(v) NS=v end, 3)
createSpeedRow(movePage, "Carry Speed", function() return CS end, function(v) CS=v end, 4)
createSpeedRow(movePage, "Lagger Speed", function() return LAGGER_SPEED end, function(v) LAGGER_SPEED=v end, 5)
createSpeedRow(movePage, "Lagger Carry Speed", function() return LAGGER_CARRY_SPEED end, function(v) LAGGER_CARRY_SPEED=v end, 6)

toggleRow(movePage, "Auto Carry Speed", function() return autoCarrySpeedEnabled end, function(v) autoCarrySpeedEnabled=v end, 7)

-- === INF JUMP ===
local infRow = baseRow(movePage, "Inf Jump", 8)
local infToggle = Instance.new("TextButton")
infToggle.Name = "Toggle"
infToggle.Size = UDim2.new(0, 44, 0, 24)
infToggle.Position = UDim2.new(1, -54, 0.5, -12)
infToggle.BackgroundColor3 = COLORS.toggleBg
infToggle.BorderSizePixel = 0
infToggle.AutoButtonColor = false
infToggle.ZIndex = 6
infToggle.Parent = infRow
corner(infToggle, 12)
local infKnob = Instance.new("Frame")
infKnob.Name = "Knob"
infKnob.Size = UDim2.new(0, 18, 0, 18)
infKnob.Position = UDim2.new(0, 3, 0.5, -9)
infKnob.BackgroundColor3 = COLORS.knob
infKnob.BorderSizePixel = 0
infKnob.ZIndex = 7
infKnob.Parent = infToggle
corner(infKnob, 9)

local function updateInfToggle()
    local on = infJumpEnabled
    infToggle.BackgroundColor3 = on and Color3.fromRGB(100,200,255) or COLORS.toggleBg
    infKnob.Position = on and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
end
updateInfToggle()

infToggle.MouseButton1Click:Connect(function()
    infJumpEnabled = not infJumpEnabled
    updateInfToggle()
    applyInfJumpMode()
    saveSettings()
end)

-- Inf Jump Mode selector
local infModeRow = baseRow(movePage, "Inf Jump Mode", 9)
local infModeLabel = infModeRow.Label
infModeLabel.Text = "Mode: " .. infJumpMode
local infModeBtn = Instance.new("TextButton")
infModeBtn.Size = UDim2.new(0, 60, 0, 22)
infModeBtn.Position = UDim2.new(1, -70, 0.5, -11)
infModeBtn.BackgroundColor3 = Color3.fromRGB(12,12,18)
infModeBtn.BackgroundTransparency = 0.4
infModeBtn.Text = "Switch"
infModeBtn.TextColor3 = COLORS.white
infModeBtn.TextSize = 10
infModeBtn.Font = Enum.Font.GothamSemibold
infModeBtn.AutoButtonColor = false
infModeBtn.ZIndex = 5
infModeBtn.Parent = infModeRow
corner(infModeBtn, 6)
stroke(infModeBtn, COLORS.stroke, 1, 0.4)
infModeBtn.MouseButton1Click:Connect(function()
    infJumpMode = (infJumpMode == "manual") and "hold" or "manual"
    infModeLabel.Text = "Mode: " .. infJumpMode
    applyInfJumpMode()
    saveSettings()
end)

toggleRow(movePage, "Anti Ragdoll", function() return antiRagdollEnabled end, function(v) antiRagdollEnabled=v; if v then startAntiRagdoll() else stopAntiRagdoll() end end, 10)

section(movePage, "ANIMATIONS", 11)
local animRow = baseRow(movePage, "Animation Pack", 12)
local animLabel = animRow.Label
animLabel.Text = selectedAnimationPack
local animCycle = Instance.new("TextButton")
animCycle.Size = UDim2.new(0, 60, 0, 22)
animCycle.Position = UDim2.new(1, -70, 0.5, -11)
animCycle.BackgroundColor3 = Color3.fromRGB(12,12,18)
animCycle.BackgroundTransparency = 0.4
animCycle.Text = "Cycle"
animCycle.TextColor3 = COLORS.white
animCycle.TextSize = 10
animCycle.Font = Enum.Font.GothamSemibold
animCycle.AutoButtonColor = false
animCycle.ZIndex = 5
animCycle.Parent = animRow
corner(animCycle, 6)
stroke(animCycle, COLORS.stroke, 1, 0.4)

function refreshAnimationPackRow()
    animLabel.Text = selectedAnimationPack
end

animCycle.MouseButton1Click:Connect(function()
    AnimationPackIndex = (AnimationPackIndex % #AnimationPackList) + 1
    selectedAnimationPack = AnimationPackList[AnimationPackIndex]
    applyAnimationPack(selectedAnimationPack)
    refreshAnimationPackRow()
end)

toggleRow(movePage, "Auto Left", function() return autoLeftEnabled end, function(v) _G.HenikaSetAutoLeft(v) end, 13)
toggleRow(movePage, "Auto Right", function() return autoRightEnabled end, function(v) _G.HenikaSetAutoRight(v) end, 14)
toggleRow(movePage, "Auto TP Down", function() return autoTPEnabled end, function(v) if v then startAutoTP() else stopAutoTP() end end, 15)

section(movePage, "DROP BRAINROT", 16)
local dropRow = baseRow(movePage, "Drop (Key: X)", 17)
local dropBtn = Instance.new("TextButton")
dropBtn.Size = UDim2.new(0, 44, 0, 24)
dropBtn.Position = UDim2.new(1, -54, 0.5, -12)
dropBtn.BackgroundColor3 = Color3.fromRGB(60,80,120)
dropBtn.BorderSizePixel = 0
dropBtn.Text = "DROP"
dropBtn.TextColor3 = COLORS.white
dropBtn.TextSize = 10
dropBtn.Font = Enum.Font.GothamSemibold
dropBtn.AutoButtonColor = false
dropBtn.ZIndex = 5
dropBtn.Parent = dropRow
corner(dropBtn, 6)
dropBtn.MouseButton1Click:Connect(function() runDropBrainrot() end)

-- === COMBAT TAB ===
local combatPage = pages["COMBAT"]

section(combatPage, "AIMBOT", 1)

local aimModeRow = baseRow(combatPage, "Aimbot Mode", 2)
local aimModeLabel = aimModeRow.Label
aimModeLabel.Text = "Mode: " .. selectedAimbotMode
_G.HenikaAimbotModeLabel = aimModeLabel
local aimModeBtn = Instance.new("TextButton")
aimModeBtn.Size = UDim2.new(0, 60, 0, 22)
aimModeBtn.Position = UDim2.new(1, -70, 0.5, -11)
aimModeBtn.BackgroundColor3 = Color3.fromRGB(12,12,18)
aimModeBtn.BackgroundTransparency = 0.4
aimModeBtn.Text = "Switch"
aimModeBtn.TextColor3 = COLORS.white
aimModeBtn.TextSize = 10
aimModeBtn.Font = Enum.Font.GothamSemibold
aimModeBtn.AutoButtonColor = false
aimModeBtn.ZIndex = 5
aimModeBtn.Parent = aimModeRow
corner(aimModeBtn, 6)
stroke(aimModeBtn, COLORS.stroke, 1, 0.4)
aimModeBtn.MouseButton1Click:Connect(function() _G.HenikaToggleAimbotMode() end)

local aimRow = baseRow(combatPage, "Aimbot (E)", 3)
local aimToggle = Instance.new("TextButton")
aimToggle.Name = "Toggle"
aimToggle.Size = UDim2.new(0, 44, 0, 24)
aimToggle.Position = UDim2.new(1, -54, 0.5, -12)
aimToggle.BackgroundColor3 = COLORS.toggleBg
aimToggle.BorderSizePixel = 0
aimToggle.AutoButtonColor = false
aimToggle.ZIndex = 6
aimToggle.Parent = aimRow
corner(aimToggle, 12)
local aimKnob = Instance.new("Frame")
aimKnob.Name = "Knob"
aimKnob.Size = UDim2.new(0, 18, 0, 18)
aimKnob.Position = UDim2.new(0, 3, 0.5, -9)
aimKnob.BackgroundColor3 = COLORS.knob
aimKnob.BorderSizePixel = 0
aimKnob.ZIndex = 7
aimKnob.Parent = aimToggle
corner(aimKnob, 9)

function _G.HenikaAimbotSetVisual(on)
    aimToggle.BackgroundColor3 = on and Color3.fromRGB(100,200,255) or COLORS.toggleBg
    aimKnob.Position = on and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
end

aimToggle.MouseButton1Click:Connect(function() _G.HenikaToggleSelectedAimbot() end)
toggleRow(combatPage, "Anti-Desync (V)", function() return _G.HenikaAntiDesyncAimbotOn end, function(v) if v then _G.HenikaStartAntiDesyncAimbot() else _G.HenikaStopAntiDesyncAimbot() end end, 4)

section(combatPage, "AUTO SWING", 5)
toggleRow(combatPage, "Auto Swing", function() return autoSwingEnabled end, function(v) autoSwingEnabled=v end, 6)
toggleRow(combatPage, "Anti-Desync Swing", function() return antiDesyncAutoSwingEnabled end, function(v) antiDesyncAutoSwingEnabled=v end, 7)

section(combatPage, "COUNTERS", 8)
toggleRow(combatPage, "Bat Counter (passif)", function() return batCounterEnabled end, function(v) batCounterEnabled=v; if v then _G.HenikaStartBatCounter() else _G.HenikaStopBatCounter() end end, 9)
toggleRow(combatPage, "Med Counter", function() return medCounterEnabled end, function(v) medCounterEnabled=v; if v then _G.HenikaStartMedCounter(LP.Character) else _G.HenikaStopMedCounter() end end, 10)
toggleRow(combatPage, "Auto Reset on Med", function() return autoResetOnMedEnabled end, function(v) autoResetOnMedEnabled=v end, 11)

section(combatPage, "STEAL", 12)
toggleRow(combatPage, "Auto Steal", function() return autoStealEnabled end, function(v) autoStealEnabled=v end, 13)
local stealModeRow = baseRow(combatPage, "Steal Mode", 14)
local stealModeLabel = stealModeRow.Label
stealModeLabel.Text = "Mode: " .. selectedStealMode
local stealModeCycle = Instance.new("TextButton")
stealModeCycle.Size = UDim2.new(0, 60, 0, 22)
stealModeCycle.Position = UDim2.new(1, -70, 0.5, -11)
stealModeCycle.BackgroundColor3 = Color3.fromRGB(12,12,18)
stealModeCycle.BackgroundTransparency = 0.4
stealModeCycle.Text = "Toggle"
stealModeCycle.TextColor3 = COLORS.white
stealModeCycle.TextSize = 10
stealModeCycle.Font = Enum.Font.GothamSemibold
stealModeCycle.AutoButtonColor = false
stealModeCycle.ZIndex = 5
stealModeCycle.Parent = stealModeRow
corner(stealModeCycle, 6)
stroke(stealModeCycle, COLORS.stroke, 1, 0.4)
stealModeCycle.MouseButton1Click:Connect(function()
    selectedStealMode = selectedStealMode == "Normal" and "Semi" or "Normal"
    stealModeLabel.Text = "Mode: " .. selectedStealMode
end)

local stealRadiusRow = baseRow(combatPage, "Steal Radius", 15)
local radiusBox = Instance.new("TextBox")
radiusBox.Size = UDim2.new(0, 50, 0, 22)
radiusBox.Position = UDim2.new(1, -60, 0.5, -11)
radiusBox.BackgroundColor3 = Color3.fromRGB(10,10,16)
radiusBox.BackgroundTransparency = 0.2
radiusBox.Text = tostring(autoStealRadius)
radiusBox.TextColor3 = COLORS.white
radiusBox.TextSize = 11
radiusBox.Font = Enum.Font.GothamSemibold
radiusBox.ClearTextOnFocus = false
radiusBox.ZIndex = 5
radiusBox.Parent = stealRadiusRow
corner(radiusBox, 6)
stroke(radiusBox, COLORS.stroke, 1, 0.4)
radiusBox.FocusLost:Connect(function()
    local val = tonumber(radiusBox.Text)
    if val then autoStealRadius = val else radiusBox.Text = tostring(autoStealRadius) end
end)

toggleRow(combatPage, "Mirror TP Down", function() return mirrorTPDownEnabled end, function(v) _G.HenikaSetMirrorTPDown(v) end, 16)
section(combatPage, "SAFE MODE", 17)
toggleRow(combatPage, "Safe Mode (Anti-Kick)", function() return antiKickEnabled end, function(v) antiKickEnabled=v end, 18)

-- === KEYBINDS TAB ===
local keybindPage = pages["KEYBINDS"]
section(keybindPage, "KEYBINDS", 1)

local function keybindRow(parent, labelText, keyId, order)
    local row = baseRow(parent, labelText, order)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 60, 0, 22)
    btn.Position = UDim2.new(1, -70, 0.5, -11)
    btn.BackgroundColor3 = Color3.fromRGB(12,12,18)
    btn.BackgroundTransparency = 0.4
    btn.Text = keyToString(speedKeybinds[keyId])
    btn.TextColor3 = COLORS.white
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamSemibold
    btn.AutoButtonColor = false
    btn.ZIndex = 5
    btn.Parent = row
    corner(btn, 6)
    stroke(btn, COLORS.stroke, 1, 0.4)
    btn.MouseButton1Click:Connect(function()
        listeningForSpeedKey = keyId
        btn.Text = "..."
        task.spawn(function()
            local start = tick()
            UserInputService.InputBegan:Connect(function(input)
                if listeningForSpeedKey ~= keyId then return end
                if input.KeyCode ~= Enum.KeyCode.Unknown then
                    speedKeybinds[keyId] = input.KeyCode
                    btn.Text = keyToString(input.KeyCode)
                    listeningForSpeedKey = nil
                end
            end)
            while listeningForSpeedKey == keyId and tick() - start < 5 do task.wait() end
            if listeningForSpeedKey == keyId then listeningForSpeedKey = nil; btn.Text = keyToString(speedKeybinds[keyId]) end
        end)
    end)
    return row
end

keybindRow(keybindPage, "Speed Toggle (Q)", "SpeedToggle", 2)
keybindRow(keybindPage, "Lagger Toggle (R)", "LaggerToggle", 3)
keybindRow(keybindPage, "Drop Brainrot (X)", "DropBrainrot", 4)
keybindRow(keybindPage, "Aimbot (E)", "Aimbot", 5)
keybindRow(keybindPage, "Anti-Desync (V)", "AntiDesyncAimbot", 6)
keybindRow(keybindPage, "Auto Left (Z)", "AutoLeft", 7)
keybindRow(keybindPage, "Auto Right (C)", "AutoRight", 8)
keybindRow(keybindPage, "Instant Reset (T)", "InstantReset", 9)
keybindRow(keybindPage, "Toggle UI (Ctrl)", "ToggleUI", 10)
keybindRow(keybindPage, "TP Down (F)", "tpDownKeybind", 11)

-- === VISUALS TAB ===
local visualPage = pages["VISUALS"]
section(visualPage, "VISUAL OPTIONS", 1)
toggleRow(visualPage, "ESP", function() return espEnabled end, function(v) espEnabled=v end, 2)
toggleRow(visualPage, "Tracers", function() return showTracerEnabled end, function(v) showTracerEnabled=v end, 3)
toggleRow(visualPage, "Ragdoll Countdown", function() return ragdollCountdownEnabled end, function(v) ragdollCountdownEnabled=v end, 4)
toggleRow(visualPage, "FPS Boost", function() return fpsBoostEnabled end, function(v) fpsBoostEnabled=v end, 5)
toggleRow(visualPage, "Anti-Lag Visual", function() return antiLagVisualEnabled end, function(v) antiLagVisualEnabled=v end, 6)
toggleRow(visualPage, "Nuke Optimiser", function() return nukeOptimiserEnabled end, function(v) nukeOptimiserEnabled=v end, 7)
toggleRow(visualPage, "FOV Changer", function() return fovEnabled end, function(v) fovEnabled=v end, 8)

local fovRow = baseRow(visualPage, "FOV Value", 9)
local fovBox = Instance.new("TextBox")
fovBox.Size = UDim2.new(0, 50, 0, 22)
fovBox.Position = UDim2.new(1, -60, 0.5, -11)
fovBox.BackgroundColor3 = Color3.fromRGB(10,10,16)
fovBox.BackgroundTransparency = 0.2
fovBox.Text = tostring(fovValue)
fovBox.TextColor3 = COLORS.white
fovBox.TextSize = 11
fovBox.Font = Enum.Font.GothamSemibold
fovBox.ClearTextOnFocus = false
fovBox.ZIndex = 5
fovBox.Parent = fovRow
corner(fovBox, 6)
stroke(fovBox, COLORS.stroke, 1, 0.4)
fovBox.FocusLost:Connect(function()
    local val = tonumber(fovBox.Text)
    if val and val >= 1 and val <= 120 then fovValue = val; if fovEnabled then workspace.CurrentCamera.FieldOfView = fovValue end
    else fovBox.Text = tostring(fovValue) end
end)

toggleRow(visualPage, "No Cam Collision", function() return noCamCollisionEnabled end, function(v) noCamCollisionEnabled=v end, 10)
toggleRow(visualPage, "No Player Collision", function() return _G.HenikaNoPlayerCollisionEnabled end, function(v) if v then enableNoPlayerCollision() else disableNoPlayerCollision() end end, 11)

section(visualPage, "SKY THEME", 12)
local skyRow = baseRow(visualPage, "Sky", 13)
local skyLabel = skyRow.Label
skyLabel.Text = skyTheme
local skyCycle = Instance.new("TextButton")
skyCycle.Size = UDim2.new(0, 60, 0, 22)
skyCycle.Position = UDim2.new(1, -70, 0.5, -11)
skyCycle.BackgroundColor3 = Color3.fromRGB(12,12,18)
skyCycle.BackgroundTransparency = 0.4
skyCycle.Text = "Cycle"
skyCycle.TextColor3 = COLORS.white
skyCycle.TextSize = 10
skyCycle.Font = Enum.Font.GothamSemibold
skyCycle.AutoButtonColor = false
skyCycle.ZIndex = 5
skyCycle.Parent = skyRow
corner(skyCycle, 6)
stroke(skyCycle, COLORS.stroke, 1, 0.4)
local skyThemes = {"Off", "Night", "Blood", "Sunset", "Midnight"}
local skyIndex = 1
for i,v in ipairs(skyThemes) do if v==skyTheme then skyIndex=i break end end
skyCycle.MouseButton1Click:Connect(function()
    skyIndex = (skyIndex % #skyThemes) + 1
    skyTheme = skyThemes[skyIndex]
    skyLabel.Text = skyTheme
end)

section(visualPage, "BACKGROUND", 14)
local bgRow = baseRow(visualPage, "Cycle Background", 15)
local bgBtn = Instance.new("TextButton")
bgBtn.Size = UDim2.new(0, 80, 0, 24)
bgBtn.Position = UDim2.new(1, -90, 0.5, -12)
bgBtn.BackgroundColor3 = Color3.fromRGB(40,60,100)
bgBtn.BorderSizePixel = 0
bgBtn.Text = "NEXT"
bgBtn.TextColor3 = COLORS.white
bgBtn.TextSize = 10
bgBtn.Font = Enum.Font.GothamSemibold
bgBtn.AutoButtonColor = false
bgBtn.ZIndex = 5
bgBtn.Parent = bgRow
corner(bgBtn, 6)
bgBtn.MouseButton1Click:Connect(cycleBackground)

-- === SETTINGS TAB ===
local settingsPage = pages["SETTINGS"]
section(settingsPage, "VERSION", 1)
local versionRow = baseRow(settingsPage, "Version", 2)
local versionLabel = versionRow.Label
versionLabel.Text = "Henika Hub " .. _G.HenikaVersion
local versionToggle = Instance.new("TextButton")
versionToggle.Size = UDim2.new(0, 60, 0, 22)
versionToggle.Position = UDim2.new(1, -70, 0.5, -11)
versionToggle.BackgroundColor3 = Color3.fromRGB(12,12,18)
versionToggle.BackgroundTransparency = 0.4
versionToggle.Text = "Switch"
versionToggle.TextColor3 = COLORS.white
versionToggle.TextSize = 10
versionToggle.Font = Enum.Font.GothamSemibold
versionToggle.AutoButtonColor = false
versionToggle.ZIndex = 5
versionToggle.Parent = versionRow
corner(versionToggle, 6)
stroke(versionToggle, COLORS.stroke, 1, 0.4)
versionToggle.MouseButton1Click:Connect(function()
    _G.HenikaVersion = _G.HenikaVersion == "V1" and "V2" or "V1"
    versionLabel.Text = "Henika Hub " .. _G.HenikaVersion
end)

section(settingsPage, "GUI", 3)
toggleRow(settingsPage, "Lock GUI", function() return _G.HenikaGuiLocked end, function(v) _G.HenikaGuiLocked=v; HenikaUpdateGuiLockVisual() end, 4)
toggleRow(settingsPage, "Lock Mobile Buttons", function() return mobileButtonsLocked end, function(v) mobileButtonsLocked=v; saveSettings() end, 5)

local scaleRow = baseRow(settingsPage, "Mobile Button Scale", 6)
local scaleLabel = scaleRow.Label
scaleLabel.Text = "Scale: " .. string.format("%.2f", _G.HenikaMobileButtonScale or 1.0)
local minusBtn = Instance.new("TextButton")
minusBtn.Size = UDim2.new(0, 30, 0, 22)
minusBtn.Position = UDim2.new(1, -100, 0.5, -11)
minusBtn.BackgroundColor3 = Color3.fromRGB(30,30,40)
minusBtn.BorderSizePixel = 0
minusBtn.Text = "-"
minusBtn.TextColor3 = COLORS.white
minusBtn.TextSize = 14
minusBtn.Font = Enum.Font.GothamSemibold
minusBtn.AutoButtonColor = false
minusBtn.ZIndex = 5
minusBtn.Parent = scaleRow
corner(minusBtn, 6)
local plusBtn = Instance.new("TextButton")
plusBtn.Size = UDim2.new(0, 30, 0, 22)
plusBtn.Position = UDim2.new(1, -60, 0.5, -11)
plusBtn.BackgroundColor3 = Color3.fromRGB(30,30,40)
plusBtn.BorderSizePixel = 0
plusBtn.Text = "+"
plusBtn.TextColor3 = COLORS.white
plusBtn.TextSize = 14
plusBtn.Font = Enum.Font.GothamSemibold
plusBtn.AutoButtonColor = false
plusBtn.ZIndex = 5
plusBtn.Parent = scaleRow
corner(plusBtn, 6)
minusBtn.MouseButton1Click:Connect(function()
    _G.HenikaMobileButtonScale = math.max(0.3, (_G.HenikaMobileButtonScale or 1.0) - 0.1)
    scaleLabel.Text = "Scale: " .. string.format("%.2f", _G.HenikaMobileButtonScale)
    for _, child in ipairs(Gui:GetChildren()) do
        if child:IsA("TextButton") and child.Name ~= "MiniButton" then
            local s = _G.HenikaMobileButtonScale or 1.0
            child.Size = UDim2.new(0, 90 * s, 0, 30 * s)
        end
    end
end)
plusBtn.MouseButton1Click:Connect(function()
    _G.HenikaMobileButtonScale = math.min(2.5, (_G.HenikaMobileButtonScale or 1.0) + 0.1)
    scaleLabel.Text = "Scale: " .. string.format("%.2f", _G.HenikaMobileButtonScale)
    for _, child in ipairs(Gui:GetChildren()) do
        if child:IsA("TextButton") and child.Name ~= "MiniButton" then
            local s = _G.HenikaMobileButtonScale or 1.0
            child.Size = UDim2.new(0, 90 * s, 0, 30 * s)
        end
    end
end)

-- Save button
local saveRow = baseRow(settingsPage, "Save Settings", 7)
local saveBtn = Instance.new("TextButton")
saveBtn.Size = UDim2.new(0, 80, 0, 24)
saveBtn.Position = UDim2.new(1, -90, 0.5, -12)
saveBtn.BackgroundColor3 = Color3.fromRGB(30,80,30)
saveBtn.BorderSizePixel = 0
saveBtn.Text = "SAVE"
saveBtn.TextColor3 = COLORS.white
saveBtn.TextSize = 10
saveBtn.Font = Enum.Font.GothamSemibold
saveBtn.AutoButtonColor = false
saveBtn.ZIndex = 5
saveBtn.Parent = saveRow
corner(saveBtn, 6)
saveBtn.MouseButton1Click:Connect(function()
    saveSettings()
    SaveMessage.Text = "saved !"
    SaveMessage.Visible = true
    SaveMessage.TextColor3 = Color3.fromRGB(100,255,100)
    task.wait(2)
    SaveMessage.Visible = false
    print("Henika Hub : sauvegarde effectuée")
end)

-- Reset button
local resetRow = baseRow(settingsPage, "Reset Defaults", 8)
local resetBtn = Instance.new("TextButton")
resetBtn.Size = UDim2.new(0, 80, 0, 24)
resetBtn.Position = UDim2.new(1, -90, 0.5, -12)
resetBtn.BackgroundColor3 = Color3.fromRGB(80,30,30)
resetBtn.BorderSizePixel = 0
resetBtn.Text = "RESET"
resetBtn.TextColor3 = COLORS.white
resetBtn.TextSize = 10
resetBtn.Font = Enum.Font.GothamSemibold
resetBtn.AutoButtonColor = false
resetBtn.ZIndex = 5
resetBtn.Parent = resetRow
corner(resetBtn, 6)
resetBtn.MouseButton1Click:Connect(function()
    setSpeedMode("Normal")
    autoCarrySpeedEnabled = false
    autoTPEnabled = false
    infJumpEnabled = false
    infJumpMode = "manual"
    antiRagdollEnabled = false
    selectedAnimationPack = "OFF"
    applyAnimationPack("OFF")
    refreshAnimationPackRow()
    autoStealEnabled = false
    selectedStealMode = "Normal"
    autoSwingEnabled = false
    mirrorTPDownEnabled = false
    _G.HenikaNormalAimbotOn = false
    _G.HenikaAntiBypassAimbotOn = false
    _G.HenikaAntiDesyncAimbotOn = false
    batCounterEnabled = false
    medCounterEnabled = false
    antiKickEnabled = false
    autoResetOnMedEnabled = false
    espEnabled = false
    showTracerEnabled = false
    ragdollCountdownEnabled = false
    fpsBoostEnabled = false
    antiLagVisualEnabled = false
    nukeOptimiserEnabled = false
    fovEnabled = false
    noCamCollisionEnabled = false
    _G.HenikaNoPlayerCollisionEnabled = false
    skyTheme = "Off"
    autoLeftEnabled = false
    autoRightEnabled = false
    selectedAimbotMode = "Normal"
    _G.HenikaMobileButtonScale = 1.0
    currentBackgroundIndex = 1
    BackgroundImage.Image = "rbxassetid://" .. BackgroundIDs[1]
    mobileButtonsLocked = false
    refreshSpeedModeRows()
    updateMobileButtons()
    applyInfJumpMode()
    updateInfToggle()
    SaveMessage.Text = "reset !"
    SaveMessage.Visible = true
    SaveMessage.TextColor3 = Color3.fromRGB(255,200,100)
    task.wait(2)
    SaveMessage.Visible = false
    print("Henika Hub : réinitialisé")
end)

-- === INITIALISATION FINALE ===
setTab("MOVEMENT")
applyAnimationPack(selectedAnimationPack)

if autoTPEnabled then startAutoTP() end
if antiRagdollEnabled then startAntiRagdoll() end
if batCounterEnabled then _G.HenikaStartBatCounter() end
if medCounterEnabled then _G.HenikaStartMedCounter(LP.Character) end
if _G.HenikaNormalAimbotOn then _G.HenikaStartNormalAimbot() end
if _G.HenikaAntiBypassAimbotOn then _G.HenikaStartAntiBypassAimbot() end
if _G.HenikaAntiDesyncAimbotOn then _G.HenikaStartAntiDesyncAimbot() end
if _G.HenikaNoPlayerCollisionEnabled then enableNoPlayerCollision() end

_G.HenikaRefreshAimbotVisual()
updateMobileButtons()
applySpeedToPlayer()

-- === KEYBINDS ===
UserInputService.InputBegan:Connect(function(input)
    if UserInputService:GetFocusedTextBox() then return end
    if input.KeyCode == speedKeybinds.SpeedToggle then
        if currentSpeedMode == "Carry" or currentSpeedMode == "Lagger Carry" then setSpeedMode("Normal") else setSpeedMode("Carry") end
        refreshSpeedModeRows()
    elseif input.KeyCode == speedKeybinds.LaggerToggle then
        if currentSpeedMode == "Lagger" or currentSpeedMode == "Lagger Carry" then setSpeedMode("Normal") else setSpeedMode("Lagger") end
        refreshSpeedModeRows()
    elseif input.KeyCode == speedKeybinds.DropBrainrot then
        runDropBrainrot()
    elseif input.KeyCode == speedKeybinds.Aimbot then
        _G.HenikaToggleSelectedAimbot()
    elseif input.KeyCode == speedKeybinds.AntiDesyncAimbot then
        _G.HenikaToggleAntiDesyncAimbot()
    elseif input.KeyCode == speedKeybinds.AutoLeft then
        _G.HenikaSetAutoLeft(not autoLeftEnabled)
    elseif input.KeyCode == speedKeybinds.AutoRight then
        _G.HenikaSetAutoRight(not autoRightEnabled)
    elseif input.KeyCode == speedKeybinds.InstantReset then
        _G.HenikaCursedInstaReset()
    elseif input.KeyCode == speedKeybinds.ToggleUI then
        Main.Visible = not Main.Visible
        MiniFrame.Visible = not Main.Visible
    elseif input.KeyCode == tpDownKeybind then
        runTPFloor()
    end
end)

print("Henika Hub : chargement terminé avec succès ! Toutes les options sont disponibles.")

end) -- fin du pcall

if not success then
    warn("Erreur dans Henika Hub : " .. tostring(err))
end
