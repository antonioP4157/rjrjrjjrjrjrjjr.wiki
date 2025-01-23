### 1. Test sustava : Brisanje Korisnika Iz Grupe

#### **Opis**
Test provjerava funkcionalnost brisanja korisnika iz grupe.

#### **Koraci ispitivanja:**
1. Otvoriti aplikaciju.
2. Postaviti veličinu prozora na `1265x1420`.
3. Kliknuti na ikonu za otvaranje opcija grupe.
4. Odabrati grupu iz popisa.
5. Prelaskom miša otvoriti podizbornik.
6. Odabrati opciju za uklanjanje korisnika.
7. Kliknuti na potvrdnu ikonu za brisanje korisnika.

#### **Rezultat:**
- Sustav uspješno uklanja korisnika iz odabrane grupe.

![image](https://github.com/user-attachments/assets/6e59ab8b-b157-427e-a142-d93f32a2aa50)

#### **Prolaz:**
- DA

### 2. Test sustava: Dodavanje Aktivnosti

#### **Opis**
Test provjerava funkcionalnost dodavanja nove aktivnosti u kalendar.

#### **Koraci ispitivanja:**
1. Otvoriti aplikaciju.
2. Postaviti veličinu prozora na `1265x1420`.
3. Kliknuti na ikonu za otvaranje opcija kalendara.
4. Odabrati datum u kalendaru.
5. Unijeti detalje aktivnosti:
   - **Naziv aktivnosti:** `"Test"`
   - **Opis aktivnosti:** `"Test"`
6. Kliknuti na gumb za dodavanje aktivnosti.

#### **Rezultat:**
- Sustav uspješno dodaje aktivnost u kalendar.

![image](https://github.com/user-attachments/assets/368c3999-6576-48ca-9c5b-eb940100c8b9)

#### **Prolaz:**
- DA

### 3. Test sustava: Dodavanje Samog Sebe u Grupu

#### **Opis**
Test provjerava ponašanje sustava prilikom pokušaja dodavanja korisnika koji je već član grupe.

#### **Koraci ispitivanja:**
1. Otvoriti aplikaciju.
2. Postaviti veličinu prozora na `1265x1420`.
3. Kliknuti na opciju za upravljanje grupama.
4. Odabrati željenu grupu.
5. Prelaskom miša otvoriti podizbornik za dodavanje korisnika.
6. Kliknuti na opciju za dodavanje korisnika.
7. Unijeti korisničko ime: `"testuser12"`.
8. Kliknuti na gumb za potvrdu dodavanja korisnika.

#### **Rezultat:**
- Sustav prepoznaje da je korisnik već član grupe te odbija dodavanje.

![image](https://github.com/user-attachments/assets/7d4a919a-1131-4721-9308-9f05c08c6a08)

#### **Prolaz:**
- DA

### 4. Test sustava: Kreiranje Nove Grupe

#### **Opis**
Test provjerava funkcionalnost kreiranja nove grupe u aplikaciji.

#### **Koraci ispitivanja:**
1. Otvoriti aplikaciju.
2. Postaviti veličinu prozora na `1265x1420`.
3. Kliknuti na ikonu za otvaranje opcija grupa.
4. Odabrati opciju za kreiranje nove grupe.
5. Unijeti naziv grupe: `"test2"`.
6. Kliknuti na gumb za potvrdu kreiranja grupe.

#### **Rezultat:**
- Sustav uspješno kreira novu grupu pod nazivom `"test2"`.

![image](https://github.com/user-attachments/assets/7bca4d55-c2ab-498b-9fcb-1fd914d6c51e)

#### **Prolaz:**
- DA

### 5. Test sustava: Prijava i Odjava

#### **Opis**
Test provjerava funkcionalnost prijave i odjave korisnika.

#### **Koraci ispitivanja:**
1. Otvoriti stranicu za prijavu na URL `/login`.
2. Postaviti veličinu prozora na `1265x1420`.
3. Unijeti korisničko ime: `"markoG@gmail.com"`.
4. Unijeti lozinku: `"123456"`.
5. Kliknuti na polje za prijavu.
6. Promijeniti korisničko ime na `"testuser12"`.
7. Ponovno kliknuti na polje za prijavu.
8. Kliknuti na gumb za prijavu.
9. Prelaskom miša odabrati opciju odjave.
10. Kliknuti na ikonu za odjavu.

#### **Rezultat:**
- Sustav uspješno omogućava prijavu i odjavu korisnika.

![prijavaOdjava](https://github.com/user-attachments/assets/32663042-f46e-452c-9b8c-62c331860619)

#### **Prolaz:**
- DA

