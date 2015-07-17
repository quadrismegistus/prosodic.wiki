The following is a repository of "recipes": snippets of code which can be swapped, potentially modified, and used in other contexts.

# Working with lexical ambiguity
Prosodic has a built-in layer of lexical ambiguity with regard to the stress of (primarily) monosyllabic words in English. A monosyllabic word can be either (a) definitely unstressed, (b) maybe unstressed, or (c) definitely stressed. For instance, the word "have" is in category (b); the word "a" in category (a); and the word "dove" (and all content words) in category (c).

In Prosodic, the word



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