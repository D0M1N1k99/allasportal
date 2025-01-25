# Teszt Jegyzőkönyv 5 – Felhasználói profil kezelés  

**Tesztelést végezte:** Hajdu Bence  NX9PDO
**Operációs rendszer:** Windows 10  
**Böngésző:** Microsoft Edge  
**Dátum:** 2025.01.25  
**Talált hibák száma:** 2  

---

## Felhasználói műveletek tesztelése  

### Felhasználói adatok megtekintése  
1. Bejelentkezés után a navigációs sáv jobb oldalán megjelent a felhasználó neve.  
2. A „Fiókom” menüpontra kattintva helyesen betöltődött az adatokat tartalmazó oldal, amely tartalmazta:  
   - Név  
   - Email  
   - Telefonszám  
   - Regisztráció dátuma  

---

### Felhasználói adatok módosítása  
1. A „Fiókom” oldalon a telefonszám és email mezők módosíthatók voltak, míg a név és regisztráció dátuma írásvédettek voltak.  
2. **Hibás adatok tesztelése**:  
   - Ha az email cím mezőt üresen hagytam, az alábbi hibaüzenet jelent meg: *„Az email cím kitöltése kötelező!”*.  
   - Helytelen email formátum esetén (pl. „peldaemail.hu”) a rendszer az alábbi üzenetet adta vissza: *„Az email cím formátuma érvénytelen!”*.  
   - Telefonszám mezőbe nem számokat írva a következő hibaüzenet jelent meg: *„A telefonszám csak számokat tartalmazhat!”*.  
3. Helyes adatokkal (pl. „Email: teszt@gmail.com, Telefonszám: 06301234567”) a módosítás sikeres volt, és az alábbi üzenet jelent meg: *„Adatok sikeresen frissítve!”*.  
4. **Hiba**: Ha a telefonszám mezőt üresen hagytam, nem jelent meg hibaüzenet, de a módosítás mégis el lett mentve.  

---

### Jelszó módosítása  
1. A „Jelszó módosítása” oldalon három mező volt elérhető: *Régi jelszó, Új jelszó, Új jelszó megerősítése*.  
2. **Hibás adatok tesztelése**:  
   - Ha a régi jelszót helytelenül adtam meg, a következő hibaüzenet jelent meg: *„A régi jelszó nem megfelelő!”*.  
   - Ha az új jelszó kevesebb, mint 8 karakter volt, az alábbi üzenet jelent meg: *„Az új jelszónak legalább 8 karakter hosszúnak kell lennie!”*.  
   - Ha a két új jelszó mező nem egyezett, az üzenet: *„Az új jelszó és a megerősítés nem egyezik!”*.  
3. Helyes adatok megadása után az üzenet: *„Jelszó sikeresen módosítva!”*.  

---

## Összegzés  
- **Talált hibák száma:** 2  
  1. Ha a telefonszám mező üres, a rendszer nem ad vissza hibaüzenetet.  
  2. Jelszómódosításkor az érvénytelen karakterek hibakezelése hiányos.  
- **Ajánlások:**  
  - Az adatmezők validációját pontosítani kell.  

