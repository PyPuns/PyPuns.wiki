> If you need help with using PyPuns read this page!

# Installation

```
pip install pypuns
```
You can use pip to install this package.

# Usage

## pypuns.get_pun()

After you installed the module you can use the ```pypuns.get_pun()``` method to get random puns directly in your script. 

```python
import pypuns

randomPun = pypuns.get_pun()
print(randomPun)
```

### Custom Parameters

With the ```get_pun()``` method you can set some custom parameters to get puns of various languages and categories (to see the full languages and categories supported list [click here](https://github.com/PyPuns/PyPuns/wiki/Languages-and-Categories)).   
You can set the method with these parameters ```get_pun(language, category)```.  
Below are listed the possibilities and their default values:

|   Parameter    | Possibilies | Default |
| -------------- | ----------- | ------- | 
| ```language``` | ```en```, ```it``` | ```en``` |
| ```category``` | ```all```, ```blackhumor```, ```thongue_twister```, ```puns``` | ```all``` | 

```python
import pypuns

# Returns a pun in english
englishPun = pypuns.get_pun(en, puns)

# Returns a blackhumor pun in italian
italianBlackhumor = pypuns.get_pun(it, blackhumor)

print(englishPun)
print(italianBlackhumor)
```
