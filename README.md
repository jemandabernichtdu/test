local Tool = script.Parent
local Debris = game:GetService("Debris")

local COOLDOWN = 1
local THROW_SPEED = 65
local THROW_UP = 12
local GROW_TIME = 5

local busy = false

local function createPlant(position)
    local plant = Instance.new("Part")
    plant.Name = "GrowingPlant"
    plant.Anchored = true
    plant.CanCollide = false
    plant.Size = Vector3.new(0.5, 0.5, 0.5)
    plant.Color = Color3.fromRGB(70, 180, 70)
    plant.Material = Enum.Material.Grass
    plant.Position = position
    plant.Parent = workspace

    task.spawn(function()
        for i = 1, 10 do
            plant.Size = Vector3.new(
                0.5 + i * 0.2,
                0.5 + i * 0.4,
                0.5 + i * 0.2
            )
            plant.Position = position + Vector3.new(0, plant.Size.Y / 2, 0)
            task.wait(GROW_TIME / 10)
        end
    end)

    Debris:AddItem(plant, 60)
end

Tool.Activated:Connect(function()
    if busy then return end
    busy = true

    local character = Tool.Parent
    local player = game.Players:GetPlayerFromCharacter(character)
    local root = character:FindFirstChild("HumanoidRootPart")

    if not player or not root then
        busy = false
        return
    end

    local seed = Instance.new("Part")
    seed.Name = "ThrownSeed"
    seed.Shape = Enum.PartType.Ball
    seed.Size = Vector3.new(0.5, 0.5, 0.5)
    seed.Color = Color3.fromRGB(120, 80, 40)
    seed.Material = Enum.Material.SmoothPlastic
    seed.CanCollide = true
    seed.Position = root.Position + root.CFrame.LookVector * 3
    seed.Parent = workspace

    seed.AssemblyLinearVelocity =
        root.CFrame.LookVector * THROW_SPEED
        + Vector3.new(0, THROW_UP, 0)

    local hitConnection

    hitConnection = seed.Touched:Connect(function(hit)
        if hit:IsDescendantOf(character) then return end
        if not seed or not seed.Parent then return end

        if hit:IsA("BasePart") and hit.Anchored then
            local position = seed.Position

            if hitConnection then
                hitConnection:Disconnect()
            end

            seed:Destroy()
            createPlant(position)
        end
    end)

    Debris:AddItem(seed, 8)

    task.wait(COOLDOWN)
    busy = false
end)
