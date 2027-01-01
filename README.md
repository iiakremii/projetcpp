<div align="center">

# Donation Manager

**A Qt desktop application for a charity: donors, recipients and employees**

![C++](https://img.shields.io/badge/C++-11-00599C?logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-Widgets_and_SQL-41CD52?logo=qt&logoColor=white)
![Database](https://img.shields.io/badge/database-ODBC-lightgrey)
![Status](https://img.shields.io/badge/status-school_team_project-blue)

</div>

---

## Overview

A team project in C++. Each module manages one kind of record and was built on its own branch by a different member.

> [!IMPORTANT]
> `main` only contains this page. **The code is on the three module branches.**

| Branch | Module | Author | Table |
|---|---|---|---|
| [`GestionDonateur`](../../tree/GestionDonateur) | Donors | Yasmine1542 | `DONATEUR` |
| [`GestionDonataires`](../../tree/GestionDonataires) | Recipients | Raouf2022 | `DONATAIRES` |
| [`gestion_employee`](../../tree/gestion_employee) | Employees | iiakremii | `gestion_employer` |

Every module can add, list, change and delete records. The donor module also checks for duplicate numbers, a valid phone number and a quantity above zero.

## Architecture

```mermaid
flowchart LR
  U(["User"]) --> W["MainWindow<br/>Qt Widgets"]
  W --> M["Class of the module<br/>Donateur, Donataire, Employee"]
  M --> Q["QSqlQuery"]
  Q --> C["Connection<br/>QODBC driver"]
  C --> D[("Database")]
  M -->|QSqlQueryModel| W
```

### Adding a record

```mermaid
sequenceDiagram
  actor U as User
  participant W as MainWindow
  participant M as Donateur
  participant D as Database
  U->>W: fill in the form and click Add
  W->>M: create the object
  M->>D: does this number exist?
  M->>D: INSERT with bound values
  D-->>M: result
  M-->>W: true or false
  W-->>U: message
```

## Classes

```mermaid
classDiagram
  class Connection {
    -QSqlDatabase db
    +open() bool
    +close()
  }
  class Donateur {
    -int id_donateur
    -QString nom
    -QString prenom
    -QString email
    -QString type_donateur
    -int nb_don
    -int quantite
    +ajouter() bool
    +afficher() QSqlQueryModel
    +modifier() bool
    +supprimer(int) bool
  }
  class Donataire {
    -int id_donataire
    -QString nom
    -QString type_de_don
    -QString besoin
    -int quantite_de_don
    +ajouter() bool
    +afficher() QSqlQueryModel
    +modifier() bool
    +supprimer(int) bool
  }
  class Employee {
    -int id
    -QString nom
    -QString fonction
    -QString statut
    -QString droit_access
    +ajouter() bool
    +afficher() QSqlQueryModel
    +modifier() bool
    +supprimer(int) bool
  }
  Donateur ..> Connection
  Donataire ..> Connection
  Employee ..> Connection
```

The names of the two `Connection` methods vary a little between branches.

## Getting started

**You need:** Qt with Qt Creator, a C++11 compiler, and a database with an ODBC driver.

```bash
git clone https://github.com/iiakremii/projetcpp.git
cd projetcpp
git checkout GestionDonateur
```

1. Create the module's table in your database. The columns match the `INSERT` query in the class file.
2. Create an ODBC data source for the database.
3. Put its name and your own user in `connection.cpp`.
4. Open the `.pro` file in Qt Creator and run it.

| Branch | Project file |
|---|---|
| `GestionDonateur`, `GestionDonataires` | `interface_1/interface_0.pro` |
| `gestion_employee` | `gestion_employee/gestion_employee.pro` |

## Roadmap

- [ ] Merge the three modules into one application with one connection
- [ ] Add the SQL script that creates the tables
- [ ] Read the database settings from a file outside Git
- [ ] Hash employee passwords
- [ ] In `GestionDonataires`, write or remove `stat()`: `mainwindow.cpp` calls it, but the class does not declare it
