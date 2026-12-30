# Polynomial operations

![language: Java](https://img.shields.io/badge/language-Java-b07219) ![topic: numerical methods](https://img.shields.io/badge/topic-numerical_methods-4b5563) ![year: 2013](https://img.shields.io/badge/year-2013-0284c7) ![type: coursework](https://img.shields.io/badge/type-coursework-4b5563) ![status: archived](https://img.shields.io/badge/status-archived-9ca3af)

> This repository is archived. It is kept as a record of older work and is not maintained.

A single `Polynomial` class in Java, 110 lines, written as university coursework in February 2013. The polynomial is stored as an array of coefficients.

```mermaid
classDiagram
    class Polynomial {
        double[] coefficients
        add(Polynomial)
        multiply(Polynomial)
        evaluate(x)
        diff()
        integrate(x, y)
        sqrt(x)
    }
```

A later version that stores terms as `Monomial` objects is in [Polynomial-Monomial-Operations](https://github.com/kzaky/Polynomial-Monomial-Operations).

The source is `Polynomial Operations/Polynomial.java`. A compiled `Polynomial.class` is checked in beside it.
