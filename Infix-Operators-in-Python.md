Físicos e matemáticos costumam trabalhar com muitos operadores além dos usuais soma, subtração, multiplicação e divisão. Portanto, torna-se interessante escrever novos operadores em python, pois apesar de aparentar uma feiura no código esses novos operadores podem tornar o código mais compreensível para outros que pesquisadores que não dominam linguagens de programação. Felizmente, com o python podemos implementar facilmente esses novos operadores,


```python
from functools import partial
from sympy.physics.quantum import TensorProduct

class Infix(object):
    def __init__(self, func):
        self.func = func
    def __or__(self, other):
        return self.func(other)
    def __ror__(self, other):
        return Infix(partial(self.func, other))
    def __call__(self, v1, v2):
        return self.func(v1, v2)
    
@Infix
def kron(x,y):
    return TensorProduct(x,y)



```