Nowoczesne Technologie Przetwarzania Danych


Lab 12


Temat: Business Intelligence - wizualizacja i analiza danych w narzędziu Metabase


Dominika Liszkiewicz


Zadanie 1 

Zainstalowany Docker i Docker Compose


<img width="836" height="222" alt="image (53)" src="https://github.com/user-attachments/assets/27e6e0a6-1700-4c72-800f-67cd31bec8a0" />


Uruchomienie kontenerów


<img width="1428" height="1196" alt="image (54)" src="https://github.com/user-attachments/assets/9452d079-203f-424e-abcb-9107802234cc" />


Interfejs jest dostępny


<img width="1426" height="1674" alt="image (55)" src="https://github.com/user-attachments/assets/aaeebb61-38fd-4065-b19b-5442d7d8ac85" />


Założenie konta administratora


<img width="1432" height="992" alt="image (56)" src="https://github.com/user-attachments/assets/4a05eb2f-a4bf-4485-91d9-1b259203ef53" />


Wersje użytych obrazów:


- PostgreSQL w wersji 16

  
- najnowsza stabilna wersja Metabase dostępna w momencie uruchomienia


Sposób uruchomienia środowiska: 


- utworzenie pliku konfiguracyjnego docker-compose.yaml definiujący dwie usługi (postgres i metabase)

  
- środowisko uruchomione zostało komendą docker compose up -d

  
- poprawność uruchomienia zostało sprawdzone poprzez zalogowanie się do panelu administratora Metabase 
pod adresem http://localhost:3000


Zadanie 2  


Załadowanie danych do bazy


<img width="1428" height="178" alt="image (57)" src="https://github.com/user-attachments/assets/d97b92cc-5d39-40e0-be39-bbe9fa833cf4" />


Sprawdzenie w Metabase tabeli 


<img width="1434" height="878" alt="image (58)" src="https://github.com/user-attachments/assets/cb964563-619a-47c1-b7a4-d538434ae40d" />


<img width="938" height="608" alt="image (59)" src="https://github.com/user-attachments/assets/00c7b85e-8972-41d2-b3ca-16184f33913b" />


Zadanie 3 


Wizualny kreator - do wyświetlenia szczegółowych i surowych danych tabela jest czytelną formą, pozwala to na szczegółowy podgląd na pojedyncze dane.


<img width="1422" height="1154" alt="image (60)" src="https://github.com/user-attachments/assets/1e7a616d-bb0b-4943-9d28-23684d693aa9" />


<img width="1434" height="598" alt="image (61)" src="https://github.com/user-attachments/assets/4b4f8e1d-8562-4b32-b4ae-08f0df3c2ea3" />


Agregacja według kategorii - wykres słupkowy pozwala porównać wartości osobnych kategorii, dzięki temu widać, która kategoria jest liczniejsza. 


<img width="1434" height="1224" alt="image (62)" src="https://github.com/user-attachments/assets/b1e4cf42-14a2-4912-80dd-b147add085a5" />


<img width="1434" height="1364" alt="image (63)" src="https://github.com/user-attachments/assets/29e4ed71-ec12-426d-806c-fd85f2dabb24" />


Zapytanie SQL - wykres kołowy przedstawia strukturę zbioru i pokazuje procentowy rozkład całości (tutaj całkowity przychód), pokazuje jaki procent stanowi każda z części. 


<img width="1434" height="1402" alt="image (64)" src="https://github.com/user-attachments/assets/adb4f20a-4f52-46e4-9b29-2e4450b753c6" />


Zadanie 4 


Dodatkowe pytanie - trend sprzedaży w czasie


<img width="1428" height="1302" alt="image (65)" src="https://github.com/user-attachments/assets/ae15655b-9592-47f5-be4d-6f07590468aa" />


Dashboard z filtrowaniem według kategorii 


<img width="1424" height="1338" alt="image (66)" src="https://github.com/user-attachments/assets/7194a0a1-d394-43ba-a8e2-c82eba0a3b5b" />


Zadanie 5 


Wskaźnik KPI - łączny przychód i średnia wartość transakcji


<img width="588" height="314" alt="image (67)" src="https://github.com/user-attachments/assets/9f6ef60a-5cd4-4b1b-b2b0-a61a6018ab22" />


Analiza odpowiadająca na pytania biznesowe


Które kategorie generują największy przychód?


<img width="1396" height="1120" alt="image (68)" src="https://github.com/user-attachments/assets/62b96947-c4b4-4451-9623-5a84195f0ce5" />


Największy przychód generuje kategoria elektronika*.* Generuje aż **81.57%** całkowitego obrotu (kwota 299.99). Drugie miejsce zajmuje kategoria książki z udziałem **14.95%** (kwota 54.99), a najmniejszy wpływ na przychód ma żywność – **3.48%** (kwota 12.80). 


Jak zmienia się sprzedaż w czasie?


<img width="1390" height="1132" alt="image (69)" src="https://github.com/user-attachments/assets/5f9a872b-6136-4530-ba94-a35e9f2672b8" />


Wykorzystując filtr  dla kategorii książki, widać,  że sprzedaż książek rozkłada się na dwa zdarzenia w ciągu dnia: pierwsze o godzinie 10:00 (wartość transakcji 39.99) oraz drugie o godzinie 12:30 (wartość transakcji 15.00). 


Udostępnianie za pomocą linku:


<img width="784" height="326" alt="image (70)" src="https://github.com/user-attachments/assets/718a523a-8dea-4b3d-b8a1-171574874ae5" />


Przetwarzanie danych - są to procesy niskopoziomowe, jest to zbieranie, czyszczenie, transformacja i ładowanie danych do baz danych. 


Warstwa BI - jest to warstwa prezentacji danych i interfejs użytkownika, umożliwia wizualizację i interpretację danych za pomocą wykresów. 


Dashboard - jest interaktywny, pobiera dane z bazy w czasie rzeczywistym i umożliwia filtrowanie. 


Raport statyczny - jest to niezmienny obraz danych z konkretnego momentu w historii, nie jest interaktywny. 


Zapytanie ad-hoc - jednorazowe, niestandardowe zapytanie aby rozwiązać nagły problem. 


Zdefiniowany wskaźnik - stała metryka (np. łączny przychód). 


Metabase:


- narzędzie open-source, które można uruchomić w kontenerze Docker

  
- prosty interfejs, można budować wykresy bez znajomości kodu

  
- bezpośrednio wysyła zapytania SQL do podpiętej bazy danych, dzięki temu jest bardzo lekki


Microsoft Power BI:


- zamknięte środowisko, która wymaga aplikacji desktopowej na systemie Windows i chmury Microsoft Azure do pełnego udostępniania raportów

  
- nieco trudniejszy w obsłudze niż Metabase, do tworzenia bardziej skomplikowanych wykresów wymaga znajomości języka DAX

  
- pobiera i kompresuje całe bazy danych bezpośrednio do pamięci RAM, pozwala na szybkie operacje na wielkich zbiorach


Metabase jest wygodniejszy przy mniejszych projektach, gdzie liczy się niski koszt i szybki czas wdrożenia. Microsoft Power BI jest lepszy przy dużych projektach, pozwala na łączeniu wielu różnych źródeł danych i budowania skomplikowanych modeli relacyjnych.
