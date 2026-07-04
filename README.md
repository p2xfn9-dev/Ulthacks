local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "CoolUI"
gui.ResetOnSpawn = false
gui.Parent = PlayerGui

-- Main Window
local main = Instance.new("Frame")
main.Size = UDim2.fromScale(0.45,0.38)
main.Position = UDim2.fromScale(0.275,0.3)
main.BackgroundColor3 = Color3.fromRGB(25,25,30)
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner",main).CornerRadius = UDim.new(0,18)

local stroke = Instance.new("UIStroke")
stroke.Parent = main
stroke.Color = Color3.fromRGB(0,170,255)
stroke.Thickness = 2

local gradient = Instance.new("UIGradient")
gradient.Parent = main
gradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0,Color3.fromRGB(40,40,45)),
    ColorSequenceKeypoint.new(1,Color3.fromRGB(20,20,25))
}

-- Title
local title = Instance.new("TextLabel")
title.Parent = main
title.Size = UDim2.new(1,0,0.15,0)
title.BackgroundTransparency = 1
title.Text = "⚡ Ultimate UI"
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.TextColor3 = Color3.new(1,1,1)

-- Close Button
local close = Instance.new("TextButton")
close.Parent = main
close.Size = UDim2.fromScale(.12,.12)
close.Position = UDim2.fromScale(.86,.02)
close.Text = "✕"
close.Font = Enum.Font.GothamBold
close.TextScaled = true
close.BackgroundColor3 = Color3.fromRGB(255,70,70)
close.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner",close).CornerRadius = UDim.new(1,0)

-- Fly Button (connect to your own fly system)
local fly = Instance.new("TextButton")
fly.Parent = main
fly.Size = UDim2.fromScale(.8,.18)
fly.Position = UDim2.fromScale(.1,.3)
fly.Text = "🕊 Fly"
fly.Font = Enum.Font.GothamBold
fly.TextScaled = true
fly.BackgroundColor3 = Color3.fromRGB(0,170,255)
fly.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner",fly).CornerRadius = UDim.new(0,14)

fly.MouseButton1Click:Connect(function()
	print("Fly button pressed.")
	-- Connect this to your own game's fly mechanic.
end)

-- Reopen Button
local open = Instance.new("TextButton")
open.Parent = gui
open.Size = UDim2.fromScale(.12,.08)
open.Position = UDim2.fromScale(.02,.4)
open.Text = "⚡"
open.Visible = false
open.TextScaled = true
open.Font = Enum.Font.GothamBold
open.BackgroundColor3 = Color3.fromRGB(0,170,255)
open.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner",open).CornerRadius = UDim.new(1,0)

close.MouseButton1Click:Connect(function()
	TweenService:Create(main,TweenInfo.new(.25),{
		Size=UDim2.fromScale(.01,.01),
		BackgroundTransparency=1
	}):Play()
	task.wait(.25)
	main.Visible=false
	open.Visible=true
end)

open.MouseButton1Click:Connect(function()
	main.Visible=true
	main.Size=UDim2.fromScale(.01,.01)
	main.BackgroundTransparency=1

	TweenService:Create(main,TweenInfo.new(.25),{
		Size=UDim2.fromScale(.45,.38),
		BackgroundTransparency=0
	}):Play()

	open.Visible=false
end)

-- Dragging
local dragging=false
local dragStart
local startPos

local function update(input)
	local delta=input.Position-dragStart
	main.Position=UDim2.new(
		startPos.X.Scale,startPos.X.Offset+delta.X,
		startPos.Y.Scale,startPos.Y.Offset+delta.Y
	)
end

title.InputBegan:Connect(function(input)
	if input.UserInputType==Enum.UserInputType.MouseButton1
	or input.UserInputType==Enum.UserInputType.Touch then
		dragging=true
		dragStart=input.Position
		startPos=main.Position

		input.Changed:Connect(function()
			if input.UserInputState==Enum.UserInputState.End then
				dragging=false
			end
		end)
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and
	(input.UserInputType==Enum.UserInputType.MouseMovement
	or input.UserInputType==Enum.UserInputType.Touch) then
		update(input)
	end
end)
