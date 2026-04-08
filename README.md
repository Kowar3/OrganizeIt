# OrganizeIt - Sistem za upravljanje događajima i resursima

**OrganizeIt** je sveobuhvatna web platforma namenjena organizatorima događaja i posetiocima. Sistem omogućava kreiranje kompleksnih događaja (sa pod-događajima),
prodaju ulaznica, rezervaciju dodatnih resursa (hrana, piće, oprema) i automatizovano obaveštavanje korisnika.

---

## 🎯 Cilj sistema

OrganizeIt omogućava digitalizaciju procesa organizacije događaja kroz:

- centralizovano upravljanje događajima
- pregled i rezervaciju resursa
- kupovinu karata
- praćenje rasporeda događaja

Sistem je kombinacija:

- web aplikacije (organizatori i dobavljači)
- mobilne aplikacije (posetioci)

---

## 🚀 Ključne Karakteristike

### Za Organizatore:

- **Upravljanje događajima:** Kreiranje glavnih događaja i hijerarhijski povezanih pod-događaja.
- **Monitoring resursa:** Praćenje dostupnosti opreme, hrane i pića u realnom vremenu.
- **Sistem obaveštenja:** Automatsko slanje notifikacija korisnicima u slučaju izmene termina ili otkazivanja.
- **Administracija karata:** Definisanje različitih tipova karata (VIP, Standard, Early Bird) sa ograničenim količinama.

### Za Posetioce:

- **Interaktivna kupovina:** Kupovina karata i rezervacija resursa kroz jedinstven proces.
- **Digitalni novčanik:** Sistem depozita i balansa za brze transakcije unutar aplikacije.
- **E-Ulaznice:** Generisanje PDF ulaznica sa jedinstvenim QR kodovima koji se šalju na email.
- **Personalizovani kalendar:** Pregled svih prijavljenih događaja na interaktivnom kalendaru.

---

## 🛠️ Tehnologije

- React.js
- React Native
- .NET Core
- MongoDB
- JWT

## 📋 Preduslovi

Da bi se pokrenuo projekat lokalno, potrebno je:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [MongoDB Community Server](https://www.mongodb.com/try/download/community)
- [MongoDB Compass](https://www.mongodb.com/products/compass) (opciono, za pregled baze)

## 🔧 Pokretanje aplikacije

### 1. Backend (API)

Potrebno je imati instaliran .NET 8 SDK i pokrenutu MongoDB instancu.

```bash
cd 'backend obe app'
dotnet restore
dotnet run
```

### 2. Web (Frontend)

Web portal za administratore i posetioce.

```bash
cd frontend-web
npm install
npm run dev
```

### 3. Mobile (Expo)

Mobilna aplikacija za posetioce i organizatore (skeniranje karata).

```bash
cd frontendMob
npm install
npx expo start
```

Nakon pokretanja, skenirati QR kod putem Expo Go aplikacije na telefonu.
