# 2 - The API

This section will go into smallest of the details about the actual usage of this API. Before we start discussing anything else, there is an important thing you have to know beforehand. As all of you might already have guessed, CAS is integrated into basic OOP implementation. The OOP module of CAS is very similar to the way OOP in Python is. That means that there isn't a dedicated way to declare a static, private, protected or public fields. Instead, everything is much more basic. If the field of the instance starts with an underscore (_), that means that this field is meant to be private and you shouldn't touch it (even though, nothing restricts you from actually changing it). Due to almost everything in this module being integrated into OOP, whenever you encounter a property starting with an underscore, it's probably best that you don't touch it. Instead, use setter and getter methods if those are available.

---

[Section 2.1 - The OOP Module](https://github.com/InfiniteRain/CS2D-AmplifiedScripting/wiki/The-OOP-Module#21---the-oop-module)