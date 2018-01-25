Welcome to the Grammar wiki!

# Grammar
### Constructor:

* **Grammar(String grammar)** _throws_ InputMismatchException
<br>Create an object of type Grammar with the text containing the grammar to be analysed

### Methods:

* **LinkedList<Production> getProductions()**
<br>Returns the LinkedList with the productions of the grammar

* **LinkedList<Production> getNonterminals()**
<br>Returns the LinkedList with the non terminals of the grammar

* **LinkedList<Production> getTerminals()**
<br>Returns the LinkedList with the terminals of the grammar

* **NonTerminal getNonTerminalBySymbol(Symbol symb)**
<br>Returns a non terminal by the symbol

* **static void setCHAR_REPRESENTATION_EMPTY(char CHAR_REPRESENTATION_EMPTY)**
<br>Set the char that represents empty symbol, but need do that before the call of constructor

* **static void setCHAR_REPRESENTATION_PRODUCTION(String CHAR_REPRESENTATION_PRODUCTION)**
<br>Set the char that represents production symbol, but need do that before the call of constructor

* **void calculate()** _throws_ InputMismatchException
<br>Generate the first and follow set of the grammar

### Debug:

* **void printProductions()**
<br>Print all the productions

* **void printNonTerminals()**
<br>Print all the non terminals

* **void printTerminals()**
<br>Print all the terminals

* **void printFirst()**
<br>Print all the non terminal and his first set

* **void printFollow()**
<br>Print all the non terminal and his follow set




