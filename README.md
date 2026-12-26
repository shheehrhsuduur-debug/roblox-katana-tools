# roblox-katana-tools
--!strict

local CombatConfig = {}

CombatConfig.Attack = {
	LightCooldown = 0.35,
	HeavyCooldown = 1.15,
	ComboWindow = 0.85,
	MaxRangeStuds = 7.5,
}

CombatConfig.Gamepad = {
	LightAttack = Enum.KeyCode.ButtonX,
	HeavyAttack = Enum.KeyCode.ButtonY,
	Dash = Enum.KeyCode.ButtonB,
	Block = Enum.KeyCode.ButtonL1,
}

CombatConfig.Audio = {
	DefaultMasterVolume = 0.8,
	DefaultSfxVolume = 0.9,
}

return CombatConfig
