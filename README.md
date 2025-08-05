# Rhino JSR 223 Script Engine

## Zweck des Projekts

Dieses Projekt stellt eine Implementierung der Java Scripting API (JSR 223) dar, die auf der Mozilla Rhino JavaScript-Engine basiert. Es ermöglicht die nahtlose Integration von JavaScript-Code in Java-Anwendungen und bietet erweiterte Funktionen für die Interaktion zwischen den beiden Sprachen.

## Funktionsweise

Die Script-Engine erweitert die Standard-JSR-223-API um einige nützliche Funktionen:

### JSAdapter

`JSAdapter` ist eine leistungsstarke Funktion, die es ermöglicht, JavaScript-Objekte zu erstellen, die dynamisch auf Eigenschaftszugriffe reagieren. Dies ähnelt dem `Proxy`-Objekt in modernem JavaScript. Sie können Methoden wie `__get__`, `__put__`, `__has__`, `__delete__` und `__getIds__` auf einem Adaptee-Objekt definieren, um den Zugriff auf Eigenschaften des Adapter-Objekts abzufangen.

### scope-Funktion

Die `scope`-Funktion ermöglicht die Erstellung neuer JavaScript-Geltungsbereiche (Scopes) aus einem `javax.script.Bindings`-Objekt. Dies ist nützlich, um isolierte Ausführungsumgebungen für Ihren JavaScript-Code zu schaffen.

### sync-Funktion

Die `sync`-Funktion erstellt eine synchronisierte Version einer JavaScript-Funktion, die beim Aufruf auf dem `this`-Objekt sperrt. Dies ist nützlich für die nebenläufige Programmierung.

## Anwendung mit Beispiel

Hier ist ein Beispiel, wie Sie die Script-Engine verwenden können, um JavaScript-Code in Java auszuführen:

```java
import javax.script.*;

public class RhinoExample {
    public static void main(String[] args) throws ScriptException {
        ScriptEngineManager manager = new ScriptEngineManager();
        ScriptEngine engine = manager.getEngineByName("rhino");

        if (engine == null) {
            System.err.println("Rhino Script Engine nicht gefunden.");
            return;
        }

        // Einfaches Script ausführen
        engine.eval("print('Hallo von Rhino!');");

        // JSAdapter verwenden
        engine.eval("var y = { " +
                    "    __get__: function(name) { return 'Wert für ' + name; }, " +
                    "    __has__: function(name) { return true; } " +
                    "};");
        engine.eval("var x = new JSAdapter(y);");
        Object result = engine.eval("x.test");
        System.out.println(result);

        // Scope-Funktion verwenden
        Bindings bindings = engine.createBindings();
        bindings.put("name", "Welt");
        engine.eval("var page = scope(bindings); with(page) { print('Hallo, ' + name); }", bindings);
    }
}
```

## Bauen des Projekts

Um das Projekt zu bauen, benötigen Sie einen installierten JDK. Führen Sie dann den folgenden Befehl im Stammverzeichnis des Projekts aus:

```bash
./gradlew build
```

Unter Windows verwenden Sie:

```bash
gradlew.bat build
```

Dadurch werden die Quellen kompiliert und eine JAR-Datei im Verzeichnis `build/libs` erstellt.
