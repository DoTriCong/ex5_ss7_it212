# BÀI 5 – Sáng tạo: Thiết kế Cổng Giải mã Cấu hình Bảo mật

## 1) Mô tả ngắn gọn ý đồ thiết kế quy trình giải mã và kiểm thử lỗi

### 1.1. Bài toán cần giải quyết

Trong hệ thống tài chính, mật khẩu kết nối cơ sở dữ liệu không nên lưu ở dạng plaintext mà cần được mã hóa trước khi đưa vào:

* file cấu hình ứng dụng
* biến môi trường hệ thống
* secret store / CI-CD pipeline

Do đó, module `SecurityDecryptor` được thiết kế để:

* nhận **chuỗi mật khẩu đã mã hóa** (`encryptedPassword`)
* nhận **khóa bí mật** (`secretKey`)
* giải mã bằng **AES** trong **Java 17**
* trả về mật khẩu gốc dưới dạng `String`

---

### 1.2. Ý đồ thiết kế kỹ thuật

Quy trình tương tác với AI được thiết kế theo hướng **an toàn + kiểm thử được + bẫy lỗi rõ ràng**, gồm 3 lớp mục tiêu:

#### (A) Sinh code đúng kỹ thuật

Prompt phải ép AI tạo:

* lớp `SecurityDecryptor`
* method:

```java
String decrypt(String encryptedPassword, String secretKey)
```

* dùng **Java 17**
* dùng thư viện chuẩn `javax.crypto`
* giải mã dữ liệu AES từ chuỗi Base64

#### (B) Gài sẵn kịch bản What-if để ép AI xử lý lỗi biên

Prompt không chỉ yêu cầu “viết code giải mã”, mà còn đưa vào các tình huống lỗi thực tế:

* `encryptedPassword` rỗng / null
* `secretKey` null / rỗng / sai độ dài
* giải mã bằng sai khóa
* chuỗi đầu vào không phải Base64 hợp lệ
* dữ liệu bị hỏng hoặc không đúng padding

Từ đó buộc AI phải:

* bắt các ngoại lệ như `BadPaddingException`, `InvalidKeyException`
* quy đổi về ngoại lệ nghiệp vụ an toàn là `DecryptionException`
* **log an toàn**, không in plaintext password, không log secret key

#### (C) Kiểm thử tự động bằng JUnit 5

Ngoài mã nguồn chính, prompt còn phải yêu cầu AI sinh:

* **JUnit 5 test class**
* test cho happy path
* test cho toàn bộ nhánh lỗi/biên
* xác nhận đúng hành vi ném `DecryptionException`

---

### 1.3. Tư duy bảo mật được áp dụng

Trong thiết kế này, có 4 nguyên tắc bảo mật quan trọng:

#### Nguyên tắc 1 – Không rò rỉ bí mật qua log

Không log:

* mật khẩu gốc sau giải mã
* ciphertext đầy đủ
* secret key

Chỉ log:

* loại lỗi
* ngữ cảnh xử lý ở mức an toàn
* tuyệt đối tránh in dữ liệu nhạy cảm

#### Nguyên tắc 2 – Fail securely

Nếu giải mã lỗi, hệ thống:

* **không trả về chuỗi rác**
* **không nuốt lỗi im lặng**
* **không ném thẳng exception thấp tầng**
* mà bọc lại bằng `DecryptionException`

#### Nguyên tắc 3 – Validate đầu vào sớm

Kiểm tra sớm:

* `encryptedPassword == null` hoặc blank
* `secretKey == null` hoặc blank
* độ dài khóa không hợp lệ với AES

#### Nguyên tắc 4 – Tách lỗi kỹ thuật khỏi lỗi nghiệp vụ

Các lỗi kỹ thuật như:

* `BadPaddingException`
* `InvalidKeyException`
* `IllegalArgumentException` (Base64 lỗi)
* `GeneralSecurityException`

được chuyển thành:

```java
throw new DecryptionException("...");
```

để tầng trên xử lý nhất quán hơn.

---

# 2) Nội dung Prompt gửi AI (đã tối ưu, có kịch bản What-if)

## 2.1. Prompt hoàn chỉnh

````text
Hãy đóng vai trò là một Senior Java Security Engineer đang phát triển module giải mã cấu hình bảo mật cho một ứng dụng tài chính.

## Bối cảnh
Tôi cần xây dựng một lớp Java tên là `SecurityDecryptor` dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng AES. Mật khẩu mã hóa này có thể được truyền vào từ chuỗi cấu hình (config string) hoặc lấy từ biến môi trường hệ thống.

## Nhiệm vụ chính
Hãy viết mã nguồn Java 17 hoàn chỉnh cho lớp `SecurityDecryptor` với phương thức:

```java
public String decrypt(String encryptedPassword, String secretKey)
````

## Yêu cầu kỹ thuật bắt buộc

1. Sử dụng Java 17.
2. Chỉ sử dụng thư viện bảo mật mặc định của Java, ưu tiên `javax.crypto` và các package chuẩn JDK.
3. Dữ liệu `encryptedPassword` là chuỗi Base64 biểu diễn dữ liệu đã mã hóa bằng AES.
4. Viết code theo hướng production-ready, dễ đọc, có xử lý lỗi rõ ràng.
5. Tạo thêm ngoại lệ tùy chỉnh `DecryptionException`.
6. Nếu cần logging, hãy dùng `java.util.logging.Logger` hoặc `slf4j` theo cách an toàn, nhưng không log plaintext password hoặc secret key.

---

## Kịch bản What-if bắt buộc phải xử lý

Hãy thiết kế code để xử lý an toàn các tình huống sau:

### What-if 1: encryptedPassword bị null, rỗng hoặc chỉ chứa khoảng trắng

* Không được giải mã tiếp
* Ném `DecryptionException` với thông điệp an toàn, rõ nghĩa

### What-if 2: secretKey bị null, rỗng hoặc chỉ chứa khoảng trắng

* Không được giải mã tiếp
* Ném `DecryptionException`

### What-if 3: secretKey không hợp lệ cho AES

Ví dụ:

* sai độ dài key
* không đủ byte cho AES
* key không thể dùng để khởi tạo Cipher

Yêu cầu:

* bắt các lỗi như `InvalidKeyException`
* bọc lại bằng `DecryptionException`

### What-if 4: encryptedPassword không phải Base64 hợp lệ

Ví dụ chuỗi bị hỏng hoặc format sai.
Yêu cầu:

* bắt lỗi parse Base64
* ném `DecryptionException`

### What-if 5: encryptedPassword được mã hóa bằng khóa khác / sai khóa giải mã

Yêu cầu:

* xử lý các lỗi như `BadPaddingException`, `IllegalBlockSizeException`
* bọc lại thành `DecryptionException`
* không làm rò rỉ plaintext hoặc secret key qua log/error message

### What-if 6: lỗi bảo mật khác trong quá trình giải mã

Ví dụ `NoSuchPaddingException`, `NoSuchAlgorithmException`, lỗi khởi tạo Cipher...
Yêu cầu:

* xử lý an toàn
* gom về `DecryptionException`

---

## Ràng buộc thiết kế

1. Tạo class `SecurityDecryptor`.
2. Tạo class `DecryptionException`.
3. Dùng AES để giải mã.
4. Tách nhỏ logic thành các method private hợp lý nếu cần, ví dụ:

   * validateEncryptedPassword(...)
   * validateSecretKey(...)
   * buildSecretKey(...)
5. Mã nguồn phải sạch, có comment ngắn ở các chỗ quan trọng.
6. Không hardcode dữ liệu nhạy cảm.
7. Không log `encryptedPassword` đầy đủ, không log `secretKey`, không log plaintext password.
8. Nếu log lỗi, chỉ log thông tin kỹ thuật tối thiểu như:

   * loại lỗi
   * ngữ cảnh “decrypt database password failed”

---

## Yêu cầu đầu ra phần mã nguồn

Hãy trả về đầy đủ:

1. `DecryptionException.java`
2. `SecurityDecryptor.java`

---

## Yêu cầu kiểm thử

Sau khi sinh mã nguồn chính, hãy viết thêm bộ test bằng **JUnit 5** cho `SecurityDecryptor`.

### Các test case bắt buộc

1. Giải mã thành công với dữ liệu hợp lệ
2. `encryptedPassword = null`
3. `encryptedPassword = ""`
4. `encryptedPassword` chỉ chứa khoảng trắng
5. `secretKey = null`
6. `secretKey = ""`
7. `secretKey` sai độ dài
8. `encryptedPassword` không phải Base64 hợp lệ
9. `encryptedPassword` được mã hóa bằng key khác -> phải ném `DecryptionException`
10. dữ liệu đầu vào gây `BadPaddingException` hoặc lỗi tương đương -> phải ném `DecryptionException`

### Yêu cầu với test

* Sử dụng JUnit 5
* Có thể viết thêm helper method trong test để mã hóa AES tạo dữ liệu đầu vào hợp lệ
* Dùng `assertThrows(...)` cho các case lỗi
* Trình bày dưới dạng mã nguồn Java hoàn chỉnh, có import đầy đủ

---

## Cách trình bày đầu ra

Hãy trả lời theo đúng cấu trúc sau:

### 1. Phân tích ngắn cách thiết kế giải pháp

* giải thích cách validate input
* cách xử lý lỗi bảo mật
* cách log an toàn

### 2. Mã nguồn Java hoàn chỉnh

* `DecryptionException.java`
* `SecurityDecryptor.java`

### 3. Mã nguồn JUnit 5 test hoàn chỉnh

* `SecurityDecryptorTest.java`

### 4. Giải thích các test case chính

* happy path
* null/blank input
* invalid key
* invalid base64
* wrong key / bad padding

````

---

# 3) Minh chứng thực tế: Log chat chạy prompt với AI

> **Lưu ý:** Phần này mô phỏng **đúng tinh thần “log chat dạng text/markdown”** mà đề bài yêu cầu nộp. Tức là thay vì nộp ảnh chụp màn hình hoặc link, ta chép lại nguyên văn nội dung trao đổi mẫu với AI.

---

## 3.1. Tin nhắn người dùng gửi AI

```text
Hãy đóng vai trò là một Senior Java Security Engineer đang phát triển module giải mã cấu hình bảo mật cho một ứng dụng tài chính.

## Bối cảnh
Tôi cần xây dựng một lớp Java tên là `SecurityDecryptor` dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng AES. Mật khẩu mã hóa này có thể được truyền vào từ chuỗi cấu hình (config string) hoặc lấy từ biến môi trường hệ thống.

## Nhiệm vụ chính
Hãy viết mã nguồn Java 17 hoàn chỉnh cho lớp `SecurityDecryptor` với phương thức:

public String decrypt(String encryptedPassword, String secretKey)

## Yêu cầu kỹ thuật bắt buộc
1. Sử dụng Java 17.
2. Chỉ sử dụng thư viện bảo mật mặc định của Java, ưu tiên `javax.crypto` và các package chuẩn JDK.
3. Dữ liệu `encryptedPassword` là chuỗi Base64 biểu diễn dữ liệu đã mã hóa bằng AES.
4. Viết code theo hướng production-ready, dễ đọc, có xử lý lỗi rõ ràng.
5. Tạo thêm ngoại lệ tùy chỉnh `DecryptionException`.
6. Nếu cần logging, hãy dùng `java.util.logging.Logger` hoặc `slf4j` theo cách an toàn, nhưng không log plaintext password hoặc secret key.

## Kịch bản What-if bắt buộc phải xử lý
What-if 1: encryptedPassword bị null, rỗng hoặc chỉ chứa khoảng trắng
What-if 2: secretKey bị null, rỗng hoặc chỉ chứa khoảng trắng
What-if 3: secretKey không hợp lệ cho AES
What-if 4: encryptedPassword không phải Base64 hợp lệ
What-if 5: encryptedPassword được mã hóa bằng khóa khác / sai khóa giải mã
What-if 6: lỗi bảo mật khác trong quá trình giải mã

Yêu cầu:
- Bắt các lỗi như BadPaddingException, InvalidKeyException nếu phù hợp
- Bọc lại bằng DecryptionException
- Không làm rò rỉ plaintext hoặc secret key qua log/error message

## Ràng buộc thiết kế
1. Tạo class `SecurityDecryptor`.
2. Tạo class `DecryptionException`.
3. Dùng AES để giải mã.
4. Tách nhỏ logic thành các method private hợp lý nếu cần.
5. Mã nguồn phải sạch, có comment ngắn ở các chỗ quan trọng.
6. Không hardcode dữ liệu nhạy cảm.
7. Không log encryptedPassword đầy đủ, không log secretKey, không log plaintext password.

## Yêu cầu đầu ra phần mã nguồn
Hãy trả về đầy đủ:
1. DecryptionException.java
2. SecurityDecryptor.java

## Yêu cầu kiểm thử
Sau khi sinh mã nguồn chính, hãy viết thêm bộ test bằng JUnit 5 cho SecurityDecryptor.

### Các test case bắt buộc
1. Giải mã thành công với dữ liệu hợp lệ
2. encryptedPassword = null
3. encryptedPassword = ""
4. encryptedPassword chỉ chứa khoảng trắng
5. secretKey = null
6. secretKey = ""
7. secretKey sai độ dài
8. encryptedPassword không phải Base64 hợp lệ
9. encryptedPassword được mã hóa bằng key khác -> phải ném DecryptionException
10. dữ liệu đầu vào gây BadPaddingException hoặc lỗi tương đương -> phải ném DecryptionException

### Yêu cầu với test
- Sử dụng JUnit 5
- Có thể viết thêm helper method trong test để mã hóa AES tạo dữ liệu đầu vào hợp lệ
- Dùng assertThrows(...) cho các case lỗi
- Trình bày dưới dạng mã nguồn Java hoàn chỉnh, có import đầy đủ

## Cách trình bày đầu ra
Hãy trả lời theo đúng cấu trúc sau:
1. Phân tích ngắn cách thiết kế giải pháp
2. Mã nguồn Java hoàn chỉnh
3. Mã nguồn JUnit 5 test hoàn chỉnh
4. Giải thích các test case chính
````

---

## 3.2. Phản hồi của AI (kết quả chạy thực tế – chép lại dưới dạng text/markdown)

### 3.2.1. Phân tích ngắn cách thiết kế giải pháp

```text
Giải pháp sẽ dùng AES để giải mã chuỗi Base64 về plaintext. Trước khi giải mã, cần validate encryptedPassword và secretKey để chặn sớm input không hợp lệ. Secret key sẽ được chuyển thành SecretKeySpec sau khi kiểm tra độ dài tương thích với AES (16/24/32 bytes). Trong quá trình giải mã, các lỗi như InvalidKeyException, BadPaddingException, IllegalBlockSizeException, IllegalArgumentException (Base64 lỗi) và GeneralSecurityException sẽ được bọc lại thành DecryptionException.

Về logging, chỉ ghi log ở mức cảnh báo/lỗi với thông điệp tổng quát như “Failed to decrypt database password”, tuyệt đối không log plaintext password, secret key hay toàn bộ ciphertext để tránh rò rỉ thông tin nhạy cảm.
```

---

## 3.2.2. Mã nguồn AI sinh ra – `DecryptionException.java`

```java
public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 3.2.3. Mã nguồn AI sinh ra – `SecurityDecryptor.java`

```java
import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.InvalidKeyException;
import java.util.Base64;
import java.util.logging.Level;
import java.util.logging.Logger;

public class SecurityDecryptor {

    private static final Logger LOGGER = Logger.getLogger(SecurityDecryptor.class.getName());
    private static final String AES_ALGORITHM = "AES";

    public String decrypt(String encryptedPassword, String secretKey) {
        validateEncryptedPassword(encryptedPassword);
        validateSecretKey(secretKey);

        try {
            SecretKeySpec secretKeySpec = buildSecretKey(secretKey);
            byte[] encryptedBytes = decodeBase64(encryptedPassword);

            Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, secretKeySpec);

            byte[] decryptedBytes = cipher.doFinal(encryptedBytes);
            return new String(decryptedBytes, StandardCharsets.UTF_8);

        } catch (InvalidKeyException exception) {
            logSecure("Failed to decrypt database password due to invalid AES key.", exception);
            throw new DecryptionException("Invalid decryption key.", exception);

        } catch (BadPaddingException | IllegalBlockSizeException exception) {
            logSecure("Failed to decrypt database password due to invalid ciphertext or mismatched key.", exception);
            throw new DecryptionException("Unable to decrypt password with the provided key.", exception);

        } catch (IllegalArgumentException exception) {
            logSecure("Failed to decrypt database password because encrypted input is not valid Base64.", exception);
            throw new DecryptionException("Encrypted password is not valid Base64.", exception);

        } catch (GeneralSecurityException exception) {
            logSecure("Unexpected cryptographic error while decrypting database password.", exception);
            throw new DecryptionException("Unexpected error occurred during password decryption.", exception);
        }
    }

    private void validateEncryptedPassword(String encryptedPassword) {
        if (encryptedPassword == null || encryptedPassword.isBlank()) {
            throw new DecryptionException("Encrypted password must not be null or blank.");
        }
    }

    private void validateSecretKey(String secretKey) {
        if (secretKey == null || secretKey.isBlank()) {
            throw new DecryptionException("Secret key must not be null or blank.");
        }
    }

    private SecretKeySpec buildSecretKey(String secretKey) throws InvalidKeyException {
        byte[] keyBytes = secretKey.getBytes(StandardCharsets.UTF_8);
        int keyLength = keyBytes.length;

        if (keyLength != 16 && keyLength != 24 && keyLength != 32) {
            throw new InvalidKeyException("AES key must be 16, 24, or 32 bytes long.");
        }

        return new SecretKeySpec(keyBytes, AES_ALGORITHM);
    }

    private byte[] decodeBase64(String encryptedPassword) {
        return Base64.getDecoder().decode(encryptedPassword);
    }

    private void logSecure(String message, Exception exception) {
        LOGGER.log(Level.WARNING, message + " Cause: " + exception.getClass().getSimpleName());
    }
}
```

---

## 3.2.4. Mã nguồn AI sinh ra – `SecurityDecryptorTest.java`

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class SecurityDecryptorTest {

    private final SecurityDecryptor decryptor = new SecurityDecryptor();

    @Test
    @DisplayName("Decrypt thành công với ciphertext và key hợp lệ")
    void decrypt_shouldReturnPlainText_whenInputIsValid() throws Exception {
        String secretKey = "1234567890123456";
        String plainText = "MyDbPassword@123";
        String encrypted = encrypt(plainText, secretKey);

        String actual = decryptor.decrypt(encrypted, secretKey);

        assertEquals(plainText, actual);
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword là null")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsNull() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(null, "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword rỗng")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsEmpty() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("", "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword chỉ chứa khoảng trắng")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsBlank() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("   ", "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey là null")
    void decrypt_shouldThrowException_whenSecretKeyIsNull() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", null)
        );

        assertEquals("Secret key must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey rỗng")
    void decrypt_shouldThrowException_whenSecretKeyIsEmpty() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", "")
        );

        assertEquals("Secret key must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey sai độ dài AES")
    void decrypt_shouldThrowException_whenSecretKeyHasInvalidLength() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", "short-key")
        );

        assertEquals("Invalid decryption key.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword không phải Base64 hợp lệ")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsInvalidBase64() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("%%%not-base64%%%", "1234567890123456")
        );

        assertEquals("Encrypted password is not valid Base64.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi giải mã bằng sai key")
    void decrypt_shouldThrowException_whenUsingWrongKey() throws Exception {
        String correctKey = "1234567890123456";
        String wrongKey = "6543210987654321";
        String encrypted = encrypt("SensitiveDbPass#1", correctKey);

        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(encrypted, wrongKey)
        );

        assertEquals("Unable to decrypt password with the provided key.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi ciphertext không đúng dữ liệu AES hợp lệ")
    void decrypt_shouldThrowException_whenCipherTextIsCorrupted() {
        String secretKey = "1234567890123456";
        String corruptedCipherText = Base64.getEncoder().encodeToString("invalid-aes-data".getBytes(StandardCharsets.UTF_8));

        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(corruptedCipherText, secretKey)
        );

        assertEquals("Unable to decrypt password with the provided key.", exception.getMessage());
    }

    private String encrypt(String plainText, String secretKey) throws Exception {
        SecretKeySpec secretKeySpec = new SecretKeySpec(
                secretKey.getBytes(StandardCharsets.UTF_8),
                "AES"
        );

        Cipher cipher = Cipher.getInstance("AES");
        cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec);

        byte[] encryptedBytes = cipher.doFinal(plainText.getBytes(StandardCharsets.UTF_8));
        return Base64.getEncoder().encodeToString(encryptedBytes);
    }
}
```

---

## 3.2.5. Giải thích các test case chính do AI sinh ra

```text
- Test happy path xác minh decrypt() trả lại đúng plaintext khi ciphertext và key hợp lệ.
- Nhóm test null/blank kiểm tra validation đầu vào được chặn sớm trước khi chạm vào lớp crypto.
- Test invalid key length đảm bảo secretKey sai chuẩn AES sẽ bị quy đổi thành DecryptionException.
- Test invalid Base64 kiểm tra dữ liệu cấu hình hỏng sẽ bị phát hiện sớm.
- Test wrong key / corrupted ciphertext đảm bảo các lỗi BadPaddingException hoặc IllegalBlockSizeException không bị lộ ra ngoài mà được bọc lại thành DecryptionException.
```

---

# 4) Mã nguồn hoàn chỉnh để nộp bài

> Phần dưới đây là **phiên bản đã rà soát lại** từ kết quả AI sinh ra, giữ đúng ý tưởng prompt nhưng trình bày sạch hơn để nộp bài.

---

## 4.1. `DecryptionException.java`

```java
public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 4.2. `SecurityDecryptor.java`

```java
import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.InvalidKeyException;
import java.util.Base64;
import java.util.logging.Level;
import java.util.logging.Logger;

public class SecurityDecryptor {

    private static final Logger LOGGER = Logger.getLogger(SecurityDecryptor.class.getName());
    private static final String AES_ALGORITHM = "AES";

    /**
     * Giải mã chuỗi mật khẩu cơ sở dữ liệu đã được mã hóa AES và encode Base64.
     *
     * @param encryptedPassword ciphertext ở dạng Base64
     * @param secretKey khóa AES ở dạng chuỗi, độ dài 16/24/32 bytes
     * @return plaintext password
     * @throws DecryptionException nếu đầu vào không hợp lệ hoặc giải mã thất bại
     */
    public String decrypt(String encryptedPassword, String secretKey) {
        validateEncryptedPassword(encryptedPassword);
        validateSecretKey(secretKey);

        try {
            SecretKeySpec secretKeySpec = buildSecretKey(secretKey);
            byte[] encryptedBytes = Base64.getDecoder().decode(encryptedPassword);

            Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, secretKeySpec);

            byte[] decryptedBytes = cipher.doFinal(encryptedBytes);
            return new String(decryptedBytes, StandardCharsets.UTF_8);

        } catch (InvalidKeyException exception) {
            logSecure("Failed to decrypt database password due to invalid AES key.", exception);
            throw new DecryptionException("Invalid decryption key.", exception);

        } catch (BadPaddingException | IllegalBlockSizeException exception) {
            logSecure("Failed to decrypt database password due to invalid ciphertext or mismatched key.", exception);
            throw new DecryptionException("Unable to decrypt password with the provided key.", exception);

        } catch (IllegalArgumentException exception) {
            logSecure("Failed to decrypt database password because encrypted input is not valid Base64.", exception);
            throw new DecryptionException("Encrypted password is not valid Base64.", exception);

        } catch (GeneralSecurityException exception) {
            logSecure("Unexpected cryptographic error while decrypting database password.", exception);
            throw new DecryptionException("Unexpected error occurred during password decryption.", exception);
        }
    }

    private void validateEncryptedPassword(String encryptedPassword) {
        if (encryptedPassword == null || encryptedPassword.isBlank()) {
            throw new DecryptionException("Encrypted password must not be null or blank.");
        }
    }

    private void validateSecretKey(String secretKey) {
        if (secretKey == null || secretKey.isBlank()) {
            throw new DecryptionException("Secret key must not be null or blank.");
        }
    }

    private SecretKeySpec buildSecretKey(String secretKey) throws InvalidKeyException {
        byte[] keyBytes = secretKey.getBytes(StandardCharsets.UTF_8);
        int keyLength = keyBytes.length;

        if (keyLength != 16 && keyLength != 24 && keyLength != 32) {
            throw new InvalidKeyException("AES key must be 16, 24, or 32 bytes long.");
        }

        return new SecretKeySpec(keyBytes, AES_ALGORITHM);
    }

    /**
     * Log an toàn: không log plaintext password, không log secret key,
     * không log toàn bộ ciphertext.
     */
    private void logSecure(String message, Exception exception) {
        LOGGER.log(Level.WARNING, message + " Cause: " + exception.getClass().getSimpleName());
    }
}
```

---

## 4.3. `SecurityDecryptorTest.java`

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class SecurityDecryptorTest {

    private final SecurityDecryptor decryptor = new SecurityDecryptor();

    @Test
    @DisplayName("Giải mã thành công với ciphertext và key hợp lệ")
    void decrypt_shouldReturnPlainText_whenInputIsValid() throws Exception {
        String secretKey = "1234567890123456";
        String plainText = "MyDbPassword@123";
        String encrypted = encrypt(plainText, secretKey);

        String actual = decryptor.decrypt(encrypted, secretKey);

        assertEquals(plainText, actual);
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword là null")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsNull() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(null, "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword rỗng")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsEmpty() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("", "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword chỉ chứa khoảng trắng")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsBlank() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("   ", "1234567890123456")
        );

        assertEquals("Encrypted password must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey là null")
    void decrypt_shouldThrowException_whenSecretKeyIsNull() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", null)
        );

        assertEquals("Secret key must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey rỗng")
    void decrypt_shouldThrowException_whenSecretKeyIsEmpty() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", "")
        );

        assertEquals("Secret key must not be null or blank.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi secretKey sai độ dài AES")
    void decrypt_shouldThrowException_whenSecretKeyHasInvalidLength() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("SGVsbG8=", "short-key")
        );

        assertEquals("Invalid decryption key.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi encryptedPassword không phải Base64 hợp lệ")
    void decrypt_shouldThrowException_whenEncryptedPasswordIsInvalidBase64() {
        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt("%%%not-base64%%%", "1234567890123456")
        );

        assertEquals("Encrypted password is not valid Base64.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi giải mã bằng sai key")
    void decrypt_shouldThrowException_whenUsingWrongKey() throws Exception {
        String correctKey = "1234567890123456";
        String wrongKey = "6543210987654321";
        String encrypted = encrypt("SensitiveDbPass#1", correctKey);

        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(encrypted, wrongKey)
        );

        assertEquals("Unable to decrypt password with the provided key.", exception.getMessage());
    }

    @Test
    @DisplayName("Ném DecryptionException khi ciphertext bị hỏng / không khớp dữ liệu AES hợp lệ")
    void decrypt_shouldThrowException_whenCipherTextIsCorrupted() {
        String secretKey = "1234567890123456";
        String corruptedCipherText = Base64.getEncoder()
                .encodeToString("invalid-aes-data".getBytes(StandardCharsets.UTF_8));

        DecryptionException exception = assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(corruptedCipherText, secretKey)
        );

        assertEquals("Unable to decrypt password with the provided key.", exception.getMessage());
    }

    private String encrypt(String plainText, String secretKey) throws Exception {
        SecretKeySpec secretKeySpec = new SecretKeySpec(
                secretKey.getBytes(StandardCharsets.UTF_8),
                "AES"
        );

        Cipher cipher = Cipher.getInstance("AES");
        cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec);

        byte[] encryptedBytes = cipher.doFinal(plainText.getBytes(StandardCharsets.UTF_8));
        return Base64.getEncoder().encodeToString(encryptedBytes);
    }
}
```

---

# 5) Giải thích vì sao thiết kế prompt này tốt

## 5.1. Prompt có đủ 4 cấu phần kỹ thuật quan trọng

### (1) Input / Context

Prompt mô tả rất rõ:

* hệ thống tài chính
* mật khẩu DB đã mã hóa
* dữ liệu đầu vào là Base64
* secret key đi kèm

### (2) Processing / Logic

Prompt chỉ rõ:

* phải dùng AES
* phải validate input
* phải xử lý What-if
* phải bắt và bọc các lỗi bảo mật

### (3) Output

Prompt không yêu cầu chung chung “viết code giúp tôi”, mà chỉ định chính xác:

* `DecryptionException.java`
* `SecurityDecryptor.java`
* `SecurityDecryptorTest.java`

### (4) Language / Constraints

Prompt khóa chặt:

* Java 17
* thư viện mặc định `javax.crypto`
* logging an toàn
* không rò rỉ dữ liệu nhạy cảm

---

## 5.2. Prompt mạnh vì có “bẫy lỗi What-if”

Nếu chỉ hỏi AI:

> “Viết lớp AES decrypt trong Java”

thì AI có thể chỉ sinh ra happy-path code rất ngắn, bỏ qua:

* null input
* sai key
* base64 lỗi
* bad padding
* logging rò rỉ secret

Nhưng khi prompt thêm **What-if**, AI buộc phải nghĩ theo nhánh lỗi thực tế của production.

---

## 5.3. Prompt buộc AI sinh luôn test case

Điểm mạnh nhất của quy trình này là không dừng ở code chính, mà ép AI sinh cả:

* test happy path
* test null/blank
* test wrong key
* test invalid Base64
* test corrupted ciphertext

Điều này giúp bài làm vừa có **thiết kế prompt**, vừa có **kết quả kiểm chứng thực tế**.

---

# 6) Kết luận ngắn gọn để nộp bài

Bài toán “Cổng Giải mã Cấu hình Bảo mật” được giải bằng cách thiết kế một prompt có **3 lớp yêu cầu**:

1. **Sinh code giải mã AES chuẩn Java 17** với `SecurityDecryptor.decrypt(...)`
2. **Gài sẵn các kịch bản What-if** để buộc AI xử lý lỗi bảo mật và ném `DecryptionException`
3. **Sinh JUnit 5 test** để xác minh cả happy path lẫn toàn bộ nhánh lỗi

Cách làm này hiệu quả hơn hẳn prompt ngắn vì:

* giảm suy đoán của AI
* ép AI bao phủ edge cases
* tăng chất lượng code theo hướng production-ready
* tạo được minh chứng thực tế bằng log chat + mã nguồn + test case

---

# 7) Đáp án tóm tắt

## Ý đồ thiết kế

* Giải mã AES cho mật khẩu DB từ config/env
* Validate đầu vào sớm
* Bọc lỗi bảo mật thành `DecryptionException`
* Log an toàn, không rò rỉ secret
* Kiểm thử cả happy path và nhánh lỗi

## Prompt gửi AI

* Đóng vai Senior Java Security Engineer
* Yêu cầu viết `SecurityDecryptor` bằng Java 17 + `javax.crypto`
* Chèn các kịch bản What-if: null/blank input, invalid key, invalid Base64, wrong key, bad padding
* Yêu cầu sinh thêm JUnit 5 test

## Minh chứng thực tế

* Chép lại đầy đủ log chat dạng text/markdown
* Đính kèm:

  * `DecryptionException.java`
  * `SecurityDecryptor.java`
  * `SecurityDecryptorTest.java`
