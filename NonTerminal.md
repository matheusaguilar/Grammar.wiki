### Extends:

* <a href="https://github.com/matheusaguilar/Grammar/wiki/Symbol">Symbol</a>

### Constructor:

* **NonTerminal(String symbol)**
<br>Create an object of type NonTerminal

### Methods:

* **LinkedList<Terminal> getFirst()**
<br>Returns the first set of this non terminal, a list of terminals

* **LinkedList<Terminal> getFollow()**
<br>Returns the follow set of this non terminal, a list of terminals

* **boolean isCanbenull()**
<br>Returns if this non terminal have an empty production

* **void setCanbenull(boolean canbenull)**
<br>Set if this non terminal can have an empty production

* **void addFirst(Terminal term)**
<br>Add a Terminal in first of this non terminal

* **void addFirst(LinkedList<Terminal> firsts)**
<br>Add a List of Terminal in first of this non terminal

* **void addFollow(Terminal term)**
<br>Add a Terminal in follow of this non terminal

* **void addFollow(LinkedList<Terminal> follows)**
<br>Add a List of Terminal in follow of this non terminal

### Debug: