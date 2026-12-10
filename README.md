# Cash Register System (POS) – C# / WinForms

A Windows desktop point-of-sale application for managing products, customers, orders and sales.

**Authors:** Rivki Berenfeld and Gitty Yafe

## Features

- **Cashier screen** for running sales and checkout, and a **manager menu** for managing products and customers.
- **3-tier architecture**: UI (WinForms), business logic (BL) and data access (DAL), each in its own project.
- **Two interchangeable data access layers** behind one interface: an in-memory implementation (`DalList`) and an XML-based one for persistent storage (`DalXml`).
- Business objects, custom exceptions, data validation and a logging utility.
- Console test projects for the data and business layers (`DalTest`, `BlTest`).

## Tech stack

C# · .NET 9 · WinForms · LINQ · generics · XML · Visual Studio

## Project structure

```
DotNet2026_8469_4134/
├── UI/          WinForms screens (cashier, manager, products, customers)
├── BL/          business logic and business objects
├── DalFacade/   data access interfaces and data objects
├── DalList/     in-memory data access
├── DalXml/      XML data access
├── xml/         XML data files
├── Tools/       logging
├── BlTest/      business layer tests
└── DalTest/     data layer tests
```

## Running locally

Open `DotNet2026_8469_4134/DotNet2026_8469_4134.sln` in Visual Studio (Windows), set **UI** as the startup project and run.
