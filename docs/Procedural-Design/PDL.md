# PDL Pseudocode: e-LabRent

## 1. Login



## 2. Equipment Booking

```text
PROCEDURE validateScan(token, slotId)
    pass ← findPassByToken(token)
    IF pass IS NULL OR signatureValid(token) = FALSE THEN
        logAccess(slotId, DENIED)
        RETURN "BAD_SIGNATURE"
    ENDIF
    IF pass.status ≠ ACTIVE THEN RETURN "PASS_USED_OR_EXPIRED" ENDIF
    IF NOW < pass.validFrom THEN RETURN "TOO_EARLY" ENDIF
    IF NOW > pass.validUntil THEN RETURN "EXPIRED" ENDIF

    attempts ← 0
    WHILE attempts < 2 AND unlock(slotId) = FALSE DO   // retry once
        attempts ← attempts + 1
    ENDWHILE
    IF attempts = 2 THEN
        notifyTechnician("Locker fault")
        RETURN "LOCKER_UNAVAILABLE"
    ENDIF

    booking ← findBooking(pass.bookingId)
    pass.status ← USED
    booking.status ← ACTIVE
    logAccess(slotId, RELEASE)
    RETURN "SLOT_OPEN"
END PROCEDURE
```

## 3. Smart Locker Release (U1)



## 4. Return, Fine and Risk Check (U2)


