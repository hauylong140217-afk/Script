local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Tạo ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MenuGui"
screenGui.Parent = playerGui

-- Tạo Main Frame
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 300, 0, 400)
mainFrame.Position = UDim2.new(0.5, -150, 0.5, -200)
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Thêm corner radius
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = mainFrame

-- Tạo shadow effect
local shadow = Instance.new("ImageLabel")
shadow.Name = "Shadow"
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.Position = UDim2.new(0.5, -160, 0.5, -210)
shadow.AnchorPoint = Vector2.new(0.5, 0.5)
shadow.BackgroundTransparency = 1
shadow.Image = "rbxassetid://1316045217"
shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
shadow.ImageTransparency = 0.8
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 118, 118)
shadow.Parent = screenGui
shadow.ZIndex = -1

-- Tạo Title
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.new(1, 0, 0, 60)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
title.BackgroundTransparency = 0
title.BorderSizePixel = 0
title.Text = "kencute24"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = mainFrame

-- Corner cho title
local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 12)
titleCorner.Parent = title

-- Gradient effect cho title
local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 105, 180)), -- Pink
    ColorSequenceKeypoint.new(1, Color3.fromRGB(147, 112, 219))  -- Purple
})
gradient.Rotation = 45
gradient.Parent = title

-- Tạo container cho buttons
local buttonContainer = Instance.new("Frame")
buttonContainer.Name = "ButtonContainer"
buttonContainer.Size = UDim2.new(1, -40, 1, -100)
buttonContainer.Position = UDim2.new(0, 20, 0, 80)
buttonContainer.BackgroundTransparency = 1
buttonContainer.Parent = mainFrame

-- Tạo UIListLayout cho buttons
local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 10)
listLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
listLayout.VerticalAlignment = Enum.VerticalAlignment.Top
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = buttonContainer

-- Danh sách buttons
local buttons = {
    {Name = "Teleport", Color = Color3.fromRGB(52, 152, 219)},
    {Name = "Speed Boost", Color = Color3.fromRGB(46, 204, 113)},
    {Name = "Fly", Color = Color3.fromRGB(155, 89, 182)},
    {Name = "Settings", Color = Color3.fromRGB(241, 196, 15)},
    {Name = "Close", Color = Color3.fromRGB(231, 76, 60)}
}

-- Tạo các buttons
for i, buttonInfo in ipairs(buttons) do
    local button = Instance.new("TextButton")
    button.Name = buttonInfo.Name
    button.Size = UDim2.new(1, 0, 0, 50)
    button.BackgroundColor3 = buttonInfo.Color
    button.Text = buttonInfo.Name
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.TextSize = 18
    button.Font = Enum.Font.GothamSemibold
    button.AutoButtonColor = false
    button.LayoutOrder = i
    button.Parent = buttonContainer
    
    -- Corner cho button
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 8)
    buttonCorner.Parent = button
    
    -- Animation hover effect
    local function onMouseEnter()
        local tweenInfo = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        local tween = TweenService:Create(button, tweenInfo, {
            BackgroundTransparency = 0.2,
            Size = UDim2.new(1, 10, 0, 55)
        })
        tween:Play()
    end
    
    local function onMouseLeave()
        local tweenInfo = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        local tween = TweenService:Create(button, tweenInfo, {
            BackgroundTransparency = 0,
            Size = UDim2.new(1, 0, 0, 50)
        })
        tween:Play()
    end
    
    local function onButtonClick()
        -- Animation click
        local tweenInfo = TweenInfo.new(0.1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        local tween = TweenService:Create(button, tweenInfo, {
            BackgroundTransparency = 0.5,
            Size = UDim2.new(0.95, 0, 0, 45)
        })
        tween:Play()
        
        tween.Completed:Connect(function()
            local tweenBack = TweenService:Create(button, tweenInfo, {
                BackgroundTransparency = 0,
                Size = UDim2.new(1, 0, 0, 50)
            })
            tweenBack:Play()
        end)
        
        -- Xử lý chức năng cho từng button
        if buttonInfo.Name == "Close" then
            toggleMenu()
        else
            print("Button clicked: " .. buttonInfo.Name)
            -- Thêm chức năng của bạn ở đây
        end
    end
    
    button.MouseEnter:Connect(onMouseEnter)
    button.MouseLeave:Connect(onMouseLeave)
    button.MouseButton1Click:Connect(onButtonClick)
end

-- Biến để theo dõi trạng thái menu
local menuVisible = true

-- Hàm toggle menu
function toggleMenu()
    menuVisible = not menuVisible
    
    local tweenInfo = TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
    
    if menuVisible then
        -- Hiện menu với animation
        mainFrame.Visible = true
        local tween = TweenService:Create(mainFrame, tweenInfo, {
            Size = UDim2.new(0, 300, 0, 400),
            Position = UDim2.new(0.5, -150, 0.5, -200)
        })
        tween:Play()
    else
        -- Ẩn menu với animation
        local tween = TweenService:Create(mainFrame, tweenInfo, {
            Size = UDim2.new(0, 0, 0, 0),
            Position = UDim2.new(0.5, 0, 0.5, 0)
        })
        tween:Play()
        
        tween.Completed:Connect(function()
            mainFrame.Visible = false
        end)
    end
end

-- Toggle menu với phím M
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.M then
        toggleMenu()
    end
end)

-- Animation float cho title
local connection
connection = RunService.Heartbeat:Connect(function(delta)
    local time = tick()
    local yOffset = math.sin(time * 2) * 3
    title.Position = UDim2.new(0, 0, 0, yOffset)
end)

-- Pulse animation cho title
local function pulseTitle()
    while true do
        local tweenInfo = TweenInfo.new(1, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
        local tween1 = TweenService:Create(title, tweenInfo, {
            TextTransparency = 0.3
        })
        local tween2 = TweenService:Create(title, tweenInfo, {
            TextTransparency = 0
        })
        
        tween1:Play()
        tween1.Completed:Wait()
        tween2:Play()
        tween2.Completed:Wait()
    end
end

-- Bắt đầu pulse animation
coroutine.wrap(pulseTitle)()
```

## Tính năng của script:

1. **Title "kencute24"** với:
   - Gradient màu hồng và tím
   - Animation float (trôi nổi)
   - Pulse effect (nhấp nháy)

2. **5 buttons** với các màu khác nhau:
   - Teleport (xanh dương)
   - Speed Boost (xanh lá)
   - Fly (tím)
   - Settings (vàng)
   - Close (đỏ)

3. **Animation effects**:
   - Hover animation cho buttons
   - Click animation
   - Open/close menu với tween
   - Shadow effect

4. **Điều khiển**:
   - Nhấn **M** để mở/đóng menu
   - Click button Close để đóng menu

## Cách sử dụng:
- Đặt script trong **LocalScript** trong **StarterPlayerScripts**
- Nhấn **M** để toggle menu
- Customize các chức năng cho từng button trong phần `onButtonClick`

Bạn có thể thay đổi màu sắc, kích thước, và thêm các chức năng khác cho từng button theo ý muốn!
