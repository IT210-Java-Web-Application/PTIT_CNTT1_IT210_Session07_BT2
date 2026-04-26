# Vấn đề thiết kế

Controller đang vi phạm:

## 1. DRY (Don't Repeat Yourself)
- Lặp lại 3 lần:
  model.addAttribute("categories", ...)

## 2. Maintainability kém
- Nếu sửa categories → phải sửa nhiều nơi
- Dễ thiếu sót → bug

## 3. Scalability
- Nếu có 20 page → lặp 20 lần

---

# Giải pháp

Dùng @ModelAttribute (method-level)

=> Inject data tự động vào tất cả method trong controller