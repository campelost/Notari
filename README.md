# Notari
Conferência de minutas para a Thais Japa Gata
mkdir cartorio-api
cd cartorio-api
venv\Scripts\activate
pip install fastapi uvicorn python-docx python-multipart
main.py
from fastapi import FastAPI
import re

app = FastAPI()

# ---------------- CPF ----------------

def validar_cpf(cpf: str):
cpf = re.sub(r'\D', '', cpf)

```
if len(cpf) != 11 or cpf == cpf[0]*11:
    return False

for i in range(9, 11):
    soma = sum(int(cpf[num]) * ((i+1) - num) for num in range(0, i))
    digito = ((soma * 10) % 11) % 10
    if digito != int(cpf[i]):
        return False

return True
```

# ---------------- CNH ----------------

def validar_cnh(cnh: str):
cnh = re.sub(r'\D', '', cnh)

```
if len(cnh) != 11:
    return False

soma = 0
for i in range(9):
    soma += int(cnh[i]) * (9 - i)

dv1 = soma % 11
dv1 = 0 if dv1 >= 10 else dv1

soma = 0
for i in range(9):
    soma += int(cnh[i]) * (1 + i)

dv2 = soma % 11
dv2 = 0 if dv2 >= 10 else dv2

return dv1 == int(cnh[9]) and dv2 == int(cnh[10])
```

# ---------------- ROTAS ----------------

@app.get("/")
def home():
return {"status": "API Cartório online"}

@app.get("/validar/cpf")
def cpf(cpf: str):
return {"cpf": cpf, "valido": validar_cpf(cpf)}

@app.get("/validar/cnh")
def cnh(cnh: str):
return {"cnh": cnh, "valido": validar_cnh(cnh)}
