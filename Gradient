-- Gradient Color Changer
-- StarterPlayer > StarterPlayerScripts

local function gradient()
	return ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 0, 0)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 255, 255))
	})
end

local function apply(obj)
	if obj:IsA("ParticleEmitter") then
		obj.Color = gradient()

	elseif obj:IsA("Beam") then
		obj.Color = gradient()

	elseif obj:IsA("Trail") then
		obj.Color = gradient()
	end
end

-- Bereits vorhandene Objekte
for _, obj in ipairs(workspace:GetDescendants()) do
	apply(obj)
end

-- Neu erstellte Objekte automatisch ändern
workspace.DescendantAdded:Connect(function(obj)
	task.wait()
	apply(obj)
end)

game:GetService("StarterGui"):SetCore("SendNotification", {
	Title = "Particle Gradient";
	Text = "Black → Purple gradient applied!";
	Duration = 1.5;
	Button1 = "OK";
})
