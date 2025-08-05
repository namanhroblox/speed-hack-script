-- Đặt script này vào StarterPlayerScripts hoặc StarterCharacterScripts

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local speedBoost = 100 -- Tốc độ mong muốn, mặc định của Roblox là 16

-- Chờ nhân vật được load
player.CharacterAdded:Connect(function(character)
	local humanoid = character:WaitForChild("Humanoid")
	humanoid.WalkSpeed = speedBoost
end)

-- Nếu nhân vật đã có sẵn thì áp dụng luôn
if player.Character then
	local humanoid = player.Character:FindFirstChild("Humanoid")
	if humanoid then
		humanoid.WalkSpeed = speedBoost
	end
end
