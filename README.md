<h1 align="center">🪐 Construye una Clase <code>Planet</code></h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/freeCodeCamp-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="freeCodeCamp"/>
  <img src="https://img.shields.io/badge/Tests-19%2F19%20✓-2ea043?style=for-the-badge" alt="Tests"/>
</p>

<p align="center"><i>Módulo de Clases y Objetos · Certificación de Python</i></p>

---

## 🎯 Objetivo

> Cumplir con las historias de usuario a continuación y pasar todas las pruebas para completar el laboratorio.

---

## 📋 Historias de usuario

**1.** 🏗️ Debes crear una clase llamada `Planet`.

**2.** ⚙️ La clase `Planet` debe tener un método `__init__` que:
  - 🔹 Tiene cuatro parámetros: `self`, `name`, `planet_type` y `star`.
  - 🔹 Lanza un `TypeError` con el mensaje `name, planet type, and star must be strings` si alguno de los argumentos pasados **no es de tipo string**.
  - 🔹 Lanza un `ValueError` con el mensaje `name, planet_type, and star must be non-empty strings` si alguno de los argumentos pasados es una **cadena vacía**.
  - 🔹 Asigna los valores pasados a los atributos de la instancia `name`, `planet_type` y `star`.

**3.** 🛰️ La clase `Planet` debería tener un método `orbit` que devuelva una cadena en el formato `{name} is orbiting around {star}...`.

**4.** 📝 La clase `Planet` debe tener un método `__str__` que devuelva una cadena en el formato `Planet: {name} | Type: {planet_type} | Star: {star}`.

**5.** 🌍 Debes crear tres instancias de la clase `Planet` llamadas `planet_1`, `planet_2` y `planet_3`.

**6.** 🖨️ Debes imprimir cada objeto planeta para ver la salida del método `__str__`.

**7.** 🔁 Debes llamar al método `orbit` en cada objeto planeta e imprimir el resultado.

---

## ✅ Tests

| # | Estado | Descripción |
|:-:|:------:|:------------|
| 1 | ✔️ | Debes crear una clase llamada `Planet`. |
| 2 | ✔️ | La clase `Planet` debe tener un método `__init__`. |
| 3 | ✔️ | El método `__init__` debe tener cuatro parámetros: `self`, `name`, `planet_type` y `star`, en este orden. |
| 4 | ✔️ | El método `__init__` debe lanzar un `TypeError` con el mensaje `name, planet type, and star must be strings` si el primer argumento no es string. |
| 5 | ✔️ | El método `__init__` debe lanzar un `TypeError` con el mensaje `name, planet type, and star must be strings` si el segundo argumento no es string. |
| 6 | ✔️ | El método `__init__` debe lanzar un `TypeError` con el mensaje `name, planet type, and star must be strings` si el tercer argumento no es string. |
| 7 | ✔️ | El método `__init__` debe lanzar un `ValueError` con el mensaje `name, planet_type, and star must be non-empty strings` si el primer argumento es cadena vacía. |
| 8 | ✔️ | El método `__init__` debe lanzar un `ValueError` con el mensaje `name, planet_type, and star must be non-empty strings` si el segundo argumento es cadena vacía. |
| 9 | ✔️ | El método `__init__` debe lanzar un `ValueError` con el mensaje `name, planet_type, and star must be non-empty strings` si el tercer argumento es cadena vacía. |
| 10 | ✔️ | Debes asignar `name` a `self.name` en el método `__init__`. |
| 11 | ✔️ | Debes asignar `planet_type` a `self.planet_type` en el método `__init__`. |
| 12 | ✔️ | Debes asignar `star` a `self.star` en el método `__init__`. |
| 13 | ✔️ | La clase `Planet` debe tener un método `orbit`. |
| 14 | ✔️ | El método `orbit` debería devolver una cadena en el formato `{name} is orbiting around {star}...`. |
| 15 | ✔️ | La clase `Planet` debe tener un método `__str__`. |
| 16 | ✔️ | El método `__str__` debería devolver una cadena en el formato `Planet: {name} | Type: {planet_type} | Star: {star}`. |
| 17 | ✔️ | Debes crear tres instancias de la clase `Planet` llamadas `planet_1`, `planet_2` y `planet_3`. |
| 18 | ✔️ | Debes imprimir cada objeto planeta para ver la salida del método `__str__`. |
| 19 | ✔️ | Debes llamar al método `orbit` en cada objeto planeta e imprimir el resultado. |

---

<p align="center">
  <b>🎉 19 / 19 tests aprobados</b>
</p>
