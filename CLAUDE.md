# Sophie Design System

## Overview
Design system scale-ready cho SaaS web app. Đây là source of truth duy nhất cho mọi design decision — từ màu sắc, typography đến component. Mọi sản phẩm đều kéo token từ đây.

## Stack
- **Components**: shadcn/ui (https://ui.shadcn.com) làm base
- **Typography**: Inter Variable (font duy nhất được phép dùng)
- **Token format**: W3C DTCG — dùng `$value` và `$type`

## Naming Convention
**Cấu trúc bắt buộc**: `property/category/variant`

| Phần | Ý nghĩa | Ví dụ |
|------|---------|-------|
| property | Token thuộc loại gì | `color`, `spacing`, `typography`, `radius`, `shadow`, `motion` |
| category | Thuộc nhóm nào | `brand`, `neutral`, `semantic`, `success`, `warning`, `error` |
| variant | Giá trị cụ thể | `500`, `default`, `hover`, `md`, `primary` |

### Ví dụ đặt tên
- `color/brand/500` → #0052FF (màu chủ đạo)
- `color/brand/hover` → trạng thái hover của brand
- `color/neutral/200` → xám nhạt
- `color/semantic/success/default` → màu success
- `spacing/base/4` → 16px
- `typography/body/md` → body medium
- `radius/component/button` → border radius của button

## Design Principles
- **4pt base grid**: Mọi spacing đều là bội số của 4px
- **Semantic over primitive**: Components dùng semantic token, không bao giờ hardcode hex hay primitive trực tiếp
- **Scale-ready**: Token được cấu trúc để support multi-brand, multi-product
- **Font duy nhất**: Inter Variable — không thêm font khác nếu chưa được approve

## Brand
- **Primary color**: `#0052FF` → `color/brand/500`
- **Font**: Inter Variable

## Cấu trúc Token

```
tokens/
├── primitive/       → Giá trị thô (bảng màu, scale kích thước)
│   ├── color.json
│   ├── typography.json
│   ├── spacing.json
│   ├── radius.json
│   ├── shadow.json
│   └── motion.json
└── semantic/        → Tên có ý nghĩa, reference đến primitive
    ├── color.json
    └── typography.json
```

**Primitive** = building blocks (bảng màu brand từ 50–950)
**Semantic** = thứ được dùng trong component (color/brand/hover, color/semantic/background/default)

## Mapping với shadcn/ui
shadcn/ui dùng CSS variables. Mỗi CSS variable của shadcn (`--primary`, `--background`...) phải map đến 1 semantic token tương ứng. Không được viết CSS variable trực tiếp — luôn reference từ token.

## Rules bắt buộc cho Claude
1. **Luôn** follow `property/category/variant` — không exception
2. **Không bao giờ** hardcode hex value trong component, luôn dùng token reference
3. Khi thêm token mới, kiểm tra consistency với scale hiện có trước
4. Primitive token = nguồn, semantic token = thứ được dùng trong component
5. Inter Variable là font duy nhất được phép
6. Brand primary = `#0052FF` = `color/brand/500`
7. Spacing luôn là bội số của 4px
8. Mọi component base từ shadcn/ui — không reinvent từ đầu
