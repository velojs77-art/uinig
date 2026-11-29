if SCRIPT and SCRIPT.Name == "ClientMover" then
    return nil
end

pcall(function()
    local G = getgenv and getgenv()
    if G and G.WareUnload then
        G.WareUnload()
    end
end)

local Lib, Tm, Sm = loadstring(game:HttpGet("https://raw.githubusercontent.com/dihclih6767/b/refs/heads/main/j.lua"))()

local Ware = {
    Lib = Lib,
    Tm = Tm,
    Sm = Sm,
    Win = nil,
    Plr = nil,
    Cam = nil,
    Sv = {},
    Cs = {},
    St = {},
    Rt = {},
    Fn = {},
    Ui = {},
    Tb = {},
    Cx = {},
    Cl = {},
}

local Sv, Cs, St, Rt, Fn, Ui, Tb = Ware.Sv, Ware.Cs, Ware.St, Ware.Rt, Ware.Fn, Ware.Ui, Ware.Tb
local Cx = Ware.Cx

Sv.Players = game:GetService("Players")
Sv.UIS = game:GetService("UserInputService")
Sv.Run = game:GetService("RunService")
Sv.TP = game:GetService("TeleportService")
Sv.Http = game:GetService("HttpService")
Sv.Lit = game:GetService("Lighting")
Sv.RS = game:GetService("ReplicatedStorage")
Sv.Tween = game:GetService("TweenService")
Sv.Text = game:GetService("TextService")

Ware.Plr = Sv.Players.LocalPlayer
Ware.Cam = workspace.CurrentCamera
Cx.Gn = Lib.GuiNames
do
    local Shared = type(Lib.Shared) == "table" and Lib.Shared or nil
    local ParentUi = Shared and Shared.ParentUi
    if type(ParentUi) == "function" then
        Cx.ParentUi = ParentUi
    else
        Cx.ParentUi = function(Gui)
            local Hui
            if type(gethui) == "function" then
                local Ok, Res = pcall(gethui)
                if Ok then
                    Hui = Res
                end
            end
            local Ok = pcall(function()
                Gui.Parent = Hui or game:GetService("CoreGui")
            end)
            if not Ok or not Gui.Parent then
                pcall(function()
                    Gui.Parent = Ware.Plr:FindFirstChildOfClass("PlayerGui") or game:GetService("CoreGui")
                end)
            end
        end
    end
end
Rt.Cnncts = {}

function Cx.Cnnct(Sig, Cb)
    local C = Sig:Connect(function(...)
        pcall(Cb, ...)
    end)
    Rt.Cnncts[#Rt.Cnncts + 1] = C
    return C
end

function Cx.GetChar()
    local Char = Ware.Plr.Character
    if not Char then
        return
    end
    local Hum = Char:FindFirstChildOfClass("Humanoid")
    local Hrp = Char:FindFirstChild("HumanoidRootPart")
    return Char, Hum, Hrp
end

function Cx.AddCl(Cb)
    if type(Cb) == "function" then
        Ware.Cl[#Ware.Cl + 1] = Cb
    end
end

pcall(function()
    getgenv().WareUnload = function()
        pcall(function()
            Lib:Unload()
        end)
        local Root = Lib.ScreenGui and Lib.ScreenGui.Parent
        for dih, Name in pairs(Cx.Gn) do
            if Root then
                local Child = Root:FindFirstChild(Name)
                if Child then
                    Child:Destroy()
                end
            end
            local Fx = Sv.Lit:FindFirstChild(Name)
            if Fx then
                Fx:Destroy()
            end
            pcall(function()
                Sv.Run:UnbindFromRenderStep(Name)
            end)
        end
    end
end)

Lib.ForceCheckbox = false
Lib.ShowToggleFrameInKeybinds = true

Rt.IntroOn = true
pcall(function()
    local Cur = Lib:GetStartupAnim()
    Rt.IntroOn = Lib:GetFlag("wareintro", Cur) and true or false
    Lib:SetFlag("wareintro", Rt.IntroOn)
    Lib:SetStartupAnim(false)
end)

Ware.Win = Lib:CreateWindow({
    Title = "ware.gg",
    Footer = "version: 1.5",
    NotifySide = "Right",
    ShowCustomCursor = true,
})

Tb.Main = Ware.Win:AddTab("Main")
Tb.Fav = Ware.Win:AddTab("Favorites")
Tb.Vis = Ware.Win:AddTab("Visuals")
Tb.Misc = Ware.Win:AddTab("Misc")
Tb.Farm = Ware.Win:AddTab("Farm")
Tb.Cust = Ware.Win:AddTab("Customize")
Tb.Cfg = Ware.Win:AddTab("Configs")
Tb.Set = Ware.Win:AddTab("Settings")
Tb.Cred = Ware.Win:AddTab("Credits")

-- ===== tab icon =====
Fn.TabNames = { "main", "favorites", "visuals", "misc", "farm", "customize", "configs", "settings", "credits" }
Fn.Bullets = {
    ["\226\128\162"] = true, ["\194\183"] = true, ["\226\151\143"] = true, ["\226\136\153"] = true,
    ["\226\139\133"] = true, ["\226\151\166"] = true, ["\226\150\170"] = true,
}

function Fn.TabIcon(Name, Glyph, Final)
    local Root = Lib.ScreenGui
    if not Root then
        return false
    end
    local Want = string.lower(Name)
    local function Trim(T)
        return string.match(tostring(T), "^%s*(.-)%s*$")
    end
    local function IsTxt(X)
        return X:IsA("TextLabel") or X:IsA("TextButton")
    end
    local function IsBullet(T)
        return Fn.Bullets[Trim(T)] == true
    end
    -- does this text label belong to the tab called Nm? returns match, hasPrefixSymbol
    local function Matches(X, Nm)
        if not IsTxt(X) then
            return false, false
        end
        local T = string.lower(Trim(X.Text))
        if T == Nm then
            return true, false
        end
        if #T > #Nm and string.sub(T, -#Nm) == Nm then
            local Head = Trim(string.sub(T, 1, #T - #Nm))
            if Head ~= "" and (IsBullet(Head) or (utf8.len(Head) or 99) == 1) then
                return true, true
            end
        end
        return false, false
    end
    local function AnyTab(X)
        for dih, Nm in ipairs(Fn.TabNames) do
            if Matches(X, Nm) then
                return true
            end
        end
        return false
    end
    local function CountTabs(Scope)
        local N = AnyTab(Scope) and 1 or 0
        for dih, X in ipairs(Scope:GetDescendants()) do
            if AnyTab(X) then
                N = N + 1
                if N > 1 then
                    return N
                end
            end
        end
        return N
    end
    local function Dim(X)
        local W, H = X.AbsoluteSize.X, X.AbsoluteSize.Y
        if W <= 0 or H <= 0 then
            W, H = X.Size.X.Offset, X.Size.Y.Offset
        end
        return W, H
    end
    local function Squarish(X)
        if not X:IsA("GuiObject") then
            return false
        end
        local W, H = Dim(X)
        return W > 0 and H > 0 and W <= 24 and H <= 24 and math.abs(W - H) <= 4
    end

    local Lbls = {}
    for dih, X in ipairs(Root:GetDescendants()) do
        local Ok, Pre = Matches(X, Want)
        if Ok then
            Lbls[#Lbls + 1] = { X = X, Pre = Pre }
        end
    end

    local Fb
    for dih, Item in ipairs(Lbls) do
        local Lbl = Item.X
        local Scope = Lbl
        while Scope.Parent and Scope.Parent ~= Root and CountTabs(Scope.Parent) <= 1 do
            Scope = Scope.Parent
        end
        Fb = Fb or { Lbl = Lbl, Scope = Scope }
        local Desc = Scope:GetDescendants()
        for dih2, X in ipairs(Desc) do
            if X:GetAttribute("WareIcon") then
                return true
            end
        end
        -- 1) the symbol is part of the label text ("<dot>  Farm")
        if Item.Pre then
            Lbl.Text = Glyph .. "  " .. Name
            Lbl:SetAttribute("WareIcon", true)
            return true
        end
        -- 2) a separate text label holding just a bullet
        local Dot
        for dih2, X in ipairs(Desc) do
            if X ~= Lbl and IsTxt(X) and IsBullet(X.Text) then
                Dot = X
                break
            end
        end
        if Dot then
            Dot.Text = Glyph
            Dot:SetAttribute("WareIcon", true)
            return true
        end
        -- 3) a frame / image drawn as the dot
        for dih2, X in ipairs(Desc) do
            if X ~= Lbl and X.Name ~= "WareTabIcon" and X:IsA("GuiObject") then
                local Nm = string.lower(X.Name)
                if string.find(Nm, "icon") or string.find(Nm, "dot") or string.find(Nm, "bullet") or string.find(Nm, "glyph") then
                    Dot = X
                    break
                end
            end
        end
        if not Dot then
            for dih2, X in ipairs(Desc) do
                if X ~= Lbl and X.Name ~= "WareTabIcon" and Squarish(X) and not IsTxt(X) then
                    Dot = X
                    break
                end
            end
        end
        if Dot then
            Dot:SetAttribute("WareIcon", true)
            Dot.BackgroundTransparency = 1
            if Dot:IsA("ImageLabel") or Dot:IsA("ImageButton") then
                Dot.ImageTransparency = 1
            end
            for dih2, Ch in ipairs(Dot:GetChildren()) do
                if Ch:IsA("UIStroke") then
                    Ch.Enabled = false
                elseif Ch:IsA("GuiObject") then
                    Ch.Visible = false
                end
            end
            Dot.ClipsDescendants = false
            local Ic = Instance.new("TextLabel")
            Ic.Name = "WareTabIcon"
            Ic.BackgroundTransparency = 1
            Ic.AnchorPoint = Vector2.new(0.5, 0.5)
            Ic.Position = UDim2.fromScale(0.5, 0.5)
            Ic.Size = UDim2.fromOffset(18, 18)
            Ic.Font = Enum.Font.GothamBold
            Ic.Text = Glyph
            Ic.TextSize = 13
            Ic.TextColor3 = Lbl.TextColor3
            Ic.ZIndex = Dot.ZIndex + 1
            Ic.Parent = Dot
            return true
        end
    end

    if Final then
        if Fb then
            Fb.Lbl.Text = Glyph .. " " .. Name
        end
        if not Rt.TabIconDump then
            Rt.TabIconDump = true
            print("[WARE] tab icon: could not find the icon slot for " .. Name .. ". Parts:")
            if Fb then
                for dih, X in ipairs(Fb.Scope:GetDescendants()) do
                    local Txt = IsTxt(X) and (" text=" .. tostring(X.Text)) or ""
                    print(string.format("  %s %s %dx%d%s", X.ClassName, X.Name, X.AbsoluteSize.X, X.AbsoluteSize.Y, Txt))
                end
            else
                for dih, X in ipairs(Root:GetDescendants()) do
                    if IsTxt(X) and string.find(string.lower(X.Text), Want, 1, true) then
                        print(string.format("  %s %s text=%s", X.ClassName, X.Name, tostring(X.Text)))
                    end
                end
            end
        end
    end
    return false
end

task.defer(function()
    pcall(Fn.TabIcon, "Farm", "\226\158\149")
end)
task.delay(0.6, function()
    pcall(Fn.TabIcon, "Farm", "\226\158\149")
end)
task.delay(2, function()
    pcall(Fn.TabIcon, "Farm", "\226\158\149")
end)
task.delay(3.5, function()
    pcall(Fn.TabIcon, "Farm", "\226\158\149", true)
end)

do
    Ui.Wv = Tb.Main:AddLeftGroupbox("weave")
    Ui.Hb = Tb.Main:AddLeftGroupbox("hitbox")
    Ui.Cbt = Tb.Main:AddRightGroupbox("combat")
    Ui.Ac = Tb.Main:AddRightGroupbox("auto connect")
    Ui.As = Tb.Main:AddRightGroupbox("auto stomp")
    Ui.Rage = Tb.Main:AddRightGroupbox("rage")
end

do
    local FavBox = Tb.Fav:AddLeftGroupbox("pinned")
    Lib:SetFavoritesBox(FavBox)
    local FavInfo = Tb.Fav:AddRightGroupbox("how it works")
    FavInfo:AddLabel("1. hover any setting")
    FavInfo:AddLabel("2. click the star on its left")
    FavInfo:AddLabel("3. a linked copy appears here")
    FavInfo:AddLabel("click the star again to put it back")
end

do
    local Disp = Tb.Set:AddLeftGroupbox("display")
    Ui.Disp = Disp
    Disp:AddToggle("SmoothScroll", {
        Text = "Smooth Scrolling",
        Default = true,
        Callback = function(V)
            Lib:SetSmoothScroll(V)
        end,
    })
end

Lib.Changelog = {
    version = "1.5",
    notes = {
        { tag = "NEW", title = "Config manager", text = "The Configs tab is rebuilt to match the rest of the menu: an overview card with stat tiles, a searchable library with risk tags, a selected panel with a risk switch, autoload switch, Load, Combat Only, Menu Only, Overwrite, Duplicate and Delete, a new config box with a live name check, Export / Import sharing and quick actions. Overwrite and Delete ask twice, and the armed button turns red. Risk and share selectors slide, buttons are glossy and press in, the overview has a live dot, a moving sheen and stat meters, and the library rows animate when you pick one. The old config boxes come back automatically if the manager cannot be built." },
        { tag = "NEW", title = "Auto Connect: Single Hit", text = "New Single Hit option. Auto Connect connects once per click, and only if your own punch did not land. It ignores Extra Hits. Off by default." },
        { tag = "NEW", title = "Toggle feedback", text = "A short notification confirms every feature you switch on or off, including ones switched by keybinds." },
        { tag = "IMPROVED", title = "Cleaner overlays", text = "The watermark and the target HUD use a tidier layout with dimmer secondary text." },
        { tag = "NEW", title = "Loading-style startup intro", text = "The startup intro now plays like a loader: assets, modules, access check, then ACCESS GRANTED before the WARE slam. Click or press Space to skip it. Turn it off or preview it in Customize." },
        { tag = "NEW", title = "Auto Light Tap", text = "Every punch slides you a short distance in whichever direction you are moving. Light Tap Distance slider sets how far." },
        { tag = "IMPROVED", title = "60 Damage Punch", text = "Turns Auto Connect on with it. When you switch it off, Auto Connect goes off too unless you had it on already." },
        { tag = "NEW", title = "Blackout theme", text = "Near-black panels with a deep crimson accent, a more solid menu and tighter overlays. Every color can still be changed in Customize." },
        { tag = "IMPROVED", title = "Farm tab", text = "Rebuilt into two clean boxes. Farm and reset controls sit together and the six teleports are paired left and right." },
        { tag = "NEW", title = "Farm tab", text = "Loop Farm, six teleport spots and a Loop Reset with its own interval slider." },
        { tag = "NEW", title = "Weave Glide", text = "Sets how far a weave carries you. Pairs with Auto Weave." },
        { tag = "NEW", title = "Stomp Speed", text = "Speeds up your stomp animation by the multiplier you pick." },
        { tag = "IMPROVED", title = "Auto Weave", text = "Rebuilt. It now holds the weave, releases it, then weaves again. Weave Hold and Re-Weave Delay sliders control the timing." },
        { tag = "IMPROVED", title = "Kill Aura", text = "Rebuilt. It hits the nearest target in range, including knocked players, using the game's own attack sequence. Punch Interval and Range sliders, plus a keybind." },
        { tag = "NEW", title = "Crit Booster", text = "Fires a Heavy hit on every M1 click. Pairs well with normal combos if you want crits without going full rage." },
        { tag = "NEW", title = "60 Damage Punch", text = "Stacks a Heavy and extra hits on every M1. Turns off Crit Booster if it's on and vice versa, they can't run together." },
        { tag = "NEW", title = "Hitbox keybind", text = "Hitbox can now be toggled with a keybind, same style as Auto Weave." },
        { tag = "IMPROVED", title = "No Attack Delay moved", text = "Pulled it out of its own box and dropped it at the bottom of Combat where it makes more sense." },
        { tag = "REMOVED", title = "Combat Extras box", text = "Was empty, got rid of it." },
    },
}

Lib.Session = Lib.Session or { t0 = tick(), kills = 0, deaths = 0 }

do
    local Thanks = Tb.Cred:AddLeftGroupbox("thank you")
    Thanks:AddLabel("Thank you for using our scripts!")
    Thanks:AddLabel("We really appreciate every one of you.")
    Thanks:AddDivider()
    Thanks:AddLabel("Questions or inquiries? Reach out:")

    local Contact = Tb.Cred:AddRightGroupbox("contact")
    Contact:AddLabel("Discord: @9uvh")
    Contact:AddLabel("TikTok: @jssvelo")
    Contact:AddDivider()
    Contact:AddLabel("Discord: @y.hs")
    Contact:AddLabel("TikTok: @japanuarys")
    Contact:AddDivider()
    Contact:AddLabel("Discord: @tznfx")
    Contact:AddLabel("TikTok: @sgl_tt")
    Contact:AddDivider()
end

Lib.ToggleKeybind = Enum.KeyCode.M

Lib.Tips = {
    AutoConnectSingle = "Connects once per click and only when your own punch did not land, so the target never takes a double hit. Ignores Extra Hits. 60 Damage Punch still uses its own multi hit.",
    AutoConnectWindow = "Single Hit only. How long to wait for your own punch to land before Auto Connect steps in. Raise it if you still get double hits, lower it for a faster connect.",
    AutoStomp = "Fires a stomp hit on anyone who enters a ragdoll state near you. Triggers on crits, knockdowns, anything that ragdolls.",
    AutoWeave = "Holds the weave, releases it, then weaves again on a loop. Weave Hold sets how long each weave is held.",
    AutoLightTap = "Every punch slides you a little in whichever direction you are moving. If you are standing still it slides you forward.",
    LightTapDist = "How many studs each punch slides you.",
    WeaveGlide = "Sets how far a weave carries you. Turn it on, then use the slider below to pick the distance.",
    GlideDist = "How many studs a weave carries you.",
    StompSpeed = "Speeds up your stomp animation by the multiplier below.",
    StompSpeedAmt = "How much faster stomps play. 1 is normal speed.",
    KillAura = "Hits the nearest target in range over and over, including players who are knocked down.",
    KillAuraRange = "How close a target has to be, in studs, for Kill Aura to hit it.",
    KillAuraDelay = "Seconds between Kill Aura hits. Lower is faster.",
    LoopFarmLeft = "Keeps teleporting you back to the Left Spot every half second.",
    LoopReset = "Resets your character over and over on the interval below.",
    LoopResetDelay = "Seconds between each reset.",
    Hitbox = "Enlarges other players' hitboxes so your hits land more easily.",
    HitboxTeamCheck = "Leaves your teammates' hitboxes alone.",
    HitboxVis = "Shows a soft glow over the enlarged hitboxes, drawn on your screen only. Needs Hitbox turned on.",
    HitboxScaling = "Hitbox gets smaller/larger as you get farther/closer to people",
    HitboxSmart = "Turns the hitbox off for enemies that are ragdolled so your hits do not land on the ground.",
    PunchSpeed = "Speeds up your punch animations by the multiplier below.",
    ESPEnabled = "Highlights other players through walls. Master switch for every ESP option.",
    ESPNames = "Shows each player's name above them.",
    ESPHealth = "Shows each player's current health.",
    ESPDistance = "Shows how far away each player is.",
    ESPTeamCheck = "Hides ESP on your own teammates.",
    ESPBoxes = "Draws a 2D box around each player.",
    ESPSkeleton = "Draws each player's skeleton over their body.",
    ESPTracers = "Draws a line from the bottom of your screen to each player.",
    CrosshairEnabled = "Shows a custom crosshair in the middle of the screen.",
    HitMarkerEnabled = "Bursts an animated marker from the center of the screen when you damage a nearby player.",
    HitSoundEnabled = "Plays a sound when you land a hit. Needs a sound asset ID to be set in the script.",
    DamageNumbersEnabled = "Floats damage numbers over players you hit.",
    HudEnabled = "Shows the nearest player's name, distance and health at the top of the screen.",
    FOVEnabled = "Overrides your camera field of view with the slider below.",
    SensEnabled = "Multiplies your current camera speed by the slider below (2 = twice as fast). Turning it off puts your normal speed back.",
    StretchEnabled = "Stretches the screen, like playing on a stretched resolution.",
    FPSCap = "Removes the 60 fps limit. Needs an executor that supports it.",
    LowGraphics = "Strips workspace materials/effects for more FPS. Turn it off to restore everything.",
    Headless = "Hides your head and face on your own screen only. Other players still see them.",
    AutoServerHop = "Hops to a new server when the player count drops below the limit.",
    JoinLeaveNotify = "Pops up a message whenever a player joins or leaves.",
    SnowEnabled = "Falling snow behind the menu. Only shows while the menu is open.",
    CursorLight = "A soft light that follows your cursor across the menu.",
    LoadupCustom = "Pick your own color for the loadup screen. Off, it follows your saved Secondary Color.",
    ToggleNotify = "Shows a short notification whenever a feature is switched on or off.",
    StartupAnim = "Plays the WARE intro when the script starts. Click anywhere or press Space to skip it.",
    ChangelogOnStart = "Shows the What's New card every time the script starts.",
    ActiveFeatures = "Shows a live list of the features you have turned on in the top left.",
    PerformanceStats = "Shows ware.gg, fps, ping and player count in the top left.",
    RainbowAccent = "Cycles the accent through rainbow colors. Turn it off to return to your Secondary Color.",
    ConfigAutoload = "Loads the selected config automatically every time the script runs.",
    AwHold = "How long each weave is held before it is released, in seconds.",
    AwRe = "Pause between releasing a weave and starting the next one. 0 re-weaves on the next frame.",
    HitboxSize = "How big the enlarged hitboxes are.",
    PunchSpeedAmount = "How much faster punches play. 1 is normal speed.",
    ESPFillTrans = "How see-through the ESP highlight is.",
    ESPMaxDist = "Players farther away than this are hidden from ESP.",
    CrosshairSize = "Size of the crosshair.",
    HudRange = "How far away the target HUD looks for a player.",
    FOVAmount = "Camera field of view, in degrees.",
    StretchY = "Vertical squash. Lower values look more stretched.",
    StretchX = "Horizontal stretch.",
    AutoHopMinPlayers = "Auto Server Hop triggers when fewer players than this are in the server.",
    UIScaleSlider = "Makes the whole menu bigger or smaller.",
    GlowIntensity = "Strength of the moving edge glow, halo and top glow. 0 turns them off.",
    MenuTransparency = "How see-through the menu background is.",
    SnowAmount = "How many snowflakes fall.",
    SnowSpeed = "How fast the snow falls.",
    SmartWeaveMode = "On Start weaves as the punch begins. On End weaves when it finishes.",
}

Cs.PunchIds = {
    ["rbxassetid://18312333191"] = true,
    ["rbxassetid://18312335714"] = true,
    ["rbxassetid://18312338197"] = true,
    ["rbxassetid://18312340119"] = true,
    ["rbxassetid://18312344029"] = true,
    ["rbxassetid://18312346524"] = true,
    ["rbxassetid://18312348771"] = true,
    ["rbxassetid://18312351760"] = true,

    ["rbxassetid://18310967822"] = true, ["rbxassetid://18310970702"] = true,
    ["rbxassetid://18310973026"] = true, ["rbxassetid://18310975017"] = true,

    ["rbxassetid://127512977160307"] = true, ["rbxassetid://135774539795891"] = true,
    ["rbxassetid://115960862156822"] = true, ["rbxassetid://95603703561294"] = true,

    ["rbxassetid://17796387423"] = true, ["rbxassetid://17796396059"] = true,
    ["rbxassetid://17796400708"] = true, ["rbxassetid://17796403834"] = true,

    ["rbxassetid://18505422729"] = true, ["rbxassetid://18505426942"] = true,
    ["rbxassetid://18505434274"] = true, ["rbxassetid://18505438586"] = true,

    ["rbxassetid://133644735186079"] = true, ["rbxassetid://125149079379204"] = true,
    ["rbxassetid://111138172540993"] = true, ["rbxassetid://102473931093914"] = true,
    ["rbxassetid://124114889732707"] = true,

    ["rbxassetid://107594666855604"] = true, ["rbxassetid://129680957252630"] = true,
    ["rbxassetid://123893673278379"] = true, ["rbxassetid://119236227470274"] = true,

    ["rbxassetid://118018113917957"] = true, ["rbxassetid://84162080598157"] = true,
    ["rbxassetid://95252320300259"] = true, ["rbxassetid://95113216497447"] = true,
    ["rbxassetid://81288748969451"] = true,

    ["rbxassetid://18225202658"] = true, ["rbxassetid://18225205251"] = true,
    ["rbxassetid://18225207773"] = true, ["rbxassetid://18225209882"] = true,

    ["rbxassetid://17819438450"] = true, ["rbxassetid://17819441388"] = true,
    ["rbxassetid://17819444004"] = true, ["rbxassetid://17819446225"] = true,

    ["rbxassetid://18727703798"] = true, ["rbxassetid://18727707366"] = true,
    ["rbxassetid://18727714557"] = true, ["rbxassetid://18727718634"] = true,

    ["rbxassetid://112218016890309"] = true, ["rbxassetid://71802450278566"] = true,
    ["rbxassetid://102850795389083"] = true, ["rbxassetid://138416555206086"] = true,

    ["rbxassetid://18449063041"] = true, ["rbxassetid://18449117161"] = true,
    ["rbxassetid://18449123387"] = true, ["rbxassetid://18449126907"] = true,

    ["rbxassetid://111896738944342"] = true, ["rbxassetid://101090256110881"] = true,
    ["rbxassetid://102418908886798"] = true, ["rbxassetid://136340876457739"] = true,

    ["rbxassetid://104412637777994"] = true, ["rbxassetid://101706957764912"] = true,
    ["rbxassetid://134401777890063"] = true, ["rbxassetid://121954680778640"] = true,

    ["rbxassetid://77120630345751"] = true, ["rbxassetid://77801157174894"] = true,
    ["rbxassetid://101482656032045"] = true, ["rbxassetid://105597007571905"] = true,

    ["rbxassetid://73412921489465"] = true, ["rbxassetid://115908817432483"] = true,
    ["rbxassetid://118899666214225"] = true, ["rbxassetid://92008806798529"] = true,

    ["rbxassetid://136812492996797"] = true, ["rbxassetid://115960862156822"] = true,
    ["rbxassetid://97215462122722"] = true, ["rbxassetid://89871233555363"] = true,

    ["rbxassetid://90799242483027"] = true, ["rbxassetid://101925107649637"] = true,
    ["rbxassetid://130171939117315"] = true, ["rbxassetid://95389283155134"] = true,

    ["rbxassetid://18237364901"] = true, ["rbxassetid://18237367437"] = true,
    ["rbxassetid://18237370141"] = true, ["rbxassetid://18237372131"] = true,

    ["rbxassetid://80336307640487"] = true, ["rbxassetid://121525657293612"] = true,
    ["rbxassetid://115104393526701"] = true, ["rbxassetid://109943803449729"] = true,

    ["rbxassetid://18505552860"] = true, ["rbxassetid://18505556404"] = true,
    ["rbxassetid://18505562577"] = true, ["rbxassetid://18505567171"] = true,

    ["rbxassetid://105515511511146"] = true, ["rbxassetid://75919559499890"] = true,
    ["rbxassetid://101973719332286"] = true, ["rbxassetid://86501785021031"] = true,
    ["rbxassetid://134912365186925"] = true,

    ["rbxassetid://125011635565883"] = true, ["rbxassetid://84698183215014"] = true,
    ["rbxassetid://106648574139973"] = true, ["rbxassetid://71183929521859"] = true,

    ["rbxassetid://18560298329"] = true, ["rbxassetid://18560302933"] = true,
    ["rbxassetid://18560306596"] = true, ["rbxassetid://18560308985"] = true,

    ["rbxassetid://118265068045933"] = true, ["rbxassetid://84794370655054"] = true,
    ["rbxassetid://129385952863668"] = true, ["rbxassetid://125570999160464"] = true,

    ["rbxassetid://116773582590065"] = true, ["rbxassetid://90496463006644"] = true,
    ["rbxassetid://120193457081878"] = true, ["rbxassetid://131115048033327"] = true,

    ["rbxassetid://120694432102465"] = true, ["rbxassetid://71336094808734"] = true,
    ["rbxassetid://116752535859452"] = true, ["rbxassetid://110037616918075"] = true,

    ["rbxassetid://110647400435881"] = true, ["rbxassetid://73214729723030"] = true,
    ["rbxassetid://85390598363342"] = true, ["rbxassetid://130140954400139"] = true,

    ["rbxassetid://18595232026"] = true, ["rbxassetid://18595235406"] = true,
    ["rbxassetid://18595238995"] = true, ["rbxassetid://18595243255"] = true,

    ["rbxassetid://17897534830"] = true, ["rbxassetid://17897537731"] = true,
    ["rbxassetid://17897539689"] = true, ["rbxassetid://17897542782"] = true,

    ["rbxassetid://98630871832072"] = true, ["rbxassetid://91096072517303"] = true,
    ["rbxassetid://83081600185693"] = true, ["rbxassetid://95396839915011"] = true,

    ["rbxassetid://17899828468"] = true, ["rbxassetid://17899831034"] = true,
    ["rbxassetid://17899833872"] = true, ["rbxassetid://17899836330"] = true,

    ["rbxassetid://126389896277515"] = true, ["rbxassetid://131863668866185"] = true,
    ["rbxassetid://136098324194212"] = true, ["rbxassetid://124231527974218"] = true,

    ["rbxassetid://18954944140"] = true, ["rbxassetid://18954946115"] = true,
    ["rbxassetid://18954948859"] = true, ["rbxassetid://18954950742"] = true,

    ["rbxassetid://17819514587"] = true, ["rbxassetid://17819521569"] = true,
    ["rbxassetid://17819525673"] = true, ["rbxassetid://17819528611"] = true,

    ["rbxassetid://18505369007"] = true, ["rbxassetid://18505375021"] = true,
    ["rbxassetid://18505379546"] = true, ["rbxassetid://18505385921"] = true,

    ["rbxassetid://17873594894"] = true, ["rbxassetid://17873598713"] = true,
    ["rbxassetid://17873600617"] = true, ["rbxassetid://17873602770"] = true,

    ["rbxassetid://110819953019033"] = true, ["rbxassetid://133479661586679"] = true,
    ["rbxassetid://130632379864813"] = true, ["rbxassetid://124852292487292"] = true,

    ["rbxassetid://84751855486891"] = true, ["rbxassetid://127925398474391"] = true,
    ["rbxassetid://124345144280459"] = true, ["rbxassetid://136886275055357"] = true,

    ["rbxassetid://135569466582924"] = true, ["rbxassetid://82924212479879"] = true,
    ["rbxassetid://92086647416681"] = true, ["rbxassetid://92578226427732"] = true,

    ["rbxassetid://117086575301564"] = true, ["rbxassetid://112850513509426"] = true,
    ["rbxassetid://92148280902341"] = true, ["rbxassetid://134312356342791"] = true,
}
Cs.AtkIds = {}
for Id in pairs(Cs.PunchIds) do
    Cs.AtkIds[Id] = true
end
Cs.ActPri = {
    [Enum.AnimationPriority.Action] = true,
    [Enum.AnimationPriority.Action2] = true,
    [Enum.AnimationPriority.Action3] = true,
    [Enum.AnimationPriority.Action4] = true,
}
Cs.SkelPairs = {
    { "Head", "UpperTorso" },
    { "UpperTorso", "LowerTorso" },
    { "UpperTorso", "LeftUpperArm" }, { "LeftUpperArm", "LeftLowerArm" }, { "LeftLowerArm", "LeftHand" },
    { "UpperTorso", "RightUpperArm" }, { "RightUpperArm", "RightLowerArm" }, { "RightLowerArm", "RightHand" },
    { "LowerTorso", "LeftUpperLeg" }, { "LeftUpperLeg", "LeftLowerLeg" }, { "LeftLowerLeg", "LeftFoot" },
    { "LowerTorso", "RightUpperLeg" }, { "RightUpperLeg", "RightLowerLeg" }, { "RightLowerLeg", "RightFoot" },
}
Cs.FeatList = {
    { "AutoWeave", "Auto Weave", "AutoWeaveKey" },
    { "SmartWeave", "Smart Weave", "SmartWeaveKey" },
    { "AntiWeave", "Anti Weave", "AntiWeaveKey" },
    { "WeaveGlide", "Weave Glide" },
    { "StompSpeed", "Stomp Speed" },
    { "KillAura", "Kill Aura", "KillAuraKey" },
    { "Hitbox", "Hitbox" },
    { "PunchSpeed", "Punch Speed" },
    { "AutoLightTap", "Auto Light Tap" },
    { "ESPEnabled", "ESP" },
    { "CrosshairEnabled", "Crosshair" },
    { "HudEnabled", "Target HUD" },
    { "FOVEnabled", "Custom FOV" },
    { "SensEnabled", "Camera Sens" },
    { "StretchEnabled", "Stretch Res" },
    { "AutoServerHop", "Auto Hop" },
}
Cs.MaxFlake = 200
Cs.DragThr = 8
Cs.HitVol = 0.6
Cs.HitSnd = ""
Cs.DefWalk = 16
Cs.DefFov = Ware.Cam.FieldOfView
Cs.SwModes = { "On Start", "On End" }
Cs.StompIds = { ["rbxassetid://17837722603"] = true, ["rbxassetid://18362264385"] = true }
Cs.FarmSpots = {
    left = CFrame.new(-83, 5, -5),
    right = CFrame.new(-74, 5, -4),
    leftV2 = CFrame.new(-34, 5, -5),
    rightV2 = CFrame.new(-26, 5, -4),
    leftOutside = CFrame.new(-185, 5, -167),
    rightOutside = CFrame.new(-189, 5, -172),
}
Cs.LimbOrder = {
    "UpperTorso",
    "LowerTorso",
    "Head",
    "RightUpperArm",
    "LeftUpperArm",
    "RightHand",
    "LeftHand",
    "RightFoot",
    "LeftFoot",
}
St.AwOn = false
St.AwHold = 0.22
St.AwRe = 0
St.GlOn = false
St.GlDist = 2.5
St.SsOn = false
St.SsMul = 1.9
St.FmOn = false
St.RsOn = false
St.RsDelay = 2.3
St.HbOn = false
St.HbSz = 5
St.HbTrans = 1
St.HbLoop = 0
St.HbTeam = false
St.HbSmart = false
St.HbScale = false
St.HbVis = false
St.PsOn = false
St.PsMul = 1.7
St.LtOn = false
St.LtDist = 3
St.SwOn = false
St.SwDelay = 0
St.SwMode = "On Start"
St.AnOn = false
St.NcdOn = false
St.AcOn = false
St.AcRange = 50
St.AcDelay = 0
St.AcExtra = 1
St.AcSingle = false
St.AcWindow = 0.3
St.AsOn = false
St.KaOn = false
St.KaRange = 12
St.KaDelay = 0.25
St.CbOn = false
St.Cb2On = false
St.Cb2Extra = 3
St.EspOn = false
St.EspNames = false
St.EspHp = false
St.EspDist = false
St.EspTeam = false
St.EspBox = false
St.EspSkel = false
St.EspTrace = false
St.EspFill = 0.5
St.EspMax = 1000
St.ChOn = false
St.ChSz = 8
St.HmOn = false
St.HsOn = false
St.DmgOn = false
St.HudOn = false
St.HudRange = 50
St.FovOn = false
St.FovAmt = Cs.DefFov
St.SensOn = false
St.SensMul = 1
St.StrOn = false
St.StrX = 1
St.StrY = 0.65
St.FpsCap = false
St.LowGfx = false
St.HlOn = false
St.HopOn = false
St.HopMin = 5
St.JoinNt = false
St.SnOn = true
St.SnCount = 80
St.SnSpeed = 1
St.UiVis = true
St.FeatOn = false
St.PerfOn = false
St.RainOn = false
Rt.EspMap = {}
Rt.HbAdorn = {}
Rt.RecentAtk = {}
Rt.EnemyHp = {}
Rt.AwThread = nil
Rt.HbThread = nil
Rt.AnimConns = {}
Rt.LtLast = 0
Rt.LtMover = nil
Rt.AnConns = {}
Rt.AsConns = {}
Rt.AsCd = {}
Rt.FeatRows = {}
Rt.Flakes = {}
Rt.HlSaved = {}
Rt.LowParts = {}
Rt.LowFx = {}
Rt.LowConn = nil
Rt.SensBase = nil
Rt.SensLast = nil
Rt.Ugs = nil
Rt.RainHue = 0
Rt.SnowRng = Random.new()
Rt.CollideSnap = setmetatable({}, { __mode = "k" })
Rt.LastSnap = 0
Rt.MyLastAtk = 0
Rt.AcSeq = 0
Rt.RageSeq = 0
Rt.WeaveGuard = 0
Rt.HmLast = 0
Rt.SnowT = 0
Rt.FeatAcc = 0
Rt.HlAcc = 0
Rt.WmFrames = 0
Rt.WmLastT = tick()
Rt.WmFps = 0
Rt.AcInput = nil
Rt.AcInst = false
Rt.AcRng = Random.new()
Rt.AsRng = Random.new()
Rt.KaConn = nil
Rt.KaLast = 0
Rt.CbConn = nil
Rt.Cb2Conn = nil
Rt.Cb2AcAuto = false
Rt.AcLast = 0
Rt.NcdMod = nil
Rt.AtkMode = nil
Rt.AtkCn = nil
Rt.AtkChar = nil
Rt.CombatRe = nil
Rt.Weave = nil
Rt.Swing = nil
Rt.HitReport = nil
Rt.OnHit = nil
Rt.AwGen = 0
Rt.AwSent = false
Rt.KaGen = 0
Rt.VxAs = nil
Rt.VxAsTry = 0
Rt.VxSeqN = 0
Rt.GlSeq = 0
Rt.GlConn = nil
Rt.GlChar = nil
Rt.GlHrp = nil
Rt.SsConn = nil
Rt.FmGen = 0
Rt.RsGen = 0

function Fn.Rpath()
    local Ok, Re = pcall(function()
        return Sv.RS.Remotes.CombatService.RE
    end)
    if not Ok or not Re then
        return false
    end
    Rt.CombatRe = Re
    Rt.Weave = Re:FindFirstChild("Weave")
    Rt.Swing = Re:FindFirstChild("Swing")
    Rt.HitReport = Re:FindFirstChild("HitReport")
    return true
end

function Fn.Wv()
    if not (Rt.Weave and Rt.Weave.Parent) then
        Fn.Rpath()
    end
    return Rt.Weave
end

function Fn.Swing()
    if not (Rt.Swing and Rt.Swing.Parent) then
        Fn.Rpath()
    end
    return Rt.Swing
end

function Fn.Hr()
    if not (Rt.HitReport and Rt.HitReport.Parent) then
        Fn.Rpath()
    end
    return Rt.HitReport
end

function Fn.NextAc()
    Rt.AcSeq = Rt.AcSeq + 1
    return Rt.AcSeq
end

function Fn.NextRg()
    Rt.RageSeq = Rt.RageSeq + 1
    if Rt.RageSeq > 100000 then
        Rt.RageSeq = 1
    end
    return Rt.RageSeq
end

Fn.Rpath()

function Fn.SamePty(Plr)
    -- its party not teams
    local Mine = Ware.Plr:GetAttribute("PartyOwner") or 0
    if Mine == 0 then
        return false
    end
    return (Plr:GetAttribute("PartyOwner") or 0) == Mine
end

function Fn.Near(Range)
    Range = math.clamp(tonumber(Range) or 50, 1, 1e6)
    local _, _, Hrp = Cx.GetChar()
    if not Hrp then
        return nil
    end
    local Best, BestD = nil, Range
    for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
        if Plr ~= Ware.Plr then
            local Char = Plr.Character
            local Thrp = Char and Char:FindFirstChild("HumanoidRootPart")
            local Thum = Char and Char:FindFirstChildOfClass("Humanoid")
            if Thrp and Thum and Thum.Health > 0 then
                local D = (Thrp.Position - Hrp.Position).Magnitude
                if D <= BestD then
                    BestD = D
                    Best = Char
                end
            end
        end
    end
    return Best
end

function Fn.Downed(Char)
    if not Char then
        return false
    end
    return Char:GetAttribute("Knocked") == true
end

function Fn.SmartDown(Plr)
    if not St.HbSmart then
        return false
    end
    return Fn.Downed(Plr.Character)
end

function Fn.Punch(Track)
    return Track and Track.Animation and Cs.PunchIds[Track.Animation.AnimationId] or false
end

function Fn.FireWv()
    if not St.SwOn or Lib.Unloaded then
        return
    end
    local Weave = Fn.Wv()
    if Weave then
        pcall(function()
            Weave:FireServer(true)
        end)
    end
end

function Fn.LtSlide()
    local Now = os.clock()
    if Now - Rt.LtLast < 0.08 then
        return
    end
    Rt.LtLast = Now
    local Char, Hum, Hrp = Cx.GetChar()
    if not (Char and Hum and Hrp) or Hum.Health <= 0 then
        return
    end
    if Char:GetAttribute("Knocked") == true or Char:GetAttribute("Ragdoll") == true then
        return
    end
    local Dist = tonumber(St.LtDist) or 3
    local Dir = Hum.MoveDirection * Vector3.new(1, 0, 1)
    if Dir.Magnitude < 0.1 then
        Dir = Hrp.CFrame.LookVector * Vector3.new(1, 0, 1)
    end
    if Dist < 0.3 or Dir.Magnitude < 0.1 then
        return
    end
    if Rt.LtMover then
        pcall(function()
            Rt.LtMover:Destroy()
        end)
    end
    local Bv = Instance.new("BodyVelocity")
    Bv.Name = "WareLightTap"
    Bv.MaxForce = Vector3.new(100000, 0, 100000)
    Bv.Velocity = Dir.Unit * (Dist / 0.12)
    Bv.Parent = Hrp
    Rt.LtMover = Bv
    task.delay(0.12, function()
        if Rt.LtMover == Bv then
            Rt.LtMover = nil
        end
        pcall(function()
            Bv:Destroy()
        end)
    end)
end

Cx.AddCl(function()
    St.LtOn = false
    if Rt.LtMover then
        pcall(function()
            Rt.LtMover:Destroy()
        end)
        Rt.LtMover = nil
    end
end)

function Fn.HkPunch(Char)
    local Hum = Char:WaitForChild("Humanoid", 10)
    if not Hum then
        return
    end
    local Animator = Hum:WaitForChild("Animator", 10)
    if not Animator then
        return
    end
    local Conn = Animator.AnimationPlayed:Connect(function(Track)
        if Fn.Punch(Track) then
            if St.LtOn then
                Fn.LtSlide()
            end
            if St.KaOn then
                Track:AdjustSpeed(3.5)
            elseif St.PsOn then
                Track:AdjustSpeed(St.PsMul)
            end
            if St.SwOn then
                if St.SwMode == "On End" then
                    local StopConn
                    StopConn = Track.Stopped:Connect(function()
                        StopConn:Disconnect()
                        task.delay(St.SwDelay, Fn.FireWv)
                    end)
                else
                    task.delay(St.SwDelay / math.max(Track.Speed, 0.1), Fn.FireWv)
                end
            end
        end
    end)
    Rt.AnimConns[#Rt.AnimConns + 1] = Conn
end

function Fn.HkMyAnim(Char)
    task.spawn(function()
        local Hum = Char:WaitForChild("Humanoid", 10)
        if Hum then
            Cx.Cnnct(Hum.Died, function()
                Lib.Session.deaths = (Lib.Session.deaths or 0) + 1
            end)
        end
        local Animator = Hum and Hum:WaitForChild("Animator", 10)
        if not Animator then
            return
        end
        Cx.Cnnct(Animator.AnimationPlayed, function(Track)
            local Id = Track.Animation and Track.Animation.AnimationId
            if (Id and Cs.AtkIds[Id]) or Cs.ActPri[Track.Priority] then
                Rt.MyLastAtk = tick()
            end
        end)
    end)
end

function Fn.HkEnemy(Plr, Char)
    local Hum = Char:WaitForChild("Humanoid", 5)
    if not Hum then
        return
    end
    local Animator = Hum:WaitForChild("Animator", 5)
    if not Animator then
        return
    end
    Rt.EnemyHp[Plr] = Hum.Health
    Cx.Cnnct(Animator.AnimationPlayed, function(Track)
        local Id = Track.Animation and Track.Animation.AnimationId
        if Id and Cs.AtkIds[Id] then
            Rt.RecentAtk[Plr] = tick()
        end
    end)
    Cx.Cnnct(Hum.HealthChanged, function(NewHp)
        local Dmg = (Rt.EnemyHp[Plr] or NewHp) - NewHp
        Rt.EnemyHp[Plr] = NewHp
        if Dmg <= 0 then
            return
        end
        local _, _, Hrp = Cx.GetChar()
        local Thrp = Char:FindFirstChild("HumanoidRootPart")
        if not Hrp or not Thrp then
            return
        end
        local Off = Thrp.Position - Hrp.Position
        if Off.Magnitude > 13 then
            return
        end
        if tick() - Rt.MyLastAtk > 0.75 then
            return
        end
        if Off.Magnitude > 1 and Hrp.CFrame.LookVector:Dot(Off.Unit) < 0.15 then
            return
        end
        if Rt.OnHit then
            Rt.OnHit(Plr, Dmg)
        end
    end)
    Cx.Cnnct(Hum.Died, function()
        local Tag = Hum:FindFirstChild("creator")
        if Tag and Tag:IsA("ObjectValue") and Tag.Value then
            if Tag.Value == Ware.Plr then
                Lib.Session.kills = (Lib.Session.kills or 0) + 1
            end
            return
        end
        local _, _, Hrp = Cx.GetChar()
        local Thrp = Char:FindFirstChild("HumanoidRootPart")
        if not (Hrp and Thrp) then
            return
        end
        if (Hrp.Position - Thrp.Position).Magnitude > 14 or tick() - Rt.MyLastAtk > 1.5 then
            return
        end
        for Other, T in pairs(Rt.RecentAtk) do
            if Other ~= Plr and Other.Character and tick() - T < tick() - Rt.MyLastAtk then
                local Ohrp = Other.Character:FindFirstChild("HumanoidRootPart")
                if Ohrp and (Ohrp.Position - Thrp.Position).Magnitude <= 14 then
                    return
                end
            end
        end
        Lib.Session.kills = (Lib.Session.kills or 0) + 1
    end)
end

function Fn.WatchEn(Plr)
    if Plr == Ware.Plr then
        return
    end
    if Plr.Character then
        task.spawn(Fn.HkEnemy, Plr, Plr.Character)
    end
    Cx.Cnnct(Plr.CharacterAdded, function(Char)
        task.spawn(Fn.HkEnemy, Plr, Char)
    end)
end

if Ware.Plr.Character then
    task.spawn(Fn.HkPunch, Ware.Plr.Character)
    Fn.HkMyAnim(Ware.Plr.Character)
end
Cx.Cnnct(Ware.Plr.CharacterAdded, function(Char)
    task.spawn(Fn.HkPunch, Char)
    Fn.HkMyAnim(Char)
end)
for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
    Fn.WatchEn(Plr)
end
Cx.Cnnct(Sv.Players.PlayerAdded, Fn.WatchEn)
Cx.Cnnct(Sv.Players.PlayerRemoving, function(Plr)
    Rt.RecentAtk[Plr] = nil
    Rt.EnemyHp[Plr] = nil
    if Fn.KillEsp then
        Fn.KillEsp(Plr)
    end
end)

do
    local Mob = Instance.new("ScreenGui")
    Mob.Name = Cx.Gn.Mobile
    Mob.ResetOnSpawn = false
    Mob.IgnoreGuiInset = true
    Mob.DisplayOrder = 999
    Cx.ParentUi(Mob)
    Ui.Mobile = Mob

    local buh = Instance.new("TextButton")
    buh.Name = "ToggleBox"
    buh.Size = UDim2.fromOffset(65, 55)
    buh.Position = UDim2.new(0, 20, 0.5, -27)
    buh.BackgroundColor3 = Color3.fromRGB(8, 8, 11)
    buh.TextColor3 = Color3.fromRGB(255, 255, 255)
    buh.Text = "CLOSE"
    buh.TextSize = 15
    buh.Font = Enum.Font.GothamBold
    buh.BorderSizePixel = 0
    buh.Active = true
    buh.Visible = Sv.UIS.TouchEnabled
    buh.Parent = Mob
    Ui.MobBuh = buh

    local Cr = Instance.new("UICorner")
    Cr.CornerRadius = UDim.new(0, 3)
    Cr.Parent = buh

    local Sk = Instance.new("UIStroke")
    Sk.Color = Color3.fromRGB(198, 28, 48)
    Sk.Thickness = 1.5
    Sk.Parent = buh

    Rt.MobDrag = false
    Rt.MobMoved = false
    Rt.MobDragIn = nil
    Rt.MobDrag0 = nil
    Rt.MobPos0 = nil

    function Fn.SetUiVis(Vis)
        if St.UiVis == Vis then
            return
        end
        St.UiVis = Vis
        if Ware.Win.Toggle then
            Ware.Win:Toggle()
        elseif Ware.Win.SetVisible then
            Ware.Win:SetVisible(Vis)
        end
        buh.Text = Vis and "CLOSE" or "OPEN"
    end

    buh.InputBegan:Connect(function(Inp)
        if Inp.UserInputType == Enum.UserInputType.MouseButton1
            or Inp.UserInputType == Enum.UserInputType.Touch then
            Rt.MobDrag = true
            Rt.MobMoved = false
            Rt.MobDrag0 = Inp.Position
            Rt.MobPos0 = buh.Position
            Inp.Changed:Connect(function()
                if Inp.UserInputState == Enum.UserInputState.End then
                    Rt.MobDrag = false
                end
            end)
        end
    end)

    buh.InputChanged:Connect(function(Inp)
        if Inp.UserInputType == Enum.UserInputType.MouseMovement
            or Inp.UserInputType == Enum.UserInputType.Touch then
            Rt.MobDragIn = Inp
        end
    end)

    Cx.Cnnct(Sv.UIS.InputChanged, function(Inp)
        if Rt.MobDrag and Inp == Rt.MobDragIn then
            local Dlt = Inp.Position - Rt.MobDrag0
            if math.abs(Dlt.X) > Cs.DragThr or math.abs(Dlt.Y) > Cs.DragThr then
                Rt.MobMoved = true
            end
            buh.Position = UDim2.new(
                Rt.MobPos0.X.Scale,
                Rt.MobPos0.X.Offset + Dlt.X,
                Rt.MobPos0.Y.Scale,
                Rt.MobPos0.Y.Offset + Dlt.Y
            )
        end
    end)

    buh.Activated:Connect(function()
        if Rt.MobMoved then
            Rt.MobMoved = false
            return
        end
        Fn.SetUiVis(not St.UiVis)
    end)

    Cx.AddCl(function()
        if Ui.Mobile then
            Ui.Mobile:Destroy()
            Ui.Mobile = nil
            Ui.MobBuh = nil
        end
    end)
end

function Fn.ClearAn()
    for dih, C in ipairs(Rt.AnConns) do
        pcall(function()
            C:Disconnect()
        end)
    end
    table.clear(Rt.AnConns)
end

function Fn.KillStun(Model)
    if not Model then
        return
    end
    if Model:GetAttribute("WeaveStun") then
        Rt.WeaveGuard = tick() + 1
        pcall(function()
            Model:SetAttribute("WeaveStun", false)
        end)
    end
    local Stun = Model:FindFirstChild("WeaveStun")
    if Stun then
        pcall(function()
            Stun:Destroy()
        end)
    end
end

function Fn.HkAnModel(Model)
    if St.AnOn then
        Fn.KillStun(Model)
    end
    Rt.AnConns[#Rt.AnConns + 1] = Model.ChildAdded:Connect(function(Child)
        if St.AnOn and Child.Name == "WeaveStun" then
            pcall(function()
                Child:Destroy()
            end)
        end
    end)
    Rt.AnConns[#Rt.AnConns + 1] = Model:GetAttributeChangedSignal("WeaveStun"):Connect(function()
        if St.AnOn and Model:GetAttribute("WeaveStun") then
            Rt.WeaveGuard = tick() + 1
            pcall(function()
                Model:SetAttribute("WeaveStun", false)
            end)
        end
    end)
end

function Fn.ConnAn()
    Fn.ClearAn()
    local Live = workspace:FindFirstChild("Live")
    if not Live then
        Rt.AnConns[#Rt.AnConns + 1] = workspace.ChildAdded:Connect(function(Ch)
            if Ch.Name == "Live" then
                task.defer(Fn.ConnAn)
            end
        end)
        return
    end
    Rt.AnConns[#Rt.AnConns + 1] = Live.ChildAdded:Connect(function(Ch)
        if Ch.Name == Ware.Plr.Name then
            task.defer(Fn.ConnAn)
        end
    end)
    local Model = Live:FindFirstChild(Ware.Plr.Name)
    if Model then
        Fn.HkAnModel(Model)
    end
end

function Fn.IsRag(Hum)
    local S = Hum:GetState()
    return S == Enum.HumanoidStateType.Ragdoll
        or S == Enum.HumanoidStateType.Physics
        or S == Enum.HumanoidStateType.FallingDown
        or S == Enum.HumanoidStateType.PlatformStanding
end

-- ===== ported from Vantyx: Auto Weave, Kill Aura, Weave Glide, Stomp Speed, Farm =====
function Fn.VxAtk()
    local As = Rt.VxAs
    if As and As.Active then
        return As.Active
    end
    if tick() - Rt.VxAsTry < 5 then
        return nil
    end
    Rt.VxAsTry = tick()
    local Ok, Mod = pcall(function()
        local Client = Sv.RS:FindFirstChild("Client")
        local Folder = Client and Client:FindFirstChild("Combat")
        local Mo = Folder and Folder:FindFirstChild("AttackState")
        return Mo and require(Mo)
    end)
    if Ok and type(Mod) == "table" then
        Rt.VxAs = Mod
    end
    if not Rt.VxAs then
        pcall(function()
            local Grs = getrunningscripts or get_running_scripts
            if Grs then
                for dih, Scr in ipairs(Grs()) do
                    if Scr.Name == "AttackState" then
                        local M = require(Scr)
                        if type(M) == "table" and M.Active then
                            Rt.VxAs = M
                            break
                        end
                    end
                end
            end
        end)
    end
    if not Rt.VxAs then
        pcall(function()
            local Gc = getgc or get_gc
            if Gc then
                for dih, V in ipairs(Gc(true)) do
                    if type(V) == "table" and rawget(V, "Active") and rawget(V, "Seq") ~= nil then
                        Rt.VxAs = { Active = V }
                        break
                    end
                end
            end
        end)
    end
    return Rt.VxAs and Rt.VxAs.Active or nil
end

function Fn.VxSeq()
    local Active = Fn.VxAtk()
    if Active then
        Active.Seq = (tonumber(Active.Seq) or 0) + 1
        Rt.VxSeqN = Active.Seq
        return Active.Seq
    end
    Rt.VxSeqN = (Rt.VxSeqN or 0) + 1
    return Rt.VxSeqN
end

function Fn.VxReady()
    return (Fn.Wv() and Fn.Swing() and Fn.Hr()) and true or false
end

function Fn.VxWeave(On)
    local Weave = Fn.Wv()
    if not Weave then
        return false
    end
    return pcall(function()
        Weave:FireServer(On and true or false)
    end)
end

function Fn.VxPart(Model)
    for dih, N in ipairs(Cs.LimbOrder) do
        local P = Model:FindFirstChild(N)
        if P and P:IsA("BasePart") then
            return P
        end
    end
    return Model:FindFirstChild("HumanoidRootPart")
        or Model:FindFirstChild("UpperTorso")
        or Model:FindFirstChild("Torso")
        or Model.PrimaryPart
end

function Fn.VxTargets(Range)
    local Char, _, Hrp = Cx.GetChar()
    if not Hrp then
        return {}
    end
    local Out, Seen = {}, {}
    local function Consider(Model)
        if not Model or not Model:IsA("Model") or Model == Char or Seen[Model] then
            return
        end
        local H = Model:FindFirstChildOfClass("Humanoid")
        if not H or H.Health <= 0 then
            return
        end
        local Part = Fn.VxPart(Model)
        if not Part then
            return
        end
        local D = (Part.Position - Hrp.Position).Magnitude
        if D > Range then
            return
        end
        Seen[Model] = true
        Out[#Out + 1] = { Char = Model, Part = Part, Dist = D }
    end
    local Live = workspace:FindFirstChild("Live")
    if Live then
        for dih, Ch in ipairs(Live:GetChildren()) do
            Consider(Ch)
        end
    end
    for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
        if Plr ~= Ware.Plr then
            Consider(Plr.Character)
        end
    end
    table.sort(Out, function(A, B)
        return A.Dist < B.Dist
    end)
    return Out
end

function Fn.VxSwingHit(Part)
    local Swing, Hr = Fn.Swing(), Fn.Hr()
    if not (Swing and Hr and Part) then
        return false
    end
    local Seq = Fn.VxSeq()
    local Ok = pcall(function()
        Swing:FireServer(Seq, "Attack", "RightHand")
    end)
    if not Ok then
        return false
    end
    task.wait(0.01)
    return pcall(function()
        Hr:FireServer(Seq, Part, Part.Position)
    end)
end

function Fn.SetAw(On)
    Rt.AwGen = Rt.AwGen + 1
    local Gen = Rt.AwGen
    if Rt.AwSent then
        Rt.AwSent = false
        Fn.VxWeave(false)
    end
    if not On then
        return
    end
    Rt.AwThread = task.spawn(function()
        while St.AwOn and Rt.AwGen == Gen and not Lib.Unloaded do
            if Fn.VxReady() then
                Rt.AwSent = true
                Fn.VxWeave(true)
                task.wait(St.AwHold)
                if not St.AwOn or Rt.AwGen ~= Gen then
                    break
                end
                Fn.VxWeave(false)
                Rt.AwSent = false
                if St.AwRe > 0 then
                    task.wait(St.AwRe)
                else
                    Sv.Run.Heartbeat:Wait()
                end
            else
                task.wait()
            end
        end
    end)
end

function Fn.GlMover(Child)
    if not Child or not Child:IsA("BodyPosition") then
        return false
    end
    if Child.Name == "SwingMove" or Child.Name == "HeavyAttack" then
        return false
    end
    if Child.Name == "WeaveMove" then
        return true
    end
    local Life = Child:GetAttribute("Lifetime")
    if Life == 11 or tonumber(Child:GetAttribute("m")) == 1 then
        return (tonumber(Child.P) or 0) >= 100
    end
    return false
end

function Fn.GlFit(Child)
    if not St.GlOn or not Fn.GlMover(Child) then
        return
    end
    local Char = Ware.Plr.Character
    local Hrp = Char and Char:FindFirstChild("HumanoidRootPart")
    if not Hrp or Child.Parent ~= Hrp then
        return
    end
    local Dir = Child.Position - Hrp.Position
    if Dir.Magnitude <= 1e-4 then
        return
    end
    pcall(function()
        Child.Position = Hrp.Position + Dir.Unit * St.GlDist
    end)
end

function Fn.GlApply(Char)
    Rt.GlSeq = Rt.GlSeq + 1
    if Rt.GlConn then
        pcall(function()
            Rt.GlConn:Disconnect()
        end)
        Rt.GlConn = nil
    end
    Rt.GlChar, Rt.GlHrp = nil, nil
    if not Char then
        return
    end
    local Hrp = Char:FindFirstChild("HumanoidRootPart") or Char:WaitForChild("HumanoidRootPart", 3)
    if not Hrp then
        return
    end
    Rt.GlChar, Rt.GlHrp = Char, Hrp
    for dih, Ch in ipairs(Hrp:GetChildren()) do
        Fn.GlFit(Ch)
    end
    Rt.GlConn = Hrp.ChildAdded:Connect(function(Ch)
        pcall(Fn.GlFit, Ch)
    end)
end

function Fn.IsStomp(Track)
    if not Track or not Track.Animation then
        return false
    end
    local Id = string.lower(tostring(Track.Animation.AnimationId or ""))
    if Cs.StompIds[Id] then
        return true
    end
    local Active = Fn.VxAtk()
    if type(Active) == "table" and Active.Stomping and Active.CurrentAction == Track then
        Cs.StompIds[Id] = true
        return true
    end
    return false
end

function Fn.SsApply(Char)
    if Rt.SsConn then
        pcall(function()
            Rt.SsConn:Disconnect()
        end)
        Rt.SsConn = nil
    end
    if not St.SsOn or not Char then
        return
    end
    local Hum = Char:FindFirstChildOfClass("Humanoid")
    if not Hum then
        return
    end
    Rt.SsConn = Hum.AnimationPlayed:Connect(function(Track)
        if St.SsOn and Fn.IsStomp(Track) then
            pcall(function()
                Track:AdjustSpeed(St.SsMul)
            end)
        end
    end)
end

function Fn.TpTo(CF)
    local _, _, Hrp = Cx.GetChar()
    if Hrp and CF then
        Hrp.CFrame = CF
    end
end

function Fn.LoopFarm(On)
    Rt.FmGen = Rt.FmGen + 1
    if not On then
        return
    end
    local Gen = Rt.FmGen
    task.spawn(function()
        while St.FmOn and Rt.FmGen == Gen and not Lib.Unloaded do
            Fn.TpTo(Cs.FarmSpots.left)
            task.wait(0.5)
        end
    end)
end

function Fn.LoopReset(On)
    Rt.RsGen = Rt.RsGen + 1
    if not On then
        return
    end
    local Gen = Rt.RsGen
    task.spawn(function()
        while St.RsOn and Rt.RsGen == Gen and not Lib.Unloaded do
            local _, Hum = Cx.GetChar()
            if Hum then
                Hum.Health = 0
            end
            task.wait(St.RsDelay)
        end
    end)
end

Cx.Cnnct(Ware.Plr.CharacterAdded, function(Char)
    if St.AwOn then
        Fn.SetAw(true)
    end
    if St.GlOn then
        Fn.GlApply(Char)
    end
    if St.SsOn then
        Fn.SsApply(Char)
    end
end)

Cx.Cnnct(Ware.Plr.CharacterRemoving, function()
    Rt.GlSeq = Rt.GlSeq + 1
    if Rt.GlConn then
        pcall(function()
            Rt.GlConn:Disconnect()
        end)
        Rt.GlConn = nil
    end
end)

Cx.Cnnct(Sv.Run.Heartbeat, function()
    if not St.SsOn then
        return
    end
    local _, Hum = Cx.GetChar()
    local An = Hum and Hum:FindFirstChildOfClass("Animator")
    if not An then
        return
    end
    for dih, T in ipairs(An:GetPlayingAnimationTracks()) do
        if Fn.IsStomp(T) then
            pcall(function()
                T:AdjustSpeed(St.SsMul)
            end)
        end
    end
end)

task.spawn(function()
    while not Lib.Unloaded do
        task.wait(5)
        if St.GlOn and Rt.GlHrp and (not Rt.GlConn or not Rt.GlHrp.Parent) then
            Fn.GlApply(Ware.Plr.Character)
        end
    end
end)

Cx.AddCl(function()
    St.GlOn = false
    St.SsOn = false
    St.FmOn = false
    St.RsOn = false
    Rt.FmGen = Rt.FmGen + 1
    Rt.RsGen = Rt.RsGen + 1
    pcall(Fn.SetAw, false)
    pcall(Fn.GlApply, nil)
    pcall(Fn.SsApply, nil)
end)

do
    local WvBox = Ui.Wv
    local AwToggle = WvBox:AddToggle("AutoWeave", {
        Text = "Auto Weave",
        Default = false,
        Callback = function(V)
            St.AwOn = V
            Fn.SetAw(V)
        end,
    })
    AwToggle:AddKeyPicker("AutoWeaveKey", {
        Default = "T",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Auto Weave",
        NoUI = false,
    })
    WvBox:AddSlider("AwHold", {
        Text = "Weave Hold",
        Default = 0.22,
        Min = 0.05,
        Max = 0.5,
        Rounding = 2,
        Suffix = "s",
        Callback = function(V)
            St.AwHold = V
        end,
    })
    WvBox:AddSlider("AwRe", {
        Text = "Re-Weave Delay",
        Default = 0,
        Min = 0,
        Max = 0.2,
        Rounding = 2,
        Suffix = "s",
        Callback = function(V)
            St.AwRe = V
        end,
    })
    WvBox:AddToggle("WeaveGlide", {
        Text = "Weave Glide",
        Default = false,
        Callback = function(V)
            St.GlOn = V
            if V then
                Fn.GlApply(Ware.Plr.Character)
            end
        end,
    })
    WvBox:AddSlider("GlideDist", {
        Text = "Weave Glide Value",
        Default = 2.5,
        Min = 1,
        Max = 8,
        Rounding = 1,
        Suffix = " studs",
        Callback = function(V)
            St.GlDist = V
        end,
    })
    WvBox:AddDivider()

    WvBox:AddToggle("AntiWeave", {
        Text = "Anti Weave",
        Default = false,
        Tooltip = "removes WeaveStun the moment it's applied to you",
        Callback = function(V)
            St.AnOn = V
        end,
    }):AddKeyPicker("AntiWeaveKey", {
        Default = "H",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Anti Weave",
        NoUI = false,
    })

    WvBox:AddDivider()

    WvBox:AddToggle("SmartWeave", {
        Text = "Smart Weave",
        Default = false,
        Tooltip = "weaves automatically when you punch",
        Callback = function(V)
            St.SwOn = V
        end,
    }):AddKeyPicker("SmartWeaveKey", {
        Default = "G",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Smart Weave",
        NoUI = false,
    })

    WvBox:AddSegmented("SmartWeaveMode", {
        Values = Cs.SwModes,
        Default = 1,
        Text = "Timing",
        Callback = function(V)
            St.SwMode = V
        end,
    })
end

task.defer(Fn.ConnAn)

Cx.Cnnct(Sv.Run.Heartbeat, function()
    if not St.AnOn then
        return
    end
    local Char, Hum = Cx.GetChar()
    if not Char or not Hum then
        return
    end
    if Fn.IsRag(Hum) then
        Rt.WeaveGuard = 0
        return
    end
    if tick() < Rt.WeaveGuard then
        for Part, Can in pairs(Rt.CollideSnap) do
            if Part.Parent and Can and not Part.CanCollide then
                Part.CanCollide = true
            end
        end
    elseif tick() - Rt.LastSnap > 0.2 then
        Rt.LastSnap = tick()
        for dih, Part in ipairs(Char:GetDescendants()) do
            if Part:IsA("BasePart") then
                Rt.CollideSnap[Part] = Part.CanCollide
            end
        end
    end
end)

task.spawn(function()
    while not Lib.Unloaded do
        if St.AnOn then
            local Live = workspace:FindFirstChild("Live")
            Fn.KillStun(Live and Live:FindFirstChild(Ware.Plr.Name))
        end
        task.wait(0.15)
    end
end)

Cx.AddCl(function()
    St.AwOn = false
    St.AnOn = false
    St.SwOn = false
    Fn.ClearAn()
end)

function Lib.Rate(Id, Value)
    local O = Lib.Options[Id]
    if not (O and O.SetTag) then
        return
    end
    local Limits = ({ HitboxSize = { 3.5, 6 }, PunchSpeedAmount = { 1.8, 2.0 } })[Id]
    if not Limits then
        return
    end
    if Value <= Limits[1] then
        O:SetTag("LEGIT", Color3.fromRGB(80, 220, 110))
    elseif Value <= Limits[2] then
        O:SetTag("RISKY", Color3.fromRGB(255, 190, 60))
    else
        O:SetTag("BLATANT", Color3.fromRGB(255, 80, 80))
    end
end

function Fn.ResetHb()
    for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
        if Plr ~= Ware.Plr and Plr.Character then
            local Hrp = Plr.Character:FindFirstChild("HumanoidRootPart")
            if Hrp then
                pcall(function()
                    Hrp.Size = Vector3.new(2, 2, 1)
                    Hrp.Transparency = 1
                    Hrp.CanCollide = false
                end)
            end
        end
    end
end

function Fn.StartHb()
    if Rt.HbThread then
        return
    end
    Rt.HbThread = task.spawn(function()
        local HbRng = Random.new()
        local LastW = {}
        local SamePty = Fn.SamePty
        local SmartDown = Fn.SmartDown
        local GetChar = Cx.GetChar
        while St.HbOn and not Lib.Unloaded do
            local Now = tick()
            local MyHrp
            if St.HbScale then
                local _, _, H = GetChar()
                MyHrp = H
            end
            for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
                if Plr ~= Ware.Plr and Plr.Character and not (St.HbTeam and SamePty(Plr)) then
                    local Hrp = Plr.Character:FindFirstChild("HumanoidRootPart")
                    local Pid = Plr.UserId
                    local Last = LastW[Pid] or 0
                    local Gap = 0.12 + HbRng:NextNumber() * 0.06
                    if Hrp and SmartDown(Plr) then
                        if Now - Last >= Gap then
                            pcall(function()
                                Hrp.Size = Vector3.new(2, 2, 1)
                                Hrp.Transparency = 1
                            end)
                            LastW[Pid] = Now
                        end
                    elseif Hrp and Now - Last >= Gap then
                        pcall(function()
                            local Jitter = HbRng:NextNumber(-0.07, 0.07)
                            local Sz = St.HbSz + Jitter
                            if St.HbScale and MyHrp then
                                local Dist = (Hrp.Position - MyHrp.Position).Magnitude
                                if Dist > 10 then
                                    local Frac = math.clamp((Dist - 10) / 40, 0, 1)
                                    Sz = math.clamp(St.HbSz - (St.HbSz * 0.5 * Frac) + Jitter, 1, St.HbSz)
                                end
                            end
                            local NewSz = Vector3.new(Sz, Sz, Sz)
                            if Hrp.Size ~= NewSz then
                                Hrp.Size = NewSz
                            end
                            Hrp.Transparency = St.HbTrans
                            Hrp.CanCollide = false
                        end)
                        LastW[Pid] = Now
                    end
                end
            end
            task.wait(math.max(0.1, St.HbLoop))
        end
        Rt.HbThread = nil
    end)
end

function Fn.NcdState()
    if not Rt.NcdMod then
        local Ok, Mod = pcall(require, Sv.RS:WaitForChild("Client"):WaitForChild("Combat"):WaitForChild("AttackState"))
        if Ok and type(Mod) == "table" then
            Rt.NcdMod = Mod
        end
    end
    return Rt.NcdMod and Rt.NcdMod.Active
end

function Fn.ResetHitCd()
    local State = Fn.NcdState()
    if not State then
        return
    end
    if State.CanAttack == false then
        State.CanAttack = true
    end
    local Stop = State.StopCurrentM1
    if Stop then
        pcall(Stop)
    end
end

function Fn.StartNcd()
    Rt.AtkMode = "flag"
    Rt.NcdMod = nil
    Fn.NcdState()
    if Rt.AtkChar then
        Rt.AtkChar:Disconnect()
        Rt.AtkChar = nil
    end
    Rt.AtkChar = Ware.Plr.CharacterAdded:Connect(function()
        Rt.NcdMod = nil
        task.wait(1)
        if Rt.AtkMode then
            Fn.NcdState()
        end
    end)
    if Rt.AtkCn then
        return
    end
    Rt.AtkCn = Sv.UIS.InputBegan:Connect(function(Inp, Gp)
        if Gp or Inp.UserInputType ~= Enum.UserInputType.MouseButton1 then
            return
        end
        if not Rt.AtkMode then
            return
        end
        if Sv.UIS:GetFocusedTextBox() then
            return
        end
        Fn.ResetHitCd()
    end)
end

function Fn.StopNcd()
    Rt.AtkMode = nil
    if Rt.AtkCn then
        Rt.AtkCn:Disconnect()
        Rt.AtkCn = nil
    end
    if Rt.AtkChar then
        Rt.AtkChar:Disconnect()
        Rt.AtkChar = nil
    end
    Rt.NcdMod = nil
end

function Fn.KillHbAd(Plr)
    local A = Rt.HbAdorn[Plr]
    if A then
        A.Root:Destroy()
        Rt.HbAdorn[Plr] = nil
    end
end

function Fn.HbCard()
    local Root = Instance.new("ImageLabel")
    Root.BackgroundTransparency = 1
    Root.BorderSizePixel = 0
    Root.Image = "rbxassetid://6014261993"
    Root.ScaleType = Enum.ScaleType.Slice
    Root.SliceCenter = Rect.new(49, 49, 450, 450)
    Root.ImageTransparency = 0.6
    Root.Visible = false
    Root.Parent = Ui.HbVis
    return { Root = Root }
end

do
    local HbBox = Ui.Hb
    local HbToggle = HbBox:AddToggle("Hitbox", {
        Text = "Hitbox",
        Default = false,
        Callback = function(V)
            St.HbOn = V
            if V then
                Fn.StartHb()
            else
                Fn.ResetHb()
            end
        end,
    })
    HbToggle:AddKeyPicker("HitboxKey", {
        Default = "None",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Hitbox",
        NoUI = false,
    })

    local HbStatus = HbBox:AddLabel("Status: Inactive - 0 affected players")
    task.spawn(function()
        while not Lib.Unloaded do
            local N = 0
            if St.HbOn then
                for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
                    if Plr ~= Ware.Plr and Plr.Character and not (St.HbTeam and Fn.SamePty(Plr)) then
                        N = N + 1
                    end
                end
            end
            HbStatus:SetText(string.format("Status: %s - %d affected players", St.HbOn and "Active" or "Inactive", N))
            task.wait(0.5)
        end
    end)

    HbBox:AddToggle("HitboxTeamCheck", {
        Text = "Hitbox Team Check",
        Default = false,
        Callback = function(V)
            St.HbTeam = V
        end,
    })

    HbBox:AddSlider("HitboxSize", {
        Text = "Hitbox Size",
        Default = 5,
        Min = 1,
        Max = 15,
        Rounding = 1,
        Compact = false,
        Callback = function(V)
            St.HbSz = V
            Lib.Rate("HitboxSize", V)
        end,
    })

    HbBox:AddToggle("HitboxScaling", {
        Text = "Hitbox Size Scaling",
        Default = false,
        Tooltip = "Hitbox gets smaller/larger as you get farther/closer to people",
        Callback = function(V)
            St.HbScale = V
        end,
    })

    HbBox:AddToggle("HitboxSmart", {
        Text = "Hitbox Smart Mode",
        Default = false,
        Tooltip = "Turns the hitbox off for enemies that are ragdolled so you don't hit the ground",
        Callback = function(V)
            St.HbSmart = V
        end,
    })

    HbBox:AddToggle("HitboxVis", {
        Text = "Show Hitbox Visuals",
        Default = false,
        Callback = function(V)
            St.HbVis = V
        end,
    }):AddColorPicker("HitboxVisColor", {
        Default = Color3.fromRGB(170, 170, 170),
        Title = "Hitbox Color",
    })
end

do
    local Cbt = Ui.Cbt
    Cbt:AddToggle("PunchSpeed", {
        Text = "Punch Speed",
        Default = false,
        Callback = function(V)
            St.PsOn = V
        end,
    })
    Cbt:AddSlider("PunchSpeedAmount", {
        Text = "Speed Multiplier",
        Default = 1.7,
        Min = 1,
        Max = 10,
        Rounding = 2,
        Compact = false,
        Callback = function(V)
            St.PsMul = V
            Lib.Rate("PunchSpeedAmount", V)
        end,
    })
    Cbt:AddToggle("AutoLightTap", {
        Text = "Auto Light Tap",
        Default = false,
        Callback = function(V)
            St.LtOn = V
        end,
    })
    Cbt:AddSlider("LightTapDist", {
        Text = "Light Tap Distance",
        Default = 3,
        Min = 1,
        Max = 8,
        Rounding = 1,
        Suffix = " studs",
        Callback = function(V)
            St.LtDist = V
        end,
    })
    Cbt:AddToggle("NoPunchDelay", {
        Text = "No Attack Delay",
        Default = false,
        Callback = function(V)
            St.NcdOn = V
            if V then
                Fn.StartNcd()
            else
                Fn.StopNcd()
            end
        end,
    })
end

do
    local HbVis = Instance.new("ScreenGui")
    HbVis.Name = Cx.Gn.HitboxVis
    HbVis.ResetOnSpawn = false
    HbVis.IgnoreGuiInset = true
    HbVis.DisplayOrder = 40
    Cx.ParentUi(HbVis)
    Ui.HbVis = HbVis

    Cx.Cnnct(Sv.Run.RenderStepped, function()
        local On = St.HbVis and St.HbOn
        local Cam = Ware.Cam
        local Col = (Lib.Options.HitboxVisColor and Lib.Options.HitboxVisColor.Value) or Color3.new(1, 1, 1)
        local Pulse = 0.5 + 0.5 * math.sin(os.clock() * 3)
        local SamePty = Fn.SamePty
        local SmartDown = Fn.SmartDown
        for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
            if Plr ~= Ware.Plr then
                local Hrp = Plr.Character and Plr.Character:FindFirstChild("HumanoidRootPart")
                local Card = Rt.HbAdorn[Plr]
                local Shown = false
                if On and Cam and Hrp and not (St.HbTeam and SamePty(Plr)) and not SmartDown(Plr) then
                    local Size, Cf = Hrp.Size, Hrp.CFrame
                    local MinX, MinY, MaxX, MaxY = math.huge, math.huge, -math.huge, -math.huge
                    local Vis = false
                    for dih, Sx in ipairs({ -0.5, 0.5 }) do
                        for dih, Sy in ipairs({ -0.5, 0.5 }) do
                            for dih, Sz in ipairs({ -0.5, 0.5 }) do
                                local Pt = Cf:PointToWorldSpace(Vector3.new(Size.X * Sx, Size.Y * Sy, Size.Z * Sz))
                                local V = Cam:WorldToViewportPoint(Pt)
                                if V.Z > 0 then
                                    Vis = true
                                    MinX, MaxX = math.min(MinX, V.X), math.max(MaxX, V.X)
                                    MinY, MaxY = math.min(MinY, V.Y), math.max(MaxY, V.Y)
                                end
                            end
                        end
                    end
                    if Vis then
                        local W, H = math.max(MaxX - MinX, 16), math.max(MaxY - MinY, 16)
                        if not Card then
                            Card = Fn.HbCard()
                            Rt.HbAdorn[Plr] = Card
                        end
                        Card.Root.Position = UDim2.fromOffset(math.floor(MinX), math.floor(MinY))
                        Card.Root.Size = UDim2.fromOffset(math.floor(math.min(W, 2000)), math.floor(math.min(H, 2000)))
                        Card.Root.ImageColor3 = Col
                        Card.Root.ImageTransparency = 0.5 + 0.2 * Pulse
                        Card.Root.Visible = true
                        Shown = true
                    end
                end
                if not Shown and Card then
                    Card.Root.Visible = false
                end
            end
        end
    end)

    Cx.Cnnct(Sv.Players.PlayerRemoving, Fn.KillHbAd)

    Cx.AddCl(function()
        St.HbOn = false
        St.HbVis = false
        Fn.ResetHb()
        Fn.StopNcd()
        St.NcdOn = false
        St.PsOn = false
        for Plr in pairs(Rt.HbAdorn) do
            Fn.KillHbAd(Plr)
        end
        if Ui.HbVis then
            Ui.HbVis:Destroy()
            Ui.HbVis = nil
        end
    end)
end

if Lib.Options.HitboxSize then
    Lib.Rate("HitboxSize", Lib.Options.HitboxSize.Value)
end
if Lib.Options.PunchSpeedAmount then
    Lib.Rate("PunchSpeedAmount", Lib.Options.PunchSpeedAmount.Value)
end

function Fn.PickPart(Char)
    return Char:FindFirstChild("Head")
        or Char:FindFirstChild("UpperTorso")
        or Char:FindFirstChild("Torso")
        or Char:FindFirstChild("HumanoidRootPart")
end

function Fn.AcExtraHr(Seq, Target, Count)
    local Hr = Fn.Hr()
    if not Hr or not Target then
        return
    end
    local Part = Fn.PickPart(Target)
    if not Part then
        return
    end
    for I = 1, Count do
        pcall(function()
            Hr:FireServer(Seq, Part, Part.Position)
        end)
        if I < Count then
            task.wait(0.02 + Rt.AcRng:NextNumber() * 0.015)
        end
    end
end

function Fn.AcFire(Target, Limb)
    if not Target then
        return
    end
    Limb = Limb or ((math.random(1, 2) == 1) and "LeftHand" or "RightHand")
    local Seq = Fn.NextAc()
    local Swing = Fn.Swing()
    if Swing then
        pcall(function()
            Swing:FireServer(Seq, "Attack", Limb)
        end)
    end
    task.wait(0.02)
    Fn.AcExtraHr(Seq, Target, 1)
end

-- true if the target lost health inside the window, meaning your own punch already landed
function Fn.AcLanded(Target, Window)
    local Hum = Target:FindFirstChildOfClass("Humanoid")
    if not Hum then
        return false
    end
    local Start = Hum.Health
    local Landed = false
    local Conn = Hum.HealthChanged:Connect(function(Hp)
        if Hp < Start then
            Landed = true
        end
    end)
    local Ping = 0
    pcall(function()
        Ping = Ware.Plr:GetNetworkPing()
    end)
    local Wait = math.clamp(Window, 0.05, 1) + math.clamp(Ping, 0, 0.3)
    local T0 = tick()
    while not Landed and St.AcOn and tick() - T0 < Wait do
        task.wait()
    end
    pcall(function()
        Conn:Disconnect()
    end)
    return Landed
end

function Fn.AcDo()
    if not St.AcOn then
        return
    end
    local Now = tick()
    local Gap = 0.18 + Rt.AcRng:NextNumber() * 0.07
    if Now - Rt.AcLast < Gap then
        return
    end
    Rt.AcLast = Now
    task.spawn(function()
        if St.AcDelay > 0 then
            task.wait(St.AcDelay)
        end
        if not St.AcOn then
            return
        end
        local Target = Fn.Near(St.AcRange)
        if not Target then
            return
        end
        local Single = St.AcSingle and not St.Cb2On
        if Single then
            if Fn.AcLanded(Target, St.AcWindow) or not St.AcOn then
                return
            end
            if Fn.Near(St.AcRange) ~= Target then
                return
            end
        end
        local Limb = (math.random(1, 2) == 1) and "LeftHand" or "RightHand"
        local Total = Single and 1 or math.clamp(St.AcExtra, 1, 6)
        for I = 1, Total do
            if not St.AcOn then
                return
            end
            Fn.AcFire(Target, Limb)
            if I < Total then
                task.wait(0.03 + Rt.AcRng:NextNumber() * 0.02)
            end
        end
    end)
end

function Fn.InstAc()
    if Rt.AcInst then
        return
    end
    Rt.AcInst = true
    if Rt.AcInput then
        pcall(function()
            Rt.AcInput:Disconnect()
        end)
        Rt.AcInput = nil
    end
    Rt.AcInput = Sv.UIS.InputBegan:Connect(function(Inp, Gp)
        if Gp or not St.AcOn then
            return
        end
        if Inp.UserInputType == Enum.UserInputType.MouseButton1
            or Inp.KeyCode == Enum.KeyCode.ButtonR2
            or Inp.KeyCode == Enum.KeyCode.ButtonA then
            Fn.AcDo()
        end
    end)
end

function Fn.Stomp(Char)
    if not Char then
        return
    end
    local Hrp = Char:FindFirstChild("HumanoidRootPart")
    if not Hrp then
        return
    end
    local _, _, MyHrp = Cx.GetChar()
    if not MyHrp then
        return
    end
    local Nearest = Fn.Near(999)
    if not Nearest or Nearest ~= Char then
        return
    end
    local Part = Fn.PickPart(Char) or Hrp
    local Swing = Fn.Swing()
    local Hr = Fn.Hr()
    if not Swing or not Hr then
        return
    end
    local Seq = Fn.NextAc()
    local Limb = (Rt.AsRng:NextNumber() > 0.5) and "LeftFoot" or "RightFoot"
    task.wait(0.14 + Rt.AsRng:NextNumber() * 0.11)
    if not St.AsOn then
        return
    end
    if not Fn.Downed(Char) then
        return
    end
    local FirePos = Part.Position + Vector3.new(
        Rt.AsRng:NextNumber(-0.3, 0.3),
        Rt.AsRng:NextNumber(-0.1, 0.1),
        Rt.AsRng:NextNumber(-0.3, 0.3)
    )
    pcall(function()
        Swing:FireServer(Seq, "Attack", Limb)
    end)
    task.wait(0.04 + Rt.AsRng:NextNumber() * 0.025)
    pcall(function()
        Hr:FireServer(Seq, Part, FirePos)
    end)
end

function Fn.HkAsPlr(Plr)
    if Plr == Ware.Plr then
        return
    end
    local function HkChar(Char)
        local Conn = Char:GetAttributeChangedSignal("Knocked"):Connect(function()
            if not St.AsOn then
                return
            end
            if Char:GetAttribute("Knocked") ~= true then
                return
            end
            local Uid = Plr.UserId
            local Now = tick()
            if Rt.AsCd[Uid] and Now - Rt.AsCd[Uid] < 1.2 then
                return
            end
            Rt.AsCd[Uid] = Now
            if St.HbTeam and Fn.SamePty(Plr) then
                return
            end
            task.spawn(Fn.Stomp, Char)
        end)
        Rt.AsConns[#Rt.AsConns + 1] = Conn
    end
    if Plr.Character then
        HkChar(Plr.Character)
    end
    Rt.AsConns[#Rt.AsConns + 1] = Plr.CharacterAdded:Connect(HkChar)
end

function Fn.StartAs()
    Fn.StopAs()
    for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
        Fn.HkAsPlr(Plr)
    end
    Rt.AsConns[#Rt.AsConns + 1] = Sv.Players.PlayerAdded:Connect(Fn.HkAsPlr)
end

function Fn.StopAs()
    for dih, C in ipairs(Rt.AsConns) do
        pcall(function()
            C:Disconnect()
        end)
    end
    table.clear(Rt.AsConns)
    table.clear(Rt.AsCd)
end

function Fn.StopKa()
    St.KaOn = false
    Rt.KaGen = Rt.KaGen + 1
    if Rt.KaConn then
        pcall(function()
            Rt.KaConn:Disconnect()
        end)
        Rt.KaConn = nil
    end
end

function Fn.StartKa()
    Fn.StopKa()
    St.KaOn = true
    local Gen = Rt.KaGen
    task.spawn(function()
        while St.KaOn and Rt.KaGen == Gen and not Lib.Unloaded do
            local _, Hum = Cx.GetChar()
            if Hum and Hum.Health > 0 and Fn.VxReady() then
                local Hit = Fn.VxTargets(math.clamp(tonumber(St.KaRange) or 12, 1, 30))[1]
                if Hit and Hit.Part and Hit.Char.Parent then
                    pcall(Fn.VxSwingHit, Hit.Part)
                end
            end
            task.wait(math.clamp(tonumber(St.KaDelay) or 0.25, 0.1, 3))
        end
    end)
    Rt.KaConn = Sv.Run.Heartbeat:Connect(function()
        if not St.KaOn then
            return
        end
        local _, Hum = Cx.GetChar()
        local An = Hum and Hum:FindFirstChildOfClass("Animator")
        if not An then
            return
        end
        for dih, T in ipairs(An:GetPlayingAnimationTracks()) do
            if Fn.Punch(T) then
                pcall(function()
                    T:AdjustSpeed(3.5)
                end)
            end
        end
    end)
end

function Fn.CbFire()
    local Limb = (math.random(1, 2) == 1) and "LeftHand" or "RightHand"
    local Seq = Fn.NextRg()
    local Swing = Fn.Swing()
    if Swing then
        pcall(function()
            Swing:FireServer(Seq, "Heavy", Limb)
        end)
        pcall(function()
            Swing:FireServer(Seq, "HeavyAttack", Limb)
        end)
        pcall(function()
            Swing:FireServer(Seq, "M2", Limb)
        end)
    end
    local Target = Fn.Near(14)
    local Hr = Fn.Hr()
    if Target and Hr then
        local Part = Fn.PickPart(Target)
        if Part then
            pcall(function()
                Hr:FireServer(Seq, Part, Part.Position)
            end)
        end
    end
end

function Fn.StopCb()
    St.CbOn = false
    if Rt.CbConn then
        pcall(function()
            Rt.CbConn:Disconnect()
        end)
        Rt.CbConn = nil
    end
end

function Fn.StartCb()
    Fn.StopCb()
    Fn.StopCb2()
    St.CbOn = true
    Rt.CbConn = Sv.UIS.InputBegan:Connect(function(Inp, Gp)
        if Gp or not St.CbOn then
            return
        end
        if Inp.UserInputType == Enum.UserInputType.MouseButton1
            or Inp.KeyCode == Enum.KeyCode.ButtonR2
            or Inp.KeyCode == Enum.KeyCode.ButtonA then
            task.spawn(Fn.CbFire)
        end
    end)
end

function Fn.Cb2Fire()
    local Limb = (math.random(1, 2) == 1) and "LeftHand" or "RightHand"
    local Target = Fn.Near(14)
    local Swing = Fn.Swing()
    local Hr = Fn.Hr()
    local Part = Target and Fn.PickPart(Target) or nil
    local SeqH = Fn.NextRg()
    if Swing then
        pcall(function()
            Swing:FireServer(SeqH, "Heavy", Limb)
        end)
        pcall(function()
            Swing:FireServer(SeqH, "HeavyAttack", Limb)
        end)
        pcall(function()
            Swing:FireServer(SeqH, "M2", Limb)
        end)
    end
    if Part and Hr then
        pcall(function()
            Hr:FireServer(SeqH, Part, Part.Position)
        end)
    end
    local Extra = math.clamp(St.Cb2Extra, 1, 6)
    task.spawn(function()
        for I = 1, Extra do
            task.wait(0.02)
            if not St.Cb2On then
                return
            end
            local SeqR = Fn.NextRg()
            if Swing then
                pcall(function()
                    Swing:FireServer(SeqR, "Attack", Limb)
                end)
            end
            if Part and Hr then
                pcall(function()
                    Hr:FireServer(SeqR, Part, Part.Position)
                end)
            end
        end
    end)
end

function Fn.SetAc(On)
    local T = Lib.Toggles.AutoConnectV1
    if T and T.Value ~= On then
        pcall(function()
            T:SetValue(On)
        end)
    end
    if On and not St.AcOn then
        St.AcOn = true
        Fn.InstAc()
    elseif not On and St.AcOn then
        St.AcOn = false
        if Rt.AcInput then
            pcall(function()
                Rt.AcInput:Disconnect()
            end)
            Rt.AcInput = nil
        end
        Rt.AcInst = false
    end
end

function Fn.StopCb2()
    St.Cb2On = false
    if Rt.Cb2Conn then
        pcall(function()
            Rt.Cb2Conn:Disconnect()
        end)
        Rt.Cb2Conn = nil
    end
end

function Fn.StartCb2()
    Fn.StopCb2()
    Fn.StopCb()
    St.Cb2On = true
    Rt.Cb2Conn = Sv.UIS.InputBegan:Connect(function(Inp, Gp)
        if Gp or not St.Cb2On then
            return
        end
        if Inp.UserInputType == Enum.UserInputType.MouseButton1
            or Inp.KeyCode == Enum.KeyCode.ButtonR2
            or Inp.KeyCode == Enum.KeyCode.ButtonA then
            task.spawn(Fn.Cb2Fire)
        end
    end)
end

do
    local Ac = Ui.Ac
    Ac:AddToggle("AutoConnectV1", {
        Text = "Auto Connect",
        Default = false,
        Callback = function(V)
            St.AcOn = V
            if V then
                Fn.InstAc()
            else
                if Rt.AcInput then
                    pcall(function()
                        Rt.AcInput:Disconnect()
                    end)
                    Rt.AcInput = nil
                end
                Rt.AcInst = false
            end
        end,
    })
    Ac:AddToggle("AutoConnectSingle", {
        Text = "Single Hit",
        Default = false,
        Callback = function(V)
            St.AcSingle = V
        end,
    })
    Ac:AddSlider("AutoConnectRange", {
        Text = "AC Range",
        Default = 50,
        Min = 1,
        Max = 50,
        Rounding = 0,
        Suffix = " studs",
        Callback = function(V)
            St.AcRange = V
        end,
    })
    Ac:AddSlider("AutoConnectDelay", {
        Text = "AC Delay",
        Default = 0,
        Min = 0,
        Max = 1,
        Rounding = 2,
        Suffix = "s",
        Callback = function(V)
            St.AcDelay = V
        end,
    })
    Ac:AddSlider("AutoConnectExtraHits", {
        Text = "Extra Hits",
        Default = 1,
        Min = 1,
        Max = 6,
        Rounding = 0,
        Callback = function(V)
            St.AcExtra = V
        end,
    })
    Ac:AddSlider("AutoConnectWindow", {
        Text = "Hit Check Window",
        Default = 0.3,
        Min = 0.1,
        Max = 0.8,
        Rounding = 2,
        Suffix = "s",
        Callback = function(V)
            St.AcWindow = V
        end,
    })
end

do
    local As = Ui.As
    local AsToggle = As:AddToggle("AutoStomp", {
        Text = "Auto Stomp",
        Default = false,
        Tooltip = "Automatically stomps anyone who gets knocked near you.",
        Callback = function(V)
            St.AsOn = V
            if V then
                Fn.StartAs()
            else
                Fn.StopAs()
            end
        end,
    })
    AsToggle:AddKeyPicker("AutoStompKey", {
        Default = "None",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Auto Stomp",
        NoUI = false,
    })
    As:AddToggle("StompSpeed", {
        Text = "Stomp Speed",
        Default = false,
        Callback = function(V)
            St.SsOn = V
            Fn.SsApply(V and Ware.Plr.Character or nil)
        end,
    })
    As:AddSlider("StompSpeedAmt", {
        Text = "Stomp Speed Value",
        Default = 1.9,
        Min = 1,
        Max = 5,
        Rounding = 1,
        Suffix = "x",
        Callback = function(V)
            St.SsMul = V
        end,
    })
end

do
    local Rage = Ui.Rage
    local KaToggle = Rage:AddToggle("KillAura", {
        Text = "Kill Aura",
        Default = false,
        Callback = function(V)
            if V then
                Fn.StartKa()
            else
                Fn.StopKa()
            end
        end,
    })
    KaToggle:AddKeyPicker("KillAuraKey", {
        Default = "None",
        SyncToggleState = true,
        Mode = "Toggle",
        Text = "Kill Aura",
        NoUI = false,
    })
    Rage:AddSlider("KillAuraRange", {
        Text = "Kill Aura Range",
        Default = 12,
        Min = 1,
        Max = 30,
        Rounding = 0,
        Suffix = " studs",
        Callback = function(V)
            St.KaRange = V
        end,
    })
    Rage:AddSlider("KillAuraDelay", {
        Text = "Punch Interval",
        Default = 0.25,
        Min = 0.1,
        Max = 3,
        Rounding = 2,
        Suffix = "s",
        Callback = function(V)
            St.KaDelay = V
        end,
    })
    Rage:AddDivider()
    Rage:AddToggle("CritBooster", {
        Text = "Crit Booster",
        Default = false,
        Callback = function(V)
            St.CbOn = V
            if V then
                Fn.StartCb()
            else
                Fn.StopCb()
            end
        end,
    })
    Rage:AddToggle("CritBoosterRage", {
        Text = "60 Damage Punch",
        Default = false,
        Callback = function(V)
            St.Cb2On = V
            if V then
                Fn.StartCb2()
                if not St.AcOn then
                    Rt.Cb2AcAuto = true
                    Fn.SetAc(true)
                end
            else
                Fn.StopCb2()
                if Rt.Cb2AcAuto then
                    Rt.Cb2AcAuto = false
                    Fn.SetAc(false)
                end
            end
        end,
    })
end

do
    Ui.Fm = Tb.Farm:AddLeftGroupbox("auto farm")
    Ui.FmLoc = Tb.Farm:AddRightGroupbox("teleports")

    Ui.Fm:AddToggle("LoopFarmLeft", {
        Text = "Loop Farm: Left Spot",
        Default = false,
        Callback = function(V)
            St.FmOn = V
            Fn.LoopFarm(V)
        end,
    })
    Ui.Fm:AddDivider()
    Ui.Fm:AddToggle("LoopReset", {
        Text = "Loop Reset",
        Default = false,
        Callback = function(V)
            St.RsOn = V
            Fn.LoopReset(V)
        end,
    })
    Ui.Fm:AddSlider("LoopResetDelay", {
        Text = "Reset Interval",
        Default = 2.3,
        Min = 1,
        Max = 10,
        Rounding = 1,
        Suffix = "s",
        Callback = function(V)
            St.RsDelay = V
        end,
    })

    local function SpotRow(Title, LeftKey, RightKey)
        Ui.FmLoc:AddLabel(Title)
        local Lb = Ui.FmLoc:AddButton({
            Text = "Left",
            Func = function()
                Fn.TpTo(Cs.FarmSpots[LeftKey])
            end,
        })
        local Ok = pcall(function()
            Lb:AddButton({
                Text = "Right",
                Func = function()
                    Fn.TpTo(Cs.FarmSpots[RightKey])
                end,
            })
        end)
        if not Ok then
            Ui.FmLoc:AddButton({
                Text = "Right",
                Func = function()
                    Fn.TpTo(Cs.FarmSpots[RightKey])
                end,
            })
        end
    end

    SpotRow("main", "left", "right")
    Ui.FmLoc:AddDivider()
    SpotRow("v2", "leftV2", "rightV2")
    Ui.FmLoc:AddDivider()
    SpotRow("outside", "leftOutside", "rightOutside")
end

Cx.AddCl(function()
    St.AcOn = false
    if Rt.AcInput then
        pcall(function()
            Rt.AcInput:Disconnect()
        end)
        Rt.AcInput = nil
    end
    Rt.AcInst = false
    Fn.StopAs()
    St.AsOn = false
    Fn.StopKa()
    Fn.StopCb()
    Fn.StopCb2()
end)

do
    Ui.Esp = Tb.Vis:AddLeftGroupbox("player esp")
    Ui.Cvis = Tb.Vis:AddRightGroupbox("combat visuals")

    local EspFolder = Instance.new("Folder")
    EspFolder.Name = Cx.Gn.ESP
    Cx.ParentUi(EspFolder)
    Ui.EspFolder = EspFolder

    local Esp2D = Instance.new("ScreenGui")
    Esp2D.Name = Cx.Gn.ESP2D
    Esp2D.ResetOnSpawn = false
    Esp2D.IgnoreGuiInset = true
    Esp2D.DisplayOrder = 500
    Cx.ParentUi(Esp2D)
    Ui.Esp2D = Esp2D

    local HmGui = Instance.new("ScreenGui")
    HmGui.Name = Cx.Gn.Hitmark
    HmGui.ResetOnSpawn = false
    HmGui.IgnoreGuiInset = true
    HmGui.DisplayOrder = 50
    Cx.ParentUi(HmGui)
    Ui.HmGui = HmGui

    local HudGui = Instance.new("ScreenGui")
    HudGui.Name = Cx.Gn.Hud
    HudGui.ResetOnSpawn = false
    HudGui.IgnoreGuiInset = true
    Cx.ParentUi(HudGui)
    Ui.HudGui = HudGui

    local HitSnd = Instance.new("Sound")
    HitSnd.Name = Cx.Gn.HitSound
    HitSnd.SoundId = Cs.HitSnd
    HitSnd.Volume = Cs.HitVol
    HitSnd.Parent = Esp2D
    Ui.HitSnd = HitSnd

    function Fn.KillEsp(Plr)
        local Obj = Rt.EspMap[Plr]
        if not Obj then
            return
        end
        pcall(function()
            Obj.Hl:Destroy()
        end)
        pcall(function()
            Obj.Bb:Destroy()
        end)
        if Obj.Box then
            pcall(function()
                Obj.Box:Destroy()
            end)
        end
        if Obj.Trace then
            pcall(function()
                Obj.Trace:Destroy()
            end)
        end
        if Obj.Skel then
            for dih, L in ipairs(Obj.Skel) do
                pcall(function()
                    L:Destroy()
                end)
            end
        end
        Rt.EspMap[Plr] = nil
    end

    function Fn.MkEsp(Plr)
        local Obj = Rt.EspMap[Plr]
        if Obj then
            return Obj
        end
        local Hl = Instance.new("Highlight")
        Hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        Hl.Parent = EspFolder
        local Bb = Instance.new("BillboardGui")
        Bb.AlwaysOnTop = true
        Bb.Size = UDim2.fromOffset(200, 40)
        Bb.StudsOffset = Vector3.new(0, 3, 0)
        Bb.Parent = EspFolder
        local Label = Instance.new("TextLabel")
        Label.BackgroundTransparency = 1
        Label.Size = UDim2.fromScale(1, 1)
        Label.Font = Enum.Font.GothamBold
        Label.TextSize = 13
        Label.TextStrokeTransparency = 0.4
        Label.TextColor3 = Color3.new(1, 1, 1)
        Label.Parent = Bb
        Obj = { Hl = Hl, Bb = Bb, Label = Label }
        Rt.EspMap[Plr] = Obj
        return Obj
    end

    function Fn.EspCol(Plr)
        if tick() - (Rt.RecentAtk[Plr] or 0) < 0.3 then
            local Atk = Lib.Options.ESPAttackColor
            if Atk then
                return Atk.Value
            end
        end
        local Fill = Lib.Options.ESPFill
        if Fill then
            return Fill.Value
        end
        return Color3.fromRGB(170, 170, 170)
    end

    function Fn.MkLine()
        local F = Instance.new("Frame")
        F.AnchorPoint = Vector2.new(0, 0.5)
        F.BorderSizePixel = 0
        F.Visible = false
        F.Parent = Esp2D
        return F
    end

    function Fn.SetLine(F, P1, P2, Thick, Col, Trans)
        local Delta = P2 - P1
        local Dist = Delta.Magnitude
        if Dist < 0.5 then
            F.Visible = false
            return
        end
        F.Position = UDim2.fromOffset(P1.X, P1.Y)
        F.Size = UDim2.fromOffset(Dist, Thick)
        F.Rotation = math.deg(math.atan2(Delta.Y, Delta.X))
        F.BackgroundColor3 = Col
        F.BackgroundTransparency = Trans or 0
        F.Visible = true
    end

    function Fn.MkBox()
        local F = Instance.new("Frame")
        F.BackgroundTransparency = 1
        F.BorderSizePixel = 0
        F.Visible = false
        F.Parent = Esp2D
        local Stroke = Instance.new("UIStroke")
        Stroke.Thickness = 1.5
        Stroke.Parent = F
        return F, Stroke
    end

    function Fn.Ens2D(Obj)
        if Obj.Box then
            return
        end
        Obj.Box, Obj.BoxStroke = Fn.MkBox()
        Obj.Trace = Fn.MkLine()
        Obj.Skel = {}
        for I = 1, #Cs.SkelPairs do
            Obj.Skel[I] = Fn.MkLine()
        end
    end

    function Fn.MkHitmark(Col, Big)
        local Info = TweenInfo.new(0.28, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
        local Fade = TweenInfo.new(0.3, Enum.EasingStyle.Sine, Enum.EasingDirection.In)
        local R0, R1 = Big and 7 or 5, Big and 24 or 19
        local Len = Big and 13 or 10
        local Made = {}
        for dih, Ang in ipairs({ 45, 135, 225, 315 }) do
            local Rad = math.rad(Ang)
            local T = Instance.new("Frame")
            T.AnchorPoint = Vector2.new(0.5, 0.5)
            T.Size = UDim2.fromOffset(Len, 2.5)
            T.Rotation = Ang
            T.BorderSizePixel = 0
            T.BackgroundColor3 = Col
            T.Position = UDim2.new(0.5, math.cos(Rad) * R0, 0.5, math.sin(Rad) * R0)
            T.Parent = HmGui
            local Tc = Instance.new("UICorner")
            Tc.CornerRadius = UDim.new(1, 0)
            Tc.Parent = T
            local Ts = Instance.new("UIStroke")
            Ts.Thickness = 1
            Ts.Color = Color3.new(0, 0, 0)
            Ts.Transparency = 0.45
            Ts.Parent = T
            Sv.Tween:Create(T, Info, {
                Position = UDim2.new(0.5, math.cos(Rad) * R1, 0.5, math.sin(Rad) * R1),
            }):Play()
            task.delay(0.1, function()
                Sv.Tween:Create(T, Fade, {
                    BackgroundTransparency = 1,
                    Size = UDim2.fromOffset(Len * 0.5, 2),
                }):Play()
                Sv.Tween:Create(Ts, Fade, { Transparency = 1 }):Play()
            end)
            Made[#Made + 1] = T
        end
        local Ring = Instance.new("Frame")
        Ring.AnchorPoint = Vector2.new(0.5, 0.5)
        Ring.Position = UDim2.fromScale(0.5, 0.5)
        Ring.Size = UDim2.fromOffset(8, 8)
        Ring.BackgroundTransparency = 1
        Ring.BorderSizePixel = 0
        Ring.Parent = HmGui
        local Rc = Instance.new("UICorner")
        Rc.CornerRadius = UDim.new(1, 0)
        Rc.Parent = Ring
        local Rs = Instance.new("UIStroke")
        Rs.Thickness = 1.5
        Rs.Color = Col
        Rs.Transparency = 0.15
        Rs.Parent = Ring
        Sv.Tween:Create(
            Ring,
            TweenInfo.new(0.32, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
            { Size = UDim2.fromOffset(Big and 52 or 40, Big and 52 or 40) }
        ):Play()
        Sv.Tween:Create(Rs, TweenInfo.new(0.32, Enum.EasingStyle.Sine), { Transparency = 1 }):Play()
        Made[#Made + 1] = Ring
        local Dot = Instance.new("Frame")
        Dot.AnchorPoint = Vector2.new(0.5, 0.5)
        Dot.Position = UDim2.fromScale(0.5, 0.5)
        Dot.Size = UDim2.fromOffset(6, 6)
        Dot.BackgroundColor3 = Color3.new(1, 1, 1)
        Dot.BorderSizePixel = 0
        Dot.Parent = HmGui
        local Dc = Instance.new("UICorner")
        Dc.CornerRadius = UDim.new(1, 0)
        Dc.Parent = Dot
        Sv.Tween:Create(Dot, TweenInfo.new(0.2, Enum.EasingStyle.Quad), {
            Size = UDim2.fromOffset(1, 1),
            BackgroundTransparency = 1,
        }):Play()
        Made[#Made + 1] = Dot
        task.delay(0.5, function()
            for dih, O in ipairs(Made) do
                O:Destroy()
            end
        end)
    end

    local Esp = Ui.Esp
    Esp:AddToggle("ESPEnabled", {
        Text = "Player ESP",
        Default = false,
        Callback = function(V)
            St.EspOn = V
        end,
    })
    Esp:AddToggle("ESPNames", {
        Text = "Names",
        Default = true,
        Callback = function(V)
            St.EspNames = V
        end,
    })
    Esp:AddToggle("ESPHealth", {
        Text = "Health",
        Default = true,
        Callback = function(V)
            St.EspHp = V
        end,
    })
    Esp:AddToggle("ESPDistance", {
        Text = "Distance",
        Default = true,
        Callback = function(V)
            St.EspDist = V
        end,
    })
    Esp:AddToggle("ESPTeamCheck", {
        Text = "Hide Teammates",
        Default = false,
        Callback = function(V)
            St.EspTeam = V
        end,
    })
    Esp:AddSlider("ESPFillTrans", {
        Text = "Fill Transparency",
        Default = 0.6,
        Min = 0,
        Max = 1,
        Rounding = 2,
        Callback = function(V)
            St.EspFill = V
        end,
    })
    Esp:AddSlider("ESPMaxDist", {
        Text = "Max Distance",
        Default = 1000,
        Min = 50,
        Max = 5000,
        Rounding = 0,
        Suffix = " studs",
        Callback = function(V)
            St.EspMax = V
        end,
    })
    Esp:AddDivider()
    Esp:AddToggle("ESPBoxes", {
        Text = "Boxes",
        Default = false,
        Callback = function(V)
            St.EspBox = V
        end,
    })
    Esp:AddToggle("ESPSkeleton", {
        Text = "Skeleton",
        Default = false,
        Callback = function(V)
            St.EspSkel = V
        end,
    })
    Esp:AddToggle("ESPTracers", {
        Text = "Tracers",
        Default = false,
        Callback = function(V)
            St.EspTrace = V
        end,
    })

    St.EspNames = true
    St.EspHp = true
    St.EspDist = true
    St.EspFill = 0.6

    Cx.Cnnct(Sv.Run.Heartbeat, function()
        local On = St.EspOn
        local _, _, MyHrp = Cx.GetChar()
        for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
            if Plr ~= Ware.Plr then
                local Char = Plr.Character
                local Hrp = Char and Char:FindFirstChild("HumanoidRootPart")
                local Hum = Char and Char:FindFirstChildOfClass("Humanoid")
                local Show = On and Hrp and Hum and Hum.Health > 0
                if Show and St.EspTeam and Fn.SamePty(Plr) then
                    Show = false
                end
                local Dist = 0
                if Show and MyHrp then
                    Dist = (Hrp.Position - MyHrp.Position).Magnitude
                    if Dist > St.EspMax then
                        Show = false
                    end
                end
                if Show then
                    local Obj = Fn.MkEsp(Plr)
                    local Col = Fn.EspCol(Plr)
                    Obj.Hl.Adornee = Char
                    Obj.Hl.FillColor = Col
                    Obj.Hl.OutlineColor = Col
                    Obj.Hl.FillTransparency = St.EspFill
                    Obj.Hl.Enabled = true
                    Obj.Bb.Adornee = Char:FindFirstChild("Head") or Hrp
                    Obj.Bb.Enabled = true
                    local Parts = {}
                    if St.EspNames then
                        Parts[#Parts + 1] = Plr.DisplayName
                    end
                    if St.EspHp then
                        Parts[#Parts + 1] = string.format("%d HP", math.floor(Hum.Health))
                    end
                    if St.EspDist then
                        Parts[#Parts + 1] = string.format("%dm", math.floor(Dist))
                    end
                    Obj.Label.Text = table.concat(Parts, " | ")
                elseif Rt.EspMap[Plr] then
                    Rt.EspMap[Plr].Hl.Enabled = false
                    Rt.EspMap[Plr].Bb.Enabled = false
                end
            end
        end
    end)

    Cx.Cnnct(Sv.Run.RenderStepped, function()
        local Master = St.EspOn
        local BoxOn = Master and St.EspBox
        local SkelOn = Master and St.EspSkel
        local TraceOn = Master and St.EspTrace
        if not (BoxOn or SkelOn or TraceOn) then
            for dih, Obj in pairs(Rt.EspMap) do
                if Obj.Box then
                    Obj.Box.Visible = false
                end
                if Obj.Trace then
                    Obj.Trace.Visible = false
                end
                if Obj.Skel then
                    for dih2, L in ipairs(Obj.Skel) do
                        L.Visible = false
                    end
                end
            end
            return
        end
        local Cam = workspace.CurrentCamera
        local Vp = Cam.ViewportSize
        local _, _, MyHrp = Cx.GetChar()
        for dih, Plr in ipairs(Sv.Players:GetPlayers()) do
            if Plr ~= Ware.Plr then
                local Char = Plr.Character
                local Hrp = Char and Char:FindFirstChild("HumanoidRootPart")
                local Hum = Char and Char:FindFirstChildOfClass("Humanoid")
                local Show = Hrp and Hum and Hum.Health > 0
                if Show and St.EspTeam and Fn.SamePty(Plr) then
                    Show = false
                end
                if Show and MyHrp and (Hrp.Position - MyHrp.Position).Magnitude > St.EspMax then
                    Show = false
                end
                local Obj = Rt.EspMap[Plr]
                if Show then
                    Obj = Fn.MkEsp(Plr)
                    Fn.Ens2D(Obj)
                    local Root2D, OnScreen = Cam:WorldToViewportPoint(Hrp.Position)
                    local Col = Fn.EspCol(Plr)
                    if BoxOn and OnScreen then
                        local Top = Cam:WorldToViewportPoint(Hrp.Position + Vector3.new(0, 3, 0))
                        local Bot = Cam:WorldToViewportPoint(Hrp.Position - Vector3.new(0, 3, 0))
                        local Height = math.abs(Top.Y - Bot.Y)
                        local Width = Height * 0.6
                        Obj.Box.Size = UDim2.fromOffset(Width, Height)
                        Obj.Box.Position = UDim2.fromOffset(Root2D.X - Width / 2, Root2D.Y - Height / 2)
                        Obj.BoxStroke.Color = Col
                        Obj.Box.Visible = true
                    elseif Obj.Box then
                        Obj.Box.Visible = false
                    end
                    if SkelOn and OnScreen then
                        for I, Pr in ipairs(Cs.SkelPairs) do
                            local P1 = Char:FindFirstChild(Pr[1])
                            local P2 = Char:FindFirstChild(Pr[2])
                            if P1 and P2 then
                                local S1, V1 = Cam:WorldToViewportPoint(P1.Position)
                                local S2, V2 = Cam:WorldToViewportPoint(P2.Position)
                                if V1 and V2 then
                                    Fn.SetLine(
                                        Obj.Skel[I],
                                        Vector2.new(S1.X, S1.Y),
                                        Vector2.new(S2.X, S2.Y),
                                        1.5,
                                        Col
                                    )
                                else
                                    Obj.Skel[I].Visible = false
                                end
                            else
                                Obj.Skel[I].Visible = false
                            end
                        end
                    elseif Obj.Skel then
                        for dih2, L in ipairs(Obj.Skel) do
                            L.Visible = false
                        end
                    end
                    if TraceOn and OnScreen then
                        Fn.SetLine(
                            Obj.Trace,
                            Vector2.new(Vp.X / 2, Vp.Y),
                            Vector2.new(Root2D.X, Root2D.Y),
                            1,
                            Col,
                            0.3
                        )
                    elseif Obj.Trace then
                        Obj.Trace.Visible = false
                    end
                elseif Obj then
                    if Obj.Box then
                        Obj.Box.Visible = false
                    end
                    if Obj.Trace then
                        Obj.Trace.Visible = false
                    end
                    if Obj.Skel then
                        for dih2, L in ipairs(Obj.Skel) do
                            L.Visible = false
                        end
                    end
                end
            end
        end
    end)

    local ChH, ChV = Fn.MkLine(), Fn.MkLine()
    local Cvis = Ui.Cvis
    Cvis:AddToggle("CrosshairEnabled", {
        Text = "Crosshair",
        Default = false,
        Callback = function(V)
            St.ChOn = V
        end,
    }):AddColorPicker("CrosshairColor", {
        Default = Color3.new(1, 1, 1),
        Title = "Crosshair Color",
    })
    Cvis:AddSlider("CrosshairSize", {
        Text = "Crosshair Size",
        Default = 6,
        Min = 2,
        Max = 20,
        Rounding = 1,
        Callback = function(V)
            St.ChSz = V
        end,
    })
    St.ChSz = 6

    Cx.Cnnct(Sv.Run.RenderStepped, function()
        if not St.ChOn then
            ChH.Visible = false
            ChV.Visible = false
            return
        end
        local Vp = workspace.CurrentCamera.ViewportSize
        local Cx2, Cy = Vp.X / 2, Vp.Y / 2
        local Size = St.ChSz
        local Col = (Lib.Options.CrosshairColor and Lib.Options.CrosshairColor.Value) or Color3.new(1, 1, 1)
        Fn.SetLine(ChH, Vector2.new(Cx2 - Size, Cy), Vector2.new(Cx2 + Size, Cy), 1.5, Col)
        Fn.SetLine(ChV, Vector2.new(Cx2, Cy - Size), Vector2.new(Cx2, Cy + Size), 1.5, Col)
    end)

    Cvis:AddDivider()
    Cvis:AddToggle("HitMarkerEnabled", {
        Text = "Hit Markers",
        Default = true,
        Callback = function(V)
            St.HmOn = V
        end,
    }):AddColorPicker("HitMarkerColor", {
        Default = Color3.new(1, 1, 1),
        Title = "Hit Marker Color",
    })
    Cvis:AddToggle("HitSoundEnabled", {
        Text = "Hit Sound",
        Default = true,
        Callback = function(V)
            St.HsOn = V
        end,
    })
    Cvis:AddToggle("DamageNumbersEnabled", {
        Text = "Damage Numbers",
        Default = true,
        Callback = function(V)
            St.DmgOn = V
        end,
    })
    St.HmOn = true
    St.HsOn = true
    St.DmgOn = true

    Rt.OnHit = function(Plr, Dmg)
        if St.HmOn then
            local Col = (Lib.Options.HitMarkerColor and Lib.Options.HitMarkerColor.Value) or Color3.new(1, 1, 1)
            Fn.MkHitmark(Col, (tonumber(Dmg) or 0) >= 25)
        end
        if St.HsOn and HitSnd.SoundId ~= "" then
            HitSnd:Play()
        end
        if St.DmgOn then
            local Char = Plr.Character
            local Hrp = Char and Char:FindFirstChild("HumanoidRootPart")
            if Hrp then
                local Bb = Instance.new("BillboardGui")
                Bb.Size = UDim2.fromOffset(100, 40)
                Bb.StudsOffset = Vector3.new(math.random(-10, 10) / 10, 2, 0)
                Bb.AlwaysOnTop = true
                Bb.Adornee = Hrp
                Bb.Parent = EspFolder
                local Lbl = Instance.new("TextLabel")
                Lbl.BackgroundTransparency = 1
                Lbl.Size = UDim2.fromScale(1, 1)
                Lbl.Font = Enum.Font.GothamBold
                Lbl.TextSize = 34
                Sv.Tween:Create(
                    Lbl,
                    TweenInfo.new(0.18, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
                    { TextSize = (Dmg >= 25) and 26 or 21 }
                ):Play()
                Lbl.TextColor3 = (Dmg >= 25) and Lib:GetAccent():Lerp(Color3.new(1, 1, 1), 0.6)
                    or Color3.fromRGB(225, 225, 225)
                Lbl.TextStrokeTransparency = 0.3
                Lbl.Text = "-" .. math.floor(Dmg)
                Lbl.Parent = Bb
                task.spawn(function()
                    for I = 1, 10 do
                        Bb.StudsOffset = Bb.StudsOffset + Vector3.new(0, 0.1, 0)
                        Lbl.TextTransparency = I / 10
                        Lbl.TextStrokeTransparency = 0.3 + (I / 10) * 0.7
                        task.wait(0.04)
                    end
                    Bb:Destroy()
                end)
            end
        end
    end

    local HudFrame = Instance.new("Frame")
    HudFrame.Size = UDim2.fromOffset(220, 50)
    HudFrame.Position = UDim2.new(0.5, -110, 0, 50)
    HudFrame.BackgroundColor3 = Color3.fromRGB(8, 8, 11)
    HudFrame.BackgroundTransparency = 0.18
    HudFrame.BorderSizePixel = 0
    HudFrame.Visible = false
    HudFrame.Parent = HudGui
    Ui.HudFrame = HudFrame

    local HudCorner = Instance.new("UICorner")
    HudCorner.CornerRadius = UDim.new(0, 2)
    HudCorner.Parent = HudFrame

    local HudStroke = Instance.new("UIStroke")
    HudStroke.Thickness = 1
    HudStroke.Transparency = 0.2
    HudStroke.Color = Color3.fromRGB(198, 28, 48)
    HudStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    HudStroke.Parent = HudFrame
    Ui.HudStroke = HudStroke

    local HudBarBg = Instance.new("Frame")
    HudBarBg.Size = UDim2.new(1, -16, 0, 10)
    HudBarBg.Position = UDim2.new(0, 8, 0, 30)
    HudBarBg.BackgroundColor3 = Color3.fromRGB(26, 26, 30)
    HudBarBg.BorderSizePixel = 0
    HudBarBg.Parent = HudFrame

    local HudBarFill = Instance.new("Frame")
    HudBarFill.Size = UDim2.new(1, 0, 1, 0)
    HudBarFill.BackgroundColor3 = Color3.fromRGB(198, 28, 48)
    HudBarFill.BorderSizePixel = 0
    HudBarFill.Parent = HudBarBg
    Ui.HudBarFill = HudBarFill

    for dih, Bar in ipairs({ HudBarBg, HudBarFill }) do
        local Bc = Instance.new("UICorner")
        Bc.CornerRadius = UDim.new(0, 1)
        Bc.Parent = Bar
    end

    local HudLabel = Instance.new("TextLabel")
    HudLabel.BackgroundTransparency = 1
    HudLabel.Size = UDim2.new(1, -16, 0, 20)
    HudLabel.Position = UDim2.new(0, 8, 0, 4)
    HudLabel.Font = Enum.Font.GothamBold
    HudLabel.TextSize = 14
    HudLabel.TextColor3 = Color3.new(1, 1, 1)
    HudLabel.TextXAlignment = Enum.TextXAlignment.Left
    HudLabel.RichText = true
    HudLabel.Parent = HudFrame

    Cvis:AddDivider()
    Cvis:AddToggle("HudEnabled", {
        Text = "Target HUD",
        Default = false,
        Callback = function(V)
            St.HudOn = V
        end,
    })
    Cvis:AddSlider("HudRange", {
        Text = "HUD Range",
        Default = 40,
        Min = 10,
        Max = 200,
        Rounding = 1,
        Suffix = " studs",
        Callback = function(V)
            St.HudRange = V
        end,
    })
    St.HudRange = 40

    Cx.Cnnct(Sv.Run.Heartbeat, function()
        local On = St.HudOn
        HudFrame.Visible = On
        if not On then
            return
        end
        local Char = Fn.Near(St.HudRange)
        if not Char then
            HudLabel.Text = '<font color="#8a8a96">NO TARGET</font>'
            HudBarFill.Size = UDim2.new(0, 0, 1, 0)
            return
        end
        local Hum = Char:FindFirstChildOfClass("Humanoid")
        local Hrp = Char:FindFirstChild("HumanoidRootPart")
        local Plr = Sv.Players:GetPlayerFromCharacter(Char)
        if not Hum or not Plr or not Hrp then
            return
        end
        local _, _, MyHrp = Cx.GetChar()
        local Dist = MyHrp and math.floor((Hrp.Position - MyHrp.Position).Magnitude) or 0
        HudLabel.Text = string.format(
            '%s  <font color="#8a8a96">%dm  /  %d HP</font>',
            string.upper((string.gsub(Plr.DisplayName, "[<>&]", ""))),
            Dist,
            math.floor(Hum.Health)
        )
        local Frac = math.clamp(Hum.Health / math.max(Hum.MaxHealth, 1), 0, 1)
        Sv.Tween:Create(
            HudBarFill,
            TweenInfo.new(0.25, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
            { Size = UDim2.new(Frac, 0, 1, 0) }
        ):Play()
        HudBarFill.BackgroundColor3 = Lib:GetAccent():Lerp(Color3.new(1, 1, 1), 1 - Frac)
        HudStroke.Color = Lib:GetAccent()
    end)

    local EspColor = Tb.Cust:AddRightGroupbox("extra colors")
    EspColor:AddColorGrid("ESPFill", {
        Text = "ESP Color",
        Default = Color3.fromRGB(170, 170, 170),
    })
    EspColor:AddColorGrid("ESPAttackColor", {
        Text = "Attacking Color",
        Default = Color3.fromRGB(225, 225, 225),
    })
    EspColor:AddDivider()
    EspColor:AddColorGrid("SnowColor", {
        Text = "Snow Color",
        WithWhite = true,
        Default = Color3.new(1, 1, 1),
    })

    Lib.OnPrimary = function(C)
        if Ui.Mobile and Ui.Mobile:FindFirstChild("ToggleBox") then
            Ui.Mobile.ToggleBox.BackgroundColor3 = C
        end
        if Ui.HudFrame then
            Ui.HudFrame.BackgroundColor3 = C
        end
    end

    Lib.OnTheme = function(C)
        if Ui.HudStroke then
            Ui.HudStroke.Color = C
        end
        if Ui.HudBarFill then
            Ui.HudBarFill.BackgroundColor3 = C
        end
        for dih, Key in ipairs({ "ESPFill", "HitboxVisColor" }) do
            local O = Lib.Options[Key]
            if O then
                O:SetValue(C)
            end
        end
    end

    Cx.AddCl(function()
        St.EspOn = false
        St.ChOn = false
        St.HmOn = false
        St.HsOn = false
        St.DmgOn = false
        St.HudOn = false
        Rt.OnHit = nil
        for Plr in pairs(Rt.EspMap) do
            Fn.KillEsp(Plr)
        end
        if Ui.EspFolder then
            Ui.EspFolder:Destroy()
            Ui.EspFolder = nil
        end
        if Ui.Esp2D then
            Ui.Esp2D:Destroy()
            Ui.Esp2D = nil
        end
        if Ui.HmGui then
            Ui.HmGui:Destroy()
            Ui.HmGui = nil
        end
        if Ui.HudGui then
            Ui.HudGui:Destroy()
            Ui.HudGui = nil
        end
    end)
end

do
    local Disp = Ui.Disp

    Disp:AddToggle("FOVEnabled", {
        Text = "Custom FOV",
        Default = false,
        Callback = function(V)
            St.FovOn = V
            if not V then
                Ware.Cam.FieldOfView = Cs.DefFov
            end
        end,
    })
    Disp:AddSlider("FOVAmount", {
        Text = "FOV",
        Default = 90,
        Min = 30,
        Max = 120,
        Rounding = 1,
        Callback = function(V)
            St.FovAmt = V
        end,
    })

    pcall(function()
        Rt.Ugs = UserSettings():GetService("UserGameSettings")
    end)
    Rt.SensBase = Rt.Ugs and Rt.Ugs.MouseSensitivity or 1

    function Fn.AplySens()
        local Ugs = Rt.Ugs
        if not Ugs then
            return
        end
        pcall(function()
            if St.SensOn then
                if Rt.SensLast == nil then
                    Rt.SensBase = Ugs.MouseSensitivity
                end
                Rt.SensLast = Rt.SensBase * St.SensMul
                Ugs.MouseSensitivity = Rt.SensLast
            elseif Rt.SensLast ~= nil then
                Rt.SensLast = nil
                Ugs.MouseSensitivity = Rt.SensBase
            end
        end)
    end

    if Rt.Ugs then
        Cx.Cnnct(Rt.Ugs:GetPropertyChangedSignal("MouseSensitivity"), function()
            if Rt.SensLast ~= nil and math.abs(Rt.Ugs.MouseSensitivity - Rt.SensLast) > 0.0001 then
                Rt.SensBase = Rt.Ugs.MouseSensitivity
                Fn.AplySens()
            end
        end)
    end

    Disp:AddToggle("SensEnabled", {
        Text = "Camera Sensitivity",
        Default = false,
        Callback = function(V)
            St.SensOn = V
            Fn.AplySens()
        end,
    })
    Disp:AddSlider("SensAmount", {
        Text = "Sensitivity Multiplier",
        Default = 1,
        Min = 0.5,
        Max = 3,
        Rounding = 1,
        Callback = function(V)
            St.SensMul = V
            Fn.AplySens()
        end,
    })

    Cx.Cnnct(Sv.Run.RenderStepped, function()
        Ware.Cam = workspace.CurrentCamera
        if St.FovOn then
            Ware.Cam.FieldOfView = St.FovAmt
        end
    end)

    function Fn.UnbindStr()
        pcall(function()
            Sv.Run:UnbindFromRenderStep(Cx.Gn.Stretch)
        end)
    end

    function Fn.BindStr()
        Fn.UnbindStr()
        Sv.Run:BindToRenderStep(Cx.Gn.Stretch, Enum.RenderPriority.Camera.Value + 1, function()
            local Cam = workspace.CurrentCamera
            Cam.CFrame = Cam.CFrame * CFrame.new(0, 0, 0, St.StrX, 0, 0, 0, St.StrY, 0, 0, 0, 1)
        end)
    end

    Disp:AddDivider()
    Disp:AddToggle("StretchEnabled", {
        Text = "Stretch Res",
        Default = false,
        Callback = function(V)
            St.StrOn = V
            if V then
                Fn.BindStr()
            else
                Fn.UnbindStr()
            end
        end,
    })
    Disp:AddSlider("StretchY", {
        Text = "Stretch Vertical",
        Default = 0.65,
        Min = 0.25,
        Max = 1,
        Rounding = 2,
        Callback = function(V)
            St.StrY = V
        end,
    })
    Disp:AddSlider("StretchX", {
        Text = "Stretch Horizontal",
        Default = 1,
        Min = 0.5,
        Max = 2,
        Rounding = 2,
        Callback = function(V)
            St.StrX = V
        end,
    })

    Disp:AddToggle("FPSCap", {
        Text = "Unlock FPS",
        Default = false,
        Callback = function(V)
            St.FpsCap = V
            if setfpscap then
                setfpscap(V and 0 or 60)
            end
        end,
    })

    function Fn.Headless(Char, On)
        if not Char then
            return
        end
        local Head = Char:FindFirstChild("Head")
        if not Head then
            return
        end
        local Tgts = { Head }
        for dih, D in ipairs(Head:GetChildren()) do
            if D:IsA("Decal") or D:IsA("Texture") then
                Tgts[#Tgts + 1] = D
            end
        end
        for dih, Inst in ipairs(Tgts) do
            if On then
                if Rt.HlSaved[Inst] == nil then
                    Rt.HlSaved[Inst] = Inst.Transparency
                end
                Inst.Transparency = 1
            else
                local Orig = Rt.HlSaved[Inst]
                if Orig ~= nil then
                    Inst.Transparency = Orig
                    Rt.HlSaved[Inst] = nil
                end
            end
        end
    end

    Disp:AddToggle("Headless", {
        Text = "Headless",
        Default = false,
        Callback = function(V)
            St.HlOn = V
            Fn.Headless(Ware.Plr.Character, V)
        end,
    })

    Cx.Cnnct(Ware.Plr.CharacterAdded, function(Char)
        task.wait(0.5)
        if St.HlOn then
            Fn.Headless(Char, true)
        end
    end)

    Cx.Cnnct(Sv.Run.Heartbeat, function(Dt)
        Rt.HlAcc = Rt.HlAcc + Dt
        if Rt.HlAcc < 0.5 then
            return
        end
        Rt.HlAcc = 0
        if St.HlOn then
            Fn.Headless(Ware.Plr.Character, true)
        end
    end)

    function Fn.LowPart(Inst)
        if Inst:IsA("BasePart") and not Inst:IsA("Terrain") then
            if Rt.LowParts[Inst] == nil then
                Rt.LowParts[Inst] = { Inst.Material, Inst.Reflectance, Inst.CastShadow }
            end
            Inst.Material = Enum.Material.SmoothPlastic
            Inst.Reflectance = 0
            Inst.CastShadow = false
        elseif Inst:IsA("ParticleEmitter")
            or Inst:IsA("Trail")
            or Inst:IsA("Smoke")
            or Inst:IsA("Fire")
            or Inst:IsA("Sparkles") then
            if Rt.LowFx[Inst] == nil then
                Rt.LowFx[Inst] = Inst.Enabled
            end
            Inst.Enabled = false
        end
    end

    Disp:AddToggle("LowGraphics", {
        Text = "Low Graphics",
        Default = false,
        Callback = function(V)
            St.LowGfx = V
            if V then
                pcall(function()
                    settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
                end)
                task.spawn(function()
                    local N = 0
                    for dih, Inst in ipairs(workspace:GetDescendants()) do
                        if not St.LowGfx then
                            return
                        end
                        pcall(Fn.LowPart, Inst)
                        N = N + 1
                        if N % 400 == 0 then
                            task.wait()
                        end
                    end
                end)
                if not Rt.LowConn then
                    Rt.LowConn = workspace.DescendantAdded:Connect(function(Inst)
                        if St.LowGfx then
                            pcall(Fn.LowPart, Inst)
                        end
                    end)
                end
            else
                if Rt.LowConn then
                    Rt.LowConn:Disconnect()
                    Rt.LowConn = nil
                end
                for Inst, Vals in pairs(Rt.LowParts) do
                    pcall(function()
                        Inst.Material, Inst.Reflectance, Inst.CastShadow = Vals[1], Vals[2], Vals[3]
                    end)
                end
                for Inst, En in pairs(Rt.LowFx) do
                    pcall(function()
                        Inst.Enabled = En
                    end)
                end
                table.clear(Rt.LowParts)
                table.clear(Rt.LowFx)
            end
        end,
    })

    Ui.Misc = Tb.Misc:AddLeftGroupbox("misc")
    Ui.Srv = Tb.Misc:AddRightGroupbox("server")

    Ui.Misc:AddButton({
        Text = "Reset Character",
        Func = function()
            local _, Hum = Cx.GetChar()
            if Hum then
                Hum.Health = 0
            end
        end,
    })
    Ui.Misc:AddButton({
        Text = "Reset Hitboxes",
        Func = Fn.ResetHb,
    })

    function Fn.Hop()
        task.wait(0.05 + math.random() * 0.08)
        local Ok, Result = pcall(function()
            local Base = "https://games.roblox" .. ".com/v1/games/"
            local Url = Base .. tostring(game.PlaceId) .. "/servers/Public?sortOrder=Asc&limit=100"
            local Raw = game:HttpGet(Url)
            return Sv.Http:JSONDecode(Raw)
        end)
        if not Ok or not Result or not Result.data then
            Lib:Notify("server list failed", 3)
            return
        end
        for dih, Srv in ipairs(Result.data) do
            if Srv.id ~= game.JobId and Srv.playing < Srv.maxPlayers then
                Sv.TP:TeleportToPlaceInstance(game.PlaceId, Srv.id, Ware.Plr)
                return
            end
        end
        Lib:Notify("no open servers found", 3)
    end

    Ui.Srv:AddButton({
        Text = "Rejoin",
        Func = function()
            if #Sv.Players:GetPlayers() <= 1 then
                Ware.Plr:Kick("\nrejoining")
                task.wait()
                Sv.TP:Teleport(game.PlaceId, Ware.Plr)
            else
                Sv.TP:TeleportToPlaceInstance(game.PlaceId, game.JobId, Ware.Plr)
            end
        end,
    })
    Ui.Srv:AddButton({
        Text = "Server Hop",
        Func = Fn.Hop,
    })
    Ui.Srv:AddButton({
        Text = "Copy Job ID",
        Func = function()
            if setclipboard then
                setclipboard(game.JobId)
                Lib:Notify("copied", 2)
            end
        end,
    })
    Ui.Srv:AddDivider()
    Ui.Srv:AddToggle("AutoServerHop", {
        Text = "Auto Server Hop",
        Default = false,
        Callback = function(V)
            St.HopOn = V
        end,
    })
    Ui.Srv:AddSlider("AutoHopMinPlayers", {
        Text = "Hop Below",
        Default = 2,
        Min = 1,
        Max = 20,
        Rounding = 0,
        Suffix = " players",
        Callback = function(V)
            St.HopMin = V
        end,
    })
    St.HopMin = 2

    Rt.HopThread = task.spawn(function()
        while not Lib.Unloaded do
            task.wait(15)
            if St.HopOn and #Sv.Players:GetPlayers() < St.HopMin then
                Fn.Hop()
            end
        end
    end)

    Ui.Srv:AddDivider()
    Ui.Srv:AddToggle("JoinLeaveNotify", {
        Text = "Join/Leave Notify",
        Default = false,
        Callback = function(V)
            St.JoinNt = V
        end,
    })

    Cx.Cnnct(Sv.Players.PlayerAdded, function(Plr)
        if St.JoinNt then
            Lib:Notify(Plr.Name .. " joined", 3)
        end
    end)
    Cx.Cnnct(Sv.Players.PlayerRemoving, function(Plr)
        if St.JoinNt then
            Lib:Notify(Plr.Name .. " left", 3)
        end
    end)

    local SnowBox = Tb.Cust:AddRightGroupbox("snow")
    if SnowBox._frame then
        SnowBox._frame.LayoutOrder = 60
    end

    local SnowGui = Instance.new("ScreenGui")
    SnowGui.Name = Cx.Gn.Snow
    SnowGui.ResetOnSpawn = false
    SnowGui.IgnoreGuiInset = true
    SnowGui.DisplayOrder = ((Lib.ScreenGui and Lib.ScreenGui.DisplayOrder) or 999) - 1
    Cx.ParentUi(SnowGui)
    Ui.SnowGui = SnowGui

    for I = 1, Cs.MaxFlake do
        local Sz = Rt.SnowRng:NextInteger(2, 5)
        local F = Instance.new("Frame")
        F.Size = UDim2.fromOffset(Sz, Sz)
        F.BackgroundColor3 = Color3.new(1, 1, 1)
        F.BackgroundTransparency = Rt.SnowRng:NextNumber(0.1, 0.5)
        F.BorderSizePixel = 0
        F.Visible = false
        F.Parent = SnowGui
        local Corner = Instance.new("UICorner")
        Corner.CornerRadius = UDim.new(1, 0)
        Corner.Parent = F
        Rt.Flakes[I] = {
            Frame = F,
            X = Rt.SnowRng:NextNumber(),
            Y = Rt.SnowRng:NextNumber(-0.1, 1),
            Spd = Rt.SnowRng:NextNumber(0.05, 0.14),
            Sway = Rt.SnowRng:NextNumber(5, 25),
            Freq = Rt.SnowRng:NextNumber(0.5, 1.5),
            Phase = Rt.SnowRng:NextNumber(0, 6.28),
        }
    end

    SnowBox:AddToggle("SnowEnabled", {
        Text = "Snow",
        Default = true,
        Callback = function(V)
            St.SnOn = V
        end,
    })
    SnowBox:AddSlider("SnowAmount", {
        Text = "Flakes",
        Default = 80,
        Min = 10,
        Max = Cs.MaxFlake,
        Rounding = 0,
        Callback = function(V)
            St.SnCount = V
        end,
    })
    SnowBox:AddSlider("SnowSpeed", {
        Text = "Fall Speed",
        Default = 1,
        Min = 0.3,
        Max = 3,
        Rounding = 2,
        Callback = function(V)
            St.SnSpeed = V
        end,
    })

    Cx.Cnnct(Sv.Run.RenderStepped, function(Dt)
        SnowGui.Enabled = St.SnOn and Lib.Toggled ~= false
        if not SnowGui.Enabled then
            return
        end
        local Tint = (Lib.Options.SnowColor and Lib.Options.SnowColor.Value) or Color3.new(1, 1, 1)
        Rt.SnowT = Rt.SnowT + Dt
        for I = 1, Cs.MaxFlake do
            local Fl = Rt.Flakes[I]
            Fl.Frame.BackgroundColor3 = Tint
            if I <= St.SnCount then
                Fl.Y = Fl.Y + Fl.Spd * St.SnSpeed * Dt
                if Fl.Y > 1.03 then
                    Fl.Y = -0.03
                    Fl.X = Rt.SnowRng:NextNumber()
                end
                local Sx = math.sin(Rt.SnowT * Fl.Freq + Fl.Phase) * Fl.Sway
                Fl.Frame.Position = UDim2.new(Fl.X, Sx, Fl.Y, 0)
                Fl.Frame.Visible = true
            else
                Fl.Frame.Visible = false
            end
        end
    end)

    local WmGui = Instance.new("ScreenGui")
    WmGui.Name = Cx.Gn.Watermark
    WmGui.ResetOnSpawn = false
    WmGui.IgnoreGuiInset = true
    Cx.ParentUi(WmGui)
    Ui.WmGui = WmGui

    local WmLabel = Instance.new("TextLabel")
    WmLabel.AutomaticSize = Enum.AutomaticSize.X
    WmLabel.Size = UDim2.fromOffset(0, 26)
    WmLabel.Position = UDim2.new(0, 110, 0, 8)
    WmLabel.BackgroundColor3 = Color3.fromRGB(8, 8, 11)
    WmLabel.BackgroundTransparency = 0.15
    WmLabel.BorderSizePixel = 0
    WmLabel.Font = Enum.Font.GothamBold
    WmLabel.TextSize = 12
    WmLabel.TextColor3 = Color3.new(1, 1, 1)
    WmLabel.Visible = false
    WmLabel.RichText = true
    WmLabel.Parent = WmGui
    Ui.WmLabel = WmLabel

    local WmBar = Instance.new("Frame")
    WmBar.Size = UDim2.new(0, 2, 1, 0)
    WmBar.Position = UDim2.new(0, -12, 0, 0)
    WmBar.BackgroundColor3 = Lib:GetAccent()
    WmBar.BorderSizePixel = 0
    WmBar.Parent = WmLabel
    Ui.WmBar = WmBar

    local WmCorner = Instance.new("UICorner")
    WmCorner.CornerRadius = UDim.new(0, 2)
    WmCorner.Parent = WmLabel

    local WmPad = Instance.new("UIPadding")
    WmPad.PaddingLeft = UDim.new(0, 12)
    WmPad.PaddingRight = UDim.new(0, 12)
    WmPad.Parent = WmLabel

    local WmStroke = Instance.new("UIStroke")
    WmStroke.Thickness = 1
    WmStroke.Transparency = 0.2
    WmStroke.Color = Lib:GetAccent()
    WmStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    WmStroke.Parent = WmLabel
    Ui.WmStroke = WmStroke

    local FeatGui = Instance.new("ScreenGui")
    FeatGui.Name = Cx.Gn.Features
    FeatGui.ResetOnSpawn = false
    FeatGui.IgnoreGuiInset = true
    Cx.ParentUi(FeatGui)
    Ui.FeatGui = FeatGui

    local FeatList = Instance.new("Frame")
    FeatList.Size = UDim2.fromOffset(240, 0)
    FeatList.AutomaticSize = Enum.AutomaticSize.Y
    FeatList.Position = UDim2.new(0, 110, 0, 42)
    FeatList.BackgroundTransparency = 1
    FeatList.Visible = false
    FeatList.Parent = FeatGui
    Ui.FeatList = FeatList

    local FeatLay = Instance.new("UIListLayout")
    FeatLay.Padding = UDim.new(0, 4)
    FeatLay.SortOrder = Enum.SortOrder.LayoutOrder
    FeatLay.Parent = FeatList

    function Fn.AddFeat(Id, Label, KeyId, Order)
        Label = string.upper(Label)
        local KeyText = ""
        local Ko = KeyId and Lib.Options[KeyId]
        if Ko and Ko.Value and Ko.Value ~= "None" then
            KeyText = "[" .. tostring(Ko.Value) .. "]"
        end
        local Tw = Sv.Text:GetTextSize(Label, 12, Enum.Font.GothamBold, Vector2.new(400, 20)).X
        local Kw = 0
        if KeyText ~= "" then
            Kw = Sv.Text:GetTextSize(KeyText, 11, Enum.Font.GothamBold, Vector2.new(200, 20)).X + 12
        end
        local Row = Instance.new("Frame")
        Row.Size = UDim2.fromOffset(math.floor(Tw + Kw + 34), 24)
        Row.BackgroundColor3 = Color3.fromRGB(8, 8, 11)
        Row.BackgroundTransparency = 1
        Row.BorderSizePixel = 0
        Row.LayoutOrder = Order
        Row.Parent = FeatList
        local Rc = Instance.new("UICorner")
        Rc.CornerRadius = UDim.new(0, 2)
        Rc.Parent = Row
        local Rs = Instance.new("UIStroke")
        Rs.Thickness = 1
        Rs.Transparency = 1
        Rs.Color = Lib:GetAccent()
        Rs.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        Rs.Parent = Row
        local Bar = Instance.new("Frame")
        Bar.Size = UDim2.fromOffset(2, 14)
        Bar.Position = UDim2.fromOffset(8, 5)
        Bar.BackgroundColor3 = Lib:GetAccent()
        Bar.BackgroundTransparency = 1
        Bar.BorderSizePixel = 0
        Bar.Parent = Row
        local Bc = Instance.new("UICorner")
        Bc.CornerRadius = UDim.new(0, 0)
        Bc.Parent = Bar
        local Lbl = Instance.new("TextLabel")
        Lbl.Position = UDim2.fromOffset(18, 0)
        Lbl.Size = UDim2.fromOffset(Tw + 6, 24)
        Lbl.BackgroundTransparency = 1
        Lbl.Text = Label
        Lbl.TextColor3 = Color3.new(1, 1, 1)
        Lbl.Font = Enum.Font.GothamBold
        Lbl.TextSize = 12
        Lbl.TextXAlignment = Enum.TextXAlignment.Left
        Lbl.TextTransparency = 1
        Lbl.Parent = Row
        local Klbl
        if KeyText ~= "" then
            Klbl = Instance.new("TextLabel")
            Klbl.AnchorPoint = Vector2.new(1, 0)
            Klbl.Position = UDim2.new(1, -8, 0, 0)
            Klbl.Size = UDim2.fromOffset(Kw, 24)
            Klbl.BackgroundTransparency = 1
            Klbl.Text = KeyText
            Klbl.TextColor3 = Color3.fromRGB(150, 150, 150)
            Klbl.Font = Enum.Font.GothamBold
            Klbl.TextSize = 11
            Klbl.TextXAlignment = Enum.TextXAlignment.Right
            Klbl.TextTransparency = 1
            Klbl.Parent = Row
        end
        local Info = TweenInfo.new(0.3, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
        Sv.Tween:Create(Row, Info, { BackgroundTransparency = 0.15 }):Play()
        Sv.Tween:Create(Rs, Info, { Transparency = 0.4 }):Play()
        Sv.Tween:Create(Bar, Info, { BackgroundTransparency = 0 }):Play()
        Sv.Tween:Create(Lbl, Info, { TextTransparency = 0 }):Play()
        if Klbl then
            Sv.Tween:Create(Klbl, Info, { TextTransparency = 0.1 }):Play()
        end
        return { Frame = Row, Bar = Bar, Stroke = Rs, Lbl = Lbl, Klbl = Klbl }
    end

    function Fn.KillFeat(R)
        local Info = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        Sv.Tween:Create(R.Frame, Info, { BackgroundTransparency = 1 }):Play()
        Sv.Tween:Create(R.Stroke, Info, { Transparency = 1 }):Play()
        Sv.Tween:Create(R.Bar, Info, { BackgroundTransparency = 1 }):Play()
        Sv.Tween:Create(R.Lbl, Info, { TextTransparency = 1 }):Play()
        if R.Klbl then
            Sv.Tween:Create(R.Klbl, Info, { TextTransparency = 1 }):Play()
        end
        task.delay(0.25, function()
            if R.Frame.Parent then
                R.Frame:Destroy()
            end
        end)
    end

    Ui.Menu = Tb.Set:AddRightGroupbox("Menu")
    local Menu = Ui.Menu
    Menu:AddButton({
        Text = "View Changelog",
        Func = function()
            Lib:ShowChangelog(Lib.Changelog.version, Lib.Changelog.notes)
        end,
    })
    Menu:AddToggle("ChangelogOnStart", {
        Text = "Show Changelog On Start",
        Default = Lib:GetFlag("changelog", true),
        Callback = function(V)
            Lib:SetFlag("changelog", V)
        end,
    })
    Menu:AddDivider()
    Menu:AddLabel("Menu bind"):AddKeyPicker("MenuKeybind", {
        Default = "M",
        NoUI = true,
        Text = "Menu keybind",
    })
    Menu:AddLabel("Panic key"):AddKeyPicker("PanicKeybind", {
        Default = "P",
        NoUI = true,
        Text = "Panic key",
    })
    Menu:AddButton("Unload", function()
        Lib:Unload()
    end)
    Menu:AddDivider()
    Menu:AddSlider("UIScaleSlider", {
        Text = "UI Scale",
        Default = 1,
        Min = 0.6,
        Max = 1.4,
        Rounding = 2,
        Callback = function(V)
            Lib:SetScale(V)
        end,
    })
    Menu:AddDivider()
    Menu:AddSlider("MenuTransparency", {
        Text = "UI Transparency",
        Default = 0.08,
        Min = 0.05,
        Max = 0.9,
        Rounding = 2,
        Callback = function(V)
            Lib:SetTransparency(V)
        end,
    })
    Menu:AddToggle("PerformanceStats", {
        Text = "Performance Stats",
        Default = false,
        Callback = function(V)
            St.PerfOn = V
            WmLabel.Visible = V
        end,
    })
    Menu:AddToggle("ActiveFeatures", {
        Text = "Active Features",
        Default = false,
        Callback = function(V)
            St.FeatOn = V
            FeatList.Visible = V
        end,
    })

    Lib.ToggleKeybind = Lib.Options.MenuKeybind
    Lib.PanicKeybind = Lib.Options.PanicKeybind

    Cx.Cnnct(Sv.Run.Heartbeat, function(Dt)
        if not Lib.RainbowOn then
            return
        end
        Rt.RainHue = (Rt.RainHue + Dt * 0.15) % 1
        local Col = Color3.fromHSV(Rt.RainHue, 0.8, 1)
        pcall(function()
            if Lib.SetAccentColor then
                Lib:SetAccentColor(Col)
            else
                Lib.AccentColor = Col
            end
        end)
    end)

    Cx.Cnnct(Sv.Run.Heartbeat, function(Dt)
        Rt.FeatAcc = Rt.FeatAcc + Dt
        if Rt.FeatAcc < 0.15 then
            return
        end
        Rt.FeatAcc = 0
        if not FeatList.Visible then
            return
        end
        local Accent = Lib:GetAccent()
        for I, F in ipairs(Cs.FeatList) do
            local T = Lib.Toggles[F[1]]
            local On = T and T.Value
            local Row = Rt.FeatRows[F[1]]
            if On and not Row then
                Rt.FeatRows[F[1]] = Fn.AddFeat(F[1], F[2], F[3], I)
            elseif not On and Row then
                Fn.KillFeat(Row)
                Rt.FeatRows[F[1]] = nil
            end
        end
        for dih, R in pairs(Rt.FeatRows) do
            R.Bar.BackgroundColor3 = Accent
            R.Stroke.Color = Accent
        end
    end)

    Cx.Cnnct(Sv.Run.RenderStepped, function()
        Rt.WmFrames = Rt.WmFrames + 1
        local Now = tick()
        if Now - Rt.WmLastT >= 0.5 then
            Rt.WmFps = math.floor(Rt.WmFrames / (Now - Rt.WmLastT))
            Rt.WmFrames = 0
            Rt.WmLastT = Now
        end
    end)

    Cx.Cnnct(Sv.Run.Heartbeat, function()
        if not WmLabel.Visible then
            return
        end
        local Ping = 0
        pcall(function()
            Ping = math.floor(Ware.Plr:GetNetworkPing() * 1000)
        end)
        local Ac = Lib:GetAccent()
        local Hex = string.format(
            "#%02X%02X%02X",
            math.floor(Ac.R * 255 + 0.5),
            math.floor(Ac.G * 255 + 0.5),
            math.floor(Ac.B * 255 + 0.5)
        )
        WmLabel.Text = string.format(
            '<font color="%s">WARE</font>.GG  <font color="#5c5c68">/</font>  %d <font color="#8a8a96">FPS</font>  <font color="#5c5c68">/</font>  %d <font color="#8a8a96">MS</font>  <font color="#5c5c68">/</font>  %d <font color="#8a8a96">PLAYERS</font>',
            Hex,
            Rt.WmFps,
            Ping,
            #Sv.Players:GetPlayers()
        )
        WmStroke.Color = Ac
        WmBar.BackgroundColor3 = Ac
    end)

    Cx.AddCl(function()
        St.FovOn = false
        Ware.Cam.FieldOfView = Cs.DefFov
        St.SensOn = false
        Fn.AplySens()
        St.StrOn = false
        Fn.UnbindStr()
        St.FpsCap = false
        if setfpscap then
            pcall(setfpscap, 60)
        end
        St.HlOn = false
        Fn.Headless(Ware.Plr.Character, false)
        table.clear(Rt.HlSaved)
        St.LowGfx = false
        if Rt.LowConn then
            pcall(function()
                Rt.LowConn:Disconnect()
            end)
            Rt.LowConn = nil
        end
        for Inst, Vals in pairs(Rt.LowParts) do
            pcall(function()
                Inst.Material, Inst.Reflectance, Inst.CastShadow = Vals[1], Vals[2], Vals[3]
            end)
        end
        for Inst, En in pairs(Rt.LowFx) do
            pcall(function()
                Inst.Enabled = En
            end)
        end
        table.clear(Rt.LowParts)
        table.clear(Rt.LowFx)
        St.HopOn = false
        St.JoinNt = false
        St.SnOn = false
        St.FeatOn = false
        St.PerfOn = false
        Lib.RainbowOn = false
        if Ui.SnowGui then
            Ui.SnowGui:Destroy()
            Ui.SnowGui = nil
        end
        if Ui.WmGui then
            Ui.WmGui:Destroy()
            Ui.WmGui = nil
        end
        if Ui.FeatGui then
            Ui.FeatGui:Destroy()
            Ui.FeatGui = nil
        end
        table.clear(Rt.FeatRows)
        table.clear(Rt.Flakes)
    end)
end

Tm:SetLibrary(Lib)
Sm:SetLibrary(Lib)
Sm:IgnoreThemeSettings()
Tm:SetFolder("ware.gg")
Sm:SetFolder("ware.gg/main")
-- ===== configs overview + quick actions =====
do
    local Dir = "ware.gg/main"
    Rt.CfgLast = nil
    Rt.CfgDirty = true
    Rt.CfgAt = 0
    Rt.CfgArm = nil
    Rt.CfgArmAt = 0
    Rt.CfgTxt = {}
    Rt.CfgDef = nil
    Rt.TgQuiet = 0

    local function Say(Text)
        local Low = string.lower(tostring(Text))
        local Kind = nil
        if string.find(Low, "could not", 1, true) or string.find(Low, "not ready", 1, true)
            or string.find(Low, "not a valid", 1, true) or string.find(Low, "name is taken", 1, true) then
            Kind = "warn"
        end
        pcall(function()
            Lib:Notify(Text, 2.5, Kind)
        end)
    end

    local function Confirm(Key)
        local Now = os.clock()
        if Rt.CfgArm == Key and Now - Rt.CfgArmAt < 3 then
            Rt.CfgArm = nil
            return true
        end
        Rt.CfgArm = Key
        Rt.CfgArmAt = Now
        Say("Press again to confirm")
        return false
    end

    function Fn.CfgList()
        if type(Sm.List) == "function" then
            local Ok, L = pcall(Sm.List, Sm)
            if Ok and type(L) == "table" then
                return L
            end
        end
        local Out = {}
        if listfiles and isfolder and isfolder(Dir .. "/configs") then
            local Ok, Files = pcall(listfiles, Dir .. "/configs")
            if Ok and type(Files) == "table" then
                for dih, F in ipairs(Files) do
                    local N = string.match(tostring(F), "([^/\\]+)%.json$")
                    if N then
                        Out[#Out + 1] = N
                    end
                end
            end
        end
        return Out
    end

    function Fn.CfgAuto()
        if type(Sm.GetAutoload) == "function" then
            local Ok, N = pcall(Sm.GetAutoload, Sm)
            if Ok then
                if type(N) == "string" and N ~= "" then
                    return N
                end
                return nil
            end
        end
        if isfile and readfile and isfile(Dir .. "/autoload.txt") then
            local Ok, T = pcall(readfile, Dir .. "/autoload.txt")
            if Ok then
                T = string.gsub(tostring(T), "^%s+", "")
                T = string.gsub(T, "%s+$", "")
                if T ~= "" then
                    return T
                end
            end
        end
        return nil
    end

    local function SetLbl(Lbl, Text)
        if Lbl and Rt.CfgTxt[Lbl] ~= Text then
            Rt.CfgTxt[Lbl] = Text
            pcall(function()
                Lbl:SetText(Text)
            end)
        end
    end

    function Fn.CfgRefresh()
        local List = Fn.CfgList()
        local Auto = Fn.CfgAuto()
        local On = 0
        for dih, F in ipairs(Cs.FeatList) do
            local Tg = Lib.Toggles[F[1]]
            if Tg and Tg.Value then
                On = On + 1
            end
        end
        SetLbl(Ui.CfgCount, "Saved configs  " .. #List)
        SetLbl(Ui.CfgAuto, "Autoload  " .. (Auto or "none"))
        SetLbl(Ui.CfgLast, "Last loaded  " .. (Rt.CfgLast or "none"))
        SetLbl(Ui.CfgOn, "Features on  " .. On .. " of " .. #Cs.FeatList)
    end

    function Fn.CfgReload()
        local N = Rt.CfgLast
        if not N then
            Say("Load a config first")
            return
        end
        if type(Sm.Load) ~= "function" then
            Say("Config system not ready")
            return
        end
        local Ok, R, Msg = pcall(Sm.Load, Sm, N)
        if Ok and R ~= false then
            Say("Reloaded " .. N)
        else
            Say(tostring(Ok and Msg or "Could not load " .. N))
        end
    end

    function Fn.CfgSaveLast()
        local N = Rt.CfgLast
        if not N then
            Say("Load a config first")
            return
        end
        if type(Sm.Save) ~= "function" then
            Say("Config system not ready")
            return
        end
        if not Confirm("save") then
            return
        end
        local Ok, R, Msg = pcall(Sm.Save, Sm, N)
        if Ok and R ~= false then
            Say("Saved over " .. N)
        else
            Say(tostring(Ok and Msg or "Could not save " .. N))
        end
    end

    function Fn.CfgAllOff()
        Rt.TgQuiet = os.clock() + 0.7
        local N = 0
        for dih, F in ipairs(Cs.FeatList) do
            local Tg = Lib.Toggles[F[1]]
            if Tg and Tg.Value then
                if pcall(function()
                    Tg:SetValue(false)
                end) then
                    N = N + 1
                end
            end
        end
        Rt.CfgDirty = true
        Say(N == 0 and "Nothing was on" or ("Turned off " .. N .. (N == 1 and " feature" or " features")))
    end

    function Fn.CfgSnapshot()
        local Skip = {
            ConfigAutoload = true,
            ConfigName = true,
            ConfigList = true,
            ConfigTag = true,
            ConfigImportCode = true,
            PanicKeybind = true,
        }
        local Pick = { SmartWeaveMode = true }
        Rt.CfgDef = {}
        for Id, T in pairs(Lib.Toggles) do
            if not Skip[Id] and type(T.Value) == "boolean" then
                Rt.CfgDef["T:" .. Id] = { T, T.Value }
            end
        end
        for Id, O in pairs(Lib.Options) do
            local V = O.Value
            if not Skip[Id] and (type(V) == "number" or (type(V) == "string" and Pick[Id])) then
                Rt.CfgDef["O:" .. Id] = { O, V }
            end
        end
    end

    function Fn.CfgReset()
        local Def = Rt.CfgDef
        if not Def then
            Say("Defaults not ready yet")
            return
        end
        if not Confirm("reset") then
            return
        end
        Rt.TgQuiet = os.clock() + 0.7
        local N = 0
        for dih, E in pairs(Def) do
            local Obj, V = E[1], E[2]
            if Obj.Value ~= V then
                if pcall(function()
                    Obj:SetValue(V)
                end) then
                    N = N + 1
                end
            end
        end
        Rt.CfgDirty = true
        Say(N == 0 and "Already on defaults" or ("Reset " .. N .. " settings"))
    end

    function Fn.CfgAfterAutoload()
        if not Rt.CfgLast then
            Rt.CfgLast = Fn.CfgAuto()
        end
        Rt.CfgDirty = true
    end

    local function Wrap(Name, After)
        local Old = Sm[Name]
        if type(Old) ~= "function" then
            return
        end
        pcall(function()
            Sm[Name] = function(Self, ...)
                local R = table.pack(Old(Self, ...))
                pcall(After, R, ...)
                return table.unpack(R, 1, R.n)
            end
        end)
    end

    Wrap("Load", function(R, Name)
        if R[1] ~= false then
            local N = type(R[2]) == "string" and R[2] or Name
            if type(N) == "string" and N ~= "" then
                Rt.CfgLast = N
            end
            Rt.TgQuiet = os.clock() + 0.7
        end
        Rt.CfgDirty = true
    end)
    for dih, Name in ipairs({ "Save", "Delete", "SetAutoload", "ClearAutoload" }) do
        Wrap(Name, function()
            Rt.CfgDirty = true
        end)
    end

    -- ---------- custom config manager ----------
    -- colours come from the library's own scheme so every widget matches the rest of the menu
    local function Sch(Key, Def)
        local S = Lib.Scheme
        local V = type(S) == "table" and S[Key] or nil
        if typeof(V) == "Color3" then
            return V
        end
        return Def
    end
    local TXT = Sch("FontColor", Color3.fromRGB(245, 245, 245))
    local DIM = Sch("InactiveColor", Color3.fromRGB(125, 125, 125))
    local PANEL = Sch("PanelColor", Color3.fromRGB(40, 40, 40))
    local EDGE = Sch("OutlineColor", Color3.fromRGB(120, 120, 120))
    local INK = Color3.fromRGB(20, 20, 20)
    local WARN = Color3.fromRGB(255, 170, 70)
    local TAGC = {
        legit = Color3.fromRGB(88, 204, 130),
        risky = Color3.fromRGB(236, 184, 64),
        blatant = Color3.fromRGB(236, 76, 84),
    }
    local TAGS = { "legit", "risky", "blatant" }
    Rt.CfgReg = {}
    Rt.CfgSel = nil
    Rt.CfgSelTouched = false
    Rt.CfgFilter = ""
    Rt.CfgSig = ""
    Rt.CfgAc = nil
    Rt.CfgHex = "#C61C30"
    Rt.CfgMode = "stock"
    local U = {}

    local function N(Class, Props, Parent)
        local O = Instance.new(Class)
        for K, V in pairs(Props or {}) do
            O[K] = V
        end
        if Parent then
            O.Parent = Parent
        end
        return O
    end

    local function Accent()
        local Ok, C = pcall(function()
            return Lib:GetAccent()
        end)
        if Ok and typeof(C) == "Color3" then
            return C
        end
        return Color3.fromRGB(198, 28, 48)
    end

    local function Mix(C, T)
        return C:Lerp(Color3.new(1, 1, 1), T)
    end

    -- readable text on a colour: dark on light fills, white on dark ones
    local function Ink(C)
        local L = 0.2126 * C.R + 0.7152 * C.G + 0.0722 * C.B
        if L > 0.55 then
            return Color3.fromRGB(20, 20, 20)
        end
        return Color3.new(1, 1, 1)
    end

    -- T is a lightening amount for accent-coloured things, or "ink" for text that sits on the accent
    local function Tone(T, Ac)
        Ac = Ac or Accent()
        if T == "ink" then
            return Ink(Ac)
        end
        return Mix(Ac, T or 0)
    end

    local function HexOf(C)
        return string.format(
            "#%02X%02X%02X",
            math.floor(C.R * 255 + 0.5),
            math.floor(C.G * 255 + 0.5),
            math.floor(C.B * 255 + 0.5)
        )
    end

    local function Reg(Obj, Prop, T)
        Rt.CfgReg[#Rt.CfgReg + 1] = { Obj, Prop, T or 0 }
        Obj[Prop] = Tone(T)
    end

    function Fn.CfgTheme()
        local Ac = Accent()
        if Rt.CfgAc ~= Ac then
            Rt.CfgAc = Ac
            Rt.CfgHex = HexOf(Ac)
            for dih, R in ipairs(Rt.CfgReg) do
                if R[1].Parent then
                    R[1][R[2]] = Tone(R[3], Ac)
                end
            end
            Rt.CfgSig = ""
        end
    end

    local function Tw(Obj, Time, Goal)
        pcall(function()
            Sv.Tween:Create(Obj, TweenInfo.new(Time, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), Goal):Play()
        end)
    end

    local function Clean(Text)
        local S = string.gsub(tostring(Text or ""), "[^%w _%-]", "")
        S = string.gsub(S, "^%s+", "")
        S = string.gsub(S, "%s+$", "")
        return S
    end

    local function Has(List, Name)
        for dih, V in ipairs(List) do
            if string.lower(V) == string.lower(Name) then
                return true
            end
        end
        return false
    end

    local function EnsureDir(Path)
        if not (makefolder and isfolder) then
            return
        end
        local Cur = ""
        for Part in string.gmatch(Path, "[^/]+") do
            Cur = Cur == "" and Part or (Cur .. "/" .. Part)
            if not isfolder(Cur) then
                pcall(makefolder, Cur)
            end
        end
    end

    local function CanDo(Name)
        return type(Sm[Name]) == "function"
    end

    local function Tags(Names)
        local Out = {}
        if CanDo("AllTags") then
            local Ok, T = pcall(Sm.AllTags, Sm, Names)
            if Ok and type(T) == "table" then
                for dih, Nm in ipairs(Names) do
                    if type(T[Nm]) == "string" then
                        Out[Nm] = T[Nm]
                    end
                end
            end
        end
        if CanDo("GetTag") then
            for dih, Nm in ipairs(Names) do
                if not Out[Nm] then
                    local Ok, T = pcall(Sm.GetTag, Sm, Nm)
                    if Ok and type(T) == "string" then
                        Out[Nm] = T
                    end
                end
            end
        end
        return Out
    end

    local function Clamp(V, Lo, Hi)
        return math.max(Lo, math.min(Hi, V))
    end

    -- the library's click ripple, so custom buttons feel like the stock ones
    local function Ripple(B)
        pcall(function()
            local Sc = (Lib.ScaleObj and Lib.ScaleObj.Scale) or 1
            local M = Sv.UIS:GetMouseLocation()
            local Sz, Ps = B.AbsoluteSize, B.AbsolutePosition
            local W, H = Sz.X / Sc, Sz.Y / Sc
            local RX = Clamp((M.X - Ps.X) / Sc, 0, W)
            local RY = Clamp((M.Y - Ps.Y) / Sc, 0, H)
            local D = math.max(W, H) * 2.4
            local Ring = N("Frame", {
                AnchorPoint = Vector2.new(0.5, 0.5),
                Position = UDim2.fromOffset(RX, RY),
                Size = UDim2.fromOffset(0, 0),
                BackgroundColor3 = Color3.new(1, 1, 1),
                BackgroundTransparency = 0.55,
                BorderSizePixel = 0,
                ZIndex = B.ZIndex + 2,
            }, B)
            N("UICorner", { CornerRadius = UDim.new(1, 0) }, Ring)
            Sv.Tween:Create(Ring, TweenInfo.new(0.5, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
                Size = UDim2.fromOffset(D, D),
                BackgroundTransparency = 1,
            }):Play()
            task.delay(0.55, function()
                if Ring.Parent then
                    Ring:Destroy()
                end
            end)
        end)
    end

    -- a looping tween (pulses, sweeps); never allowed to break the build
    local function Loop(Obj, Time, Goal, Delay)
        pcall(function()
            Sv.Tween:Create(Obj, TweenInfo.new(Time, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, false, Delay or 0), Goal):Play()
        end)
    end

    -- a soft white highlight across the top half, drawn over the fill
    local function Gloss(Parent, Radius, Strength)
        local G = N("Frame", {
            Name = "Gloss",
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundColor3 = Color3.new(1, 1, 1),
            BackgroundTransparency = 0,
            BorderSizePixel = 0,
            Active = false,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(0, Radius) }, G)
        N("UIGradient", {
            Rotation = 90,
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1 - Strength),
                NumberSequenceKeypoint.new(0.55, 1),
                NumberSequenceKeypoint.new(1, 1),
            }),
        }, G)
        return G
    end

    -- Kind: "accent" (filled), "ghost" (panel), "danger". Accent text turns white on dark accents.
    local function MkBtn(Parent, Text, Kind, Click)
        local B = N("TextButton", {
            Text = Text,
            Font = Enum.Font.GothamBold,
            TextSize = 12,
            TextColor3 = TXT,
            TextTruncate = Enum.TextTruncate.AtEnd,
            AutoButtonColor = false,
            BorderSizePixel = 0,
            ClipsDescendants = true,
            BackgroundColor3 = PANEL,
            BackgroundTransparency = 0.1,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(0, 7) }, B)
        local Pop = N("UIScale", { Scale = 1 }, B)
        local S = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.5,
        }, B)
        local Idle, Lit = 0.5, 0.15
        if Kind == "accent" then
            B.BackgroundTransparency = 0.03
            Reg(B, "BackgroundColor3", 0)
            Reg(B, "TextColor3", "ink")
            Reg(S, "Color", 0.45)
            Idle, Lit = 0.55, 0.05
            Gloss(B, 7, 0.24)
        elseif Kind == "danger" then
            B.BackgroundColor3 = Color3.fromRGB(64, 18, 24)
            B.TextColor3 = Color3.fromRGB(255, 128, 132)
            S.Color = Color3.fromRGB(190, 58, 66)
            Idle, Lit = 0.35, 0.05
            Gloss(B, 7, 0.1)
        else
            Gloss(B, 7, 0.1)
        end
        S.Transparency = Idle
        local Ov = N("Frame", {
            BackgroundColor3 = Color3.new(1, 1, 1),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            Active = false,
            Size = UDim2.new(1, 0, 1, 0),
            ZIndex = B.ZIndex + 1,
        }, B)
        N("UICorner", { CornerRadius = UDim.new(0, 7) }, Ov)
        local Hover, Down = false, false
        local function Paint()
            if Down then
                Tw(Ov, 0.06, { BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 0.78 })
                Tw(Pop, 0.07, { Scale = 0.965 })
            elseif Hover then
                Tw(Ov, 0.15, { BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 0.9 })
                Tw(Pop, 0.12, { Scale = 1 })
            else
                Tw(Ov, 0.2, { BackgroundTransparency = 1 })
                Tw(Pop, 0.12, { Scale = 1 })
            end
            if Kind == "ghost" then
                Tw(S, 0.15, { Transparency = (Hover or Down) and Lit or Idle, Color = (Hover or Down) and Mix(Accent(), 0.1) or EDGE })
            else
                Tw(S, 0.15, { Transparency = (Hover or Down) and Lit or Idle })
            end
        end
        Cx.Cnnct(B.MouseEnter, function()
            Hover = true
            Paint()
        end)
        Cx.Cnnct(B.MouseLeave, function()
            Hover = false
            Down = false
            Paint()
        end)
        Cx.Cnnct(B.InputBegan, function(Inp)
            local T = Inp.UserInputType
            if T == Enum.UserInputType.MouseButton1 or T == Enum.UserInputType.Touch then
                Down = true
                Paint()
            end
        end)
        Cx.Cnnct(B.InputEnded, function(Inp)
            local T = Inp.UserInputType
            if T == Enum.UserInputType.MouseButton1 or T == Enum.UserInputType.Touch then
                Down = false
                Paint()
            end
        end)
        Cx.Cnnct(B.MouseButton1Click, function()
            Ripple(B)
            if Click then
                Click()
            end
        end)
        return B
    end

    local function MkInput(Parent, Placeholder)
        local Bx = N("TextBox", {
            Text = "",
            PlaceholderText = Placeholder,
            PlaceholderColor3 = DIM,
            ClearTextOnFocus = false,
            Font = Enum.Font.GothamBold,
            TextSize = 12,
            TextColor3 = TXT,
            TextXAlignment = Enum.TextXAlignment.Left,
            TextTruncate = Enum.TextTruncate.AtEnd,
            BorderSizePixel = 0,
            BackgroundColor3 = PANEL,
            BackgroundTransparency = 0.1,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(0, 7) }, Bx)
        N("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10) }, Bx)
        local S = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.45,
        }, Bx)
        local Focus = false
        Cx.Cnnct(Bx.MouseEnter, function()
            if not Focus then
                Tw(S, 0.12, { Transparency = 0.15 })
            end
        end)
        Cx.Cnnct(Bx.MouseLeave, function()
            if not Focus then
                Tw(S, 0.18, { Transparency = 0.45 })
            end
        end)
        Cx.Cnnct(Bx.Focused, function()
            Focus = true
            Tw(S, 0.15, { Color = Mix(Accent(), 0.2), Thickness = 1.8, Transparency = 0 })
        end)
        Cx.Cnnct(Bx.FocusLost, function()
            Focus = false
            Tw(S, 0.2, { Color = EDGE, Thickness = 1, Transparency = 0.45 })
        end)
        return Bx
    end

    local function MkLabel(Parent, Props)
        local L = N("TextLabel", {
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            Font = Enum.Font.GothamMedium,
            TextSize = 12,
            TextColor3 = TXT,
            TextXAlignment = Enum.TextXAlignment.Left,
            TextTruncate = Enum.TextTruncate.AtEnd,
        }, Parent)
        for K, V in pairs(Props) do
            L[K] = V
        end
        return L
    end

    local function MkGrid(Parent, Cols, Gap, H, VGap)
        N("UIGridLayout", {
            CellSize = UDim2.new(1 / Cols, -(Gap * (Cols - 1)) / Cols, 0, H),
            CellPadding = UDim2.new(0, Gap, 0, VGap),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, Parent)
    end

    -- segmented control with a highlight that slides between the options
    local function MkSeg(Parent, Items, Pick, Colors)
        local Hd = N("Frame", {
            BackgroundColor3 = PANEL,
            BackgroundTransparency = 0.1,
            BorderSizePixel = 0,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(0, 8) }, Hd)
        N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.4,
        }, Hd)
        N("UIPadding", {
            PaddingLeft = UDim.new(0, 3),
            PaddingRight = UDim.new(0, 3),
            PaddingTop = UDim.new(0, 3),
            PaddingBottom = UDim.new(0, 3),
        }, Hd)
        local Count = #Items
        local Lane = N("Frame", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Hd)
        local Thumb = N("Frame", {
            Name = "Thumb",
            Size = UDim2.new(1 / Count, -3 * (Count - 1) / Count, 1, 0),
            BackgroundColor3 = Accent(),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Lane)
        N("UICorner", { CornerRadius = UDim.new(0, 6) }, Thumb)
        Gloss(Thumb, 6, 0.3)
        local Btns = N("Frame", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Hd)
        N("UIListLayout", {
            FillDirection = Enum.FillDirection.Horizontal,
            Padding = UDim.new(0, 3),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, Btns)
        local Seg = { Frame = Hd, Btn = {}, Index = {}, Thumb = Thumb, Value = nil }
        function Seg:Paint()
            local Idx = self.Index[self.Value]
            local Fill = (Colors and Colors[self.Value]) or Accent()
            if Idx then
                local Pos = UDim2.new((Idx - 1) / Count, 3 * (Idx - 1) / Count, 0, 0)
                if Thumb.BackgroundTransparency >= 1 then
                    Thumb.Position = Pos
                    Thumb.BackgroundColor3 = Fill
                    Tw(Thumb, 0.18, { BackgroundTransparency = 0.05 })
                else
                    Tw(Thumb, 0.2, { Position = Pos, BackgroundColor3 = Fill, BackgroundTransparency = 0.05 })
                end
            else
                Tw(Thumb, 0.15, { BackgroundTransparency = 1 })
            end
            for Key, B in pairs(self.Btn) do
                Tw(B, 0.2, { TextColor3 = (Key == self.Value) and Ink(Fill) or DIM })
            end
        end
        function Seg:Set(Key)
            self.Value = Key
            self:Paint()
        end
        for I, It in ipairs(Items) do
            local Key = It[1]
            local B = N("TextButton", {
                Size = UDim2.new(1 / Count, -3 * (Count - 1) / Count, 1, 0),
                BackgroundTransparency = 1,
                BorderSizePixel = 0,
                AutoButtonColor = false,
                Text = It[2],
                Font = Enum.Font.GothamBold,
                TextSize = 11,
                TextColor3 = DIM,
                TextTruncate = Enum.TextTruncate.AtEnd,
                LayoutOrder = I,
            }, Btns)
            Cx.Cnnct(B.MouseEnter, function()
                if Seg.Value ~= Key then
                    Tw(B, 0.12, { TextColor3 = TXT })
                end
            end)
            Cx.Cnnct(B.MouseLeave, function()
                if Seg.Value ~= Key then
                    Tw(B, 0.15, { TextColor3 = DIM })
                end
            end)
            Cx.Cnnct(B.MouseButton1Click, function()
                Pick(Key)
            end)
            Seg.Btn[Key] = B
            Seg.Index[Key] = I
        end
        return Seg
    end

    -- on / off switch (track + knob)
    local function MkSwitch(Parent, Click)
        local Tr = N("TextButton", {
            Text = "",
            AutoButtonColor = false,
            BorderSizePixel = 0,
            Size = UDim2.fromOffset(44, 24),
            BackgroundColor3 = PANEL,
            BackgroundTransparency = 0.14,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, Tr)
        local S = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.5,
        }, Tr)
        local Kn = N("Frame", {
            Size = UDim2.fromOffset(18, 18),
            Position = UDim2.new(0, 3, 0.5, -9),
            BackgroundColor3 = Color3.fromRGB(185, 185, 185),
            BorderSizePixel = 0,
        }, Tr)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, Kn)
        Cx.Cnnct(Tr.MouseButton1Click, Click)
        local Sw = { Frame = Tr, Knob = Kn, On = false }
        function Sw:Set(On)
            self.On = On
            Tw(Tr, 0.18, { BackgroundColor3 = On and Accent() or PANEL, BackgroundTransparency = On and 0.05 or 0.14 })
            Tw(S, 0.18, { Color = On and Mix(Accent(), 0.35) or EDGE, Transparency = On and 0.05 or 0.5, Thickness = On and 1.6 or 1 })
            Tw(Kn, 0.18, { BackgroundColor3 = On and Color3.new(1, 1, 1) or Color3.fromRGB(185, 185, 185), Position = UDim2.new(0, On and 23 or 3, 0.5, -9) })
        end
        return Sw
    end

    -- stat tile: big value, tiny caption and a thin meter along the bottom edge
    local function MkTile(Parent, Caption, Order, Accented)
        local T = N("Frame", {
            BackgroundColor3 = PANEL,
            BackgroundTransparency = 0.25,
            BorderSizePixel = 0,
            LayoutOrder = Order,
        }, Parent)
        N("UICorner", { CornerRadius = UDim.new(0, 8) }, T)
        N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.62,
        }, T)
        N("UIGradient", {
            Rotation = 90,
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0),
                NumberSequenceKeypoint.new(1, 0.4),
            }),
        }, T)
        local V = MkLabel(T, {
            Text = "-",
            Font = Enum.Font.GothamBold,
            TextSize = 18,
            Position = UDim2.new(0, 9, 0, 4),
            Size = UDim2.new(1, -16, 0, 22),
        })
        local Pop = N("UIScale", { Scale = 1 }, V)
        if Accented then
            Reg(V, "TextColor3", 0.2)
        end
        MkLabel(T, {
            Text = Caption,
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            TextColor3 = DIM,
            Position = UDim2.new(0, 9, 0, 26),
            Size = UDim2.new(1, -16, 0, 11),
        })
        local Track = N("Frame", {
            Position = UDim2.new(0, 9, 1, -7),
            Size = UDim2.new(1, -18, 0, 2),
            BackgroundColor3 = EDGE,
            BackgroundTransparency = 0.65,
            BorderSizePixel = 0,
        }, T)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, Track)
        local Fill = N("Frame", {
            Name = "Meter",
            Size = UDim2.new(0, 0, 1, 0),
            BorderSizePixel = 0,
        }, Track)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, Fill)
        Reg(Fill, "BackgroundColor3", 0.1)
        return { Val = V, Pop = Pop, Fill = Fill }
    end

    local function SetTile(Tile, Text, Frac)
        if Tile.Val.Text ~= Text then
            Tile.Val.Text = Text
            Tile.Pop.Scale = 1.22
            Tw(Tile.Pop, 0.28, { Scale = 1 })
        end
        Tw(Tile.Fill, 0.3, { Size = UDim2.new(Clamp(Frac, 0, 1), 0, 1, 0) })
    end

    -- small capsule label
    local function MkChip(Parent, Text, Width)
        local C = N("Frame", {
            AnchorPoint = Vector2.new(1, 0),
            Size = UDim2.new(0, Width, 0, 14),
            BackgroundTransparency = 0.8,
            BorderSizePixel = 0,
            Visible = false,
        }, Parent)
        Reg(C, "BackgroundColor3", 0)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, C)
        local L = MkLabel(C, {
            Text = Text,
            Font = Enum.Font.GothamBold,
            TextSize = 8,
            TextXAlignment = Enum.TextXAlignment.Center,
            Size = UDim2.new(1, 0, 1, 0),
        })
        Reg(L, "TextColor3", 0.45)
        return C
    end

    -- thin accent divider with faded ends, like the library's own
    local function MkRule(Parent, Y)
        local L = N("Frame", {
            Position = UDim2.new(0, 0, 0, Y),
            Size = UDim2.new(1, 0, 0, 1),
            BackgroundTransparency = 0.35,
            BorderSizePixel = 0,
        }, Parent)
        Reg(L, "BackgroundColor3", 0)
        N("UIGradient", {
            Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.2, 0.2),
                NumberSequenceKeypoint.new(0.8, 0.2),
                NumberSequenceKeypoint.new(1, 1),
            }),
        }, L)
        return L
    end

    local function Need()
        if not Rt.CfgSel then
            Say("Pick a config first")
            return nil
        end
        return Rt.CfgSel
    end

    local function DoLoad(Scope, Msg)
        local Nm = Need()
        if not Nm then
            return
        end
        if not CanDo("Load") then
            Say("Config system not ready")
            return
        end
        local Ok, R, Res = pcall(Sm.Load, Sm, Nm, Scope)
        if Ok and R ~= false then
            Say(Msg .. Nm)
        else
            Say(tostring(Ok and Res or "Could not load " .. Nm))
        end
        Rt.CfgDirty = true
    end

    local function DoOverwrite()
        local Nm = Need()
        if not Nm or not Confirm("ow") then
            return
        end
        if not CanDo("Save") then
            Say("Config system not ready")
            return
        end
        local Ok, R, Res = pcall(Sm.Save, Sm, Nm)
        Say((Ok and R ~= false) and ("Overwrote " .. Nm) or tostring(Ok and Res or "Could not save"))
        Rt.CfgDirty = true
    end

    local function DoDelete()
        local Nm = Need()
        if not Nm or not Confirm("del") then
            return
        end
        if not CanDo("Delete") then
            Say("Config system not ready")
            return
        end
        local Ok, R, Res = pcall(Sm.Delete, Sm, Nm)
        if Ok and R ~= false then
            Say("Deleted " .. Nm)
            if Rt.CfgLast == Nm then
                Rt.CfgLast = nil
            end
            Rt.CfgSel = nil
        else
            Say(tostring(Ok and Res or "Could not delete"))
        end
        Rt.CfgDirty = true
    end

    local function DoDuplicate()
        local Nm = Need()
        if not Nm then
            return
        end
        if not (CanDo("Path") and readfile and writefile) then
            Say("Config system not ready")
            return
        end
        local Ok, Txt = pcall(readfile, Sm:Path(Nm))
        if not Ok then
            Say("Could not duplicate " .. Nm)
            return
        end
        local Names = Fn.CfgList()
        local Copy = Nm .. " copy"
        local I = 2
        while Has(Names, Copy) do
            Copy = Nm .. " copy " .. I
            I = I + 1
        end
        pcall(writefile, Sm:Path(Copy), Txt)
        if CanDo("SetTag") and CanDo("GetTag") then
            pcall(function()
                Sm:SetTag(Copy, Sm:GetTag(Nm))
            end)
        end
        Rt.CfgSel = Copy
        Rt.CfgSelTouched = true
        Say("Duplicated as " .. Copy)
        Rt.CfgDirty = true
    end

    local function DoTag(Tag)
        local Nm = Need()
        if not Nm then
            return
        end
        if CanDo("SetTag") then
            pcall(Sm.SetTag, Sm, Nm, Tag)
            Say(Nm .. " tagged " .. Tag)
        end
        Rt.CfgDirty = true
    end

    local function DoAutoload()
        local Nm = Need()
        if not Nm then
            return
        end
        if not (CanDo("SetAutoload") and CanDo("ClearAutoload")) then
            Say("Config system not ready")
            return
        end
        if Fn.CfgAuto() == Nm then
            pcall(Sm.ClearAutoload, Sm)
            Say("Autoload off")
        else
            pcall(Sm.SetAutoload, Sm, Nm)
            Say("Autoload set to " .. Nm)
        end
        Rt.CfgDirty = true
    end

    local function DoCreate()
        local Name = Clean(U.Name.Text)
        if Name == "" then
            Say("Type a config name first")
            return
        end
        if not CanDo("Save") then
            Say("Config system not ready")
            return
        end
        if Has(Fn.CfgList(), Name) then
            Say("That name is taken. Select it and press Overwrite")
            return
        end
        local Ok, R, Res = pcall(Sm.Save, Sm, Name)
        if Ok and R ~= false then
            Rt.CfgSel = type(Res) == "string" and Res or Name
            Rt.CfgSelTouched = true
            U.Name.Text = ""
            Say("Saved " .. Rt.CfgSel)
        else
            Say(tostring(Ok and Res or "Could not save"))
        end
        Rt.CfgDirty = true
    end

    local function DoCopyCode()
        local Nm = Need()
        if not Nm then
            return
        end
        local Ok, Txt = pcall(function()
            return Sm:ToCode(Sv.Http:JSONDecode(readfile(Sm:Path(Nm))))
        end)
        if Ok and Txt and setclipboard then
            setclipboard(Txt)
            Say("Copied code for " .. Nm)
        else
            Say("Could not copy that config")
        end
    end

    local function DoImport()
        local Code = tostring(U.Code.Text or "")
        if Code == "" then
            Say("Paste a config code first")
            return
        end
        if not (CanDo("Path") and writefile) then
            Say("Config system not ready")
            return
        end
        local Nm = Clean(U.Name.Text)
        if Nm == "" then
            Nm = "imported"
        end
        local Data
        if string.sub(Code, 1, 1) == "{" then
            local Ok, D = pcall(function()
                return Sv.Http:JSONDecode(Code)
            end)
            Data = Ok and D or nil
        elseif CanDo("FromCode") then
            local Ok, D = pcall(Sm.FromCode, Sm, Code)
            Data = Ok and D or nil
        end
        if type(Data) ~= "table" or not Data.Toggles then
            Say("That is not a valid config code")
            return
        end
        EnsureDir(tostring(Sm.Folder or Sm.folder or "ware.gg/main") .. "/configs")
        pcall(writefile, Sm:Path(Nm), Sv.Http:JSONEncode(Data))
        if CanDo("SetTag") and CanDo("RiskOf") then
            pcall(function()
                Sm:SetTag(Nm, Sm:RiskOf(Data))
            end)
        end
        Rt.CfgSel = Nm
        Rt.CfgSelTouched = true
        U.Code.Text = ""
        Say("Imported " .. Nm)
        Rt.CfgDirty = true
    end

    local NSK = NumberSequenceKeypoint.new

    local function NeedRow(Box, Height)
        local Row = Box:AddCustom(Height)
        if typeof(Row) ~= "Instance" then
            error("AddCustom gave no frame")
        end
        return Row
    end

    -- apply a goal with a tween, or instantly (first paint, no animation wanted)
    local function Put(Obj, Time, Goal, Animate)
        if Animate then
            Tw(Obj, Time, Goal)
        else
            for K, V in pairs(Goal) do
                Obj[K] = V
            end
        end
    end

    -- overview: loaded config on top (accent wash, moving sheen, live dot), three stat tiles under it
    local function BuildHero(Box)
        local Row = NeedRow(Box, 98)
        local Wash = N("Frame", {
            Size = UDim2.new(1, 0, 0, 44),
            BackgroundTransparency = 0,
            BorderSizePixel = 0,
        }, Row)
        Reg(Wash, "BackgroundColor3", 0)
        N("UICorner", { CornerRadius = UDim.new(0, 8) }, Wash)
        N("UIGradient", {
            Transparency = NumberSequence.new({ NSK(0, 0.5), NSK(0.6, 0.85), NSK(1, 0.97) }),
        }, Wash)
        local WStroke = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Transparency = 0.68,
        }, Wash)
        Reg(WStroke, "Color", 0)
        local Sheen = N("Frame", {
            Name = "Sheen",
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 0,
            BorderSizePixel = 0,
            Active = false,
        }, Wash)
        Reg(Sheen, "BackgroundColor3", 0.6)
        N("UICorner", { CornerRadius = UDim.new(0, 8) }, Sheen)
        local SG = N("UIGradient", {
            Offset = Vector2.new(-1, 0),
            Transparency = NumberSequence.new({ NSK(0, 1), NSK(0.4, 1), NSK(0.5, 0.82), NSK(0.6, 1), NSK(1, 1) }),
        }, Sheen)
        Loop(SG, 4.5, { Offset = Vector2.new(1, 0) }, 0.6)
        local Bar = N("Frame", {
            Position = UDim2.new(0, 0, 0, 3),
            Size = UDim2.new(0, 3, 0, 38),
            BorderSizePixel = 0,
        }, Row)
        Reg(Bar, "BackgroundColor3", 0)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, Bar)
        -- live indicator: a dot with a ring that keeps pulsing outward
        U.HeroRing = N("Frame", {
            Name = "LiveRing",
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset(16, 7),
            Size = UDim2.fromOffset(7, 7),
            BackgroundTransparency = 0.45,
            BorderSizePixel = 0,
            Visible = false,
        }, Row)
        Reg(U.HeroRing, "BackgroundColor3", 0.1)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, U.HeroRing)
        Loop(U.HeroRing, 1.6, { Size = UDim2.fromOffset(17, 17), BackgroundTransparency = 1 }, 0.3)
        U.HeroDot = N("Frame", {
            Name = "LiveDot",
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset(16, 7),
            Size = UDim2.fromOffset(7, 7),
            BorderSizePixel = 0,
            Visible = false,
        }, Row)
        Reg(U.HeroDot, "BackgroundColor3", 0.15)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, U.HeroDot)
        MkLabel(Row, {
            Text = "LOADED CONFIG",
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            TextColor3 = DIM,
            Position = UDim2.new(0, 26, 0, 1),
            Size = UDim2.new(1, -26, 0, 12),
        })
        U.HeroName = MkLabel(Row, {
            Text = "Nothing loaded",
            Font = Enum.Font.GothamBold,
            TextSize = 19,
            TextColor3 = DIM,
            Position = UDim2.new(0, 12, 0, 14),
            Size = UDim2.new(1, -86, 0, 28),
        })
        U.HeroPill = N("Frame", {
            AnchorPoint = Vector2.new(1, 0),
            Position = UDim2.new(1, -6, 0, 19),
            Size = UDim2.new(0, 64, 0, 18),
            BackgroundColor3 = TAGC.legit,
            BackgroundTransparency = 0.8,
            BorderSizePixel = 0,
            Visible = false,
        }, Row)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, U.HeroPill)
        U.HeroPillStroke = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = TAGC.legit,
            Transparency = 0.55,
        }, U.HeroPill)
        U.HeroPillText = MkLabel(U.HeroPill, {
            Text = "LEGIT",
            Font = Enum.Font.GothamBold,
            TextSize = 10,
            TextColor3 = TAGC.legit,
            TextXAlignment = Enum.TextXAlignment.Center,
            Size = UDim2.new(1, 0, 1, 0),
        })
        local Tiles = N("Frame", {
            Position = UDim2.new(0, 0, 0, 52),
            Size = UDim2.new(1, 0, 0, 44),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        MkGrid(Tiles, 3, 6, 44, 0)
        U.TileSaved = MkTile(Tiles, "SAVED", 1, true)
        U.TileOn = MkTile(Tiles, "ACTIVE", 2, true)
        U.TileAuto = MkTile(Tiles, "AUTOLOAD", 3, false)
        U.TileAuto.Val.TextSize = 14
    end

    local function UpdateHint()
        if not U.NameHint then
            return
        end
        local T = Clean(U.Name.Text)
        if T == "" then
            U.NameHint.Text = "Saves your current settings"
            U.NameHint.TextColor3 = DIM
        elseif Has(U.Names or {}, T) then
            U.NameHint.Text = "That name is taken, pick another"
            U.NameHint.TextColor3 = WARN
        else
            U.NameHint.Text = "Will be saved as  " .. T
            U.NameHint.TextColor3 = DIM
        end
    end

    local function BuildCreate(Box)
        local Row = NeedRow(Box, 54)
        U.Name = MkInput(Row, "config name")
        U.Name.Size = UDim2.new(1, -80, 0, 32)
        local B = MkBtn(Row, "Create", "accent", DoCreate)
        B.Position = UDim2.new(1, -72, 0, 0)
        B.Size = UDim2.new(0, 72, 0, 32)
        U.NameHint = MkLabel(Row, {
            Text = "Saves your current settings",
            TextSize = 11,
            TextColor3 = DIM,
            Position = UDim2.new(0, 2, 0, 38),
            Size = UDim2.new(1, -2, 0, 14),
        })
        Cx.Cnnct(U.Name:GetPropertyChangedSignal("Text"), UpdateHint)
    end

    local function ShowShare()
        local Mode = Rt.CfgShare or "Export"
        U.Exp.Visible = Mode == "Export"
        U.Imp.Visible = Mode == "Import"
        U.ShareSeg:Set(Mode)
    end

    -- share: one segmented switch instead of three stacked controls
    local function BuildShare(Box)
        local Row = NeedRow(Box, 90)
        Rt.CfgShare = Rt.CfgShare or "Export"
        U.ShareSeg = MkSeg(Row, { { "Export", "Export" }, { "Import", "Import" } }, function(Key)
            Rt.CfgShare = Key
            ShowShare()
        end)
        U.ShareSeg.Frame.Size = UDim2.new(1, 0, 0, 30)
        U.Exp = N("Frame", {
            Position = UDim2.new(0, 0, 0, 38),
            Size = UDim2.new(1, 0, 0, 52),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        U.ExpInfo = MkLabel(U.Exp, {
            Text = "Pick a config in the list",
            TextSize = 11,
            TextColor3 = DIM,
            Position = UDim2.new(0, 2, 0, 0),
            Size = UDim2.new(1, -2, 0, 14),
        })
        local A = MkBtn(U.Exp, "Copy Code", "ghost", DoCopyCode)
        A.Position = UDim2.new(0, 0, 0, 19)
        A.Size = UDim2.new(1, 0, 0, 32)
        U.Imp = N("Frame", {
            Position = UDim2.new(0, 0, 0, 38),
            Size = UDim2.new(1, 0, 0, 52),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        U.Code = MkInput(U.Imp, "paste a config code")
        U.Code.Size = UDim2.new(1, -80, 0, 32)
        local B = MkBtn(U.Imp, "Import", "ghost", DoImport)
        B.Position = UDim2.new(1, -72, 0, 0)
        B.Size = UDim2.new(0, 72, 0, 32)
        MkLabel(U.Imp, {
            Text = "Named from the box above",
            TextSize = 11,
            TextColor3 = DIM,
            Position = UDim2.new(0, 2, 0, 38),
            Size = UDim2.new(1, -2, 0, 14),
        })
        ShowShare()
    end

    local function BuildTools(Box)
        local Row = NeedRow(Box, 76)
        MkGrid(Row, 2, 8, 34, 8)
        local Defs = {
            { "Reload Last", "accent", Fn.CfgReload },
            { "Resave Last", "ghost", Fn.CfgSaveLast },
            { "Features Off", "ghost", Fn.CfgAllOff },
            { "Defaults", "danger", Fn.CfgReset },
        }
        for I, D in ipairs(Defs) do
            local B = MkBtn(Row, D[1], D[2], D[3])
            B.LayoutOrder = I
        end
    end

    local function BuildList(Box)
        local Row = NeedRow(Box, 214)
        U.Search = MkInput(Row, "search configs")
        U.Search.Size = UDim2.new(1, 0, 0, 30)
        Cx.Cnnct(U.Search:GetPropertyChangedSignal("Text"), function()
            Rt.CfgFilter = tostring(U.Search.Text or "")
            Rt.CfgDirty = true
        end)
        local Well = N("Frame", {
            Position = UDim2.new(0, 0, 0, 36),
            Size = UDim2.new(1, 0, 1, -36),
            BackgroundColor3 = Color3.new(0, 0, 0),
            BackgroundTransparency = 0.5,
            BorderSizePixel = 0,
        }, Row)
        N("UICorner", { CornerRadius = UDim.new(0, 8) }, Well)
        N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.72,
        }, Well)
        U.Scroll = N("ScrollingFrame", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
        }, Well)
        Reg(U.Scroll, "ScrollBarImageColor3", 0)
        N("UIPadding", {
            PaddingLeft = UDim.new(0, 5),
            PaddingRight = UDim.new(0, 5),
            PaddingTop = UDim.new(0, 5),
            PaddingBottom = UDim.new(0, 5),
        }, U.Scroll)
        N("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, U.Scroll)
        U.Empty = MkLabel(U.Scroll, {
            Text = "No configs yet. Create one on the left.",
            TextColor3 = DIM,
            TextWrapped = true,
            TextXAlignment = Enum.TextXAlignment.Center,
            Size = UDim2.new(1, 0, 0, 120),
            Visible = false,
        })
    end

    -- Overwrite and Delete ask twice; the button says so (and changes colour) while armed
    U.Arm = {}
    local function RefreshArm()
        for Key, A in pairs(U.Arm) do
            local On = Rt.CfgArm == Key and os.clock() - Rt.CfgArmAt < 3
            A.Btn.Text = On and "Sure?" or A.Idle
            if A.On ~= On then
                A.On = On
                if A.Kind == "danger" then
                    Tw(A.Btn, 0.15, { BackgroundColor3 = On and Color3.fromRGB(170, 36, 46) or A.Bg, TextColor3 = On and Color3.new(1, 1, 1) or A.Col })
                else
                    Tw(A.Btn, 0.15, { TextColor3 = On and WARN or A.Col })
                end
            end
        end
    end

    local function MkArm(Parent, Text, Kind, Key, Act)
        local B
        B = MkBtn(Parent, Text, Kind, function()
            Act()
            RefreshArm()
            task.delay(3.1, RefreshArm)
        end)
        U.Arm[Key] = { Btn = B, Idle = Text, Kind = Kind, Col = B.TextColor3, Bg = B.BackgroundColor3, On = false }
        return B
    end

    local function BuildSelected(Box)
        local Row = NeedRow(Box, 222)
        U.SelName = MkLabel(Row, {
            Text = "No config selected",
            Font = Enum.Font.GothamBold,
            TextSize = 17,
            TextColor3 = DIM,
            Size = UDim2.new(1, 0, 0, 24),
        })
        MkLabel(Row, {
            Text = "RISK LEVEL",
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            TextColor3 = DIM,
            Position = UDim2.new(0, 2, 0, 30),
            Size = UDim2.new(0, 80, 0, 11),
        })
        U.ChipAuto = MkChip(Row, "AUTOLOAD", 58)
        U.ChipAuto.Position = UDim2.new(1, 0, 0, 28)
        U.ChipLast = MkChip(Row, "LOADED", 50)
        U.ChipLast.Position = UDim2.new(1, -62, 0, 28)
        U.RiskSeg = MkSeg(Row, {
            { "legit", "LEGIT" },
            { "risky", "RISKY" },
            { "blatant", "BLATANT" },
        }, DoTag, TAGC)
        U.RiskSeg.Frame.Position = UDim2.new(0, 0, 0, 46)
        U.RiskSeg.Frame.Size = UDim2.new(1, 0, 0, 30)
        local SwRow = N("Frame", {
            Position = UDim2.new(0, 0, 0, 84),
            Size = UDim2.new(1, 0, 0, 24),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        MkLabel(SwRow, {
            Text = "Autoload on startup",
            TextSize = 13,
            Size = UDim2.new(1, -52, 1, 0),
        })
        U.Switch = MkSwitch(SwRow, DoAutoload)
        U.Switch.Frame.AnchorPoint = Vector2.new(1, 0)
        U.Switch.Frame.Position = UDim2.new(1, 0, 0, 0)
        MkRule(Row, 116)
        local LoadRow = N("Frame", {
            Position = UDim2.new(0, 0, 0, 124),
            Size = UDim2.new(1, 0, 0, 34),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        local L = MkBtn(LoadRow, "Load", "accent", function()
            DoLoad(nil, "Loaded ")
        end)
        L.Size = UDim2.new(1, -72, 1, 0)
        L.TextSize = 14
        local D = MkArm(LoadRow, "Delete", "danger", "del", DoDelete)
        D.Position = UDim2.new(1, -64, 0, 0)
        D.Size = UDim2.new(0, 64, 1, 0)
        local Grid = N("Frame", {
            Position = UDim2.new(0, 0, 0, 166),
            Size = UDim2.new(1, 0, 0, 62),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
        }, Row)
        MkGrid(Grid, 2, 6, 28, 6)
        local Defs = {
            { "Combat Only", "ghost", function()
                DoLoad("combat", "Loaded combat from ")
            end },
            { "Menu Only", "ghost", function()
                DoLoad("menu", "Loaded menu from ")
            end },
        }
        for I, Def in ipairs(Defs) do
            local B = MkBtn(Grid, Def[1], Def[2], Def[3])
            B.LayoutOrder = I
        end
        local O = MkArm(Grid, "Overwrite", "ghost", "ow", DoOverwrite)
        O.LayoutOrder = 3
        local Dup = MkBtn(Grid, "Duplicate", "ghost", DoDuplicate)
        Dup.LayoutOrder = 4
    end

    -- library rows are created once and reused, so selection, hover and recolouring can animate
    U.Rows = {}

    local function PaintItem(R, Animate)
        local Acc = Accent()
        local Sel, Hov = R.Sel, R.Hover
        Put(R.It, 0.15, { BackgroundTransparency = Sel and 0.5 or (Hov and 0.1 or 0.3) }, Animate)
        Put(R.Stroke, 0.18, {
            Color = Sel and Mix(Acc, 0.2) or (Hov and Mix(Acc, 0.1) or EDGE),
            Transparency = Sel and 0.1 or (Hov and 0.45 or 0.75),
        }, Animate)
        Put(R.Wash, 0.22, { BackgroundTransparency = Sel and 0 or 1, BackgroundColor3 = Acc }, Animate)
        Put(R.Bar, 0.22, {
            Size = Sel and UDim2.new(0, 3, 1, -14) or UDim2.new(0, 3, 0, 0),
            BackgroundColor3 = Mix(Acc, 0.1),
        }, Animate)
        Put(R.NameL, 0.15, { TextColor3 = Sel and Color3.new(1, 1, 1) or TXT }, Animate)
    end

    local function MkItem(Name)
        local R = { Name = Name, Hover = false, Sel = false }
        local It = N("TextButton", {
            Name = "WareCfgItem",
            Text = "",
            AutoButtonColor = false,
            BorderSizePixel = 0,
            Size = UDim2.new(1, 0, 0, 38),
            BackgroundColor3 = Color3.fromRGB(44, 44, 44),
            BackgroundTransparency = 0.3,
        }, U.Scroll)
        R.It = It
        N("UICorner", { CornerRadius = UDim.new(0, 7) }, It)
        R.Stroke = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Color = EDGE,
            Transparency = 0.75,
        }, It)
        R.Wash = N("Frame", {
            Name = "Wash",
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            Active = false,
        }, It)
        N("UICorner", { CornerRadius = UDim.new(0, 7) }, R.Wash)
        N("UIGradient", {
            Transparency = NumberSequence.new({ NSK(0, 0.45), NSK(0.65, 0.84), NSK(1, 0.95) }),
        }, R.Wash)
        R.Bar = N("Frame", {
            Name = "Bar",
            AnchorPoint = Vector2.new(0, 0.5),
            Position = UDim2.new(0, 0, 0.5, 0),
            Size = UDim2.new(0, 3, 0, 0),
            BorderSizePixel = 0,
        }, It)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, R.Bar)
        R.NameL = MkLabel(It, {
            Text = Name,
            Font = Enum.Font.GothamBold,
            TextSize = 14,
            TextColor3 = TXT,
            Position = UDim2.new(0, 14, 0, 0),
            Size = UDim2.new(1, -88, 1, 0),
        })
        R.SubL = MkLabel(It, {
            Text = "",
            Font = Enum.Font.GothamBold,
            TextSize = 9,
            Position = UDim2.new(0, 14, 0, 22),
            Size = UDim2.new(1, -88, 0, 11),
            Visible = false,
        })
        R.Pill = N("Frame", {
            AnchorPoint = Vector2.new(1, 0.5),
            Position = UDim2.new(1, -8, 0.5, 0),
            Size = UDim2.new(0, 62, 0, 18),
            BackgroundTransparency = 0.8,
            BorderSizePixel = 0,
        }, It)
        N("UICorner", { CornerRadius = UDim.new(1, 0) }, R.Pill)
        R.PillStroke = N("UIStroke", {
            Thickness = 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Transparency = 0.6,
        }, R.Pill)
        R.PillText = MkLabel(R.Pill, {
            Text = "?",
            Font = Enum.Font.GothamBold,
            TextSize = 10,
            TextXAlignment = Enum.TextXAlignment.Center,
            Size = UDim2.new(1, 0, 1, 0),
        })
        Cx.Cnnct(It.MouseEnter, function()
            R.Hover = true
            PaintItem(R, true)
        end)
        Cx.Cnnct(It.MouseLeave, function()
            R.Hover = false
            PaintItem(R, true)
        end)
        Cx.Cnnct(It.MouseButton1Click, function()
            Rt.CfgSel = Name
            Rt.CfgSelTouched = true
            Rt.CfgDirty = true
        end)
        return R
    end

    local function UpdateItem(R, Tag, IsAuto, IsLast, Selected, Order, Animate)
        R.It.LayoutOrder = Order
        R.It.Visible = true
        local Sub = {}
        if IsAuto then
            Sub[#Sub + 1] = "AUTOLOAD"
        end
        if IsLast then
            Sub[#Sub + 1] = "LOADED"
        end
        local HasSub = #Sub > 0
        R.NameL.Position = UDim2.new(0, 14, 0, HasSub and 4 or 0)
        R.NameL.Size = UDim2.new(1, -88, HasSub and 0 or 1, HasSub and 17 or 0)
        R.SubL.Visible = HasSub
        R.SubL.Text = table.concat(Sub, "  \u{2022}  ")
        R.SubL.TextColor3 = Mix(Accent(), 0.3)
        local Col = TAGC[Tag] or DIM
        R.Pill.BackgroundColor3 = Col
        R.PillStroke.Color = Col
        R.PillText.Text = string.upper(Tag or "?")
        R.PillText.TextColor3 = Col
        R.Sel = Selected
        PaintItem(R, Animate)
    end

    function Fn.CfgMgrRefresh()
        local Names = Fn.CfgList()
        U.Names = Names
        local Auto = Fn.CfgAuto()
        local TagMap = Tags(Names)
        local On = 0
        for dih, F in ipairs(Cs.FeatList) do
            local Tg = Lib.Toggles[F[1]]
            if Tg and Tg.Value then
                On = On + 1
            end
        end
        if Rt.CfgSel and not Has(Names, Rt.CfgSel) then
            Rt.CfgSel = nil
        end
        if not Rt.CfgSel and not Rt.CfgSelTouched and Auto and Has(Names, Auto) then
            Rt.CfgSel = Auto
        end
        local Parts = { Rt.CfgHex, tostring(Auto), tostring(Rt.CfgSel), tostring(Rt.CfgLast), Rt.CfgFilter, On .. "/" .. #Cs.FeatList }
        for dih, Nm in ipairs(Names) do
            Parts[#Parts + 1] = Nm .. ":" .. tostring(TagMap[Nm])
        end
        local Sig = table.concat(Parts, "|")
        if Sig == Rt.CfgSig then
            return
        end
        Rt.CfgSig = Sig

        -- overview
        local LastTag = Rt.CfgLast and TagMap[Rt.CfgLast] or nil
        U.HeroName.Text = Rt.CfgLast or "Nothing loaded"
        U.HeroName.TextColor3 = Rt.CfgLast and TXT or DIM
        U.HeroDot.Visible = Rt.CfgLast ~= nil
        U.HeroRing.Visible = Rt.CfgLast ~= nil
        U.HeroPill.Visible = LastTag ~= nil
        if LastTag then
            U.HeroPill.BackgroundColor3 = TAGC[LastTag] or DIM
            U.HeroPillStroke.Color = TAGC[LastTag] or DIM
            U.HeroPillText.Text = string.upper(LastTag)
            U.HeroPillText.TextColor3 = TAGC[LastTag] or DIM
        end
        SetTile(U.TileSaved, tostring(#Names), #Names / 10)
        SetTile(U.TileOn, On .. "/" .. #Cs.FeatList, #Cs.FeatList > 0 and On / #Cs.FeatList or 0)
        SetTile(U.TileAuto, Auto or "off", Auto and 1 or 0)
        U.TileAuto.Val.TextColor3 = Auto and TXT or DIM

        -- list: rows persist between refreshes (so selection and hover animate); rows that no longer apply are destroyed
        local Keep = U.Scroll.CanvasPosition
        local Shown = 0
        local SelIdx = nil
        local Seen = {}
        local Q = string.lower(Rt.CfgFilter)
        for dih, Nm in ipairs(Names) do
            if Q == "" or string.find(string.lower(Nm), Q, 1, true) then
                Shown = Shown + 1
                if Rt.CfgSel == Nm then
                    SelIdx = Shown
                end
                local R = U.Rows[Nm]
                local Fresh = R == nil
                if Fresh then
                    R = MkItem(Nm)
                    U.Rows[Nm] = R
                end
                Seen[Nm] = true
                UpdateItem(R, TagMap[Nm] or "legit", Auto == Nm, Rt.CfgLast == Nm, Rt.CfgSel == Nm, Shown, not Fresh)
            end
        end
        for Nm, R in pairs(U.Rows) do
            if not Seen[Nm] then
                U.Rows[Nm] = nil
                pcall(function()
                    R.It:Destroy()
                end)
            end
        end
        U.Empty.Visible = Shown == 0
        U.Empty.Text = (#Names == 0) and "No configs yet.\nCreate one on the left." or "No config matches that search."
        local Want = (SelIdx and Rt.CfgScrollTo ~= Rt.CfgSel) and SelIdx or nil
        task.delay(0.05, function()
            pcall(function()
                local Cur = Keep and Keep.Y or 0
                local View = U.Scroll.AbsoluteSize.Y / ((Lib.ScaleObj and Lib.ScaleObj.Scale) or 1)
                if Want and View > 0 then
                    Rt.CfgScrollTo = Rt.CfgSel
                    local Top = 5 + (Want - 1) * 42
                    if Top < Cur then
                        Cur = Top - 5
                    elseif Top + 38 > Cur + View - 5 then
                        Cur = Top + 38 - View + 5
                    end
                end
                U.Scroll.CanvasPosition = Vector2.new(0, math.max(0, Cur))
            end)
        end)

        -- selected
        U.SelName.Text = Rt.CfgSel or "No config selected"
        U.SelName.TextColor3 = Rt.CfgSel and TXT or DIM
        U.RiskSeg:Set(Rt.CfgSel and TagMap[Rt.CfgSel] or nil)
        U.Switch:Set(Rt.CfgSel ~= nil and Auto == Rt.CfgSel)
        U.ChipAuto.Visible = Rt.CfgSel ~= nil and Auto == Rt.CfgSel
        U.ChipLast.Visible = Rt.CfgSel ~= nil and Rt.CfgLast == Rt.CfgSel
        U.ChipLast.Position = UDim2.new(1, U.ChipAuto.Visible and -62 or 0, 0, 28)
        U.ExpInfo.Text = Rt.CfgSel and ("Selected  " .. Rt.CfgSel) or "Pick a config in the list"
        U.ShareSeg:Paint()
        UpdateHint()
        RefreshArm()
    end

    -- every box the manager makes is remembered, so a failed build can be cleaned up before the stock boxes appear
    U.Boxes = {}
    function Fn.CfgBuildManager(Hero)
        U.Boxes[#U.Boxes + 1] = Hero
        local function Add(Left, Name)
            local B = Left and Tb.Cfg:AddLeftGroupbox(Name) or Tb.Cfg:AddRightGroupbox(Name)
            U.Boxes[#U.Boxes + 1] = B
            return B
        end
        BuildHero(Hero)
        BuildCreate(Add(true, "new config"))
        BuildShare(Add(true, "share"))
        BuildTools(Add(true, "quick actions"))
        BuildList(Add(false, "library"))
        BuildSelected(Add(false, "selected"))
        if type(Lib.AccentHooks) == "table" then
            table.insert(Lib.AccentHooks, function()
                Fn.CfgTheme()
                Rt.CfgDirty = true
            end)
        end
        Rt.CfgMode = "custom"
    end


    local function BuildStock(Box)
        Ui.CfgBox = Box
        Ui.CfgCount = Box:AddLabel("Saved configs  --")
        Ui.CfgAuto = Box:AddLabel("Autoload  --")
        Ui.CfgLast = Box:AddLabel("Last loaded  none")
        Ui.CfgOn = Box:AddLabel("Features on  --")
        Rt.CfgMode = "stock"
        Sm:BuildConfigSection(Tb.Cfg)
        Ui.CfgQuick = Tb.Cfg:AddRightGroupbox("quick actions")

        local function Pair(A, B)
            local First = Ui.CfgQuick:AddButton(A)
            local Ok = pcall(function()
                First:AddButton(B)
            end)
            if not Ok then
                Ui.CfgQuick:AddButton(B)
            end
        end

        Pair({
            Text = "Reload Last",
            Tooltip = "Loads the config you loaded most recently again.",
            Func = Fn.CfgReload,
        }, {
            Text = "Save Over Last",
            Tooltip = "Overwrites the config you loaded most recently with your current settings. Asks you to press twice.",
            Func = Fn.CfgSaveLast,
        })
        Pair({
            Text = "Features Off",
            Tooltip = "Switches off every feature that is currently on. Your sliders stay as they are.",
            Func = Fn.CfgAllOff,
        }, {
            Text = "Reset Settings",
            Tooltip = "Puts every toggle, slider and dropdown back to its default. Asks you to press twice.",
            Func = Fn.CfgReset,
        })

    end

    local Hero = Tb.Cfg:AddLeftGroupbox("overview")
    if type(Hero.AddCustom) == "function" then
        local Ok, Err = pcall(Fn.CfgBuildManager, Hero)
        if not Ok then
            print("[WARE] config manager: " .. tostring(Err))
            for dih, B in ipairs(U.Boxes) do
                pcall(function()
                    B.Frame:Destroy()
                end)
            end
            BuildStock(Tb.Cfg:AddLeftGroupbox("overview"))
        end
    else
        BuildStock(Hero)
    end

    Cx.Cnnct(Sv.Run.Heartbeat, function()
        if Lib.Unloaded then
            return
        end
        if Lib.Toggled == false then
            Rt.CfgDirty = true
            return
        end
        local Now = os.clock()
        local Gap = Rt.CfgDirty and 0.1 or (Rt.CfgMode == "custom" and 3 or 1.5)
        if Now - Rt.CfgAt < Gap then
            return
        end
        Rt.CfgAt = Now
        Rt.CfgDirty = false
        pcall(Fn.CfgTheme)
        local Ok, Err
        if Rt.CfgMode == "custom" then
            Ok, Err = pcall(Fn.CfgMgrRefresh)
        else
            Ok, Err = pcall(Fn.CfgRefresh)
        end
        if not Ok and not Rt.CfgErrShown then
            Rt.CfgErrShown = true
            print("[WARE] config manager: " .. tostring(Err))
        end
    end)
end

Tm:ApplyToTab(Tb.Cust)

do
    local Fx = Tb.Cust:AddLeftGroupbox("effects")
    Fx:AddSlider("GlowIntensity", {
        Text = "Glow Intensity",
        Default = 0.4,
        Min = 0,
        Max = 2,
        Rounding = 2,
        Callback = function(V)
            Lib:SetGlow(V)
        end,
    })
    Fx:AddToggle("CursorLight", {
        Text = "Cursor Light",
        Default = true,
        Callback = function(V)
            Lib:SetCursorLight(V)
        end,
    })
    Fx:AddToggle("ToggleNotify", {
        Text = "Toggle Notifications",
        Default = true,
        Callback = function(V)
            Rt.TgNotify = V
        end,
    })
    Fx:AddDivider()
    Fx:AddToggle("StartupAnim", {
        Text = "Startup Animation",
        Default = Rt.IntroOn,
        Callback = function(V)
            Rt.IntroOn = V
            pcall(function()
                Lib:SetFlag("wareintro", V)
            end)
        end,
    })
    Fx:AddButton({
        Text = "Preview Intro",
        Func = function()
            Fn.Intro(true)
        end,
    })
end

do
    local function SyncMenuBind()
        local O = Lib.Options.MenuKeybind
        if O and O.Value and O.Value ~= "None" and Enum.KeyCode[O.Value] then
            Lib.ToggleKeybind = Enum.KeyCode[O.Value]
        end
    end
    local Mk = Lib.Options.MenuKeybind
    if Mk and Mk.SetValue then
        local Old = Mk.SetValue
        function Mk:SetValue(...)
            Old(self, ...)
            SyncMenuBind()
        end
    end
    SyncMenuBind()
    Lib.PanicKeybind = Lib.Options.PanicKeybind
end

Cx.Cnnct(Sv.UIS.InputBegan, function(Inp, Gp)
    if Lib.Unloaded or Gp then
        return
    end
    if Inp.UserInputType ~= Enum.UserInputType.Keyboard then
        return
    end
    local Name = Inp.KeyCode.Name
    local Pk = Lib.PanicKeybind
    if type(Pk) == "table" and Pk.Value and Pk.Value ~= "None" and Pk.Value == Name then
        Lib:Panic()
    end
end)

function Fn.Nuke()
    St.AwOn = false
    St.AnOn = false
    St.SwOn = false
    St.HbOn = false
    St.PsOn = false
    St.LtOn = false
    St.NcdOn = false
    St.AcOn = false
    St.AsOn = false
    St.EspOn = false
    St.ChOn = false
    St.HmOn = false
    St.HsOn = false
    St.DmgOn = false
    St.HudOn = false
    St.FovOn = false
    St.SensOn = false
    St.StrOn = false
    St.FpsCap = false
    St.HlOn = false
    St.LowGfx = false
    St.HopOn = false
    St.JoinNt = false
    St.SnOn = false
    St.FeatOn = false
    St.PerfOn = false
    Lib.RainbowOn = false
    Rt.OnHit = nil

    pcall(Fn.StopKa)
    pcall(Fn.StopCb)
    pcall(Fn.StopCb2)
    pcall(Fn.StopAs)
    pcall(Fn.StopNcd)
    pcall(Fn.ClearAn)
    pcall(Fn.ResetHb)
    pcall(Fn.UnbindStr)
    if Fn.AplySens then
        pcall(Fn.AplySens)
    end
    if Fn.Headless then
        pcall(Fn.Headless, Ware.Plr.Character, false)
    end

    if Rt.AcInput then
        pcall(function()
            Rt.AcInput:Disconnect()
        end)
        Rt.AcInput = nil
    end
    Rt.AcInst = false

    if Rt.LowConn then
        pcall(function()
            Rt.LowConn:Disconnect()
        end)
        Rt.LowConn = nil
    end
    for Inst, Vals in pairs(Rt.LowParts) do
        pcall(function()
            Inst.Material, Inst.Reflectance, Inst.CastShadow = Vals[1], Vals[2], Vals[3]
        end)
    end
    for Inst, En in pairs(Rt.LowFx) do
        pcall(function()
            Inst.Enabled = En
        end)
    end
    table.clear(Rt.LowParts)
    table.clear(Rt.LowFx)
    table.clear(Rt.HlSaved)

    if setfpscap then
        pcall(setfpscap, 60)
    end

    Ware.Cam = workspace.CurrentCamera
    if Ware.Cam then
        Ware.Cam.FieldOfView = Cs.DefFov
        Ware.Cam.CameraType = Enum.CameraType.Custom
    end
    local _, Hum = Cx.GetChar()
    if Hum then
        Hum.AutoRotate = true
        pcall(function()
            Hum:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
        end)
        if Ware.Cam then
            Ware.Cam.CameraSubject = Hum
        end
    end

    for Plr in pairs(Rt.EspMap) do
        if Fn.KillEsp then
            pcall(Fn.KillEsp, Plr)
        end
    end
    for Plr in pairs(Rt.HbAdorn) do
        if Fn.KillHbAd then
            pcall(Fn.KillHbAd, Plr)
        end
    end

    for dih, C in ipairs(Rt.AsConns) do
        pcall(function()
            if C.Connected then
                C:Disconnect()
            end
        end)
    end
    table.clear(Rt.AsConns)
    table.clear(Rt.AsCd)

    for dih, C in ipairs(Rt.AnConns) do
        pcall(function()
            if C.Connected then
                C:Disconnect()
            end
        end)
    end
    table.clear(Rt.AnConns)

    local Root = Lib.ScreenGui and Lib.ScreenGui.Parent
    for dih, Name in pairs(Cx.Gn) do
        if Root then
            local Child = Root:FindFirstChild(Name)
            if Child then
                pcall(function()
                    Child:Destroy()
                end)
            end
        end
        local Fx = Sv.Lit:FindFirstChild(Name)
        if Fx then
            pcall(function()
                Fx:Destroy()
            end)
        end
        pcall(function()
            Sv.Run:UnbindFromRenderStep(Name)
        end)
    end

    Ui.EspFolder = nil
    Ui.Esp2D = nil
    Ui.HmGui = nil
    Ui.HudGui = nil
    Ui.HbVis = nil
    Ui.SnowGui = nil
    Ui.WmGui = nil
    Ui.FeatGui = nil
    Ui.Mobile = nil
    table.clear(Rt.EspMap)
    table.clear(Rt.HbAdorn)
    table.clear(Rt.FeatRows)
    table.clear(Rt.Flakes)
    table.clear(Rt.CollideSnap)
    table.clear(Rt.RecentAtk)
    table.clear(Rt.EnemyHp)
end

Lib:OnUnload(function()
    for I = #Ware.Cl, 1, -1 do
        pcall(Ware.Cl[I])
    end
    table.clear(Ware.Cl)
    pcall(Fn.Nuke)
    for dih, C in ipairs(Rt.Cnncts) do
        pcall(function()
            if C.Connected then
                C:Disconnect()
            end
        end)
    end
    table.clear(Rt.Cnncts)
    for dih, C in ipairs(Rt.AnimConns) do
        pcall(function()
            if C.Connected then
                C:Disconnect()
            end
        end)
    end
    table.clear(Rt.AnimConns)
end)

-- ===== startup intro =====
function Fn.Intro(Force)
    if Rt.IntroBusy or Lib.Unloaded then
        return
    end
    if not Force and not Rt.IntroOn then
        return
    end
    Rt.IntroBusy = true
    Rt.IntroSkip = false
    task.spawn(function()
        local Gui, Blur, SkipConn, Cam, BaseFov
        local Ok, Err = pcall(function()
            local Acc = Color3.fromRGB(198, 28, 48)
            pcall(function()
                local A = Lib:GetAccent()
                if typeof(A) == "Color3" then
                    Acc = A
                end
            end)
            local Hot = Acc:Lerp(Color3.new(1, 1, 1), 0.35)
            local White = Color3.new(1, 1, 1)
            local Green = Color3.fromRGB(70, 235, 120)
            local function HexOf(C)
                return string.format(
                    "#%02X%02X%02X",
                    math.floor(C.R * 255 + 0.5),
                    math.floor(C.G * 255 + 0.5),
                    math.floor(C.B * 255 + 0.5)
                )
            end
            local Hex, GreenHex = HexOf(Acc), HexOf(Green)

            local function Tw(O, T, P, Sty, Dir)
                local Tween = Sv.Tween:Create(
                    O,
                    TweenInfo.new(T, Sty or Enum.EasingStyle.Quint, Dir or Enum.EasingDirection.Out),
                    P
                )
                Tween:Play()
                return Tween
            end
            local function Wait(T)
                local Stop = os.clock() + T
                while os.clock() < Stop do
                    if Rt.IntroSkip or Lib.Unloaded then
                        return false
                    end
                    task.wait()
                end
                return not (Rt.IntroSkip or Lib.Unloaded)
            end
            local function Frame(Parent)
                local F = Instance.new("Frame")
                F.BorderSizePixel = 0
                F.Parent = Parent
                return F
            end
            local function Text(Parent, Font, Size, Color)
                local L = Instance.new("TextLabel")
                L.BackgroundTransparency = 1
                L.Font = Font
                L.TextSize = Size
                L.TextColor3 = Color
                L.Text = ""
                L.Parent = Parent
                return L
            end
            local function At(B, DX, DY)
                return UDim2.new(B[1], B[2] + DX, B[3], B[4] + DY)
            end

            Gui = Instance.new("ScreenGui")
            Gui.Name = "WareIntro"
            Gui.IgnoreGuiInset = true
            Gui.ResetOnSpawn = false
            Gui.DisplayOrder = 2147483000
            Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
            Cx.ParentUi(Gui)
            Rt.IntroGui = Gui

            SkipConn = Sv.UIS.InputBegan:Connect(function(Inp)
                if
                    Inp.UserInputType == Enum.UserInputType.MouseButton1
                    or Inp.UserInputType == Enum.UserInputType.Touch
                    or Inp.KeyCode == Enum.KeyCode.Space
                    or Inp.KeyCode == Enum.KeyCode.Return
                then
                    Rt.IntroSkip = true
                end
            end)

            pcall(function()
                Blur = Instance.new("BlurEffect")
                Blur.Name = "WareIntroBlur"
                Blur.Size = 0
                Blur.Parent = Sv.Lit
            end)
            Cam = workspace.CurrentCamera
            BaseFov = Cam and Cam.FieldOfView
            Rt.IntroCam, Rt.IntroFov = Cam, BaseFov

            -- backdrop (also swallows clicks so nothing is pressed behind it)
            local Bg = Frame(Gui)
            Bg.Size = UDim2.fromScale(1, 1)
            Bg.BackgroundColor3 = Color3.fromRGB(3, 2, 4)
            Bg.BackgroundTransparency = 1
            Bg.Active = true

            -- dark red vignette closing in from every edge
            local Vigs = {}
            local function Vig(Rot, Size, Anchor, Pos)
                local V = Frame(Gui)
                V.BackgroundColor3 = Color3.fromRGB(26, 0, 5)
                V.BackgroundTransparency = 1
                V.Size = Size
                V.AnchorPoint = Anchor
                V.Position = Pos
                local G = Instance.new("UIGradient")
                G.Rotation = Rot
                G.Transparency = NumberSequence.new({
                    NumberSequenceKeypoint.new(0, 0.05),
                    NumberSequenceKeypoint.new(1, 1),
                })
                G.Parent = V
                Vigs[#Vigs + 1] = V
            end
            Vig(0, UDim2.new(0.32, 0, 1, 0), Vector2.new(0, 0), UDim2.new(0, 0, 0, 0))
            Vig(180, UDim2.new(0.32, 0, 1, 0), Vector2.new(1, 0), UDim2.new(1, 0, 0, 0))
            Vig(90, UDim2.new(1, 0, 0.38, 0), Vector2.new(0, 0), UDim2.new(0, 0, 0, 0))
            Vig(270, UDim2.new(1, 0, 0.38, 0), Vector2.new(0, 1), UDim2.new(0, 0, 1, 0))

            -- full-screen pulse (heartbeat + impacts)
            local Flash = Frame(Gui)
            Flash.Size = UDim2.fromScale(1, 1)
            Flash.BackgroundColor3 = Acc
            Flash.BackgroundTransparency = 1
            local function Pulse(Amount, T, Col)
                Flash.BackgroundColor3 = Col or Acc
                Flash.BackgroundTransparency = Amount
                Tw(Flash, T, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            end

            -- letterbox bars with a hairline on the inner edge
            local function Bar(Top)
                local B = Frame(Gui)
                B.BackgroundColor3 = Color3.new(0, 0, 0)
                B.Size = UDim2.new(1, 0, 0.12, 0)
                B.AnchorPoint = Vector2.new(0, Top and 0 or 1)
                B.Position = UDim2.new(0, 0, Top and -0.12 or 1.12, 0)
                local L = Frame(B)
                L.BackgroundColor3 = Acc
                L.BackgroundTransparency = 0.25
                L.Size = UDim2.new(1, 0, 0, 1)
                L.AnchorPoint = Vector2.new(0, Top and 1 or 0)
                L.Position = UDim2.new(0, 0, Top and 1 or 0, 0)
                return B
            end
            local TopBar, BotBar = Bar(true), Bar(false)

            local Who = string.gsub(tostring(Ware.Plr.DisplayName), "[<>&]", "")
            local TopTxt = Text(TopBar, Enum.Font.GothamBold, 11, Color3.fromRGB(150, 150, 158))
            TopTxt.AnchorPoint = Vector2.new(0.5, 1)
            TopTxt.Position = UDim2.new(0.5, 0, 1, -10)
            TopTxt.Size = UDim2.fromOffset(700, 16)
            TopTxt.Text = "ware.gg  //  v" .. tostring(Lib.Changelog and Lib.Changelog.version or "") .. "  //  " .. Who

            -- loader block: status, percent, progress bar, rolling log
            local LoadPos = { 0.5, 0, 0.5, -20 }
            local Load = Frame(Gui)
            Load.BackgroundTransparency = 1
            Load.AnchorPoint = Vector2.new(0.5, 0.5)
            Load.Size = UDim2.fromOffset(460, 150)
            Load.Position = At(LoadPos, 0, 0)

            local Stat = Text(Load, Enum.Font.GothamBold, 17, White)
            Stat.TextXAlignment = Enum.TextXAlignment.Left
            Stat.Position = UDim2.fromOffset(0, 0)
            Stat.Size = UDim2.fromOffset(460, 22)
            Stat.TextTransparency = 1

            local Pct = Text(Load, Enum.Font.Code, 17, Acc)
            Pct.TextXAlignment = Enum.TextXAlignment.Right
            Pct.Position = UDim2.fromOffset(0, 0)
            Pct.Size = UDim2.fromOffset(460, 22)
            Pct.Text = "0%"
            Pct.TextTransparency = 1

            local Track = Frame(Load)
            Track.BackgroundColor3 = Color3.fromRGB(34, 34, 40)
            Track.Position = UDim2.fromOffset(0, 32)
            Track.Size = UDim2.fromOffset(460, 4)
            Track.BackgroundTransparency = 1
            local Fill = Frame(Track)
            Fill.BackgroundColor3 = Acc
            Fill.Size = UDim2.fromScale(0, 1)
            Fill.BackgroundTransparency = 1

            local LogL = Text(Load, Enum.Font.Code, 12, Color3.fromRGB(150, 150, 160))
            LogL.RichText = true
            LogL.TextXAlignment = Enum.TextXAlignment.Left
            LogL.TextYAlignment = Enum.TextYAlignment.Top
            LogL.Position = UDim2.fromOffset(0, 48)
            LogL.Size = UDim2.fromOffset(460, 96)
            LogL.TextTransparency = 1

            local Lines = {}
            local function Push(Item, Col)
                Lines[#Lines + 1] = '<font color="' .. (Col or Hex) .. '">[ OK ]</font>  ' .. Item
                while #Lines > 5 do
                    table.remove(Lines, 1)
                end
                LogL.Text = table.concat(Lines, "\n")
            end

            local Prog, Base = 0, ""
            local function Draw()
                Fill.Size = UDim2.new(Prog, 0, 1, 0)
                Pct.Text = tostring(math.floor(Prog * 100 + 0.5)) .. "%"
                if Base ~= "" then
                    Stat.Text = Base .. string.rep(".", math.floor(os.clock() * 5) % 4)
                end
            end
            local function Seg(To, Dur)
                local From, T0 = Prog, os.clock()
                while true do
                    if Rt.IntroSkip or Lib.Unloaded then
                        return false
                    end
                    local A = (os.clock() - T0) / Dur
                    if A >= 1 then
                        break
                    end
                    Prog = From + (To - From) * A
                    Draw()
                    task.wait()
                end
                Prog = To
                Draw()
                return true
            end

            -- wordmark: one label per letter so each can slam in on its own
            local Word, Size = "WARE", 120
            local Fnt = Enum.Font.GothamBlack
            local Widths, Total = {}, 0
            for I = 1, #Word do
                local W = Sv.Text:GetTextSize(string.sub(Word, I, I), Size, Fnt, Vector2.new(1000, 1000)).X
                Widths[I] = W + 6
                Total = Total + Widths[I]
            end
            local BoxPos = { 0.5, 0, 0.5, -40 }
            local Box = Frame(Gui)
            Box.BackgroundTransparency = 1
            Box.Size = UDim2.fromOffset(Total, 140)
            Box.AnchorPoint = Vector2.new(0.5, 0.5)
            Box.Position = At(BoxPos, 0, 0)

            local function Layer(Color)
                local Row = Frame(Box)
                Row.BackgroundTransparency = 1
                Row.Size = UDim2.fromScale(1, 1)
                local Labels, X = {}, 0
                for I = 1, #Word do
                    local L = Text(Row, Fnt, Size, Color)
                    L.AnchorPoint = Vector2.new(0.5, 0.5)
                    L.Size = UDim2.fromOffset(Widths[I], 140)
                    L.Position = UDim2.fromOffset(X + Widths[I] / 2, 70)
                    L.Text = string.sub(Word, I, I)
                    L.TextTransparency = 1
                    Labels[I] = L
                    X = X + Widths[I]
                end
                return { Row = Row, Labels = Labels }
            end
            local GhostA = Layer(Hot)
            local GhostB = Layer(White)
            local Main = Layer(White)

            -- hairline under the wordmark, fading out at both ends
            local Line = Frame(Gui)
            Line.BackgroundColor3 = Acc
            Line.AnchorPoint = Vector2.new(0.5, 0.5)
            Line.Position = UDim2.new(0.5, 0, 0.5, 62)
            Line.Size = UDim2.fromOffset(0, 2)
            local LG = Instance.new("UIGradient")
            LG.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.2, 0),
                NumberSequenceKeypoint.new(0.8, 0),
                NumberSequenceKeypoint.new(1, 1),
            })
            LG.Parent = Line

            -- ---------------------------------------------------- effects
            local function Shake(Obj, B, Max, Steps)
                task.spawn(function()
                    for S = 1, Steps do
                        local Amp = math.floor(Max * (Steps - S + 1) / Steps)
                        Obj.Position = At(B, math.random(-Amp, Amp), math.random(-Amp, Amp))
                        task.wait(0.02)
                    end
                    Obj.Position = At(B, 0, 0)
                end)
            end
            local function Kick(Amt)
                if Cam and BaseFov then
                    Cam.FieldOfView = BaseFov - Amt
                    Tw(Cam, 0.4, { FieldOfView = BaseFov })
                end
            end
            local function Tear(N)
                for I = 1, N do
                    local B = Frame(Gui)
                    B.BackgroundColor3 = (math.random() < 0.5) and Acc or White
                    B.BackgroundTransparency = 0.55 + math.random() * 0.3
                    B.Size = UDim2.new(math.random(25, 100) / 100, 0, 0, math.random(2, 16))
                    B.Position = UDim2.new(math.random(0, 60) / 100, 0, math.random(15, 85) / 100, 0)
                    task.delay(0.05 + math.random() * 0.07, function()
                        pcall(function()
                            B:Destroy()
                        end)
                    end)
                end
            end
            local function Ring(Diameter, T, Col)
                local R = Frame(Gui)
                R.BackgroundTransparency = 1
                R.AnchorPoint = Vector2.new(0.5, 0.5)
                R.Position = UDim2.new(0.5, 0, 0.5, -40)
                R.Size = UDim2.fromOffset(40, 40)
                local C = Instance.new("UICorner")
                C.CornerRadius = UDim.new(1, 0)
                C.Parent = R
                local S = Instance.new("UIStroke")
                S.Color = Col or Acc
                S.Thickness = 3
                S.Parent = R
                Tw(R, T, { Size = UDim2.fromOffset(Diameter, Diameter) })
                Tw(S, T, { Transparency = 1 }, Enum.EasingStyle.Quad)
                task.delay(T + 0.05, function()
                    pcall(function()
                        R:Destroy()
                    end)
                end)
            end
            local function Slam(I)
                local L = Main.Labels[I]
                L.TextSize = 260
                L.TextTransparency = 1
                L.TextColor3 = White
                L.Rotation = (I % 2 == 0) and 5 or -5
                Tw(L, 0.05, { TextTransparency = 0 }, Enum.EasingStyle.Linear)
                Tw(L, 0.24, { TextSize = Size, Rotation = 0 })
                Tw(L, 0.6, { TextColor3 = Acc }, Enum.EasingStyle.Quad)
                Shake(Box, BoxPos, 12, 8)
                Kick(5)
                Pulse(0.8, 0.28)
                Tear(2)
            end
            local function Glitch(Dur)
                local T0 = os.clock()
                while os.clock() - T0 < Dur and not Rt.IntroSkip do
                    local J = math.random(4, 11)
                    GhostA.Row.Position = UDim2.fromOffset(-J, math.random(-3, 3))
                    GhostB.Row.Position = UDim2.fromOffset(J, math.random(-3, 3))
                    for I = 1, #Word do
                        GhostA.Labels[I].TextTransparency = 0.4
                        GhostB.Labels[I].TextTransparency = 0.75
                    end
                    Tear(math.random(2, 4))
                    task.wait(0.03)
                    for I = 1, #Word do
                        GhostA.Labels[I].TextTransparency = 1
                        GhostB.Labels[I].TextTransparency = 1
                    end
                    task.wait(0.03 + math.random() * 0.05)
                end
                GhostA.Row.Position = UDim2.fromOffset(0, 0)
                GhostB.Row.Position = UDim2.fromOffset(0, 0)
            end

            -- ---------------------------------------------------- timeline
            Tw(Bg, 0.35, { BackgroundTransparency = 0.04 }, Enum.EasingStyle.Quad)
            for dih, V in ipairs(Vigs) do
                Tw(V, 0.9, { BackgroundTransparency = 0 }, Enum.EasingStyle.Quad)
            end
            if Blur then
                Tw(Blur, 0.6, { Size = 20 }, Enum.EasingStyle.Quad)
            end
            Tw(TopBar, 0.5, { Position = UDim2.new(0, 0, 0, 0) })
            Tw(BotBar, 0.5, { Position = UDim2.new(0, 0, 1, 0) })

            local Beating = true
            task.spawn(function()
                while Beating and not Rt.IntroSkip and not Lib.Unloaded do
                    pcall(Pulse, 0.88, 0.16)
                    if not Wait(0.22) then
                        break
                    end
                    pcall(Pulse, 0.93, 0.2)
                    if not Wait(0.8) then
                        break
                    end
                end
            end)

            local Steps = {
                { "LOADING ASSETS", 0.34, { "assets/ui_theme", "assets/icons", "assets/fonts", "assets/sfx" } },
                { "LOADING MODULES", 0.70, { "module/combat", "module/movement", "module/visuals", "module/farm", "module/config" } },
                { "SYNCING GAME DATA", 0.88, { "game/remotes", "game/attributes", "game/characters" } },
            }
            local function Timeline()
                if not Wait(0.4) then
                    return
                end
                for dih, O in ipairs({ Stat, Pct, LogL }) do
                    Tw(O, 0.3, { TextTransparency = 0 }, Enum.EasingStyle.Quad)
                end
                Tw(Track, 0.3, { BackgroundTransparency = 0 }, Enum.EasingStyle.Quad)
                Tw(Fill, 0.3, { BackgroundTransparency = 0 }, Enum.EasingStyle.Quad)

                -- assets / modules / game data
                for dih, Stp in ipairs(Steps) do
                    Base = Stp[1]
                    local From, Items = Prog, Stp[3]
                    for I, Item in ipairs(Items) do
                        if not Seg(From + (Stp[2] - From) * I / #Items, 0.12) then
                            return
                        end
                        Push(Item)
                    end
                end

                -- verifying access
                Base = "VERIFYING ACCESS"
                Tear(3)
                if not Seg(0.94, 0.35) then
                    return
                end
                Push("auth/session  " .. Who)
                if not Seg(0.99, 0.35) then
                    return
                end
                Push("auth/token")
                if not Wait(0.22) then
                    return
                end

                -- access granted
                Base = ""
                Stat.Text = "ACCESS GRANTED"
                Stat.TextColor3 = Green
                Pct.TextColor3 = Green
                Fill.BackgroundColor3 = Green
                Prog = 1
                Draw()
                Push("access granted", GreenHex)
                Pulse(0.7, 0.45, Green)
                Ring(900, 0.7, Green)
                Shake(Load, LoadPos, 6, 8)
                Kick(4)
                if not Wait(0.65) then
                    return
                end

                -- loader out, wordmark in
                for dih, O in ipairs({ Stat, Pct, LogL }) do
                    Tw(O, 0.25, { TextTransparency = 1 }, Enum.EasingStyle.Quad)
                end
                Tw(Track, 0.25, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
                Tw(Fill, 0.25, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
                Tw(Line, 0.5, { Size = UDim2.fromOffset(560, 2) })
                if not Wait(0.3) then
                    return
                end
                for I = 1, #Word do
                    Slam(I)
                    if not Wait(0.1) then
                        return
                    end
                end
                Ring(1000, 0.75)
                if not Wait(0.25) then
                    return
                end
                Glitch(0.3)
                Pulse(0.62, 0.45)
                Kick(9)
                Shake(Box, BoxPos, 14, 10)
                Ring(1300, 0.85)
                Wait(0.4)
            end
            Timeline()
            Beating = false

            -- ---------------------------------------------------- finale (quick if skipped)
            local Dur = Rt.IntroSkip and 0.2 or 0.6
            for I = 1, #Word do
                Tw(Main.Labels[I], Dur, { TextTransparency = 1, TextSize = Size + 40 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
                GhostA.Labels[I].TextTransparency = 1
                GhostB.Labels[I].TextTransparency = 1
            end
            for dih, O in ipairs({ Stat, Pct, LogL, TopTxt }) do
                Tw(O, Dur, { TextTransparency = 1 }, Enum.EasingStyle.Quad)
            end
            Tw(Track, Dur, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            Tw(Fill, Dur, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            Tw(Line, Dur, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            for dih, V in ipairs(Vigs) do
                Tw(V, Dur, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            end
            Tw(TopBar, Dur, { Position = UDim2.new(0, 0, -0.12, 0) }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            Tw(BotBar, Dur, { Position = UDim2.new(0, 0, 1.12, 0) }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            Tw(Bg, Dur, { BackgroundTransparency = 1 }, Enum.EasingStyle.Quad)
            if Blur then
                Tw(Blur, Dur, { Size = 0 }, Enum.EasingStyle.Quad)
            end
            task.wait(Dur + 0.05)
        end)
        pcall(function()
            if SkipConn then
                SkipConn:Disconnect()
            end
        end)
        pcall(function()
            if Gui then
                Gui:Destroy()
            end
        end)
        pcall(function()
            if Blur then
                Blur:Destroy()
            end
        end)
        pcall(function()
            if Cam and BaseFov and math.abs(Cam.FieldOfView - BaseFov) <= 12 then
                Cam.FieldOfView = BaseFov
            end
        end)
        Rt.IntroGui, Rt.IntroCam, Rt.IntroFov = nil, nil, nil
        Rt.IntroBusy = false
        if not Ok then
            warn("[WARE] intro: " .. tostring(Err))
        end
    end)
end

Cx.AddCl(function()
    Rt.IntroSkip = true
    if Rt.IntroGui then
        pcall(function()
            Rt.IntroGui:Destroy()
        end)
    end
    pcall(function()
        local B = Sv.Lit:FindFirstChild("WareIntroBlur")
        if B then
            B:Destroy()
        end
    end)
    pcall(function()
        if Rt.IntroCam and Rt.IntroFov then
            Rt.IntroCam.FieldOfView = Rt.IntroFov
        end
    end)
end)

-- ===== toggle feedback =====
do
    if Rt.TgNotify == nil then
        Rt.TgNotify = true
    end
    local Last, Armed, Next = {}, false, 0
    task.delay(6, function()
        for dih, F in ipairs(Cs.FeatList) do
            local Tg = Lib.Toggles[F[1]]
            if Tg then
                Last[F[1]] = Tg.Value and true or false
            end
        end
        Armed = true
    end)
    Cx.Cnnct(Sv.Run.Heartbeat, function()
        if not Armed or Lib.Unloaded then
            return
        end
        local Now = os.clock()
        if Now < Next then
            return
        end
        Next = Now + 0.15
        local Changes = {}
        for dih, F in ipairs(Cs.FeatList) do
            local Tg = Lib.Toggles[F[1]]
            if Tg then
                local V = Tg.Value and true or false
                if Last[F[1]] ~= V then
                    Last[F[1]] = V
                    Changes[#Changes + 1] = { F[2], V }
                end
            end
        end
        if #Changes == 0 or not Rt.TgNotify or os.clock() < (Rt.TgQuiet or 0) then
            return
        end
        if #Changes > 3 then
            Lib:Notify(#Changes .. " settings updated", 2)
        else
            for dih, C in ipairs(Changes) do
                Lib:Notify(C[1] .. "  " .. (C[2] and "ON" or "OFF"), 1.6)
            end
        end
    end)
end

Lib.OnFirstOpen = function()
    task.delay(0.35, function()
        if Lib.Unloaded then
            return
        end
        pcall(Fn.TabIcon, "Farm", "\226\158\149", true)
        if Lib:GetFlag("changelog", true) then
            task.delay(1.6, function()
                if not Lib.Unloaded then
                    Lib:ShowChangelog(Lib.Changelog.version, Lib.Changelog.notes)
                end
            end)
        end
        Lib:WindowToast(
            "Welcome back, " .. tostring(Ware.Plr.DisplayName),
            4.5
        )
    end)
end

if Lib.Options.PrimaryColor then
    Lib.Options.PrimaryColor:SetValue(Color3.fromRGB(8, 8, 11))
end
if Lib.Options.AccentColor then
    Lib.Options.AccentColor:SetValue(Color3.fromRGB(198, 28, 48))
end

Lib:ApplyFavorites()
pcall(Fn.CfgSnapshot)
Sm:SnapshotDefaults()
Sm:LoadAutoloadConfig()
pcall(Fn.CfgAfterAutoload)
task.defer(Fn.Intro)
