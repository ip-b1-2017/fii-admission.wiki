Informatii in plus: https://trello.com/c/1LUXa8fD/11-data-flow
https://spring.io/guides/gs/rest-service/
* View
  * ruleaza server pe http+https - expus din exterior, se conecteaza userii direct la el
  * server independent => MVC subtire si in view
  * primeste requesturi pe (vezi url-uri/frontend)
  * daca e nevoie, trimite requesturi (destul de brute), ca json, pe url-uri din (vezi mai jos url-uri/backend/controller)
  * "daca e nevoie": de exemplu, probabil nu pentru imagini/js/css
  * primeste json de la controller
  * alcatuieste HTML (dupa template-uri, etc)
  * trimite clientului raspunsul (HTML)
  * nu comunica DELOC cu Model
  * trimite date relativ neprocesate controllerului (si de obicei un singur request - nu incearca "agregare" a mai multor controllere)

* Controller
  * ruleaza server (comun cu model) pe port ex. 8080
  * primeste requesturi de la frontend (view) cu json pe port 8080/.../controller/[metoda_REST]
  * proceseaza requestul 
  * cand are nevoie de ceva, face request pe port 8080/.../model/[metoda_REST]
  * primeste raspunsuri json (posibil mai multe) de la model si alcatuieste un json
  * returneaza frontendului json cu datele

* Model
  * ruleaza server (comun cu controller) pe port ex. 8080
  * primeste requesturi de la controller cu json pe port 8080/.../model/[metoda_REST]
  * comunica cu DB-ul daca este nevoie, alcatuieste JSON
  * returneaza JSON controllerului 

**Servere**:
 * View: apache-maven-3.5.0, Spring, HTTP (80)/HTTPS (443)
 * Controller&Model: apache-maven-3.5.0, Spring, HTTP (8080) - TODO: HTTPS (date personale?) - loopback, inchis in firewall (for deploy)

**IDE**: 
* IntelliJ (CE) - https://i.redd.it/dn519c4rthty.png

**Tehnologii**:
* SQLite (de exemplu, dar sa fie self-contained - sa poata rula mai multe baze de date independent)

**API**
https://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/
URL-uri:
    **Frontend**: server/[sesiune]/pagina (exemplu: localhost:80/licenta/adauga_user)
    **Backend**:
             * server/[sesiune]/controller/[metoda] (exemplu: localhost:8080/licenta/controller/get_entries?page=2&filter=sala_libera:1)
             * server/[sesiune]/model/[metoda] (exemplu: localhost:8080/licenta/model/update_form?user=gigel&field=cnp&data=1234567890

**Autentificare**:
* User > Frontend: cookie (token / username)
* Frontend > Controller: plaintext (username + token) (ex: ...?username=gigel&token=dmsAAmcKlrsaadetcetcetc)
* Controller > Backend: plaintext (username/user ID) (ex: ...?username=gigel)

**Pagini/API Frontend**: mkk
    * index: vezi sesiunile + ceva statistici
    * login
    * login_test (POST, param: username + password); testeaza + seteaza cookie, redirect la index
    * register
    * register_test (POST, param: username + password + ceva identificare?); testeaza sa nu existe / parola OK, insert la user daca okay, redirect la index
    * /[sesiune]: vezi statistici despre sesiune (ex: /licenta); link la form +- chestii de admin daca esti admin + notificari (aplicatie aprobata/refuzata, feedback, programare examene, rezultate)
    * /[sesiune]/form: adauga/editeaza-ti formularul de admitere
* /[sesiune]/form_save (pe POST, param: JSON - TODO) : salveaza modificarile la un formular de admitere; pe AJAX (fara redirect, mesaj succes/eroare JSON, citit din JS)
- nu face submit pentru review, trebuie intai salvat formularul si dupa submit; pot fi mai multe salvari (intermediare) si un singur submit
*/[sesiune]/form_submit (pe POST):  trimite un formular pentru review (submit de form, redirect la /[sesiune] + mesaj succes/eroare)
- trebuie intai salvat si dupa facut submit
    * /admin : (admin) vezi optiuni precum: "see applications" | "see profs" | "see classrooms"
    * /admin/profs : form cu  nume prof/cnp/etc + are you sure? + optiune alegere sesiunea pentru care se doreste modificari (by default se modifica prentu toate) (ex: Dropdown https://www.w3schools.com/w3css/w3css_dropdowns.asp )
    */admin/profs_save : (POST, param nume/cnp/etc) + mesaj (ex: Modal https://www.w3schools.com/bootstrap/bootstrap_modal.asp "Success(modificare BD) /Fail (daca incerci sa stergi ceva din BD ce nu exista)")
    * /admin/classrooms : form cu  nume numar/etaj/etc + are you sure? (Modal) + optiune alegere sesiunea pentru care se doreste modificari (by default se modifica pentru toate)
    */admin/classrooms_save : (POST, param numar/etaj/etc) + mesaj (ex: Modal https://www.w3schools.com/bootstrap/bootstrap_modal.asp "Success(modificare BD) /Fail (daca incerci sa stergi ceva din BD ce nu exista)")
    * /[sesiune]/applications: (admin) vezi aplicatiile noi, link (buton in form) la apply_period_finish + are you sure
    * /[sesiune]/review (param: id): (admin) vezi o aplicatie si aproba/refuza/da feedback (ex: /licenta/review?id=25)
* /[sesiune]/review_accept (param: id): (admin): aproba o aplicatie si salveaza in DB
* /[sesiune]/review_reject (param: id, mesaje) (admin): refuza o aplicatie + ofera feedback + salveaza feedback in DB
* /[sesiune]/apply_period_finish (pe POST) (admin), face si repartizarea, redirect la /[sesiune]/distribution
* /[sesiune]/distribution: vezi alocarea pe sali + orar
* /[sesiune]/add_results (admin): adauga rezultate la examen (eventual mai multe)
* /[sesiune]/add_results_save (admin):(POST, param: JSON, TODO): salveaza in DB rezultate, redirect la /[sesiune]/results - daca exista deja, se face update
* /[sesiune]/results: vezi rezultatele (toate, paginat, cu search dupa nume) + salvare PDF?
* /[sesiune]/submit_contestation: form cu mesaj
* /[sesiune]/submit_contestation_save: (POST, param: mesaj): salveaza in DB formularul
* /[sesiune]/withdraw_application: (admin), form cu nume/cnp/etc + are you sure
* /[sesiune]/withdraw_application_save (POST, param nume/cnp/etc), admin: retrage din DB aplicatia + eventual updateaza lista de rezultate
* /[sesiune]/session_finish (admin): form cu are you sure
* /[sesiune]/session_finish: (POST), admin: TODO: ce face?  - deocamdata nimic

**API Controller**:

    * index (vezi Frontend)
    * login_test (vezi Frontend)
    * register_test (vezi Frontend)
    * get_session_info (session_name, username, token) (vezi Frontend/[sesiune])
    * get_form_fields (session_name) //frontul stie field-urile
    * get_current_form (session_name, username, token)
    * form_save (session_name, username, token, form_data)
    * form_submit (session_name, username, token)
    * get_applications (session_name, username, token)
    * get_review_application (session_name, username, token, application_id)
    * application_review_accept (session_name, username, token, application_id)--
    * application_review_reject (session_name, username, token, application_id, message)--
    * apply_period_finish (vezi Frontend)
    * distribution (method="GET" + vezi Frontend)
    * add_results(session_name, username, token)
    * add_results_save (session_name +token + vezi Frontend)
    * results (method="GET" + vezi Frontend)
    * submit_contestation(session_name, username, token + vezi Frontend )
    * submit_contestation_save (session_name ,username,token + vezi Frontend)
    * withdraw_application (session_name, username, token + vezi Frontend)
    * withdraw_application_save (session_name, username, token, method="POST" + vezi Frontend)

**Model**:    
    * pachete login/sign up
    * CRUD (Create, Read, Update, Delete) 
               Web App-ul ce va raspunde requesturilor o sa fie un Spring Boot Framework
               https://www.youtube.com/playlist?list=PLqq-6Pq4lTTbx8p2oCgcAQGQyqN8XeA1x
               Totate metodele vor fi apelate pe localhost:8080/(admin sau user)
               Create:
    * /user/new_candidat : (POST) cnp*, nume, prenume, email*, nationalitate, olimpic, adresa, url_poza_diploma, ...
    * /admin/new_prof: (POST)
    * /admin/new_sala : (POST)
    * /user/new_repartitie : (POST) cnp*, sala, tip_examen(daca sala da si tipul de examenl, acest camp lipseste)
               Read:
               * /user/check_user_exists?cnp=<value>
                    * /admin/check_admin_exists?email=
               Update:
               * /user/
               Delete:
                    */admin/withdraw_application?cnp= 
                    
                *Pentru studenti*:
                    GET /students -> returneaza toti studentii
                    GET /students/cnp -> returneaza studentul cu cnp-ul respectiv
                    POST /students -> adauga student nou
                    PUT /students/cnp -> update pe acel student
                    DELETE /students/cnp -> il sterge
                    