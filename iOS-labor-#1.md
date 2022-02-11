# Mobilszoftver Laboratórium 1 - iOS: Meet World

## Az ész nélküli _copy-paste_-et a Laborvezető bűnteti!

## A labor témája

A labor során elkészített alkalmazás egy `iPhone` mobil kliens lesz, mely egy szerverhez kapcsolódik, ahol felhasználók koordinátáit és státuszát lehet eltárolni, illetve lekérdezni. A kliens meg fogja jeleníteni az összes felhasználót egy listában, illetve egy térkép nézeten.

A labor során érintett témák:

* iOS alkalmazások felhasználói felülete
* Storyboardok
* JSON feldolgozás
* Modális View Controller
* Gesztusfelismerők
* `KeyPath`
* Key-Value Observing (*KVO*)
* `MapKit`
* Hálózati kommunikáció

Az alkalmazást `Xcode 11`-zel, `Swift 4.2`-ben, `iOS 11` minimális operációs rendszer verzióval fogjuk elkészíteni.

## 1. Mac billentyűzet <a id="billentyuzet"></a>
Mac-ekhez külön Apple billentyűzetek léteznek, melyeken némiképp különbözőek a funkcióbillentyűk, és található rajtuk néhány extra gomb. Ezeken túl azonban a billentyűkiosztás megegyezik a standard PC-s billentyűzetekkel. A laborokban PC-s billentyűzetek vannak rákötve a Mac-ekre, melyeken elérhető minden szükséges gomb, azonban van néhány eltérés a Windowsos használathoz képest.

A legfontosabb különbség, hogy Mac-en `Command` (`⌘`) gomb van Windows gomb helyett. Ez a PC-s billentyűzeten alapesetben pont a Windows gombra képződik le. A `Control` (`⌃`), `Alt` és `Alt Gr` (Right Alt), Mac-en is ugyanúgy használatos. Mac-en az `Alt`ot `Option`nek (`⌥`) hívjuk.

*Mac-en a billentyűparancsok jelentős része nem a `Control`, hanem a `Command` billentyűvel válthatók ki, tehát `⌃+C` helyett `⌘+C`-t használunk!*

![](img/01_keyboard.png)

| A legfontosabb általános billentyűkombinációk                 | |
| --- | --- |
| `⌘+C`         | Copy                                          |
| `⌘+V`         | Paste                                         |
| `⌘+X`         | Cut                                           |
| `⌘+Z`         | Undo                                          |
| `⌘+⇧+Z`       | Redo                                          |
| `⌘+F`         | Keresés szövegben                             |
| `⌘+G`         | Következő találat kereséskor                  |
| `⌘+W`         | Ablak bezárása                                |
| `⌘+Q`         | Kilépés az alkalmazásból                      |
| `⌘+Space`     | *Spotlight* (gyorskereső, alkalmazásindtás)   |
| `⌘+→`         | Ugrás a sor végére (`End` helyett)            |
| `⌘+←`         | Ugrás a sor elejére (`Home` helyett)          |
| `⌘+↹`         | Futó alkalmazások közötti váltás              |


*A legtöbb Mac-es alkalmazásnál az alkalmazás ablakainak vagy ablakának bezárása után is tovább fut a program. A teljes kilépéshez a `⌘+Q`-t használhatjuk.*

## 2. A web API

### Új felhasználói státusz feltöltése

**HTTP művelet:** `POST`

**URI:** `http://meetworld.getsandbox.com/updateuser`

**Kérés (elküldött üzenet tartalma):**

```json
{
    "id": "Chosen username",
    "status": "OK",
    "lat": "35.88905",
    "lon": "-106.523438"
}
```

**Válasz:**

```json
{
    "result": "User updated",
    "status": "success"
}
```

### Felhasználók listájának letöltése

**HTTP művelet:** `GET`

**URI:** `http://meetworld.getsandbox.com/users`

**Válasz:**

```json
[{
    "id": "user1",
    "status": "OK",
    "lat": "35.88905",
    "lon": "-106.523438"
},
{
    "id": "user2",
    "status": "OK",
    "lat": "35.88905",
    "lon": "-106.523438"
}]
```

## 3. Az alkalmazás elkészítésének lépései

### Üzenetek megjelenítése
> Nyissuk meg az Xcode alkalmazást és válasszuk a felugró ablakban a _Create a new Xcode project_ menüpontot.

<img src="img/001_xcode_welcome.png" alt="02" style="width:50%;"/>

> Válasszuk ki az iOS platformot a lehetőségek közül.

<img src="img/001_choose_platform.png" alt="02" style="width:66%;"/>

> Hozzunk létre egy új, `App` projektet, **`MeetWorld`** névvel. 
>
> A programozási nyelvet állítsuk `Swift`-re!
>
> Az **Interface**-t pedig állítsuk `Storyboard`-ra!

<img src="img/02_new_project.png" alt="02" style="width:66%;"/>

> A felugró ablakban válasszuk ki a `Documents` könyvtárat, ahová a projektünket fogja elmenteni az Xcode!

Valami ilyesmi fog fogadni minket:

<img src="img/003_Xcode_UI.png" alt="02" style="width:80%;"/>

Baloldalt van a `Navigators` panel azon belül is a `Project Navigator` fül: Itt láthatjuk a forrásait a projektjeinknek. 

Középen van a szerkesztő nézet. Ebben egy projekt létrehozásakor a projekt beállításait láthatjuk. Ha más forrásfájlt választunk ki, akkor az fog megjelenni itt. 

Jobb oldalt az `Inspectors` panel látható, ami az egyes forrásokhoz tartozó ~properties paneleket tartalmazza. Attól függően változik a tartalma, amilyen forrásfájlt nyitunk meg. 

> Hogy tiszta lappal induljunk, töröljük ki a projektből a `ViewController.swift` fájlt (keressük ki a `Project Navigator`-ban és jobbklikk)!

> Majd nyissuk meg a `Storyboard`ot (csak egyszer kattintsunk rá és meg is nyílik)!

<img src="img/004_Xcode_storyboard.png" alt="02" style="width:80%;"/>

A Storyboard két részre oszlik: A bal oldalon található a `Document Outline` panel, ami a jeleneteket (durva közelítésben ViewControllereket) és azok tartalmát listázza.

A nézet nagy részében pedig az egyes jeleneteket és azok kapcsolatát látjuk.

 > Jelöljük ki a View Controller jelenetet (Document Outline-ban vagy a jelenet fölötti csíkra sima kattintva) és onnan is töröljük ki az üres `View Controller` jelenetet a `Backspace` vagy a `Delete` gomb megnyomásával! 

<!-- -->

> Adjunk hozzá a `Main.storyboardhoz` egy `Table View Controller`t a jobb felül található `Objects library`-ből (billentyűkombináció: `⌘+Shift+L`).

<img src="img/02_1_object_library.png"  alt="02_1" style="width:60%;"/>

A felső keresőmezőt érdemes használni.

<img src="img/02_2_object_library.png"  alt="02_1" style="width:60%;"/>

 >Az `Attributes inspector`ban állítsuk be, hogy ez legyen a `Storyboard` `Initial View Controller`e:

<img src="img/03_initial_vc.png" alt="03" style="width:50%;"/>

> Válasszuk ki a `Table View`-ban lévő egyetlen *prototípus cellát*!(Érdemes először a `Document Outline`-ban próbálkozni.)

<img src="img/04_01_tableviewcell.png" alt="04" style="width:40%;"/>

> Az `Attributes inspector`ban állítsuk be a `Style`-t **Subtitle**-re és az `Identifier`t **UserStatusCell**re:

<img src="img/04_tableviewcell.png" alt="04" style="width:50%;"/>

> Hozzunk létre egy új osztályt **`UsersViewController`** névvel, mely `UITableViewController`ből származik:

> Válasszuk ki a File / New / File... menüpontot!

Ha nem találnánk hírtelen a menüsort, az nem véletlen. OS X-en az minden esetben a képernyő felső sávjában található. Mindig annak az alkalmazásnak a menüsora látszik, ami a fókuszban van.

Alternatív megoldás, hogy a `Project Navigator`-on a jobblikk-re előjövő menüben válasszuk ki a `File...` opciót. 

<img src="img/007_choose_file_template.png" alt="05" style="width:60%;"/>

> Az előjövő menüben válasszuk az `iOS` fület, azon belül a `Source` szekciót és a `Cocoa Touch Class` sablont.

> Végül állítsuk be az Ősosztály típusát és a fájlnevet. 

Ha fordítva csináljuk a rendszer a már beírt névhez hozzátoldhatja az ősosztály nevét is (pl.: UsersViewControllerTableViewController)...

<img src="img/05_usersviewcontroller.png" alt="05" style="width:50%;"/>

> Hagyjuk, hogy a projektünk gyökerébe hozza létre az Xcode az új fájlunkat.

> A `Storyboard`ba visszalépve állítsuk be a `Table View Controller`hez tartozó osztályt `UsersViewController`re az `Identity inspector` panelen!

Ehhez a Table View Controller-nek kell kijelölve lennie a `Document Outline`-ban.

<img src="img/06_usersvc_storyboard.png" alt="06" style="width:50%;"/>

> Hozzunk létre egy új `Swift` fájlt (File / New / File... / iOS / Source / Swift File) **`User.swift`** névvel.

<!-- -->
> A megnyíló meglehetősen üres fájlban definiáljunk egy osztályt mely egy letöltött felhasználó adatait tartalmazza:

```swift
import Foundation

class User: NSObject {
    let id: String
    let status: String
    
    init(id: String, status: String) {
        self.id = id
        self.status = status
    }
}
```


<!-- -->
Az alkalmazás elkészítése során az Apple által preferált úgynevezett `Cocoa Design Pattern`ek használatát preferáljuk mind az *Observer*, mind a *Singleton* minta esetén, melyhez szükséges lesz az Objective-C runtime elérése.

> Hozzunk létre egy új `Swift` fájlt **`UserManager.swift`** néven, majd definiáljuk az új osztályt, aminek az előzőekben leírtak miatt az `NSObject` lesz az őse. 

>Vegyük fel hozzá a **`users`** property-t, mely elé illeszük a `@objc` attribútumot, valamint a `dynamic` kulcsszót, ezzel láthatóvá téve az *Objective-C runtime*nak azt, valamint engedélyezve rajta a *dynamic dispatch*et. 

A `private(set)` segítségével érjük el, hogy a `users` property az osztályon kívül *read-only* lesz.

```swift
import Foundation

class UserManager: NSObject {
    //MARK: Observable property
    @objc dynamic private(set) var users: [User]

    override init() {
        users = [User]()
        super.init()
    }
}
```

> Az osztályt *singleton*ként fogjuk elérni, ezért vegyünk fel egy *statikus property*-t az osztályba, valamint módosítsuk az osztály *inicializálóját (~konstruktorát)* privát láthatóságúvá:

```swift
static let shared = UserManager()
private override init() {
    users = [User]()
    super.init()
}
```

> Az alkalmazás többi része feliratkozhat majd a `UserManager` változásaira, melyhez az API által preferált `Key-Value Observation`-t fogjuk használni.


> A `UserManager` kapjon egy új *metódust*, mely hatására le fogja tölteni a felhasználók adatait a szerverről. Első körben adjunk hozzá 2 teszt `User`t a `users` tömbhöz, hogy velük tesztelhessük az alkalmazást.

```swift
func downloadUsers() {
    let user1 = User(id: "Sanyi", status: "Bűvölöm a Mac Minit")
    let user2 = User(id: "Panni", status: "Okoskodom")
    
    users.append(user1)
    users.append(user2)
}
```

> Váltsunk át `UsersViewController.swift`re és írjuk felül a `viewWillAppear(_:)` metódust, melyben frissítsük a felhasználók listáját a `UserManager`en keresztül:

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    
    UserManager.shared.downloadUsers()
}
```

> A `Table View`ban megjelenő adatokat a 2 `UITableViewDataSource` metódusban tudjuk megadni, írjuk át ezeket a következő módon:

Érdemes észrevenni, hogy az üres függvénytörzsek le lettek már generálva, így csak ki kell egészíteni őket.

```swift
override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return UserManager.shared.users.count
}

override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(withIdentifier: "UserStatusCell", for: indexPath)
    let user = UserManager.shared.users[indexPath.row]
    cell.textLabel?.text = user.id
    cell.detailTextLabel?.text = user.status
    
    return cell
}
```

> Mivel a listánk a feladatban egy szekcióból fog állni, ezért a `numberOfSections(in tableView: UITableView) -> Int` metódust törölhetjük, ugyanis alapértelmezett visszatérési értéke *1*!

<!-- Blázi was here! -->

> Teszteljük az alkalmazást!

Ahhoz, hogy a felhasználók listáját manuálisan is frissíteni tudjuk, hozzá fogunk adni egy gombot a felülethez, mely elindítja a letöltést. 

> Váltsunk át a `Storyboard` szerkesztőbe, válasszuk ki a `View Controller`t, majd a menüből az `Editor` / `Embed In` / `Navigation Controller`t:

<img src="img/07_embed_in_navvc.png" alt="07" style="width:50%;"/>

> Válasszunk ki az `Objects library`-ből egy `Bar Button Item`et és húzzuk rá a `View Controller` tetején lévő `Navigation Bar` bal szélső részére:

<img src="img/08_bar_button_item.png" alt="08" style="width:50%;"/>

> Ezek után az új gombot kiválasztva, az `Attributes inspector`ban állítsuk a `System Item` beállítást **Refresh**-re:

<img src="img/09_refresh_item.png" alt="09" style="width:50%;"/>

> Ahhoz, hogy a gombhoz beköthessünk egy eseménykezelő metódust, váltsunk `Assistant Editor` nézetre a képernyő jobb felső részében található gombbal majd az `Assistant` menüpont kiválasztásával:

<img src="img/10_assistant_editor.png" alt="11" style="width:66%;"/>

> Majd a gombot kiválasztva, `Ctrl-Klikk` (vagy jobb egér gombbal) `drag & drop` "húzzuk be" a gombot `UsersViewController` kódjába. 
> 
> A feluggró popupból válasszuk ki, hogy `Action`t szeretnénk létrehozni és nevezzük el `refreshButtonTap`nek.

<img src="img/11_refresh_action.png" alt="11" style="width:66%;"/>

> A `UsersViewController.swift` fájlban legenerálódott metódus törzsben indítsuk el a felhasználók letöltését:

```swift
@IBAction func refreshButtonTap(_ sender: UIBarButtonItem) {
    UserManager.shared.downloadUsers()
}
```

Most már csak annyi hiányzik, hogy feliratkozzunk a `UserManager` által küldött értesítésekre.

> Ehhez elsőnek fel kell vennünk egy új opcionális propertyt a `UsersViewController`-be, mely a megfigyelés jelenlétét reprezentálja:

```swift
class UsersViewController: UITableViewController {
    private var observation: NSKeyValueObservation?
    ...
}
``` 

**Fontos,** hogy a korábbi *KVO* API-ban szükséges volt az *Observable*-ről való leiratkozás, mielőtt az *Observable* kikerült volna a memóriából (tipikusan deinitben), **azonban a most megismert új módszer már automatikusan elvégzi ezt**, amint a megfigyelés tényét jelképező objektum (`observation`) kikerült a memóriából.

> Következő lépésben a feliratkozás tényleges megvalósítása következik, amihez deklaráljuk a következő privát metódust:

```swift
private func subscribeToObservable() {
    observation = UserManager.shared.observe(\.users, changeHandler: { [weak self] _, _ in
        self?.tableView.reloadData()
    })
}
```

A metódusban értéket adunk az **`observation`** propertynek, mely során feliratkozunk a `UserManager` **`users`** property-jének változására (az új értéket figyelmen kívül hagyva) az `observe` függvény segítségével. A függvény *changeHandler* closure-jének (`~`blokk, lamda kifejezés) belsejében definiáljuk, hogy mi történjen az érték megváltozásakor.(Jelen esetben a Table View újratöltése) A függvény első paraméterének típusa `KeyPath`, mely a Swift 4-es verziójában bemutatott type-safe nyelvi konstrukció az egyes típusok property-jeinek hivatkozására. A `weak self` a körkörös referenciák elkerülése érdekében használatos a *changeHandler*ben.


> A `viewDidLoad()` metódusban hívjuk meg az előbb deklarált metódust:

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    
    subscribeToObservable()
}
```

> Próbáljuk ki az alkalmazást!

### Üzenetek letöltése

Az üzenetek letöltéséhez az `URLSession`  API-t fogjuk használni.

> A `UserManager.swift`ben módosítsuk a `downloadUsers()` metódust! Töröljük a korábbi implementációt, majd írjuk meg a kódot, mely elindít egy `HTTP` kérést, és mikor megérkezett a válasz, kiírja a konzolra:

```swift
func downloadUsers() {
    let sessionConfig = URLSessionConfiguration.default
    let session = URLSession(configuration: sessionConfig, delegate: nil, delegateQueue: OperationQueue.main)
    let url = URL(string: "https://meetworld.getsandbox.com/users")!
    let dataTask = session.dataTask(with: url) { data, _, _ in
        if let data = data, let receivedString = String(data: data, encoding: .utf8) {
            print("Data received \(receivedString)")
        }
    }
    dataTask.resume()
}
```

> Próbáljuk ki és ellenőrizzük, hogy megjelenik-e a logban a szerver válasza!

A következő lépés, hogy feldolgozzuk a `JSON`-t és ebből összeállítsuk a felhasználók listáját. 

> Ehhez `Swift 4` óta lehetőségünk van a beépített **`Codable`** protocolt használni, amely segítségével a User osztálytunk sorosítása egyszerűen megvalósítható.

> Egészítsük a `User.swift` fájlban található `User` osztályunkat a `Codable` protocol megvalósításával.

```swift
class User: NSObject, Codable {
```

A `Codable` egy `typealias`, két protocolt fog össze: `typealias Codable = Decodable & Encodable`. A sorosítást és visszaalakítást *Encoder* és *Decoder* osztályok végzik, melyek gyakran használt formátumokhoz (pl. `JSON`, `Plist`) beépítve rendelkezésünkre állnak.

> Definiáljunk egy új metódust a `UserManager`ben:

```swift
private func processDownloadedData(_ data: Data) {
    guard let users = try? JSONDecoder().decode([User].self, from: data) else {
            print("Hiba a feldolgozas soran")
            return
    }
    self.users = users
}
```

> Majd ezt hívjuk meg a letöltéshez (`downloadUsers()` metódus) tartozó *completion closure*-ben:

```swift
...
if let data = data, let receivedString = String(data: data, encoding: .utf8) {
    print("Data received \(receivedString)")
    self.processDownloadedData(data)
}
...
```

> Próbáljuk ki az alkalmazást és ellenőrizzük le, hogy letöltődnek a backend által tárolt felhasználók!

### Térkép nézet

> Adjunk hozzá a projekthez egy új `Cocoa Touch` osztályt **`MapViewController`** névvel, melynek `UIViewController` az ősosztálya!

Ha nem találnánk a `UIViewController`-t a legördülő menüben, keressük a lista tetején!

<img src="img/13_mapvc.png" alt="13" style="width:50%;"/>

 Az újonnan létrejött fájlban importáljuk a `MapKit` frameworköt!

```swift
 import MapKit
```

> Váltsunk a `Storyboard`ra és válasszuk ki a `Navigation Controller`t, majd a menüben az `Editor` / `Embed In` / `Tab Bar Controller`t, hogy beágyazzuk a nézetünket egy `Tab Bar Controller`be:

![](img/14_tab_bar_controller.png)

> Ezek után az `Objects library`-ből vegyünk fel egy új, üres `View Controller`t, majd a `Tab Bar Controller`en jobb klikket nyomva, a felugró menüből húzzuk be a `view controllers` melletti karikát az új `View Controller`re, hogy hozzáadjuk a `Tab Bar Controller`hez gyerek `View Controller`ként:

<img src="img/009_tab_bar_select.png" alt="16" style="width:60%;"/>

<!-- Blázi was here! -->

> Adjuk meg az új `View Controller` osztályát az `Identity inspector`ban `MapViewController`nek:

<img src="img/16_mapvc_class.png" alt="16" style="width:50%;"/>

> Válasszuk ki az új `View Controller`-t, majd az `Objects library`-ből húzzunk be rá egy `Map Kit View`-t.

> Jelöljük ki a `Map View`-t majd kattintsunk a editor jobb alsó sarkában lévő `Add New Constratins` gombra. 

> A felugró ablak felső felében adjunk hozzá négy új `Auto Layout Constraint`-et úgy, hogy a képernyő oldalaitól `0` legyen a távolság. Majd kattintsunk az alsó "Add 4 Constraints" gombra.

<img src="img/17_map_view.png" alt="17" style="width:60%;"/>

>  Majd írjuk át a `Tab Bar Item`-et kijelölve annak `Title`-jét **Map**re!

> Nyissuk meg ismét az `Assistant Editor`t, majd válasszuk ki a `Map View`t és jobb-klikk `drag & drop`pal húzzuk be az osztály kódjába, hogy legeneráljunk egy `Outlet` property-t, melyen keresztül a kódból tudunk hivatkozni a nézetre:

![](img/18_map_view_outlet.png)

> Nevezzük el a létrejövő `Outlet`et **`mapView`**-nak!


Ahhoz, hogy a `Map View`-n bejelölhessük a felhasználókat, a `User` osztállyal meg kell valósítani az `MKAnnotation` protocolt.

> `User.swift`ben importáljuk be a `MapKit`et. Vegyük fel a `JSON`-ben érkező hosszúság és szélesség paramétereket, majd egy `extension`nel valósítsuk meg az `MKAnnotation` protocolt. Az `extension`ben elérhetőek a kiegészíteni kívánt osztály változói, ezért a _`coordinate`_, mint `computed property` visszaadhatja a `lat` és `lon` paraméterekből álló `CLLocationCoordinate2D` objektumot.

```swift
import Foundation
import MapKit

class User: NSObject, Codable {
    var id: String
    var status: String
    var lat: String
    var lon: String
    
    init(id: String, status: String, lat: String, lon: String) {
        self.id = id
        self.status = status
        self.lat = lat
        self.lon = lon
        
        super.init()
    }
}

extension User: MKAnnotation {
    
    var coordinate: CLLocationCoordinate2D {
        return CLLocationCoordinate2D(latitude: Double(lat)!, longitude: Double(lon)!)
    }
    
}
```

A UserManager a `processDownloadedData()` metódusában így feldolgozza a `lat` és `lon` paramétereket is, a `Map View` pedig el tudja érni a pozíciók megjelenítéséhez szükséges `coordinate` property-t.

> A `MapViewController`rel iratkozzunk fel a *users* lista megváltozására a `UsersViewController` során bemutatott módon:

```swift
private var observation: NSKeyValueObservation?

private func subscribeToObservable() {
    observation = UserManager.shared.observe(\.users, changeHandler: { [weak self] _,_ in
        if let strongSelf = self {
            strongSelf.mapView.removeAnnotations(strongSelf.mapView.annotations)
            strongSelf.mapView.addAnnotations(UserManager.shared.users)
        }
    })
}
```

> A `viewDidLoad()` metódusban regisztráljunk be a `UserManager` változásaira:

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    subscribeToObservable()
}
```

> Írjuk felül a `viewWillAppear(_:)` metódust, melyben kérdezzük le a felhasználokat a szervertől:

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    
    UserManager.shared.downloadUsers()
}
```

> Teszteljük az alkalmazást!

A `pinch-to-zoom` gesztúra használatához tartsuk lenyomva a `⌥`-t. (Windows-os billentyűzet esetében az `Alt`-ot).

### Saját pozíció és státusz feltöltése

> Hozzunk létre egy új osztályt **`UpdateUserViewController`** névvel, `UIViewController` ősosztállyal!

<!-- -->
> Váltsunk a `Storyboard`ra és adjunk hozzá az `Objects library`-ből egy `View Controller`t:

<img src="img/19_storyboard_vc.png" alt="19" style="width:66%;"/>

> Osztályául válasszuk `UpdateUserController`t az `Identity inspector`ban:

<img src="img/20_updateuservc_class.png" alt="20" style="width:50%;"/>

> Válasszuk ki az `Update User View Controller`t, majd ágyazzuk be egy `Navigation Controller`be az `Editor` / `Embed In` / `Navigation Controller` menüponttal:

<img src="img/21_embed_in_navvc.png" alt="21" style="width:50%;"/>

<!--<img src="img/22_navvc_updateuservc.png" alt="22" style="width:66%;"/>-->

> Válasszuk ki az újonnan létrehozott `Navigation Controller`t, majd az `Identity inspector` panelon írjuk át a `Storyboard ID`-ját `UpdateUserNavigationController`re:

<img src="img/23_storyboard_id.png" alt="23" style="width:50%;"/>

> Az `Update User View Controller` tetején található (fehér alapon fehér...) `Navigation Bar`t jelöljük ki, majd az `Attributes inspector` nézeten állítsuk a `Title` property-jét **Update**-re!

![](img/24_navbar_title.png)

<!-- -->
> A `Navigation Bar` bal és jobb oldalához adjunk hozzá egy-egy `Bar Button Item`et **Cancel** és **Save** feliratokkal (a `Bar Button Item` > `System Item` property-jét állítva fel tudjuk használni a beépített `Cancel` és `Save` azonosítókat):

<img src="img/25_update_navbar.png" alt="25" style="width:50%;"/>

> A `View Controller` nézetéhezadjunk hozzá egy `Label`t és egy `Text Field`et a felhasználónévnek (id megadásához), melybe írjunk be egy bedrótozott nevet amit használni szeretnénk:

<img src="img/26_username_field.png" alt="26" style="width:50%;"/>

> Adjunk hozzá az egy `Label`-t és egy `Text Field`-et is a státusz megadásához, melybe írjunk be egy default státusz üzenetet:

<img src="img/27_status_field.png" alt="27" style="width:50%;"/>

> Növeljük a `Text Field` szövegméretét **17**-re. Ezt az `Attributes inspector`ban tehetjük meg a **Font** attrubútum módosításával. Szereténk, ha egy hosszabb felhasználónév is kiférne a `Text Field`ben úgy, hogy a betűméret a szöveg hosszával arányosan csökkenhet. Állítsuk a `Min Font Size` értéket **13**-ra. :

<img src="img/27_1_change_font_size.png" alt="27_1" style="width:50%;"/>

A kész nézetnek valahogy így kell kinéznie:

<img src="img/28_update_user_screen.png" alt="28" style="width:50%;"/>

> Nyissuk meg az `Assistant Editor`t és hozzunk létre egy-egy `Outlet`et a 2 `Text Field`hez **`usernameTextField`** és **`statusTextField`** névvel:

```swift
@IBOutlet weak var usernameTextField: UITextField!
@IBOutlet weak var statusTextField: UITextField!
```

> Hasonlóan, a `Navigation Bar` két gombjára is kössünk be egy-egy akció metódust **`saveButtonTap`** és **`cancelButtonTap`** névvel: 

```swift
@IBAction func saveButtonTap(_ sender: UIBarButtonItem) {
    
}

@IBAction func cancelButtonTap(_ sender: UIBarButtonItem) {
    
}
```

> Ezeken túl még importáljuk be a `CoreLocation` frameworköt és vegyünk fel egy `property`-t, melyben eltároljuk a felhasználó földrajzi koordinátáit:

```swift
import UIKit
import CoreLocation

class UpdateUserViewController: UIViewController {

    @IBOutlet weak var usernameTextField: UITextField!
    @IBOutlet weak var statusTextField: UITextField!
    
    var coordinate: CLLocationCoordinate2D?
```

> Váltsunk a `MapViewController.swift`re és definiáljunk egy metódust, melyet akkor fog meghívni a rendszer, ha a térképet hosszan megérinti a felhasználó:

```swift
@objc func handleLongPress(recognizer: UILongPressGestureRecognizer) {
    
}
```

> A `viewDidLoad()` metódushoz adjuk hozzá a következő kódot, melyben beregisztrálunk egy gesztusfelismerőt a térkép nézethez:

```swift
let longPressRecognizer = UILongPressGestureRecognizer(target: self,
                                                       action: #selector(handleLongPress(recognizer:)))
mapView.addGestureRecognizer(longPressRecognizer)
```

> Végül írjuk meg a `handleLongPress(recognizer:)` metódust, mely modálisan megjeleníti az `Update User View Controller`t és átadja neki azon koordinátákat, ahol megnyomták a `Map View`-t:

```swift
@objc func handleLongPress(recognizer: UILongPressGestureRecognizer) {
    if recognizer.state == .began {
        let storyboard = UIStoryboard(name: "Main", bundle: .main)
        let navigationController = storyboard.instantiateViewController(withIdentifier: "UpdateUserNavigationController") as! UINavigationController
        let updateUserVC = navigationController.viewControllers[0] as! UpdateUserViewController
        let touchPoint = recognizer.location(in: mapView)
        updateUserVC.coordinate = mapView.convert(touchPoint, toCoordinateFrom: mapView)
        
        present(navigationController, animated: true, completion: nil)
    }
}
```
> Készítsük el a képernyő működésének megvalósításához szükséges hálózati hívást, valamint a hívás válaszának modelljét. Elsőnek hozzuk létre az `UpdateResponse.swift` fájlt és készítsük el benne a következő struktúrát és valósítsuk meg vele a `Codable` protokollt:

```swift
struct UpdateResponse: Codable {
    let result: String
    let status: String
}
```

> Egészítsük ki az `UserManager` osztályt a frissítéshez tartozó hálózati hívás kódjával

```swift
func update(user: User, completion: @escaping (UpdateResponse) -> Void) {
    let jsonData = try? JSONEncoder().encode(user)

    let sessionConfig = URLSessionConfiguration.default
    let session = URLSession(configuration: sessionConfig, delegate: nil, delegateQueue: .main)
    let url = URL(string: "https://meetworld.getsandbox.com/updateuser")!
    var request = URLRequest(url: url)
    request.httpMethod = "POST"
    request.httpBody = jsonData
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")

    let task = session.dataTask(with: request, completionHandler: { data, _, _ in
        if let data = data,
            let response = try? JSONDecoder().decode(UpdateResponse.self, from: data) {
            completion(response)
        }
    })
    task.resume()
}
```


> Váltsunk a `UpdateUserViewController.swift`re és először valósítsuk meg a `cancelButtonTap(_:)` metódust:


```swift
@IBAction func cancelButtonTap(_ sender: UIBarButtonItem) {
    dismiss(animated: true, completion: nil)
}
```

> Majd pedig a `saveButtonTap()`-et, melyben először összeállítjuk a `JSON` kérést a szervernek, majd elküldjük azt és megadjuk a kérés lefutása után meghívódó blokkot, melyben a válasz tartalmát egy `Alert Controller` segítségével jelenítjük meg.


```swift
@IBAction func saveButtonTap(_ sender: Any) {
    guard let coordinate = coordinate,
        let username = usernameTextField.text,
        let status = statusTextField.text else {
            return
    }
    
    let user = User(id: username,
                    status: status,
                    lat: String(format: "%f", coordinate.latitude),
                    lon: String(format: "%f", coordinate.longitude))

    UserManager.shared.update(user: user) { response in
        let alert = UIAlertController(title: "Response", message: response.result, preferredStyle: .alert)
        let okAction = UIAlertAction(title: "Ok", style: .default, handler: { _ in
            self.dismiss(animated: true, completion: nil)
        })
        alert.addAction(okAction)

        self.present(alert, animated: true, completion: nil)
    }
}
```

### Szorgalmi feladat a 100%-hoz

> Jelenleg az alkalmazás minden felhasználót újra letölt és hozzáad a listához. Hogyan tudnánk megoldani, hogy ez ne történjen meg?