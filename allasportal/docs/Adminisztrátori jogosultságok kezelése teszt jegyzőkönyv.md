# Teszt Jegyzőkönyv 6 – Adminisztrátor: Jogosultságkezelés  

**Tesztelést végezte:** Lukács Dominik  
**Operációs rendszer:** Windows 10  
**Böngésző:** Mozilla Firefox  
**Dátum:** 2025.01.25  
**Talált hibák száma:** 2  

---

## Admin funkciók tesztelése  

### Felhasználói jogosultságok kezelése  
1. Az admin felületen a „Felhasználók kezelése” menüpont alatt megjelent az összes regisztrált felhasználó listája.  
2. A jogosultságokat az alábbi értékek közül lehetett választani:  
   - Admin  
   - Felhasználó  
3. A jogosultságok szerkesztése során:  
   - Ha nem választottam új jogosultságot, az alábbi hibaüzenet jelent meg: *„Kérjük, válasszon érvényes jogosultságot!”*.  
   - Helyes választás esetén a mentés sikeres volt, és az üzenet: *„A jogosultságok sikeresen módosítva!”*.  

---

### Admin hozzáadása  
1. A „Új admin hozzáadása” menüpont alatt az űrlap betöltődött.  
2. **Hibás adatok tesztelése**:  
   - Ha a név mező üres volt, az alábbi üzenet jelent meg: *„A név mező kitöltése kötelező!”*.  
   - Ha az email mező érvénytelen volt, a következő üzenet jelent meg: *„Az email cím formátuma érvénytelen!”*.  
3. Helyes adatok megadása után az admin felhasználó sikeresen hozzáadódott, és az alábbi üzenet jelent meg: *„Az admin sikeresen létrehozva!”*.  

---

### Admin jogosultságok visszavonása  
1. A „Felhasználók kezelése” menüpont alatt admin felhasználó jogosultságának visszavonása tesztelésre került.  
2. A jogosultságok visszavonása után az üzenet: *„Admin jogosultság sikeresen visszavonva!”*.  
3. **Hiba**: A jogosultság visszavonása után a felhasználó továbbra is hozzáférhetett néhány admin funkcióhoz, amíg az oldal újra nem lett töltve.  

---

## Összegzés  
- **Talált hibák száma:** 2  
  1. Jogosultság visszavonása után az admin funkciók elérhetők maradtak oldalfrissítésig.  
  2. Admin hozzáadásakor az email formátum hibás validációt eredményezett egyes karaktereknél.  
- **Ajánlások:**  
  - Az admin funkciók elérését dinamikusan kell szabályozni jogosultság módosítása után.  
  - Az email mező validációját pontosítani kell.  
