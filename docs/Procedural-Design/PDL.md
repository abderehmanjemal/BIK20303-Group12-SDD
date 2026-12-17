# PDL Pseudocode: e-LabRent

## 1. Login



## 2. Equipment Booking



## 3. Smart Locker Release (U1)



## 4. Return, Fine and Risk Check (U2)

```text
PROCEDURE processReturn(barcode, condition)
    equipment ← findByBarcode(barcode)
    booking ← activeLoan(equipment)
    IF booking IS NULL THEN RAISE "NO_ACTIVE_LOAN" ENDIF

    // Fine: late hours rounded up to whole days × daily rate
    IF NOW > booking.end THEN
        days ← CEILING(hoursBetween(booking.end, NOW) / 24)
        createFine(booking, days × equipment.category.finePerDay)
    ENDIF

    // U2: update usage and compute the risk score
    equipment.hoursSinceService ← equipment.hoursSinceService + hoursUsed(booking)
    u ← MIN(equipment.hoursSinceService / hourThreshold, 1)
    f ← MIN(faultsInLast30Days(equipment) / faultThreshold, 1)
    score ← 100 × (0.5 × u + 0.5 × f)

    IF u = 1 OR f = 1 THEN
        raiseMaintenanceAlert(equipment, score)
    ENDIF

    IF condition = FAULTY THEN
        equipment.status ← UNDER_REPAIR       // corrective task created
    ELSE IF u = 1 OR f = 1 THEN
        equipment.status ← MAINTENANCE_DUE
    ELSE
        equipment.status ← AVAILABLE
    ENDIF

    booking.status ← CLOSED
    RETURN score
END PROCEDURE
```
