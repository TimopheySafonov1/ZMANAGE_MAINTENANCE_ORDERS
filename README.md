# ZMANAGE_MAINTENANCE_ORDERS

**Zarządzanie zleceniami konserwacyjnymi** to aplikacja do obsługi utrzymania ruchu zbudowana w modelu
**ABAP RESTful Application Programming Model (RAP)** na platformie **SAP BTP ABAP Environment**
(ABAP Cloud). Pozwala planistom tworzyć, planować, zwalniać i zamykać zlecenia konserwacyjne wraz z ich
operacjami, komponentami, pomocami produkcyjnymi (PRT) i kosztami.

Projekt powstał w ramach przedmiotu [Projekt inżynierski](https://usosweb.vistula.edu.pl/kontroler.php?_action=katalog2/przedmioty/pokazPrzedmiot&prz_kod=OII7NP002OI). Interfejs użytkownika (SAP Fiori Elements) znajduje się
w osobnym repozytorium:
[ZMANAGE_MAINTENANCE_ORDERS_UI](https://github.com/TimopheySafonov1/ZMANAGE_MAINTENANCE_ORDERS_UI).

> Kod źródłowy znajduje się w gałęzi [`sap-rap-plant-maintenance`](https://github.com/TimopheySafonov1/ZMANAGE_MAINTENANCE_ORDERS/tree/sap-rap-plant-maintenance).

## Funkcje

- **Zlecenia konserwacyjne** z rodzajem zlecenia, obiektem technicznym, zakładem planowania, stanowiskiem
  roboczym, priorytetem oraz datami podstawowymi i terminem ostatecznym. Zlecenie przechodzi przez
  statusy: utworzone → zwolnione → technicznie zakończone (TECO).
- **Operacje** pogrupowane w etapy. Operacje z tego samego etapu wykonywane są równolegle, a planowane
  daty rozpoczęcia i zakończenia wyznaczane są automatycznie na podstawie podstawowej daty rozpoczęcia
  zlecenia, czasu pracy i dni wolnych.
- **Potwierdzanie operacji**: operację można potwierdzić dopiero po potwierdzeniu wszystkich wcześniejszych
  etapów, a zlecenia nie można zakończyć, dopóki którakolwiek operacja jest niepotwierdzona.
- **Komponenty i PRT**: wybór identyfikatora z pomocy wyszukiwania uzupełnia opis i jednostkę, a pomoc
  pokazuje stany magazynowe w poszczególnych miejscach składowania.
- **Koszty** według kategorii kosztów, z sumami planowanymi i rzeczywistymi oraz przeliczaniem walut
  według kursów pobieranych codziennie z NBP.
- **Załączniki** z podglądem obrazów, plików wideo, audio i PDF.
- **Wersje robocze (draft)**, walidacje, determinacje, efekty uboczne (side effects) i dynamiczne
  właściwości instancji (pola i akcje są dostępne tylko wtedy, gdy ma to sens).
- **Teksty w języku polskim i angielskim** dla etykiet interfejsu, komunikatów i danych konfiguracyjnych.

## Architektura

| Warstwa | Obiekty | Przeznaczenie |
| --- | --- | --- |
| Baza danych | tabele `ZTS_*`, tabele wersji roboczych `ZTS_D_MAINT_*` | Zlecenia, operacje, komponenty, PRT, koszty, załączniki, konfiguracja i tabele tekstów |
| Interfejs | widoki CDS `ZI_TS_*` | Model danych i asocjacje |
| Obiekt biznesowy | `ZR_TS_MAINTENANCE_ORDER` (BDEF), `ZBP_R_TS_MAINTENANCE_ORDER` | Zarządzany obiekt biznesowy RAP z wersjami roboczymi, strict mode 2 |
| Logika domenowa | klasy `ZCL_TS_MAINT_*` | Statusy zlecenia, planowanie operacji, komponenty, PRT, koszty, załączniki |
| Projekcja (UI) | widoki `ZC_TS_*`, BDEF `ZC_TS_MAINTENANCE_ORDER`, rozszerzenia metadanych | Aplikacja SAP Fiori Elements |
| Pomoce wyszukiwania | `ZC_TS_*_VH` | Dane konfiguracyjne i podstawowe z tekstami zależnymi od języka |
| Usługa (UI) | `ZUI_TS_MAINTENANCE_ORDER` | Usługa OData V4 dla interfejsu użytkownika |
| Web API | widoki `ZA_TS_*`, BDEF `ZA_TS_MAINTENANCE_ORDER`, usługa `ZAPI_TS_MAINTENANCE_ORDER` | Web API OData V4 bez wersji roboczych, z tą samą logiką biznesową co aplikacja |

Cykl życia statusu zlecenia zrealizowano wzorcem Stan (State): klasy `ZCL_TS_MAINT_STATE_CREATED`,
`ZCL_TS_MAINT_STATE_RELEASED` i `ZCL_TS_MAINT_STATE_COMPLETED`. Dostęp do bazy danych odbywa się przez
interfejs `ZIF_TS_MAINT_DATA_PROVIDER`, którego implementację klasa `ZCL_TS_MAINT_FACTORY` może zastąpić
dublerem testowym.

## Web API

Powiązanie usługi `ZAPI_TS_MAINTENANCE_ORDER_O4` udostępnia Web API OData V4:

```
/sap/opu/odata4/sap/zapi_ts_maintenance_order_o4/srvd_a2x/sap/zapi_ts_maintenance_order/0001/
```

- Zlecenie można utworzyć razem z operacjami, komponentami, PRT i kosztami jednym żądaniem POST
  (deep create).
- Zmiany oraz akcje zlecenia (`releaseOrder`, `completeOrder`) wymagają nagłówka `If-Match` z wartością
  ETag zlecenia.
- Ilości należy przesyłać razem z jednostką miary (`Uom`).

## Instalacja

1. W Eclipse z ABAP Development Tools połącz się z systemem SAP BTP ABAP Environment.
2. Utwórz pakiet, np. `ZMANAGE_MAINTENANCE_ORDERS`.
3. Połącz to repozytorium w abapGit (gałąź `sap-rap-plant-maintenance`) i wykonaj pull.
4. Aktywuj wszystkie obiekty, a następnie opublikuj powiązania usług `ZUI_TS_MAINTENANCE_ORDER`
   i `ZAPI_TS_MAINTENANCE_ORDER_O4`.
5. Uruchom klasę `ZCL_TS_MAINT_DEMO_DATA` (F9), aby wypełnić tabele konfiguracyjne i utworzyć
   przykładowe zlecenia.

## Testy

Wszystkie klasy są objęte testami ABAP Unit:

- pula zachowań (behavior pool) zastępuje obiekt biznesowy dublerem `CL_BOTD_TXBUFDBL_BO_TEST_ENV`;
- dostawca danych i dane demonstracyjne korzystają z `CL_OSQL_TEST_ENVIRONMENT`;
- klasy domenowe otrzymują fałszywego dostawcę danych wstrzykiwanego przez `ZCL_TS_MAINT_FACTORY`.

Testy uruchamia się w Eclipse skrótem **Ctrl+Shift+F10** na pakiecie.

## Autor

Timophey Safonov
