# Python Cheat Sheet
* İki stringi toplarsanız alacağınız sonuç bu şekilde olur: `"9" + "1" #91`
* String ile int toplayamazsınız. `"9" + 1 #Error` 
* `type()` ile türünü öğrenirsin.
* Yorum satırını `#` yada  `""" """` şeklinde koyarsınız.
* `i = i+1` daha kısa şu şekilde gösterirsiniz `i +=1`
* `a = "******Sumeyra" print(a.strip("*")) ` çıktısı:`Sumeyra` **strip()** defaultu baştaki ve sondaki boşlukları kaldırır.

## Python daki Veri Yapıları:
1. Lists
2. Tuples
3. Dictionaries
4. Sets

### Lists
* Listeler referans tiplidir.
* `a = list() or b = [ ] `
* `ss =["sum", "ey", "ra"]` `len(ss)` #3 
* `ss + ["android"] ` or `ss.append("android") ` or  `ss.insert(3,"android")`-> ['sum','ey','ra','android']  
* `ss.pop(0)` or `ss.remove("sum")` -> `['ey','ra']`
* `ss.clear()` -> []
* `list1 = ["abc", 24, True, 10]` -> `['abc', 24, True, 10]`
* `list1[1] = "black"` -> `["abc", "black", True, 10]`
* `len(list1)` -> #4
* 

### Tuples
* `tuple1 = () `-> #Boş tuple
* `tuple1 = ("abc", 24, True, 10)`  -> `('abc', 24, True, 10)`
* `tuple1 = ('abc',)`  ->type tuple  `tuple1 =('abc')` -> type string
* `tuple1 = (0, 1, 2, 3)`  `tuple1[0] = 4`  #Error tuples are immutable
* **Tuples are unchangeable, meaning that you cannot change, add, or remove items once the tuple is created.**



