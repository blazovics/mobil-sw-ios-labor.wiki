# Mobilszoftver Laboratórium 2 - iOS: Foody

## A labor témája

A labor során elkészített alkalmazás az `iOS` által nyújtott különböző UI technológiákat mutatja be.

A labor során érintett témák:

* Auto Layout
* Adaptive Layout
* `StackView`
* `CollectionView`

Az alkalmazást `Xcode 13`-mal, `Swift 5`-ben, `iOS 15` minimális operációs rendszer verzióval fogjuk elkészíteni.

[A res mappa](res.zip) itt érhető el.

## Az alkalmazás elkészítésének lépései

### Bejelentkezési képernyő létrehozása

> Hozzunk létre egy új, `Single View App` projektet, **`Foody`** névvel. A programozási nyelvet ne felejtsük el `Swift`re állítani:

<img src="img/01_new_project.png" alt="01" style="width:66%;"/>

> A `Main.storyboard`ban állítsuk be a megjelenített eszközt **`iPhone 11`**-re. (A `Storyboard` ezt a méretet fogja szimulálni nekünk.)

<img src="img/02_default_size_class.png" alt="02" style="width: 60%;"/>

> Adjunk hozzá a `View Controller`hez egy `UIImageView`t, két `UITextField`et és egy `UIButton`t az alábbi elrendezésben:

<img src="img/03_login_layout.png" alt="03" style="width: 60%;"/>

> Nyissuk meg az `Assets.xcassets` katalógust, ami elsősorban a képi erőforrásokat tartalmazza.

>Húzzuk be a `res/hamburger.jpg` fájlt az `Assets.xcassets` katalógusba.

> Menjünk vissza a `Main.storyboard`-ba és az `Attribute Inspector`-ban állítsuk be az `Image View` képeként. A `Content Mode`-ot állítsuk `Aspect Fill`re, valamint, hogy ne lógjon túl a kép a `UIImageView` méretén, a pipáljuk be a `Clip to Bounds` attribútum melletti négyzetet.

<img src="img/04_uiimageview_attributes.png" alt="04" style="width: 50%;"/>

> Az első `UITextField` tulajdonságainál állítsuk be `Placeholder`nek a **Username** feliratot, a másodiknál a **Password** feliratot. A két beviteli mező `Content Type` attribútumját szintén ezeknek megfelelően állítsuk be. A jelszó mezőnél még pipáljuk be a **Secure Text Entry** checkboxot is!

<!-- -->
> Futtassuk le az alkalmazást a szimulátorban (ne felejtsük el kiválasztani az `iPhone 11` szimulátort) és forgassuk el a kijelzőt!

A szimulátor elforgatásához nyomjuk le a `⌘ + →` vagy a `⌘ + ←` billentyűkombinációt, attól függően, hogy milyen irányba szeretnénk fordítani.

Az összeállított nézet sajnos nem jelent jól meg fekvő módban. Ahhoz, hogy a kívánt elrendezés megmaradjon, `Auto Layout` kényszerekre lesz szükség.

> Jelöljük ki az `Image View`-t, és adjunk hozzá egy kényszert, ami a nézetet a tartalmazó nézet közepére pozícionálja. Ehhez az `Align` menüből válasszuk ki a `Horizontally in Container`t, a konstans értéke legyen **0**!

<img src="img/05_uiimageview_align.png" alt="05" style="width: 60%;"/>

> Kattintsunk az _Add 1 Constaint_ gombra!

Ekkor megváltozik a nézetvezérlő képe és piros vonalak jelennek meg, melyekkel az `Xcode` kényszerek hiányát jelzi. Amíg nem adtunk hozzá egyetlen kényszert sem, addig azokat a rendszer fordítási időben legenerálja az abszolút pozíció és méret alapján. Azzal, hogy egy kényszert manuálisan hozzáadtunk a nézetünkhöz, a rendszer már nem tudja, hogy milyen egyéb kényszereket generáljon magától. Ezt a `Document Outline` is mutatja.

<img src="img/06_document_outline.png" alt="06" style="width: 60%;"/>

> Kattintsunk rá a piros nyílra!

<img src="img/07_missing_constraints.png" alt="07" style="width: 60%;"/>

A hiba tehát az, hogy az `Auto Layout` motor függőlegesen nem tudja meghatározni az `Image View` pozícióját.

> Állítsuk be, hogy a kép távolsága a `Safe Area` tetejétől **40** legyen!

<img src="img/08_safe_area_constraint.png" alt="08" style="width: 60%;"/>

> Nézetünk még így sem tökéletes, rögzítsük a kép méretét újabb kényszerek segítségével:

<img src="img/09_image_size.png" alt="09" style="width: 60%;"/>

Ezzel a kép már fekvő tájolás esetén is jó helyre kerül, a többi nézetünk viszont még nem.

> Méretezzük és pozícionáljuk a többi elemet a képhez! Jelöljük ki a két `Text Field`et, az `Add new Constraint` menüből adjuk hozzá az `Equal Width` kényszert. Ezután az egyik beviteli mezőről a `Ctrl` gomb vagy a `jobb egérgomb` lenyomása mellett húzzuk át a kék jelölőt a fenti `Image View`-ra, majd a megjelenő ablakban válasszuk szintén az `Equal Widths` lehetőséget!

Ha valamiért nem "szélesednének ki" a `TextField`-ek, akkor érdemes az `Attribute Inspector`-ban megnézni az egyes `Constraint`-eken duppla kattintással, hogy nem állítódott-e el valami.

<img src="img/09_1_ambigous_constraint.png" alt="09" style="width: 60%;"/>

<img src="img/09_2_ambigous_constraint.png" alt="09" style="width: 30%;"/>

<img src="img/10_equal_width.png" alt="10" style="width: 60%;"/>

> Rögzítsük horizontálisan a `Text Field`eket a _Login_ gombbal együtt a tartalmazó nézet a közepére a már ismert módon!

<!-- -->
> Az `Image View`, a `Text Field`ek és a `Button` közötti távolságokat állítsuk **8**-ra!

<img src="img/11_y_constraints.png" alt="11" style="width: 60%;"/>

Az **Adaptive Layout** segítségével lehetőségünk van tetszőleges kényszereket bizonyos `Size Class` alapján variálni.

> Álló nézetben vigyük lejjebb az egész nézetet! Ehhez válasszuk ki a `Size inspector`ban az `Image View` felső kényszerét, a `Constant` mellett a `+` gombra kattintva adjunk hozzá egy `Compact Width` és `Regular Height` alapú variációt, az ehhez tartozó konstanst pedig állítsuk **160**-ra!

<img src="img/12_constraint_size_class_variation.png" alt="12" style="width: 60%;"/>

> Ellenőrizzük az elkészített UI-t a szimulátorban!

Azt látjuk, hogy `landscape` módban az `Text Field`eket kitakarja a billentyűzet.

Erre (jelenleg) a legegyszerűbb megoldás, ha billentyűzet megjelenésekor minden elemet feltolunk. (Éles alkalmazásban valószínűleg elegánsabb egy `Scroll View` használata.) Függőlegesen minden elem valójában a `Image View`-hoz igazodik, így ennek a pozícióját kell változtatni a billentyűzet láthatóságának függvényében.

> Hozzunk létre egy új **`LoginViewController`** osztályt és állítsuk ezt be a `Storyboard`ban a nézetvezérlő osztályának (`Identity inspector`). (Ezután kitörölhetjük a `ViewController.swift` fájlt, ugyanis nem lesz rá szükségünk.)

<!-- -->
> Vegyünk fel egy `Outlet`et a kép `SafeArea.top` kényszeréhez! Ehhez jelöljük ki a kényszert, majd a szokásos módon húzzuk át a `LoginViewController.swift` fájlba az `Assistant Editor`ban. Az `Outlet` neve legyen **`imageViewTopConstraint`**.

<!--  -->
> Továbbá vegyünk fel még egy `Outlet`et az alsó `Text Field`hez **`passwordTextField`** néven!

<!--  -->
> Ezek után iratkozzunk fel, illetve le a billentyűzet megjelenése és eltűnése rendszer eseményekre a `viewWillAppear(_:)` és `viewWillDisapear(_:)` metódusokban!

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    
    NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillShow), name: UIResponder.keyboardWillShowNotification, object: nil)
    NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillHide), name: UIResponder.keyboardWillHideNotification, object: nil)
}

override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    
    NotificationCenter.default.removeObserver(self)
}
```

> Valósítsuk meg a két függvényt! A konstans beállításához használjunk animációt!

```swift
@objc private func keyboardWillShow(notification: Notification) {
    if 
        let userInfo = notification.userInfo,
        let keyboardSize = (userInfo[UIResponder.keyboardFrameEndUserInfoKey] as? NSValue)?.cgRectValue,
        let duration = (userInfo[UIResponder.keyboardAnimationDurationUserInfoKey] as? NSNumber)?.doubleValue {
            if passwordTextField.frame.maxY > view.frame.height - keyboardSize.height {
                UIView.animate(withDuration: duration, animations: {
                    self.imageViewTopConstraint.constant -= keyboardSize.height
                    self.view.layoutIfNeeded()
                })
            }
    }
}

@objc private func keyboardWillHide(notification: Notification) {
    if 
        let userInfo = notification.userInfo,
        let duration = (userInfo[UIResponder.keyboardAnimationDurationUserInfoKey] as? NSNumber)?.doubleValue {
            UIView.animate(withDuration: duration) {
                self.imageViewTopConstraint.constant = UIDevice.current.orientation == .portrait ? 160 : 40
                self.view.layoutIfNeeded()
            }
    }
}
```

> Végül pedig vegyük fel a `Text Field` eltűntetésért felelős **`Did End On Exit`** esemény metódusát és kössük be mindkét `Text Field`hez úgy, hogy a `Type` mezőben a `UITextField` legyen kiválasztva!

<img src="img/12_1_did_end_on_exit.png" alt="13" style="width: 30%;"/>

> Iratkozzunk le a `firstResponder` státuszról.

```swift
@IBAction func editingDidEndOnExit(_ sender: UITextField) {
  sender.resignFirstResponder()
}
```

> Próbáljuk ki az alkalmazást!

### Lista nézet

Az alkalmazás belépés után egy lista nézetben ételeket jelenít meg. Használjunk `Navigation Controller`t a navigáció megvalósításához!

> A `Storyboard`on jelöljük ki a `LoginViewController` nézetvezérlőt, majd válasszuk a menüből az `Editor` / `Embed In` / `Navigation Controller`t.

`iOS 11`-től lehetőség van a `Navigation Bar`okat nagy méretű fejléccel használni, amely újabb, _modernebb_ hatást kelt.

> Aktiváljuk a `Navigation Bar` `Attributes inspector`ában a `Prefers Large Titles` attribútumot:

<img src="img/13_large_titles.png" alt="13" style="width: 60%;"/>

A `Navigation Controller`hez tartozó nézetek innentől a nagyobb fejlécet használják, a meglévő, bejelentkező nézetünkön viszont egyáltalán nincs szükségünk a `Navigation Bar`ra.

> Írjuk felül a `LoginViewController` megfelelő életciklus-metódusait, a `Navigation Bar` elrejtéséhez, illetve későbbi megjelenítéséhez:

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    
    navigationController?.setNavigationBarHidden(true, animated: animated)

    NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillShow), name: UIResponder.keyboardWillShowNotification, object: nil)
    NotificationCenter.default.addObserver(self, selector: #selector(keyboardWillHide), name: UIResponder.keyboardWillHideNotification, object: nil)
}

override func viewWillDisappear(_ animated: Bool) {
    super.viewWillDisappear(animated)
    
    navigationController?.setNavigationBarHidden(false, animated: animated)

    NotificationCenter.default.removeObserver(self)
}
```

> Adjunk hozzá egy `Collection View Controller`t a `Storyboard`hoz!

A `UICollectionView` az előző laboron már megismert `UITableView` _társa_, amely rendezett kollekciókat képes megjeleníteni testreszabható elrendezésben. A `Table View`-hoz hasonlóan az elemei cellák, melyek egy *adatforráson* (`UICollectionViewDataSource`) keresztül kapják a megjelenítendő adatot, az interakciókat pedig egy `delegate` (`UICollectionViewDelegate`) segítségével kezeli.

> A `LoginViewController` `Login!` gombjáról _húzzunk_ egy `Show` típusú `Segue`-t az új `View Controller`re!

Mielőtt összeállítanánk az ételeket megjelenítő nézetet, töltsünk be néhány adatot. Ez ideális esetben egy hálózati hívással történne meg, most viszont a labor keretében adjuk hozzá a kezdeti listát az alkalmazáshoz.

> Töltsük le a `res/images.zip` fájlt, tömörítsük ki, és a tartalmát húzzuk be az `Assets.xcassets` katalógusba!

<!-- -->
> A `res/foodlist.json` fájlt adjuk hozzá (egy egyszerű `drag & drop`-pal) az alkalmazás projektünkhöz! Ne felejtsük el bepipálni a `Copy items if needed` checkboxot!

<img src="img/13_1_copy_item.png" alt="14" style="width: 60%;"/>

A megjelenített ételeket a `FoodItem` modell `struct`tal fogjuk reprezentálni, amely egy címet, egy kép nevét, és egy rövid leírást fog tartalmazni.

> Adjunk hozzá egy új `Swift` fájlt a projekthez `FoodItem.swift` néven! Hozzuk létre a structot!

```swift
struct FoodItem: Codable {
    let title: String
    let imageName: String
    let details: String
}
```

Az ételek eléréséhez készítsünk egy `FoodManager` osztályt, ami betölti és feldolgozza a `JSON` fájlunkat az előző laboron megismert `Codable` protocol segítségével. 

> Hozzuk létre a `FoodManager.swift` fájlt, és valósítsuk meg az osztályt!

```swift
final class FoodManager {
    
    static let shared = FoodManager()
    var foods = [FoodItem]()
    
    private init() {
        let filePath = Bundle.main.path(forResource: "foodlist", ofType: "json")
        let jsonData = NSData(contentsOfFile: filePath!)!
        
        do {
            foods = try JSONDecoder().decode([FoodItem].self, from: jsonData as Data)
        } catch {
            foods = [FoodItem]()
        }
    }
}
```

Térjünk vissza a felhasználói felület elkészítéséhez!

> Hozzuk létre a listázó képernyőhöz tartozó `View Controller` osztályt! Ehhez a fájl hozzáadásánál válasszuk a  `Cocoa Touch Class` elemet, az osztály nevének a `FoodListViewController`t, ősosztálynak pedig a `UICollectionViewController`t! 

> A `Storyboard`on állítsuk be az `Identity inspector`ban a nézetvezérlő osztályának!

<!-- -->
> A `Food List View Controller`-ben jelöljük ki a `Navigation Item`-et, és állítsuk be a _Title_-t **Foody**ra! 

Láthatjuk, hogy ez már a nagy méretű fejlécen jelenik meg.

<img src="img/14_vc_title.png" alt="14" style="width: 60%;"/>

> Jelöljük ki a `Collection View`-t, és a `Size inspector`ban állítsuk be a cella méretét **160 x 160**-ra, a szekciók közötti behúzást pedig **8**-ra minden oldalról. Az `Estimate Size` pedig legyen `None`!

<img src="img/15_collectionview_sizes.png" alt="15" style="width: 60%;"/>

Ezek a méretek egyelőre csak iránymutatásként fognak szolgálni, a cella méretét később a képernyő méretéhez igazítjuk, a tartalmát pedig az `Auto Layout` segítségével pozícionáljuk.

> Vegyünk fel a cellába a `Content View`-n belül egy `Image View`-t, és rögzítsük kényszerekkel a cella 4 széléhez!

<img src="img/16_cell_imageview_constraints.png" alt="16" style="width: 80%;"/>

> Az ételek címének megjelenítéséhez adjunk hozzá egy `Label`t a cellához, rögzítsük a cella aljára.

<img src="img/17_cell_label_constraints.png" alt="17" style="width: 80%;"/>

Láthatjuk, hogy az `Xcode` ebben az esetben nem hiányol egyéb kényszereket. Ez azért van, mert `Label` méretét meg tudja határozni a benne szereplő szövegtől méretétől függően. A jobb oldali kényszerre sem lenne külön szükségünk, viszont szeretnénk, hogy a szöveg ne lóghasson túl a cellán.

A cellában elhelyezett kép és szöveg beállításához a nézeteket `Outlet`ek segítségével egy `UICollectionViewCell`ből származtatott osztályhoz kell _csatolnunk_.

> Hozzunk létre egy új `Cocoa Touch` osztályt `FoodListCell` néven `UICollectionViewCell` ősosztályból származva!

<img src="img/18_foodlistcell_class_create.png" alt="18" style="width: 60%;"/>

> A `Storyboard`on a cella osztályaként állítsuk be az újonnan létrehozott osztályt! 

> Az `Attributes inspector`ban adjuk meg `Reuse Identifier`nek a **FoodListCell**t!

<!-- -->
> Váltsunk át `Assistant editor` módba.

Ha nem működne az "automatika", akkor a mellette lévő `Add Editor on Right` gombbal hozzunk be új editor nézetet és ott manuálisan nyissuk meg a `FoodListCell.swift` fájlt.

<img src="img/18_1_editor_right.png" alt="19" style="width: 20%;"/>

> Készítsük el a két `Outlet`et!

<img src="img/19_cell_outlets.png" alt="19" style="width: 90%;"/>

```swift
class FoodListCell: UICollectionViewCell {
    @IBOutlet weak var imageView: UIImageView!
    @IBOutlet weak var titleLabel: UILabel!
}
```

Ha nem menne az `Outlet`-ek generálása, akkor hozzuk létre kódban és kössük össze a `UI`-jal!

> Nyissuk meg a korábban létrehozott `FoodListViewController` osztályt, és töröljük ki az összes automatikusan generált metódusokat!

A `Collection View Controller`t a `Table View Controller`hez hasonlóan kell beállítanunk:

> * A _Data Source_ `numberOfItemsInSection` metódusában térjünk vissza a `FoodManager`-ben tárolt ételek számával!
> * A `collectionView(_:cellForItemAt:)` metódusban kérjük el a `Collection View`-tól az `indexPath`-hoz tartozó cellát, és állítsuk be a megfelelő `FoodItem` tulajdonságaival.

```swift
private let reuseIdentifier = "FoodListCell"

class FoodListViewController: UICollectionViewController {
    // MARK: UICollectionViewDataSource

    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return FoodManager.shared.foods.count
    }

    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: reuseIdentifier, for: indexPath) as! FoodListCell
        let foodItem = FoodManager.shared.foods[indexPath.row]
        
        cell.titleLabel.text = foodItem.title
        cell.imageView.image = UIImage(named: foodItem.imageName)
    
        return cell
    }
}
```

> Futtassuk az alkalmazást!

Két problémával is szembesülünk: a cellák méretezése nem megfelelő, valamint a bennük található felirat nehezen olvasható. Oldjuk meg ezeket!

A `Collection View` cellák méretét kódból a `UICollectionViewDelegateFlowLayout` protocollal szabályozhatjuk.

> Valósítsuk meg a fenti protocolt `extension` használatával a `FoodListViewController`-ben, és állítsuk be a cellák méretét úgy, hogy egy sorban kettő jelenlen meg, és köztük a távolság egyenletes legyen!

```swift
extension FoodListViewController: UICollectionViewDelegateFlowLayout {
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, insetForSectionAt section: Int) -> UIEdgeInsets {
        return UIEdgeInsets(top: 8, left: max(view.safeAreaInsets.left, 8), bottom: 0, right: max(view.safeAreaInsets.right, 8))
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat {
        return 8
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        let size = (view.bounds.size.width - 24) / 2
        return CGSize(width: size, height: size)
    }
}
```

A cím láthatóságának javításához _homályosítsuk el_ a mögötte lévő képet. Ezt a megoldást az Apple is előszeretettel alkalmazza rendszerszinten (lásd: Control Center).

> Hogy a constraint hibákat elkerüljük, először töröljük a cella `Label`jén található kényszereket!

<!-- -->
> Az `Object Library`ből tegyünk egy `Visuel Effect Views with Blur and Vibrancy` elemet a cellára!

A `Document Outline`-ban láthatjuk, hogy ezzel 4 nézet is bekerült a cellába:

<img src="img/20_visual_effect_view.png" alt="20" style="width: 50%;"/>

> Fogjuk meg a meglévő `Label`t, és tegyük bele a legbelső `View`-ba! 

<img src="img/20_1_visual_effect_view.png" alt="20" style="width: 50%;"/>

> Vegyünk fel kényszereket a `Label`hez!

<img src="img/21_label_constraints.png" alt="21" style="width: 80%;"/>

> Jelöljük ki a belső `Visual Effect View`-t, és rögzítsük a tartalmazó nézetétől minden oldalon **0** távolságra! Az `Attributes inspector`ban állítsuk át a `Blur Style` tulajdonságot `Dark`ra!

<!-- -->
> Végül a külső `Visual Effect View`-t rögzítsük 3 oldalról a cellához:

<img src="img/22_outer_visual_effect_view_constraints.png" alt="22" style="width: 80%;"/>

> Futtassuk az alkalmazást!

### Részletező nézet

Készítsük el az ételek részletező nézetét!

> Adjunk hozzá egy új `View Controller`t a `Storyboard`hoz!

> Kössünk be egy `Show Segue`-t a `FoodListViewController` cellájától az új `View Controller`re! Nevezzük a `Segue`-t **FoodDetailSegue**-nek!

<img src="img/23_food_detail_segue.png" alt="23" style="width: 50%;"/>

> Helyezzünk el egy `Image View`-t a nézeten! Vegyünk fel kényszereket, amik a pozícióját a képernyő tetejére, képarányát pedig **1:1**-re rögzítik!

<img src="img/24_detail_imageview_constraints.png" alt="24" style="width: 50%;"/>

<img src="img/25_detail_imageview_ratio.png" alt="25" style="width: 50%;"/>

> Tegyünk egy `Label`t a kép alá, rögzítsük a kép alá és a tartalmazó nézet széléhez!

<img src="img/26_detail_label_constraints.png" alt="26" style="width: 50%;"/>

> A `Label` tulajdonságainál növeljük meg a szöveg méretét **22**-re, valamint a sorok számát állítsuk **0**-ra, hogy hosszabb szöveget több sorba tudjon tördelni!

<img src="img/27_detail_label_attributes.png" alt="27" style="width: 50%;"/>

> Hozzunk létre egy új `Cocoa Touch` osztályt `FoodDetailViewController` néven, az ősosztálya legyen a `UIViewController`! Állítsuk be az új nézetvezérlőnk osztályaként! 

<!-- -->
> Az `Assistant editor` segítségével vegyünk fel `Outlet`eket az `Image View`-ra és a `Label`re!

Szükségünk lesz még egy *property*re, ami a megjelenített `FoodItem`et fogja tárolni. A `viewDidLoad()` metódusban, ennek segítségével tudjuk beállítani a kép és a `Label` tartalmát, valamint a nézet címét.

> Vegyük fel a *property*t! Írjuk felül a `viewDidLoad()` metódus!

```swift
class FoodDetailViewController: UIViewController {
    @IBOutlet weak var imageView: UIImageView!
    @IBOutlet weak var detailLabel: UILabel!
    
    var foodItem: FoodItem!
    
    override func viewDidLoad() {
        super.viewDidLoad()

        title = foodItem.title
        detailLabel.text = foodItem.details
        imageView.image = UIImage(named: foodItem.imageName)
    }
}
```

Ahhoz, hogy a `foodItem` *property*nek értéke legyen, a navigáció előtt be kell állítanunk a kiválasztott elemet számára.

> Lépjünk vissza a `FoodListViewController` osztályba, és implementáljuk a `prepare(for:sender:)` metódust!

```swift
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
    guard segue.identifier == "FoodDetailSegue",
        let detailVC = segue.destination as? FoodDetailViewController,
        let cell = sender as? UICollectionViewCell,
        let indexPath = self.collectionView?.indexPath(for: cell) else {
            return
    }
    
    detailVC.foodItem = FoodManager.shared.foods[indexPath.row]
}
```

> Futtassuk az alkalmazást, és gyönyörködjünk a finom ételek látványában! 🍽

Ha elforgatjuk a kijelzőt, nem látszódik teljesen a kép és a hozzá tartozó szöveg sem. Módosítsuk úgy a nézetet, hogy fekvő módban ezek egymás mellett helyezkedjenek el!

> Töröljük ki a korábban felvett kényszereket a nézeten!

<!-- -->
> Jelöljük ki a `Label`t, és válasszuk a menüből az `Editor` / `Embed In` / `View` lehetőséget!

<!-- -->
> Jelöljük ki az `Image View`-t és az így létrehozott `View`-t, majd válasszuk a menüből az `Editor` / `Embed In` / `Stack View`-t!

A `Stack View` sor-, illetve oszlopszinten elrendezett nézetek kezelését egyszerűsíti le. A háttérben létrehozza a szükséges `Auto Layout` kényszereket, a képernyő méretéhez és orientációjához dinamikusan adaptálódik.

> Rögzítsük a `Stack View` két szélét és alját a gyökér nézet megfelelő oldalaihoz, a tetejét pedig a `Safe Area` tetejéhez! Ellenőrizzük a kényszerek megadásánál, hogy azok a megfelelő nézethez legyenek kötve!

<img src="img/29_stackview_constraints.png" alt="29" style="width: 60%;"/>

> A kép arányára ismét vegyünk fel kényszert, a *Multiplier* értéke legyen **1**! 

<!-- -->
> A `Label`t rögzítsük a tartalmazó nézethez fentről és két oldalról `Standard` távolsággal! (NE adjunk meg értéket a mezőben)

Ha ezzel elkészültünk, nagyjából ugyanott tartunk, mint korábban, viszont a fekvő nézet támogatását egyszerűen megvalósíthatjuk.

> Jelöljük ki a `Stack View`-t, az `Attributes inspector`ban az `Axis` melletti `+` gombra kattintva adjunk hozzá egy `Compact Width` - `Compact Height` variációt! Állítsuk az értékét `Horizontal`ra!

<img src="img/30_stackview_axis.png" alt="30" style="width: 80%;"/>

> Futtassuk az alkalmazást és forgassuk el a szimulátort!

### Új FoodItem hozzáadása

Készítsünk egy nézetet, amin új elemet vehetünk fel az ételeink közé.

> Az `Object library`ből húzzunk egy `Bar Button Item`et a `FoodListViewController`re, a `System Item` attribútumát állítsuk `Add`ra!

<!-- -->
> Vegyünk fel egy új `View Controller`t, majd ágyazzuk be egy `Navigation Controller`be! (`Editor` / `Embed In` / `Navigation Controller`)

<!-- -->
> Húzzunk egy **Present Modally** `Segue`-t az új `+` gombról a `Navigation Controller`re!

<img src="img/32_storyboard.png" alt="32"/>

> Az új `View Controller`en állítsuk össze a következő felületet:

<img src="img/33_add_food_screen.png" alt="33" style="width: 50%;"/>

> * Helyezzünk el egy `Image View`-t a nézet tetején, állítsuk be a hattérszínét, valamint a _Content Mode_-ját `Aspect Fill`re, és pipáljuk be a *Clips to Bounds*ot!

> * Alá tegyünk egy `Text Field`et, *Placeholder*nek adjuk meg a **Title** feliratot!

> * A `Text Field` alá vegyünk fel egy `Text View`-t, állítsunk be háttérszínt rajta, tartalomnak pedig adjuk meg a **Description** szöveget!

> * Rögzítsük a nézetek pozícióját kényszerekkel! Az `Image View` képarányára adjunk meg **1**-et!

> * Vegyük fel a két `Bar Button Item`et **Cancel** és **Save** *System Item*mel!

<!-- -->
> Hozzunk létre egy új, `AddFoodViewController` nevű, `UIViewController`ből származó osztályt! Állítsuk be a `View Controller` osztályaként, majd írjuk felül a tartalmát a következő kóddal!

```swift
import UIKit

class AddFoodViewController: UIViewController {
    @IBOutlet weak var imageView: UIImageView!
    @IBOutlet weak var titleTextField: UITextField!
    @IBOutlet weak var descriptionTextView: UITextView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        let tapGestureRecognizer = UITapGestureRecognizer(target: self, action: #selector(handleImageViewTap(_:)))
        imageView.isUserInteractionEnabled = true
        imageView.addGestureRecognizer(tapGestureRecognizer)
        
        descriptionTextView.delegate = self
    }
    
    @IBAction func didEndOnExit(_ sender: UITextField) {
        sender.resignFirstResponder()
    }
    
    @IBAction func textFieldEditingDidBegin(_ sender: UITextField) {
        UIView.animate(withDuration: 0.25, delay: 0, options: .curveEaseInOut, animations: {
            self.view.frame = self.view.frame.offsetBy(dx: 0, dy: -100)
        }, completion: nil)
    }
    
    @IBAction func textFieldEditingDidEnd(_ sender: UITextField) {
        sender.resignFirstResponder()
        
        UIView.animate(withDuration: 0.25, delay: 0, options: .curveEaseInOut, animations: {
            self.view.frame = self.view.frame.offsetBy(dx: 0, dy: 100)
        }, completion: nil)
    }
    
    @objc func handleImageViewTap(_ sender: UITapGestureRecognizer) {
    }
}

extension AddFoodViewController: UITextViewDelegate {
    func textView(_ textView: UITextView, shouldChangeTextIn range: NSRange, replacementText text: String) -> Bool {
        if text == "\n" {
            textView.resignFirstResponder()
            return false
        } else {
            return true
        }
    }
    
    func textViewDidBeginEditing(_ textView: UITextView) {
        UIView.animate(withDuration: 0.25, delay: 0, options: .curveEaseInOut, animations: {
            self.view.frame = self.view.frame.offsetBy(dx: 0, dy: -210)
        }, completion: nil)
    }
    
    func textViewDidEndEditing(_ textView: UITextView) {
        UIView.animate(withDuration: 0.25, delay: 0, options: .curveEaseInOut, animations: {
            self.view.frame = self.view.frame.offsetBy(dx: 0, dy: 210)
        }, completion: nil)
    }
}
```

> Kössük be az `Outlet`eket az _imageView_, _titleTextField_ és _descriptionTextView_ *property*kre!

<!-- -->
> Kössük be a `Text Field` *Editing Did Begin* és *Editing Did End* eseményeit a `textFieldEditingDidBegin(_:)` és a `textFieldEditingDidEnd(_:)` metódusokra, továbbá a `didEndOnExit(_:)` metódusra is!

Amikor az egyelőre üres képre rákattint a felhasználó, meghívódik egy `Tap Gesture Recognizer`t kezelő metódus az `AddFoodViewController`ben (`handeImageViewTap(_:)`). Itt szeretnénk megjeleníteni egy képkiválasztó rendszer `View Controller`t. 

```swift
@objc func handleImageViewTap(_ sender: UITapGestureRecognizer) {
    let pickerController = UIImagePickerController()
    pickerController.delegate = self
    pickerController.sourceType = .photoLibrary
    show(pickerController, sender: nil)
}
```

> Valósítsuk meg egy `extension`ben a `imagePickerController(_:didFinishPickingMediaWithInfo:)` metódust!

```swift
extension AddFoodViewController: UIImagePickerControllerDelegate, UINavigationControllerDelegate {
    func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
        if let selectedImage = info[UIImagePickerController.InfoKey.originalImage] as? UIImage {
            imageView.image = selectedImage
        }
    
        dismiss(animated: true, completion: nil)
    }
}
```

> Próbáljuk ki az alkalmazást!

A modálisan megjelenített `AddFoodViewController` jelenleg nem zárható be. Ehhez a _Cancel_ és _Save_ eseményekre `1-1` **Unwind** `Segue`-t kell bekötnünk. Vegyünk fel két _akció_ metódust abban a `View Controller`ben, amelyikbe _vissza szeretnénk térni_, azaz jelen esetben a `FoodListViewController`ben.

```swift
@IBAction func addFoodViewControllerDidSave(unwindSegue: UIStoryboardSegue) {}

@IBAction func addFoodViewControllerDidCancel(unwindSegue: UIStoryboardSegue) {}
```

> A `Storyboard`on kössük be a *Cancel* és a *Save* gombokat a kis `Exit` jelre és itt válasszuk ki `FoodListViewController` megfelelő metódusait!

<img src="img/34_unwind_segues.png" alt="34" style="width: 70%;"/>

Valós alkalmazásban a mentésnél egy hálózati hívással feltöltenénk az adatokat egy szerverre, most a labor keretében azonban csak mentsük el az új elemet a `FoodManager` segítségével.

> Módosítsuk a `FoodItem` structot úgy, hogy képes legyen kép eltárolására egy Data típusú *property*ben!

```swift
import UIKit

struct FoodItem: Codable {
    
    let title: String
    let imageName: String?
    let details: String
    let imageData: Data?
    
    var image: UIImage? {
        if let data = imageData {
            return UIImage(data: data)!
        }
        if let name = imageName {
            return UIImage(named: name)
        }
        return nil
    }
}
```

> **Save** gombbal való visszatéréssel mentsük el a képet!

```swift
@IBAction func addFoodViewControllerDidSave(unwindSegue: UIStoryboardSegue) {
    guard let addFoodVC = unwindSegue.source as? AddFoodViewController,
        let image = addFoodVC.imageView.image,
        let imageData = image.jpegData(compressionQuality: 1),
        let title = addFoodVC.titleTextField.text,
        let details = addFoodVC.descriptionTextView.text else { return }
    
    let foodItem = FoodItem(title: title, imageName: nil, details: details, imageData: imageData)
    FoodManager.shared.foods.insert(foodItem, at: 0)
}
```

> A `FoodItem` módosítása miatt a képek beállításánál használjuk az _image_ *property*t, ahol a fordító emiatt hibát jelez!

A lista frissítését megtehetnénk automatikusan a nézet betöltésével, de most ehelyett valósítsuk meg a **Pull to refresh** funkciót!

> A `FoodListViewController` `viewDidLoad()` metódusában hozzunk létre egy `UIRefreshControl` példányt, állítsuk be a `target`jét! A `loadData()` metódusban szimuláljunk egy hálózati hívást: 1 másodperc után frissítsük a `Collection View` elemeit!

```swift
override func viewDidLoad() {
    super.viewDidLoad()
            
    collectionView?.refreshControl = UIRefreshControl()
    collectionView?.refreshControl?.addTarget(self, action: #selector(loadData), for: .valueChanged)
}

@objc func loadData() {
    DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
        self.collectionView?.reloadData()
        self.collectionView?.refreshControl?.endRefreshing()
    }
}
```

> Az általunk kiválasztott képek megjelenítéséhez módosítsuk a cellák konfigurálását is a  `FoodListViewController` osztályban.

```swift
override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
    let cell = collectionView.dequeueReusableCell(withReuseIdentifier: reuseIdentifier, for: indexPath) as! FoodListCell
    let foodItem = FoodManager.shared.foods[indexPath.row]

    cell.titleLabel.text = foodItem.title
    cell.imageView.image = foodItem.image

    return cell
}
```

> Teszteljük az alkalmazást!

### Fiók törlése képernyő
Készítsünk egy új nézetet, amin a felhasználó törölheti a fiókját, és ezzel minden adatát. Ezt a képernyőt SwiftUI segítségével készítjük el, és egy ViewController fogja megjeleníteni.

> Első lépésként hozzuk létre a SwiftUI nézetet! Ehhez hozzunk létre egy új file-t (SwiftUI View) `DeleteAccountView.swift` néven. A `body` tartalmát cseréljük le egy `VStack`-re, amibe tegyünk egy `HStack`-et egy figyelmeztető üzenettel:

```swift
VStack {
	HStack {
		Image(systemName: "externaldrive.fill.badge.exclamationmark")
			.foregroundColor(.red)
			.font(.title)
		Text("The next steps guide you to delete your account.")
			.foregroundColor(.red)
	}
}.padding()
```

> Ezt követően pakoljunk a `VStack`-be, a figyelmeztető üzenet alá egy kapcsolót:

```swift
ZStack {
	RoundedRectangle(cornerRadius: 16.0)
		.foregroundColor(.gray.opacity(0.1))
		.frame(height: 60)
	HStack {
		Image(systemName: "iphone.gen3.radiowaves.left.and.right")
			.font(.largeTitle)
			.frame(width: 50)
		Spacer()
		Toggle("Phone advertisement", isOn: $phone)
	}.padding()
}
```

> A kapcsoló állapotát a `phone` változó tartalmazza, vegyük tehát fel:

```@State var phone: Bool = true```

> Helyezzünk el még egy ilyen kapcsolót. A kép `systemName` paramétere legyen "envelope.fill", a szöveg pedig "E-mail advertisement". Továbbá vegyünk fel ezzek a kapcsolóhoz is egy `mail` nevű változót, ami az állapotát tartalmazza!

> A kapcsolók alá helyezzünk el egy tetszőleges, de elég hosszú szöveget ahhoz, hogy ne férjen ki a képernyőre:

```Text("A hosszú szöveget írjuk ide!")```

> Hogy ezt lehessen görgetni, tegyük bele egy `ScrollView`-ba!

Most már csak a nézet aljára kell egy törlés gomb a következő tulajdonságokkal:

- A gomb felirata legyen "Delete account"
- legyen destruktív (`role` paraméter)
- Amennyiben valamelyik kapcsoló be van kapcsolva, a gombot ne lehessen megnyomni (`.disabled` modifier)
- Ha a felhasználó megnyomta, dobjon egy alertet, "Account deleted" felirattal! Legyen egy OK gomb, amivel el lehet tűntetni az alertet!
- A gomb és a ScrollView közé tegyünk be egy `Spacer`-t!

Ha mindent jól csináltunk, a nézetünk így néz ki:

<img src="img/36_delete_account_view.png" alt="34" style="width: 50%;"/>

Az alert pedig:

<img src="img/37_account_deleted.png" alt="34" style="width: 50%;"/>


Most pedig készítsük el a ViewController-t ami megjeleníti az elkészült SwiftUI nézetünket. 

> Ehhez először helyezzünk el a `LoginViewController`-be egy új gombot, a login gomb alá, és adjuk hozzá a megfelelő kényszereket!

<img src="img/35_delete_account_button.png" alt="34" style="width: 30%;"/>


> Adjunk egy új UIViewController-t a StoryBoard-ba, majd kössük be a most létrehozott `Delete account...` gombra (show segue). Title-ként adjunk meg `Account Deletion`-t. A neki megfelelő **osztályt is hozzuk létre** `DeleteAccountViewController` néven, és állítsuk be az Identity inspector-ban rá a class property-t.

<img src="img/38_account_deletion_storyboard.png" alt="34" style="width: 100%;"/>

> Ebben az újonnan létrehozott view controllerben szeretnénk megjeleníteni az elkészített SwiftUI nézetünket. Ehhez egy `UIHostingController`-re lesz szükségünk, melynek gyökér nézete a SwiftUI nézet:

```swift
let hostingController = UIHostingController(rootView: DeleteAccountView())
```

> Ezt követően hozzá kell adni a nézet hierarchiához a `hostingController`-t:

```swift
addChild(hostingController)
view.addSubview(hostingController.view)
```

> Végül a megfelelő constraint-eket is be kell állítani. Ezt most kódból tesszük meg, ilyenkor fontos a következő property átállítása, különben nem érvényesülnek a constraintek amiket megadunk a nézetnek:

```hostingController.view.translatesAutoresizingMaskIntoConstraints = false```

A feladat tehát a `hostingController` minden oldalát a `view` oldalaihoz rögzíteni. Például a tetejét rögzítő constraint ilyen alakot vesz fel:

```swift
hostingController.view.topAnchor.constraint(equalTo: view.topAnchor).isActive = true
```

> Vegyük fel a maradék 3 constraint-et is kódból, majd futtassuk az alkalmazást, és ellenőrizzük.


Ha mindent helyesen csináltunk, a SwiftUI nézetünk szépen megjelenik:

<img src="img/39_final_account_deletion.png" alt="34" style="width: 50%;"/>
