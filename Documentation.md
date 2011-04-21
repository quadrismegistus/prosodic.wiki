Two main "styles" of Prosodic:

## Front-end
### How to initiate prosodic
```python
cd prosodic
python prosodic.py
```



## Back-end
### How to initiate prosodic
```python
cd prosodic
python
import prosodic as p
```

### How to open a text
```python
import prosodic as p
t = p.Text('/absolute/path/here.txt')    # open path from root
t = p.Text('relative/path/here.txt')     # open path relative to directory from which Prosodic initiated
t = p.Text('direct text/with lines//and even/new stanzas')     # create texts on the fly
```

### How to change the language
```python
import prosodic as p
p.lang='fi'                                      # method 1: change the lang attribute of the prosodic module
t = p.Text('corpora/a_finnish.txt')    
t = p.Text('corpora/an_english.txt',lang='en')   # method 2: set the lang='xx' flag on a Text
w = p.Word('transparency',lang='en')             #           ... or word
```

### How to get help on any object
```python
import prosodic as p
t = p.Text('hello world')
t.less()                # shows just attributes
t.more()                # shows attributes and un-inherited methods
t.dir()                 # shows attributes and all methods callable from this object
help(t)                 # brings you to Python's interactive help screen showing t's documentation
```


### How to iterate over structures
