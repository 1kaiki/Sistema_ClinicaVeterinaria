# Veterinary Clinic System

A console application in Java for managing a veterinary clinic: register, search, update and delete animals, products and sales.

> Final project for the Object-Oriented Programming course in the IT Technician program at Colégio SATC (2026). The program's interface is in Portuguese.

## Features

**Animals (dogs and cats)**
- Register with name and age, plus breed and size (dogs) or breed and coat (cats); the code is generated automatically
- Search, update and delete by code

**Products (pet food, toys and medicine)**
- Register with name and price, plus type-specific fields: brand and weight (food), material and recommended size (toys), manufacturer and expiration date (medicine)
- Search, update and delete by code

**Sales**
- Register a sale linking an animal and a product, with date, quantity and total calculated from the product price
- Search and delete by code (to fix a sale, delete it and register it again)

All inputs are validated (empty names, invalid ages and prices, unknown codes).

## OOP concepts applied

| Concept | Where it appears |
|---|---|
| Inheritance | `Cao` and `Gato` extend `Animal`; `Racao`, `Brinquedo` and `Medicamento` extend `Produto` |
| Polymorphism | Each subclass overrides `mostrarDados()`, and the menus store everything in `Animal[]` and `Produto[]` arrays |
| Encapsulation | Fields are `private` in the subclasses and `protected` in the base classes, accessed through getters and setters |
| Type checking | `instanceof` decides which specific fields to ask for when updating a dog, cat or product |

## Class diagram

```mermaid
classDiagram
    Animal <|-- Cao
    Animal <|-- Gato
    Produto <|-- Racao
    Produto <|-- Brinquedo
    Produto <|-- Medicamento
    class Animal {
        #int codigo
        #String nome
        #int idade
        +mostrarDados()
    }
    class Cao {
        -String raca
        -String porte
    }
    class Gato {
        -String raca
        -String pelagem
    }
    class Produto {
        #int codigo
        #String nome
        #double preco
        +mostrarDados()
    }
    class Venda {
        -int codigo
        -String data
        -int codigoAnimal
        -int codigoProduto
        -int quantidade
        -double total
    }
```

## Sample usage

```
===== CLÍNICA VETERINARIA =====
1 - Cadastrar
2 - Pesquisar
3 - Alterar
4 - Excluir
0 - Sair
```

Each option opens a submenu to choose between Animal, Produto (product) and Venda (sale).

## Tech stack

- Java
- Object-oriented programming
- `Scanner` for console input

## How to run

```bash
git clone https://github.com/1kaiki/Sistema_ClinicaVeterinaria.git
cd Sistema_ClinicaVeterinaria
javac *.java
java Main
```

Or open the folder in IntelliJ IDEA, Eclipse or NetBeans and run the `Main` class.

## Author

**Kaiki Pereira Mariano**: [LinkedIn](https://www.linkedin.com/in/kaiki-mariano) · [GitHub](https://github.com/1kaiki)
