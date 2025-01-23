# 6.0 Ispitivanje programskog rješenja
  Ovo poglavlje treba opissti provedena ispitivanja implementiranih funkcionalnosti na razini komponenti i sustava. Fokus je na odabiru i izvedbi ispitnih slučajeva koji obuhvaćaju redovne, rubne uvjete i testiranje grešaka, kao i upotrebu odgovarajućih alata za provedbu testiranja.

## 6.1 Ispitivanje komponenata
  Cilj ispitivanja komponenti je provjera osnovnih funkcionalnosti implementiranih u razredima sustava. Ovdje je potrebno izolirati svaku komponentu kako bi se testirala njezina ispravnost i reakcija na različite scenarije.
Test 1

1.Dodavanje novog usera s jedinstvenim e-mailom
2.Ulazni podaci:
{
  "firstName": "tomi2",
  "lastName": "tomic2",
  "email": "testmail@sfajfjsfjs.nnn",
  "userRole": "NORMAL_USER"
}

Očekivani rezultat:
{
  "message": "Uspješna registracija",
  "data": null
}
Dobiveni rezultat:
{
  "message": "Uspješna registracija",
  "data": null
}
 (prolaz)
3.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/user/addNew
Izvorni kod:
###
POST http://webovci.onrender.com/api/user/addNew
Content-Type: application/json

{
  "firstName": "tomi2",
 	 "lastName": "tomic2",
  "email": "testmail@sfajfjsfjs.nnn",
  "userRole": "NORMAL_USER"
}





 
Test 2
1.	Dodavanje novog usera s postojećim e-mailom
2.	Ulazni podaci:
{
  "firstName": "tomi2",
  "lastName": "tomic2",
  "email": "testmail@sfajfjsfjs.nnn",
  "userRole": "NORMAL_USER"
}

Očekivani rezultat:
{
  "message": "Korisnik s emailom: testmail@sfajfjsfjs.nnn već postoji",
  "data": null
}
Dobiveni rezultat:
{
  "message": "Korisnik s emailom: testmail@sfajfjsfjs.nnn već postoji",
  "data": null
} (prolaz)
3.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/user/addNew
	Izvorni kod:
###
POST http://webovci.onrender.com/api/user/addNew
Content-Type: application/json

{
  "firstName": "tomi2",
 	 "lastName": "tomic2",
  "email": "testmail@sfajfjsfjs.nnn",
  "userRole": "NORMAL_USER"
}
 
Test 3
1.Dodavanje nove zgrade
2.Ulazni podaci:
{
  "address": "Zagreb 39A",
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 19
}
Očekivani rezultat:
{
  "id": 8,
  "address": "Zagreb 39A",
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 19
}Dobiveni rezultat:
{
  "id": 8,
  "address": "Zagreb 39A",
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 19
} (prolaz)
3.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/apartment-buildings/new
	Izvorni kod:
###
POST http://webovci.onrender.com/api/apartment-buildings/newContent-Type: application/json
	
{
  "address": "Zagreb 39A",
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 19
	}
 
Test 4
1.	Dodavanje korisnika u zgradu 
Ulazni podaci:
{
  "user": {
    "email": "ivoivic@gmail.com"
  },
  "apartmentBuilding": {
    "id": 8
  },
  "isRepresentative": false
}
Očekivani rezultat:
{
  "message": "Korisnik uspješno dodan u zgradu",
  "data": null
}
Dobiveni rezultat:
{
  "message": "Korisnik uspješno dodan u zgradu",
  "data": null
} (prolaz)
2.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/apartment-buildings/new
3.	Izvorni kod:
POST http://webovci.onrender.com/api/user/addUserBuilding
	Content-Type: application/json

{
       "userEMail": "ivoivic@gmail.com",
       "buildingID": 8,
       "isRepresentative": false
	  }
 
Test 5
1.	Dodavanje korisnika koji je već u zgradi u zgradu
2. Ulazni podaci:
{
  "user": {
    "email": "ivoivic@gmail.com"
  },
  "apartmentBuilding": {
    "id": 8
  },
  "isRepresentative": false
}
Očekivani rezultat:
{
  "message": "Korisnik s emailom: ivoivic@gmail.com je već u zgradi s Id-om: 8",
  "data": null
}Dobiveni rezultat:
{
  "message": "Korisnik s emailom: ivoivic@gmail.com je već u zgradi s Id-om: 8",
  "data": null
} (prolaz)
3.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/apartment-buildings/new
	Izvorni kod:
POST http://webovci.onrender.com/api/user/addUserBuilding
 Content-Type: application/json

{
       "userEMail": "ivoivic@gmail.com",
       "buildingID": 8,
       "isRepresentative": false
	  }
 
Test 6
1.NEIMPLEMENTIRANA FUNKCIONALNOST
2.	Dodavanje zgrade s apsurdno velikim brojem stanova
Ulazni podaci:
{
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 10000000000000
}Očekivani rezultat:

	Neki oblik greske
Dobiveni rezultat:
{
  "timestamp": "2025-01-20T18:03:34.556+00:00",
  "status": 400,
  "error": "Bad Request",
  "path": "/api/apartment-buildings/new"
} (prolaz)
3.	Postupak ispitivanja:
poslan post request s ulaznim podacima na http://webovci.onrender.com/api/apartment-buildings/new
	Izvorni kod:
POST http://webovci.onrender.com/api/apartment-buildings/new
Content-Type: application/json

{
  "zipCode": 10010,
  "city": "Zagreb",
  "numberOfIndividualApartments": 10000000000000
	}

6.2