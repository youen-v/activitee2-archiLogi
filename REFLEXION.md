# REFLEXION.md

- La principale difficulté fut d’interpréter correctement les **multiplicités** et la **sémantique** des liens (agrégation vs composition) pour que le constructeur et les setters reflètent bien le diagramme.
- La relation **bi‑directionnelle** `Foo` / `Corge` a été limitée à un **get** côté interfaces (`IFoo -> getCorge()`, `ICorge -> getFoo()`) et à un **setter** côté `Foo`, pour rester simple et éviter les cycles d’initialisation.
- Autre point d’attention : laisser `Foo` **créer** son `Qux` (composition 1..1) et **refuser `null`** pour `baz` et `foo` (constructeur de `Corge`).
- Les implémentations concrètes (`Bar`, `Qux`, `EBaz`) ont un comportement **minimal** afin de garder le projet léger tout en étant testable.

**Pistes d’amélioration**

1. Introduire un **pattern Strategy** ou **Command** pour les comportements `doSomethingLikeA*`, afin d’éliminer les `println` et rendre les actions injectables/testables.
2. Ajouter un **builder immuable** pour `Foo` (par ex. `FooBuilder`) pour configurer `bars` et le lien `corge` de manière déclarative, tout en garantissant la non variance de la composition et des cardinalités.
