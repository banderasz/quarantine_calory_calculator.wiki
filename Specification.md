## Fogalmak:
* Étel, amelyek önmagábann, vagy más ételekkel együtt receptet alkotva elfogyasztása kerülhet. Tulajdonságai: kalória, fehérje, zsír, szénhidrát, rost, cukor és folyadék tartalma 100 grammban, étel neve ami egyedi id.
* Recept, ételek összessége, amely elfogyasztásra kerülhet. Tulajdonságai: recept neve, ami egyedi id.
* Ember: egy egyén, aki fogyaszt és egy háztartáshoz tartoik. Tulajdonságai: Egyedi id, név, magasság, súly, nem, életmód fajtája (ülő, mozgó, sportoló)



## Use-casek:
* Ételek hozzáadása az adatbázishoz a felhasználó által (néhány példa beéptetten található az adatbázisban)
* Receptek hozzáadása az adatbázishoz a felhasználó által (néhány példa beéptetten található az adatbázisban)
* Felhasználó regisztrálása, ennek során új háztartás létrehozása vagy csatlakozás meglévőhöz
* Ételek hozzáadása a háztartáshoz (bevásárlás)
* Fogyasztás felvitele, egy ember elfogyaszt egy ételt/receptnek megfelelő ételeket a háztartásból
* Értesítés a napi folyadék és tápanyag bevitelről
* Tartalék számítása a háztartás tagjai számára (kalória elegendő 7 napra)

## Adatbázis tervezése
* Food
  * name (unique)
  * protein
  * fat
  * carbohydrate
  * water
  * fiber
  * sugar
* Recipe
  * name (unique)
  * description
  * type (optional)
* Ingredients
  * recipe_name (foreign_key)
  * food_name (foreign_key)
  * amount
* People
  * id
  * name
  * weight
  * height
  * sex
  * activity
  * household (foreign_key)
* Household 
  * id
* Reserve
  * household (foreign_key)
  * food_name (foreign_key)
  * amount
* Consumption
  * people_id(foreign_key)
  * food_name (foreign_key)
  * amount
  * date