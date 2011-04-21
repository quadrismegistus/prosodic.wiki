Two main "styles" of Prosodic:

## Front-end
### How to initiate prosodic
```PythonLexer
cd prosodic
python prosodic.py
```



## Back-end
### How to initiate prosodic
```PythonLexer
cd prosodic
python
import prosodic as p
t = p.Text("hello world")
```

### How to open a text
```python
import prosodic as p
t = p.Text('/absolute/path/here.txt')    # open path from root
t = p.Text('relative/path/here.txt')     # open path relative to directory from which Prosodic initiated
t = p.Text('direct text/with lines//and even/new stanzas')     # create texts on the fly
```

