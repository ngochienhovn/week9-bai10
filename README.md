# Bài 10 — Sửa pipeline “đỏ” (Shipping)

## Các lỗi gốc (theo đề) & xử lý

| Lỗi | Vị trí | Nguyên nhân kỹ thuật | Sửa |
|-----|--------|----------------------|-----|
| Không tải được dependency | `pom.xml` (logback) | Phiên bản `9.9.9` **không tồn tại** trên Maven Central | Đổi `logback-classic` **1.4.11** |
| Test JUnit 5 không chạy / build lỗi | `pom.xml` (Surefire) | **Surefire 2.12.4** quá cũ, **không hỗ trợ JUnit Jupiter** mặc định | Nâng **maven-surefire-plugin** (ví dụ **3.2.5**) |
| (Tuỳ môi trường) NPE với `type` | `ShippingCalculator.java` | Gọi `type.equals("EXPRESS")` khi `type == null` | Dùng `"EXPRESS".equals(type)` an toàn hơn |

## Lỗi thứ 4 tự nghĩ (gợi ý cho báo cáo)

Ví dụ: xóa mục `junit-jupiter` trong `pom` → `mvn test` fail vì **không có engine JUnit 5**; chụp log Actions rồi khôi phục.

## Chạy

```bash
chmod +x run.sh
./run.sh
```

Sau khi push lên GitHub, workflow trong `.github/workflows/ci.yml` phải **xanh**.
