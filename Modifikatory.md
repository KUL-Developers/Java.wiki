## Modyfikatory dostępu
Modyfikator dostępu sposób otrzymywania dostępu do danego pola, metody, definicji klasy czy interfejsu.

### Modyfikator publiczny (**public**)
Jest widziany z wewnątrz (np. gdy używamy biblioteki zewnętrznej, to mamy dostęp do publicznych rzeczy)
```java
public class MyClass {}
```
### Modyfikator prywatny (**private**)
Całkowicie niewidoczny poza definicją.
```java
private class MyClass {}
```
### Modyfikator chroniony (**protected**)
Całkowicie niewidoczny poza definicją.
```java
private class MyClass {}
```
### Modyfikator domyślny
Dostęp tylko dla danego pakietu (nie licząc podfolderów i folderów nadrzędnych.)
```java
class MyClass {}
```
## Modyfikatory
### Modyfikator **final**
Pole obiektu po inicjalizacji nie może być zmodyfikowane
```java
class MyClass {
   final Object field = new Object();
}
```
```java
final Object field;

public MyClass(){
    field = new Object();
}
```

Metoda final nie może sotać przysłonięta
```java
public class ClassA {
    final void method(){} 
}
 
class ClassB extends KlasaA{
    // metoda jest final i nie można jej przysłonić
    //void method(){}    
}
```
Klasy oznaczone jako final nie można rozszerzyć
```java
public final class MyClass {}
```
### Modyfikator **static**
Pole ma ta sama wartość dla instancji danej klasy. Rozpatrujemy zmienne i metody nie w kontekscie obiektu, a całej definicji klasy.
```java
class MyClass {
    static boolean field = true;
    static int getRandomDigit() {
        return 1;
    }
}

MyClass.field; // zwraca ture
MyClass.getRandomDigit(); // zwraca 1
```