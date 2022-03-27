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
*  Allows duplicate members.

### Tuples
* `tuple1 = () `-> #Boş tuple
* `tuple1 = ("abc", 24, True, 10)`  -> `('abc', 24, True, 10)`
* `tuple1 = ('abc',)`  ->type tuple  `tuple1 =('abc')` -> type string
* `tuple1 = (0, 1, 2, 3)`  `tuple1[0] = 4`  #Error tuples are immutable
* **Tuples are unchangeable, meaning that you cannot change, add, or remove items once the tuple is created.**
* Allows duplicate members.

### Dictionaries
* `my_dict ={}` -> #Boş dicitonary
* `my_dict = {
  "brand": "Mercedes",
  "year": 1984
}`

* No duplicate members.
* key- value
* `my_dict.values()` and `my_dict.items()`
* `my_dict["year"] = 2022` # You can change value of year like this.
* `my_dict.pop("model")`  # you can remove the item with this key
* popitem() method removes the last item with thşs key

###  Sets
* No duplicate members.
* `my_set =set()`
* `my_set = {"apple", "banana"}`
* `my_set.add("orange")`
* `my_set.remove("banana")`

## Python Conditions
* `a = 20
b = 30`
* `if (b > a):
  print("b is greater than a")
`
* `elif (a == b):
  print("a and b are equal")`

* `else:
  print("a is greater than b")`

## Python Loops:
* Python has two loop. (while and for)
* `for x in range(2, 6):
  print(x) ` # 2,3,4,5



