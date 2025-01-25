# Teszt Jegyzőkönyv 4 – Jelentkezések kezelése  

**Tesztelést végezte:** Hajdu Bence NX9PDO
**Operációs rendszer:** Windows 10  
**Böngésző:** Opera 
**Dátum:** 2025.01.25  
**Talált hibák száma:** 3  

---

## Felhasználói jelentkezések kezelése  

### Jelentkezési űrlap tesztelése  
1. Az állás részletei oldal „Jelentkezés” gombjára kattintva az űrlap megfelelően betöltődött.  
2. **Üres mezők tesztelése**: Nem töltöttem ki a mezőket, az alábbi hibaüzenetek jelentek meg:  
   - *„A név mező kitöltése kötelező!”*.  
   - *„Az email cím nem lehet üres!”*.  
   - *„Önéletrajz feltöltése kötelező!”*.  
3. **Érvénytelen email tesztelése**: Ha rossz formátumú email címet adtam meg (pl. „peldaemail”), az alábbi hibaüzenet jelent meg: *„Az email formátuma érvénytelen!”*.  
4. Helyesen kitöltött mezők után az üzenet: *„Jelentkezés sikeresen elküldve!”*.  

---

### Admin: Jelentkezések listázása  
1. Az admin felületen a jelentkezések listája helyesen megjelent, tartalmazva az alábbi adatokat:  
   - Jelentkező neve  
   - Email címe  
   - Telefonszáma  
   - Jelentkezés dátuma  
2. **Szűrés funkciók**:  
   - Név alapján történő szűrés pontos találatokat adott vissza.  
   - Dátum szerinti szűrésnél az eredmények helyesen jelentek meg.  

---

### Jelentkezések törlése  
1. A jelentkezés törlésére kattintva egy megerősítési ablak jelent meg.  
2. A törlés után az alábbi üzenet jelent meg: *„A jelentkezés sikeresen törölve!”*.  
3. **Hiba**: Néha a törölt jelentkezések a lista frissítése nélkül továbbra is megjelentek.  

---

## Összegzés  
- **Talált hibák száma:** 3  
  1. Törölt jelentkezések néha továbbra is megjelennek a listában, amíg az oldal frissítése nem történik meg.  
  2. Ha az önéletrajz formátuma nem támogatott (pl. .png), a rendszer nem adott vissza megfelelő hibaüzenetet.  
  3. Nagy számú jelentkezés esetén az admin listázó oldala lassan tölt be.  
- **Ajánlások:**  
  - Javítani kell a törlés utáni frissítési funkciót.  
  - Az önéletrajz fájlformátumának kezelését alaposabb validálással kell bővíteni.  
  - Optimalizálni szükséges a jelentkezések adminisztrációját nagyobb adatmennyiség esetén.  
