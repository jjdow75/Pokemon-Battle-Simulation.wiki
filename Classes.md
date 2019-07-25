# Classes
## Pokemon.py/Pokemon
### Variables
* **self.name**: String  
* **self.level**: int  
* **self.HP**: int  
* **self.Attack**: int  
* **self.Defense**: int  
* **self.SpAttack**: int  
* **self.SpDefence**: int  
* **self.Speed**: int  
* **self.FrontPic**: String  
* **self.BackPic**: String  
* **self.critical**: int  
* **self.accuracy**: float  
* **self.evasion**: float  
* **self.atk_mod**: int  
* **self.def_mod**: int  
* **self.spatk_mod**: int  
* **self.spdef_mod**: int  
* **self.spd_mod**: int  
* **self.stat**: String  
* **self.type**: String  
### Methods
* **\_\_init\_\_(String name)**  
* **\_\_str\_\_**: String
## Move.py/Move
### Variables
* **self.name**: String  
* **self.prop**: String  
* **self.cat**: String  
* **self.acc**: float  
* **self.pp**: int  
* **self.pwr**: int  
* **self.my_code**: String  
* **self.op_code**: String
### Methods
* **\_\_init\_\_(String name)**  
* **\_\_str\_\_**: String
## tcp_client.py/client
### Variables
* **self.s**: socket connection  
* **self.info**: (String, int)  
### Methods
* **\_\_init\_\_(String ip, int port)**
* **connect()**
* **send()**
* **receive()**
* **press_start()**: String
* **battle(Pokemon pkmn, Move move)**: Dictionary