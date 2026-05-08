# Proiect: Gestiune Bibliotecă (Spring Boot)

Acesta este proiectul meu pentru AWBD 2026, reprezentând o aplicație web dezvoltată cu Spring Boot pentru gestionarea inventarului de cărți dintr-o bibliotecă. Aplicația are atât o interfață web pentru utilizatori, cât și un REST API pentru comunicarea cu alte sisteme.

## Tehnologii folosite
* **Backend:** Java, Spring Boot, Spring Data JPA, Spring Security
* **Frontend:** Thymeleaf, HTML/CSS
* **Bază de date:** H2 Database (in-memory) - am ales H2 pentru ca proiectul să poată fi rulat și testat imediat, fără configurări suplimentare pe server.
* **Documentație API:** Swagger (OpenAPI)
* **Testare:** JUnit, Mockito

## Funcționalități implementate (conform cerințelor)

1. **Operații CRUD Complete:** Se pot adăuga, vizualiza, edita și șterge cărți din baza de date.
2. **Paginare și Sortare:** Lista de cărți este paginată (câte 5 pe pagină), iar coloanele (ID, Titlu, ISBN) sunt sortabile crescător/descrescător la click.
3. **Căutare / Custom Queries:** Am implementat o bară de căutare care filtrează cărțile după titlu, folosind un query custom JPA.
4. **Validare de date:** Formularul de adăugare/editare folosește adnotări precum `@Valid` și `@NotBlank`. Nu se pot adăuga cărți fără titlu sau ISBN.
5. **Securitate (Spring Security):** Aplicația are un nivel de bază de securitate. 
6. **Exception Handling:** Erorile (ex. căutarea unui ID inexistent) sunt prinse la nivel global (`@ControllerAdvice`) și redirecționate către o pagină HTML custom ("eroare.html"), evitând ecranele de eroare standard (Whitelabel).
7. **REST API & Swagger:** Aplicația expune datele și în format JSON la `/api/books`. Documentația interactivă se generează automat prin Swagger.
8. **Logging:** Aplicația scrie evenimentele importante și erorile într-un fișier dedicat (`logs/biblioteca-erori.log`).
9. **Teste Unitare:** Logica din serviciu (`BookService`) este testată folosind JUnit și bază de date simulată (Mockito).

## Cum se rulează aplicația local

1. Se deschide proiectul într-un IDE (ex. IntelliJ IDEA).
2. Se rulează clasa principală `BibliotecaApplication.java`.
3. Aplicația pornește automat pe portul `8080`. (Baza de date H2 se populează automat la pornire cu 2 cărți de test).

## Rute / Link-uri utile (după pornire)
* **Interfața principală:** `http://localhost:8080/books`
* **Vizualizare API (JSON):** `http://localhost:8080/api/books`
* **Documentație Swagger:** `http://localhost:8080/swagger-ui/index.html`
