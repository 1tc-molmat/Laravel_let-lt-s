# Laravel telepítési útmutató (kétféle módon)

> Ez a leírás két, gyakran használt telepítési módszert mutat be: **(A)** Composer `create-project` módszer és **(B)** a globális `laravel` installer használata. Mindkettő lépésről lépésre szerepel.

---

## Előfeltételek (2025-ben ajánlott)
- **PHP**: minimum **8.2** (ellenőrizd: `php -v`).  
- **Composer**: telepítve és elérhető a parancssorból (`composer -V`).  
- **Git** (ajánlott): `git --version`.  
- **Node.js + npm** vagy **Bun** (ha frontend asseteket akarsz fordítani): `node -v` és `npm -v`.  
- **Adatbázis**: MySQL / MariaDB / PostgreSQL / SQLite stb.  
- Webserver (fejlesztéshez nem kötelező): Apache vagy Nginx.  
- (Opcionális) Docker, ha Sail-t vagy konténereket szeretnél használni.

> Megjegyzés: a Laravel aktuális minimális PHP verziója változhat új major kiadásoknál — a fent megadott érték 2025 körüli verziókhoz igazodik. Mindig ellenőrizd a hivatalos dokumentációt, ha a legfrissebb kompatibilitás érdekel.

---

# A) Telepítés — **Composer `create-project` módszer** (gyors, egyszerű)
1. Nyisd meg a terminált / PowerShell-t.
2. Lépj abba a mappába, ahova létre akarod hozni a projektet, pl. `cd ~/projects`.
3. Fussasd a következőt (példa: projekt neve `my-app`):

```
composer create-project laravel/laravel my-app
```

4. Lépj be a projekt mappájába:

```
cd my-app
```

5. Másold az `.env` fájlt (ha nincs automatikusan):

```
cp .env.example .env
```
(Windows PowerShell-ben: `copy .env.example .env`)

6. Generáld az alkalmazás kulcsot:

```
php artisan key:generate
```

7. Állítsd be az `.env` fájlban az adatbázis kapcsolatot (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) és egyéb környezeti beállításokat.

8. Telepítsd a frontend függőségeket (ha szükséges):

```
npm install
# vagy
bun install
```

9. Futtasd a buildet (ha használsz Vite / Mix / egyéb setup-ot):

```
npm run dev        # fejlesztői mód (Vite)
npm run build      # sorozatban történő build
```

10. Indítsd el a beépített fejlesztői szervert:

```
php artisan serve
```

Majd nyisd meg: `http://127.0.0.1:8000`

---

# B) Telepítés — **Globális `laravel` installer használata** (`laravel new`)
> Ezzel a módszerrel előbb telepíted a `laravel` parancsot globálisan, majd azzal hozol létre új projektet.

1. Telepítsd a Laravel installert Composer-rel (egyszer kell csak megtenni):

```
composer global require laravel/installer
```

2. Győződj meg róla, hogy Composer globális `vendor/bin` útvonal szerepel a PATH-ban:
- macOS / Linux: add hozzá `~/.composer/vendor/bin` vagy `~/.config/composer/vendor/bin` (a rendszeredtől függően).
- Windows: `%USERPROFILE%\AppData\Roaming\Composerendorin`

Példa (Linux/macOS, bash/zsh):

```
export PATH="$HOME/.config/composer/vendor/bin:$PATH"
# vagy ha régebbi Composer:
export PATH="$HOME/.composer/vendor/bin:$PATH"
```

3. Hozz létre új projektet:

```
laravel new my-app
```

A fenti parancs létrehozza a `my-app` mappát és telepíti a szükséges fájlokat.

4. Folytasd a lépéseket ugyanúgy, mint az A módszernél: `.env` beállítása, `php artisan key:generate`, `npm install` és `php artisan serve`.

---

## Opcionális módszerek / tippek
- **Docker / Laravel Sail** — ha konténerizált környezetet szeretnél:

```
# Példa: Sail alapú projekt létrehozása Composer-rel
composer create-project laravel/laravel my-app
cd my-app
./vendor/bin/sail up -d
./vendor/bin/sail shell
php artisan migrate
```

- **Engedélyek Linux szerveren** (ha fájl jogosultságokkal baj van):

```
sudo chown -R $USER:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

- **Migrációk futtatása**:

```
php artisan migrate
```

- **Karbantartás/Cache**:

```
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## Hibakeresés — gyakori problémák
- **Composer hibák**: frissítsd a Composert (`composer self-update`) vagy ellenőrizd a PHP verziót (`php -v`).
- **PATH probléma a `laravel` parancsnál**: győződj meg róla, hogy a Composer globális bin mappája szerepel-e a PATH-ban.
- **.env hiánya vagy rossz DB beállítás**: ellenőrizd és állítsd be helyesen az adatbázis kapcsolatot, majd futtasd `php artisan migrate`.
- **Node/Vite build hibák**: ellenőrizd a Node verziót, és fusd újra az `npm install`-t, illetve nézd meg a pontos hibát a terminálban.

---

## Rövid összefoglaló (lépések átfogóan)
1. Telepítsd: PHP >= 8.2, Composer, Git, Node/Bun.  
2. Válassz módszert:
   - **Composer:** `composer create-project laravel/laravel my-app`
   - **Installer:** `composer global require laravel/installer` → `laravel new my-app`
3. `.env` beállítás → `php artisan key:generate` → `npm install` → `php artisan serve` vagy Sail használata Docker-rel.  
4. Migrációk: `php artisan migrate`

---

Készen is vagy — ez az útmutató lefedi a leggyakoribb telepítési módokat és lépéseket. Ha szeretnéd, elkészíthetek egy rövidebb "one-liner" telepítési parancsot is (pl. Docker/Sail alapú), vagy hozzáadok platform-specifikus (Windows / macOS / Linux) részleteket.

