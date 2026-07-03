# Session 12 - Bài tập 05

# Refactor và hoàn thiện hệ thống với Clean Code & Design Pattern

## Thông tin bài làm

- Session: Session 12
- Bài: Bài tập 05
- Chủ đề: Refactor API đăng ký mở tài khoản eKYC theo Clean Code, SOLID và Global Exception Handling
- Công cụ giả lập sử dụng: Antigravity
- Hình thức nộp: Toàn bộ nội dung được tổng hợp trong một file Markdown duy nhất

## File 01: Prompt yêu cầu Code Review & Refactor

### Prompt 1: Review code cũ

```text
Bạn hãy đóng vai một Senior Java Backend Developer kiêm Code Reviewer.

Dưới đây là mã nguồn Service ban đầu của API đăng ký mở tài khoản eKYC. Hãy review theo các tiêu chí:
1. Code Smell.
2. Technical Debt.
3. Điểm vi phạm SOLID.
4. Rủi ro khi đưa lên Production.

Sau đó hãy đề xuất hướng refactor.

Yêu cầu trả lời bằng tiếng Việt có dấu, trình bày dạng bảng.
```

### Prompt 2: Refactor code

```text
Hãy refactor mã nguồn API đăng ký mở tài khoản eKYC theo các yêu cầu:
1. Tách logic validation nghiệp vụ ra khỏi Service chính bằng một class riêng.
2. Bổ sung Global Exception Handler bằng @RestControllerAdvice.
3. Chuẩn hóa lỗi trả về bằng ErrorResponse DTO.
4. Bổ sung BusinessException cho lỗi nghiệp vụ như citizenId đã tồn tại.
5. Thêm logging bằng SLF4J tại các điểm:
   - Bắt đầu xử lý request.
   - Khi phát hiện lỗi nghiệp vụ.
   - Khi tạo tài khoản thành công.
6. Service chính chỉ tập trung vào orchestration nghiệp vụ.
7. Code có JavaDoc và comment tiếng Việt ở các đoạn quan trọng.
```

### Prompt 3: Lập báo cáo cải tiến

```text
Hãy lập bảng tóm tắt "Mã nguồn trước Refactor vs Sau Refactor đã cải thiện được điều gì?".

Các tiêu chí so sánh gồm:
1. Trách nhiệm của Service.
2. Validation.
3. Exception Handling.
4. Logging.
5. Khả năng test.
6. Khả năng mở rộng.
7. Mức độ phù hợp với Clean Code và SOLID.
```

## File 02: Mã nguồn trước khi Refactor

## AccountRegistrationServiceImpl.java trước refactor

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.entity.Account.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountRegistrationService;
import java.time.LocalDateTime;
import java.util.concurrent.ThreadLocalRandom;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * Hiện thực nghiệp vụ đăng ký mở tài khoản cơ bản.
 */
@Service
public class AccountRegistrationServiceImpl implements AccountRegistrationService {

    private static final String ACCOUNT_PREFIX = "9704";
    private final AccountRepository accountRepository;

    public AccountRegistrationServiceImpl(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException("Số CCCD đã tồn tại trong hệ thống");
        }

        Account account = new Account();
        account.setFullName(request.getFullName().trim());
        account.setPhone(request.getPhone().trim());
        account.setEmail(request.getEmail().trim().toLowerCase());
        account.setCitizenId(request.getCitizenId().trim());
        account.setStatus(AccountStatus.PENDING);
        account.setAccountNumber(generateAccountNumber());
        account.setCreatedAt(LocalDateTime.now());

        Account savedAccount = accountRepository.save(account);
        return new AccountRegistrationResponse(
                savedAccount.getAccountId(),
                savedAccount.getAccountNumber(),
                savedAccount.getStatus()
        );
    }

    private String generateAccountNumber() {
        long randomNumber = ThreadLocalRandom.current().nextLong(1_000_000_0000L, 9_999_999_9999L);
        return ACCOUNT_PREFIX + randomNumber;
    }
}
```

## Phân tích Code Smell và Technical Debt

| Vấn đề | Mô tả | Tác động |
|---|---|---|
| Service ôm nhiều trách nhiệm | Service vừa kiểm tra trùng CCCD, vừa chuẩn hóa dữ liệu, vừa sinh số tài khoản, vừa lưu database | Vi phạm Single Responsibility Principle |
| Exception chưa chuẩn hóa | Service ném IllegalArgumentException trực tiếp | API có thể trả lỗi không thống nhất |
| Thiếu Global Exception Handler | Chưa có nơi gom lỗi validation và lỗi nghiệp vụ | Front-end khó xử lý lỗi nhất quán |
| Thiếu logging | Không ghi log khi bắt đầu xử lý, khi lỗi hoặc khi thành công | Khó truy vết lỗi production |
| Validation nghiệp vụ lẫn trong Service | Kiểm tra trùng CCCD nằm trực tiếp trong Service | Khó tái sử dụng và khó test riêng |
| Sinh số tài khoản chưa tách riêng | Logic generateAccountNumber nằm trong Service | Khi đổi quy tắc sinh số tài khoản phải sửa Service chính |
| Thông báo lỗi dùng chuỗi cứng | Message lỗi viết trực tiếp trong code | Khó quản lý và quốc tế hóa |

## File 03: Mã nguồn sau khi Refactor

## 1. ErrorResponse.java

```java
package com.abcbank.ekyc.dto;

import java.time.LocalDateTime;
import java.util.Map;

/**
 * DTO chuẩn hóa cấu trúc lỗi trả về cho client.
 */
public class ErrorResponse {

    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String message;
    private String path;
    private Map<String, String> validationErrors;

    public ErrorResponse(
            LocalDateTime timestamp,
            int status,
            String error,
            String message,
            String path,
            Map<String, String> validationErrors
    ) {
        this.timestamp = timestamp;
        this.status = status;
        this.error = error;
        this.message = message;
        this.path = path;
        this.validationErrors = validationErrors;
    }

    public LocalDateTime getTimestamp() {
        return timestamp;
    }

    public int getStatus() {
        return status;
    }

    public String getError() {
        return error;
    }

    public String getMessage() {
        return message;
    }

    public String getPath() {
        return path;
    }

    public Map<String, String> getValidationErrors() {
        return validationErrors;
    }
}
```

## 2. BusinessException.java

```java
package com.abcbank.ekyc.exception;

/**
 * Exception dùng cho các lỗi nghiệp vụ có thể dự đoán trước.
 */
public class BusinessException extends RuntimeException {

    public BusinessException(String message) {
        super(message);
    }
}
```

## 3. CustomerRegistrationValidator.java

```java
package com.abcbank.ekyc.validation;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.exception.BusinessException;
import com.abcbank.ekyc.repository.AccountRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/**
 * Class chịu trách nhiệm kiểm tra các quy tắc nghiệp vụ khi đăng ký tài khoản.
 */
@Component
public class CustomerRegistrationValidator {

    private static final Logger log = LoggerFactory.getLogger(CustomerRegistrationValidator.class);
    private final AccountRepository accountRepository;

    public CustomerRegistrationValidator(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    /**
     * Kiểm tra các quy tắc nghiệp vụ trước khi tạo tài khoản.
     *
     * @param request dữ liệu đăng ký tài khoản
     */
    public void validateForRegistration(AccountRegistrationRequest request) {
        validateCitizenIdNotDuplicated(request.getCitizenId());
    }

    private void validateCitizenIdNotDuplicated(String citizenId) {
        if (accountRepository.existsByCitizenId(citizenId)) {
            log.warn("Phát hiện CCCD đã tồn tại khi đăng ký: {}", maskCitizenId(citizenId));
            throw new BusinessException("Số CCCD đã tồn tại trong hệ thống");
        }
    }

    private String maskCitizenId(String citizenId) {
        if (citizenId == null || citizenId.length() < 4) {
            return "****";
        }
        return "********" + citizenId.substring(citizenId.length() - 4);
    }
}
```

## 4. Refactored AccountRegistrationServiceImpl.java

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.entity.Account.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountRegistrationService;
import com.abcbank.ekyc.validation.CustomerRegistrationValidator;
import java.time.LocalDateTime;
import java.util.concurrent.ThreadLocalRandom;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * Service điều phối nghiệp vụ đăng ký mở tài khoản.
 */
@Service
public class AccountRegistrationServiceImpl implements AccountRegistrationService {

    private static final Logger log = LoggerFactory.getLogger(AccountRegistrationServiceImpl.class);
    private static final String ACCOUNT_PREFIX = "9704";

    private final AccountRepository accountRepository;
    private final CustomerRegistrationValidator customerRegistrationValidator;

    public AccountRegistrationServiceImpl(
            AccountRepository accountRepository,
            CustomerRegistrationValidator customerRegistrationValidator
    ) {
        this.accountRepository = accountRepository;
        this.customerRegistrationValidator = customerRegistrationValidator;
    }

    /**
     * Đăng ký tài khoản mới cho khách hàng ở trạng thái PENDING.
     *
     * @param request dữ liệu đăng ký đã được validate ở tầng Controller
     * @return thông tin tài khoản được tạo
     */
    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        log.info("Bắt đầu đăng ký tài khoản eKYC cho số điện thoại: {}", maskPhone(request.getPhone()));

        customerRegistrationValidator.validateForRegistration(request);

        Account account = buildPendingAccount(request);
        Account savedAccount = accountRepository.save(account);

        log.info("Tạo tài khoản eKYC thành công với accountId: {}", savedAccount.getAccountId());

        return new AccountRegistrationResponse(
                savedAccount.getAccountId(),
                savedAccount.getAccountNumber(),
                savedAccount.getStatus()
        );
    }

    private Account buildPendingAccount(AccountRegistrationRequest request) {
        Account account = new Account();

        // Chuẩn hóa dữ liệu trước khi lưu để giảm sai lệch do khoảng trắng hoặc chữ hoa trong email.
        account.setFullName(request.getFullName().trim());
        account.setPhone(request.getPhone().trim());
        account.setEmail(request.getEmail().trim().toLowerCase());
        account.setCitizenId(request.getCitizenId().trim());
        account.setStatus(AccountStatus.PENDING);
        account.setAccountNumber(generateAccountNumber());
        account.setCreatedAt(LocalDateTime.now());

        return account;
    }

    private String generateAccountNumber() {
        long randomNumber = ThreadLocalRandom.current().nextLong(1_000_000_0000L, 9_999_999_9999L);
        return ACCOUNT_PREFIX + randomNumber;
    }

    private String maskPhone(String phone) {
        if (phone == null || phone.length() < 4) {
            return "****";
        }
        return "******" + phone.substring(phone.length() - 4);
    }
}
```

## 5. GlobalExceptionHandler.java

```java
package com.abcbank.ekyc.exception;

import com.abcbank.ekyc.dto.ErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

/**
 * Global Exception Handler gom lỗi của API về một cấu trúc JSON thống nhất.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException exception,
            HttpServletRequest request
    ) {
        Map<String, String> validationErrors = new HashMap<>();
        exception.getBindingResult().getFieldErrors().forEach(error ->
                validationErrors.put(error.getField(), error.getDefaultMessage())
        );

        log.warn("Request không hợp lệ tại {}: {}", request.getRequestURI(), validationErrors);

        ErrorResponse response = new ErrorResponse(
                LocalDateTime.now(),
                HttpStatus.BAD_REQUEST.value(),
                "Bad Request",
                "Dữ liệu đầu vào không hợp lệ",
                request.getRequestURI(),
                validationErrors
        );

        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(response);
    }

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException exception,
            HttpServletRequest request
    ) {
        log.warn("Lỗi nghiệp vụ tại {}: {}", request.getRequestURI(), exception.getMessage());

        ErrorResponse response = new ErrorResponse(
                LocalDateTime.now(),
                HttpStatus.CONFLICT.value(),
                "Business Error",
                exception.getMessage(),
                request.getRequestURI(),
                null
        );

        return ResponseEntity.status(HttpStatus.CONFLICT).body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpectedException(
            Exception exception,
            HttpServletRequest request
    ) {
        log.error("Lỗi không mong muốn tại {}", request.getRequestURI(), exception);

        ErrorResponse response = new ErrorResponse(
                LocalDateTime.now(),
                HttpStatus.INTERNAL_SERVER_ERROR.value(),
                "Internal Server Error",
                "Hệ thống đang gặp lỗi, vui lòng thử lại sau",
                request.getRequestURI(),
                null
        );

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(response);
    }
}
```

## 6. Controller sau refactor

```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.service.AccountRegistrationService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * REST Controller cung cấp API đăng ký mở tài khoản eKYC.
 */
@RestController
@RequestMapping("/api/v1/accounts")
public class AccountRegistrationController {

    private final AccountRegistrationService accountRegistrationService;

    public AccountRegistrationController(AccountRegistrationService accountRegistrationService) {
        this.accountRegistrationService = accountRegistrationService;
    }

    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> registerAccount(
            @Valid @RequestBody AccountRegistrationRequest request
    ) {
        AccountRegistrationResponse response = accountRegistrationService.registerAccount(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```

## File 04: Báo cáo tóm tắt quá trình cải tiến hệ thống

| Tiêu chí | Trước Refactor | Sau Refactor | Cải thiện |
|---|---|---|---|
| Trách nhiệm của Service | Service xử lý nhiều việc: validation, chuẩn hóa dữ liệu, sinh số tài khoản, lưu database | Service chủ yếu điều phối luồng nghiệp vụ và gọi validator | Phù hợp hơn với Single Responsibility Principle |
| Validation | Kiểm tra trùng CCCD nằm trực tiếp trong Service | Tách sang CustomerRegistrationValidator | Dễ test riêng, dễ mở rộng thêm rule |
| Exception Handling | Ném IllegalArgumentException trực tiếp | Dùng BusinessException và GlobalExceptionHandler | Lỗi trả về thống nhất, dễ xử lý ở Front-end |
| Cấu trúc lỗi | Không có ErrorResponse chuẩn | Có ErrorResponse gồm timestamp, status, error, message, path, validationErrors | API rõ ràng và chuyên nghiệp hơn |
| Logging | Không có log | Có log khi bắt đầu request, lỗi nghiệp vụ, lỗi validation và thành công | Dễ truy vết production |
| Khả năng test | Khó test riêng validation nghiệp vụ | Có thể test CustomerRegistrationValidator độc lập | Unit test rõ ràng hơn |
| Khả năng mở rộng | Thêm rule mới sẽ làm Service dài hơn | Thêm rule trong Validator hoặc tách thêm component | Dễ bảo trì khi nghiệp vụ eKYC phức tạp |
| SOLID | Có dấu hiệu vi phạm SRP | Tách trách nhiệm theo class | Code sạch hơn và giảm phụ thuộc |
| Production readiness | Thiếu chuẩn lỗi và log | Có exception handler, logging, mask dữ liệu nhạy cảm | An toàn hơn khi triển khai thật |

## Minh chứng làm việc với Antigravity bằng text block

```text
Người dùng:
Bạn hãy đóng vai Senior Java Backend Developer kiêm Code Reviewer. Hãy review code Service ban đầu của API đăng ký mở tài khoản eKYC theo Code Smell, Technical Debt, SOLID và rủi ro production.

Antigravity:
Code hiện tại có một số vấn đề. Service đang ôm nhiều trách nhiệm gồm kiểm tra trùng CCCD, chuẩn hóa dữ liệu, sinh số tài khoản và lưu database, có dấu hiệu vi phạm Single Responsibility Principle. Exception đang dùng IllegalArgumentException trực tiếp nên response lỗi có thể không thống nhất. Code thiếu Global Exception Handler, thiếu logging và chưa có cấu trúc ErrorResponse chuẩn. Nếu đưa production sẽ khó truy vết lỗi, khó mở rộng validation và khó bảo đảm Front-end nhận lỗi nhất quán.

Người dùng:
Hãy refactor code. Tách validation ra class riêng, thêm @RestControllerAdvice, ErrorResponse DTO, BusinessException và logging bằng SLF4J.

Antigravity:
Tôi sẽ tạo CustomerRegistrationValidator để gom validation nghiệp vụ như kiểm tra trùng CCCD. Service sẽ gọi validator rồi build Account và lưu repository. Tôi sẽ tạo BusinessException cho lỗi nghiệp vụ, ErrorResponse để chuẩn hóa response lỗi, GlobalExceptionHandler để xử lý MethodArgumentNotValidException, BusinessException và Exception. Logging sẽ được thêm ở Service khi bắt đầu và thành công, ở Validator khi phát hiện CCCD trùng và ở Exception Handler khi có lỗi.

Người dùng:
Hãy lập bảng tóm tắt trước và sau refactor đã cải thiện gì.

Antigravity:
Tôi sẽ so sánh theo các tiêu chí trách nhiệm Service, validation, exception handling, logging, khả năng test, khả năng mở rộng và mức độ phù hợp Clean Code/SOLID. Sau refactor, Service gọn hơn, validation được tách riêng, lỗi trả về thống nhất, có logging phục vụ truy vết, dễ viết unit test hơn và phù hợp hơn với Single Responsibility Principle.
```

## Kết luận

Bài tập đã phân tích mã nguồn trước refactor, chỉ ra các Code Smell và Technical Debt, sau đó refactor theo hướng Clean Code. Phiên bản sau refactor có lớp validation riêng, BusinessException, ErrorResponse, GlobalExceptionHandler và logging bằng SLF4J. Báo cáo cải tiến cho thấy hệ thống dễ bảo trì, dễ kiểm thử và phù hợp hơn với môi trường production.
