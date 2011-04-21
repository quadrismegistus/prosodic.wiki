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

### How to get help on any object x
```python
x.less()                # shows just attributes
x.more()                # shows attributes and un-inherited methods
x.dir()                 # shows attributes and all methods callable from this object
help(x)                 # brings you to Python's interactive help screen showing t's documentation
```


### How to iterate over the children of x
```python
x.texts()               # returns a list of Texts
x.stanzas()               # returns a list of Stanzas
x.lines()               # returns a list of Stanzas
x.words()               # returns a list of Stanzas
x.syllables()               # returns a list of Stanzas
x.syllableBodies()               # returns a list of Stanzas
x.onsets()               # returns a list of Stanzas
x.rimes()               # returns a list of Stanzas
x.nuclei()               # returns a list of Stanzas
x.codae()               # returns a list of Stanzas
x.phonemes()               # returns a list of Stanzas

# all of these call: x.ents('_classname_')
# eg:
x.ents('Word')       # returns a list of Syllable

# one caveat:
#   x.words() and x.ents('Word') by default return a list of Words
#   if you want a list of lists of Words, where the second list is
#   among different pronunciations, stressings, weightsings of a Word, use:
x.ents('Word',flattenList=False)
#   or:
x.ents('Word',False)
```


