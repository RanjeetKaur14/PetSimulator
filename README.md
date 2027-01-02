<div align="center">

<img src="docs/images/banner.gif" alt="Paws & Tails" width="100%">

<h3>Adopt a cat or a dog, give it a name, and keep it happy.</h3>

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-5382A1?style=flat-square)

</div>


<div align="center"><img src="docs/images/demo.gif" alt="Feeding, playing with and putting a cat to sleep" width="720"></div>

## The game

Your pet has four needs: **satisfaction, happiness, energy and cleanliness**. They drop slowly while you play, and its mood changes with them. Ignore it for too long and it will let you know.

| Care | What happens |
|---|---|
| 🍽️ **Feed** | Put on the bib, then serve the bowl before your pet loses patience |
| 🧶 **Play** | Watch it explore its room |
| 🛁 **Clean** | Off to the bathroom. Don't forget the rubber duck |
| 🌙 **Rest** | Night falls and your pet curls up to sleep |

Cats and dogs each have their own room, animations and sounds.

<table>
<tr>
<td width="50%"><img src="docs/images/adopt.jpg" alt="The adoption screen"><br>Name your pet and take it home.</td>
<td width="50%"><img src="docs/images/play.jpg" alt="A cat hugging a teddy"><br>Playtime.</td>
</tr>
<tr>
<td><img src="docs/images/bath.jpg" alt="A puppy beside the bath"><br>Bath time.</td>
<td><img src="docs/images/sleep.jpg" alt="A cat asleep at night"><br>Good night.</td>
</tr>
</table>

## Run it

You need a JDK and the [JavaFX SDK](https://gluonhq.com/products/javafx/). JavaFX 21 works with JDK 17 or newer. JavaFX 25 needs JDK 23 or newer.

Run these from the project folder, so the game can find its `assets`. Change the path to your own JavaFX `lib` folder.

**Windows**

```bat
set FX="C:\javafx-sdk-25.0.1\lib"
javac --module-path %FX% --add-modules javafx.controls,javafx.media -d out source/main/*.java
java --module-path %FX% --add-modules javafx.controls,javafx.media -cp out main.Main
```

**macOS or Linux**

```bash
FX=/path/to/javafx-sdk/lib
javac --module-path $FX --add-modules javafx.controls,javafx.media -d out source/main/*.java
java --module-path $FX --add-modules javafx.controls,javafx.media -cp out main.Main
```

## How it is built

| File | Role |
|---|---|
| `Main.java` | Adoption screen and entry point |
| `Pet.java` | Abstract base class: the four needs and how each action changes them |
| `Cat.java`, `Dog.java` | Each pet's room, animations and sounds |
| `PetCareScene.java` | Opens the right room for the pet you chose |
| `AdoptInstructions.java` | The "How to Adopt" guide |

The scenes use JavaFX transitions chained together, and a timeline lowers the needs every five seconds.

---

<div align="center"><sub>Built by <a href="https://github.com/RanjeetKaur14">Ranjeet Kaur</a></sub></div>
