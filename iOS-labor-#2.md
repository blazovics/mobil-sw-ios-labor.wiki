# Mobilszoftver Laboratórium 2 - iOS 

Ez az útmutató végigvezet két komplett SwiftUI alkalmazás felépítésén.
Az első bemutatja a `TabView`, `NavigationStack` és a `sheet` modális ablak használatát. Az alkalmazás egy "Kedvenc Helyeim" lista lesz.
A második pedig képes lesz megjeleníteni egy kiválasztott város **aktuális időjárását** és **5 napos előrejelzését**. A felhasználó képes lesz új várost keresni.


## 1. feladat: BestPlaces <a id="iCalculatorPro"></a>

> Nyisd meg az Xcode-ot és a File > New > Project... menüben válaszd az iOS > App sablont. Nevezzük el az alkalmazást **BestPlaces**-nak!

### A Model

> Hozz létre egy új Swift fájlt `Place.swift` néven.

> Definiálj benne egy `Place` nevű `struct`-ot a következő nevű és típusú property-kkel
> - `id` (UUID) 
> - `name` (String) 
> - `description` (String)
> - `icon` (String)

> A `Place` feleljen meg az **`Identifiable`** és **`Hashable`** protokolloknak.


### TabView

Most az alkalmazás fő, "tab-füles" 👂 szerkezetét alakítjuk ki.

> Nyisd meg a `ContentView.swift` fájlt

> Cseréld le a meglévő `VStack`-et egy `TabView`-ra.

> Helyezz el két ideiglenes nézetet (pl. `Text`) a `TabView`-n belül, és mindegyikhez adj hozzá egy `.tabItem` módosítót:
> * Első tab: `Image(systemName: "map.fill")` ikonnal és `"Helyek"` _label_-lel.
> * Második Tab: `Image(systemName: "person.fill")` ikonnal és `"Profil"` _label_-lel.

### NavigationStack

Most pedig használjuk a `NavigationStack`-et a hierarchikus navigációhoz.

> Hozz létre egy új **SwiftUI View** fájlt `PlacesListView.swift` néven.

> Hozz létre egy `@State` property-t `places` néven, ami egy `[Place]` tömb. 

> Töltsd fel néhány példa adattal
```swift
@State private var places: [Place] = [
    Place(name: "Eiffel-torony", description: "Párizs ikonikus tornya.", icon: "🗼"),
    Place(name: "Szabadság-szobor", description: "Neoklasszicista szobor New York kikötőjében.", icon: "🗽"),
    Place(name: "Kolosszeum", description: "Ovális amfiteátrum Róma központjában.", icon: "🏛️")
]
```
    
> Hozz létre egy másik `@State` property-t, aminek a neve legyen `showingAddPlaceSheet`, a típusa `Bool` és a kezdőértéke `false`


> A nézet `body`-ját (a `VStack`-et) cseréld le egy `NavigationStack`-re

> A `NavigationStack`-en belül hozz létre egy `List`-et, ami a `places` tömbön iterál.

```swift
NavigationStack {
    List(places) { place in
        ...
    }
}
```

> A lista minden eleméhez használj `NavigationLink(value: place)`-et. A link _label_-jeként jelenítsd meg a hely ikonját és nevét

```swift
List(places) { place in
    NavigationLink(value: place) {
        HStack {
            Text(place.icon)
            Text(place.name)
        }
    }
}
```

> Érdemes kicsit csinosítani a megjelenésen, például a `font(...)`, a `foregroundColor(...)`, stb. modifier-ek használatával

> A `List` után add hozzá a `.navigationDestination(for: Place.self)` modifier-t 

Ez kezeli, hogy hova navigáljon az app egy `Place` objektumra kattintva

> A `destination` blokkba egyelőre egy ideiglenes `Text("Részletek oldal")` kerüljön

> Adj a `List`-hez egy `.navigationTitle("Kedvenc Helyeim")` modifier-t

> Ezután adj hozzá (szintén a `List`-hez) egy `.toolbar`-t egy `Button`-nal. Ehhez egy `ToolbarItem`-et is létre kell hozni, aminek a `placement` paraméterének be kell állítani, hogy hová szeretnénk elhelyezni az elemet.

A `placement` egyenlőre legyen `.navigationBarTrailing`. iOS 26-tól viszont `.topBarTrailing`-et ajánlott már használni.

```swift
.toolbar {
    ToolbarItem(placement: .navigationBarTrailing) {
        Button{
            ...
        } label: {
            ...
        }
    }
}
```

> A gomb `label`-je legyen egy plusz jel (`Image(systemName: "plus")`), és a lenyomására a `showingAddPlaceSheet` értéke váltson `true`-ra

> Menj vissza a `ContentView.swift`-be, és az első fül ideiglenes `Text`-jét cseréld le a `PlacesListView()`-ra.

### További nézetek

Most elkészítjük a hiányzó képernyőket.

#### PlaceDetailView

> Hozz létre egy új **SwiftUI View** fájlt `PlaceDetailView.swift` néven

> Adj a nézethez egy `place` nevű, `Place` típusú property-t

> Egy `VStack` segítségével jelenítsd meg a kapott `place` ikonját, nevét és leírását

> A `PlacesListView.swift`-ben a `.navigationDestination` módosítóban cseréld le az ideiglenes `Text`-et `PlaceDetailView(place: place)`-re.

#### AddPlaceView

> Hozz létre egy új **SwiftUI View** fájlt `AddPlaceView.swift` néven

Ezen a nézeten lehet majd új helyet felvenni

> Hozz létre `@State` property-ket az űrlap mezőinek (`name`, `description`, `icon`)

> Adj hozzá egy `@Binding var places: [Place]` property-t, hogy a nézet módosítani tudja az eredeti listát

> Adj hozzá egy `@Environment(\.dismiss)` változót a nézet bezárásához

```swift
@Environment(\.dismiss) var dismiss
```

> A `body` tartamát csomagold be egy `NavigationStack`-be, hogy legyen fejléce

> Hozz léte egy `Form`-ot, amibe helyezz el `TextField`-eket, amiket a helyi `@State` változókhoz kötsz.

```swift
NavigationStack {
    Form {
        Section(header: Text("Hely adatai")) {
            TextField("Hely neve", text: $name)
            TextField("Leírás", text: $description)
            TextField("Ikon (emoji)", text: $icon)
        }
    }
}
```

> A `Form`-hoz adjunk hozzá egy `.navigationBarItems` modifier-t, amire helyezz el két gombot

```swift
.navigationBarItems(
    leading: Button("Mégse") {
        ...
    },
    trailing: Button("Mentés") {
        ...
    }
)
```

 > A "Mégse" gomb hívja meg a `dismiss()`-t

> A "Mentés" gomb hozzon létre egy új `Place`-t, amit adjon hozzá a `places` tömbhöz, majd hívja meg szintén a `dismiss()`-t

> A `PlacesListView.swift`-ben, a `NavigationStack`-en belül adj hozzá egy `.sheet(isPresented: $showingAddPlaceSheet)` modifier-t

> A `content` blokkba add meg az `AddPlaceView(places: $places)`-t.

```swift
.sheet(isPresented: $showingAddPlaceSheet) {
    AddPlaceView(places: $places)
}
```


#### ProfileView

Végül elkészítjük a második tab tartalmát.

> Hozz létre egy új **SwiftUI View** fájlt `ProfileView.swift` néven

> Építs fel egy egyszerű profilt egy `VStack`-ben egy `Image(systemName: "person.crop.circle.fill")` ikon és néhány `Text` elem segítségével

> A `ContentView.swift`-ben a második tab ideiglenes `Text`-ét cseréld le egy `NavigationStack`-re, ami a `ProfileView()`-t tartalmazza. Ez biztosít egy címsort a profiloldalnak.

> A `ProfileView.swift`-ben adj a nézethez egy `.navigationTitle(...)` modifier-t megfelelő tartalommal.

Ezzel a feladat kész. Futtasd az alkalmazást, és teszteld a működését!

## 2. feladat: MyWeather <a id="MyWeather"></a>

> Nyisd meg az Xcode-ot és a File > New > Project... menüben válaszd az iOS > App sablont. Nevezzük el az alkalmazást **MyWeather**-nak!

### Regisztráció és a projekt létrehozása

> Regisztrálj egy ingyenes fiókot az **[OpenWeatherMap](https://openweathermap.org/appid)** weboldalon, és generálj egy személyes **API kulcsot**. Ez elengedhetetlen az adatok lekéréséhez.

> Ha sokáig tartana a regisztráció, használd ezt a kulcsot: c326044b4f02640094e4ada346a3afdb

> Egy böngésző vagy API kliens segítségével ismerkedj meg a `/weather` (aktuális) és `/forecast` (előrejelzés) végpontok **JSON** válaszával. 

Példák:
1. `https://api.openweathermap.org/data/2.5/weather?q=Budapest&units=metric&appid={APP_ID}`
2. `https://api.openweathermap.org/data/2.5/forecast?q=Budapest&units=metric&appid={APP_ID}`

> Figyeld meg a struktúrát, a kulcsneveket és az adattípusokat.

> Hozz létre egy új, **SwiftUI** alapú **iOS App** projektet az Xcode-ban.

### Adatmodellek Felépítése

> Hozz létre egy új Swift fájlt, pl. `WeatherModels.swift`. Ebben a fájlban lesznek definiálva a kérésekre kapott válaszokat leíró struct-ok.

> Az elemzett JSON struktúra alapján hozd létre `struct`-okat.    
> Készíts egy-egy modellt
> * Az aktuális időjárásra, ami tartalmazza a város `nevét`, a `hőmérsékletet`, a `szelet` és az `időjárás leírását`.
> * Az előrejelzésre, ami egy listát tartalmaz a jövőbeli adatpontokból.

> Minden létrehozott `struct` feleljen meg a **`Codable`** protokollnak. Ez teszi lehetővé, hogy a `JSONDecoder` automatikusan átalakítsa a hálózati választ a te Swift modelljeiddé.

Egy lehetséges megoldás:
```swift
struct CurrentWeatherData: Codable {
    let name: String
    let main: Main
    let weather: [Weather]
    let wind: Wind
}

struct Main: Codable {
    let temp: Double
    let feels_like: Double
    let humidity: Int
}

struct Weather: Codable {
    let description: String
    let icon: String
}

struct Wind: Codable {
    let speed: Double
}

struct ForecastData: Codable {
    let list: [ListItem]
}

struct ListItem: Codable, Identifiable {
    var id: Int { dt }
    let dt: Int
    let dt_txt: String
    let main: Main
    let weather: [Weather]
}

```


### Hálózati Kommunikáció 

> Hozz létre egy `WeatherService.swift` fájlt benne egy `WeatherService` nevű `class`-szal.

> Tedd az osztályodat `Observable`-lé az `@Observable` makróval, hogy a SwiftUI nézetek figyelni tudják a benne történő változásokat. Ne felejts el egy `import`-tal hivatkozni a `SwiftUI` framework-re.

> Hozz létre property-ket a letöltött adatok: **aktuális időjárás**, **előrejelzés**, a **betöltési állapot** (`isLoading`) és az **esetleges hibaüzenetek** (`errorMessage`) tárolására.

> Írj egy-egy `async` függvényt a két funkcióhoz, amik:
> * Biztonságosan felépítik a teljes URL-t a városnév és az API kulcsod segítségével.
> * Az `URLSession` segítségével, `async/await` használatával letöltik az adatokat.
> * A `JSONDecoder` segítségével a kapott JSON-t a korábban létrehozott **`Codable`** modelljeiddé alakítják.
> * A sikeresen dekódolt adatokat a megfelelő **`@Published`** változókba mentik.
>  * A teljes folyamatot `do-catch` blokkba ágyazzák a hibakezelés érdekében.

Egy lehetséges kiindulási alap:
```swift
func fetchWeather(for city: String)async {
    guard let url = URL(string: "https://api.openweathermap.org/data/2.5/weather?q=\(city)&appid=\(apiKey)&units=metric")
    else {
        return
    }
        
    guard let response = try? await URLSession.shared.data(for: URLRequest(url:url))
    else {
        return
    }
                
    do {
        self.weatherInfo = try JSONDecoder().decode(WeatherInfo.self, from: response.0)
    }
    catch(let error) {
        print("Error decoding: \(error)")
    }
}
```

### Főképernyő 

> Hozz létre egy `MainWeatherView.swift` nevű SwiftUI View fájlt.

> Hozz létre egy példányt a `WeatherService`-ből **`@State`** property wrapperrel.

> Használj `VStack`, `HStack` és `Spacer` elemeket a dizájn kialakításához. 

> Helyezz el `Text` elemeket az adatok (város, hőmérséklet, stb). 

> Az időjárás ikon megjelenítéséhez használj `AsyncImage` nézetet. 

Példa az `AsyncImage` használatára:
```swift
    AsyncImage(url: URL(string: "https://openweathermap.org/img/wn/\(iconName ?? "01d")@2x.png"))
```

> A nézet logikája kezelje a `WeatherService` állapotait:
> * Ha az `isLoading` igaz, mutasson egy `ProgressView`-t.
> * Ha az `errorMessage` nem üres, jelenítse meg a hibát.
> * Ha az adatok rendelkezésre állnak, mutassa az időjárási információkat.

> Használd a `.task` módosítót a nézeten, hogy automatikusan elindítsd az adatletöltést a képernyő megjelenésekor.

### Keresés

Tegyük interaktívvá az alkalmazást.

> Hozz létre egy új `CitySearchView.swift` SwiftUI View fájlt.

> Adj hozzá egy `TextField`-et a városnév beírásához és egy `Button`-t a keresés elküldéséhez.

Figyelj oda, hogy a Button action-jében az async hívást egy `Task{...}`-on belül valósítsd meg.

> Használj `@Binding`-ot, hogy a kereső nézet frissíteni tudja a fő nézetben tárolt, keresett város nevét.

```swift
@Binding var currentCity: String
```

> A fő nézetből egy gombnyomásra jelenítsd meg a kereső nézetet egy `.sheet` módosítóval (felugró lapként).

### Előrejelzés 

Hozzunk létre egy dedikált felületet a részletes adatoknak.

> Hozz létre egy új `ForecastView.swift` SwiftUI View fájlt, aminek a fő nézet adja majd át a letöltött előrejelzési adatokat, amikor a felhasználó odanavigál.

> Használj `List`-et az előrejelzési adatok soronkénti megjelenítéséhez. Minden sor tartalmazza a dátumot, a hőmérsékletet és az ikont.

> Mivel az API 3 órás adatokat ad, írj egy logikát (pl. egy `computed property`-t), ami leegyszerűsíti a listát, és naponta csak egy (pl. a déli) előrejelzést mutat.

Valahogy így:
```swift
let forecast: ForecastData
    
private var dailyForecasts: [ListItem] {
    forecast.list.filter { $0.dt_txt.contains("12:00:00") }
}
```


### Végső Összeállítás és Navigáció

Fésüld össze az elemeket egy működő egésszé.

> A `MainWeatherView`-t csomagold be egy `NavigationStack`-be, hogy a `NavigationLink` működjön, és a felhasználó átjuthasson az előrejelzés képernyőjére.

```swift
NavigationStack{
    ...
    if let forecast = weatherService.forecastData {
        NavigationLink("5 napos előrejelzés") {
            ForecastView(forecast: forecast)
        }.buttonStyle(.borderedProminent)
    }
}
```

> Az alkalmazás központi `App` protocolt megvalósító `@main` fájljában állítsd be, hogy a `MainWeatherView` legyen az induló nézet.

> Futtasd az alkalmazást. Próbálj ki érvényes és érvénytelen városneveket, és ellenőrizd, hogy a betöltési állapot, az adatmegjelenítés, a hibakezelés és a navigáció is a tervek szerint működik-e.

