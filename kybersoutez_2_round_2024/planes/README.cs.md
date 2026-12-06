# ✈️ Planes Mk. I & Mk. II

<div align="center">

**[🇬🇧 English](README.md) · 🇨🇿 Čeština**

</div>

## Kybersoutěž – 2. kolo 2024

*Kybersoutěž je česká národní soutěž v kybernetické bezpečnosti určená studentům základních, středních i vysokých škol ve věku 9–24 let. Je pořádána ve formátu CTF a jejím cílem je rozvíjet digitální dovednosti, vyhledávat talenty a zvyšovat povědomí o kybernetických hrozbách mezi mladou generací v České republice.*

### Přehled

Úlohy **Planes Mk. I a Planes Mk. II** byly zaměřeny na programování a hledání nejkratších cest v hexagonální mřížce.

Cílem bylo dopravit jednotlivá letadla na jejich cílová letiště. Každé letadlo mělo definovanou počáteční pozici, směr letu, cílové letiště a omezené množství paliva. Na mapě se zároveň nacházely zakázané oblasti (*no-fly zones*), kterými letadla nemohla proletět.

![web gui](hexplanes.jpeg)

Řešení spočívalo v automatizovaném hledání bezpečných tras pomocí **Dijkstrova algoritmu** a knihovny Pythonu `geks`, která umožňuje pracovat s hexagonálními mapami.

Soutěžní úloha měla dvě části:
- **Planes Mk. I:** řešení pro zmenšenou mapu.
- **Planes Mk. II:** řešení pro celou mapu.

Za úspěšné vyřešení každé části bylo možné získat samostatnou vlajku (*flag*).

### Použité technologie

- **Python 3** – implementace řešení.
- **geks** – práce s hexagonální mřížkou a hledání nejkratších cest.
- **JSON** – komunikace se serverem a zpracování vstupních dat.
- **TCP sockets** – komunikace se vzdáleným soutěžním serverem.
- **Dijkstra's algorithm** – hledání nejkratších cest.

---

## Planes Mk. I

### 1. Analýza zadání

Po připojení k serveru bylo potřeba přijmout vstupní data ve formátu JSON. Ta obsahovala několik důležitých informací:

- `planes` – seznam letadel včetně jejich souřadnic, počátečního směru, cílového letiště a množství paliva.
- `airports` – seznam letišť definovaných souřadnicemi.
- `no_fly_zones` – souřadnice zakázaných oblastí.
- `id` – identifikátor aktuální hry.

Mapa byla tvořena hexagonální mřížkou, ve které se letadla mohla pohybovat v šesti směrech:

`NW`, `NE`, `E`, `SE`, `SW`, `W`.

Hlavním problémem tedy nebylo pouze najít cestu mezi dvěma body, ale správně reprezentovat hexagonální mapu a zohlednit zakázané oblasti.

### 2. Reprezentace mapy

Největší výzvou pro mě byla práce s hexagonální mřížkou. V té době jsem měl nejvíce zkušeností s Pythonem, proto jsem se rozhodl řešení implementovat právě v něm.

Místo vytváření vlastní implementace hexagonální mapy jsem hledal existující knihovnu, která by mi práci usnadnila. Nakonec jsem narazil na knihovnu **`geks`**.

Ta umožňuje vytvořit hexagonální mapu a pracovat s jednotlivými políčky prostřednictvím jejich souřadnic. Navíc obsahuje implementaci Dijkstrova algoritmu.

Mapu jsem inicializoval následovně:

```python
import geks

default_values = {
    "price": 1,
    "blocked": False
}

hm = geks.RoundHexmap(default_values, 40)
```

Každé políčko mělo dvě základní vlastnosti:

- `price` – cenu průchodu daným políčkem.
- `blocked` – informaci, zda je políčko neprůchozí.

Zakázané oblasti jsem následně načetl z JSON dat a označil jako neprůchozí:

```python
for zone in no_fly_zones:
    pos = (zone["x"], zone["y"])
    hm[pos]["blocked"] = True
```

Stejným způsobem jsem do mapy zanesl také letiště. Ta byla při hledání cesty označena jako blokovaná, s výjimkou cílového letiště konkrétního letadla.

### 3. Hledání nejkratší cesty

Pro každé letadlo jsem nejprve získal jeho počáteční pozici a cílové letiště.

Protože knihovna `geks` obsahuje vlastní implementaci Dijkstrova algoritmu, nemusel jsem vytvářet vlastní algoritmus pro procházení hexagonální mřížky.

Použil jsem následující volání:

```python
path, nstep = geks.dijkstra_path(
    hm,
    start,
    target,
    distance=100,
    block_func=lambda y, x: hm[x]["blocked"],
    cost_func=lambda y, x: hm[x]["price"]
)
```

Důležité jsou především dva parametry:

- `block_func` určuje, která políčka jsou neprůchozí.
- `cost_func` určuje cenu průchodu jednotlivými políčky.

Protože všechna průchozí políčka měla stejnou cenu (`price = 1`), algoritmus hledal cestu s nejmenším počtem kroků.

Pro každé letadlo se tak vypočítala samostatná trasa z jeho počáteční pozice do cílového letiště.

### 4. Převod trasy na příkazy

Výsledkem hledání cesty byl seznam navštívených hexagonálních políček. Server však očekával příkazy definující jednotlivé směry pohybu.

Proto jsem vytvořil pomocnou funkci `steps_to_directions()`, která porovnávala souřadnice dvou po sobě jdoucích políček a podle jejich rozdílu určila směr pohybu.

Například:
- Změna souřadnice `x` směrem nahoru při zachování `y` znamenala pohyb na východ (`E`).
- Změna souřadnice `x` směrem dolů při zachování `y` znamenala pohyb na západ (`W`).
- Kombinace změn souřadnic určovala zbývající čtyři směry.

Tím se seznam souřadnic převedl na posloupnost pohybových příkazů, které bylo možné odeslat serveru.

### 5. Odeslání řešení

Po vypočítání tras všech letadel bylo potřeba připravit příkazy pro server.

Řešení bylo serializováno do JSON formátu a odesíláno prostřednictvím TCP socketu:

```python
message = json.dumps({
    "type": "Command",
    "command": command
})

sock.send(bytes(message + "\n", encoding="utf-8"))
```

Server následně jednotlivé příkazy zpracoval a vrátil odpověď.

Po úspěšném dokončení úlohy server poskytl soutěžní vlajku.

---

## Planes Mk. II

Druhá část úlohy představovala stejný základní problém, tentokrát však na celé mapě.

Namísto ručního hledání tras bylo možné využít stejný princip automatizovaného řešení: načíst data ze serveru, sestavit mapu, označit neprůchozí oblasti, vypočítat trasy pomocí Dijkstrova algoritmu a odeslat příkazy zpět serveru.

Hlavní výhodou tohoto přístupu bylo, že nebylo nutné vytvářet nové řešení pro větší mapu. Algoritmus pracoval se souřadnicemi a vlastnostmi jednotlivých políček, takže jej bylo možné použít i pro rozsáhlejší mapu.

Úspěšným odesláním řešení bylo možné získat druhou vlajku.

---

### Závěr

Úlohy Planes Mk. I a Mk. II pro mě byly zajímavou ukázkou toho, jak lze programováním automatizovat problém, který by jinak vyžadoval poměrně náročné ruční plánování.

Největší výzvou pro mě byla reprezentace hexagonální mapy a pochopení toho, jak nad ní efektivně hledat cestu. Místo implementace vlastního algoritmu jsem dokázal najít vhodnou knihovnu, která již potřebné funkce nabízela.

Řešení mi ukázalo praktické využití grafových algoritmů, práci s JSON daty a komunikaci se vzdáleným serverem prostřednictvím TCP socketů.

---

### Řešení

```python
import geks
# from geks.front import FrontMPL
import json
import socket

default_values = {"price": 1, "blocked": False}
hm = geks.RoundHexmap(default_values, 40)

# Prepare graphical front end
layout = geks.Layout(flat=False)
# mpl = FrontMPL(layout)

HOST = '185.XXX.XXX.XX'
PORT = 9001

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect((HOST, PORT))

# data = '{"type": "Start", "id": "825140ec-6c46-439a-a9d4-1e4f5544fc35", "planes": [{"direction": "W", "x": 5, "y": -5, "target": 9, "fuel": 24}, {"direction": "SW", "x": -15, "y": 26, "target": 9, "fuel": 34}, {"direction": "E", "x": -2, "y": 17, "target": 5, "fuel": 42}, {"direction": "NW", "x": 8, "y": -9, "target": 7, "fuel": 49}, {"direction": "E", "x": 19, "y": -3, "target": 5, "fuel": 57}, {"direction": "W", "x": -29, "y": 12, "target": 8, "fuel": 54}, {"direction": "NW", "x": -4, "y": 26, "target": 7, "fuel": 9}, {"direction": "NE", "x": -1, "y": 26, "target": 5, "fuel": 57}, {"direction": "E", "x": -27, "y": 18, "target": 1, "fuel": 36}, {"direction": "SW", "x": 23, "y": -18, "target": 6, "fuel": 75}, {"direction": "E", "x": 5, "y": -18, "target": 4, "fuel": 55}, {"direction": "SW", "x": -6, "y": -3, "target": 4, "fuel": 34}, {"direction": "SW", "x": -14, "y": -13, "target": 6, "fuel": 34}, {"direction": "NW", "x": 14, "y": 12, "target": 2, "fuel": 70}, {"direction": "W", "x": -11, "y": 25, "target": 0, "fuel": 58}, {"direction": "SW", "x": 2, "y": -8, "target": 3, "fuel": 24}, {"direction": "SE", "x": -6, "y": 27, "target": 0, "fuel": 54}, {"direction": "SW", "x": 3, "y": -25, "target": 1, "fuel": 64}, {"direction": "NW", "x": -20, "y": 22, "target": 3, "fuel": 57}, {"direction": "SW", "x": -18, "y": 19, "target": 7, "fuel": 24}, {"direction": "SW", "x": -3, "y": -17, "target": 2, "fuel": 10}, {"direction": "SE", "x": -17, "y": 24, "target": 4, "fuel": 15}, {"direction": "NE", "x": -7, "y": 22, "target": 3, "fuel": 55}, {"direction": "NE", "x": 24, "y": -21, "target": 1, "fuel": 61}, {"direction": "W", "x": 15, "y": -15, "target": 5, "fuel": 52}, {"direction": "SW", "x": 8, "y": 19, "target": 7, "fuel": 21}, {"direction": "NE", "x": -5, "y": -24, "target": 7, "fuel": 76}, {"direction": "NE", "x": 1, "y": 25, "target": 5, "fuel": 58}, {"direction": "SW", "x": 0, "y": 27, "target": 8, "fuel": 84}, {"direction": "SE", "x": 3, "y": -11, "target": 0, "fuel": 7}], "airports": [{"x": 0, "y": -9}, {"x": -4, "y": 11}, {"x": 4, "y": -23}, {"x": 14, "y": -9}, {"x": -7, "y": 16}, {"x": -17, "y": 5}, {"x": -23, "y": 9}, {"x": -6, "y": 22}, {"x": -11, "y": -17}, {"x": 7, "y": 8}], "no_fly_zones": [{"x": -30, "y": 5}, {"x": -30, "y": 8}, {"x": -30, "y": 26}, {"x": -30, "y": 27}, {"x": -29, "y": -1}, {"x": -29, "y": 1}, {"x": -29, "y": 4}, {"x": -29, "y": 5}, {"x": -29, "y": 8}, {"x": -29, "y": 9}, {"x": -29, "y": 16}, {"x": -29, "y": 17}, {"x": -29, "y": 18}, {"x": -29, "y": 22}, {"x": -28, "y": -2}, {"x": -28, "y": -1}, {"x": -28, "y": 0}, {"x": -28, "y": 1}, {"x": -28, "y": 2}, {"x": -28, "y": 9}, {"x": -28, "y": 10}, {"x": -28, "y": 22}, {"x": -28, "y": 27}, {"x": -27, "y": 27}, {"x": -25, "y": 5}, {"x": -25, "y": 14}, {"x": -25, "y": 15}, {"x": -25, "y": 20}, {"x": -24, "y": -4}, {"x": -24, "y": 5}, {"x": -24, "y": 6}, {"x": -24, "y": 14}, {"x": -24, "y": 15}, {"x": -24, "y": 20}, {"x": -23, "y": -5}, {"x": -23, "y": -4}, {"x": -23, "y": -3}, {"x": -23, "y": -2}, {"x": -23, "y": 1}, {"x": -23, "y": 2}, {"x": -23, "y": 4}, {"x": -23, "y": 5}, {"x": -23, "y": 20}, {"x": -23, "y": 21}, {"x": -22, "y": -4}, {"x": -22, "y": -3}, {"x": -22, "y": -2}, {"x": -22, "y": -1}, {"x": -22, "y": 0}, {"x": -22, "y": 2}, {"x": -22, "y": 3}, {"x": -22, "y": 4}, {"x": -22, "y": 19}, {"x": -22, "y": 20}, {"x": -21, "y": -4}, {"x": -20, "y": -9}, {"x": -20, "y": -5}, {"x": -20, "y": -4}, {"x": -20, "y": 7}, {"x": -20, "y": 16}, {"x": -20, "y": 17}, {"x": -20, "y": 21}, {"x": -20, "y": 23}, {"x": -20, "y": 24}, {"x": -20, "y": 25}, {"x": -20, "y": 26}, {"x": -19, "y": -9}, {"x": -19, "y": -8}, {"x": -19, "y": -7}, {"x": -19, "y": -6}, {"x": -19, "y": -5}, {"x": -19, "y": 6}, {"x": -19, "y": 7}, {"x": -19, "y": 15}, {"x": -19, "y": 16}, {"x": -19, "y": 17}, {"x": -19, "y": 23}, {"x": -19, "y": 24}, {"x": -19, "y": 25}, {"x": -19, "y": 26}, {"x": -19, "y": 29}, {"x": -19, "y": 30}, {"x": -18, "y": -1}, {"x": -18, "y": 23}, {"x": -18, "y": 29}, {"x": -18, "y": 30}, {"x": -17, "y": 2}, {"x": -17, "y": 3}, {"x": -17, "y": 30}, {"x": -16, "y": 1}, {"x": -16, "y": 2}, {"x": -16, "y": 3}, {"x": -16, "y": 30}, {"x": -15, "y": 2}, {"x": -15, "y": 21}, {"x": -15, "y": 29}, {"x": -15, "y": 30}, {"x": -14, "y": -12}, {"x": -14, "y": -8}, {"x": -14, "y": 6}, {"x": -14, "y": 28}, {"x": -14, "y": 29}, {"x": -14, "y": 30}, {"x": -13, "y": -12}, {"x": -13, "y": -11}, {"x": -13, "y": -10}, {"x": -13, "y": -9}, {"x": -13, "y": -8}, {"x": -13, "y": 5}, {"x": -13, "y": 6}, {"x": -13, "y": 7}, {"x": -13, "y": 17}, {"x": -13, "y": 18}, {"x": -13, "y": 28}, {"x": -13, "y": 29}, {"x": -13, "y": 30}, {"x": -12, "y": 17}, {"x": -12, "y": 18}, {"x": -12, "y": 23}, {"x": -12, "y": 29}, {"x": -12, "y": 30}, {"x": -11, "y": -16}, {"x": -11, "y": -15}, {"x": -11, "y": -2}, {"x": -11, "y": -1}, {"x": -11, "y": 10}, {"x": -11, "y": 11}, {"x": -10, "y": -15}, {"x": -10, "y": -14}, {"x": -10, "y": -1}, {"x": -10, "y": 10}, {"x": -10, "y": 11}, {"x": -9, "y": -14}, {"x": -9, "y": -11}, {"x": -9, "y": -10}, {"x": -9, "y": -1}, {"x": -9, "y": 11}, {"x": -9, "y": 20}, {"x": -9, "y": 21}, {"x": -9, "y": 26}, {"x": -9, "y": 27}, {"x": -8, "y": -10}, {"x": -8, "y": -9}, {"x": -8, "y": -2}, {"x": -8, "y": -1}, {"x": -8, "y": 0}, {"x": -8, "y": 11}, {"x": -8, "y": 20}, {"x": -7, "y": -23}, {"x": -7, "y": -11}, {"x": -7, "y": -10}, {"x": -7, "y": -9}, {"x": -7, "y": -2}, {"x": -7, "y": -1}, {"x": -7, "y": 0}, {"x": -7, "y": 3}, {"x": -7, "y": 4}, {"x": -7, "y": 5}, {"x": -7, "y": 18}, {"x": -7, "y": 19}, {"x": -7, "y": 20}, {"x": -6, "y": -22}, {"x": -6, "y": -16}, {"x": -6, "y": -10}, {"x": -6, "y": -1}, {"x": -6, "y": 0}, {"x": -6, "y": 4}, {"x": -6, "y": 5}, {"x": -5, "y": -22}, {"x": -5, "y": -17}, {"x": -5, "y": -16}, {"x": -5, "y": 5}, {"x": -5, "y": 24}, {"x": -5, "y": 27}, {"x": -4, "y": 6}, {"x": -4, "y": 27}, {"x": -4, "y": 28}, {"x": -4, "y": 29}, {"x": -3, "y": -25}, {"x": -3, "y": -13}, {"x": -3, "y": -4}, {"x": -3, "y": 11}, {"x": -3, "y": 29}, {"x": -3, "y": 30}, {"x": -2, "y": -25}, {"x": -2, "y": -14}, {"x": -2, "y": -13}, {"x": -2, "y": -4}, {"x": -2, "y": 0}, {"x": -2, "y": 11}, {"x": -2, "y": 30}, {"x": -1, "y": -21}, {"x": -1, "y": -17}, {"x": -1, "y": -16}, {"x": -1, "y": -15}, {"x": -1, "y": -14}, {"x": -1, "y": -13}, {"x": -1, "y": 10}, {"x": -1, "y": 11}, {"x": -1, "y": 23}, {"x": -1, "y": 24}, {"x": -1, "y": 25}, {"x": 0, "y": -17}, {"x": 0, "y": -16}, {"x": 0, "y": 5}, {"x": 0, "y": 23}, {"x": 0, "y": 24}, {"x": 1, "y": -29}, {"x": 1, "y": -26}, {"x": 1, "y": -25}, {"x": 1, "y": -16}, {"x": 1, "y": -10}, {"x": 1, "y": -9}, {"x": 1, "y": -5}, {"x": 1, "y": 1}, {"x": 1, "y": 2}, {"x": 1, "y": 5}, {"x": 1, "y": 6}, {"x": 1, "y": 13}, {"x": 1, "y": 14}, {"x": 2, "y": -30}, {"x": 2, "y": -29}, {"x": 2, "y": -26}, {"x": 2, "y": -25}, {"x": 2, "y": -24}, {"x": 2, "y": -5}, {"x": 2, "y": -4}, {"x": 2, "y": -3}, {"x": 2, "y": -2}, {"x": 2, "y": -1}, {"x": 2, "y": 1}, {"x": 2, "y": 2}, {"x": 2, "y": 6}, {"x": 2, "y": 7}, {"x": 2, "y": 13}, {"x": 2, "y": 14}, {"x": 2, "y": 19}, {"x": 3, "y": -19}, {"x": 3, "y": -4}, {"x": 3, "y": -3}, {"x": 3, "y": 24}, {"x": 4, "y": -26}, {"x": 4, "y": -20}, {"x": 4, "y": -19}, {"x": 4, "y": -8}, {"x": 5, "y": -26}, {"x": 5, "y": -15}, {"x": 5, "y": -14}, {"x": 5, "y": 11}, {"x": 5, "y": 12}, {"x": 5, "y": 16}, {"x": 6, "y": -26}, {"x": 6, "y": -14}, {"x": 6, "y": -13}, {"x": 6, "y": 2}, {"x": 6, "y": 11}, {"x": 6, "y": 12}, {"x": 6, "y": 17}, {"x": 7, "y": -26}, {"x": 7, "y": -22}, {"x": 7, "y": -13}, {"x": 7, "y": -8}, {"x": 7, "y": -7}, {"x": 7, "y": -2}, {"x": 7, "y": 1}, {"x": 7, "y": 2}, {"x": 7, "y": 11}, {"x": 7, "y": 17}, {"x": 7, "y": 18}, {"x": 8, "y": -30}, {"x": 8, "y": -26}, {"x": 8, "y": -23}, {"x": 8, "y": -22}, {"x": 8, "y": -21}, {"x": 8, "y": -20}, {"x": 8, "y": -7}, {"x": 8, "y": -6}, {"x": 8, "y": -5}, {"x": 8, "y": -3}, {"x": 8, "y": -2}, {"x": 8, "y": -1}, {"x": 8, "y": 0}, {"x": 8, "y": 1}, {"x": 8, "y": 2}, {"x": 8, "y": 16}, {"x": 8, "y": 17}, {"x": 8, "y": 18}, {"x": 9, "y": -23}, {"x": 9, "y": -20}, {"x": 9, "y": -7}, {"x": 9, "y": -6}, {"x": 9, "y": 0}, {"x": 9, "y": 17}, {"x": 10, "y": -8}, {"x": 10, "y": -7}, {"x": 11, "y": -18}, {"x": 11, "y": -12}, {"x": 11, "y": -11}, {"x": 11, "y": -9}, {"x": 11, "y": -8}, {"x": 11, "y": -7}, {"x": 11, "y": 3}, {"x": 11, "y": 4}, {"x": 11, "y": 5}, {"x": 11, "y": 12}, {"x": 11, "y": 13}, {"x": 11, "y": 14}, {"x": 12, "y": -29}, {"x": 12, "y": -28}, {"x": 12, "y": -11}, {"x": 12, "y": -10}, {"x": 12, "y": -5}, {"x": 12, "y": 3}, {"x": 12, "y": 13}, {"x": 12, "y": 14}, {"x": 13, "y": -29}, {"x": 13, "y": -28}, {"x": 13, "y": -1}, {"x": 14, "y": -24}, {"x": 14, "y": -23}, {"x": 14, "y": -22}, {"x": 14, "y": -20}, {"x": 14, "y": -19}, {"x": 14, "y": -2}, {"x": 14, "y": -1}, {"x": 14, "y": 0}, {"x": 15, "y": -23}, {"x": 15, "y": -20}, {"x": 15, "y": -19}, {"x": 15, "y": -2}, {"x": 15, "y": -1}, {"x": 16, "y": -1}, {"x": 17, "y": -15}, {"x": 17, "y": -14}, {"x": 17, "y": -13}, {"x": 17, "y": -12}, {"x": 17, "y": -11}, {"x": 17, "y": 2}, {"x": 17, "y": 3}, {"x": 17, "y": 4}, {"x": 18, "y": -20}, {"x": 18, "y": -15}, {"x": 18, "y": -14}, {"x": 18, "y": -13}, {"x": 18, "y": -12}, {"x": 18, "y": 2}, {"x": 18, "y": 3}, {"x": 19, "y": -26}, {"x": 19, "y": -25}, {"x": 19, "y": -19}, {"x": 20, "y": -30}, {"x": 20, "y": -26}, {"x": 20, "y": -25}, {"x": 20, "y": -18}, {"x": 20, "y": -17}, {"x": 20, "y": -5}, {"x": 20, "y": -4}, {"x": 20, "y": 7}, {"x": 20, "y": 8}, {"x": 21, "y": -30}, {"x": 21, "y": -17}, {"x": 21, "y": -4}, {"x": 21, "y": 8}, {"x": 22, "y": -14}, {"x": 22, "y": -13}, {"x": 22, "y": -4}, {"x": 22, "y": 8}, {"x": 23, "y": -27}, {"x": 23, "y": -14}, {"x": 23, "y": -13}, {"x": 23, "y": -12}, {"x": 23, "y": -5}, {"x": 23, "y": -4}, {"x": 23, "y": -3}, {"x": 23, "y": 0}, {"x": 23, "y": 1}, {"x": 24, "y": -26}, {"x": 24, "y": -14}, {"x": 24, "y": -13}, {"x": 24, "y": -12}, {"x": 24, "y": -4}, {"x": 24, "y": -3}, {"x": 24, "y": 1}, {"x": 24, "y": 2}, {"x": 25, "y": -25}, {"x": 25, "y": -20}, {"x": 25, "y": -19}, {"x": 25, "y": -13}, {"x": 25, "y": -4}, {"x": 25, "y": 2}, {"x": 26, "y": -20}, {"x": 26, "y": -19}, {"x": 26, "y": 3}, {"x": 27, "y": 3}, {"x": 28, "y": -28}, {"x": 28, "y": -17}, {"x": 28, "y": -16}, {"x": 28, "y": -7}, {"x": 29, "y": -17}, {"x": 29, "y": -16}, {"x": 29, "y": -7}, {"x": 30, "y": -20}, {"x": 30, "y": -19}, {"x": 13, "y": -31}, {"x": 24, "y": -31}, {"x": -30, "y": -1}, {"x": 27, "y": 4}, {"x": 28, "y": 3}, {"x": -12, "y": 31}, {"x": 31, "y": -26}, {"x": 31, "y": -17}, {"x": -26, "y": -5}, {"x": -31, "y": 8}, {"x": 31, "y": -8}, {"x": 26, "y": 5}, {"x": -31, "y": 17}, {"x": -31, "y": 26}, {"x": 1, "y": -31}, {"x": -14, "y": 31}, {"x": -28, "y": -3}, {"x": -27, "y": -4}, {"x": -24, "y": 31}, {"x": 17, "y": 14}, {"x": 31, "y": -24}, {"x": 3, "y": -31}, {"x": -31, "y": 1}, {"x": 14, "y": -31}, {"x": 31, "y": -15}, {"x": -13, "y": -18}, {"x": 31, "y": -6}, {"x": -31, "y": 10}, {"x": -5, "y": -26}, {"x": -31, "y": 19}, {"x": 15, "y": 16}, {"x": -22, "y": 31}, {"x": 16, "y": 15}, {"x": -31, "y": 28}, {"x": 16, "y": -31}, {"x": -7, "y": 31}, {"x": -18, "y": 31}, {"x": -7, "y": -24}, {"x": 20, "y": -31}, {"x": 31, "y": -31}, {"x": 14, "y": 17}, {"x": 31, "y": -22}, {"x": -31, "y": 3}, {"x": 31, "y": -13}, {"x": -5, "y": 31}, {"x": -31, "y": 12}, {"x": -31, "y": 21}, {"x": -25, "y": -6}, {"x": 31, "y": -29}, {"x": -17, "y": -14}, {"x": 31, "y": -20}, {"x": 3, "y": 28}, {"x": 4, "y": 27}, {"x": -31, "y": 5}, {"x": -31, "y": 14}, {"x": -28, "y": 31}, {"x": -19, "y": -12}, {"x": 10, "y": -31}, {"x": 1, "y": 30}, {"x": 2, "y": 29}, {"x": -15, "y": 31}, {"x": -26, "y": 31}, {"x": -20, "y": -11}, {"x": 31, "y": -27}, {"x": -4, "y": -27}, {"x": 12, "y": -31}, {"x": 23, "y": -31}, {"x": -1, "y": -30}, {"x": -11, "y": 31}, {"x": -31, "y": 7}, {"x": 24, "y": 7}, {"x": 25, "y": 6}, {"x": -31, "y": 16}, {"x": 27, "y": -31}, {"x": -6, "y": -25}, {"x": 25, "y": -31}, {"x": -29, "y": -2}, {"x": -9, "y": 31}, {"x": 22, "y": 9}, {"x": 23, "y": 8}, {"x": 29, "y": -31}, {"x": 31, "y": -25}, {"x": -31, "y": 0}, {"x": -31, "y": 9}, {"x": 13, "y": 18}, {"x": 31, "y": -4}, {"x": 2, "y": -31}, {"x": -9, "y": -22}, {"x": -31, "y": 30}, {"x": -8, "y": -23}, {"x": 6, "y": -31}, {"x": 12, "y": 19}, {"x": -31, "y": 2}, {"x": 4, "y": -31}, {"x": -18, "y": -13}, {"x": -11, "y": -20}, {"x": -19, "y": 31}, {"x": -10, "y": -21}, {"x": -30, "y": 31}, {"x": 10, "y": 21}, {"x": 8, "y": -31}, {"x": 31, "y": -11}, {"x": 11, "y": 20}, {"x": 19, "y": -31}, {"x": 31, "y": -1}, {"x": 31, "y": -2}, {"x": 30, "y": -31}, {"x": -31, "y": 23}, {"x": -17, "y": 31}, {"x": 21, "y": -31}, {"x": -2, "y": 31}, {"x": -1, "y": 31}, {"x": -13, "y": 31}, {"x": 31, "y": -18}, {"x": -21, "y": -10}, {"x": 31, "y": -9}, {"x": 31, "y": 0}, {"x": 0, "y": 31}, {"x": -31, "y": 25}, {"x": -23, "y": -8}, {"x": -22, "y": -9}, {"x": 30, "y": 1}, {"x": 31, "y": -16}, {"x": -27, "y": 31}, {"x": -24, "y": -7}, {"x": 31, "y": -7}, {"x": 11, "y": -31}, {"x": 0, "y": -31}, {"x": -31, "y": 18}, {"x": -23, "y": 31}, {"x": 20, "y": 11}, {"x": -31, "y": 27}, {"x": 21, "y": 10}, {"x": 15, "y": -31}, {"x": 26, "y": -31}, {"x": -2, "y": -29}, {"x": -10, "y": 31}, {"x": -21, "y": 31}, {"x": 19, "y": 12}, {"x": 31, "y": -23}, {"x": 31, "y": -14}, {"x": 17, "y": -31}, {"x": 28, "y": -31}, {"x": -6, "y": 31}, {"x": 31, "y": -5}, {"x": -31, "y": 11}, {"x": -3, "y": -28}, {"x": -31, "y": 20}, {"x": -8, "y": 31}, {"x": 18, "y": 13}, {"x": -31, "y": 29}, {"x": -4, "y": 31}, {"x": 31, "y": -30}, {"x": -12, "y": -19}, {"x": 31, "y": -21}, {"x": 8, "y": 23}, {"x": -31, "y": 4}, {"x": 5, "y": -31}, {"x": 9, "y": 22}, {"x": 31, "y": -12}, {"x": 31, "y": -3}, {"x": -31, "y": 13}, {"x": -31, "y": 22}, {"x": -14, "y": -17}, {"x": -20, "y": 31}, {"x": -31, "y": 31}, {"x": 6, "y": 25}, {"x": 7, "y": 24}, {"x": 7, "y": -31}, {"x": 18, "y": -31}, {"x": -16, "y": 31}, {"x": -16, "y": -15}, {"x": 22, "y": -31}, {"x": -15, "y": -16}, {"x": 31, "y": -28}, {"x": -25, "y": 31}, {"x": 31, "y": -19}, {"x": -29, "y": 31}, {"x": 5, "y": 26}, {"x": -31, "y": 6}, {"x": 31, "y": -10}, {"x": 9, "y": -31}, {"x": 29, "y": 2}, {"x": -31, "y": 15}, {"x": -3, "y": 31}, {"x": -31, "y": 24}], "restrictions": {"turn_radius": false, "plane_collisions": false, "time_limit": 60.0}}'

    

def recvall(sock):
    data = b''
    while True:
        data_chunk = sock.recv(15000)
        data+=data_chunk
        if len(data) > 13000:
            break
    return data.decode("utf-8")

data = recvall(sock)

# parse JSON data
parsed_data = json.loads(data)

no_fly_zones = parsed_data["no_fly_zones"]
planes = parsed_data["planes"]
airports = parsed_data["airports"]
game_id = parsed_data["id"]

print("ID:", game_id)
print("TOTAL PLANES:", len(planes))


blocked = []
for no_fly_zone in no_fly_zones:
    no_fly = (no_fly_zone["x"], no_fly_zone["y"])
    blocked.append(no_fly)

for bl in blocked:
    hm[bl]["blocked"] = True

# for he, value in hm.items():
#     mpl.plot_hex(
#         he,
#         fill=value["blocked"] or value["price"] > 1,
#         fillcolor="grey" if value["blocked"] else "lightgreen",
#         edgecolor="lightgrey",
#     )


def steps_to_directions(steps):
    
    command = []
    for idx in range(len(steps) - 1):
        
        # NW, NE, E, SE, SW, W
        if (steps[idx + 1].pos[0] > steps[idx].pos[0] and
            steps[idx + 1].pos[1] == steps[idx].pos[1]):
            command.append("E")
            
        if (steps[idx + 1].pos[0] < steps[idx].pos[0] and
            steps[idx + 1].pos[1] == steps[idx].pos[1]):
            command.append("W")
        
        if (steps[idx + 1].pos[0] < steps[idx].pos[0] and
            steps[idx + 1].pos[1] > steps[idx].pos[1]):
            command.append("NW")
        
        if (steps[idx + 1].pos[0] > steps[idx].pos[0] and
            steps[idx + 1].pos[1] < steps[idx].pos[1]):
            command.append("SE")
        
        if (steps[idx + 1].pos[0] == steps[idx].pos[0] and
            steps[idx + 1].pos[1] < steps[idx].pos[1]):
            command.append("SW")
        
        if (steps[idx + 1].pos[0] == steps[idx].pos[0] and
            steps[idx + 1].pos[1] > steps[idx].pos[1]):
            command.append("NE")
    
    return command

def direction_block(direction, start_pos):
    x,y = start_pos
    
    blocked_pos = []
    
    # E => E, SE, NE
    if direction == "E":
        blocked_pos.extend([(x-1, y+1), (x-1, y), (x, y-1)])
    # W => W, SW, NW
    if direction == "W":
        blocked_pos.extend([(x, y+1), (x+1, y), (x+1, y-1)])
    # NW => NW, W, NE
    if direction == "NW":
        blocked_pos.extend([(x+1, y), (x+1, y-1), (x, y-1)])
    # SE => SE, SW, E
    if direction == "SE":
        blocked_pos.extend([(x-1, y), (x-1, y+1), (x, y+1)])
    # SW => SW, W, SE
    if direction == "SW":
        blocked_pos.extend([(x-1, y+1), (x, y+1), (x+1, y)])
    # NE => NE, E, NW
    if direction == "NE":
        blocked_pos.extend([(x+1, y-1), (x, y-1), (x-1, y)])
    return blocked_pos


def return_airport(target):
    return (airports[target]["x"], airports[target]["y"])


airports_blocked = []
for b in airports:
    bl = (b["x"], b["y"])
    airports_blocked.append(bl)

for bl in airports_blocked:

    hm[bl]["blocked"] = True


        
paths = []
plane_id = 0
for plane in planes:
    # {'direction': 'NW', 'x': 8, 'y': -9, 'target': 7, 'fuel': 49}
    start_pos = (plane["x"], plane["y"])
    target_air = return_airport(plane["target"])
    fuel = plane["fuel"]
    direction = plane["direction"]
   
    direction_blocked = direction_block(direction, start_pos)
    for bl in direction_blocked:
        hm[bl]["blocked"] = True
    
    hm[target_air]["blocked"] = False

    start = geks.Hex(start_pos)
    target = geks.Hex(target_air)
    # mpl.plot_hex(start, fill=True, fillcolor="lightblue")
    # mpl.plot_hex(target, fill=True, fillcolor="orange")

    path, nstep = geks.dijkstra_path(
        hm,
        start,
        target,
        distance=100,
        block_func=lambda y, x: hm[x]["blocked"],  # walls condition
        cost_func=lambda y, x: hm[x]["price"],  # cost of movement
    )
    
    
    paths.append({"plane_id": plane_id, "start_direction": direction, "steps": path})
    plane_id += 1

    # mpl.plot_path(path, width=1, color="darkblue")
    # print("FUEL:", fuel - nstep)

    
def sortlist(list_to_sort: list):
    x = [list(x) for x in zip(*list_to_sort)]
    return x


steps = []
for path in paths:
    steps.append(steps_to_directions(path["steps"]))




num_steps = []
for step in steps:
    num_steps.append(len(step))
    
n = max(num_steps)

# print(steps)

for step in steps:
    if len(step) < n:
        difference = n - len(step)
        fill = [step[-1]] * n
        result = [sublist[:n] + fill[len(sublist):] for sublist in steps]


commands = []
for command in sortlist(result):
    message = json.dumps({"type": "Command", "command": command})
    commands.append(message)


for command in commands:
    data = bytes(f"{command}\n",encoding="utf-8")
    sock.send(data)
    print(sock.recv(1024).decode())


sock.close()


 
# Render map
# mpl.plot_hexmap(hm, ("#1F3C41", "#3B727C"), lambda x: hm[x])
# mpl.plot_hexmap(
#     hm, ("#D1BE9D", "#B9A37E", "#64513B"), lambda x: hm[x]
# )

# mpl.show()

```