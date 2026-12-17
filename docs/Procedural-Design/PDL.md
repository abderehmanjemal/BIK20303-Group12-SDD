# PDL Pseudocode: e-LabRent

## 1. Login

```text
PROCEDURE login(email, password)
    user ← findUserByEmail(email)
    IF user IS NULL OR user.isActive = FALSE THEN
        RETURN "INVALID_LOGIN"
    ENDIF
    IF hash(password) ≠ user.passwordHash THEN
        user.failedAttempts ← user.failedAttempts + 1
        RETURN "INVALID_LOGIN"
    ENDIF
    user.failedAttempts ← 0
    RETURN createSession(user)
END PROCEDURE
```

## 2. Equipment Booking



## 3. Smart Locker Release (U1)



## 4. Return, Fine and Risk Check (U2)


