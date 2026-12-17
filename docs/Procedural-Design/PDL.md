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

```text
PROCEDURE createBooking(studentId, equipmentId, start, end, purpose)
    IF end ≤ start OR start < NOW THEN RAISE "INVALID_PERIOD" ENDIF
    IF purpose IS EMPTY THEN RAISE "PURPOSE_REQUIRED" ENDIF

    equipment ← findEquipment(equipmentId)
    IF equipment.status IN (UNDER_REPAIR, MAINTENANCE_DUE, RETIRED) THEN
        RAISE "NOT_BOOKABLE"
    ENDIF

    cert ← latestCertificate(studentId)
    IF cert IS NULL OR cert.status ≠ VALID OR cert.expiry < end THEN
        RAISE "CERTIFICATE_EXPIRED_OR_REVOKED"
    ENDIF

    IF overlappingBookings(equipmentId, start, end) > 0 THEN
        RAISE "CONFLICT"                      // no double booking
    ENDIF

    booking ← saveBooking(studentId, equipmentId, start, end, purpose, PENDING_SUPERVISOR)
    notify(student.supervisor, "New booking request")
    RETURN booking
END PROCEDURE
```

## 3. Smart Locker Release (U1)



## 4. Return, Fine and Risk Check (U2)


