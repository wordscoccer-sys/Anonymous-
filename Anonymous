-- Ribeira Hub
-- criado por Salve da pesca

local cloneref = cloneref or function(x) return x end
local Players = cloneref(game:GetService("Players"))
local RS = cloneref(game:GetService("ReplicatedStorage"))
local CoreGui = cloneref(game:GetService("CoreGui"))
local Http = cloneref(game:GetService("HttpService"))
local Tween = cloneref(game:GetService("TweenService"))
local StarterGui = cloneref(game:GetService("StarterGui"))
local UIS = cloneref(game:GetService("UserInputService"))
local lp = Players.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local env = getgenv()
local CREDITO = "Criado por Salve da pesca"

for _, n in ipairs({ "RibeiraHubCleanup", "EspPeixeCleanup", "AutoPescaCleanup", "AutoPuxarCleanup",
    "TesteCtlCleanup", "TesteSoltarCleanup", "DiagCastCleanup", "DiagLutaCleanup",
    "TesteSegurarCleanup", "TesteLancar2Cleanup" }) do
    if env[n] then pcall(env[n]) end
end

local function newGui(name, order)
    local g = Instance.new("ScreenGui")
    g.Name = name
    g.ResetOnSpawn = false
    g.DisplayOrder = order
    pcall(function() g.Parent = (gethui and gethui()) or CoreGui end)
    if not g.Parent then g.Parent = pg end
    return g
end

-- faixa de carregamento (mostra erro se o hub falhar)
local boot = newGui("RibeiraHubBoot", 6)
local bootLbl = Instance.new("TextLabel")
bootLbl.Size = UDim2.new(0, 300, 0, 24)
bootLbl.Position = UDim2.new(0, 8, 0, 8)
bootLbl.BackgroundColor3 = Color3.fromRGB(16, 20, 22)
bootLbl.TextColor3 = Color3.new(1, 1, 1)
bootLbl.Font = Enum.Font.GothamBold
bootLbl.TextSize = 11
bootLbl.TextWrapped = true
bootLbl.Text = "Ribeira Hub carregando... | " .. CREDITO
bootLbl.Parent = boot

local function main()
    local alive = true
    local conns, esp, seenKind = {}, {}, {}
    local espCount = 0
    local t0 = os.clock()
    local held, ctl = nil, nil
    local cur, bstate = nil, "idle"
    local refreshStats, onRede
    local st = { bite = false, caught = false, lost = false, special = false, kept = false,
        sold = false, castOk = false, token = nil, fish = 0, cap = 12, cash = nil, cash0 = nil,
        lure = nil, owned = {}, count = 0, rares = 0, castFail = 0, castAt = 0, biteAt = 0 }

    local CORES = {
        bronze = Color3.fromRGB(205, 127, 50),
        prata = Color3.fromRGB(200, 200, 205),
        ouro = Color3.fromRGB(255, 215, 0),
        platina = Color3.fromRGB(120, 220, 255),
    }
    local ABREV = { bronze = "B", prata = "Pr", ouro = "O", platina = "Pl" }
    local RARAS = { ouro = true, platina = true }
    local RANK = { bronze = 1, prata = 2, ouro = 3, platina = 4 }

    -- opcoes e aprendizado (arquivo local, sem dados pessoais)
    local FILE, OLD = "ribeira_hub.json", "esp_peixe_v4.json"
    local set = { auto = false, cast = true, reel = true, keep = true, sell = true,
        pauseEsp = true, esp = true, labels = true, bar = true, alert = true, afk = true,
        margem = 1, maxLuta = 150 }
    local W = {
        traira = { { 0.8, "bronze" }, { 1, "bronze" }, { 2.5, "bronze" }, { 4.2, "prata" } },
        tilapia = { { 6.2, "ouro" }, { 8.7, "platina" } },
        dourado = { { 11.8, "bronze" } },
        tucunare = { { 12.9, "platina" } },
        pirarara = { { 27.1, "bronze" }, { 89.5, "ouro" } },
    }
    local S = {}
    pcall(function()
        local f
        if isfile and isfile(FILE) then f = FILE elseif isfile and isfile(OLD) then f = OLD end
        if not f then return end
        local d = Http:JSONDecode(readfile(f))
        if type(d) ~= "table" then return end
        if type(d.w) == "table" then W = d.w end
        if type(d.s) == "table" then S = d.s end
        if type(d.set) == "table" then
            for k, v in pairs(d.set) do
                if set[k] ~= nil and type(v) == type(set[k]) then set[k] = v end
            end
        end
    end)
    set.auto = false

    local function save()
        pcall(function()
            if not writefile then return end
            local c = {}
            for k, v in pairs(set) do c[k] = v end
            c.auto = false
            writefile(FILE, Http:JSONEncode({ w = W, s = S, set = c }))
        end)
    end
    local function addSample(id, v, g)
        if not (id and v and g) then return end
        W[id] = W[id] or {}
        for _, s in ipairs(W[id]) do
            if s[1] == v then return end
        end
        table.insert(W[id], { v, g })
        save()
    end
    local function addStat(nome, id, peso, g)
        if not id then return end
        local s = S[id] or { n = 0, best = 0, nome = nome, g = {} }
        s.n = (s.n or 0) + 1
        s.nome = nome or s.nome
        if type(peso) == "number" and peso > (s.best or 0) then s.best = peso end
        s.g = s.g or {}
        if g then s.g[g] = (s.g[g] or 0) + 1 end
        S[id] = s
        save()
    end
    local function predictW(id, w)
        local list = W[id]
        if not list or #list == 0 or type(w) ~= "number" then return nil, nil, nil end
        local lo, hi
        for _, s in ipairs(list) do
            if s[1] <= w and (not lo or s[1] > lo[1]) then lo = s end
            if s[1] >= w and (not hi or s[1] < hi[1]) then hi = s end
        end
        if lo and lo[1] == w then return lo[2], "ja visto", RANK[lo[2]] end
        if lo and hi then
            if lo[2] == hi[2] then return lo[2], "provavel", RANK[lo[2]] end
            return nil, lo[2] .. " ou " .. hi[2], RANK[lo[2]]
        end
        if hi then
            if hi[2] == "bronze" then return "bronze", "provavel", 1 end
            return nil, "ate " .. hi[2], 1
        end
        if lo[2] == "platina" then return "platina", "provavel", 4 end
        return nil, lo[2] .. " ou mais", RANK[lo[2]]
    end

    -- utilidades
    local function rnd(a, b) return a + math.random() * (b - a) end
    local function pretty(id)
        id = tostring(id or "?")
        return string.upper(string.sub(id, 1, 1)) .. string.sub(id, 2)
    end
    local function up(g) return g and string.upper(g) or "?" end
    local function gradeText(g, nota)
        if g then return up(g) .. (nota and (" (" .. nota .. ")") or "") end
        if nota then return string.upper(nota) .. "?" end
        return "?"
    end
    local function notify(title, text)
        pcall(function()
            StarterGui:SetCore("SendNotification", { Title = title, Text = text, Duration = 4 })
        end)
    end

    -- interface do jogo
    local function find(path)
        local o = pg
        for _, n in ipairs(path) do o = o and o:FindFirstChild(n) end
        return o
    end
    local function shown(o)
        local x = o
        while x and x ~= pg do
            if x:IsA("GuiObject") and not x.Visible then return false end
            if x:IsA("ScreenGui") and not x.Enabled then return false end
            x = x.Parent
        end
        return o ~= nil and o.AbsoluteSize.X > 0
    end
    local function sigList(sig)
        if not getconnections then return {} end
        local ok, t = pcall(getconnections, sig)
        if ok and type(t) == "table" then return t end
        return {}
    end
    local P_LANCAR = { "ControlesRibeira", "Lancar" }
    local P_RECOLHER = { "ControlesRibeira", "Recolher" }
    local P_LEVAR = { "EscolhaDaCaptura", "LevarOuSoltar", "Levar" }

    local function readHud()
        local linha, estado, carga = nil, "", nil
        local f = pg:FindFirstChild("PescaHUD")
        local cf = f and f:FindFirstChild("ControleDeFreio")
        if cf then
            for _, o in ipairs(cf:GetChildren()) do
                if o:IsA("TextLabel") and o.Text ~= "" then
                    local n = string.match(o.Text, "^LINHA%s+([%d%.]+)")
                    if n then linha = tonumber(n) else estado = o.Text end
                end
            end
        end
        local cg = f and f:FindFirstChild("CargaNaLinha")
        if cg then
            for _, o in ipairs(cg:GetChildren()) do
                if o:IsA("TextLabel") then
                    local n = string.match(o.Text, "^(%d+)%%")
                    if n then carga = tonumber(n) end
                end
            end
        end
        return linha, estado, carga
    end
    local function readPower()
        local ok, v = pcall(function()
            local f = pg:FindFirstChild("PescaHUD")
            local fa = f and f:FindFirstChild("ForcaArremesso")
            local l = fa and fa:FindFirstChild("TextLabel")
            if l and shown(l) then return tonumber(string.match(l.Text, "(%d+)%%")) end
            return nil
        end)
        if ok then return v end
        return nil
    end
    local function readBag()
        local f = pg:FindFirstChild("PescaHUD")
        local sp = f and f:FindFirstChild("StatusPescador")
        if not sp then return nil, nil end
        for _, o in ipairs(sp:GetDescendants()) do
            if o:IsA("TextLabel") then
                local a, b = string.match(o.Text, "(%d+)%s*/%s*(%d+)%s*PEIXES")
                if a then return tonumber(a), tonumber(b) end
            end
        end
        return nil, nil
    end

    -- ===================== INTERFACE DO HUB =====================
    local C = {
        bg = Color3.fromRGB(16, 20, 22), panel = Color3.fromRGB(28, 36, 38),
        on = Color3.fromRGB(34, 139, 116), off = Color3.fromRGB(52, 60, 62),
        text = Color3.new(1, 1, 1), dim = Color3.fromRGB(150, 162, 162),
    }
    local function mk(class, props, parent)
        local o = Instance.new(class)
        for k, v in pairs(props) do o[k] = v end
        o.Parent = parent
        return o
    end
    local function round(o, r)
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(0, r or 6)
        c.Parent = o
    end

    local gui = newGui("RibeiraHub", 5)

    local win = mk("Frame", { Size = UDim2.new(0, 300, 0, 280), Position = UDim2.new(0, 8, 0, 8),
        BackgroundColor3 = C.bg, BackgroundTransparency = 0.04, BorderSizePixel = 0,
        Active = true, Draggable = true }, gui)
    round(win, 10)

    mk("TextLabel", { Size = UDim2.new(1, -90, 0, 28), Position = UDim2.new(0, 10, 0, 0),
        BackgroundTransparency = 1, Text = "RIBEIRA HUB", TextColor3 = C.text,
        Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, win)
    local dot = mk("Frame", { Size = UDim2.new(0, 8, 0, 8), Position = UDim2.new(1, -74, 0, 10),
        BackgroundColor3 = C.off, BorderSizePixel = 0 }, win)
    round(dot, 4)

    local body = mk("Frame", { Size = UDim2.new(1, 0, 1, -28), Position = UDim2.new(0, 0, 0, 28),
        BackgroundTransparency = 1 }, win)

    local function titleBtn(text, x, cb)
        local b = mk("TextButton", { Size = UDim2.new(0, 24, 0, 20), Position = UDim2.new(1, x, 0, 4),
            BackgroundColor3 = C.panel, TextColor3 = C.text, Font = Enum.Font.GothamBold,
            TextSize = 13, Text = text }, win)
        round(b, 5)
        b.MouseButton1Click:Connect(cb)
    end
    local minimized = false
    titleBtn("-", -56, function()
        minimized = not minimized
        body.Visible = not minimized
        win.Size = minimized and UDim2.new(0, 300, 0, 28) or UDim2.new(0, 300, 0, 280)
    end)
    titleBtn("x", -28, function() env.RibeiraHubCleanup() end)

    local tabBar = mk("Frame", { Size = UDim2.new(1, -10, 0, 24), Position = UDim2.new(0, 5, 0, 2),
        BackgroundTransparency = 1 }, body)
    local pageHolder = mk("Frame", { Size = UDim2.new(1, 0, 0, 150), Position = UDim2.new(0, 0, 0, 30),
        BackgroundTransparency = 1, ClipsDescendants = true }, body)
    local statusLbl = mk("TextLabel", { Size = UDim2.new(1, -16, 0, 46), Position = UDim2.new(0, 8, 0, 184),
        BackgroundColor3 = C.panel, TextColor3 = C.text, Font = Enum.Font.Gotham, TextSize = 11,
        TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Top, Text = "" }, body)
    round(statusLbl, 6)
    mk("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingTop = UDim.new(0, 4) }, statusLbl)
    mk("TextLabel", { Size = UDim2.new(1, -16, 0, 14), Position = UDim2.new(0, 8, 0, 234),
        BackgroundTransparency = 1, Text = CREDITO, TextColor3 = C.dim, Font = Enum.Font.Gotham,
        TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left }, body)

    local function setStatus(t) statusLbl.Text = t end

    local pages, tabBtns, currentTab = {}, {}, "Pesca"
    local function newPage(name)
        local p = mk("ScrollingFrame", { Size = UDim2.new(1, -10, 1, 0), Position = UDim2.new(0, 5, 0, 0),
            BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
            AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), Visible = false }, pageHolder)
        mk("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }, p)
        pages[name] = p
        return p
    end
    local function showTab(name)
        currentTab = name
        for n, p in pairs(pages) do p.Visible = (n == name) end
        for n, b in pairs(tabBtns) do b.BackgroundColor3 = (n == name) and C.on or C.panel end
        if name == "Stats" and refreshStats then refreshStats() end
    end
    local tabNames = { "Pesca", "ESP", "Stats", "Mais" }
    for i, n in ipairs(tabNames) do
        local b = mk("TextButton", { Size = UDim2.new(0.25, -3, 1, 0),
            Position = UDim2.new((i - 1) * 0.25, 0, 0, 0), BackgroundColor3 = C.panel,
            TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 11, Text = n }, tabBar)
        round(b, 6)
        tabBtns[n] = b
        b.MouseButton1Click:Connect(function() showTab(n) end)
        newPage(n)
    end

    local toggles = {}
    local function paint(key)
        local t = toggles[key]
        if not t then return end
        t.btn.BackgroundColor3 = set[key] and C.on or C.off
        t.btn.Text = t.text .. (set[key] and "   ON" or "   OFF")
    end
    local function toggle(page, text, key, cb)
        local b = mk("TextButton", { Size = UDim2.new(1, -6, 0, 28), TextColor3 = C.text,
            Font = Enum.Font.GothamMedium, TextSize = 12, Text = text }, pages[page])
        round(b, 6)
        toggles[key] = { btn = b, text = text }
        paint(key)
        b.MouseButton1Click:Connect(function()
            set[key] = not set[key]
            paint(key)
            save()
            if cb then cb(set[key]) end
        end)
    end
    local function button(page, text, cb)
        local b = mk("TextButton", { Size = UDim2.new(1, -6, 0, 28), BackgroundColor3 = C.panel,
            TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 12, Text = text }, pages[page])
        round(b, 6)
        b.MouseButton1Click:Connect(function() cb(b) end)
        return b
    end
    local function stepper(page, text, key, mn, mx, step)
        local row = mk("Frame", { Size = UDim2.new(1, -6, 0, 28), BackgroundColor3 = C.panel }, pages[page])
        round(row, 6)
        local lab = mk("TextLabel", { Size = UDim2.new(1, -66, 1, 0), Position = UDim2.new(0, 8, 0, 0),
            BackgroundTransparency = 1, TextColor3 = C.text, Font = Enum.Font.Gotham, TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left, Text = text .. ": " .. set[key] }, row)
        local function sb(sym, x, d)
            local b = mk("TextButton", { Size = UDim2.new(0, 26, 0, 22), Position = UDim2.new(1, x, 0, 3),
                BackgroundColor3 = C.off, TextColor3 = C.text, Font = Enum.Font.GothamBold,
                TextSize = 14, Text = sym }, row)
            round(b, 5)
            b.MouseButton1Click:Connect(function()
                set[key] = math.clamp(set[key] + d, mn, mx)
                lab.Text = text .. ": " .. set[key]
                save()
            end)
        end
        sb("-", -60, -step)
        sb("+", -31, step)
    end
    local function infoLabel(page, text)
        return mk("TextLabel", { Size = UDim2.new(1, -6, 0, 20), AutomaticSize = Enum.AutomaticSize.Y,
            BackgroundTransparency = 1, TextColor3 = C.dim, Font = Enum.Font.Gotham, TextSize = 11,
            TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Top, Text = text }, pages[page])
    end

    -- barra de informacao do peixe
    local bar = mk("Frame", { Size = UDim2.new(0, 300, 0, 28), Position = UDim2.new(0.5, -80, 0, 6),
        BackgroundColor3 = C.bg, BackgroundTransparency = 0.15, BorderSizePixel = 0,
        Active = true, Draggable = true, Visible = set.bar }, gui)
    round(bar, 8)
    local barLbl = mk("TextLabel", { Size = UDim2.new(1, -12, 1, 0), Position = UDim2.new(0, 6, 0, 0),
        BackgroundTransparency = 1, TextColor3 = C.text, Font = Enum.Font.GothamBold, TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
        Text = "Esperando mordida..." }, bar)
    local function setBar(text, grade)
        barLbl.Text = text
        barLbl.TextColor3 = (grade and CORES[grade]) or C.text
    end
    local function alerta(titulo, texto, grade)
        if not set.alert then return end
        bar.BackgroundColor3 = CORES[grade] or C.text
        Tween:Create(bar, TweenInfo.new(1.2), { BackgroundColor3 = C.bg }):Play()
        notify(titulo, texto)
    end

    local function setAuto(v)
        set.auto = v
        paint("auto")
        dot.BackgroundColor3 = v and C.on or C.off
    end
    local function pausar(msg)
        setAuto(false)
        setStatus(msg)
        notify("Ribeira Hub", msg)
    end

    local function applyEsp()
        for _, e in pairs(esp) do
            e.hl.Enabled = set.esp
            e.bb.Enabled = set.esp and set.labels
        end
    end

    -- paginas
    toggle("Pesca", "AUTO PESCA", "auto", function(v)
        dot.BackgroundColor3 = v and C.on or C.off
        if v then st.castFail = 0 end
    end)
    toggle("Pesca", "Lancar automatico", "cast")
    toggle("Pesca", "Puxar automatico", "reel")
    toggle("Pesca", "Guardar peixe (LEVAR)", "keep")
    toggle("Pesca", "Vender automatico", "sell")
    toggle("Pesca", "Pausar com peixe grande", "pauseEsp")
    stepper("Pesca", "Vender com vagas livres", "margem", 0, 5, 1)
    stepper("Pesca", "Luta max. (s)", "maxLuta", 60, 300, 30)
    button("Pesca", "Rede (manual, teste)", function()
        if onRede then onRede() end
    end)

    toggle("ESP", "ESP no peixe", "esp", applyEsp)
    toggle("ESP", "Nomes no ESP", "labels", applyEsp)
    toggle("ESP", "Barra de informacao", "bar", function(v) bar.Visible = v end)
    toggle("ESP", "Alerta de peixe raro", "alert")
    infoLabel("ESP", "Marca o peixe que segue a isca e o peixe no anzol. A raridade prevista aparece na mordida e e aprendida pelo peso.")

    local statsLbl = infoLabel("Stats", "")
    statsLbl.TextColor3 = C.text
    statsLbl.Font = Enum.Font.Code

    toggle("Mais", "Anti-AFK", "afk")
    button("Mais", "Fechar hub", function() env.RibeiraHubCleanup() end)
    infoLabel("Mais", CREDITO)

    showTab("Pesca")
    setStatus("Pronto. Equipe a vara e ligue o AUTO PESCA.")
    notify("Ribeira Hub", CREDITO)

    -- ===================== ESTATISTICAS =====================
    local function fmtTempo(s)
        return string.format("%dmin %02ds", math.floor(s / 60), math.floor(s % 60))
    end
    refreshStats = function()
        local el = os.clock() - t0
        local ganho = (st.cash and st.cash0) and (st.cash - st.cash0) or 0
        local out = {
            "Sessao: " .. fmtTempo(el),
            "Pescados: " .. st.count .. "  |  Raros: " .. st.rares,
            "Dinheiro ganho: R$ " .. ganho,
            "Mochila: " .. st.fish .. "/" .. st.cap,
        }
        if el > 120 then
            out[#out + 1] = string.format("Ritmo: %.0f peixes/hora", st.count / (el / 3600))
        end
        out[#out + 1] = "-- Especies (salvo) --"
        local rows = {}
        for id, s in pairs(S) do rows[#rows + 1] = { id, s } end
        table.sort(rows, function(a, b) return (a[2].n or 0) > (b[2].n or 0) end)
        for i, r in ipairs(rows) do
            if i <= 8 then
                local gs = {}
                for _, g in ipairs({ "bronze", "prata", "ouro", "platina" }) do
                    if r[2].g and r[2].g[g] then gs[#gs + 1] = ABREV[g] .. r[2].g[g] end
                end
                out[#out + 1] = pretty(r[1]) .. " x" .. tostring(r[2].n) .. " max "
                    .. tostring(r[2].best) .. "kg " .. table.concat(gs, " ")
            end
        end
        statsLbl.Text = table.concat(out, "\n")
    end

    -- ===================== ESP =====================
    local function matches(o)
        if not o:IsA("Model") then return false end
        return o.Name == "PeixeEmCombate" or string.sub(o.Name, 1, 12) == "SeguindoIsca"
    end
    local function partOf(o)
        return o.PrimaryPart or o:FindFirstChildWhichIsA("BasePart", true)
    end
    local function especieOf(o)
        local e = o:GetAttribute("Especie") or o:GetAttribute("EspecieAnimada")
        if e then return tostring(e) end
        return string.match(o.Name, "_(.+)$")
    end
    local function dropEsp(o)
        local e = esp[o]
        if e then
            pcall(function() e.hl:Destroy() end)
            pcall(function() e.bb:Destroy() end)
            esp[o] = nil
            espCount = espCount - 1
        end
    end
    local function addEsp(o)
        if esp[o] or espCount >= 20 then return end
        task.spawn(function()
            local p
            for _ = 1, 10 do
                p = partOf(o)
                if p then break end
                task.wait(0.1)
            end
            if not alive or not p or not o.Parent or esp[o] then return end
            local hl = mk("Highlight", { Adornee = o, FillColor = Color3.fromRGB(120, 220, 255),
                FillTransparency = 0.55, OutlineColor = Color3.new(1, 1, 1),
                DepthMode = Enum.HighlightDepthMode.AlwaysOnTop, Enabled = set.esp }, gui)
            local bb = mk("BillboardGui", { Adornee = p, AlwaysOnTop = true,
                Size = UDim2.new(0, 170, 0, 52), StudsOffset = Vector3.new(0, 2, 0),
                Enabled = set.esp and set.labels }, gui)
            local l = mk("TextLabel", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
                TextColor3 = Color3.new(1, 1, 1), TextStrokeTransparency = 0.3,
                Font = Enum.Font.GothamBold, TextSize = 12, TextWrapped = true }, bb)
            esp[o] = { hl = hl, bb = bb, l = l, p = p }
            espCount = espCount + 1
        end)
    end
    for _, o in ipairs(workspace:GetChildren()) do
        if matches(o) then addEsp(o) end
    end
    local pasta = workspace:FindFirstChild("EncontrosPeixesLocais")
    if pasta then
        for _, o in ipairs(pasta:GetChildren()) do
            if matches(o) then addEsp(o) end
        end
    end
    table.insert(conns, workspace.DescendantAdded:Connect(function(o)
        if matches(o) then addEsp(o) end
    end))

    task.spawn(function()
        local tick = 0
        while alive do
            tick = tick + 1
            local r = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
            local nearestD, nearestText
            for o, e in pairs(esp) do
                if not o.Parent then
                    dropEsp(o)
                else
                    if not e.p.Parent then e.p = partOf(o) or e.p end
                    local d = r and math.floor((e.p.Position - r.Position).Magnitude) or 0
                    if o.Name == "PeixeEmCombate" then
                        local g = cur and cur.pred
                        local fase = o:GetAttribute("Fase")
                        e.l.Text = "NO ANZOL" .. (cur and (": " .. tostring(cur.nome)) or "")
                            .. "\n" .. up(g) .. (cur and cur.peso and (" " .. cur.peso .. "kg") or "")
                            .. (fase and ("\n" .. tostring(fase)) or "")
                        e.hl.FillColor = (g and CORES[g]) or Color3.fromRGB(120, 220, 255)
                    else
                        local id = especieOf(o)
                        e.l.Text = pretty(id) .. "  " .. d .. "m"
                        if not nearestD or d < nearestD then
                            nearestD = d
                            nearestText = "Seguindo a isca: " .. pretty(id) .. " | " .. d .. "m"
                        end
                    end
                end
            end
            if bstate == "idle" then
                setBar(nearestText or "Esperando mordida...", nil)
            end
            if tick % 4 == 0 and currentTab == "Stats" then refreshStats() end
            task.wait(0.25)
        end
    end)

    pcall(function()
        local VU = cloneref(game:GetService("VirtualUser"))
        table.insert(conns, lp.Idled:Connect(function()
            if set.afk then
                VU:CaptureController()
                VU:ClickButton2(Vector2.new())
            end
        end))
    end)

    -- ===================== EVENTOS DO SERVIDOR =====================
    local R = RS:WaitForChild("PescaRemotes", 10)
    if not R then
        setStatus("PescaRemotes nao encontrado. Entre no jogo e rode de novo.")
    end
    local function on(name, fn)
        local r = R and R:FindFirstChild(name)
        if r then table.insert(conns, r.OnClientEvent:Connect(fn)) end
    end
    local function fire(name, ...)
        local a = table.pack(...)
        pcall(function() R[name]:FireServer(table.unpack(a, 1, a.n)) end)
    end

    on("Cast", function(_, good)
        if good == true then
            st.castOk = true
            st.castAt = os.clock()
            st.bite, st.caught, st.lost, st.special, st.token = false, false, false, false, nil
            cur, bstate = nil, "idle"
        end
    end)

    on("Bite", function(nome, peso, _, id)
        cur = { nome = nome, peso = peso, id = id }
        st.bite, st.caught, st.lost, st.special = true, false, false, false
        st.biteAt = os.clock()
        local g, nota, minR = predictW(id, peso)
        cur.pred = g
        bstate = "bite"
        setBar("FISGOU " .. tostring(nome) .. " " .. tostring(peso) .. "kg | " .. gradeText(g, nota), g)
        if (g and RARAS[g]) or (minR and minR >= 3) then
            alerta("Peixe raro?", tostring(nome) .. " " .. tostring(peso) .. "kg - " .. gradeText(g, nota), g or "ouro")
        end
    end)

    on("SolturaEspecial", function(d)
        local r = type(d) == "table" and d.Record
        if r and cur and r.Name == cur.nome and r.Weight == cur.peso then
            st.special = true
            if r.Grade then
                local g = string.lower(r.Grade)
                cur.pred = g
                addSample(r.Id, r.Weight, g)
                setBar("PEIXE GRANDE " .. tostring(r.Name) .. " " .. tostring(r.Weight) .. "kg | " .. up(g), g)
                if RARAS[g] and not cur.alC then
                    cur.alC = true
                    alerta("Peixe raro!", tostring(r.Name) .. " " .. tostring(r.Weight) .. "kg - " .. up(g), g)
                end
            end
        end
    end)

    on("Caught", function(nome, peso, id, _, rec, token)
        local g = type(rec) == "table" and rec.Grade and string.lower(rec.Grade) or nil
        st.caught, st.bite = true, false
        if type(token) == "string" then st.token = token end
        st.count = st.count + 1
        if g and RARAS[g] then st.rares = st.rares + 1 end
        if g then addSample(id, peso, g) end
        addStat(nome, id, peso, g)
        bstate = "caught"
        setBar("PESCADO " .. tostring(nome) .. " " .. tostring(peso) .. "kg | " .. up(g), g)
        if g and RARAS[g] and not (cur and cur.alC) then
            if cur then cur.alC = true end
            alerta("Pescou raro!", tostring(nome) .. " " .. tostring(peso) .. "kg - " .. up(g), g)
        end
    end)

    on("Lost", function()
        st.lost, st.bite = true, false
        cur, bstate = nil, "idle"
    end)

    on("EscolhaCaptura", function(_, ok, acao)
        if acao == "keep" and ok == true then st.kept = true end
        st.caught, st.bite, st.token = false, false, nil
    end)

    on("Msg", function(text)
        if type(text) ~= "string" then return end
        if string.find(text, "Venda conclu", 1, true) then st.sold = true end
        if string.find(text, "Linha cortada", 1, true) then
            st.lost, st.bite = true, false
        end
    end)

    on("Data", function(d)
        if type(d) ~= "table" then return end
        if type(d.Fish) == "table" then st.fish = #d.Fish end
        if type(d.Cash) == "number" then
            st.cash = d.Cash
            st.cash0 = st.cash0 or d.Cash
        end
        if d.Lure then st.lure = d.Lure end
        if type(d.Owned) == "table" then st.owned = d.Owned end
    end)

    -- ===================== CONTROLADOR DO JOGO =====================
    local function isCtl(t)
        if type(t) ~= "table" then return false end
        local ok1, a = pcall(rawget, t, "beginCast")
        local ok2, b = pcall(rawget, t, "endCast")
        return ok1 and ok2 and type(a) == "function" and type(b) == "function"
    end
    local function acharCtl()
        if ctl and type(ctl.beginCast) == "function" then return ctl end
        ctl = nil
        if not getgc then return nil end
        for _ = 1, 3 do
            local ok, gc = pcall(getgc, true)
            if ok and type(gc) == "table" then
                for _, v in ipairs(gc) do
                    if isCtl(v) then
                        ctl = v
                        break
                    end
                end
            end
            if ctl then break end
            task.wait(0.7)
        end
        return ctl
    end
    local function chamar(fn)
        local done, ok = false, false
        task.spawn(function()
            ok = pcall(fn)
            done = true
        end)
        local t = os.clock()
        while not done and os.clock() - t < 3 do task.wait(0.03) end
        return ok
    end

    onRede = function()
        local c = acharCtl()
        if not c or type(c.net) ~= "function" then
            setStatus("Rede indisponivel agora.")
            return
        end
        chamar(function() c.net() end)
        setStatus("Chamei a rede.")
    end

    -- ===================== TOQUE FALSO (RECOLHER) =====================
    local function segurarBtn(b)
        local be = Instance.new("BindableEvent")
        local p, s = b.AbsolutePosition, b.AbsoluteSize
        local inp = {
            UserInputType = Enum.UserInputType.Touch,
            UserInputState = Enum.UserInputState.Begin,
            Position = Vector3.new(p.X + s.X / 2, p.Y + s.Y / 2, 0),
            Delta = Vector3.new(0, 0, 0),
            KeyCode = Enum.KeyCode.Unknown,
            Changed = be.Event,
            GetPropertyChangedSignal = function() return be.Event end,
        }
        for _, c in ipairs(sigList(b.InputBegan)) do pcall(c.Fire, c, inp) end
        return { inp = inp, be = be, btn = b }
    end
    local function fimToque(inp)
        local n = 0
        for _, name in ipairs({ "InputEnded", "TouchEnded" }) do
            for _, c in ipairs(sigList(UIS[name])) do
                local ok, f = pcall(function() return c.Function end)
                if ok and f then
                    local ok2, s = pcall(function() return getfenv(f).script end)
                    if ok2 and typeof(s) == "Instance" and s.Name == "PescaControles" then
                        pcall(c.Fire, c, inp, false)
                        n = n + 1
                    end
                end
            end
        end
        if n == 0 then
            for _, name in ipairs({ "InputEnded", "TouchEnded" }) do
                for _, c in ipairs(sigList(UIS[name])) do pcall(c.Fire, c, inp, false) end
            end
        end
    end
    local function soltarBtn(h)
        if not h then return end
        h.inp.UserInputState = Enum.UserInputState.End
        pcall(function() h.be:Fire("UserInputState") end)
        for _, c in ipairs(sigList(h.btn.InputEnded)) do pcall(c.Fire, c, h.inp) end
        fimToque(h.inp)
        pcall(function() h.be:Destroy() end)
    end

    -- ===================== AUTO PESCA =====================
    local function lancar()
        local c = acharCtl()
        if not c then return false, "controlador nao achado" end
        if readPower() then
            chamar(function() if c.cancelCast then c.cancelCast() end end)
            task.wait(0.6)
        end
        st.castOk = false
        if not chamar(function() c.beginCast() end) then
            ctl = nil
            return false, "beginCast falhou"
        end
        local alvo = rnd(92, 96)
        local t, leu = os.clock(), false
        while os.clock() - t < 2.2 do
            local p = readPower()
            if p then
                leu = true
                if p >= alvo then break end
            end
            task.wait(0.03)
        end
        if not leu then task.wait(math.max(0, 1 - (os.clock() - t))) end
        chamar(function() c.endCast() end)
        local t2 = os.clock()
        while os.clock() - t2 < 4 and not st.castOk do task.wait(0.1) end
        if st.castOk then return true end
        chamar(function() if c.cancelCast then c.cancelCast() end end)
        return false, "o servidor nao respondeu o Cast"
    end

    local function luta()
        local b = find(P_RECOLHER)
        if not (b and shown(b)) then
            task.wait(0.5)
            return
        end
        setStatus("Fisgou " .. tostring(cur and cur.nome) .. ". Puxando...")
        task.wait(rnd(0.4, 0.9))
        if not (alive and set.auto and st.bite) then return end
        held = segurarBtn(b)
        local fim
        while alive and set.auto and set.reel and st.bite and not st.caught and not st.lost do
            if st.special and set.pauseEsp then
                fim = "especial"
                break
            end
            if os.clock() - st.biteAt > set.maxLuta then
                fim = "tempo"
                break
            end
            local l, e, c = readHud()
            setStatus(string.format("Puxando %s | linha %sm | carga %s%% | %s",
                tostring(cur and cur.nome), tostring(l), tostring(c), e))
            task.wait(0.25)
        end
        soltarBtn(held)
        held = nil
        if fim == "especial" then
            pausar("SEU peixe grande! Pausei. Use a rede na mao.")
            return
        elseif fim == "tempo" then
            fire("CortarLinha")
            st.bite = false
            task.wait(2)
            return
        end
        local t2 = os.clock()
        while alive and set.auto and not st.caught and not st.lost and os.clock() - t2 < 6 do
            task.wait(0.1)
        end
    end

    local function guardar()
        local lv
        local t = os.clock()
        while os.clock() - t < 5 do
            lv = find(P_LEVAR)
            if lv and shown(lv) then break end
            lv = nil
            task.wait(0.2)
        end
        task.wait(rnd(0.6, 1.3))
        st.kept = false
        if lv then
            local n = 0
            for _, c in ipairs(sigList(lv.Activated)) do
                pcall(c.Fire, c)
                n = n + 1
            end
            if n == 0 and firesignal then pcall(firesignal, lv.Activated) end
            local t2 = os.clock()
            while os.clock() - t2 < 3 and not st.kept do task.wait(0.1) end
        end
        if not st.kept and st.token then
            fire("EscolhaCaptura", st.token, "keep")
            task.wait(0.5)
            fire("ShowHeldFish")
            fire("EquipRod", false, nil)
            task.wait(0.2)
            fire("EquipRod")
            local t3 = os.clock()
            while os.clock() - t3 < 3 and not st.kept do task.wait(0.1) end
        end
        if st.kept then
            setStatus("Guardou. Pescados na sessao: " .. st.count)
        else
            setStatus("Nao consegui guardar o peixe.")
            st.caught, st.token = false, nil
        end
        task.wait(rnd(1, 2))
    end

    local function vender()
        setStatus("Mochila quase cheia. Vendendo...")
        st.sold = false
        fire("Sell", 1)
        local t = os.clock()
        while os.clock() - t < 4 and not st.sold do task.wait(0.1) end
        if st.sold then
            setStatus("Vendeu. Mochila: " .. st.fish)
            task.wait(1.5)
            return true
        end
        pausar("A venda falhou. Va ate a loja e venda na mao.")
        return false
    end

    local function passo()
        local lv = find(P_LEVAR)
        if lv and shown(lv) then
            if set.keep then
                guardar()
            else
                setStatus("Escolha guardar ou soltar na mao.")
                task.wait(1)
            end
            return
        end

        if st.bite and not st.caught and not st.lost then
            if os.clock() - st.biteAt > set.maxLuta + 15 then
                st.bite = false
                return
            end
            if set.reel then luta() else task.wait(0.4) end
            return
        end

        if st.caught then
            local t = os.clock()
            while alive and os.clock() - t < 4 do
                lv = find(P_LEVAR)
                if lv and shown(lv) then break end
                task.wait(0.2)
            end
            lv = find(P_LEVAR)
            if lv and shown(lv) and set.keep then guardar() else st.caught = false end
            return
        end

        local lc = find(P_LANCAR)
        if lc and shown(lc) then
            local n, cap = readBag()
            if n then st.fish = n end
            if cap then st.cap = cap end
            local qtd = st.lure and st.owned[st.lure]
            if qtd ~= nil and qtd <= 0 then
                pausar("Acabou a isca (" .. tostring(st.lure) .. "). Compre mais e religue.")
                return
            end
            if st.fish >= st.cap - set.margem then
                if set.sell then
                    if not vender() then return end
                else
                    pausar("Mochila cheia. Venda os peixes e religue.")
                    return
                end
            end
            if not set.cast then
                task.wait(0.5)
                return
            end
            setStatus("Lancando...")
            local ok, why = lancar()
            if ok then
                st.castFail = 0
                setStatus("Lancou. Esperando mordida...")
            else
                st.castFail = st.castFail + 1
                setStatus("Lancamento falhou (" .. st.castFail .. "/3): " .. tostring(why))
                if st.castFail >= 3 then
                    pausar("Auto pesca desligado: o lancamento falhou 3 vezes.")
                end
                task.wait(2)
            end
            return
        end

        if st.castAt > 0 and os.clock() - st.castAt > 90 then
            setStatus("Sem mordida em 90s. Recolhendo a linha...")
            local b = find(P_RECOLHER)
            if b and shown(b) and set.reel then
                local h = segurarBtn(b)
                held = h
                local t = os.clock()
                while alive and set.auto and os.clock() - t < 10 do
                    local l = find(P_LANCAR)
                    if l and shown(l) then break end
                    task.wait(0.3)
                end
                soltarBtn(h)
                held = nil
            end
            local l = find(P_LANCAR)
            if not (l and shown(l)) then
                fire("CortarLinha")
                task.wait(2)
            end
            st.castAt = 0
            return
        end

        setStatus("Esperando mordida...")
        task.wait(0.3)
    end

    task.spawn(function()
        while alive do
            if set.auto then
                local ok, err = pcall(passo)
                if not ok then
                    setStatus("Erro: " .. tostring(err))
                    task.wait(2)
                end
            else
                task.wait(0.4)
            end
            task.wait(0.1)
        end
    end)

    env.RibeiraHubCleanup = function()
        alive = false
        set.auto = false
        if held then
            pcall(soltarBtn, held)
            held = nil
        end
        for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
        pcall(function() gui:Destroy() end)
        pcall(function() boot:Destroy() end)
    end
end

local ok, err = xpcall(main, debug.traceback)
if ok then
    boot:Destroy()
else
    bootLbl.Size = UDim2.new(0, 300, 0, 130)
    bootLbl.TextYAlignment = Enum.TextYAlignment.Top
    bootLbl.TextSize = 10
    bootLbl.Text = "ERRO no Ribeira Hub:\n" .. tostring(err)
end

-- FIM
