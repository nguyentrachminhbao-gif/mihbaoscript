---------------------------------------------------------------------------
-- Chức năng 2: Fix Lag (Ẩn Map, Tối ưu FPS nhưng vẫn giữ nguyên mặt đất)
---------------------------------------------------------------------------
MainTab:AddButton({
    Name = "Fix Lag (Ẩn Map, Tăng FPS)",
    Callback = function()
        -- 1. Làm tàng hình toàn bộ map, xóa texture nhưng giữ lại độ cứng
        for _, v in pairs(workspace:GetDescendants()) do
            -- Kiểm tra nếu là các khối vật thể và không nằm trong nhân vật/quái
            if v:IsA("BasePart") and not v.Parent:FindFirstChild("Humanoid") then
                -- Làm tàng hình hoàn toàn (để chỉ thấy bầu trời)
                v.Transparency = 1
                -- Tắt đổ bóng để giảm tải đồ họa
                v.CastShadow = false
                -- LƯU Ý: Không đụng tới v.CanCollide để mặt đất vẫn cứng, giúp Auto Farm không bị lọt map
                
            -- Xóa các hình ảnh dán trên tường/đất
            elseif v:IsA("Decal") or v:IsA("Texture") then
                v:Destroy()
            end
        end

        -- 2. Xóa các hiệu ứng ánh sáng, mây mù không cần thiết
        game.Lighting.GlobalShadows = false -- Tắt bóng đổ toàn cục
        game.Lighting.FogEnd = 9e9 -- Xóa sương mù
        
        for _, effect in pairs(game.Lighting:GetDescendants()) do
            if effect:IsA("Atmosphere") or effect:IsA("BloomEffect") or effect:IsA("BlurEffect") or effect:IsA("SunRaysEffect") or effect:IsA("DepthOfFieldEffect") then
                effect:Destroy()
            end
        end

        -- Thông báo khi hoàn tất
        OrionLib:MakeNotification({
            Name = "Thành công!",
            Content = "Đã tàng hình map và tối ưu đồ họa. Bạn có thể bật Auto Farm bình thường!",
            Image = "rbxassetid://4483345998",
            Time = 4
        })
    end    
})
