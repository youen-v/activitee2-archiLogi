# PLAN.md — Plan d’implémentation

## Objectif
Livrer un mini-projet Java **compilable** sous le package `com.jad`, conforme au diagramme fourni (interfaces, enum, classes et relations clés).

## Découpage & ordre d’implémentation
1. **Contrats (interfaces)** : `IBaz`, `IBar`, `IQux`, `ICorge`, `IFoo`  
   - Chacun expose **une responsabilité minimale** conforme au diagramme :  
     - `IBaz#doSomethingLikeABaz()`  
     - `IBar#doSomethingLikeABar()`  
     - `IQux#doSomethingLikeAQux()`  
     - `ICorge#getFoo()` (référence bi‑directionnelle vers `IFoo`)  
     - `IFoo#getCorge()` (référence inverse).

2. **Enum** : `EBaz implements IBaz`  
   - 3 constantes : `BAZ1`, `BAZ2`, `BAZ3`.  
   - Champ `name:String`, **constructeur privé** et implémentation de `doSomethingLikeABaz()`.

3. **Implémentations simples** : `Bar implements IBar`, `Qux implements IQux`  
   - Méthodes concrètes avec un comportement minimal (trace `System.out.println(...)`).

4. **Corge implements ICorge**  
   - **Association vers IFoo** (champ `foo` + constructeur `Corge(IFoo foo)`).  
   - Empêche `null` via `Objects.requireNonNull`.

5. **Foo implements IFoo**  
   - Champs privés : `IBaz baz` (agrégation, obligatoire), `List<IBar> bars` (0..*),  
     `IQux qux` (**composition** : instancié dans le constructeur), `ICorge corge` (0..1).  
   - **Constructeur** : `Foo(IBaz baz)` → `requireNonNull(baz)` + `this.qux = new Qux()`.  
   - **Méthode** : `addBar(IBar bar)` (ajout à la liste).  
   - **Getters** : `getBaz()`, `getBars()`, `getQux()`.  
   - **Lien bi‑directionnel** : `getCorge()` (hérité de `IFoo`) + `setCorge(ICorge)`.

## Choix clés
- **Interfaces** : placées dans `com.jad` (un par fichier).  
- **Enum** : `EBaz` dans `com.jad`, **implémente `IBaz`** pour rester polymorphe.  
- **Générique** : non nécessaire ici (collections exposées via `List<IBar>` immuable par `List.copyOf`).  
- **Encapsulation** : tous les champs sont `private`, `qux` et `baz` sont `final` (diagramme 1..1).  
- **Composition** : `Foo` **instancie** `Qux` et ne fournit pas de setter.  
- **Association 0..1** : `corge` est optionnel, avec un setter dédié pour configurer le lien.

## Compilation / Structure
```
com/
  jad/
    IBaz.java
    IBar.java
    IQux.java
    IFoo.java
    ICorge.java
    EBaz.java
    Bar.java
    Qux.java
    Corge.java
    Foo.java
```
Compiler avec :  
`javac com/jad/*.java`
