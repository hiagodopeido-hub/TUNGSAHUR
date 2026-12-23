-- Gui to Lua
-- Version: 3.2

-- Instances:

local ScreenGui = Instance.new("ScreenGui")
local ARRASTAVEL = Instance.new("Frame")
local MOVER = Instance.new("TextButton")
local UICorner = Instance.new("UICorner")
local UICorner_2 = Instance.new("UICorner")
local PONTEIRO = Instance.new("Frame")
local UICorner_3 = Instance.new("UICorner")
local Frame = Instance.new("Frame")
local Servidor = Instance.new("Frame")
local Textodecomando = Instance.new("TextBox")
local UICorner_4 = Instance.new("UICorner")
local UICorner_5 = Instance.new("UICorner")

--Properties:

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

ARRASTAVEL.Name = "ARRASTAVEL"
ARRASTAVEL.Parent = ScreenGui
ARRASTAVEL.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
ARRASTAVEL.BorderColor3 = Color3.fromRGB(0, 0, 0)
ARRASTAVEL.BorderSizePixel = 0
ARRASTAVEL.Position = UDim2.new(0.665668666, 0, 0.534571052, 0)
ARRASTAVEL.Size = UDim2.new(0, 236, 0, 50)

MOVER.Name = "MOVER"
MOVER.Parent = ARRASTAVEL
MOVER.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
MOVER.BorderColor3 = Color3.fromRGB(0, 0, 0)
MOVER.BorderSizePixel = 0
MOVER.Position = UDim2.new(0.190677971, 0, 0, 0)
MOVER.Size = UDim2.new(0, 149, 0, 50)
MOVER.Font = Enum.Font.Unknown
MOVER.Text = "MOVER"
MOVER.TextColor3 = Color3.fromRGB(255, 255, 255)
MOVER.TextSize = 34.000

UICorner.Parent = MOVER

UICorner_2.Parent = ARRASTAVEL

PONTEIRO.Name = "PONTEIRO"
PONTEIRO.Parent = ScreenGui
PONTEIRO.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
PONTEIRO.BorderColor3 = Color3.fromRGB(0, 0, 0)
PONTEIRO.BorderSizePixel = 0
PONTEIRO.Position = UDim2.new(0.490019917, 0, 0.439180583, 0)
PONTEIRO.Size = UDim2.new(0, 23, 0, 21)

UICorner_3.Parent = PONTEIRO

Frame.Parent = PONTEIRO
Frame.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
Frame.BorderColor3 = Color3.fromRGB(0, 0, 0)
Frame.BorderSizePixel = 0
Frame.Position = UDim2.new(0.681817889, 0, 0.666666687, 0)
Frame.Size = UDim2.new(0, -8, 0, -7)

Servidor.Name = "Servidor:"
Servidor.Parent = ScreenGui
Servidor.BackgroundColor3 = Color3.fromRGB(0, 36, 0)
Servidor.BorderColor3 = Color3.fromRGB(0, 0, 0)
Servidor.BorderSizePixel = 0
Servidor.Position = UDim2.new(0.0249501001, 0, 0.041613318, 0)
Servidor.Size = UDim2.new(0, 274, 0, 138)
Servidor.Visible = false

Textodecomando.Name = "Texto de comando"
Textodecomando.Parent = Servidor
Textodecomando.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Textodecomando.BorderColor3 = Color3.fromRGB(0, 0, 0)
Textodecomando.BorderSizePixel = 0
Textodecomando.Position = UDim2.new(0.135036498, 0, 0.166666672, 0)
Textodecomando.Size = UDim2.new(0, 200, 0, 81)
Textodecomando.Font = Enum.Font.SourceSansItalic
Textodecomando.PlaceholderColor3 = Color3.fromRGB(0, 85, 0)
Textodecomando.Text = ""
Textodecomando.TextColor3 = Color3.fromRGB(0, 255, 0)
Textodecomando.TextSize = 14.000
Textodecomando.TextWrapped = true
Textodecomando.TextXAlignment = Enum.TextXAlignment.Left
Textodecomando.TextYAlignment = Enum.TextYAlignment.Top

UICorner_4.Parent = Textodecomando

UICorner_5.Parent = Servidor

-- Scripts:

local function ZZUY_fake_script() -- ScreenGui.ControleTelecinese 
	local script = Instance.new('LocalScript', ScreenGui)

	-- ControleTelecinese: ao apertar T ou o botão MOVER, agarra o objeto que o Ponteiro está mirando e ele passa a seguir a mira
	local Players = game:GetService("Players")
	local ReplicatedStorage = game:GetService("ReplicatedStorage")
	local UserInputService = game:GetService("UserInputService")
	local RunService = game:GetService("RunService")
	
	local gui = script.Parent
	local ponteiro = nil
	for _, filho in gui:GetChildren() do
		if string.lower(filho.Name) == "ponteiro" then
			ponteiro = filho
			break
		end
	end
	local frame = gui:FindFirstChild("ARRASTAVEL")
	local botao = frame and frame:FindFirstChild("MOVER")
	
	-- A CONEXAO COLA: o StatusStorege localiza a ReplicatedStorege Simulation,
	-- olha o que tem dentro dela e gruda o RemoteEvent aqui (ObjectValue
	-- ConexaoMover). O ControleTelecinese nao larga dele de jeito nenhum.
	local evento = nil
	
	-- 1: usa a conexao grudada pelo StatusStorege (a cola entre os dois scripts)
	local conexao = gui:FindFirstChild("ConexaoMover")
	if conexao and conexao.Value and conexao.Value:IsA("RemoteEvent") then
		evento = conexao.Value
	end
	
	-- 2: se a conexao ainda nao chegou, procura direto na ReplicatedStorege Simulation
	if not evento then
		local frameServidor = gui:FindFirstChild("Servidor:")
		local textBox = frameServidor and frameServidor:FindFirstChild("Texto de comando")
		local textChatCommand = textBox and textBox:FindFirstChild("TextChatCommand")
		local cola = textChatCommand and textChatCommand:FindFirstChild("RemoteEvent = MoverEvent")
		if cola then
			local simulacao = cola:FindFirstChild("ReplicatedStorege Simulation")
			local copia = simulacao and simulacao:FindFirstChild("MoverEvento")
			if copia and copia:IsA("RemoteEvent") then
				evento = copia
			end
			-- se a copia ainda nao chegou, usa a propria Cola
			if not evento then
				evento = cola
			end
		end
	end
	
	-- 3: Plano B do Roblox - backup do ReplicatedStorage para nao parar nunca
	if not evento or not evento:IsA("RemoteEvent") then
		evento = ReplicatedStorage:FindFirstChild("MoverEvento")
	end
	
	if not ponteiro or not botao then
		warn("ControleTelecinese: faltando Ponteiro ou MOVER")
		return
	end
	
	if not evento then
		-- espera o StatusStorege achar e grudar a conexao (ele nunca desiste)
		while not evento do
			task.wait(0.2)
			conexao = gui:FindFirstChild("ConexaoMover")
			if conexao and conexao.Value and conexao.Value:IsA("RemoteEvent") then
				evento = conexao.Value
			else
				evento = ReplicatedStorage:FindFirstChild("MoverEvento")
			end
		end
	end
	
	-- NUNCA LARGA: se a conexao trocar de RemoteEvent (reconectou de outra forma),
	-- troca junto na hora - o script continua funcionando sem reiniciar
	local function vigiarConexao(objConexao)
		objConexao:GetPropertyChangedSignal("Value"):Connect(function()
			if objConexao.Value and objConexao.Value:IsA("RemoteEvent") then
				evento = objConexao.Value
			end
		end)
		if objConexao.Value and objConexao.Value:IsA("RemoteEvent") then
			evento = objConexao.Value
		end
	end
	if conexao then
		vigiarConexao(conexao)
	else
		-- se a conexao ainda nao existe, gruda nela no instante em que aparecer
		gui.ChildAdded:Connect(function(filho)
			if filho.Name == "ConexaoMover" then
				vigiarConexao(filho)
			end
		end)
	end
	
	local player = Players.LocalPlayer
	local camera = workspace.CurrentCamera
	
	local ativo = false -- modo mover ligado/desligado
	local agarrado = nil -- parte atualmente segurada
	local distanciaSegurada = 20 -- distância em que o objeto flutua do jogador
	
	local ALCANCE = 500 -- distância máxima da mira
	
	local function soltar()
		if agarrado then
			evento:FireServer("soltar", agarrado)
			agarrado = nil
		end
	end
	
	local function agarrar(parte)
		agarrado = parte
		evento:FireServer("agarrar", parte)
	end
	
	-- lança um raio a partir do Ponteiro e retorna a parte atingida e a distância
	local function mirar()
		local centro = ponteiro.AbsolutePosition + ponteiro.AbsoluteSize / 2
		local raio = camera:ViewportPointToRay(centro.X, centro.Y)
	
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		local excluir = {}
		local personagem = player.Character
		if personagem then
			table.insert(excluir, personagem)
		end
		local cameraObj = workspace:FindFirstChildOfClass("Camera")
		if cameraObj then
			table.insert(excluir, cameraObj)
		end
		params.FilterDescendantsInstances = excluir
	
		local resultado = workspace:Raycast(raio.Origin, raio.Direction * ALCANCE, params)
		if resultado and resultado.Instance:IsA("BasePart") and resultado.Instance ~= workspace.Terrain then
			return resultado.Instance, (resultado.Position - raio.Origin).Magnitude
		end
		return nil, nil
	end
	
	-- liga/desliga: ao ligar, agarra imediatamente o objeto que o Ponteiro está mirando
	local function alternarModo()
		if not ativo then
			local parte, distancia = mirar()
			if parte then
				agarrar(parte)
				distanciaSegurada = distancia
				ativo = true
				botao.Text = "ATIVO"
				botao.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
			end
		else
			ativo = false
			botao.Text = "MOVER"
			botao.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
			soltar()
		end
	end
	
	-- botão MOVER liga/desliga o modo de telecinese
	-- Activated funciona com mouse, toque (celular) e gamepad
	botao.Activated:Connect(alternarModo)
	
	-- tecla T também liga/desliga o modo
	UserInputService.InputBegan:Connect(function(input, processado)
		if processado then return end
		if input.KeyCode == Enum.KeyCode.T then
			alternarModo()
		end
	end)
	
	-- o objeto segurado segue o Ponteiro: flutua na direção que a mira aponta
	RunService.RenderStepped:Connect(function()
		if not (ativo and agarrado) then return end
		if not agarrado.Parent then
			soltar()
			-- reset: objeto sumiu, volta o botão para o estado normal
			ativo = false
			botao.Text = "MOVER"
			botao.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
			return
		end
	
		local centro = ponteiro.AbsolutePosition + ponteiro.AbsoluteSize / 2
		local raio = camera:ViewportPointToRay(centro.X, centro.Y)
		local alvo = raio.Origin + raio.Direction * distanciaSegurada
	
		-- mantém a rotação original do objeto enquanto ele segue a mira
		agarrado:PivotTo(CFrame.new(alvo) * agarrado:GetPivot().Rotation)
		agarrado.AssemblyLinearVelocity = Vector3.zero
	end)
	
end
coroutine.wrap(ZZUY_fake_script)()
local function KIMEB_fake_script() -- Textodecomando.StatusStorege 
	local script = Instance.new('LocalScript', Textodecomando)

	-- StatusStorege: o Texto de comando mostra se a ReplicatedStorege Simulation
	-- esta funcionando no Servidor. Ao localizar a simulacao e o que tem dentro dela,
	-- conecta o RemoteEvent direto no script ControleTelecinese (ConexaoMover) e
	-- NAO LARGA DE JEITO NENHUM. Se nao conseguir pegar de um jeito, tenta de outro,
	-- usando recursos que o proprio Roblox oferece (ChildAdded, busca no jogo inteiro,
	-- ReplicatedStorage) ate o script funcionar.
	
	local Players = game:GetService("Players")
	local ReplicatedStorage = game:GetService("ReplicatedStorage")
	local player = Players.LocalPlayer
	
	local textBox = script.Parent
	local gui = textBox.Parent.Parent -- a ScreenGui
	
	local function setStatus(msg)
		textBox.Text = msg
	end
	
	-- A CONEXAO: um ObjectValue que gruda o RemoteEvent achado direto no
	-- ControleTelecinese. Ele le essa conexao para falar com o servidor.
	local function pegarConexao()
		local conexao = gui:FindFirstChild("ConexaoMover")
		if not conexao then
			conexao = Instance.new("ObjectValue")
			conexao.Name = "ConexaoMover"
			conexao.Parent = gui
		end
		return conexao
	end
	
	-- gruda o RemoteEvent na conexao e nao larga mais
	local function grudarRemoteEvent(remoto, modo)
		local conexao = pegarConexao()
		if conexao.Value ~= remoto then
			conexao.Value = remoto
		end
		gui:SetAttribute("ModoDeConexao", modo)
	end
	
	-- procura a simulacao de varias maneiras diferentes ate achar
	local function acharSimulacao()
		-- maneira 1: caminho direto pela GUI do jogador
		local pg = player:FindFirstChild("PlayerGui")
		local sg = pg and pg:FindFirstChild("ScreenGui")
		local frame = sg and sg:FindFirstChild("Servidor:")
		local tb = frame and frame:FindFirstChild("Texto de comando")
		local comando = tb and tb:FindFirstChild("TextChatCommand")
		local cola = comando and comando:FindFirstChild("RemoteEvent = MoverEvent")
		local simulacao = cola and cola:FindFirstChild("ReplicatedStorege Simulation")
		if simulacao then
			return simulacao, "caminho direto"
		end
	
		-- maneira 2: procurar em toda a PlayerGui
		if pg then
			for _, d in ipairs(pg:GetDescendants()) do
				if d.Name == "ReplicatedStorege Simulation" then
					return d, "busca na PlayerGui"
				end
			end
		end
	
		-- maneira 3: procurar no jogo inteiro
		for _, d in ipairs(game:GetDescendants()) do
			if d.Name == "ReplicatedStorege Simulation" then
				return d, "busca no jogo inteiro"
			end
		end
	
		return nil, nil
	end
	
	-- olha o que tem dentro da simulacao e acha o RemoteEvent
	local function acharRemoteEvent(simulacao)
		if not simulacao then return nil end
		local remoto = simulacao:FindFirstChild("MoverEvento")
		if remoto and remoto:IsA("RemoteEvent") then
			return remoto
		end
		-- procura qualquer RemoteEvent dentro da simulacao
		for _, d in ipairs(simulacao:GetDescendants()) do
			if d:IsA("RemoteEvent") then
				return d
			end
		end
		return nil
	end
	
	-- PLANO B DO ROBLOX: se nao conseguir pegar o RemoteEvent da simulacao,
	-- usa o MoverEvento do ReplicatedStorage (ferramenta nativa do Roblox que
	-- sempre existe no servidor) para o script continuar funcionando
	-- enquanto continua tentando reaver a simulacao
	local function planoBRoblox()
		local remoto = ReplicatedStorage:FindFirstChild("MoverEvento")
		if remoto then
			return remoto, "Plano B: ReplicatedStorage do Roblox"
		end
		return nil, nil
	end
	
	-- vigilancia da Cola: usa o ChildAdded do proprio Roblox para ficar de olho
	-- na simulacao. Se um RemoteEvent novo aparecer dentro dela, gruda na hora
	local function vigiarSimulacao(simulacao)
		simulacao.ChildAdded:Connect(function(filho)
			if filho:IsA("RemoteEvent") then
				grudarRemoteEvent(filho, "ChildAdded da simulacao")
			end
		end)
	end
	
	-- loop principal: tenta ate funcionar e NUNCA larga
	while true do
		local simulacao, modo = acharSimulacao()
		local remoto = acharRemoteEvent(simulacao)
	
		if remoto then
			-- FUNCIONOU: gruda no ControleTelecinese e mostra o status detalhado
			grudarRemoteEvent(remoto, modo)
			vigiarSimulacao(simulacao)
			setStatus("ReplicatedStorege funcionando no Servidor")
			task.wait(1)
			setStatus("ReplicatedStorege funcionando no Servidor | RemoteEvent " .. remoto.Name .. " grudado (achado por: " .. modo .. ")")
	
			-- NAO LARGA: fica grudado; se o RemoteEvent sumir, volta a tentar na hora
			while remoto.Parent do
				task.wait(0.5)
			end
			setStatus("ReplicatedStorege desconectado do Servidor")
			task.wait(1)
		else
			-- NAO ACHOU na simulacao: tenta o Plano B do Roblox para nao parar
			local remotoB, modoB = planoBRoblox()
			if remotoB then
				grudarRemoteEvent(remotoB, modoB)
				setStatus("ReplicatedStorege não localizado no Servidor | Tentando novamente...")
				task.wait(1)
				setStatus("Plano B ativo: " .. modoB .. " | Tentando achar a Simulation novamente...")
				task.wait(1)
			else
				setStatus("ReplicatedStorege não localizado no Servidor")
				task.wait(1)
				setStatus("ReplicatedStorege não localizado no Servidor | Tentando novamente...")
				task.wait(1)
			end
		end
	end
end
coroutine.wrap(KIMEB_fake_script)()
local function QAGPSS_fake_script() -- ScreenGui.AbrirCMD 
	local script = Instance.new('LocalScript', ScreenGui)

	-- AbrirCMD: o chat manda as informacoes para o TextChatCommand, e ele controla o frame 'Servidor:'
	local Players = game:GetService("Players")
	local TextChatService = game:GetService("TextChatService")
	
	local gui = script.Parent
	local frame = gui:FindFirstChild("Servidor:")
	
	if not frame then
		warn("AbrirCMD: frame 'Servidor:' nao encontrado")
		return
	end
	
	local player = Players.LocalPlayer
	
	-- o TextChatCommand fica dentro do TextBox, conectado ao chat mas sem ser comando real
	local textBox = frame:FindFirstChild("Texto de comando")
	local comando = textBox and textBox:FindFirstChild("TextChatCommand")
	if not comando then
		warn("AbrirCMD: TextChatCommand nao encontrado")
		return
	end
	
	local cola = comando:FindFirstChild("RemoteEvent = MoverEvent")
	-- usa a copia do MoverEvento dentro do ReplicatedStorege Simulation (o caminho principal)
	local eventoInterno = nil
	if cola then
		local simulacao = cola:FindFirstChild("ReplicatedStorege Simulation")
		eventoInterno = simulacao and simulacao:FindFirstChild("MoverEvento")
		-- se a copia ainda nao chegou, usa a propria Cola
		if not eventoInterno then
			eventoInterno = cola
		end
	end
	
	-- envia a mensagem do chat para o TextChatCommand (informacao chega nele)
	local function enviarParaComando(texto)
		comando:SetAttribute("UltimaMensagem", texto)
		if eventoInterno then
			eventoInterno:FireServer(texto)
		end
	end
	
	-- o TextChatCommand processa a informacao recebida e age
	local function processar(texto)
		local msg = string.lower(texto)
		-- CMD: abre o frame
		if string.sub(msg, 1, 4) == "cmd:" then
			frame.Visible = true
		-- DMC: fecha o frame
		elseif string.sub(msg, 1, 4) == "dmc:" then
			frame.Visible = false
		end
	end
	
	-- quando a informacao chega no TextChatCommand, ele processa
	comando:GetAttributeChangedSignal("UltimaMensagem"):Connect(function()
		processar(comando:GetAttribute("UltimaMensagem") or "")
	end)
	
	-- escuta as mensagens do chat novo (TextChatService) e repassa para o TextChatCommand
	TextChatService.MessageReceived:Connect(function(mensagem)
		if mensagem.TextSource and mensagem.TextSource.UserId == player.UserId then
			enviarParaComando(mensagem.Text)
		end
	end)
	
	-- compatibilidade com o chat antigo (Legacy)
	player.Chatted:Connect(enviarParaComando)
end
coroutine.wrap(QAGPSS_fake_script)()
