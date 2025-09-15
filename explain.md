# Banking Management System

Simple banking backend (Spring Boot) with a static frontend (HTML/CSS/JS) implementing:

Features:
- User signup / login (JWT) and forgot password with OTP (email)
- Deposit money
- Withdraw money
- Transfer money by target username
- Transaction history listing

## Tech Stack
Backend: Spring Boot (Web, Security, Data JPA, Validation, Mail, JWT via jjwt)  
Frontend: HTML, CSS, Vanilla JS (fetch + localStorage for token)  
Database: MySQL

## Project Structure
```
backend/  # Spring Boot project
frontend/ # Static pages served separately (e.g., VS Code Live Server or simple file server)
```

## Running Backend
1. Create MySQL database:
   ```sql
   CREATE DATABASE banking_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. Edit `backend/src/main/resources/application.properties` with your DB credentials and mail credentials (use Gmail App Password or another SMTP provider).
3. From `backend` directory run Maven (ensure JDK 17):
   ```bash
   mvn spring-boot:run
   ```
4. Backend listens on `http://localhost:8080`.

Environment properties to adjust:
```
spring.datasource.url=jdbc:mysql://localhost:3306/banking_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
app.jwt.secret=CHANGE_ME_SUPER_SECRET_KEY_256
app.jwt.expiration-ms=3600000
spring.mail.username=YOUR_GMAIL_ADDRESS
spring.mail.password=YOUR_GMAIL_APP_PASSWORD
```

## API Summary (JSON)
Auth:
- POST /api/auth/signup {username,email,password}
- POST /api/auth/login {username,password}
- POST /api/auth/forgot-password {email}
- POST /api/auth/reset-password {token,newPassword}

Account (Authorization: Bearer <JWT>):
- POST /api/account/deposit {amount}
- POST /api/account/withdraw {amount}
- POST /api/account/transfer {targetUsername,amount}
- GET  /api/account/transactions

---

## Backend Detailed Architecture

### Entry Point
- [`com.example.banking.BankingApplication`](backend/src/main/java/com/example/banking/BankingApplication.java) boots Spring (auto-configures web server, JPA, security, mail).

### Layering
- Controller layer: [`com.example.banking.controller.AuthController`](backend/src/main/java/com/example/banking/controller/AuthController.java), [`com.example.banking.controller.AccountController`](backend/src/main/java/com/example/banking/controller/AccountController.java)
- Service layer: [`com.example.banking.service.AuthService`](backend/src/main/java/com/example/banking/service/AuthService.java), [`com.example.banking.service.AccountService`](backend/src/main/java/com/example/banking/service/AccountService.java), [`com.example.banking.service.EmailService`](backend/src/main/java/com/example/banking/service/EmailService.java)
- Persistence: Repositories (`UserRepository`, `TransactionRepository`, `PasswordResetTokenRepository`)
- Domain model: `User`, `Transaction`, `PasswordResetToken`
- Security: `SecurityConfig`, `JwtAuthenticationFilter`, `JwtUtil`, `CustomUserDetailsService`
- DTOs: [`com.example.banking.dto.AuthDtos`](backend/src/main/java/com/example/banking/dto/AuthDtos.java)
- Error handling: [`com.example.banking.exception.GlobalExceptionHandler`](backend/src/main/java/com/example/banking/exception/GlobalExceptionHandler.java)

### Domain Model
- [`com.example.banking.model.User`](backend/src/main/java/com/example/banking/model/User.java)
  - Fields: id, username (unique), email (unique), passwordHash, balance (BigDecimal scale=2), createdAt, transactions
- [`com.example.banking.model.Transaction`](backend/src/main/java/com/example/banking/model/Transaction.java)
  - Fields: id, user (owner), type (DEPOSIT | WITHDRAW | TRANSFER_OUT | TRANSFER_IN), amount, description (e.g. counterparty username), createdAt
- [`com.example.banking.model.PasswordResetToken`](backend/src/main/java/com/example/banking/model/PasswordResetToken.java)
  - Fields: token (OTP), user, expiresAt (10 min), used flag

### Persistence Layer
- [`com.example.banking.repository.UserRepository`](backend/src/main/java/com/example/banking/repository/UserRepository.java) (lookup by username/email + existence checks)
- [`com.example.banking.repository.TransactionRepository`](backend/src/main/java/com/example/banking/repository/TransactionRepository.java) (ordered retrieval)
- [`com.example.banking.repository.PasswordResetTokenRepository`](backend/src/main/java/com/example/banking/repository/PasswordResetTokenRepository.java)

JPA/Hibernate handles schema (ddl-auto=update). Monetary values use `BigDecimal` with explicit scale to avoid floating point errors.

### DTOs & Validation
Defined centrally in [`AuthDtos`](backend/src/main/java/com/example/banking/dto/AuthDtos.java):
- Requests: `SignupRequest`, `LoginRequest`, `DepositRequest`, `WithdrawRequest`, `TransferRequest`, `ForgotPasswordRequest`, `ResetPasswordRequest`
- Responses: `AuthResponse`, `TransactionResponse`
Constraints via `jakarta.validation` annotations; controllers use `@Valid`.

### Controllers
- [`AuthController`](backend/src/main/java/com/example/banking/controller/AuthController.java):
  - /signup → create user + JWT
  - /login → authenticate + JWT
  - /forgot-password → generate OTP (silent if email unknown)
  - /reset-password → validate OTP + update password
- [`AccountController`](backend/src/main/java/com/example/banking/controller/AccountController.java):
  - /deposit, /withdraw, /transfer (state‑changing, all `@Transactional` at service layer)
  - /transactions → chronological list mapped to DTOs

Authentication principal extracted from `Authentication.getName()` (username).

### Service Logic
- [`AuthService`](backend/src/main/java/com/example/banking/service/AuthService.java):
  - Signup: uniqueness checks, BCrypt hashing, initial balance=0
  - Login: delegates to Spring AuthenticationManager
  - Forgot password: generates 6-digit numeric OTP (SecureRandom), stores token row, emails OTP
  - Reset password: validates token (not used + not expired) then updates hash
- [`AccountService`](backend/src/main/java/com/example/banking/service/AccountService.java):
  - Validates positive amounts (string parsed to `BigDecimal`, sets scale=2)
  - Atomic balance updates wrapped in `@Transactional`
  - Transfer: prevents self-transfer, ensures sender has funds, creates symmetric OUT/IN transactions
  - All operations append a [`Transaction`](backend/src/main/java/com/example/banking/model/Transaction.java) row
- [`EmailService`](backend/src/main/java/com/example/banking/service/EmailService.java) wraps `JavaMailSender` for simple text emails.

### Security
- [`SecurityConfig`](backend/src/main/java/com/example/banking/security/SecurityConfig.java):
  - Stateless (JWT) sessions
  - Permits `/api/auth/**`; everything else requires authentication
  - Registers custom `JwtAuthenticationFilter` before `UsernamePasswordAuthenticationFilter`
  - Configures `DaoAuthenticationProvider` with BCrypt encoder
- [`CustomUserDetailsService`](backend/src/main/java/com/example/banking/security/CustomUserDetailsService.java):
  - Loads user by username, exposes `ROLE_USER`
- [`JwtUtil`](backend/src/main/java/com/example/banking/security/JwtUtil.java):
  - Builds HS256 token with subject=username, issuedAt, expiration
  - Validates signature + expiry
- [`JwtAuthenticationFilter`](backend/src/main/java/com/example/banking/security/JwtAuthenticationFilter.java):
  - Extracts Bearer token
  - Validates via `JwtUtil`
  - Loads user details and populates `SecurityContextHolder`
  - Request proceeds to controller only after authentication set

JWT secret & expiry pulled from `application.properties`. In production: inject via environment / secrets manager; never commit real secrets (current repo values should be replaced).

### Error Handling
- [`GlobalExceptionHandler`](backend/src/main/java/com/example/banking/exception/GlobalExceptionHandler.java):
  - `IllegalArgumentException` → 400 JSON {error: "..."}
  - Validation errors → 400 map of field → message
  - Fallback → 500 {error: "Internal error"}
UI surfaces `error` or generic message.

### Transactional Integrity
`@Transactional` on mutating service methods ensures:
- Either balance + transaction record both persist or both roll back
- Default isolation (InnoDB REPEATABLE READ) is acceptable here; for high concurrency & overdraft prevention a pessimistic or optimistic lock could be introduced (e.g. `@Lock` or version field).

### Monetary Handling
Amounts accepted as string (DTO) → parsed to `BigDecimal` → validated > 0 → normalized to scale=2 with HALF_UP rounding.

### Password Reset Flow
1. Client POST /auth/forgot-password {email}
2. Service generates OTP token, stores with expiry, emails silently (no enumeration)
3. Client collects OTP from email → POST /auth/reset-password {token,newPassword}
4. Token marked used; password re-hashed

### Request Lifecycle (Example: Deposit)
HTTP POST /api/account/deposit  
→ Spring Security chain → `JwtAuthenticationFilter` validates token & sets authentication  
→ `AccountController.deposit()` extracts principal  
→ `AccountService.deposit()` parses amount, updates balance, persists transaction  
→ Response returns new balance (BigDecimal serialized as number)  

### Test
- [`com.example.banking.JwtUtilTest`](backend/src/test/java/com/example/banking/JwtUtilTest.java) verifies token generation, validity, and subject extraction for `JwtUtil`.

### Dependencies (Key)
Declared in [`backend/pom.xml`](backend/pom.xml):
- spring-boot-starter-web (REST)
- spring-boot-starter-security (auth)
- spring-boot-starter-data-jpa (ORM)
- spring-boot-starter-validation (bean validation)
- spring-boot-starter-mail (SMTP)
- jjwt (JWT creation & parsing)
- mysql-connector-j (runtime driver)
- spring-boot-starter-test (JUnit + test infra)

### Configuration
- [`application.properties`](backend/src/main/resources/application.properties): DB, JWT, mail, logging
- Move secrets to environment variables for production (`SPRING_DATASOURCE_PASSWORD`, etc.)

### Performance / Scaling Considerations
- Current transaction listing loads entire user history; for large histories introduce pagination (Spring Data `Pageable`)
- Add indexes on `transactions.user_id` and `transactions.created_at`
- Introduce caching for user lookups (e.g. `@Cacheable`) if needed

### Security Considerations (Improvements)
- Rotate JWT secret regularly
- Add password complexity & rate limiting (login + OTP requests)
- Store password reset tokens hashed (treat OTP like a credential)
- Add audit logging
- Use HTTPS (TLS termination in front of app)

### Extensibility Ideas
- Add account numbers & multiple accounts per user
- Add statement export endpoint (PDF)
- Add role-based admin endpoints
- Introduce optimistic locking on `User` (version column) for safer concurrent balance updates

### Example JSON Flows

Signup:
```
POST /api/auth/signup
{ "username": "alice", "email": "alice@example.com", "password": "Secret123" }
→ 200 { token, username, email, balance: 0.00 }
```

Transfer:
```
POST /api/account/transfer
Authorization: Bearer <JWT>
{ "targetUsername": "bob", "amount": "25.00" }
→ 200  (new sender balance)
```

Transactions Response (excerpt):
```
[
  { "id": 5, "type": "TRANSFER_OUT", "amount": "25.00", "description": "bob", "createdAt": "2024-05-12T10:15:20.123" },
  { "id": 4, "type": "DEPOSIT", "amount": "100.00", "description": null, "createdAt": "2024-05-12T10:10:00.456" }
]
```

### Common Error Cases
- Invalid amount (<=0 or not numeric) → 400 {error:"Invalid amount"/"Amount must be positive"}
- Insufficient funds → 400 {error:"Insufficient funds"}
- Transfer to self → 400 {error:"Cannot transfer to self"}
- Duplicate username/email on signup → 400 {error:"Username already taken"}

### Build & Run (Production Notes)
```
mvn clean package
java -jar target/banking-management-system-0.0.1-SNAPSHOT.jar \
  --spring.datasource.password=... \
  --app.jwt.secret=... \
  --spring.mail.password=...
```
Use environment or external config (Docker secrets, Vault) for credentials.

### Frontend Interaction
Frontend stores JWT in `localStorage` and sends `Authorization: Bearer <token>`; on 401 it should redirect to login (basic handling present). No refresh tokens: re-login after expiry.

### Limitations
- No pagination / sorting API parameters
- No optimistic locking on balance
- No separate audit trail beyond transactions table
- Plain OTP stored in DB (improve by hashing)

### Testing
Add more service-level tests (Deposit/Transfer edge cases) and security integration tests in future. Current sample test: [`JwtUtilTest`](backend/src/test/java/com/example/banking/JwtUtilTest.java).

---

## Summary
The backend is a stateless JWT-secured REST API implementing basic monetary operations with transactional integrity, validation, and layered architecture. Extend with pagination, stronger security controls, and improved token handling for production readiness.







































# Banking Management System

Simple banking backend (Spring Boot) with a static frontend (HTML/CSS/JS) implementing:

Features:
- User signup / login (JWT) and forgot password with OTP (email)
- Deposit money
- Withdraw money
- Transfer money by target username
- Transaction history listing

## Tech Stack
Backend: Spring Boot (Web, Security, Data JPA, Validation, Mail, JWT via jjwt)  
Frontend: HTML, CSS, JS (fetch + localStorage for token)  
Database: MySQL

## Project Structure
```
backend/  # Spring Boot project
frontend/ # Static pages served separately (e.g., VS Code Live Server or simple file server)
```

## Running Backend
1. Create MySQL database:
   ```sql
   CREATE DATABASE banking_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. Edit `backend/src/main/resources/application.properties` with your DB credentials and mail credentials (use Gmail App Password or another SMTP provider).
3. From `backend` directory run Maven (ensure JDK 17):
   ```bash
   mvn spring-boot:run
   ```
4. Backend listens on `http://localhost:8080`.

Environment properties to adjust:
```
spring.datasource.url=jdbc:mysql://localhost:3306/banking_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
app.jwt.secret=CHANGE_ME_SUPER_SECRET_KEY_256
app.jwt.expiration-ms=3600000
spring.mail.username=YOUR_GMAIL_ADDRESS
spring.mail.password=YOUR_GMAIL_APP_PASSWORD
```

## API Summary (JSON)
Auth:
- POST /api/auth/signup {username,email,password}
- POST /api/auth/login {username,password}
- POST /api/auth/forgot-password {email}
- POST /api/auth/reset-password {token,newPassword}

Account (Authorization: Bearer <JWT>):
- POST /api/account/deposit {amount}
- POST /api/account/withdraw {amount}
- POST /api/account/transfer {targetUsername,amount}
- GET  /api/account/transactions

---

## Backend Detailed Architecture

### Entry Point
- [`com.example.banking.BankingApplication`](backend/src/main/java/com/example/banking/BankingApplication.java) boots Spring (auto-configures web server, JPA, security, mail).

### Layering
- Controller layer: [`com.example.banking.controller.AuthController`](backend/src/main/java/com/example/banking/controller/AuthController.java), [`com.example.banking.controller.AccountController`](backend/src/main/java/com/example/banking/controller/AccountController.java)
- Service layer: [`com.example.banking.service.AuthService`](backend/src/main/java/com/example/banking/service/AuthService.java), [`com.example.banking.service.AccountService`](backend/src/main/java/com/example/banking/service/AccountService.java), [`com.example.banking.service.EmailService`](backend/src/main/java/com/example/banking/service/EmailService.java)
- Persistence: Repositories (`UserRepository`, `TransactionRepository`, `PasswordResetTokenRepository`)
- Domain model: `User`, `Transaction`, `PasswordResetToken`
- Security: `SecurityConfig`, `JwtAuthenticationFilter`, `JwtUtil`, `CustomUserDetailsService`
- DTOs: [`com.example.banking.dto.AuthDtos`](backend/src/main/java/com/example/banking/dto/AuthDtos.java)
- Error handling: [`com.example.banking.exception.GlobalExceptionHandler`](backend/src/main/java/com/example/banking/exception/GlobalExceptionHandler.java)

### Domain Model
- [`com.example.banking.model.User`](backend/src/main/java/com/example/banking/model/User.java)
  - Fields: id, username (unique), email (unique), passwordHash, balance (BigDecimal scale=2), createdAt, transactions
- [`com.example.banking.model.Transaction`](backend/src/main/java/com/example/banking/model/Transaction.java)
  - Fields: id, user (owner), type (DEPOSIT | WITHDRAW | TRANSFER_OUT | TRANSFER_IN), amount, description (e.g. counterparty username), createdAt
- [`com.example.banking.model.PasswordResetToken`](backend/src/main/java/com/example/banking/model/PasswordResetToken.java)
  - Fields: token (OTP), user, expiresAt (10 min), used flag

### Persistence Layer
- [`com.example.banking.repository.UserRepository`](backend/src/main/java/com/example/banking/repository/UserRepository.java) (lookup by username/email + existence checks)
- [`com.example.banking.repository.TransactionRepository`](backend/src/main/java/com/example/banking/repository/TransactionRepository.java) (ordered retrieval)
- [`com.example.banking.repository.PasswordResetTokenRepository`](backend/src/main/java/com/example/banking/repository/PasswordResetTokenRepository.java)

JPA/Hibernate handles schema (ddl-auto=update). Monetary values use `BigDecimal` with explicit scale to avoid floating point errors.

### DTOs & Validation
Defined centrally in [`AuthDtos`](backend/src/main/java/com/example/banking/dto/AuthDtos.java):
- Requests: `SignupRequest`, `LoginRequest`, `DepositRequest`, `WithdrawRequest`, `TransferRequest`, `ForgotPasswordRequest`, `ResetPasswordRequest`
- Responses: `AuthResponse`, `TransactionResponse`
Constraints via `jakarta.validation` annotations; controllers use `@Valid`.

### Controllers
- [`AuthController`](backend/src/main/java/com/example/banking/controller/AuthController.java):
  - /signup → create user + JWT
  - /login → authenticate + JWT
  - /forgot-password → generate OTP (silent if email unknown)
  - /reset-password → validate OTP + update password
- [`AccountController`](backend/src/main/java/com/example/banking/controller/AccountController.java):
  - /deposit, /withdraw, /transfer (state‑changing, all `@Transactional` at service layer)
  - /transactions → chronological list mapped to DTOs

Authentication principal extracted from `Authentication.getName()` (username).

### Service Logic
- [`AuthService`](backend/src/main/java/com/example/banking/service/AuthService.java):
  - Signup: uniqueness checks, BCrypt hashing, initial balance=0
  - Login: delegates to Spring AuthenticationManager
  - Forgot password: generates 6-digit numeric OTP (SecureRandom), stores token row, emails OTP
  - Reset password: validates token (not used + not expired) then updates hash
- [`AccountService`](backend/src/main/java/com/example/banking/service/AccountService.java):
  - Validates positive amounts (string parsed to `BigDecimal`, sets scale=2)
  - Atomic balance updates wrapped in `@Transactional`
  - Transfer: prevents self-transfer, ensures sender has funds, creates symmetric OUT/IN transactions
  - All operations append a [`Transaction`](backend/src/main/java/com/example/banking/model/Transaction.java) row
- [`EmailService`](backend/src/main/java/com/example/banking/service/EmailService.java) wraps `JavaMailSender` for simple text emails.

### Security
- [`SecurityConfig`](backend/src/main/java/com/example/banking/security/SecurityConfig.java):
  - Stateless (JWT) sessions
  - Permits `/api/auth/**`; everything else requires authentication
  - Registers custom `JwtAuthenticationFilter` before `UsernamePasswordAuthenticationFilter`
  - Configures `DaoAuthenticationProvider` with BCrypt encoder
- [`CustomUserDetailsService`](backend/src/main/java/com/example/banking/security/CustomUserDetailsService.java):
  - Loads user by username, exposes `ROLE_USER`
- [`JwtUtil`](backend/src/main/java/com/example/banking/security/JwtUtil.java):
  - Builds HS256 token with subject=username, issuedAt, expiration
  - Validates signature + expiry
- [`JwtAuthenticationFilter`](backend/src/main/java/com/example/banking/security/JwtAuthenticationFilter.java):
  - Extracts Bearer token
  - Validates via `JwtUtil`
  - Loads user details and populates `SecurityContextHolder`
  - Request proceeds to controller only after authentication set

JWT secret & expiry pulled from `application.properties`. In production: inject via environment / secrets manager; never commit real secrets (current repo values should be replaced).

### Error Handling
- [`GlobalExceptionHandler`](backend/src/main/java/com/example/banking/exception/GlobalExceptionHandler.java):
  - `IllegalArgumentException` → 400 JSON {error: "..."}
  - Validation errors → 400 map of field → message
  - Fallback → 500 {error: "Internal error"}
UI surfaces `error` or generic message.

### Transactional Integrity
`@Transactional` on mutating service methods ensures:
- Either balance + transaction record both persist or both roll back
- Default isolation (InnoDB REPEATABLE READ) is acceptable here; for high concurrency & overdraft prevention a pessimistic or optimistic lock could be introduced (e.g. `@Lock` or version field).

### Monetary Handling
Amounts accepted as string (DTO) → parsed to `BigDecimal` → validated > 0 → normalized to scale=2 with HALF_UP rounding.

### Password Reset Flow
1. Client POST /auth/forgot-password {email}
2. Service generates OTP token, stores with expiry, emails silently (no enumeration)
3. Client collects OTP from email → POST /auth/reset-password {token,newPassword}
4. Token marked used; password re-hashed

### Request Lifecycle (Example: Deposit)
HTTP POST /api/account/deposit  
→ Spring Security chain → `JwtAuthenticationFilter` validates token & sets authentication  
→ `AccountController.deposit()` extracts principal  
→ `AccountService.deposit()` parses amount, updates balance, persists transaction  
→ Response returns new balance (BigDecimal serialized as number)  

### Test
- [`com.example.banking.JwtUtilTest`](backend/src/test/java/com/example/banking/JwtUtilTest.java) verifies token generation, validity, and subject extraction for `JwtUtil`.

### Dependencies (Key)
Declared in [`backend/pom.xml`](backend/pom.xml):
- spring-boot-starter-web (REST)
- spring-boot-starter-security (auth)
- spring-boot-starter-data-jpa (ORM)
- spring-boot-starter-validation (bean validation)
- spring-boot-starter-mail (SMTP)
- jjwt (JWT creation & parsing)
- mysql-connector-j (runtime driver)
- spring-boot-starter-test (JUnit + test infra)

### Configuration
- [`application.properties`](backend/src/main/resources/application.properties): DB, JWT, mail, logging
- Move secrets to environment variables for production (`SPRING_DATASOURCE_PASSWORD`, etc.)

### Performance / Scaling Considerations
- Current transaction listing loads entire user history; for large histories introduce pagination (Spring Data `Pageable`)
- Add indexes on `transactions.user_id` and `transactions.created_at`
- Introduce caching for user lookups (e.g. `@Cacheable`) if needed

### Security Considerations (Improvements)
- Rotate JWT secret regularly
- Add password complexity & rate limiting (login + OTP requests)
- Store password reset tokens hashed (treat OTP like a credential)
- Add audit logging
- Use HTTPS (TLS termination in front of app)

### Extensibility Ideas
- Add account numbers & multiple accounts per user
- Add statement export endpoint (PDF)
- Add role-based admin endpoints
- Introduce optimistic locking on `User` (version column) for safer concurrent balance updates

### Example JSON Flows

Signup:
```
POST /api/auth/signup
{ "username": "alice", "email": "alice@example.com", "password": "Secret123" }
→ 200 { token, username, email, balance: 0.00 }
```

Transfer:
```
POST /api/account/transfer
Authorization: Bearer <JWT>
{ "targetUsername": "bob", "amount": "25.00" }
→ 200  (new sender balance)
```

Transactions Response (excerpt):
```
[
  { "id": 5, "type": "TRANSFER_OUT", "amount": "25.00", "description": "bob", "createdAt": "2024-05-12T10:15:20.123" },
  { "id": 4, "type": "DEPOSIT", "amount": "100.00", "description": null, "createdAt": "2024-05-12T10:10:00.456" }
]
```

### Common Error Cases
- Invalid amount (<=0 or not numeric) → 400 {error:"Invalid amount"/"Amount must be positive"}
- Insufficient funds → 400 {error:"Insufficient funds"}
- Transfer to self → 400 {error:"Cannot transfer to self"}
- Duplicate username/email on signup → 400 {error:"Username already taken"}

### Build & Run (Production Notes)
```
mvn clean package
java -jar target/banking-management-system-0.0.1-SNAPSHOT.jar \
  --spring.datasource.password=... \
  --app.jwt.secret=... \
  --spring.mail.password=...
```
Use environment or external config (Docker secrets, Vault) for credentials.

### Frontend Interaction
Frontend stores JWT in `localStorage` and sends `Authorization: Bearer <token>`; on 401 it should redirect to login (basic handling present). No refresh tokens: re-login after expiry.

### Limitations
- No pagination / sorting API parameters
- No optimistic locking on balance
- No separate audit trail beyond transactions table
- Plain OTP stored in DB (improve by hashing)

### Testing
Add more service-level tests (Deposit/Transfer edge cases) and security integration tests in future. Current sample test: [`JwtUtilTest`](backend/src/test/java/com/example/banking/JwtUtilTest.java).

---

## Summary
The backend is a stateless JWT-secured REST API implementing basic monetary operations with transactional integrity, validation, and layered architecture. Extend with pagination, stronger security controls, and improved token handling for production readiness.