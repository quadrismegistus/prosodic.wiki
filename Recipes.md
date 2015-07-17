The following is a repository of "recipes": snippets of code which can be swapped, potentially modified, and used in other contexts.

# Working with lexical ambiguity
Prosodic has a built-in layer of lexical ambiguity with regard to the stress of (primarily) monosyllabic words in English. A monosyllabic word can be either (a) definitely unstressed, (b) maybe unstressed, or (c) definitely stressed. For instance, the word "have" is in category (b); the word "a" in category (a); and the word "dove" (and all content words) in category (c).

One can access this ambiguity in Prosodic in the following way:
```python

# import prosodic (in same directory as prosodic-master folder)
import prosodic as p

# create a text object
text = p.Text("a cart he drove had broken down")

# access the words as a *flattened* list [ambiguities are not represented]
words = text.words()
for word in words:
    print word
""" [this will print:]
a	<'eɪ>
cart	<'kɑrt>
he	<hiː>
drove	<'droʊv>
had	<hæd>
broken	<'broʊ.kən>
down	<'daʊn>"""

# access the text's words, but *preserving the ambiguities*:
words = text.words(flattenList=False)
for word in words:
    print word
""" [this will print:]
[<Word.a> ['eɪ], <Word.a> [ə]]
[<Word.cart> ['kɑrt]]
[<Word.he> [hiː]]
[<Word.drove> ['droʊv]]
[<Word.had> [hæd]]
[<Word.broken> ['broʊ.kən]]
[<Word.down> ['daʊn], <Word.down> [daʊn]]
"""
```



# Predicates
## Morphological
### Nominalization
```python
def is_ntV(word):
	phonemes = word.phonemes()
	if phonemes[-3:-1] != [p.Phoneme("n"), p.Phoneme("t")]:
		return False
	return phonemes[-1].feature("syll")	# return True if vowel, False otherwise
```