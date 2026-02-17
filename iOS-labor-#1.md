# Mobilszoftver Laboratórium - iOS #1

## Az ész nélküli _copy-paste_-et a Laborvezető bűnteti!

## A labor témája
- [`macOS` felhasználói alapismeretek](#mac_knowings)
    - [Billentyűzet](#billentyuzet)
    - [Egér](#eger)
    - [Unix gyökerek](#unix-gyokerek)
    - [Fájlkezelés](#fajlkezeles)
* [`Swift` alapismeretek](#swift-alapismeretek)
    * [Osztályok definiálása és példányosítása](#osztalyok-def-es-peld)
    * [`Optional`ök és a `failable initializer`](#optionals-and-failable-init)
    * [Generikus tárolók, metódusok és osztályhierarchiák](#gen)
    * [Öröklés és Castolás](#orokles-es-castolas)
    * [Protokollok](#protokollok)
    * [A `Swift` erősen típusos (`strongly typed`) nyelv](#strongly-typed)
* [További Swift feladatok](#tovabbi)
* [Swift Szorgalmi feladatok](#szorgalmi)
* [Ismerkedés a SwiftUI-jal](#calculatorPro)
    * [TextView](#textView)
    * [Button](#button)
    * [Layout](#layout)
    * [Button stílus](#buttonStyle)
    * [Picker](#picker)
* [SwiftUI - Egyszerű ToDo Alkalmazás](#todoApp)
    * [A Model](#model)
    * [A Beviteli Felület Hozzáadása](#input)
    * [Az Új Teendő Hozzáadásának Logikája](#newTodoLogic)
    * [Befejezett/Befejezetlen Teendők](#todoStateChange)
    * [A Törlés Funkció](#delete)



### Hivatalos Swift dokumentáció
[swift.org](https://www.swift.org/documentation/tspl/)

## `macOS` felhasználói alapismeretek <a id="mac_knowings"></a>

### Billentyűzet <a id="billentyuzet"></a>
A Macekhez külön Apple billentyűzetek léteznek, melyeken némiképp különbözőek a funkcióbillentyűk, és található rajtuk néhány extra gomb. Ezeken túl azonban a billentyűkiosztás megegyezik a standard PC-s billentyűzetekkel. A laborokban PC-s billentyűzetek vannak rákötve a Mac-ekre, melyeken elérhető minden szükséges gomb, azonban van néhány eltérés a Windows-os használathoz képest.

A legfontosabb különbség, hogy Mac-en `Command` (`⌘`) gomb van Windows gomb helyett. Ez a **PC-s billentyűzeten alapesetben pont a Windows gombra** képződik le. A `Control` (`⌃`), `Alt` és `Alt Gr` (Right Alt), Mac-en is ugyanúgy használatos. Mac-en az `Alt`ot `Option`nek (`⌥`) hívjuk.

---

Az eredeti Mac-es billentyűzetkiosztást használva nem csak a funkcióbillentyűk, hanem a különböző szimbólumok (mint például `{, }, [, ], ...`) billentyűkombinációi nem azonosak a Windows használata során megszokottakkal, azonban a gördülékeny órai munka érdekében **a laborgépeket úgy konfiguráltuk, hogy a kiosztás megegyezzen a Windows-on megszokottal, egyetlen fő különbséggel:** *Mac-en, a Windows rendszerben megszokott billentyűparancsok nem a `Control`, hanem a `Command` billentyűvel válthatók ki, tehát `⌃+C` helyett `⌘+C`-t használunk!* 

---

![](labor_01/img/01_keyboard.png)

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
| `⌘+Space`     | *Spotlight* (gyorskereső, alkalmazásindítás)  |
| `⌘+→`         | Ugrás a sor végére (`End` helyett)            |
| `⌘+←`         | Ugrás a sor elejére (`Home` helyett)          |
| `⌘+↹`         | Futó alkalmazások közötti váltás              |

---

*A legtöbb Mac-es alkalmazásnál az alkalmazás ablakainak vagy ablakának bezárása után is tovább fut a program. A teljes kilépéshez a `⌘+Q`-t használhatjuk.*

---

### Egér <a id="eger"></a>
Korábban a Mac-es egerek egygombosak voltak, a `⌃+klikkel` lehetett az alternatív funkciókat elérni (ma is használható: `⌃+balklikk`). Kétgombos egereknél a jobb gomb funkciója megegyezik a `⌃+balklikkel`.

### Unix gyökerek <a id="unix-gyokerek"></a>
A `macOS` (korábban `OS X`, `Mac OS`) egy Unix (BSD) alapú operációs rendszer. A Unix-os alapokat teljesen elfedi a GUI és az Apple saját alkalmazásai.

Minden felhasználónak (esetünkben a `student` nevű usernek) van egy home könyvtára (`/Users/student`). Az itt található `Developer` mappába fogjuk a labor során a projekteket és egyéb fájljainkat tárolni.

<p align="center"> 
<span align="center" style="color:red; font-size:16pt"> A labor gépeken egy automatizált rendszer minden bejelentkezéskor törli a felhasználóhoz tartozó könyvtárakat, ezért a labor alatt ne indítsuk újra a gépet és ne jelentkezzünk ki, csak a megoldás bemutatása után!</span>
</p>

Az *Activity Monitor* alkalmazást elindítva láthatjuk a futó alkalmazások process-eit. Itt van lehetőség egy esetleg lefagyott alkalmazás kilövésére is. Alkalmazások bezárásához használhatjuk még a `⌘+⌥+Esc` billentyűkombinációra megnyíló ablakot is.

### Fájlkezelés <a id="fajlkezeles"></a>
Alap fájlkezelő: *Finder*, hasonlóan működik mint Windows intéző.

| Néhány hasznos *Finder* billentyűkombináció                                     | |
| ------------- | ----------------------------------------------------------------- |
| `⌘+Le`        | Belépés egy könyvtárba                                            |
| `⌘+Fel`       | Kilépés egy könyvtárból                                           |
| `⌘+Backspace` | Fájl törlése (Kukába helyezése)                                   |
| `Enter`       | Fájl átnevezése                                                   |
| `Space`       | *QuickLook*                                                       |
| `⌘+⇧+G`       | Navigálás egy könyvtárhoz (Go to Folder)                          |

Külső USB eszköz csatlakoztatás után a `/Volumes/` mappába mountolódik automatikusan. A *Finder*ben és bárhol a standard fájlkezelő dialógusoknál a bal szélső gyorsmenüből a `Devices` részben érhetők el, de a `Desktop`on is megjelenik hozzájuk egy-egy ikon. Az USB-s eszközöket a kihúzás előtt unmountolni kell. (*Finder*ben a bal szélső menüben, az USB eszköz előtti kis "eject" ikon, vagy pedig jobb klikk után "Unmount". További lehetőség még az asztalon az USB-s eszközt a `Trash`-be húzni.)

## `Swift` alapismeretek <a id="swift-alapismeretek"></a>
> Hozzunk létre egy új `Labor1.playground` fájlt a `student\Developer\labor_01` mappán belül!

A `playground` egy interaktív fejlesztőkörnyezet, melyben minden sor/kifejezés értéke automatikusan kiértékelődik és megjelenik a jobb szélső panelen. Bár úgy tűnhet mintha egy interpretált nyelvvel dolgoznánk, valójában minden módosítás után újrafordul a teljes `playground`. A stabil futás és gyorsabb teljesítmény érdekében most kapcsoljuk ki az automatikus fordítást, mert ekkor félregépelés vagy hiányos implementáció esetén is elkezdhet fordulni, ami hibát fog eredményezni, valamint lassíthatja az `Xcode`-ot.

A következőkben kipróbáljuk a `Swift` legfontosabb funkcióit.

### Osztályok definiálása és példányosítása <a id="osztalyok-def-es-peld"></a>

> Hozzunk létre egy új, **GameCharacter** nevű osztályt, mely egy *játékos* adatait zárja egységbe.

```swift
class GameCharacter {
  var name: String
  var level: Int
}
```

Hibát kapunk, mert az osztálynak nincs minden property-je inicializálva. A `Swift` fordító kötelezően előírja, hogy az osztály példányosításakor minden property inicializálva legyen. (`struct`ok esetén nem kapnánk hibát a [*memberwise initializer*](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html) miatt.)

> Hozzunk létre egy új inicializálót az osztályban, mely bekéri a karakter nevét és szintjét.

```swift
init(name: String, level: Int) {
  self.name = name
  self.level = level
}
```

Fontos kiemelni, hogy a `self` általában elhagyható, azonban itt most mind az inicializáló paramétereinek, mind az osztály property-jeinek ugyanaz a neve, ezért muszáj kiírni, ha a property-kre szeretnénk hivatkozni!

> Hozzunk létre egy új hőst a `GameCharacter` osztály példányosításával, az osztály scope-ján kívül.

```swift
let hero1 = GameCharacter(name: "Force Chainer", level: 1)
```

> Figyeljük meg a következőket.

* inicializálók és függvények hívásánál alapesetben minden paraméter nevét ki kell írni
* mivel `hero1`-et `let`tel definiáltuk, ez egy _konstans_ és nem változtatható az értéke (azonban a hivatkozott objektumnak ettől még módosíthatjuk a property-jeit)
* `⌥+Click`kel vizsgáljuk meg `hero1` típusát, láthatjuk, hogy a `type inference`-nek köszönhetően egy `GameCharacter` típusú változót kaptunk

A `Swift` **statikusan típusos nyelv:** minden változónak van típusa és a definiálásuk után ez a típus nem is változhat. A változók típusát azonban a legtöbb esetben nem kötelező explicit megadni, mert a fordító kitalálja a változó/konstans kezdeti értékéből. Ezt a mechanizmust hívjuk **`type inference`**-nek.

### Opcionális értékek (`Optional`ök) és a `failable initializer` <a id="optionals-and-failable-init"></a>
> Módosítsuk az inicializálót oly módon, hogy ha a megadott szint nem esik értelmes határok közé, akkor ne jöjjön létre az objektum (vagyis térjünk vissza `nil`el). Ezt a mechanizmus (vagyis, hogy `init?`-el definiálunk egy inicializálót) `failable initializer`nek nevezik.

```swift
init?(name: String, level: Int) {
  if level < 0 || level >= 100 {
      return nil
  }

  self.name = name
  self.level = level
}
```

> Nézzük meg, hogy mi történik, ha rossz értéket adunk meg a példányosításkor!

```swift
let hero1 = GameCharacter(name: "Force Chainer", level: -2)
```

- `⌥+Click`el megnézve `hero1` típusa már nem `GameCharacter`, hanem `GameCharacter?` vagyis egy `GameCharacter` **Optional**
- `nil`t kapunk vissza értékül

> Állítsuk vissza `hero1`-nél az inicializálónál használt "szintet" egy érvényes értékre!

```swift
let hero1 = GameCharacter(name: "Force Chainer", level: 0)
```

> Hozzunk létre még egy hőst és próbáljuk meg módosítani egy property-jét!

```swift
let hero2 = GameCharacter(name: "Wrap Binder", level: 3)
hero2.level = 30 // HIBA
```

A hiba oka, hogy opcionális típusokon közvetlenül nem hívhatjuk meg a becsomagolt objektum műveleteit, csak ha előtte "kicsomagoljuk" őket!

Ezt többféleképpen is megtehetjük.

#### `Force unwrap`
Mindig ellenőrizzük le az `Optional` tartalmát a `!`: `force unwrap` operátor használata előtt!

```swift
if hero2 != nil {
  hero2!.level = 30
}
```

Ha `nil` értékű `Optional`t próbálunk kicsomagolni, az alkalmazás el fog szállni!

#### `Optional chaining`
`?`: `Optional chaining`, ha `hero2` `nil`, akkor nem hajtódik végre a művelet.

```swift
hero2?.level = 30
```

#### `Optional Binding`
##### `if let`

```swift
if let unwrappedHero = hero2 {
  unwrappedHero.level = 30
}
```

##### `guard let`

```swift
guard let unwrappedHero = hero2 else { return }
unwrappedHero.level = 30
```

### Generikus tárolók, metódusok és osztályhierarchiák <a id="gen"></a>
> Hozzunk létre egy `Team` nevű osztályt, mely egy _csapatnyi játékost_ gyűjt össze!

```swift
class Team {
  private var members = [GameCharacter]()

  func add(_ member: GameCharacter) {
    members.append(member)
  }
}
```

* A csapatba tartozó karaktereket a `members` property tárolja, melynek típusa `[GameCharacter]` vagyis egy tömb, mely `GameCharacter` példányokat tartalmaz. Ennek a property-nek kezdeti értéket adunk: egy üres tömböt.
* Az `add(_ member:)` metódus felvesz egy új karaktert a csapatba.
* Ha egy osztály minden változójának adunk egy kezdeti értéket és emellett egyetlen `init` függvényt sem írunk, a `Swift` _default initializer_ t hoz létre.

*A `private` láthatóság `Swift 4`-től kezdve azt jelenti, hogy csak az adott __scope-on belül__ (enclosing declaration) és annak **ugyanabban a fájlban található extensionjeiben** érhető el az így megjelölt elem. (`Swift 2`-ben még az adott __forrásfájlban__, `Swift 3`-ban pedig csak az adott scope-on belül volt érhető. A `Swift 2`-es jelentésre `Swift 3`-ban megjelent az új, `fileprivate` kulcsszó.*)

> Private access restricts the use of an entity to the enclosing declaration, and to extensions of that declaration that are in the same file. Use private access to hide the implementation details of a specific piece of functionality when those details are used only within a single declaration. ([Access Control](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/AccessControl.html))
<!--  -->

> Csináljunk egy csapatot és adjuk hozzá a hőseinket! 
*Figyeljük meg, hogy itt is `optional force unwrap`-et használunk, mivel az `add` metódus nem `optional` paramétert vár.*

```swift
let heroes = Team()
heroes.add(hero1!)
heroes.add(hero2!)
```

> Készítsünk egy metódust a *Team* osztályban, mely végigiterál a csapaton és kiírja a nevüket!

```swift
func printMembers() {
  for member in members {
    print(member.name)
  }
}
```

```swift
heroes.printMembers()
```

A `Swift` funkcionális programozási elemeit kihasználva a fenti függvényt így is írhattuk volna:

```swift
func printMembers() {
  members.forEach { print($0.name) }
}
```

> Hozzunk létre a `Team`-ben egy új metódus, mely megmondja, hogy egy adott karakter tagja-e a csapatnak!

```swift
func has(member: GameCharacter) -> Bool {
  return members.contains { $0 == member }
}
```

Fordítási hibát fogunk kapni. A probléma az, hogy a `contains(where:)` függvény működéséhez szükség van arra, hogy a tömb elemeiről el lehessen dönteni, hogy (érték szerint) azonosak-e vagy sem. A `GameCharacter` osztályunk azonban jelenleg erre még nem képes. Azonosság eldöntésére `Swift`ben az `==` (*equal to*) operátort használják a `Swift Standard Library` függvényei (többek között a `contains(where:)` is). Az `==` operátort egy megfelelő szintaktikájú globális függvény megvalósításával lehet definiálni, ezt írja elő az `Equatable` protokoll: `func ==(lhs: GameCharacter, rhs: GameCharacter) -> Bool`

A `===` operátor az azonosság (*identity*) operátor, mely akkor tér vissza igaz értékkel, ha az összehasonlított két érték ténylegesen ugyanaz az objektum.

Esetünkben lényegében referencia szerinti azonosságot szeretnénk vizsgálni (vagyis két játékos akkor azonos, ha tényleges ugyanarról az objektumról beszélünk). Ilyen esetekben az egyik legegyszerűbb megoldás, ha leszármaztatjuk az osztályt `NSObject`ből, mely alapból tartalmazza ezt a viselkedést.

```swift
class GameCharacter: NSObject {...}
```

Továbbá az inicializálóban a saját property-k beállítása után hívjuk meg az ősosztály (`NSObject`) konstruktorát is ([two-phase initialization](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html#ID216)).

```swift
init?(name: String, level: Int) {
  if level < 0 || level >= 100 {
    return nil
  }

  self.name = name
  self.level = level

  super.init()
}
```

Az `NSObject` a `Foundation` framework alaposztálya. `Objective-C`-ben minden osztálynak ebből kell származnia (legalább közvetett módon). `Swift`ben ez már nem kötelező, de később látni fogjuk, hogy sok `API`-nál elvárás, hogy valamilyen `NSObject` leszármazott osztályú objektummal dolgozzon, ezért viszonylag ritkán fogunk olyan osztályokat látni, melyeknek nem kell szerepelniük az `NSObject` öröklési hierarchiájában.

> Most már kipróbálhatjuk, hogy az `has(member:)` metódust!

```swift
if heroes.has(member: hero1!) {
  print("\(hero1!.name) a csapatban van!")
}
```

> Vegyünk fel egy új property-t a `GameCharacter`hez a karakterek életerejének tárolására és inicializáljuk `100`-ra!

```swift
var healthPoint = 100
```

> Ezen felül készítsünk egy **`computed property`**-t, mely gyorsan megadja, hogy a karakter még az élők sorát gazdagítja-e!

```swift
var isDead: Bool {
  get {
    return healthPoint <= 0
  }
}
```

Érdemes megjegyezni, hogy ha csak gettert írunk egy `computed property`-hez, akkor még a `get` is elhagyható.

```swift
var isDead: Bool {
  return healthPoint <= 0
}
```

> Definiáljunk egy `computed property`-t, mely visszatér a karakter "támadóerejével". Ezt számítsuk a karakter szintje alapján!

```swift
var power: Int {
  return level * 10
}
```

### Öröklés és Castolás <a id="orokles-es-castolas"></a>
> Hozzunk létre egy `Hero` nevű osztályt, mely `GameCharacter`ből származik. `Hero` egy olyan *karakter*, akinél __lehet__ egy fegyver (de nem minden esetben van). A fegyvert egy `enum`mal jelképezzük!

```swift
class Hero: GameCharacter {
  enum WeaponType {
    case laserCannon
    case spoon
  }

  var weapon: WeaponType?
}
```

Nyilván azok a hősök, melyeknél fegyver van, nagyobb támadóerővel rendelkeznek.
> Definiáljuk felül a `GameCharacter` ősosztály `power` property-jét!

```swift
override var power: Int {
  var extraPower = 0
  if let unwrappedWeapon = weapon {
    switch unwrappedWeapon {
    case .laserCannon:
      extraPower = 100
    case .spoon:
      extraPower = 1
    }
  }
  return super.power + extraPower
}
```

`Swift`ben a metódusok és a property-k (legyen akár `stored` akár `computed` property) egyaránt felüldefiniáhatók a leszármazott osztályokban (kivéve ha `final`ként vannak megjelölve). Felüldefiniáláskor azonban az `override` kulcsszó kiírása kötelező.

### Protokollok <a id="protokollok"></a>
> Írjunk egy protokollt (más nyelvekben interfész), mely tartalmazza a "harcoláshoz" szükséges metódus és property sablonokat. Lényegében azt szeretnénk elérni, hogy minden olyan osztály, mely megvalósítja ezt a protokollt, részt vehessen egy csatában. Valamint készítsünk elő egy metódust, amivel a karakternek ki tudjuk írni az aktuális életét.

```swift
protocol Fightable {
    var isDead: Bool { get }
    var power: Int { get }
    var name: String { get }

    func takeDamage(from enemy: Fightable)
    func printHealth()
}
```

> Valósítsuk meg a `Fightable` protokollt `GameCharacter` osztállyal egy `extension`ben!

```swift
extension GameCharacter: Fightable {}
```

Hibát kapunk, mert még nem definiáltuk a protokollban felsorolt összes metódust vagy property-t. Ténylegesen csak a `takeDamage(from:)` és a `printHealth()` metódus hiányzik.

> Implementáljuk a `takeDamage(from:)` metódust!

```swift
extension GameCharacter: Fightable {
  func takeDamage(from enemy: Fightable) {
    print("\(name) took \(enemy.power) damages from \(enemy.name)")
    healthPoint -= enemy.power
  }
}
```

> Implementáljuk a `printHealth()` metódust!

```swift
extension GameCharacter: Fightable {
  
  ...

  func printHealth() {
      print("\(name): \(healthPoint) ❤️ \n")
  }
}
```

### A `Swift` erősen típusos (`strongly typed`) nyelv <a id="strongly-typed"></a>
> Módosítsuk a `takeDamage(from:)` metódust oly módon, hogy kisorsolunk egy véletlen `%` értéket (`10%` és `100%` között) és ezzel megszorozzuk a támadó erejét.

```swift
func takeDamage(from enemy: Fightable) {
  print("\(name) took \(enemy.power) damages from \(enemy.name)")

  let attackRating = Double.random(in: 0...10) / 10
  healthPoint -= Int(Double(enemy.power) * attackRating)
}
```

`Swift`ben alapesetben csak azonos típusú objektumokon lehet műveleteket végezni, ezt hívjuk **erős típusosság**nak. Minden olyan esetben, mikor eltérő típusú objektumokat próbálunk kombinálni vagy rajtuk valamilyen operátort használni, explicit konvertálással (pl. `Double(someVar)`) azonos típusra kell hoznunk őket. 
Mindez még az eltérő bitszámú vagy nemnegatív/előjeles egész számokra is igaz, tehát pl. `UInt32` és `Int` típusok között is konvertálni kell!

## További SWift feladatok <a id="tovabbi"></a>

> Írjunk egy `Arena` nevű osztályt, amivel egy küzdelmet tudunk szimulálni. Az osztály inicializálásakor paraméterként adjuk át a játékosokat, akik később megmérkőznek egymással.

```swift
class Arena {
    var players: [Fightable]

    init(with players: [Fightable]) {
        self.players = players
    }
}
```

> Írjunk egy `startBrawl()` metódust Az `Arena` osztályban, amivel egy *battle royal* stílusú kört le tudunk játszani, tehát addig tartson, amíg már csak egy ember nem él.

```swift
    func startBrawl() {
        while players.count > 1 {            
            // Keverjük össze a tömb elemeit, hogy összecsapásonként más legyen az első és utolsó elem.
            players.shuffle()
            if let firstPlayer = players.first, let secondPlayer = players.last {
                // Az egyik játékos kapjon ütést a másiktól és írjuk ki az életét utána.
                firstPlayer.takeDamage(from: secondPlayer)
                firstPlayer.printHealth()

                // Ha az ütést kapott karakter meghalt, akkor töröljük a listából.
                if firstPlayer.isDead {
                   print("☠️ \(firstPlayer.name) died. ☠️")
                   players.removeFirst()
                }
            }
        }

        // Ha már csak a győztes szerepel a játékosok között, akkor írjuk ki a nevét.
        if players.count == 1, let winner = players.first {
            print("👑 The winner is \(winner.name)! 👑")
        }
    }
```

Hozzunk létre néhány játékost és arénát, majd indítsunk egy játékot.

## Swift Szorgalmi feladatok <a id="szorgalmi"></a>

> Hogy lássuk a harc lefolyását lépésenként, tegyünk be egy késleltetést a megfelelő helyre a `sleep(:)` metódus segítségével.

> Írjunk egy `Monster` nevű osztályt, mely megvalósítja a `Fightable` protokollt! A `Monster`rel szemben támasztott elvárásaink a következőek:

> * Rendelkezzen egy `name` property-vel.
> * Rendelkezzen egy egész szám típusú `headCount` property-vel, mely a szörny, még meglévő fejeinek számát reprezentálja.
> * Támadóereje (`power`) mindig az aktuális fejeinek száma szorozva `20`-al.
> * Ha támadás éri, akkor 50% eséllyel elveszt egy fejet.
> * Életpontok kiírása helyett, a fejének számát írjuk ki.
> * Akkor hal meg a szörny ha már egy feje sem marad.

---

*Véletlen számok generálásához használjuk az `T.random(in: Range<T>)` függvényt, mely a [megadott intervallumban](https://developer.apple.com/documentation/swift/range) fog visszaadni véletlen `T` típusú számokat.*

---

> Játsszunk le néhány ütkezetet különböző `Monster` és `Hero` példányok között!

## Ismerkedés SwiftUI-jal: iCalculatorPro <a id="calculatorPro"></a>
> Nyisd meg az Xcode-ot és a File > New > Project... menüben válaszd az iOS > App sablont. Nevezzük el az alkalmazást **iCalculatorPro**-nak!

> Az `Interface` legyen `SwiftUI`

<img src="img/01_create_project.png" alt="04a" style="width: 60%;"/> 


A SwiftUI már nem épít a Storyboard-okra, de a vizuális szerkesztés fontos része maradt a folyamatnak. Ehhez a forráskód nézet mellett automatikusan megnyitott `Preview` nézet lesz a segítségünkre. 

Látható, hogy megjelent a nézetünk tartlama a kijelzőn. Ha nem rontunk el semmit, ez folyamatosan frissülni fog, ahogy a forráskódot editáljuk.

> Töröljük ki a `body` computed property tartalmát

> Adjunk hozzá egy `Text`-et  __"iCalculator Pro"__ szöveggel!

> Adjunk hozzá egy `modifier`-t, hogy legyen nagyobb a szöveg mérete!

```swift
Text("iCalculator Pro")
    .font(.largeTitle)
    .padding()
```

### TextView <a id="textView"></a>

> Adjunk hozzá a nézethez egy `TextField`-et a már rajta lévő `Text` alá.

```swift
var body: some View {
    Text("iCalculator Pro")
        .font(.largeTitle)
        .padding()
    TextField("1. operandus", text: nil)
}  
```

Több hibát fogunk kapni:
1. A `body` nem egy `View`-val fog visszatérni
 
 > Ágyazzuk be a `Text`-et és a `TextField`-et egy `VStack`-be!

2. A `TextField` önmagában nem tárolja a beírt szöveget, az azt tároló objektumot egy Binding segítségével nekünk kell biztosítani.

> Hozzunk létre a `ContentView`-n belül egy `property`-t `operand1` névvel, ami egy `@State` porperty lesz

```swift
struct ContentView: View {
    
    @State private var operand1: String

```

> Most már beállíthatjuk a `TextField` `text` paraméterét

```swift
TextField("1. operandus", text: $operand1)
```

Ismét hibát kapunk, mert az új `operand1` `property`-nk nincs inicializálva. Ezt ráadásul nem is a `ContentView`-n mutatja az Xcode, hanem a `ContentView_Previews` struct-on, ami azért felelős, hogy a `Preview` működjön és lássuk a tartalmat.

> Adjunk kezdeti értéket az `operand1`-nek.

```swift
     @State private var operand1: String = ""
```

Összetettebb estekben nyilván inicializálót érdemes készíteni, itt most ez is megteszi.

> Mivel a `Preview` leállt, újra kell indítani, hogy lássuk az eredményt. kattintsunk a `Try Again` gombra!

Látható, hogy már ott is van a TextView-nk is. Ja, hogy nem látszik...

Mivel a `TextField`-ünk semmiféle stílussal nem rendelkezik, állítsunk be neki valami használható megjelenést

> Először is állítsunk be neki egy megfelelő keretet a megfelelő modifier segítségével

Ez iOS 14-ig `.border()` modifier-rel lehetéséges.

```swift
   TextField("w", text: $operand1)
        .border(.black) 
```

> Frissítsük a Preview-t!

<img src="img/0x2_ugly_black_border.png" alt="04a" style="width: 40%;"/> 

Még mindig nem az igazi. iOS 15-től már használható a `textFieldStyle` modifier-t is, hogy előre definiált stílusa legyen a `TextField`-nek. Állítsuk be ezt.

```swift
   TextField("w", text: $operand1)
        .textFieldStyle(.roundedBorder)
```

<img src="img/0x3_moderate_textfield.png" alt="04a" style="width: 40%;"/> 

Egy fokkal szebb, de nagyon rálóg a képernyő szélére.

> Használjuk a `.padding` modifier-t, hogy víszintesen legyen némi térköz a képernyő szélei és a `TextField` között.

```swift
   TextField("w", text: $operand1)
        .textFieldStyle(.roundedBorder)
        .padding(.horizontal)
```

Most már jobban is néz ki.

<img src="img/0x4_nicse_textfield.png" alt="04a" style="width: 40%;"/> 

> Hozzunk létre egy új  és egy másik `@State property`-t `operand2` névvel.

```swift
    @State private var operand1: String = ""
    @State private var operand2: String = ""
```

> Adjunk hozzá a nézetünkhöz egy sima `Text`-et egy második `TextView`-t _2. operandus_ placeholderrel.

```swift
    Text("+")
            
    TextField("2. operandus", text: $operand2)
        .textFieldStyle(.roundedBorder)
        .padding(.horizontal)
```

Egy modifier-t nem csak az adott néztre, hanem az őt tartalmazóra is rá lehet helyezni.

> Töröljük ki a `.textFieldStyle()` mindkét `TextField` alól és adjuk hozzá az őket tartalmazó `VStack`-hez.

Nem változott semmi, de kicsit tisztább lett a kód.

> Hozzunk létre egy újabb `@State property`-t `result` névvel, hogy az eredményt abban tárolhassuk.

```swift
    @State private var result: String = "Result"
```

### Button <a id="button"></a>

> Ezután adjunk hozzá egy `Button`-t `=` felirattal a Stack-ünkhöz. 

A Button-nak két closure is kell, amit `Swift 5.3`-tól a _multiple trailing closures_ funkciónak hála, nem kell a init fejlécébe beírnunk. 

```swift
Button {
    //action
} label: {
    //text
}
```

> A label closure-ben adjunk meg egy `Text`-et a megfelelő felirattal!


> Az action closure-ben pedig számoljuk ki az `operand1` és `operand2` összegét!

```swift
Button{
    if let o1 = Float(operand1), let o2 = Float(operand2) {
        self.result = String(o1 + o2)
    }
} label: {
    Text("=")
}
```

Most már csak valahogy meg kellene jeleníteni az eredményt

> Adjunk hozzá egy újabb `Text`-et a Stack-ünkhöz. Ezúttal nem kell a bindig-ot beállítani, elég csak kiíratni.

```swift
Text("\(result)")
```

Valami ilyesmit kell kapnunk:

<img src="img/05_first_look.png" alt="04a" style="width: 40%;"/> 

### Layout <a id="layout"></a>

Kicsit dolgozzuk át a kinézetét az alkalmazásnak, hogy ne minden középen legyen.

> Tegyünk be egy `Spacer`-t az `iCalculator Pro` felirat közé

Most címen kívül minden a képernyő aljára került...

<img src="img/06_layout_begins.png" alt="04a" style="width: 40%;"/>

Design szempontjából nem túl praktikus, mert a billentyűzet rá talál csúszni a `TextField`-ekre.
De ezt érdemes kipróbálni a szimulátort is.

> Válasszuk ki az iPhone 13-t, mint target és futtassuk az alkalmazást.

Megállapíthatjuk, hogy a nézetünk átméreteződik, így a `TextField`-ek is feljebb csúsznak, ha feljön a billenytűzet.
És, azt is láthattuk, hogy működik a számológép.
A trükk az, hogy a billentyűzet átméretezi a Safe Area-t, amihez a nézetünk hozzá van kötve.

> Tegyünk be egy `Spacer`-t a Stack aljába is, hogy minden középre rendeződjön.

```swift
Text("\(result)")

Spacer()
```
<img src="img/07_fair_layout.png" alt="04a" style="width: 40%;"/>

Alakítsuk egy kicsit a gombunkat, mert se a színe, se a mérete, se a formája nem az igazi.

> Állítsuk be a gomb méretét! Mivel a `Text` az, ami látszik belőle, érdemes ezt átméretezni.

```swift
Button{
    ...
} label: {
    Text("=")
        .frame(width: 100, height: 30, alignment: .center)
}
```

### Button stílus <a id="buttonStyle"></a>

Ha kipróbáljuk, akkor most már sokkal naygobb területen "érzékeny" a gomb, de a határait még nem látjuk.

> Állítsunk be egy fekete, lekerekített keretet a `Text`-nek! 

Ezt `iOS 14`-ig még csak csak az `.overlay()` modifier segítségével lehetett megoldani. iOS 15-től szerencsére könnyebb dolgunk van. Onnantól ugyanis már használhatjuk a `buttonStyle()` és a `buttonBorderShape()` modifiereket.

> Töröljük vagy kommentezzük ki az imént létrehozott gombot `.overlay()`, `.foregroundColor()` és `.background()` modifier-ét.

> Állítsuk be először a `Button`-ön a `.buttonStyle()` modifiert `bordered`-re.

Nem valami szép...

<img src="img/12_gray_default_button.png" alt="04a" style="width: 20%;"/>

> Állítsuk be a `.buttonBorderShape()`-et `.capsule`-re.

A forma jó, de alig látszik...

<img src="img/13_gray_capsule_button.png" alt="04a" style="width: 20%;"/>

> Módosítsuk a `.buttonStyle()`-t `borderedProminent`-re.

Most már szép kék. A prominent beállítás a gomb `tint` color-ját állítja be színnek, ami alapértelmezetten a kék szín.

<img src="img/14_blue_capsule_button.png" alt="04a" style="width: 20%;"/>

> Módosítsuk a `Button` színét a `.tint()` modifier-rel.

```swift
.tint(Color.purple)
```

### Picker <a id="picker"></a>

A számológép még csak egy műveletet tud, ezt bővítsük ki!
A `+` felirat helyett tegyünk be egy `Picker`-t, amiben ki lehet választani az összeadás mellett a kivonást és a szorzást is.

> Ehhez először megint egy `@State property`-t kell létrehozni. Legyen a neve `selectedOperation`.

```swift
@State private var selectedOperation = 0
```

> A `Text("+")` helyett hozzunk létre egy `Picker`-t.

```swift
Picker("Operation", selection:$selectedOperation)
{
    Text("+").tag(0)
    Text("-").tag(1)
    Text("*").tag(2)
}
```

Ha most rákattintunk a `+` jelre, akkor egy felugró ablakot kell látnunk a másik két művelettel.

<img src="img/17_basic_picker_preview.png" alt="04a" style="width: 40%;"/>

Ez nem annyira ideális, lehetne szebb is.

> Állítsuk át a `Picker` stílusát `segmented`-re és `padding`-et is állítsuk be.

```swift
Picker("Operation", selection:$selectedOperation)
{
    Text("+").tag(0)
    Text("-").tag(1)
    Text("*").tag(2)
}
    .pickerStyle(.segmented)
    .padding()

```

Máris szebb az eredmény.

<img src="img/18_segmented_picker.png" alt="04a" style="width: 40%;"/>

Az egyes szegmensek ugyan kiválasztódnak, de jelenleg észben kell tartani, hogy melyik (`tag`) érték, melyik művelethez tartozik, ami nem az igazi.

> Hozzunk létre egy `enum`-ot `OperationType` névvel, ami az egyes műveleteket tartalmazza.

```swift
enum OperationType {
    case add
    case subtract
    case multiply
}
```

> Írjuk át a `selectedOperation` kezdőértékét. (Thx Type Inference)

```swift
@State private var selectedOperation = OperationType.add
```

> Cseréljük le a `Picker` `tag` értékeit `Int`-ről `OperationType`-ra.

```swift
Picker("Operation", selection:$selectedOperation)
{
    Text("+").tag(OperationType.add)
    Text("-").tag(OperationType.subtract)
    Text("*").tag(OperationType.multiply)
}
```

> Bővítsük a ki a `Button` funkcionalitását olymódon, hogy a `selectedOperation` alapján a megfelelő műveletet végezze el.

```swift
if let o1 = Float(operand1), let o2 = Float(operand2) {
    switch(selectedOperation){
    case .add:
        self.result = String(o1 + o2)
    case .subtract:
        self.result = String(o1 - o2)
    case .multiply:
        self.result = String(o1 * o2)
    }
}
```

> Próbáljuk ki az számológépet!

Még ennél is tovább tudunk meni. A cél. hogy az `enum` értékei alapján generálódjon le a `Picker` tartalma.
Ehhez a `ForEach`-et fogjuk segítségül hívni, ami végig fog iterálni az `OperationType`-on.

> Először is bővítsük ki az `OperationType`-ot! Állítsuk be a `rawValue` type-ot `String`-nek és adjunk egyedi értéket is minden elemére.

```swift
enum OperationType: String {
    case add = "+"
    case subtract = "-"
    case multiply = "*"
}
```

> Hogy a `ForEach` végig tudjon iterálni az `enum`-on, még le kell származni az `Identifiable` protocol-ból. Továbbá, hogy hivatkozni tudjunk az `enum` összes elemére, a `CaseIterable` protokollból is le kell származni. Ezt tegyük is meg! 

```swift
enum OperationType: String, CaseIterable, Identifiable {
    case add = "+"
    case subtract = "-"
    case multiply = "*"

    var id: String { self.rawValue }
}
```

> Végül csupán annyi a dolgunk, hogy lecseréljük a `Picker` törzsét.

```swift
Picker("Operation", selection:$selectedOperation)
{
    ForEach(OperationType.allCases){ operation in
        Text(operation.rawValue).tag(operation)
    }
}
```

> Adjunk hozzá egy újabb műveletet (pl.: az osztást) az `enum`-hoz!

Látható, hogy a UI autómatikusan változik, míg a `Button` eseménykezelőjében a `switch` jelzi, hogy egy ág nincs lefedve.

## SwiftUI - Egyszerű ToDo Alkalmazás <a id="todoApp"></a>
Ebben a feladatban egy működő teendőlista alkalmazást fogunk felépíteni. Az alkalmazás képes lesz új feladatokat felvenni, a meglévőket elvégzettnek jelölni és törölni őket.

![](todo_list.png)


> Nyisd meg az Xcode-ot és a _File > New > Project..._ menüben válaszd az _iOS > App_ sablont. Nevezd el a projektet MyTodo-nak, és győződj meg róla, hogy az Interface opció SwiftUI-ra van állítva. 

![](labor3_1.png)

### A Model <a id="model"></a>

A teendők tárolásához készítünk egy egységes struktúrát.

> Hozzunk létre egy új, üres Swift fájlt a projektben (File > New > File... > Swift File). Nevezd el `TodoItem.swift`-nek.

>Ebben az új fájlban definiálj egy struct-ot TodoItem néven, ami megvalósítja a az Identifiable protokollt. 

Az Xcode jelezni fogja, hogy szükséged van egy id tulajdonságra.

> Adj hozzá egyet konstans property-t, ami legyen `UUID` típusú.
```swift 
let id = UUID()
``` 
Ez minden teendőnek ad egy egyedi azonosítót, ami majd a lista kezelésekor hasznos lesz.

> Ha az Xcode problémázna, importáljuk be a `Foundation` frameworköt
```swift
import Foundation
```

> Adj hozzá két további tulajdonságot is: 
> - Egy `title`  nevű `String` típusú változót a teendő szövegének, 
> - Egy `isCompleted` nevű `Bool` típusú változót, ami számon tartja, hogy elvégeztük-e már a feladatot. 

> Minden új teendő befejezetlenként induljon.

### A ContentView <a id="contentView"></a>

> Most térjünk át a `ContentView.swift` fájlra, ahol a felhasználói felületet építjük fel.

> A `ContentView` struct-on belül, de a `body` property előtt, hozz létre két állapotváltozót az `@State` __property wrapper__ segítségével.

Az első tárolja majd a teendőink listáját: 

```swift
@State private var tasks: [TodoItem] = [] 
```

A fejlesztés kezdeti szakaszában érdemes nem üres többel indítani, hogy legyen mit megjeleníteni. Így módosítsuk a korábban írt kódot.

```swift
@State private var tasks: [TodoItem] = [
        TodoItem(title: "SwiftUI gyakorlás"),
        TodoItem(title: "Vegyél tejet", isCompleted: true),
        TodoItem(title: "Vidd le a szemetet")
    ]
```

A második állapotváltozó a felhasználói beviteli mező szövegét fogja tárolni:

```swift
@State private var newTodoTitle: String = ""
```

> Cseréld le a body teljes tartalmát egy `VStack`-re. Ez a konténer fogja függőlegesen elrendezni a fejlécet, a listát és a a beviteli mezőt.

> A `VStack`-en belül hozz létre egy `List`-et.

> A `List`-en belül használj egy `ForEach` ciklust, ami végigmegy a `tasks` tömbödön.

```swift
List {
    ForEach($tasks) { $task in
        ...
    }
}
```

>A `ForEach` minden `task` eleméhez hozz létre egy `HStack`-et, hogy a _pipa_ és a _szöveg_ egymás mellett jelenjen meg

> A `HStack`-en belül az első elem egy `Image` legyen. Az `Image(systemName:)` inicializálót használd. 

> Egy feltétellel addjuk meg a kép nevét: ha a `task.isCompleted` igaz, akkor a kép neve legyen __"checkmark.circle.fill"__, egyébként pedig __"circle"__.

```swift
Image(systemName: task.isCompleted ? "checkmark.circle.fill" : "circle")
```

> Ha szeretnénk, hogy más színű is legyen a pipa, akkor adjuk hozzá az `Image`-hez egy `.foregroundColor` modifier-t, amiben a szín a `task.isCompleted`-től függően `.green`, vagy `primary`.

> A kép után helyezz el egy `Text` nézetet, ami megjeleníti a `task.title`-t.

> Alkalmazz a `Text`-re egy `.strikethrough()` modifiert. 
> - Az első paramétere legyen a `task.isCompleted`, ami alapján eldönti, hogy áthúzza-e a szöveget.
> - A második paramétere legyen a `.secondary` Color.

>A `VStack` tetejére tegyél egy `Text`-et __"Teendőim"__ felirattal.

>Állítsuk be a szöveg méretét a `.font` modifierrel `.largeTitle`-ra.

### A Beviteli Felület Hozzáadása <a id="input"></a>
A felhasználónak szüksége van egy helyre, ahol új teendőket gépelhet be.

> A `VStack`-en belül, a `List` alá, illessz be egy új `HStack`-et.

> Ennek a `HStack`-nek az első eleme egy `TextField` legyen. Az első paramétere legyen a `placeholder` szöveg (pl. __"Új teendő..."__), a második, text paramétere pedig _binding_ a `newTodoTitle` propertyhez. Ezt a `$` jel használatával teheted meg: `$newTodoTitle`.

> A `TextField` után, még mindig a `HStack`-en belül, adj hozzá egy `Button`-t. A gomb címkéje legyen a __"Hozzáad"__ szöveg. A gomb akciója egyelőre legyen egy üres {} blokk. 

```swift
Button("Hozzáad") {
    addNewTask()
}
```

> A `Button`-hoz adjunk hozzá egy `.buttonStyle` modifiert, amiben a `.bordered` stílust állítjuk be.

> Az esztétika kedvéért adj egy `.padding()` modifiert is a `HStack`-hez is.

### Az Új Teendő Hozzáadásának Logikája <a id="newTodoLogic"></a>

Most töltsük fel élettel a _"Hozzáad" gombot_.

> A `ContentView` struct-on __belül__, de a `body`-n __kívül__, hozz létre egy új, `private` metódust `addNewTask()` névvel.

> Ezen a függvényen belül ellenőrzi, hogy a newTodoTitle nem üres-e (`.isEmpty` property).

> Ha nem üres, hozz létre egy új `TodoItem` példányt a `newTodoTitle` értékével.

> Ezt az új példányt add hozzá a `tasks` tömbhöz az `.append()` metódussal.

> Végül állítsd vissza a `newTodoTitle` értékét egy üres stringre (__""__), hogy a beviteli mező kiürüljön.

> Most menj vissza a _"Hozzáad" gombodhoz_ a `body`-ban, és az eddig üres akció blokkjába hívd meg az `addNewTask()` metódust.

### Befejezett/Befejezetlen Teendők <a id="todoStateChange"></a>

Tegyük lehetővé, hogy a felhasználó egy koppintással elvégzettnek jelölhessen egy teendőt.
A `ForEach` ciklust módosítanod kell, hogy az elemeket bindinggal kezelje. 

> Írd át a `ForEach(tasks)`-ot `ForEach($tasks)`-ra, a `task in`-t pedig `$task in`-re. 

Ez lehetővé teszi, hogy közvetlenül módosítsd a ciklusban lévő elemeket.

> Keresd meg a `HStack`-et a `ForEach`-en belül (ami egy teendőt jelenít meg). Adj hozzá egy `.onTapGesture` modifiert.

> Az `.onTapGesture` akciójának blokkjában hívd meg a `task.isCompleted.toggle()` metódust. 

Ez automatikusan átváltja a logikai értéket az ellenkezőjére. A @State-nek köszönhetően a felület azonnal frissülni fog.

### A Törlés Funkció <a id="delete"></a>
Végül adjuk hozzá a klasszikus _"swipe to delete"_ funkciót.

>A `ForEach` ciklushoz adj hozzá egy `.onDelete(perform:)` modifiert.

Ez a modifier egy függvényt vár paraméterként. 

> Hozzunk létre egyet! Az `addNewTask` metódushoz hasonlóan, hozz létre egy új, private metódust `deleteTask` névvel, ami egy `offsets` nevű `IndexSet` típusú paramétert vár. 

A paraméter megmondja, melyik sor(ok)at akarja a felhasználó törölni.

> A `deleteTask` függvény törzsében mindössze ennyit kell írnod: 

```swift
tasks.remove(atOffsets: offsets)
```

> Végül add meg ezt a metódust a módosítónak: `.onDelete(perform: deleteTask)`.