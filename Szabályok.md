# ⚡ Fejlesztési Irányelvek

## 🛠️ Alapok  

> ### 🚀 Gyors kezdés  
> ```sh
> git clone https://github.com/CaffeineCoderz/Fungorium.git
> cd Fungorium
> ```


> **💡 Tipp:** Mielőtt fejlesztésbe kezdesz, ellenőrizd, hogy érkezett-e új commit! Ha igen, először futtasd:  
> ```sh
> git pull
> ```
> Majd csak ezután kezdj el dolgozni.  

> **⚠️ Figyelmeztetés:** Ha nem érted, miért úgy van írva a kód, vagy nem tudod, mi történt egy conflict során, akkor **előbb kérdezz!**  
> Valószínűleg más is dolgozott vele, és lehet, hogy a funkció már elkészült.  

---

## 🌿 Branchek  

### 🚀 Release branch  
> **❗ Fontos:** Ez a **stabil** branch, ahol a kódnak működnie kell, és a build folyamatnak sikeresen le kell futnia.  
> * 🔄 **Merge szabály:** `Release branchről nem mergelünk semerre!`  

---

### 🔧 Main branch  
> **ℹ️ Megjegyzés:**  
> Itt a kód széteshet, de jó lenne, ha legalább minimálisan működne gyors debuggolás céljából.  
> Ez lényegében a **fejlesztői branch**, ahonnan mindenki pull-ol.  
> * 🔄 **Pull Request Merge szabály:** `Release branch ← Main`  

---

### 💻 <Saját> branch  
> **ℹ️ Megjegyzés:**  
> Itt dolgozol a saját fejlesztéseiden. Minél gyakrabban **pusholj**, hogy a többiek is tudjanak alkalmazkodni a változásaidhoz.  
> * 🔄 **Pull Request Merge szabály:** `Main ← <Saját> branch`  

---

## 📌 Közérdekű infók  
> **ℹ️ Megjegyzés:** A projektben **nincs JUnit tesztelés**. Minden tesztet **kézzel** írunk és futtatunk.  
