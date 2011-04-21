The following is a repository of "recipes": snippets of code which can be swapped, potentially modified, and used in other contexts.

# Predicates
## Morphological
### Nominalization
````python
def is_ntV(word):
	phonemes = word.phonemes()
	if phonemes[-3:-1] != [p.Phoneme("n"), p.Phoneme("t")]:
		return False
	return phonemes[-1].feature("syll")	# return True if vowel, False otherwise
````