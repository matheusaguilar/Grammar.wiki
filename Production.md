### Extends:

### Constructor:

* **Production(String line)** _throws_ InputMismatchException
<br>Create an object of type Production with the text containing the line to be analysed

* **Production(NonTerminal nterm, LinkedList<Symbol> symbols, int location)** _throws_ InputMismatchException
<br>Create an object of type Production with the nterm, all his symbols and location to control if have multiple productions 

### Methods:

* **NonTerminal getNonterminal()**
<br>Returns the non terminal of this production

* **void setNonTerminal(NonTerminal nterm)**
<br>Set the non terminal of this production

* **LinkedList<Symbol> getSymbols()**
<br>Returns the symbols of this production


### Debug: