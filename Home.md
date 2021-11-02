1. Co jest potrzebne zwykle, aby stworzyd Adapter dwustronny (2-way)
* a. mechanizm nadpisywania metod (overriding)
* b. **### możliwość wielodziedziczenia w języku programowania**
* c. mechanizm przeciążania metod (overloading)
* d. publiczny konstruktor bezparametrowy w klasie z istniejącą implementacją

***

2. Co jest wektorem zmian we wzorcu Most (Bridge) ?
* a. klasa tworzonych obiektów
* b. **niezależne od siebie zmienianie się abstrakcji (specjalizowanych wersji) i implementacji (np. wsparcia ze strony funkcji systemowych) pewnego produktu Poprawnie**
* c. klasa bazowa (lub klasy bazowe) pewnej klasy potomnej
* d. interfejs klasy, który musi byd przystosowany do różnych programów klienckich
3. Co jest istotą każdego wzorca Pośrednik (Proxy) ?
* a. dynamiczna zmiana interfejsu istniejącej implementacji
* b. delegowanie części funkcjonalności do innego obiektu – pośrednika
* c. wykorzystanie mechanizmu później inicjalizacji, czyli tworzenie zasadniczego obiektu dopiero wtedy, kiedy jest faktycznie potrzebny
* d. ****umieszczenie obiektu pośrednika pomiędzy klientem a obiektem z którego metod klient korzysta****
4. Co jest wektorem zmian wzorca Pośrednik (Proxy) ?
* a. **kto ma dostęp do obiektu, kiedy można z niego korzystad, co dzieję się przy korzystaniu z obiektu, gdzie jest umieszczony obiekt z którego korzystamy**
* b. ile obiektów jest stworzonych, kiedy można z niego korzystad, co dzieję się przy korzystaniu z obiektu, gdzie jest umieszczony obiekt z którego korzystamy
* c. kto ma dostęp do obiektu, kiedy można z niego korzystad, co dzieję się przy korzystaniu z obiektu, interfejs istniejącej implementacji
* d. kto ma dostęp do obiektu, jakiej klasy są tworzone obiekty, co dzieję się przy korzystaniu z obiektu, gdzie jest umieszczony obiekt z którego korzystamy
5. Co to jest Adapter dwustronny (2-way) ?
* a. adapter, nie pozwala na usunięcie oryginalnego obiektu z istniejącą implementacją, dopóki sam istnieje
* b. **adapter który posiada 2 interfejsy: wymagany i istniejący (istniejącej implementacji)**
* c. adapter, który może dynamicznie zmieniad swoją klasę: pomiędzy klasą z nowym i klasą z istniejącym interfejsem
* d. adapter, przy którego tworzeniu dynamicznie można wybrad, który interfejs będzie dostępny (przez parametr konstruktora)
6. Co to jest Adapter uniwersalny (pluggable) ?
* a. adapter, który potrafi dynamicznie zmieniad nazwy metod z istniejącą implementacją
* b. adapter, który potrafi dynamicznie (w trakcie działania programu) wymieniad używaną implementację
* c. **adapter, który może przystosowad do jednego nowego interfejsu istniejące implementacje z różnymi interfejsami**
* d. adapter, który przystosowuje interfejs istniejącej implementacji do nowych wymagao
7. Co to jest most we wzorcu Most (Bridge) ?
* a. połączenie między obiektem lokalnym i zdalnym
* b. połączenie między pośrednikiem do obiektu a właściwym obiektem, ukryte przed klientem (korzystają z pośrednika, za pomocą mostu korzysta on ze zdalnego obiektu)
* c. obiekt klasy potomnej wskazywany przez wskaźnik (lub referencję) typu klasy bazowej
* d. **obiekt w klasie bazowej jednej hierarchii klas (abstrakcji), który wskazuje na obiekt z drugiej hierarchii klas (implementacji), łącząc klasy bazowe 2 hierarchii**
8. Co to jest zjawisko „eksplozji klas”, przed którym zabezpiecza wzorzec Most (Bridge) ?
* a. **czym więcej funkcjonalności (wariantów) posiada dany produkt (rodzina klas), tym więcej nowych klas trzeba stworzyd, żeby dodad nową funkcjonalnośd**
* b. dodawanie do systemu nowych klas, które są podobne do już istniejących klas i przy lepszym projekcie zamiast dodania nowej klasy można by uczynid klasę istniejącą bardziej uniwersalną
* c. dodanie nowej klasy do systemu powoduje koniecznośd napisania do niej klas dodatkowych (metaklas)
* d. każda nowa funkcjonalnośd dodawana do istniejącego produktu (rodziny klasy) powoduje koniecznośd dodania do systemu nowej klasy
9. Interfejsy Pośrednika (Proxy) i obiektu, do którego ten pierwszy pośredniczy:
* a. **powinny byd takie same**
* b. powinny byd różne
* c. nie ma znaczenia, czy są różne, czy takie same
* d. podczas umieszczania pośrednika między klientem a obiektem muszą byd takie same, potem mogą już byd różne
10. Jaka jest rola Pośrednika wirtualnego (virtual Proxy) ?
* a. przenosi obiekt z pamięci wirtualnej do operacyjnej, kiedy wywoływana jest pierwsza metoda obiektu
* b. wychwytuje wywołania metod wirtualnych i zamienia je na wywołania niewirtualne
* c. **imituje istnienie obiektu do chwili, kiedy jest on naprawdę potrzebny – wtedy tworzy go**
* d. monitoruje używanie obiektu – kiedy staje się on niepotrzebny (śmied), usuwa go z pamięci
11. Jaka jest rola Pośrednika zdalnego (remote Proxy) ?
a. * jest zdalnie (z innego komputera) umieszczany pomiędzy klientem a obiektem aby pośredniczyd w komunikacji
* b. wykorzystuje mechanizm później inicjalizacji, aby odwlec w czasie moment tworzenia obiektu
* c. łączy 2 zdalne obiekty, aby klient mógł wybrad ten, który jest „bliżej” (do którego łatwiej, szybciej się odwoład)
* d. **zapewnia dostęp do zdalnego obiekty tak, jakby to był obiekt lokalny**
12. Jaka jest rola Pośrednika ochronnego (protection Proxy):
a. * **filtruje, wg pewnych kryteriów, wywołania metod obiektu przez klienta: niektóre przekazuje do obiektu, niektóre ignoruje Poprawnie**
* b. dopasowuje wersję metody wywoływanej przez klienta z obiektu do rzeczywistego typu obiektu
* c. sprawdza, czy obiekt, do którego pośredniczy nie jest zmodyfikowany od chwili jego stworzenia (przez wirus lub inne złośliwe oprogramowanie) – stwierdzenie takiego fakty powoduje wyrzucenie wyjątku
* d. zabezpiecza wywołanie metod obiekty przed błędami ochrony pamięci przez sprawdzenie, czy zmienne, do których klient odwołuje się są zainicjowane
13. Jaki jest wektor zmian wzorca Adapter ?
a. * liczba obiektów tworzonych z danej klasy
* b. **wymagany interfejs istniejącej implementacji**
* c. klasa tworzonych obiektów
* d. kod, który ma prawo wywoład metody istniejącej klasy
14. Kiedy stosujemy wzorzec Adapter ?
a. * gdy chcemy dynamicznie zmienid interfejs w istniejącym obiekcie
* b. gdy chcemy dynamicznie zmienid interfejs w istniejącej klasie
* c. gdy chcemy wywoład prywatne metody obiektu
* d. **gdy chcemy przystosowad interfejs istniejącej klasy do nowych wymagao**
15. Kiedy używamy wzorca Most (Bridge) ?
a. ki* edy klasa musi dziedziczyd z 2 klas bazowych w językach programowania, które nie wspierają wielodziedziczenia
* b. kiedy chcemy, żeby metoda o danej nazwie mogła mied wiele wersji i kiedy chcemy sterowad, która wersja się wywoła
* c. kiedy potrzebujemy punktu komunikacyjnego (mostu) między programami napisanymi w różnych systemach operacyjnych
* d. **kiedy niezależnie może zmieniad się abstrakcja (specjalizowane wersje) i implementacja pewnego produktu**
16. Która odmiana Adaptera umożliwia dynamiczną (w trakcie działania programu) zmianę używanej implementacji ?
a.*  Adapter klasowy
* b. każdy adapter to umożliwia
* c. **Adapter obiektowy**
* d. żaden Adapter tego nie umożliwia
17. Na czym polega technika Kopia-przy-zapisie ?
* a. na kopiowaniu obiektu, kiedy dokonuje on zapisu do pamięci (zapis może się nie udad, co powoduje usunięcie obiektu z pamięci – można go wtedy odtworzyd)
* b. na tworzeniu duplikatów zmiennych – ma to znaczenie przy programowaniu współbieżnym, kiedy równoległy zapis do zmiennej i jej kopi zwiększa niezawodnośd programu
* c. **na imitowaniu istnienia stworzonej kopii do czasu, kiedy dokonywany jest pierwszy zapis do tej „kopii” - wtedy tworzona jest prawdziwa kopia oryginału**
* d. na kopiowaniu stanu obiektu po każdym zapisie, aby można było odtworzyd jego stan (cofnąd operację)
18. W jaki sposób obiekt implementacja może się zmieniad w obiektach z hierarchii abstrakcji we wzorcu Most (Bridge)
* a. statycznie – przez podmianę obiektu implementacji w obiekcie z hierarchii abstrakcji (kolejnych wersji pewnego produktu)
* b. statycznie – przez zmianę kod klasy (klas) z hierarchii abstrakcji (kolejnych wersji pewnego produktu)
* c. **dynamicznie – przez podmianę obiektu implementacji w obiekcie z hierarchii abstrakcji (kolejnych wersji pewnego produktu)**
* d. dynamicznie, przez zmianę kodu klasy (klasy) z hierarchii abstrakcji (kolejnych wersji pewnego produktu)
19. W jaki sposób Adapter klasowy korzysta z istniejącej implementacji ?
* a. włączając obiekt z tą implementacją do obiektu adaptera przez kompozycję
* b. **dziedzicząc z klasy zawierającej kod z istniejącą implementacją**
* c. pobierając obiekt z istniejącą implementacją jako parametr konstruktora i potem wywołując jego metody
* d. tworząc z oryginalnej klasy z istniejącą implementację swoją klasę wewnętrzną
20. W jaki sposób obiekt Adaptera tworzy wymagany, nowy interfejs ?
* a. deklarując jedną, uniwersalną metodę o zmiennej nazwie, która może byd wywoływana pod wymaganymi nazwami
* b. dynamicznie zmieniając nazwy metod w oryginalnym obiekcie, poprzez mechanizm refleksji
* c. dynamicznie zmieniając nazwy metod w oryginalnej klasie, poprzez mechanizm refleksji
* d. **definiując nowe metody o wymaganych nazwach, które wywołują istniejącą implementację**
21. W jaki sposób Adapter obiektowy korzysta z istniejącej implementacji ?
* a. kopiując istniejącą implementację i wklejając ją do obiektu adaptera (copy-paste)
* b. zmieniają dynamicznie nazwy metod z istniejącą implementacją w oryginalnej klasie
* c. dziedzicząc z klasy zawierającej kod z istniejącą implementacją
* d. **włączając obiekt z tą implementacją do obiektu adaptera przez kompozycję**
22. Z punkty widzenia klienta, funkcjonalnośd obiektu, do którego odwołuje się on przez Pośrednika (Proxy), (to, jak obiekt działa):
* a. zawsze jest rozszerzona
* b. może byd zachowana, ograniczona lub rozszerzona
* c. **nie zmienia się**
* d. zawsze jest ograniczona
23. Co to jest zjawisko „eksplozji klas”, przed którym zabezpiecza wzorzec Most (Bridge) ?
* a. **czym więcej funkcjonalności (wariantów) posiada dany produkt (rodzina klas), tym więcej nowych klas trzeba stworzyd, żeby dodad nową funkcjonalnośd**
* b. dodawanie do systemu nowych klas, które są podobne do już istniejących klas i przy lepszym projekcie zamiast dodania nowej klasy można by uczynid klasę istniejącą bardziej uniwersalną
* c. dodanie nowej klasy do systemu powoduje koniecznośd napisania do niej klas dodatkowych (metaklas)
* d. każda nowa funkcjonalnośd dodawana do istniejącego produktu (rodziny klasy) powoduje koniecznośd dodania do systemu nowej klasy