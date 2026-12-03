# Aplikacja biblioteczna — kategorie książek i czytelnicy

Aplikacja pozwala zarządzać kategoriami książek i przypisywać do nich czytelników. W interfejsie Angulara można m.in. edytować popularność kategorii, dodać czytelnika z liczbą wypożyczeń i sprawdzić, do której kategorii należy. Backend składa się z dwóch serwisów domenowych w Spring Boot oraz bramy API w Spring Cloud Gateway.

## Struktura projektu

| Moduł | Rola |
| --- | --- |
| [frontend-app](./frontend-app) | Interfejs w Angularze 19 i TypeScript. Komponenty wyświetlają listy i formularze, a serwisy Angulara wysyłają żądania HTTP. |
| [Gateway](./Gateway) | Wspólny punkt wejścia do API. Na podstawie ścieżki kieruje żądanie do serwisu kategorii lub czytelników. |
| [BookCategoryPart](./BookCategoryPart) | Zarządza kategoriami, ich nazwami i wskaźnikami popularności. Wysyła do serwisu czytelników powiadomienia o dodaniu lub usunięciu kategorii. |
| [ReaderPart](./ReaderPart) | Przechowuje czytelników, liczbę ich wypożyczeń i przypisania do kategorii. Utrzymuje lokalne dane o kategoriach potrzebne do obsługi tych przypisań. |

Oba serwisy domenowe korzystają ze Spring Data JPA i osobnych baz H2 w pamięci. Każdy zapisuje własne encje. Informacje o kategoriach przechodzą między serwisami przez HTTP. Dane dodane podczas pracy aplikacji są tymczasowe.

## Jak żądanie przechodzi przez aplikację

Przykładem jest dodanie kategorii z widoku `/categories/full`:

1. Użytkownik podaje nazwę i popularność kategorii w formularzu. Angularowy `BookCategoryService` wysyła te wartości jako JSON w żądaniu `POST /api/categories`. [Formularz](./frontend-app/src/app/components/book-category-with-readers/book-category-with-readers.component.html) · [Serwis Angulara](./frontend-app/src/app/bookCategory/service/bookCategory.service.ts)
2. Brama rozpoznaje ścieżkę `/api/categories` i przekazuje żądanie do `BookCategoryPart`. Ten serwis odpowiada za zapis kategorii. [Reguły routingu](./Gateway/src/main/java/com/example/Gateway/GatewayApplication.java)
3. O utworzeniu kategorii `BookCategoryPart` powiadamia `ReaderPart` osobnym żądaniem HTTP. Metoda `notifyCategoryCreated` przesyła identyfikator, nazwę i popularność na `/api/notifications/category/added`. Dzięki temu serwis czytelników może powiązać czytelnika z kategorią we własnej bazie. [Kod powiadomienia](./BookCategoryPart/src/main/java/com/example/BookCategoryPart/rest/BookCategoryRestRepository.java)
4. Dodanie **czytelnika** uruchamia osobny przepływ. Angularowy `ReaderService` wysyła `POST /api/readers` z polami `name`, `borrowCount` i `bookCategoryName`. Tym razem brama kieruje żądanie do `ReaderPart`. [Serwis czytelników w Angularze](./frontend-app/src/app/reader/service/reader.service.ts)

Przy starcie `BookCategoryPart` tworzy cztery przykładowe kategorie: *Fantasy*, *Science Fiction*, *History* i *Mystery*. Podczas inicjalizacji `ReaderPart` próbuje pobrać aktualne kategorie przez API. Jeśli znajdzie *Fantasy*, zapisuje przykładowego czytelnika *John Doe* z tym przypisaniem. [Inicjalizacja kategorii](./BookCategoryPart/src/main/java/com/example/BookCategoryPart/Initializer/BookCategoryDataInitializer.java) · [Inicjalizacja czytelników](./ReaderPart/src/main/java/com/example/ReaderPart/Initializer/ReaderDataInitializer.java)

## Widoki frontendu

| Ścieżka w aplikacji | Widok |
| --- | --- |
| `/categories` | Lista kategorii, na którą przekierowuje strona główna. |
| `/categories/full` | Wspólny widok kategorii i czytelników z formularzem dodawania kategorii oraz przyciskami edycji i usuwania. |
| `/categories/:id` i `/categories/edit/:id` | Szczegóły wybranej kategorii i formularz edycji. |
| `/categories/full/add-reader` i `/categories/full/edit-reader/:id` | Formularze dodawania i edycji czytelnika. |

Mapowanie ścieżek na komponenty znajduje się w [konfiguracji tras Angulara](./frontend-app/src/app/app.routes.ts).

## Organizacja kodu backendu

W obu serwisach pakiet `Controller` udostępnia operacje HTTP, `Service` zawiera logikę aplikacji, a `Repository` odpowiada za dostęp do bazy. Klasy w `DTO` określają dane wymieniane przez API, `Entity` zawiera modele zapisywane przez JPA, a `Initializer` przygotowuje dane początkowe. [Kod serwisu kategorii](./BookCategoryPart/src/main/java/com/example/BookCategoryPart) · [Kod serwisu czytelników](./ReaderPart/src/main/java/com/example/ReaderPart)
