# Bài 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án lựa chọn
**Đáp án:** Phương án B.

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B tuân thủ chặt chẽ các nguyên tắc Prompt Engineering dành cho việc kiểm thử logic và viết Test Case:

*   **Xác định vai trò rõ ràng (Role-playing):** Việc gán vai trò "Senior QA Engineer" giúp AI ưu tiên các tiêu chuẩn, best practice và tư duy bao quát (edge cases) của một chuyên gia kiểm thử thay vì chỉ viết code hời hợt.
*   **Chỉ định cụ thể công cụ và kỹ thuật (Framework/Technique):** Yêu cầu bắt buộc sử dụng "JUnit 5", "Assertions" và đặc biệt là "Parameterized Test (`@ParameterizedTest`, `@ValueSource`)". Điều này đảm bảo mã nguồn đầu ra gọn gàng, tránh việc AI sinh ra hàng tá hàm `@Test` lặp đi lặp lại một cách thủ công (Code Smell).
*   **Liệt kê tường minh các trường hợp biên (Edge Cases):** Prompt B không để AI phải tự đoán. Nó liệt kê chi tiết mọi trường hợp cần kiểm thử: từ null, rỗng, khoảng trắng, vượt giới hạn độ dài (7 và 21), cho đến thiếu từng loại ký tự (thiếu hoa, thiếu thường, thiếu số, thiếu ký tự đặc biệt). Điều này đảm bảo độ phủ mã (Code Coverage) đạt mức tối đa.

## 3. Phân tích lý do loại trừ các phương án còn lại
*   **Phương án A:** 
    *   **Nhược điểm:** Quá chung chung ("hợp lệ và không hợp lệ").
    *   **Hậu quả:** AI sẽ thường chỉ sinh ra 2-3 test case cơ bản (Happy path), bỏ qua rất nhiều trường hợp biên quan trọng (như null, chuỗi chỉ có khoảng trắng, biên độ dài 8 và 20). Không yêu cầu dùng Parameterized Test nên code sinh ra có thể rất dài dòng, lặp lặp.
*   **Phương án C:**
    *   **Nhược điểm:** Tư duy sai lệch về kỹ thuật phần mềm.
    *   **Hậu quả:** Việc viết regex ngắn hơn không hề thay thế được nhu cầu phải có Unit Test. Ngược lại, Regex càng ngắn, càng phức tạp thì càng dễ ẩn chứa lỗi ngầm (Bug) và càng cần Test Case để xác minh tính đúng đắn. Việc yêu cầu "không phải viết unit test" là vi phạm nghiêm trọng quy trình đảm bảo chất lượng phần mềm.

## 4. Mã nguồn JUnit 5 test class do AI sinh ra (Dựa trên Phương án B)

Dưới đây là mã nguồn Unit Test do AI sinh ra, mô phỏng đúng yêu cầu kiểm thử toàn diện bằng Parameterized Test:

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

@DisplayName("Kiểm thử độ mạnh mật khẩu - PasswordValidatorTest")
class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @Test
    @DisplayName("Kiểm thử Happy Path: Mật khẩu hợp lệ và đúng biên độ dài")
    void testValidPassword() {
        // Mật khẩu điển hình đủ điều kiện
        assertTrue(validator.isValid("StrongP@ssw0rd")); 
        
        // Cận biên dưới (chính xác 8 ký tự)
        assertTrue(validator.isValid("Aa1@abcd")); 
        
        // Cận biên trên (chính xác 20 ký tự)
        assertTrue(validator.isValid("A1@a5678901234567890")); 
    }

    @ParameterizedTest(name = "Lỗi: Mật khẩu là [{0}] (null, rỗng hoặc khoảng trắng)")
    @NullAndEmptySource
    @ValueSource(strings = {"   ", "\t", "\n"})
    void testPassword_NullEmptyOrWhitespace(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest(name = "Lỗi: Mật khẩu vi phạm độ dài [{0}]")
    @ValueSource(strings = {
            "Aa1@abc",                // Chỉ có 7 ký tự (dưới biên)
            "A1@a56789012345678901"   // Có 21 ký tự (vượt biên trên)
    })
    void testPassword_InvalidLength(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest(name = "Lỗi: Mật khẩu thiếu thành phần bắt buộc [{0}]")
    @ValueSource(strings = {
            "strongp@ssw0rd", // Thiếu chữ hoa (Uppercase)
            "STRONGP@SSW0RD", // Thiếu chữ thường (Lowercase)
            "StrongP@ssword", // Thiếu chữ số (Digit)
            "StrongPassw0rd"  // Thiếu ký tự đặc biệt (Special character)
    })
    void testPassword_MissingRequiredComponents(String password) {
        assertFalse(validator.isValid(password));
    }
}
```
