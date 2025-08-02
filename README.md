local p = game:GetService("Players").LocalPlayer
repeat wait() until p.Character and p.Character:FindFirstChild("HumanoidRootPart")
local c = p.Character

function tpTo(d)
    if c and c:FindFirstChild("HumanoidRootPart") then
        pcall(function()
            c:MoveTo(d.Position)
        end)
    end
end

task.spawn(function()
    while wait(1) do
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("Part") and (v.Name:lower():find("diamond") or v.Name:lower():find("gem")) then
                tpTo(v)
                wait(0.5)
            end
        end
    end
end)
