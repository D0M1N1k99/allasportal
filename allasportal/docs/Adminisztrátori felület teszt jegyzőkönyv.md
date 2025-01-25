# Teszt Jegyzőkönyv 2 – Adminisztrátori felület: Felhasználók kezelése  

**Tesztelést végezte:** Lukács Dominik  
**Operációs rendszer:** Ubuntu (22.04)  
**Böngésző:** Mozilla Firefox 
**Dátum:** 2025.01.25  
**Talált hibák száma:** 3  

---

## Admin funkciók tesztelése  

### Felhasználók listázása  
1. Az admin felület „Felhasználók kezelése” menüpontjára kattintva helyesen betöltődött a felhasználók listája.  
2. A lista tartalmazta a következő adatokat:  
   - *Név*  
   - *Email cím*  
   - *Regisztráció dátuma*  
   - *Jogosultság (admin vagy felhasználó)*  

---

### Új felhasználó hozzáadása  
1. A „Felhasználó hozzáadása” gombra kattintva az oldal helyesen betöltődött.  
2. **Üres mezők tesztelése**: Nem adtam meg adatokat, az alábbi hibaüzenetek jelentek meg:  
   - *„A név kitöltése kötelező!”*.  
   - *„Az email cím nem lehet üres!”*.  
3. **Egyedi email cím ellenőrzés**: Ha létező email címet adtam meg, az alábbi üzenet jelent meg: *„Ez az email cím már regisztrált!”*.  
4. Helyes adatok megadása után az alábbi üzenet jelent meg: *„A felhasználó sikeresen hozzáadva!”*.  

---

### Felhasználó törlése  
1. A lista egy elemére kattintva, majd a „Törlés” gombra kattintva a rendszer eltávolította a felhasználót.  
2. A törlés után az alábbi üzenet jelent meg: *„Felhasználó sikeresen törölve!”*.  
3. **Hiba**: Törölt felhasználó után az adatbázis nem frissült megfelelően, és az admin panel még mindig listázta a törölt felhasználót.  

---

## Összegzés  
- **Talált hibák száma:** 3  
  1. Törölt felhasználók még mindig megjelennek az admin panel listájában.  
  2. Üres email mező esetén a rendszer nem mindig ad vissza hibaüzenetet.  
  3. Az admin panel betöltési ideje nagy adatbázis esetén lassú volt.  
- **Ajánlások:**  
  - Az admin felület adatfrissítési funkcióit javítani kell.  
  - Optimalizálni szükséges a felhasználók listájának betöltési idejét.
